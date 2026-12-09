# University Smart Cafeteria Management System

## UI/UX Design Progress Report

**Project:** University Smart Cafeteria Management System (PWA)\
**Design workspace:** [Open the Stitch project
preview](https://stitch.google.com/projects/15638971465297368861)\
**Report date:** 9 December 2026\
**Status:** Design in progress

------------------------------------------------------------------------

## 1. Project overview

The University Smart Cafeteria Management System is being designed as a
Progressive Web Application (PWA) for managing cafeteria operations and
connecting students, administrators, kitchen staff, waiters, counter
managers and serving supervisors.

The design is being developed in Google Stitch. The current project
contains a shared visual design system, role-based interfaces and
several responsive mobile layouts.

This report records progress visible in the Stitch project screenshots
and the requirements agreed during the design discussions. A screen
appearing in the project overview does not, by itself, prove that every
action or state inside that screen is complete.

## 2. Stitch project preview

**Project link:**\
https://stitch.google.com/projects/15638971465297368861

Open the link to view the current design workspace. Access may depend on
being signed in with an account that has permission to view the Stitch
project.

## 3. Work completed or visibly represented

The following screen groups are visible in the latest project overview
screenshots.

### 3.1 Shared design system

-   University Smart Cafeteria visual identity.
-   Navy blue, royal blue and white colour palette.
-   Typography, cards, buttons, form styles and dashboard components.
-   Shared navigation and sidebar patterns.

### 3.2 Authentication

-   Login.
-   Password recovery / password reset interface.

### 3.3 Student / Consumer

-   Student dashboard, including desktop and mobile layouts.
-   Student profile and contract-related interface.
-   Subscription/payment interface.
-   Table reservation interface, including a mobile layout.
-   Main meal and Add-ons interface.
-   Notifications interface.

### 3.4 Admin / System Manager

-   Admin operations dashboard.
-   User and contract management interface.
-   Table and reservation management interface.
-   Reports, staff and audit-related interface.

### 3.5 Operational staff

-   Kitchen Staff dashboard.
-   Waiter table-serving interface.
-   Counter Manager interface.
-   Serving Supervisor interface.
-   Mobile layouts are visibly represented for several operational
    roles, including Kitchen, Waiter and Counter Manager.

### 3.6 Global PWA / interaction interfaces

-   Global PWA and interaction-state interface.
-   Password recovery interface.
-   Several additional role-specific desktop and mobile screens shown in
    the latest overview.

**Important:** The items above are recorded as visible or represented in
the supplied screenshots. Their complete functionality, navigation and
all responsive breakpoints have not yet been individually inspected.

## 4. Remaining work

The following items were not clearly visible as complete in the latest
screenshots. They should be checked in Stitch and created or completed
where missing.

### 4.1 Student -- Group Dining workflow

1.  Group Dining Dashboard.
2.  Invite Registered Students.
3.  Pending Invitations.
4.  Invitation Details -- Accept or Decline.
5.  Add Non-Registered Guest.
6.  Group Members and Guest List.
7.  Group Dining Table Details.

Required behaviour: - A student who reserves a table becomes the Host. -
Registered students must accept an invitation before becoming confirmed
group members. - The Host can add non-registered guests. - Table
capacity must not be exceeded. - Registered students keep their own meal
orders and payment records. - The Host is responsible for guest meal
charges. - Each participant's meal choice must be visible in the group
workflow.

### 4.2 Admin -- management details

-   Roles and Permissions Management.
-   Contract Review and Approval / Rejection.
-   Extension Request Review and Approval.
-   Main Meal Management.
-   Add-on Stock Management.
-   Meal Time Slot Management.
-   Staff Assignment Details.

### 4.3 Kitchen Staff

-   Order Preparation Details.
-   Preparation History.
-   Partially Prepared and Ready for Serving states.
-   Report Kitchen Issue.

### 4.4 Waiter

-   Confirm Delivered Quantities.
-   Partial Serving.
-   Required, Served and Remaining quantity display.
-   Report Delivery Issue.
-   Serving History.

### 4.5 Counter Manager

-   Invalid Numeric Code state.
-   Expired Numeric Code state.
-   Already Used Numeric Code state.
-   Successful Collection state.
-   Collection History.

### 4.6 Serving Supervisor

-   Serving Progress Details.
-   Delayed Orders.
-   Serving Issues.

### 4.7 PWA and responsive coverage

Verify and complete, where missing: - PWA Installation / Add to Home
Screen guidance. - Offline / Connection Lost state. - Application Update
Available state. - Notification Permission interface. - Laptop
layouts. - Tablet layouts. - Mobile layouts for every relevant role and
workflow. - Desktop layouts for all management and operational
workflows.

Responsive design must adapt to each device rather than simply shrinking
the desktop layout.

## 5. Agreed system rules to preserve in the design

### 5.1 PWA

-   The system is a Progressive Web Application.
-   It should work across supported mobile, tablet and desktop browsers.
-   A separate native Android or iOS application is not part of the
    initial scope.

### 5.2 Subscription and payments

-   The system uses subscription-based payments, not a student wallet.
-   Students submit payment references/details after paying through an
    approved method.
-   Authorized staff verify that the payment was actually received.
-   A screenshot alone must not activate a subscription.
-   Subscription extensions require approval and payment confirmation.

### 5.3 Tables and group dining

-   Tables have defined seating capacities.
-   Private and Shared table arrangements are supported.
-   Reservations must respect available seats.
-   Registered invited students must accept invitations.
-   The Host is responsible for non-registered guests.
-   Registered students retain individual meal and payment records.

### 5.4 Main meals, kitchen and waiter

-   Students select their own main meals.
-   Kitchen Staff sees orders grouped by table and meal period.
-   Example for Table 13:
    -   Kawunga × 2
    -   Rice × 1
    -   Kawunga and Rice × 1
-   Kitchen Staff manages preparation.
-   Waiters confirm only quantities actually delivered.
-   Partial delivery must be supported.
-   Waiters do not manage Add-ons or verify payments.

### 5.5 Add-ons and numeric pickup codes

-   Add-ons are managed separately from main meals.
-   Each confirmed Add-on order receives a unique ordinary numeric
    pickup code.
-   The Counter Manager manually enters the numeric code.
-   The system displays the relevant items and quantities.
-   Collection must be confirmed before the code is marked as used.

**QR codes, QR scanners and barcodes are not approved for this
project.** The agreed process uses ordinary numeric codes.

## 6. Recommended next design batch

The next batch should focus only on the **Student Group Dining
workflow**.

Recommended order: 1. Group Dining Dashboard. 2. Invite Registered
Students. 3. Pending Invitations. 4. Invitation Accept / Decline. 5. Add
Non-Registered Guest. 6. Group Members and Guest List. 7. Group Dining
Table Details.

Create the missing screens in the existing Stitch project. Preserve
completed screens and the established design system. Include Desktop and
Mobile layouts and ensure Tablet responsiveness.

After this batch is reviewed and approved, proceed to the remaining
Admin management screens, then Kitchen, Waiter, Counter Manager and
Serving Supervisor missing states.

## 7. Review and completion checklist

-   [ ] Student Group Dining workflow completed.
-   [ ] Admin roles and permissions completed.
-   [ ] Contract approval / rejection completed.
-   [ ] Extension approval workflow completed.
-   [ ] Main Meal management completed.
-   [ ] Add-on stock management completed.
-   [ ] Meal time slot management completed.
-   [ ] Kitchen preparation states and issue reporting completed.
-   [ ] Waiter partial delivery and issue reporting completed.
-   [ ] Counter invalid, expired and used-code states completed.
-   [ ] Supervisor serving progress and issue screens completed.
-   [ ] PWA installation, offline, update and notification states
    completed.
-   [ ] Desktop layouts reviewed.
-   [ ] Laptop layouts reviewed.
-   [ ] Tablet layouts reviewed.
-   [ ] Mobile layouts reviewed.
-   [ ] Navigation and key workflows reviewed.
-   [ ] No unnecessary duplicate screens.
-   [ ] No QR-code or wallet functionality introduced.

------------------------------------------------------------------------

## 8. Current assessment

The project has a solid visual foundation and visibly represents all
major user roles. The next priority is not to redesign the whole
application, but to complete the missing user actions and operational
states in small, reviewable batches.

**Current stage:** UI/UX design completion and screen-by-screen
validation.\
**Next action:** Complete and review the Student Group Dining workflow.
