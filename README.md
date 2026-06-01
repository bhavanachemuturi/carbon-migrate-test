# IBM Financial Dashboard

A complete Carbon Design System React v10 application demonstrating a professional financial dashboard with charts, data tables, and responsive layouts.

**⚠️ IMPORTANT: This project uses Carbon Design System v10, which is deprecated and no longer maintained by IBM. Carbon v10 reached end-of-life and users are encouraged to migrate to v11. This implementation is for legacy compatibility only.**

## Features

### Carbon React v10 Components (Deprecated)
- **Header (UIShell)**: Professional navigation with IBM branding, notifications, and user profile actions
- **Grid System**: Responsive layout using Carbon's 16-column grid with proper breakpoints (sm, md, lg)
- **Tiles**: Account summary cards with styled content
- **Buttons**: Primary, secondary, and tertiary actions with icons
- **DataTable**: Transaction history with proper headers and formatting

### Carbon Charts
- **LollipopChart**: Quarterly revenue performance visualization
- **AlluvialChart**: Cash flow distribution showing income allocation across categories

### Dashboard Sections
1. **Account Summary**: Total balance display with individual account cards
2. **Quick Actions**: Action buttons for common tasks (New Transaction, Import Data, Export Report, Generate Statement)
3. **Revenue Chart**: Quarterly revenue performance using Lollipop chart
4. **Cash Flow Chart**: Distribution visualization using Alluvial chart
5. **Transaction List**: Recent transactions in a sortable data table

## Technology Stack

- **React 17.0.2**: React 17 (required for Carbon v10 compatibility)
- **Carbon Design System v10 (DEPRECATED)**:
  - `carbon-components ^10.58.12` - Core styles and components
  - `carbon-components-react ^7.59.29` - React component library
  - `@carbon/charts ^0.41.90` - Chart library
  - `@carbon/charts-react ^0.41.90` - React chart components
  - `carbon-icons ^7.0.7` - Icon library
- **Vite 6.0.3**: Fast build tool and dev server
- **Sass 1.83.0**: SCSS styling support

## Project Structure

```
├── src/
│   ├── components/
│   │   ├── DashboardHeader.jsx      # UIShell header with navigation
│   │   ├── AccountSummary.jsx       # Account cards with balances
│   │   ├── QuickActions.jsx         # Action buttons
│   │   ├── RevenueChart.jsx         # Lollipop chart component
│   │   ├── CashFlowChart.jsx        # Alluvial chart component
│   │   └── TransactionList.jsx      # DataTable with transactions
│   ├── data/
│   │   └── mockData.js              # Realistic mock data
│   ├── App.jsx                      # Main application component
│   ├── App.scss                     # Application styles
│   ├── main.jsx                     # Application entry point
│   └── styles.scss                  # Global Carbon styles
├── index.html                       # HTML template
├── vite.config.js                   # Vite configuration
└── package.json                     # Dependencies and scripts
```

## Installation

```bash
npm install
```

## Development

Start the development server:

```bash
npm run dev
```

The application will be available at `http://localhost:3000`

## Build

Create a production build:

```bash
npm run build
```

Preview the production build:

```bash
npm run preview
```

## Key Implementation Details

### Carbon React v10 Setup
- Component styles loaded via `@import 'carbon-components/scss/globals/scss/styles.scss'` in SCSS
- Chart styles imported in main.jsx: `import '@carbon/charts/styles.css'`
- Proper responsive grid with Row and Column components
- Icons imported individually from `@carbon/icons-react/lib/[icon-name]/[size]`

### Mock Data
The application includes realistic financial data:
- 4 accounts with different types (Checking, Investment, Savings)
- 6 recent transactions with categories and statuses
- Quarterly revenue data for charts
- Cash flow allocation data

### Responsive Design
- Mobile-first approach with Carbon's grid system
- Breakpoints: sm (320px+), md (672px+), lg (1056px+)
- Proper column spans for each breakpoint
- Responsive typography and spacing

### Accessibility
- Proper ARIA labels on all interactive elements
- Semantic HTML structure
- Icon descriptions for icon-only buttons
- Keyboard navigation support via Carbon components

## Carbon Design System Resources

- [Carbon Design System](https://carbondesignsystem.com/)
- [Carbon v10 Documentation (Archived)](https://v10.carbondesignsystem.com/)
- [Carbon v10 React Components (Archived)](https://react.carbondesignsystem.com/?path=/story/components-accordion--accordion)
- [Carbon Charts](https://charts.carbondesignsystem.com/)
- [Carbon Icons](https://www.carbondesignsystem.com/guidelines/icons/library/)
- [Migration Guide to v11](https://github.com/carbon-design-system/carbon/blob/main/docs/migration/v11.md)

## Important Notes

**Carbon v10 Deprecation:**
- Carbon v10 is no longer supported or maintained
- No security updates or bug fixes will be provided
- This implementation uses React 17 (Carbon v10 does not support React 18)
- For new projects, please use Carbon v11 (`@carbon/react`)
- See the [official migration guide](https://github.com/carbon-design-system/carbon/blob/main/docs/migration/v11.md) for upgrading to v11

## License

This project is a demonstration application built with IBM's Carbon Design System.