
# Computer Repair Center Management System

## 1. Project Vision

The Computer Repair Center Management System aims to simplify and organize the daily operations of a computer repair center through a centralized desktop application.

The system will help the center manage customer requests, diagnose technical problems, estimate repair costs and durations, organize technicians' workloads, track repair progress, and manage spare parts inventory.

The main goal is to improve operational efficiency, reduce manual work, ensure clear responsibilities among employees, and provide better visibility into the repair process.

## 2. Project Objectives

The main objectives of this project are:

- Organize customer information and repair requests.
- Manage the diagnostic and repair estimation process.
- Provide estimated repair cost and duration ranges.
- Manage customer approval before starting repair operations.
- Organize Software and Hardware technicians' workloads.
- Track repair requests throughout their lifecycle.
- Prevent multiple technicians from claiming the same repair request simultaneously.
- Manage basic spare parts inventory.
- Provide administrators with centralized access to system data and operations.

## 3. Target Users and Roles

The system will support the following roles:

| Role | Main Responsibilities |
|---|---|
| Admin | Manage user accounts, roles, system data, and inventory oversight. |
| Receptionist | Register customers and devices, create repair requests, communicate with customers, and manage customer approvals and device delivery. |
| Diagnostic Specialist | Inspect devices, identify problems, estimate repair costs and durations, and determine the required repair categories. |
| Software Technician | Handle software-related repairs and manage assigned repair requests. |
| Hardware Technician | Handle hardware-related repairs, manage assigned repair requests, and monitor spare parts inventory. |

Customers interact with the center through the receptionist and do not directly access the application.

## 4. Project Scope

### 4.1 Customer and Device Management

- Register and manage customer information.
- Register customer devices and their basic information.
- Maintain repair history for each device.
- Create and track repair requests.

### 4.2 Diagnosis and Estimation

- Allow the Diagnostic Specialist to inspect devices.
- Identify software and hardware problems.
- Determine whether a repair request requires Software, Hardware, or both.
- Estimate repair costs using a price range rather than a fixed amount.
- Estimate repair duration using a time range.
- Consider technicians' current workloads, including pending and ongoing requests, when estimating repair duration.

### 4.3 Customer Approval

- Allow the receptionist to communicate estimated costs and durations to customers.
- Record customer approval or rejection.
- Prevent repair operations from starting before customer approval.
- Return a repair request to customer approval if a technician discovers an issue that requires an estimate exceeding the previously approved upper price limit.
- Record the reason for requesting additional approval.

### 4.4 Repair Management

The system will provide two separate repair queues:

- Software Repair Queue.
- Hardware Repair Queue.

Repair requests will be assigned to the appropriate queues according to their diagnosed repair requirements.

**Hybrid Repair Requests:**

A hybrid request requires both Software and Hardware repairs.

- The request appears in both repair queues.
- The first technician who accepts the request becomes responsible for its current repair stage.
- Once accepted, other technicians cannot claim the same request.
- The request remains visible in the other technician's queue, with an indication that it is currently being handled by the other department.
- After completing their work, the technician transfers the request to the other department.
- This process continues until all required repairs are completed.

### 4.5 Spare Parts Inventory

- Maintain basic spare parts records.
- Track available quantities.
- Allow the Admin and Hardware Technician to monitor inventory.
- Allow the Hardware Technician to submit purchase requests when parts are out of stock or approaching minimum stock levels.

### 4.6 Repair Request Lifecycle

The system will track repair requests through the following main statuses:

1. Received from Customer.
2. Under Diagnosis.
3. Estimated.
4. Awaiting Customer Approval.
5. Approved.
6. To Do.
7. In Progress.
8. Completed.
9. Awaiting Customer Pickup.
10. Delivered.

Additional information, such as the reason for requesting renewed customer approval, will be recorded when necessary.

## 5. Project Boundaries (Out of Scope)

To keep the project manageable and focused on its academic objectives, the following features are excluded from the initial version:

- Web and mobile applications.
- Customer self-service portals.
- Online payment processing.
- Advanced accounting and financial management.
- Automated spare parts purchasing.
- Advanced business intelligence and analytics.
- Multi-branch management.

## 6. Expected Outcomes

At the end of the project, the system is expected to provide:

- A centralized platform for managing repair center operations.
- A structured workflow from device reception to customer delivery.
- Better coordination between Software and Hardware technicians.
- Improved visibility into technicians' workloads.
- More accurate repair cost and duration estimations.
- Better inventory monitoring.
- Clear separation of responsibilities among employees.

## 7. Project Type

- **Application Type:** Desktop Application.
- **Platform:** Windows.
- **Application Framework:** Windows Forms.
- **Project Domain:** Management Information Systems.
- **Target Environment:** Small and medium-sized computer repair centers.
