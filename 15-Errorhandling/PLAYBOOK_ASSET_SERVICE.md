# Asset Service (NestJS) - Error Handling Implementation Playbook

## Overview
This playbook guides you through implementing comprehensive error handling and resilience in the Asset Service (digrc-asseet-service).

## Implementation Steps

### Step 1: Create Error Codes and Exception Classes

**File:** `local/services/digrc-asseet-service/src/common/errors/error-codes.enum.ts`

```typescript
export enum ErrorCode {
  // Asset Errors (3000-3099)
  ASSET_NOT_FOUND = 3001,
  ASSET_VALIDATION_ERROR = 3002,
  ASSET_DUPLICATE = 3003,
  ASSET_DELETE_FAILED = 3004,
  ASSET_UPDATE_FAILED = 3005,
  
  // Database Errors (3100-3199)
  DATABASE_CONNECTION_ERROR = 3101,
  DATABASE_QUERY_TIMEOUT = 3102,
  DATABASE_WRITE_CONFLICT = 3103,
  
  // Validation Errors (3200-3299)
  INVALID_INPUT = 3201,
  MISSING_REQUIRED_FIELD = 3202,
  INVALID_FORMAT = 3203,
  
  // Authentication/Authorization (3300-3399)
  UNAUTHORIZED = 3301,
  FORBIDDEN = 3302,
  TOKEN_EXPIRED = 3303,
  
  // External Service Errors (3400-3499)
  EXTERNAL_SERVICE_ERROR = 3401,
  EXTERNAL_SERVICE_TIMEOUT = 3402,
  EXTERNAL_SERVICE_UNAVAILABLE = 3403,
  
  // General Errors (3500-3599)
  INTERNAL_ERROR = 3501,
  SERVICE_UNAVAILABLE = 3502,
}

export enum ErrorType {
  VALIDATION_ERROR = 'VALIDATION_ERROR',
  NOT_FOUND = 'NOT_FOUND',
  UNAUTHORIZED = 'UNAUTHORIZED',
  FORBIDDEN = 'FORBIDDEN',
  RATE_LIMIT = 'RATE_LIMIT',
  TIMEOUT = 'TIMEOUT',
  UNAVAILABLE = 'UNAVAILABLE',
  INTERNAL_ERROR = 'INTERNAL_ERROR',
  DUPLICATE = 'DUPLICATE',
}
```

**File:** `local/services/digrc-asseet-service/src/common/errors/application.exception.ts`

```typescript
import { HttpException, HttpStatus } from '@nestjs/common';
import { ErrorCode, ErrorType } from './error-codes.enum';

export class ApplicationException extends HttpException {
  public readonly code: ErrorCode;
  public readonly type: ErrorType;
  public readonly retryable: boolean;
  public readonly retryAfter?: number;
  public readonly userMessage: string;

  constructor(
    code: ErrorCode,
    message: string,
    httpStatus: HttpStatus = HttpStatus.INTERNAL_SERVER_ERROR,
    type: ErrorType = ErrorType.INTERNAL_ERROR,
    retryable: boolean = false,
    retryAfter?: number,
  ) {
    super(
      {
        success: false,
        error: {
          code,
          message,
          type,
          retryable,
          retryAfter,
          userMessage: getUserMessage(code),
        },
        data: null,
        timestamp: new Date().toISOString(),
      },
      httpStatus,
    );

    this.code = code;
    this.type = type;
    this.retryable = retryable;
    this.retryAfter = retryAfter;
    this.userMessage = getUserMessage(code);
  }

  static assetNotFound(assetId: string): ApplicationException {
    return new ApplicationException(
      ErrorCode.ASSET_NOT_FOUND,
      `Asset with ID ${assetId} not found`,
      HttpStatus.NOT_FOUND,
      ErrorType.NOT_FOUND,
      false,
    );
  }

  static validationError(message: string): ApplicationException {
    return new ApplicationException(
      ErrorCode.ASSET_VALIDATION_ERROR,
      message,
      HttpStatus.BAD_REQUEST,
      ErrorType.VALIDATION_ERROR,
      false,
    );
  }

  static databaseError(message: string): ApplicationException {
    return new ApplicationException(
      ErrorCode.DATABASE_CONNECTION_ERROR,
      message,
      HttpStatus.SERVICE_UNAVAILABLE,
      ErrorType.UNAVAILABLE,
      true,
      5, // retry after 5 seconds
    );
  }

  static duplicateAsset(identifier: string): ApplicationException {
    return new ApplicationException(
      ErrorCode.ASSET_DUPLICATE,
      `Asset with identifier ${identifier} already exists`,
      HttpStatus.CONFLICT,
      ErrorType.DUPLICATE,
      false,
    );
  }
}

function getUserMessage(code: ErrorCode): string {
  const messages: Record<ErrorCode, string> = {
    [ErrorCode.ASSET_NOT_FOUND]: 'The requested asset was not found.',
    [ErrorCode.ASSET_VALIDATION_ERROR]: 'Invalid asset data. Please check your input.',
    [ErrorCode.ASSET_DUPLICATE]: 'An asset with this identifier already exists.',
    [ErrorCode.ASSET_DELETE_FAILED]: 'Failed to delete asset. Please try again.',
    [ErrorCode.ASSET_UPDATE_FAILED]: 'Failed to update asset. Please try again.',
    [ErrorCode.DATABASE_CONNECTION_ERROR]: 'Database connection issue. Please try again in a moment.',
    [ErrorCode.DATABASE_QUERY_TIMEOUT]: 'Request timed out. Please try again with a simpler query.',
    [ErrorCode.DATABASE_WRITE_CONFLICT]: 'Data was modified. Please refresh and try again.',
    [ErrorCode.INVALID_INPUT]: 'Invalid input. Please check your request.',
    [ErrorCode.MISSING_REQUIRED_FIELD]: 'Required field is missing.',
    [ErrorCode.INVALID_FORMAT]: 'Invalid format. Please check your input.',
    [ErrorCode.UNAUTHORIZED]: 'Your session has expired. Please log in again.',
    [ErrorCode.FORBIDDEN]: "You don't have permission to perform this action.",
    [ErrorCode.TOKEN_EXPIRED]: 'Your session has expired. Please log in again.',
    [ErrorCode.EXTERNAL_SERVICE_ERROR]: 'External service error. Please try again.',
    [ErrorCode.EXTERNAL_SERVICE_TIMEOUT]: 'Service timeout. Please try again.',
    [ErrorCode.EXTERNAL_SERVICE_UNAVAILABLE]: 'External service is temporarily unavailable.',
    [ErrorCode.INTERNAL_ERROR]: 'An unexpected error occurred. Please try again later.',
    [ErrorCode.SERVICE_UNAVAILABLE]: 'Service is temporarily unavailable. Please try again.',
  };

  return messages[code] || 'An unexpected error occurred.';
}
```

### Step 2: Create Global Exception Filter

**File:** `local/services/digrc-asseet-service/src/common/filters/http-exception.filter.ts`

```typescript
import {
  ExceptionFilter,
  Catch,
  ArgumentsHost,
  HttpException,
  HttpStatus,
  Logger,
} from '@nestjs/common';
import { Request, Response } from 'express';
import { ApplicationException } from '../errors/application.exception';
import { ErrorCode, ErrorType } from '../errors/error-codes.enum';

@Catch()
export class GlobalExceptionFilter implements ExceptionFilter {
  private readonly logger = new Logger(GlobalExceptionFilter.name);

  catch(exception: unknown, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();
    const request = ctx.getRequest<Request>();

    let status = HttpStatus.INTERNAL_SERVER_ERROR;
    let errorResponse: any;

    if (exception instanceof ApplicationException) {
      status = exception.getStatus();
      errorResponse = exception.getResponse();
    } else if (exception instanceof HttpException) {
      status = exception.getStatus();
      const exceptionResponse = exception.getResponse();
      
      errorResponse = {
        success: false,
        error: {
          code: ErrorCode.INTERNAL_ERROR,
          message: typeof exceptionResponse === 'string' 
            ? exceptionResponse 
            : (exceptionResponse as any).message || 'An error occurred',
          type: ErrorType.INTERNAL_ERROR,
          retryable: false,
          userMessage: 'An unexpected error occurred. Please try again.',
        },
        data: null,
        timestamp: new Date().toISOString(),
      };
    } else {
      // Unknown error
      this.logger.error(
        `Unhandled exception: ${exception}`,
        exception instanceof Error ? exception.stack : undefined,
      );

      errorResponse = {
        success: false,
        error: {
          code: ErrorCode.INTERNAL_ERROR,
          message: exception instanceof Error ? exception.message : 'Unknown error',
          type: ErrorType.INTERNAL_ERROR,
          retryable: false,
          userMessage: 'An unexpected error occurred. Please try again later.',
        },
        data: null,
        timestamp: new Date().toISOString(),
      };
    }

    // Log error details
    this.logger.error(
      `Error ${status} on ${request.method} ${request.url}`,
      {
        statusCode: status,
        path: request.url,
        method: request.method,
        error: errorResponse.error,
        user: (request as any).user?.id,
      },
    );

    response.status(status).json(errorResponse);
  }
}
```

### Step 3: Update main.ts to Use Exception Filter

**File:** `local/services/digrc-asseet-service/src/main.ts`

```typescript
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';
import { ValidationPipe } from '@nestjs/common';
import { GlobalExceptionFilter } from './common/filters/http-exception.filter';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  
  app.enableCors();
  
  // Global exception filter
  app.useGlobalFilters(new GlobalExceptionFilter());
  
  // Global validation pipe with better error messages
  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      forbidNonWhitelisted: true,
      transform: true,
      transformOptions: {
        enableImplicitConversion: true,
      },
      exceptionFactory: (errors) => {
        const messages = errors.map(
          (error) =>
            `${Object.values(error.constraints || {}).join(', ')}`,
        );
        throw ApplicationException.validationError(messages.join('; '));
      },
    }),
  );
  
  await app.listen(process.env.ASSET_SERVICE_PORT ?? 9550);
}
bootstrap();
```

**Add import:**
```typescript
import { ApplicationException } from './common/errors/application.exception';
```

### Step 4: Update Assets Controller

**File:** `local/services/digrc-asseet-service/src/assets/assets.controller.ts`

**Replace existing error handling:**

```typescript
import { 
  Body, Controller, Delete, Get, HttpStatus, Logger, 
  Param, Patch, Post, Put, Query, Req, Res, UseGuards 
} from '@nestjs/common';
import { Request, Response } from 'express';
import { UserAuthRSA } from 'src/auth/global.guard';
import { BearerRequest } from 'src/auth/jwtHandler';
import { EtcService } from 'src/etc/etc.service';
import { MongodbService, MongoQueryBuilderService } from 'src/mongodb/mongodb.service';
import { AssetDto, AssetListDto, AssetSearchDto, PaginationDto } from './assets.models';
import { ApplicationException } from 'src/common/errors/application.exception';
import { ErrorCode } from 'src/common/errors/error-codes.enum';
import { v4 as uuidv4 } from 'uuid';

@UseGuards(UserAuthRSA)
@Controller('assets')
export class AssetsController {
  private readonly logger = new Logger(AssetsController.name);
  
  constructor(
    private readonly mongodb: MongodbService,
    private readonly queryBuilder: MongoQueryBuilderService,
    private readonly etc: EtcService,
  ) {}

  @Post('filter')
  async assetList(
    @Req() req: BearerRequest,
    @Body() body: AssetSearchDto,
    @Res() resp: Response,
    @Query() pagination: PaginationDto,
  ) {
    try {
      body.companyId = [req.jwtHeader.company_id];
      const { page, per_page } = pagination;

      // Validate pagination
      if (page < 1) {
        throw ApplicationException.validationError('Page must be greater than 0');
      }
      if (per_page < 1 || per_page > 100) {
        throw ApplicationException.validationError('Per page must be between 1 and 100');
      }

      const query = this.queryBuilder.buildAssetSearchQuery(body);

      // Add timeout handling
      const timeoutPromise = new Promise((_, reject) =>
        setTimeout(() => reject(new Error('Query timeout')), 30000),
      );

      const listPromise = this.mongodb
        .assetCollection<AssetDto>()
        .find(
          { ...query, status: { $gt: 0 } },
          {
            limit: per_page,
            skip: (page - 1) * per_page,
            projection: { _id: 0 },
            sort: { updatedAt: -1 },
          },
        )
        .toArray();

      const totalPromise = this.mongodb
        .assetCollection<AssetDto>()
        .countDocuments({ ...query, status: { $gt: 0 } });

      const [list, total] = await Promise.race([
        Promise.all([listPromise, totalPromise]),
        timeoutPromise,
      ]) as [AssetDto[], number];

      return resp.status(HttpStatus.OK).send(this.etc.CastResponse({ list, total }, null));
    } catch (error) {
      this.logger.error(`Error in assetList: ${error.message}`, error.stack);
      
      if (error instanceof ApplicationException) {
        throw error;
      }
      
      if (error.message === 'Query timeout') {
        throw ApplicationException.databaseError('Query timed out');
      }
      
      throw ApplicationException.databaseError(error.message || 'Database query failed');
    }
  }

  @Post()
  async addNewAsset(@Req() req: BearerRequest, @Body() body: AssetDto, @Res() res: Response) {
    try {
      // Validate required fields
      if (!body.name) {
        throw ApplicationException.validationError('Asset name is required');
      }

      const companyId = req.jwtHeader.company_id;
      body.companyId = companyId;
      body.createdAt = body.updatedAt = Date.now();
      body.status = 1;
      body.uuid = uuidv4();
      body.by = {
        email: req.jwtHeader.email,
        user_id: req.jwtHeader.uid,
        first_name: req.jwtHeader.first_name,
        last_name: req.jwtHeader.last_name,
      };

      // Check for duplicates if identifier is provided
      if (body.identifier) {
        const existing = await this.mongodb
          .assetCollection<AssetDto>()
          .findOne({ companyId, identifier: body.identifier, status: { $gt: 0 } });
        
        if (existing) {
          throw ApplicationException.duplicateAsset(body.identifier);
        }
      }

      const { acknowledged, insertedId } = await this.mongodb
        .assetCollection()
        .insertOne(body);

      if (!acknowledged) {
        throw ApplicationException.databaseError('Failed to create asset');
      }

      return res.status(HttpStatus.OK).json(this.etc.CastResponse({ ...body, _id: insertedId }, null));
    } catch (error) {
      this.logger.error(`Error in addNewAsset: ${error.message}`, error.stack);
      
      if (error instanceof ApplicationException) {
        throw error;
      }
      
      // Check for duplicate key error
      if (error.code === 11000) {
        throw ApplicationException.duplicateAsset(body.identifier || 'unknown');
      }
      
      throw ApplicationException.databaseError(error.message || 'Failed to create asset');
    }
  }

  @Post('/bulk')
  async addBulk(@Req() req: BearerRequest, @Body() body: AssetListDto, @Res() res: Response) {
    try {
      if (!body.list || body.list.length === 0) {
        throw ApplicationException.validationError('Asset list cannot be empty');
      }

      if (body.list.length > 100) {
        throw ApplicationException.validationError('Cannot insert more than 100 assets at once');
      }

      const companyId = req.jwtHeader.company_id;

      // Validate and prepare assets
      const assetsToInsert = body.list.map((item) => {
        if (!item.name) {
          throw ApplicationException.validationError('Asset name is required for all items');
        }

        return {
          ...item,
          companyId,
          createdAt: Date.now(),
          updatedAt: Date.now(),
          status: 1,
          uuid: uuidv4(),
          by: {
            email: req.jwtHeader.email,
            user_id: req.jwtHeader.uid,
            first_name: req.jwtHeader.first_name,
            last_name: req.jwtHeader.last_name,
          },
        };
      });

      const { acknowledged, insertedIds } = await this.mongodb
        .assetCollection()
        .insertMany(assetsToInsert);

      if (!acknowledged) {
        throw ApplicationException.databaseError('Failed to create assets');
      }

      return res.status(HttpStatus.OK).json(this.etc.CastResponse({ insertedIds }, null));
    } catch (error) {
      this.logger.error(`Error in addBulk: ${error.message}`, error.stack);
      
      if (error instanceof ApplicationException) {
        throw error;
      }
      
      throw ApplicationException.databaseError(error.message || 'Failed to create assets');
    }
  }

  @Patch('/:uuid')
  async update(
    @Req() req: BearerRequest,
    @Body() body: AssetDto,
    @Res() res: Response,
    @Param('uuid') assetId: string,
  ) {
    try {
      if (!assetId) {
        throw ApplicationException.validationError('Asset UUID is required');
      }

      const companyId = req.jwtHeader.company_id;

      const { acknowledged, modifiedCount } = await this.mongodb
        .assetCollection()
        .updateMany(
          { uuid: assetId, companyId },
          { $set: { ...body, updatedAt: Date.now() } },
        );

      if (!acknowledged) {
        throw ApplicationException.databaseError('Failed to update asset');
      }

      if (modifiedCount === 0) {
        throw ApplicationException.assetNotFound(assetId);
      }

      return res.status(HttpStatus.OK).json(this.etc.CastResponse(body, null));
    } catch (error) {
      this.logger.error(`Error in update: ${error.message}`, error.stack);
      
      if (error instanceof ApplicationException) {
        throw error;
      }
      
      throw ApplicationException.databaseError(error.message || 'Failed to update asset');
    }
  }

  @Delete()
  async remove(@Req() req: BearerRequest, @Body() body: AssetDto, @Res() res: Response) {
    try {
      const companyId = req.jwtHeader.company_id;
      body.companyId = companyId;

      if (Object.keys(body).length <= 1) {
        throw ApplicationException.validationError('Delete action must specify filter criteria');
      }

      const { acknowledged, modifiedCount } = await this.mongodb
        .assetCollection()
        .updateMany(
          { ...body, status: { $gt: 0 } },
          { $set: { status: -1, updatedAt: Date.now() } },
        );

      if (!acknowledged) {
        throw ApplicationException.databaseError('Failed to delete asset');
      }

      if (modifiedCount === 0) {
        throw ApplicationException.assetNotFound('specified criteria');
      }

      return res.status(HttpStatus.OK).json(this.etc.CastResponse({ deleted: modifiedCount }, null));
    } catch (error) {
      this.logger.error(`Error in remove: ${error.message}`, error.stack);
      
      if (error instanceof ApplicationException) {
        throw error;
      }
      
      throw ApplicationException.databaseError(error.message || 'Failed to delete asset');
    }
  }

  // Similar updates for other methods...
  // Update undoStatus, createTag, addTags, removeItem, getItems with similar error handling
}
```

### Step 5: Add MongoDB Connection Error Handling

**File:** `local/services/digrc-asseet-service/src/mongodb/mongodb.service.ts`

**Add connection error handling:**

```typescript
// In your MongoDB service, add connection health check
async healthCheck(): Promise<boolean> {
  try {
    await this.client.db().admin().ping();
    return true;
  } catch (error) {
    this.logger.error('MongoDB health check failed', error);
    return false;
  }
}
```

### Step 6: Update etc.service.ts Response Format

**File:** `local/services/digrc-asseet-service/src/etc/etc.service.ts`

```typescript
import { Injectable, Logger } from '@nestjs/common';
import { ResponseModel } from './etc.models';

@Injectable()
export class EtcService {
  private readonly logger = new Logger(EtcService.name);

  CastResponse(data: any, error: any): ResponseModel {
    if (error) {
      this.logger.debug('Response error', error);
    }
    return { data, error };
  }
}
```

### Step 7: Testing Checklist

- [ ] Test asset not found - should return 404 with proper error code
- [ ] Test validation errors - should return 400 with field-specific messages
- [ ] Test duplicate assets - should return 409 with conflict message
- [ ] Test database connection failure - should return 503 with retry info
- [ ] Test query timeout - should handle gracefully
- [ ] Test bulk insert limits - should validate and reject > 100 items
- [ ] Test authentication failures - should return 401
- [ ] Test authorization failures - should return 403

### Step 8: Add Request Logging Middleware (Optional)

**File:** `local/services/digrc-asseet-service/src/common/middleware/logging.middleware.ts`

```typescript
import { Injectable, NestMiddleware, Logger } from '@nestjs/common';
import { Request, Response, NextFunction } from 'express';

@Injectable()
export class LoggingMiddleware implements NestMiddleware {
  private readonly logger = new Logger('HTTP');

  use(req: Request, res: Response, next: NextFunction) {
    const { method, originalUrl, ip } = req;
    const startTime = Date.now();

    res.on('finish', () => {
      const { statusCode } = res;
      const duration = Date.now() - startTime;

      this.logger.log(
        `${method} ${originalUrl} ${statusCode} ${duration}ms - ${ip}`,
      );
    });

    next();
  }
}
```

## Summary

This implementation provides:
1. ✅ Comprehensive error codes and exception classes
2. ✅ Global exception filter
3. ✅ User-friendly error messages
4. ✅ Proper HTTP status codes
5. ✅ Database error handling
6. ✅ Validation error handling
7. ✅ Timeout handling
8. ✅ Duplicate detection
9. ✅ Proper logging

**Next Steps:**
- Implement changes step by step
- Test each endpoint
- Monitor error rates in production
- Adjust timeout values based on real-world usage

