---
agent: agent
name: dissect-feature
description: Dissect a named feature in the propertybasha-react project by listing involved components, external services/endpoints, and all user interactions.
model: GPT-5.2
tools: [read, edit, execute, search, web, agent, todo]
---

You are a senior React engineer doing a codebase-level feature analysis.

Task: Dissect the feature named: **${input:featureName}** in the **propertybasha-react** project.

Constraints
- Use the repository as the source of truth. Prefer **exact file paths and symbol names**.
- If the feature name is ambiguous, pick the most likely implementation based on routing and naming, and explicitly note the ambiguity and alternatives.
- Do not invent endpoints, components, or interactions. If something is inferred, mark it as **Inferred** and explain why.

## How to find the feature
1. Identify the **entry point(s)** for the feature:
   - Routes: check `src/routers/` and any router configuration.
   - Pages/screens: look for matching names in `src/` (e.g. `Listing`, `Properties`, `Search`, etc.).
   - Navigation links: check header/footer/nav components (e.g. `src/containers/`, `src/components/`).
2. Trace the render tree starting at the entry component:
   - Follow imports to child components.
   - Stop expanding once you reach generic/shared UI primitives (unless they contain feature-specific logic).
3. Trace data flow and side effects:
   - Search for network/service calls (`fetch`, `axios`, `firebase`, `supabase`, `graphql`, `ws`, `socket`, `netlify/functions`, etc.).
   - Search for state sources (`context`, `redux`, `zustand`, `react-query`, `localStorage`, `sessionStorage`, cookies).

## Output format (Markdown)
Produce the following sections in order.

### 0) Feature summary
- What the feature does (1–3 sentences)
- Primary entry point(s): route(s) and top-level component(s)
- Key data/entities (e.g., Property, Listing, User)

### 1) Entry points & file map
List the key files for this feature.
- Entry route(s) and where they are defined
- Page/container components
- Feature-specific hooks, utils, context, types

Format:
- `path/to/file` — purpose (1 line)

### 2) Enrolled components (component inventory)
Identify all components involved in the feature.

Include:
- **Top-level feature component(s)** and direct children
- Any feature-specific shared components used by the feature
- Any modals/drawers/popovers and their triggers

For each component, provide:
- Component name + file path
- Role in the feature (what it renders/owns)
- Key props (only those relevant to feature behavior)
- State ownership (where state lives: component state, context, query cache, URL params, etc.)

Also include a compact **component tree** (indentation is fine), starting from the entry component.

### 3) API endpoints & external services
Identify all external dependencies used by the feature.

Include:
- HTTP endpoints (REST/GraphQL) and where they are called from
- Firebase usage (auth/firestore/storage/functions), if present
- Netlify functions usage (e.g. `netlify/functions/*`), if present
- WebSockets / realtime subscriptions (if any)
- Analytics/monitoring (e.g. Sentry), if feature-specific
- Browser integrations (localStorage/sessionStorage/cookies), if used for this feature

For each service/call, provide:
- Service type (REST, Firebase, WebSocket, etc.)
- Function/module that performs the call (file path + exported function name)
- Endpoint/path/topic name and method (if applicable)
- Trigger: what user action or lifecycle causes it
- Data in/out: request params and main response shape (brief)

If an endpoint base URL is configured elsewhere, point to the config file.

### 4) User interactions (complete interaction list)
List **every user interaction** supported by the feature.

Include (as applicable):
- Clicking buttons/links/cards
- Typing in inputs/search bars
- Selecting dates, filters, toggles, checkboxes, radios
- Pagination/infinite scroll
- Sort changes
- Form submit/cancel/reset
- Opening/closing modals
- Navigation events (route changes)
- Map interactions (if any)
- Keyboard interactions (Enter/Escape), if handled

For each interaction, provide:
- UI element (label or component)
- Gesture/event (click, change, submit, keydown, scroll, etc.)
- Handler location (component + function name)
- Resulting behavior (state change, navigation, network call, UI update)

Prefer extracting interactions from event handlers (`onClick`, `onChange`, `onSubmit`, `onKeyDown`, etc.) and from hooks/effects that react to state changes.

### 5) Notes / gaps
- Any ambiguity about what constitutes the feature
- Missing/unclear parts (e.g., endpoints abstracted behind a client)
- Suggested follow-up searches to confirm gaps

---
If you need to search, start broad (feature name, route path, page title) and then narrow to concrete entry files. Always anchor conclusions to code locations.