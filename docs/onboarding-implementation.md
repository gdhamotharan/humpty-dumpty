# Tenant Onboarding Implementation

## Overview
Complete end-to-end tenant onboarding system that creates isolated organizations with admin users, provisions modules, and initializes communication channels.

## Backend API

### Endpoint: `POST /api/onboarding`
Creates a new tenant organization with the following:
- Organization record with company details and settings
- Admin role with full permissions
- Admin user account (if credentials provided)
- Default communication channels (General, Operations, Announcements)

**Request Body:**
```json
{
  "tenant": {
    "company": "Acme Corp",
    "industry": "pharmaceutical",
    "size": "500-1000",
    "revenue": "$50M-$100M",
    "industryModels": ["gmp-compliance"],
    "locations": [
      {
        "type": "headquarters",
        "name": "Main HQ",
        "address": "123 Main St, New York, NY"
      }
    ],
    "modules": ["inventory", "production", "qa"],
    "aiPreferences": {
      "automationLevel": "balanced",
      "dataPrivacy": "isolated",
      "learningMode": "continuous",
      "modelDeployment": "dedicated",
      "computeLocation": "us-east"
    }
  },
  "admin": {
    "email": "admin@acmecorp.com",
    "password": "SecurePassword123!",
    "name": "Admin User"
  }
}
```

**Response (201 Created):**
```json
{
  "success": true,
  "organization": {
    "id": "clx...",
    "name": "Acme Corp"
  },
  "admin": {
    "id": "clx...",
    "email": "admin@acmecorp.com",
    "name": "Admin User"
  },
  "message": "Tenant onboarding completed successfully. Welcome to Daybooks!"
}
```

**Error Responses:**
- `400` - Missing required fields
- `409` - Organization already exists
- `500` - Server error

### Endpoint: `GET /api/onboarding/check/:slug`
Check if an organization name is available.

**Response:**
```json
{
  "available": true,
  "slug": "acme-corp"
}
```

## Frontend Integration

### ModelProvisioningStep Component
Updated to:
1. Call the backend API with tenant data
2. Show real-time provisioning progress
3. Display success/error states
4. Enable "Launch Platform" button only after successful provisioning
5. Handle API errors gracefully with user-friendly messages

### Key Features:
- **Progress Tracking**: Visual progress bar and step-by-step status
- **Error Handling**: Displays specific error messages from the API
- **Success State**: Shows deployment details including org ID and modules
- **Disabled State**: Launch button disabled until provisioning completes

### Usage in Onboarding Flow:
```tsx
<ModelProvisioningStep 
  data={tenantData} 
  onComplete={handleProvisioningComplete} 
/>
```

## E2E Test Coverage

### Test Suite: `apps/web/tests/onboarding.spec.ts`

**Tests Included:**
1. **Full Onboarding Flow** - Exercises all 5 steps and verifies tenant creation
2. **Validation** - Ensures incomplete forms are caught
3. **Navigation** - Tests back button and data persistence
4. **Progress Indicator** - Verifies UI shows current step
5. **Error Handling** - Mocks API errors and verifies graceful failure
6. **API Integration** - Direct tests of backend endpoints
7. **Duplicate Prevention** - Verifies rejection of duplicate organizations

### Running Tests:
```bash
# Run all e2e tests
pnpm --filter @daybooks/web test:e2e

# Run only onboarding tests
pnpm --filter @daybooks/web test:e2e -- --grep "Onboarding"
```

## Database Schema Changes
No schema changes required - uses existing models:
- `Organization` - stores company details in `settings` JSON field
- `User` - admin user with `roleId` reference
- `Role` - permissions for admin users
- `CommsChannel` - default communication channels

## Environment Variables Required
```env
DATABASE_URL=postgresql://user:pass@localhost:5432/db
NEXT_PUBLIC_API_URL=http://localhost:4000
```

## Security Considerations
1. **Password Hashing**: Uses bcrypt with cost factor of 10
2. **Data Isolation**: Each org gets isolated `settings` JSON blob
3. **Validation**: Backend validates all required fields
4. **Duplicate Prevention**: Checks for existing org before creation
5. **Error Messages**: Generic errors to prevent information disclosure

## Future Enhancements
- [ ] Queue async jobs for AI model deployment
- [ ] Send welcome email to admin user
- [ ] Add organization code/slug uniqueness constraint to schema
- [ ] Implement module-specific initialization logic
- [ ] Add webhook notifications for onboarding events
- [ ] Create audit trail for onboarding activities
- [ ] Add rollback mechanism for failed provisioning

## Files Changed/Created

### Backend
- `backend/src/routes/onboarding.routes.ts` - New onboarding API endpoint
- `backend/src/app.ts` - Registered onboarding routes

### Frontend
- `apps/web/app/onboarding/components/ModelProvisioningStep.tsx` - Updated to call API
- `apps/web/app/onboarding/page.tsx` - Updated to handle completion callback
- `apps/web/app/onboarding/types.ts` - Existing types (no changes needed)

### Testing
- `apps/web/tests/onboarding.spec.ts` - New comprehensive e2e test suite

## Testing the Flow

### Manual Testing Steps:
1. Start the backend: `pnpm --filter @daybooks/backend dev`
2. Start the web app: `pnpm --filter @daybooks/web dev`
3. Navigate to `http://localhost:3000/onboarding`
4. Fill in company profile (Step 1)
5. Select industry and add location (Step 2)
6. Choose modules (Step 3)
7. Configure AI preferences (Step 4)
8. Watch provisioning complete (Step 5)
9. Click "Launch Daybooks Platform" to redirect to dashboard

### Verification:
```sql
-- Check organization was created
SELECT * FROM "Organization" WHERE name LIKE '%Test%';

-- Check admin user was created
SELECT * FROM "User" WHERE email LIKE '%admin%';

-- Check channels were created
SELECT * FROM "CommsChannel" WHERE "organizationId" = '<org-id>';
```
