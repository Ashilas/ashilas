# BPMN Submission – Three Scenarios

## Files
1. `scenario1_employee_leave.bpmn` – Employee Leave Approval
2. `scenario2_online_purchase.bpmn` – Online Purchase Order Processing
3. `scenario3_it_service_request.bpmn` – IT Service Request

The models use BPMN 2.0 basic building blocks:
- Start Events
- Tasks
- Exclusive Gateways (XOR)
- Sequence Flows
- End Events

## Scenario 1 – Employee Leave Approval
The process starts when an employee submits a leave request. The HR system checks the leave balance. If the balance is insufficient, an insufficient-balance notification is sent and the process ends. If sufficient, the request goes to the manager. The manager's decision creates two paths: approval updates the leave balance and sends an approval notification; rejection sends a rejection notification. Each path ends after the notification.

## Scenario 2 – Online Purchase Order Processing
The process starts when a customer places an order. Product availability is checked. An unavailable product leads to an out-of-stock notification and an end event. If available, payment is processed. A failed payment sends a payment-failure notification and ends the process. A successful payment confirms the order, prepares the product, ships it, sends shipping confirmation, and ends successfully.

## Scenario 3 – IT Service Request
The process starts when an employee reports an IT problem and submits a support request. The help desk registers the request and checks severity. Low-severity requests are assigned to a support technician; high-severity requests are assigned to a senior technician. The technician investigates the problem. If it can be resolved internally, the problem is fixed. Otherwise, it is escalated to an external service provider. Both paths continue to request-status update, resolution notification, and the final end event.

## How to use
Open each `.bpmn` file in a BPMN 2.0-compatible modeler such as Camunda Modeler, bpmn.io, or another BPMN editor. Check that labels and sequence-flow directions are readable before submitting to GitHub.

## Suggested GitHub structure
```
bpmn-assignment/
├── README.md
├── scenario1_employee_leave.bpmn
├── scenario2_online_purchase.bpmn
└── scenario3_it_service_request.bpmn
```
