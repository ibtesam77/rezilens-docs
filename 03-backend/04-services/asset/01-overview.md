# Asset Module Overview

The **Asset Module** acts as a bridge between external asset services and our internal GRC platform.  
It connects to other asset systems via workflow management tools, retrieves relevant asset data, and stores only the necessary information in our database for risk management and GRC operations.

Key points:
- Integrates with external asset services to gather asset information.
- Keeps only essential data needed for risk assessment, compliance, and reporting.
- Designed to be modular: the module can be used standalone or as part of the broader GRC ecosystem.
- Supports dynamic asset fields, geospatial data, and integration with charts and reports.

### Example External Tools
Some examples of external systems the Asset Module can connect to include:
- **CMDB Tools** (e.g., ServiceNow, Device42) for IT asset tracking.
- **Cloud Asset Management** (e.g., AWS Config, Azure Resource Graph) for cloud resources.
- **IoT / Industrial Asset Systems** (e.g., PTC ThingWorx, Siemens MindSphere) for manufacturing or field devices.
- **Excel or CSV-based Legacy Systems** for ad-hoc imports.

This approach ensures that risk and compliance teams have streamlined access to critical asset data without duplicating unnecessary details from external systems.
