# Subscription Tracker — Requirements

## 1. Project Overview

- App Name: Subscription Tracker
- App ID: subscription-tracker
- Version: 1.0.0 (Target)
- Project Type: Open-source Web Application

### Description

A responsive web application that helps users manage
recurring subscriptions, monitor expenses, and track
upcoming renewal dates through a centralized dashboard.

### Objectives

- Simplify subscription management.
- Provide visibility into recurring expenses.
- Track upcoming subscription renewals.
- Maintain a simple and accessible user experience.
- Persist application data locally.

## 2. Functional Requirements

### 2.1 Subscription Management

| ID | Requirement |
| --- | --- |
| FR-01 | Create new subscriptions. |
| FR-02 | Edit existing subscriptions. |
| FR-03 | Delete subscriptions after confirmation. |
| FR-04 | Cancel subscriptions. |
| FR-05 | Reactivate canceled subscriptions. |
| FR-06 | Support monthly and yearly billing cycles. |
| FR-07 | Calculate upcoming renewal dates. |

### 2.2 Dashboard

| ID | Requirement |
| --- | --- |
| FR-08 | Display total monthly expenses. |
| FR-09 | Display total yearly expenses. |
| FR-10 | Display active subscription count. |
| FR-11 | Display renewals due within seven days. |
| FR-12 | Display all saved subscriptions. |

### 2.3 Search and Organization

| ID | Requirement |
| --- | --- |
| FR-13 | Search subscriptions by name. |
| FR-14 | Filter subscriptions by status. |
| FR-15 | Filter subscriptions by billing cycle. |
| FR-16 | Sort subscriptions by name, price, or renewal date. |
| FR-17 | Reset search and filter controls. |

### 2.4 User Interface

| ID | Requirement |
| --- | --- |
| FR-18 | Support light and dark themes. |
| FR-19 | Display subscription forms using modals. |
| FR-20 | Display confirmation dialogs. |
| FR-21 | Display toast notifications. |
| FR-22 | Display field-level validation errors. |
| FR-23 | Display empty and no-results states. |
| FR-24 | Display a custom Not Found page. |

### 2.5 Data Persistence

| ID | Requirement |
| --- | --- |
| FR-25 | Save subscriptions using localStorage. |
| FR-26 | Restore subscriptions on application startup. |
| FR-27 | Save and restore theme preferences. |
| FR-28 | Handle invalid stored data safely. |
| FR-29 | Provide feedback when storage operations fail. |

## 3. Non-Functional Requirements

| ID | Requirement |
| --- | --- |
| NFR-01 | Support mobile, tablet, and desktop layouts. |
| NFR-02 | Maintain strong TypeScript type safety. |
| NFR-03 | Use reusable and maintainable components. |
| NFR-04 | Support keyboard navigation. |
| NFR-05 | Provide accessible form labels and controls. |
| NFR-06 | Maintain readable color contrast. |
| NFR-07 | Avoid unnecessary component re-renders. |
| NFR-08 | Handle runtime errors gracefully. |
| NFR-09 | Support modern web browsers. |
| NFR-10 | Operate without backend services. |
| NFR-11 | Support direct browser navigation using BrowserRouter. |
| NFR-12 | Pass automated tests, linting, and build verification. |

## 4. Application Routes

| Route | Page | Description |
| --- | --- | --- |
| / | Redirect | Redirect to subscriptions. |
| /subscriptions | Subscriptions | Main dashboard. |
| * | Not Found | Handle unmatched routes. |

## 5. Project Scope

### In Scope

- Subscription management.
- Expense calculations.
- Renewal tracking.
- Search, filtering, and sorting.
- Local data persistence.
- Theme management.
- Responsive user interface.
- Automated and manual testing.
- GitHub Pages deployment.

### Out of Scope

- Authentication and user accounts.
- Backend services and databases.
- Payment processing.
- Bank account integration.
- Cross-device synchronization.
- Background renewal notifications.
- Multiple currencies.

## 6. Acceptance Criteria

- Users can create, edit, and delete subscriptions.
- Invalid subscription data cannot be submitted.
- Subscription changes persist after page refresh.
- Canceled subscriptions are excluded from expense totals.
- Monthly and yearly expense calculations are accurate.
- Upcoming renewal calculations handle calendar boundaries.
- Search, filtering, and sorting work together.
- Theme preferences persist after page refresh.
- Storage failures do not crash the application.
- Application routes work with direct URLs and refreshes.
- The interface is responsive and keyboard accessible.
- Automated tests pass successfully.
- The deployed application operates without unexpected errors.

## 7. Business Rules

### 7.1 Subscription Management

| ID | Rule |
| --- | --- |
| BR-01 | Every subscription must have a unique identifier. |
| BR-02 | New subscriptions are active by default. |
| BR-03 | Subscriptions with identical names are allowed. |
| BR-04 | Editing a subscription preserves its ID and creation timestamp. |
| BR-05 | Deleting a subscription requires confirmation. |
| BR-06 | Deleted subscriptions are permanently removed. |
| BR-07 | Canceling a subscription does not delete its record. |
| BR-08 | Canceled subscriptions can be reactivated. |
| BR-09 | Cancellation only changes the locally tracked status. |

### 7.2 Validation Rules

| Field | Rule |
| --- | --- |
| Name | Required and cannot contain only whitespace. |
| Price | Required, finite, and greater than zero. |
| Billing Cycle | Must be monthly or yearly. |
| Renewal Date | Required and must be a valid calendar date. |
| Status | Must be active or canceled. |
| ID | Must be unique and generated automatically. |
| Created At | Must be generated automatically. |

Invalid subscription data must not be saved.

### 7.3 Billing Cycles

| Cycle | Frequency |
| --- | --- |
| Monthly | Once every calendar month. |
| Yearly | Once every calendar year. |

- All subscription prices are expressed in USD.
- The entered price represents the cost per billing cycle.
- Billing cycles are based on calendar dates rather than fixed day counts.

### 7.4 Expense Calculations

Only active subscriptions contribute to expense totals.

| Billing Cycle | Monthly Cost | Yearly Cost |
| --- | --- | --- |
| Monthly | Price | Price × 12 |
| Yearly | Price / 12 | Price |

- Monthly expenses represent normalized recurring costs.
- Yearly expenses represent normalized annual costs.
- Round monetary totals to two decimal places for display.
- Avoid rounding individual normalized values before calculating totals.
- Display zero when no active subscriptions exist.
- Expense totals do not represent actual payment history.

### 7.5 Renewal Calculations

- Renewal dates are stored in YYYY-MM-DD format.
- The stored renewal date serves as the billing reference date.
- Past renewal dates advance according to the billing cycle.
- A renewal occurring today is considered an upcoming renewal.
- Monthly renewals preserve the original billing day.
- If the billing day does not exist in a month, use its last valid day.
- Yearly renewals on February 29 use February 28 during non-leap years.
- Future leap-year renewals restore February 29.
- Canceled subscriptions are excluded from upcoming renewals.
- Upcoming renewals include today and the following six calendar days.
- Renewal calculations use local calendar dates.

### 7.6 Subscription Status

| Current Status | Action | New Status |
| --- | --- | --- |
| Active | Cancel | Canceled |
| Canceled | Reactivate | Active |
| Active | Delete | Removed |
| Canceled | Delete | Removed |

Canceled subscriptions:

- Remain visible in the subscription list.
- Remain searchable and filterable.
- Are excluded from recurring expense totals.
- Are excluded from upcoming renewal calculations.

### 7.7 Search, Filtering, and Sorting

- Search is case-insensitive.
- Search matches partial subscription names.
- Leading and trailing search whitespace is ignored.
- Status and billing-cycle filters work together.
- Search and filters are applied before sorting.
- Sorting supports ascending and descending order.
- Price sorting uses the original billing-cycle price.
- Renewal sorting uses the calculated next renewal date.
- Sorting must not mutate the original subscription collection.
- Resetting controls restores the default list view.
- Dashboard statistics are independent of list filters.

### 7.8 Data Persistence

- Subscription records are stored in localStorage.
- Existing records are loaded during application initialization.
- Valid subscription changes are persisted locally.
- Theme preferences are stored separately.
- Missing storage data initializes an empty subscription list.
- Stored data must be validated before use.
- Corrupted records must not be silently overwritten.
- Failed storage operations must display error feedback.
- Unsuccessful save operations must not display success notifications.
- Derived statistics and calculated renewals are not stored.

### 7.9 Application Feedback

- Successful subscription operations display success notifications.
- Failed operations display error notifications.
- Invalid form fields display relevant validation messages.
- Destructive operations require confirmation.
- Dismissing a confirmation dialog does not modify data.
- Canceling a form discards unsaved changes.
- Toast notifications support manual and automatic dismissal.

### 7.10 Edge Cases

| Scenario | Expected Behavior |
| --- | --- |
| No subscriptions | Display an empty state and zero statistics. |
| No active subscriptions | Display zero expenses and upcoming renewals. |
| No search results | Display a no-results state. |
| Invalid subscription input | Prevent submission and display errors. |
| Past renewal date | Calculate the next applicable renewal. |
| Missing billing day | Use the last valid day of the month. |
| Duplicate subscription name | Allow the subscription. |
| Corrupted stored data | Display an error without crashing. |
| Storage unavailable | Report the failure without claiming success. |
| Invalid application route | Display the Not Found page. |

## 8. Application Architecture

### 8.1 Architecture Overview

Subscription Tracker is a client-side Single Page Application
built with React, TypeScript, and Vite.

The application follows a component-based architecture with
separate layers for presentation, state management, business
logic, and data persistence.

### 8.2 Technology Stack

| Technology | Responsibility |
| --- | --- |
| React | User interface |
| Vite | Development and build environment |
| TypeScript | Type safety |
| Tailwind CSS | Styling and responsive design |
| React Router DOM | Client-side navigation |
| React Context API | Shared state management |
| localStorage | Data persistence |
| Bootstrap Icons | Application icons |
| Vitest | Unit testing |
| React Testing Library | Component and integration testing |
| Git | Version control |
| GitHub | Repository management |
| GitHub Pages | Application hosting |

### 8.3 Project Structure

```text
subscription-tracker/
├── public/
│   ├── favicon.svg
│   └── 404.html
├── src/
│   ├── assets/
│   ├── app/
│   │   ├── App.tsx
│   │   └── config.json
│   ├── components/
│   │   ├── ui/
│   │   │   ├── Button.component.tsx
│   │   │   ├── Input.component.tsx
│   │   │   ├── Select.component.tsx
│   │   │   └── Badge.component.tsx
│   │   ├── layout/
│   │   │   ├── Layout.component.tsx
│   │   │   ├── Header.component.tsx
│   │   │   └── Footer.component.tsx
│   │   ├── modals/
│   │   │   ├── Modal.component.tsx
│   │   │   ├── ModalContainer.component.tsx
│   │   │   ├── SubscriptionForm.modal.tsx
│   │   │   └── Confirmation.modal.tsx
│   │   ├── feedback/
│   │   │   ├── Toast.component.tsx
│   │   │   ├── ToastContainer.component.tsx
│   │   │   └── EmptyState.component.tsx
│   │   ├── list-items/
│   │   │   └── SubscriptionItem.component.tsx
│   │   └── subscriptions/
│   │       ├── SubscriptionList.component.tsx
│   │       ├── SubscriptionSummary.component.tsx
│   │       ├── SummaryCard.component.tsx
│   │       └── SubscriptionToolbar.component.tsx
│   ├── contexts/
│   │   ├── Theme.context.tsx
│   │   ├── Data.context.tsx
│   │   └── Modal.context.tsx
│   ├── models/
│   │   ├── Subscription.model.ts
│   │   ├── Theme.model.ts
│   │   ├── Modal.model.ts
│   │   └── Toast.model.ts
│   ├── hooks/
│   │   ├── useTheme.hook.ts
│   │   ├── useData.hook.ts
│   │   ├── useModal.hook.ts
│   │   └── useSubscriptions.hook.ts
│   ├── pages/
│   │   ├── Subscriptions.page.tsx
│   │   └── NotFound.page.tsx
│   ├── styles/
│   │   └── App.css
│   ├── utils/
│   │   ├── storage.helper.ts
│   │   ├── subscription.helper.ts
│   │   ├── currency.helper.ts
│   │   ├── date.helper.ts
│   │   └── validation.helper.ts
│   └── main.tsx
├── tests/
│   ├── unit/
│   │   ├── storage.test.ts
│   │   ├── subscription.test.ts
│   │   ├── date.test.ts
│   │   └── validation.test.ts
│   ├── components/
│   │   ├── SubscriptionForm.test.tsx
│   │   └── SubscriptionItem.test.tsx
│   ├── integration/
│   │   └── Subscriptions.test.tsx
│   └── setup.test.ts
├── docs/
│   ├── requirements.docs.md
│   └── tests.docs.md
├── .env
├── .env.example
├── .gitignore
├── eslint.config.js
├── index.html
├── package.json
├── package-lock.json
├── tsconfig.json
├── tsconfig.app.json
├── tsconfig.node.json
├── vite.config.ts
├── LICENSE
└── README.md
```

### 8.4 Directory Responsibilities

| Directory | Responsibility |
| --- | --- |
| assets/ | Static application assets |
| app/ | Root component and application configuration |
| components/ui/ | Generic reusable UI components |
| components/layout/ | Shared application layout |
| components/modals/ | Modal interfaces |
| components/feedback/ | Notifications and empty states |
| components/list-items/ | Reusable list items |
| components/subscriptions/ | Subscription-specific components |
| contexts/ | Shared application state and operations |
| models/ | TypeScript interfaces and types |
| hooks/ | Reusable stateful logic |
| pages/ | Application page composition |
| styles/ | Global styles and design tokens |
| utils/ | Reusable utility functions |
| tests/ | Automated application tests |
| docs/ | Requirements and testing documentation |

### 8.5 Data Models

#### Subscription

| Property | Type | Required |
| --- | --- | --- |
| id | string | Yes |
| name | string | Yes |
| price | number | Yes |
| billingCycle | BillingCycle | Yes |
| renewalDate | string | Yes |
| status | SubscriptionStatus | Yes |
| createdAt | string | Yes |

#### BillingCycle

- monthly
- yearly

#### SubscriptionStatus

- active
- canceled

#### Theme

- light
- dark

#### ModalType

- subscription-form
- confirmation

#### Toast

| Property | Type |
| --- | --- |
| id | string |
| message | string |
| type | ToastType |

#### ToastType

- success
- error
- info
- warning

### 8.6 State Management

The application uses React Context API for shared state
and React hooks for local component state.

#### Theme Context

Responsibilities:

- Manage the active theme.
- Toggle between light and dark themes.
- Restore saved theme preferences.
- Apply theme changes to the document.
- Persist theme preferences.

#### Data Context

Responsibilities:

- Manage subscription records using useReducer.
- Initialize subscriptions from localStorage.
- Create, update, and delete subscriptions.
- Cancel and reactivate subscriptions.
- Persist subscription changes.
- Expose storage operation results.

#### Modal Context

Responsibilities:

- Manage the active modal.
- Open and close modals.
- Pass typed modal payloads.
- Manage confirmation interactions.
- Manage toast notifications.
- Dismiss notifications.

#### Local State

Local component state is used for:

- Form input values.
- Validation errors.
- Search queries.
- Selected filters.
- Sorting preferences.
- Temporary interface states.

Derived values must be calculated from existing state
rather than maintained as separate synchronized state.

### 8.7 Provider Hierarchy

```text
StrictMode
└── BrowserRouter
    └── ThemeProvider
        └── DataProvider
            └── ModalProvider
                └── App
                    ├── Routes
                    │   └── Layout
                    │       ├── Header
                    │       ├── Outlet
                    │       └── Footer
                    ├── ModalContainer
                    └── ToastContainer
```

### 8.8 Application Routing

The application uses BrowserRouter.

| Route | Component | Responsibility |
| --- | --- | --- |
| / | Navigate | Redirect to subscriptions |
| /subscriptions | Subscriptions.page.tsx | Main dashboard |
| * | NotFound.page.tsx | Invalid route handling |

- Navigation uses React Router components and hooks.
- The shared layout uses Outlet for page rendering.
- The production router uses the appropriate base path.
- GitHub Pages uses a custom SPA fallback.
- Direct navigation and page refreshes must be supported.
- HashRouter must not be used.

### 8.9 Data Flow

```text
User Interaction
       ↓
Page / Component
       ↓
Context Hook
       ↓
Context Action
       ↓
Validation / Business Logic
       ↓
State Transition & Persistence
       ↓
Operation Result
       ↓
Updated UI / Feedback
```

- Components consume state through custom hooks.
- Context providers manage shared state.
- State updates follow immutable patterns.
- Utility functions contain reusable business logic.
- Components do not directly access localStorage.
- Failed operations must not be reported as successful.

### 8.10 Storage Architecture

All persistent application data is managed through
a shared storage helper.

| Storage Key | Data |
| --- | --- |
| subscription-tracker:subscriptions | Subscription records |
| subscription-tracker:theme | Theme preference |

Storage responsibilities:

- Serialize and deserialize JSON data.
- Validate loaded records.
- Handle missing and corrupted data.
- Handle unavailable storage.
- Report unsuccessful storage operations.

Calculated expenses, renewal dates, search queries,
filters, and modal states are not persisted.

### 8.11 Application Configuration

The config.json file contains shared application settings.

| Setting | Value |
| --- | --- |
| App Name | Subscription Tracker |
| App ID | subscription-tracker |
| Currency | USD |
| Upcoming Renewal Window | 7 days |
| Default Subscription Status | active |

Environment files are reserved for environment-specific
public configuration when required.

### 8.12 File Naming Convention

Files follow the name.purpose.extension convention.

| Purpose | Example |
| --- | --- |
| Component | Button.component.tsx |
| Page | Subscriptions.page.tsx |
| Context | Data.context.tsx |
| Model | Subscription.model.ts |
| Hook | useData.hook.ts |
| Helper | storage.helper.ts |
| Modal | SubscriptionForm.modal.tsx |
| Test | subscription.test.ts |
| Documentation | requirements.docs.md |

Components and models use PascalCase.

Hooks and utility functions use camelCase.

### 8.13 Architecture Principles

- Separation of concerns.
- Single responsibility.
- Component reusability.
- Strong TypeScript typing.
- Unidirectional data flow.
- Immutable state updates.
- Minimal shared state.
- Predictable business logic.
- Accessible interface components.
- Avoid unnecessary abstractions.
- Avoid duplicated logic and state.
- Maintain a simple and scalable architecture.
