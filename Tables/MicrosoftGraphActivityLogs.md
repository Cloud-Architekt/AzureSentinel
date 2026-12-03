# Microsoft Graph Activity Logs

| | [MicrosoftGraphActivityLogs](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/microsoftgraphactivitylogs)<br>(Entra Diagnostic) | [GraphAPIAuditEvents](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-graphapiauditevents-table)<br>(XDR Advanced Hunting) |
| :--- | :--- | :--- |
| **General** | | |
| Billable | Yes | No |
| Retention | from 30 days (Analytics tier) up to 12 years (data lake tier) | 30 days (fixed) |
| **Timestamp** | | |
| TimeGenerated | ✅ Yes | ✅ Yes |
| Timestamp | ❌ No | ✅ Yes |
| **Authorization** (from token claim) | | |
| Roles | ✅ Yes | ❌ No |
| Scopes | ✅ Yes | ✅ Yes |
| Wids (Directory Roles) | ✅ Yes | ❌ No |
| ATContent | ✅ Yes | ❌ No |
| ATContentH | ✅ Yes | ❌ No |
| ATContentP | ✅ Yes | ❌ No |
| ConditionalAccessStatus | ✅ Yes | ❌ No |
| **Authentication details** | | |
| ClientAuthMethod (Credential Type) | ✅ Yes | ❌ No |
| SessionId | ✅ Yes | ❌ No |
| SignInActivityId | ✅ Yes | ❌ No |
| UniqueTokenId / UniqueTokenIdentifier | ✅ Yes | ✅ Yes |
| TokenIssuedAt | ✅ Yes | ❌ No |
| IdentityProvider | ✅ Yes | ✅ Yes |
| AadTenantId | ✅ Yes | ❌ No |
| **Caller details** | | |
| UserId / AccountObjectId | ✅ Yes | ✅ Yes  |
| ServicePrincipalId | ✅ Yes | ✅ Yes |
| DeviceId | ✅ Yes | ❌ No |
| IPAddress / IpAddress | ✅ Yes | ✅ Yes |
| Location | ✅ Yes | ✅ Yes |
| UserAgent | ✅ Yes | ❌ No |
| **Graph Activity** | | |
| ApiVersion | ✅ Yes | ✅ Yes |
| AppId / ApplicationId | ✅ Yes  | ✅ Yes |
| ClientRequestId | ✅ Yes | ✅ Yes |
| OperationId | ✅ Yes | ✅ Yes |
| RequestId | ✅ Yes | ✅ Yes |
| ReportId | ❌ No | ✅ Yes |
| RequestMethod | ✅ Yes | ✅ Yes |
| RequestUri | ✅ Yes | ✅ Yes |
| DurationMs | ✅ Yes | ❌ No |
| RequestDuration | ❌ No | ✅ Yes |
| ResponseStatusCode | ✅ Yes | ✅ Yes |
| ResponseSizeBytes | ✅ Yes | ❌ No |
| ResponseSize | ❌ No | ✅ Yes |
| TargetWorkload (Target Workload Namespace) | ❌ No | ✅ Yes |
| EntityType | ❌ No | ✅ Yes |
| **Logging detail** | | |
| TenantId | ✅ Yes | ✅ Yes |
| SourceSystem | ✅ Yes | ✅ Yes |
| Type | ✅ Yes | ✅ Yes |
| | | |
| **color legend** | | |
| | ✅ Available | |
| | ⚠️ Present in the schema, but the value is empty | |
| | ❌ Not available | |
