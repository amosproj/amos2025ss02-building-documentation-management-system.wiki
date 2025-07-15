# Database Schema

This page documents the database schema and relationships for the Bit&Beam system.

## Overview

Bit&Beam uses a PostgreSQL database with a multi-tenant structure. The schema is designed around these key concepts:

1. **Organizations** - Top-level tenant isolation
2. **Users** - System users with role-based permissions
3. **Buildings** - Organizational structures for documents
4. **Documents** - Core document records with metadata
5. **Categories** - Classification taxonomy for documents

## Entity Relationship Diagram

```
┌───────────────┐     ┌───────────────┐     ┌───────────────┐
│               │     │               │     │               │
│  Organization │◄────┤     User      │     │   Building    │
│               │1    │               │     │               │
└───────┬───────┘     └───────────────┘     └───────┬───────┘
        │                                           │
        │1                                          │1
        │                                           │
        │                 ┌───────────────┐         │
        │                 │               │         │
        └────────────────►│   Document    │◄────────┘
                          │               │
                          └───────┬───────┘
                                  │
                                  │
                                  │
                          ┌───────▼───────┐
                          │               │
                          │   Category    │
                          │               │
                          └───────────────┘
```

## Table Definitions

### Organizations

The `Organizations` table defines tenant boundaries in the multi-tenant architecture:

```sql
CREATE TABLE "Organizations" (
    "Id" SERIAL PRIMARY KEY,
    "Name" VARCHAR(100) NOT NULL,
    "CreatedAt" TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    "UpdatedAt" TIMESTAMP NULL
);
```

**Key Fields**:
- `Id` - Unique identifier
- `Name` - Organization display name

### Users

The `Users` table stores user accounts:

```sql
CREATE TABLE "Users" (
    "Id" SERIAL PRIMARY KEY,
    "OrganizationId" INTEGER NOT NULL REFERENCES "Organizations"("Id"),
    "Email" VARCHAR(100) NOT NULL,
    "PasswordHash" VARCHAR(100) NOT NULL,
    "FirstName" VARCHAR(50) NULL,
    "LastName" VARCHAR(50) NULL,
    "Role" VARCHAR(20) NOT NULL DEFAULT 'User',
    "CreatedAt" TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    "UpdatedAt" TIMESTAMP NULL,
    CONSTRAINT "UQ_Users_Email" UNIQUE ("Email")
);
```

**Key Fields**:
- `Id` - Unique identifier
- `OrganizationId` - Foreign key to organization
- `Email` - User email (unique)
- `PasswordHash` - Hashed user password
- `Role` - User role (Admin, User)

### Buildings

The `Buildings` table organizes documents into logical structures:

```sql
CREATE TABLE "Buildings" (
    "Id" SERIAL PRIMARY KEY,
    "OrganizationId" INTEGER NOT NULL REFERENCES "Organizations"("Id"),
    "Name" VARCHAR(100) NOT NULL,
    "Address" VARCHAR(200) NULL,
    "City" VARCHAR(100) NULL,
    "PostalCode" VARCHAR(20) NULL,
    "Country" VARCHAR(50) NULL,
    "Description" TEXT NULL,
    "CreatedAt" TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    "UpdatedAt" TIMESTAMP NULL
);
```

**Key Fields**:
- `Id` - Unique identifier
- `OrganizationId` - Foreign key to organization
- `Name` - Building name
- `Address` - Physical address

### Categories

The `Categories` table defines document classification types:

```sql
CREATE TABLE "Categories" (
    "Id" SERIAL PRIMARY KEY,
    "Name" VARCHAR(100) NOT NULL,
    "Description" TEXT NULL,
    "CreatedAt" TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    "UpdatedAt" TIMESTAMP NULL,
    CONSTRAINT "UQ_Categories_Name" UNIQUE ("Name")
);
```

**Key Fields**:
- `Id` - Unique identifier
- `Name` - Category name (unique)
- `Description` - Category description

### Documents

The `Documents` table stores metadata about uploaded files:

```sql
CREATE TABLE "Documents" (
    "Id" SERIAL PRIMARY KEY,
    "OrganizationId" INTEGER NOT NULL REFERENCES "Organizations"("Id"),
    "BuildingId" INTEGER NULL REFERENCES "Buildings"("Id"),
    "CategoryId" INTEGER NULL REFERENCES "Categories"("Id"),
    "FileName" VARCHAR(255) NOT NULL,
    "StoragePath" VARCHAR(500) NOT NULL,
    "MimeType" VARCHAR(100) NOT NULL,
    "FileSize" BIGINT NOT NULL,
    "ExtractedText" TEXT NULL,
    "OcrApplied" BOOLEAN NOT NULL DEFAULT FALSE,
    "MetadataJson" JSONB NULL,
    "UploadedById" INTEGER NOT NULL REFERENCES "Users"("Id"),
    "CreatedAt" TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    "UpdatedAt" TIMESTAMP NULL
);
```

**Key Fields**:
- `Id` - Unique identifier
- `OrganizationId` - Foreign key to organization (tenant isolation)
- `BuildingId` - Foreign key to associated building (optional)
- `CategoryId` - Foreign key to document category (optional)
- `FileName` - Original uploaded file name
- `StoragePath` - Path to stored file in filesystem
- `MimeType` - File content type
- `FileSize` - Size in bytes
- `ExtractedText` - Text content from OCR/extraction
- `OcrApplied` - Whether OCR was applied to the document
- `MetadataJson` - JSON structure with extracted metadata
- `UploadedById` - User who uploaded the document

## Indexes

The following indexes optimize performance:

### Document Search Indexes

```sql
-- Full-text search index on extracted text
CREATE INDEX "IX_Documents_ExtractedText_GIN" ON "Documents" USING GIN (to_tsvector('english', "ExtractedText"));

-- Index for BuildingId lookups
CREATE INDEX "IX_Documents_BuildingId" ON "Documents" ("BuildingId");

-- Index for CategoryId lookups
CREATE INDEX "IX_Documents_CategoryId" ON "Documents" ("CategoryId");

-- Combined index for organization filtering with other criteria
CREATE INDEX "IX_Documents_OrgBuildingCategory" ON "Documents" ("OrganizationId", "BuildingId", "CategoryId");

-- JSONB index for metadata queries
CREATE INDEX "IX_Documents_MetadataJson" ON "Documents" USING GIN ("MetadataJson");
```

### Organization Filtering

```sql
-- Organizations need to be filtered quickly for multi-tenant operations
CREATE INDEX "IX_Users_OrganizationId" ON "Users" ("OrganizationId");
CREATE INDEX "IX_Buildings_OrganizationId" ON "Buildings" ("OrganizationId");
```

## Multi-Tenant Isolation

Data isolation is enforced at multiple levels:

1. **Application Level** - Through Entity Framework global query filters:
```csharp
modelBuilder.Entity<Document>()
    .HasQueryFilter(d => d.OrganizationId == _tenantProvider.GetOrganizationId());
```

2. **Database Level** - Through Row Level Security policies:
```sql
ALTER TABLE "Documents" ENABLE ROW LEVEL SECURITY;

CREATE POLICY documents_isolation_policy ON "Documents"
    USING (("OrganizationId" = current_setting('app.tenant_id')::integer));
```

3. **API Level** - Through JWT claims validation in controllers

## Document Metadata Structure

The `MetadataJson` column uses PostgreSQL's JSONB type to store flexible metadata. Example structure:

```json
{
  "documentDate": "2025-03-15",
  "expiryDate": "2030-03-15",
  "authors": ["John Smith", "Jane Doe"],
  "energyEfficiencyClass": "A",
  "buildingArea": 2500,
  "customFields": {
    "permitNumber": "BP-2025-0042",
    "issuingAuthority": "City Planning Department"
  }
}
```

## Migrations

Database migrations are managed through Entity Framework Core:

1. **Creation**:
```bash
dotnet ef migrations add <MigrationName>
```

2. **Application**:
```bash
dotnet ef database update
```

3. **Rollback**:
```bash
dotnet ef database update <PreviousMigrationName>
```

All migrations are stored in the `backend/src/Migrations` directory.

## Query Performance

For optimal query performance:

1. **Always filter by OrganizationId first** - This is critical for multi-tenant isolation
2. **Use full-text search** - For searching document content
3. **Index appropriately** - When adding new query patterns

Example of efficient document search:

```sql
SELECT d.* FROM "Documents" d
WHERE d."OrganizationId" = @organizationId
  AND (d."BuildingId" = @buildingId OR @buildingId IS NULL)
  AND (d."CategoryId" = @categoryId OR @categoryId IS NULL)
  AND (to_tsvector('english', d."ExtractedText") @@ plainto_tsquery('english', @searchTerm)
       OR @searchTerm IS NULL)
ORDER BY d."CreatedAt" DESC
LIMIT 100 OFFSET 0;
```

## Data Security

1. **Password Storage** - Passwords are stored using BCrypt hashing
2. **Sensitive Metadata** - Should be encrypted if needed
3. **Document Content** - Text extraction is stored in the database, original files on disk

## Backup and Recovery

Regular database backups should be configured:

```bash
# Daily backup script
pg_dump -U bitandbeam bitandbeam > /backups/bitandbeam-$(date +%Y%m%d).sql
```

## Performance Considerations

1. **Document Text Storage** - Large text fields impact database size
2. **JSON Query Performance** - Complex JSONB queries can be expensive
3. **Connection Pooling** - Configure appropriate connection pooling

## Resources

- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Entity Framework Core](https://docs.microsoft.com/en-us/ef/core/)
- [JSON in PostgreSQL](https://www.postgresql.org/docs/current/datatype-json.html)
