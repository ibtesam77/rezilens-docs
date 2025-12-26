# Asset Management Module - Developer Manual

## Overview

### Purpose
The Asset Management module handles tracking, maintenance, and lifecycle management of company assets including hardware, software licenses, equipment, and other valuable resources.

### Key Features
- Asset registration and tracking
- Maintenance scheduling and history
- Asset assignment to employees
- Depreciation calculations
- Audit trails and reporting
- QR code generation for physical assets

### Module Structure
```
src/
├── modules/
│   └── asset-management/
│       ├── components/          # React components
│       ├── pages/              # Page components
│       ├── services/           # API services
│       ├── hooks/              # Custom React hooks
│       ├── store/              # State management
│       ├── types/              # TypeScript types
│       ├── utils/              # Utility functions
│       ├── constants/          # Module constants
│       └── tests/              # Test files
```

---

## Architecture


### Data Flow
```
User Action → Component → Hook/Service → API Call → Database
                    ↓
State Update ← RTK Query Cache ← API Response ← Database Response
```

---

## Database Schema

### Core Tables

#### `assets`
```sql
CREATE TABLE assets (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  asset_tag VARCHAR(50) UNIQUE NOT NULL,
  name VARCHAR(255) NOT NULL,
  description TEXT,
  category_id UUID REFERENCES asset_categories(id),
  status asset_status NOT NULL DEFAULT 'active',
  purchase_date DATE,
  purchase_cost DECIMAL(12,2),
  current_value DECIMAL(12,2),
  location_id UUID REFERENCES locations(id),
  assigned_to UUID REFERENCES users(id),
  warranty_end_date DATE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  created_by UUID REFERENCES users(id) NOT NULL
);
```

#### `asset_categories`
```sql
CREATE TABLE asset_categories (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(100) NOT NULL,
  description TEXT,
  depreciation_rate DECIMAL(5,2),
  parent_id UUID REFERENCES asset_categories(id)
);
```

#### `maintenance_records`
```sql
CREATE TABLE maintenance_records (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  asset_id UUID REFERENCES assets(id) NOT NULL,
  maintenance_type maintenance_type NOT NULL,
  description TEXT NOT NULL,
  cost DECIMAL(10,2),
  performed_by VARCHAR(255),
  performed_at TIMESTAMP WITH TIME ZONE NOT NULL,
  next_maintenance_date DATE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### Enums
```sql
CREATE TYPE asset_status AS ENUM ('active', 'inactive', 'maintenance', 'retired', 'lost');
CREATE TYPE maintenance_type AS ENUM ('preventive', 'corrective', 'inspection', 'upgrade');
```

---

## API Reference

### Base URL
```
/api/v1/assets
```

### Endpoints

#### Assets

**GET /api/v1/assets**
```typescript
interface GetAssetsQuery {
  page?: number;
  limit?: number;
  status?: AssetStatus[];
  category_id?: string;
  location_id?: string;
  assigned_to?: string;
  search?: string;
  sort_by?: 'name' | 'created_at' | 'purchase_date';
  sort_order?: 'asc' | 'desc';
}

interface GetAssetsResponse {
  data: Asset[];
  pagination: {
    page: number;
    limit: number;
    total: number;
    total_pages: number;
  };
}
```

**POST /api/v1/assets**
```typescript
interface CreateAssetRequest {
  asset_tag: string;
  name: string;
  description?: string;
  category_id: string;
  purchase_date?: string;
  purchase_cost?: number;
  location_id?: string;
  warranty_end_date?: string;
}

interface CreateAssetResponse {
  data: Asset;
  message: string;
}
```

**PUT /api/v1/assets/:id**
```typescript
interface UpdateAssetRequest extends Partial<CreateAssetRequest> {
  status?: AssetStatus;
  current_value?: number;
  assigned_to?: string;
}
```

**DELETE /api/v1/assets/:id**
```typescript
interface DeleteAssetResponse {
  message: string;
}
```


## Frontend Components

### Core Components

#### `AssetList.tsx`
```typescript
interface AssetListProps {
  filters?: AssetFilters;
  onAssetSelect?: (asset: Asset) => void;
  selectable?: boolean;
  showActions?: boolean;
}

const AssetList: React.FC<AssetListProps> = ({ filters, onAssetSelect, selectable, showActions }) => {
  // Implementation
};
```

#### `AssetForm.tsx`
```typescript
interface AssetFormProps {
  asset?: Asset; // For editing
  onSubmit: (data: CreateAssetRequest) => Promise<void>;
  onCancel: () => void;
  loading?: boolean;
}

const AssetForm: React.FC<AssetFormProps> = ({ asset, onSubmit, onCancel, loading }) => {
  // Uses React Hook Form with Yup validation
};
```

#### `AssetCard.tsx`
```typescript
interface AssetCardProps {
  asset: Asset;
  showActions?: boolean;
  onEdit?: (asset: Asset) => void;
  onDelete?: (asset: Asset) => void;
  onAssign?: (asset: Asset) => void;
}
```

### Page Components

#### `AssetsPage.tsx`
Main page component that orchestrates the asset management interface:
- Asset list with filters
- Search functionality
- Bulk actions
- Export capabilities

#### `AssetDetailPage.tsx`
Detailed view of a single asset including:
- Asset information
- Maintenance history
- Assignment history
- Documents and images

### Shared Components

#### `StatusBadge.tsx`
```typescript
interface StatusBadgeProps {
  status: AssetStatus;
  size?: 'sm' | 'md' | 'lg';
}
```

#### `QRCodeGenerator.tsx`
```typescript
interface QRCodeGeneratorProps {
  asset: Asset;
  size?: number;
  downloadable?: boolean;
}
```

---

## Services & Utils

### API Service

#### `assetService.ts`
```typescript
class AssetService {
  private baseUrl = '/api/v1/assets';

  async getAssets(query: GetAssetsQuery): Promise<GetAssetsResponse> {
    // Implementation with error handling
  }

  async createAsset(data: CreateAssetRequest): Promise<Asset> {
    // Implementation
  }

  async updateAsset(id: string, data: UpdateAssetRequest): Promise<Asset> {
    // Implementation
  }

  async deleteAsset(id: string): Promise<void> {
    // Implementation
  }

  async uploadAssetImage(id: string, file: File): Promise<string> {
    // Implementation
  }
}

export const assetService = new AssetService();
```



## State Management

### Redux Store Structure

#### `assetSlice.ts`
```typescript
interface AssetState {
  assets: Asset[];
  selectedAsset: Asset | null;
  filters: AssetFilters;
  loading: boolean;
  error: string | null;
  pagination: Pagination;
}

const assetSlice = createSlice({
  name: 'assets',
  initialState,
  reducers: {
    setFilters: (state, action) => {
      state.filters = action.payload;
    },
    setSelectedAsset: (state, action) => {
      state.selectedAsset = action.payload;
    },
    clearError: (state) => {
      state.error = null;
    },
  },
});
```


### Common Issues

#### 1. Asset Tag Duplication
**Problem**: Users getting validation errors for unique asset tags
**Solution**:
- Check database constraints
- Verify frontend validation logic
- Consider auto-generating asset tags

#### 2. File Upload Failures
**Problem**: Asset images/documents not uploading
**Checklist**:
- Verify file size limits
- Check allowed file types
- Confirm S3 bucket permissions
- Validate upload endpoint

#### 3. Permission Issues
**Problem**: Users can't access certain asset features
**Debug Steps**:
1. Check user roles in database
2. Verify permission mapping
3. Clear browser cache/tokens
4. Check API response headers

#### 4. Performance Issues
**Problem**: Asset list loading slowly
**Optimization**:
- Implement pagination
- Add database indexes
- Use virtual scrolling for large lists
- Optimize API queries

## Changelog

### Version 2.1.0
- Added asset transfer functionality
- Implemented QR code generation
- Enhanced search filters
- Performance optimizations

### Version 2.0.0
- Complete UI/UX redesign
- Migration to React 18
- RTK Query integration
- Enhanced mobile support

### Version 1.0.0
- Initial release
- Basic CRUD operations
- Asset categorization
- Maintenance tracking

---

## Contributing

When contributing to this module:

1. Follow the established patterns and conventions
2. Write comprehensive tests for new features
3. Update this documentation
4. Ensure all TypeScript types are properly defined
5. Follow the PR template requirements
6. Consider backward compatibility

---

**Last Updated**: August 2025  
**Module Version**: 2.1.0  
**Maintained By**: Development Team