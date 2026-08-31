# Movie Ticket Booking Management Application

## Project Overview

The Movie Ticket Booking Management Application is a Pega Platform application developed for CineWave Entertainment.

The application automates the movie ticket booking process using structured case management, workflow automation, data modeling, approvals, ticket generation, and customer notifications.

## Objectives

- Submit movie ticket booking requests
- Capture customer and movie details
- Check show and seat availability
- Calculate booking cost
- Apply booking offers
- Review and approve or reject bookings
- Generate movie tickets
- Notify customers
- Track booking status
- Apply booking SLAs

## Technology

- Pega Platform
- Pega App Studio
- Case Management
- Data Modeling
- Data Transforms
- Workflow Automation
- Notifications
- SLA Management

## Case Lifecycle

Booking Intake -> Seat Validation -> Cost Calculation -> Booking Decision -> Booking Fulfillment -> Resolution

## Main Workflow

### Booking Intake

Captures customer, movie, theatre, show date, show time, number of tickets, seat type, and booking information. Input validation is performed before continuing.

### Seat Validation

Checks seat availability, routes the booking based on show type, and applies the booking SLA.

### Cost Calculation

The base booking cost is calculated from the number of tickets.

Example:

2 tickets x $200 = $400

A 10% offer is then applied:

$400 - $40 = $360

### Booking Decision

A booking agent reviews the request and can approve or reject it. Approved bookings receive a Confirmed booking status.

### Booking Fulfillment

The application generates a movie ticket, sends a confirmation notification, and updates the booking status.

### Resolution

The booking is closed and a completion notification is sent to the customer.

## Data Model

Important fields include:

- Customer
- Customer Email Address
- Movie
- Theatre
- Show Date
- Show Time
- Number of Tickets
- Seat Type
- Booking Cost
- Booking Status
- Approval Decision
- Booking Rejection Reason
- Seat Allocation Status
- Routing Channel
- SLA Applied
- Notes

## Successful Test Example

- Approval Decision: Approve
- Number of Tickets: 2
- Seat Type: Premium
- Booking Cost: $360.00
- Booking Status: Confirmed
- Seat Allocation Status: Available

## Ticket Generation

A Word document template is used to generate the movie ticket with customer, movie, theatre, show, ticket count, seat type, booking cost, and booking status fields.

## Customer Notifications

The application sends booking confirmation and completion notifications to the customer's email address.

## User Stories

- US-001: Submit Movie Ticket Request
- US-002: Check Show Availability
- US-003: Calculate Booking Cost
- US-004: Confirm Booking Request
- US-005: Maintain Movie and Show Data
- US-006: Review Booking Details
- US-007: Process Ticket Booking
- US-008: Notify Booking Confirmation
- US-009: Define Booking SLA
- US-010: Route Booking Request by Show Type

## Organization

CineWave Entertainment

## Project Type

Individual Project

## Conclusion

The application provides an automated end-to-end movie ticket booking solution with structured case management, cost calculation, approval, ticket generation, notifications, and status tracking.
