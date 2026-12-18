# Automated Employee Leave Request Approval Workflow

An event-driven, low-code HR automation project using **Microsoft Power Automate, Microsoft Forms, SharePoint Online, and Microsoft Approvals**.

## Project overview

The project automates employee leave request processing, replacing manual request tracking with a structured approval workflow. Employees submit leave requests through Microsoft Forms, Power Automate captures the response and creates a SharePoint record, and a designated approver reviews the request. The same SharePoint record is then updated with the approval decision.

## Business objectives

- Reduce manual administrative work in the leave approval process.
- Centralize employee leave requests in SharePoint Online.
- Standardize the approval and rejection process.
- Provide visibility into pending, approved, and rejected requests.
- Improve consistency and traceability of leave request records.

## Technology stack

| Technology | Purpose |
| --- | --- |
| Microsoft Forms | Collect employee leave request information |
| Microsoft Power Automate | Orchestrate the event-driven workflow and conditional logic |
| SharePoint Online | Store request details and maintain approval status |
| Microsoft Approvals | Route requests to a designated approver and capture decisions |

## Solution architecture

```mermaid
flowchart TD
    A["Employee submits Microsoft Forms request"] --> B["Power Automate: Get response details"]
    B --> C["SharePoint: Create item — Pending"]
    C --> D["Microsoft Approvals: Start and wait for approval"]
    D --> E{"Outcome = Approve?"}
    E -->|Yes| F["SharePoint: Update same item — Approved"]
    E -->|No| G["SharePoint: Update same item — Rejected"]
```

## End-to-end workflow

1. **Request submission:** An employee submits a leave request in Microsoft Forms.
2. **Trigger:** Power Automate detects the new response.
3. **Data retrieval:** The flow retrieves the form answers using the response ID.
4. **Record creation:** A SharePoint item is created with an initial status of `Pending`.
5. **Approval:** The flow sends an approval request to the configured approver, including the employee details, department, leave dates, leave type, and reason. Approval notifications and reassignment are enabled.
6. **Decision:** A condition evaluates whether the returned approval outcome equals `Approve`.
7. **Status update:** The appropriate branch updates the original SharePoint item to `Approved` or `Rejected`, using the item ID returned during record creation.

## SharePoint data model

| Field | Suggested SharePoint column type | Purpose |
| --- | --- | --- |
| Title | Single line of text | Form response ID and employee name |
| EmployeeID | Single line of text | Employee identifier |
| EmployeeName | Single line of text | Employee's name |
| Department | Choice | Employee's department |
| LeaveStartDate | Date and time | Requested start date |
| LeaveEndDate | Date and time | Requested end date |
| TypeofLeave | Choice | Category of leave |
| Reason | Multiple lines of text | Reason for the request |
| Status | Choice | Pending, Approved, Rejected |

The column types above are suggested for recreating the list; the export references an existing SharePoint list rather than providing its full schema.

## Key implementation concepts

- **Event-driven automation:** The workflow starts when a new form response is submitted.
- **Connector integration:** Microsoft Forms, SharePoint Online, and Microsoft Approvals exchange data through Power Automate.
- **Dynamic content:** Values collected from the form are mapped to SharePoint columns and approval details.
- **Conditional branching:** Approval outcomes determine which update action runs.
- **Record correlation:** Both branches use the original SharePoint item ID to avoid creating a second request record during status updates.
- **Centralized status tracking:** Requests move from Pending to Approved or Rejected.

## Example use case

Illustrative test data:

| Employee ID | Department | Leave type | Initial status | Approval outcome | Final status |
| --- | --- | --- | --- | --- | --- |
| EMP001 | IT | Annual Leave | Pending | Approve | Approved |
| EMP002 | Finance | Personal Leave | Pending | Reject | Rejected |

## Setup and configuration

### Prerequisites

- A Microsoft account with access to Power Automate, Microsoft Forms, SharePoint Online, and Approvals.
- Permission to create or edit an appropriate SharePoint list and configure connector connections.
- Access to a leave request form and an authorized approver.

### Recreate the workflow in your environment

1. Create the employee leave request form with the relevant questions.
2. Create a SharePoint list with matching columns and status choices.
3. Import the exported Power Automate package as a new flow in your environment.
4. Configure the Microsoft Forms, SharePoint Online, and Approvals connections.
5. Select your form in both the trigger and the Get response details action; remap the dynamic form answers.
6. Select your SharePoint site and list in Create item and both Update item actions; verify the field mappings.
7. Replace the configured approver with an authorized person in your organization.
8. Save the flow and submit test requests for both approval outcomes.

The ZIP is a flow export, not a complete Microsoft Forms or SharePoint deployment. Forms, lists, connections, and approvers must be configured for the destination environment.

## Validation checklist

| Test | Expected result |
| --- | --- |
| Submit a valid request | A new SharePoint record is created with Pending status |
| Review approval request | The approver receives the configured request details |
| Approve a request | The original SharePoint record changes to Approved |
| Reject a request | The original SharePoint record changes to Rejected |
| Verify item ID | Both decision branches update the original record |
| Check a failed or timed-out approval | Investigate the run history; the record may remain Pending |

These are recommended tests, not recorded execution results.

## Expected business benefits

- Less manual follow-up and data entry for HR teams.
- Consistent handling of leave approvals.
- Faster access to request status and history.
- A foundation for operational reporting and future workflow enhancements.

## Future enhancements

- Dynamic manager assignment by employee or department.
- Employee email notifications for approval and rejection outcomes.
- Approval reminders, escalation rules, and timeout handling.
- Validation of leave dates and available leave balances.
- Duplicate-submission prevention and structured error logging.
- Power BI dashboard for leave trends, approval turnaround time, and department-level metrics.
- Role-based access and appropriate retention policies for employee information.

These enhancements are not implemented in the supplied flow.

## Repository contents

The supplied Power Automate ZIP export includes:

```text
AutomatedLeaveRequestApprovalWorkflowwithPowerAutomate_20251106223858.zip
├── manifest.json
└── Microsoft.Flow/
    └── flows/
        ├── manifest.json
        └── <flow-id>/
            ├── definition.json
            ├── apisMap.json
            └── connectionsMap.json
```

**Important before publishing:** The original export contains environment-specific identifiers, a personal SharePoint URL, and an approver email address. Remove or replace identifying information before uploading the package to a public GitHub repository. Never publish real employee leave information, authentication credentials, or confidential organizational details.

## LinkedIn project summary

Designed an automated employee leave request approval workflow using Microsoft Power Automate, Microsoft Forms, SharePoint Online, and Microsoft Approvals. The solution captures employee requests, creates centralized tracking records, routes approvals to a designated approver, and automatically updates request statuses based on approval decisions.

**Skills demonstrated:** Business Process Automation · Microsoft Power Platform · Workflow Automation · SharePoint Online · Microsoft Forms · Approval Workflows · Conditional Logic · Low-Code Development

