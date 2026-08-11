# Employee Training Request & Approval Solution

## Overview
This app was designed to streamline the employee training request and approval process by replacing a manual workflow with a centralized digital solution. 

Employees can submit training requests, select their Line Manager, and track the status of their requests. Submitted requests are automatically routed through an approval workflow, reducing manual communication and improving process visibility.

## Features

### Power Apps
- Training request form
- Training title and type selection
- Department and location selection
- Line Manager selection
- Start and end date selection
- Request submission
- Search functionality
- Filtering by status, training type and dates
- Request history
- Status indicators

### Power Automate
- Automated approval workflow
- Manager approval and rejection
- Automatic request status updates
- Employee notifications

## Tools & Technologies
- Power Apps (Canvas App)
- Power Automate
- Power Fx  
- SharePoint List


## Screenshots
![App Overview](./Images/Screenshot1.png)
![App Overview](./Images/Screenshot2.png)
![App Overview](./Images/Screenshot3.png)
![App Overview](./Images/Screenshot4.png)

## How It Works

1. The employee submits a training request through the Power Apps Canvas App
2. The request is stored in a SharePoint List
3. Power Automate automatically triggers the approval workflow
4. The selected Line Manager receives an approval request
5. The manager approves or rejects the request
6. The request status is automatically updated in SharePoint
7. The employee receives a notification about the decision
8. Employees can track and filter their requests directly in the app

## Solution Architecture

Employee
   ↓
Power Apps Canvas App
   ↓
SharePoint List
   ↓
Power Automate
   ↓
Line Manager Approval
   ↓
Approved / Rejected
   ↓
SharePoint Status Update
   ↓
Employee Notification
   ↓
Request Tracking in Power Apps

## Business Impact
- Reduced manual training request processing
- Automated the manager approval process
- Improved visibility of request status
- Centralized training request data
- Reduced manual communication between employees and managers
- Improved employee experience through self-service request tracking
