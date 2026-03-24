# SOC Dashboard - AI-Powered Threat Detection Console

## 1. Project Overview

**Project Name:** SOC Dashboard - Threat Detection Console
**Type:** Interactive Security Operations Center Dashboard
**Core Functionality:** Real-time threat visualization, alert management, and security metrics monitoring for enterprise security teams
**Target Users:** Security Operations Center (SOC) analysts, Threat hunters, Security managers

## 2. Visual & Rendering Specification

### Layout Structure
- **Header:** Top navigation with logo, global search, notification bell, user profile
- **Sidebar:** Collapsible navigation with main sections (Dashboard, Alerts, Threats, Analytics, Intel, Settings)
- **Main Content Area:** Dynamic panels showing various security data
- **Footer:** Status indicators and connection status

### Color Palette (Dark Theme - Cybersecurity Aesthetic)
- **Background Primary:** #0a0e17 (Deep Navy)
- **Background Secondary:** #111827 (Dark Slate)
- **Background Cards:** #1f2937 (Charcoal)
- **Accent Primary:** #00ff88 (Neon Green - Safe/Normal)
- **Accent Warning:** #ffaa00 (Amber - Medium Threat)
- **Accent Critical:** #ff3366 (Red - Critical Alert)
- **Accent Info:** #00d4ff (Cyan - Informational)
- **Text Primary:** #f3f4f6 (Light Gray)
- **Text Secondary:** #9ca3af (Muted Gray)
- **Border:** #374151 (Subtle Border)

### Typography
- **Primary Font:** "JetBrains Mono" for data/metrics, "Inter" for UI text
- **Headings:** Bold, tracking tight
- **Data Values:** Monospace for numerical precision

### Visual Effects
- **Glow Effects:** Neon green/cyan glow on critical elements
- **Pulse Animations:** For live alerts and active threats
- **Gradient Borders:** Animated borders on active cards
- **Glassmorphism:** Semi-transparent panels with blur

## 3. Dashboard Components

### 3.1 Security Score Widget
- Large circular gauge showing overall security posture (0-100)
- Color gradient from red (0) to green (100)
- Animated needle/dial effect
- Trend indicator (up/down arrow with percentage)

### 3.2 Real-Time Threat Map
- World map showing geographic distribution of threats
- Animated threat indicators with pulse effects
- Hover tooltips with threat details
- Color-coded by severity (green/amber/red)

### 3.3 Alert Feed Panel
- Scrollable list of recent security alerts
- Severity badges (Critical, High, Medium, Low, Info)
- Timestamp with relative time (e.g., "2 min ago")
- Quick action buttons (View, Dismiss, Escalate)
- Filter tabs by severity level

### 3.4 Threat Statistics Cards
- Grid of 4 cards showing key metrics:
  - Total Threats Detected (today)
  - Blocked Attacks
  - Active Incidents
  - Mean Time to Detect (MTTD)
- Each card with icon, value, trend arrow

### 3.5 MITRE ATT&CK Matrix (Simplified)
- Interactive heatmap showing tactic categories
- Color intensity based on detection frequency
- Hover to see specific techniques
- Categories: Initial Access, Execution, Persistence, Privilege Escalation, Defense Evasion, etc.

### 3.6 Network Activity Graph
- Real-time line chart showing:
  - Inbound traffic (blue)
  - Outbound traffic (green)
  - Blocked requests (red)
- Time axis with auto-scrolling
- Hover tooltips with exact values

### 3.7 Endpoint Status Grid
- Visual grid of protected endpoints
- Status indicators: Healthy (green), Warning (amber), Compromised (red)
- Device type icons
- Quick scan status

### 3.8 Recent Incidents Table
- Sortable table with columns:
  - ID, Title, Severity, Status, Assigned To, Timestamp
- Row click to expand details
- Pagination controls

## 4. Interaction Specification

### Navigation
- Sidebar toggle (expand/collapse)
- Active state highlighting
- Smooth transitions between sections

### Alert Interactions
- Click to expand alert details
- Quick actions on hover
- Bulk selection for batch operations
- Severity filter dropdown

### Data Updates
- Simulated real-time updates (every 5-10 seconds)
- Visual pulse effect on new data
- Toast notifications for critical alerts

### Hover Effects
- Card elevation on hover
- Tooltip reveal with detailed info
- Highlight effects on interactive elements

## 5. Technical Implementation

### Structure
- Single HTML file with embedded CSS and JavaScript
- Responsive design (desktop-first, tablet support)
- No external frameworks (vanilla JS)
- CSS Grid and Flexbox for layout

### Libraries (CDN)
- Chart.js for line graphs
- Leaflet.js for world map
- No other external dependencies

### Data Simulation
- Mock data generators for realistic content
- Randomized threat events
- Time-based alert generation

## 6. Acceptance Criteria

1. ✅ Dashboard loads with all 8 main components visible
2. ✅ Security score gauge displays animated percentage
3. ✅ World map shows threat indicators with animations
4. ✅ Alert feed updates periodically with new entries
5. ✅ Statistics cards show realistic metrics
6. ✅ MITRE ATT&CK matrix displays with color coding
7. ✅ Network activity chart renders with multiple data series
8. ✅ Endpoint grid shows status indicators
9. ✅ Incidents table is sortable and expandable
10. ✅ Sidebar navigation works correctly
11. ✅ Dark theme applied consistently
12. ✅ Responsive behavior on window resize
13. ✅ No console errors on load
