# employee-leave-management-system
Integrated Leave Management System (ILMS) built on Pega Platform to automate employee leave requests, balance validation, manager approval, HR review, notifications, and leave history management.

# Employee Leave Management System (ILMS)

## Overview
Brief description of the project.

## Objectives
- Employee leave request management
- Leave balance validation
- Manager approval
- HR review
- Automated notifications
- Leave history tracking

## Technology
- Pega Platform (Pega Infinity)
- Pega Constellation
- Data Objects
- Data Pages
- Data Transforms
- Case Management

## Application Details
Application: ServiceDT
Case Type: Leave Request
Ruleset: ILMS
Primary Work Class: ServiceDT-ILMS-Work-LeaveRequest

## Workflow
Employee
   ↓
Create Leave Request
   ↓
Manager Approval
   ↓
HR Review
   ↓
Fulfilment
   ↓
Resolution

Rejected requests follow the Rejected alternate stage.

## Key Features
- Employee details auto-population
- Leave balance lookup
- Leave validation
- Supporting document validation
- Manager approval
- HR approval
- Leave balance reservation
- Leave history
- Email notifications
- Rejected request handling

## Project Documentation
The detailed technical implementation document is included in this repository.

## Project Outcome
The application was tested using both approved and rejected leave-request scenarios.
