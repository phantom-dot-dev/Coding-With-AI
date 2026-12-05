### Figma/Penpot + MCP vs HTML Design File:
For agentic AI development, using an MCP (Model Context Protocol) server is far superior to converting a design file into static HTML (even with HTML live specs).

Through MCP server connected with harness, coding agent can access a live, queryable connection to the actual design architecture, component hierarchy, and design tokens.

### Penpot MCP Connection (Free):
Enable the MCP server on Penpot, get access json code from there, connect it with the harness (opencode, etc).

"A harness is the software wrapper—including CLI/UI, file and shell tools, context management, and execution loops—that turns a raw LLM into a coding agent. ie, claude, opencode, antigravity-cli, etc"


### MCP Server alternative:
About 80–90% of an MCP server's accuracy is achievable using a structured HTML "Living Spec" combined with a tokens.json file, provided you author the HTML cleanly for the agent rather than relying on raw auto-exported HTML.

A HTML Live specs serves as both a human-readable visual prototype and a machine-readable design contract for AI coding agents.

In a nutshell, an HTML file containing design Tokens via CSS Variables, semantic structure over `<div>`, custom data attribute (`data-component="PrimaryButton"`, `data-layout="vstack"`, or `data-bind="user.email"`)

Pros (vs MCP):
- zero-latency offline speed, 
- Git version control, and 
- zero MCP token/call overhead

Cons (vs MCP):
- agent cannot automatically push screenshots back onto the design board to visually verify if it work



### HTML Live Specs Creation & `tokens.json` file:
To achieve close to a MCP's benefit, provide both `tokens.json` (export from the penpot/figma) and the html file together to the agent.

For creating the HTML live specs, focus on

1. Replace Hardcoded Styles with Design Token Variables

Bad- `<div style="color: #2563EB; padding: 16px;">`
Good- `<div style="color: var(--color-primary-600); padding: var(--space-4);">`

2. Map to Your Codebase Components via data-component

```html
<!-- Tells the agent: Do not build a new button; import your existing <Button /> -->
<button 
  data-component="Button" 
  data-variant="primary" 
  data-size="md"
  data-state="loading">
  Save Changes
</button>
```

3. Use Native Flexbox/Grid Instead of Absolute Positioning
MCP servers give agents layout constraints (hug, fill, gap, alignment). In your HTML spec, strictly use modern CSS Grid and Flexbox classes or inline layout rules (display: flex; gap: var(--space-3); justify-content: space-between;) so the agent understands responsive behavior rather than guessing coordinates.


4. Embed Behavioral & State Notes via HTML Comments or `<aside>`


```html
<!-- @agent-spec: 
  - Fetch data from GET /api/v1/projects
  - Show <EmptyState /> if array is empty
  - Collapse sidebar below 768px 
-->
<section id="project-grid" class="grid grid-cols-3 gap-6">
  ...
</section>
```

### HTML Live Specs for Web:
Include the file as `specs/dashboard-spec.html` (or any other name) in project repo and instruct the agent in `AGENTS.md` or `.clinerules` to treat data-component attributes and CSS variables as strict implementation contracts

* Complete Starter Template (design-spec.html)


```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Feature Spec: User Settings Card</title>
  <style>
    /* 1. DESIGN TOKENS (Maps to your tailwind.config or theme.css) */
    :root {
      --color-surface: #ffffff;
      --color-border: #e2e8f0;
      --color-text-primary: #0f172a;
      --color-text-muted: #64748b;
      --space-sm: 8px;
      --space-md: 16px;
      --space-lg: 24px;
      --radius-md: 8px;
    }

    /* 2. LAYOUT CONSTRAINTS (Semantic Flexbox/Grid) */
    .spec-card {
      display: flex;
      flex-direction: column;
      gap: var(--space-md);
      padding: var(--space-lg);
      background: var(--color-surface);
      border: 1px solid var(--color-border);
      border-radius: var(--radius-md);
      max-width: 480px;
    }
    .spec-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
  </style>
</head>
<body>

  <!-- 3. COMPONENT MAPPING & BEHAVIORAL ANNOTATIONS -->
  <!-- @agent-instruction: Implement using existing UI primitives from @/components/ui -->
  <article class="spec-card" data-component="Card">
    
    <header class="spec-header">
      <h2 style="color: var(--color-text-primary); margin: 0;">Profile Visibility</h2>
      <span data-component="Badge" data-variant="success">Active</span>
    </header>

    <p style="color: var(--color-text-muted); margin: 0;">
      Control whether your public portfolio is visible to search engines.
    </p>

    <!-- @agent-state: Toggle triggers PATCH /api/user/preferences with optimistic UI -->
    <div style="display: flex; justify-content: space-between; align-items: center;">
      <label for="public-toggle">Public Profile</label>
      <input id="public-toggle" type="checkbox" data-component="Switch" checked />
    </div>

  </article>

</body>
</html>
```

### HTML Live Specs for Mobile (SwiftUI/Compose):
To achieve MCP-level accuracy for iOS and Android using an HTML Living Spec, treat the HTML strictly as an abstract layout tree and map CSS Flexbox/Grid rules directly to native layout primitives (SwiftUI Stacks / Jetpack Compose Columns & Rows) via explicit data-* contracts.
Because mobile platforms do not render DOM or CSS, an agent reading a web-oriented HTML file will otherwise waste tokens guessing how display: flex or 16px translates to VStack, LazyColumn, dp, or pt.

1. Translate Web CSS to Mobile Layout Primitives

Replace web-specific CSS units and responsive breakpoints with mobile-native tokens and semantic layout wrappers:
• Units (px → pt / dp): Define CSS custom properties using logical mobile units (--space-md: 16px), and instruct your agent in AGENTS.md to parse all px values in the spec as density-independent pixels (dp on Android, pt on iOS) and font sizes as scalable points (sp / Dynamic Type).
• Containers (div → Stacks & Lists): Explicitly tag layout containers with data-layout attributes so the agent knows whether to render a static stack or a virtualized scrolling list.
• Safe Areas & System Bars: Include explicit mobile viewport annotations (data-safe-area="top,bottom") so the agent wraps screens in Scaffold (Compose) or .safeAreaInset() (SwiftUI) rather than hardcoding status bar padding.

HTML Spec Pattern	SwiftUI Translation	Jetpack Compose Translation
data-layout="vstack" (flex-direction: column)	VStack(alignment: ..., spacing: ...)	Column(verticalArrangement = Arrangement.spacedBy(...))
data-layout="hstack" (flex-direction: row)	HStack(alignment: ..., spacing: ...)	Row(horizontalArrangement = Arrangement.spacedBy(...))
data-layout="zstack" (position: relative)	ZStack(alignment: ...)	Box(contentAlignment = ...)
data-layout="scroll-list"	ScrollView { LazyVStack { ... } }	LazyColumn(...)
flex: 1	.frame(maxWidth: .infinity) / Spacer()	Modifier.weight(1f)


2. Mobile-Specific HTML Living Spec Template (mobile-spec.html)

Save this template in your repository (e.g., specs/wallet-screen.html). Notice how data-component, data-bind, and data-nav give the agent exact native types without writing platform-specific code twice.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <!-- Simulates mobile viewport for visual preview in browser -->
  <meta name="viewport" content="width=390, initial-scale=1.0" />
  <title>Mobile Spec: Transaction Detail</title>
  <style>
    /* 1. MOBILE DESIGN TOKENS (1px = 1dp on Android / 1pt on iOS) */
    :root {
      --color-bg-primary: #0f172a;
      --color-surface-card: #1e293b;
      --color-accent: #38bdf8;
      --color-text-primary: #f8fafc;
      --color-text-secondary: #94a3b8;

      --space-xs: 4px;
      --space-sm: 8px;
      --space-md: 16px;
      --space-lg: 24px;

      --radius-card: 16px;
      --font-title-lg: 24px;
      --font-body: 16px;
    }

    /* Visual preview styling so you can inspect the spec in any browser */
    body {
      margin: 0;
      width: 390px;
      min-height: 844px;
      background: var(--color-bg-primary);
      color: var(--color-text-primary);
      font-family: -apple-system, BlinkMacSystemFont, "Roboto", sans-serif;
      display: flex;
      flex-direction: column;
    }
    .vstack { display: flex; flex-direction: column; }
    .hstack { display: flex; flex-direction: row; align-items: center; }
    .spacer { flex: 1; }
  </style>
</head>
<body>

  <!-- 2. SCREEN & NAVIGATION CONTRACT -->
  <!-- @agent-screen: 
       - Route: /transactions/{id}
       - SafeArea: Respect top status bar and bottom home indicator
       - State: Observe TransactionViewModel.uiState (Loading | Success | Error)
  -->
  <main data-component="ScreenScaffold" data-safe-area="top,bottom" class="vstack" style="flex: 1; padding: var(--space-md); gap: var(--space-lg);">

    <!-- Top Navigation Bar -->
    <header data-component="TopAppBar" data-layout="hstack" class="hstack" style="justify-content: space-between;">
      <button data-component="IconButton" data-icon="arrow-left" data-action="navigateBack">Back</button>
      <span style="font-size: var(--font-body); font-weight: 600;">Receipt</span>
      <button data-component="IconButton" data-icon="share" data-action="shareReceipt">Share</button>
    </header>

    <!-- Scrollable Content Body -->
    <section data-layout="scroll-list" class="vstack" style="gap: var(--space-md); flex: 1;">
      
      <!-- Summary Card -->
      <article data-component="SurfaceCard" class="vstack" style="background: var(--color-surface-card); padding: var(--space-lg); border-radius: var(--radius-card); gap: var(--space-sm); align-items: center;">
        <span style="color: var(--color-text-secondary); font-size: var(--font-body);" data-bind="transaction.merchantName">
          Blue Bottle Coffee
        </span>
        <h1 style="font-size: var(--font-title-lg); margin: 0;" data-bind="transaction.formattedAmount">
          -$6.50
        </h1>
        <span data-component="StatusPill" data-variant="completed" data-bind="transaction.status">
          Completed
        </span>
      </article>

      <!-- Key-Value Metadata List -->
      <div data-component="InfoGroup" class="vstack" style="background: var(--color-surface-card); padding: var(--space-md); border-radius: var(--radius-card); gap: var(--space-md);">
        <div data-layout="hstack" class="hstack">
          <span style="color: var(--color-text-secondary);">Date</span>
          <div class="spacer"></div>
          <span data-bind="transaction.formattedDate">Nov 19, 2026</span>
        </div>
        <div data-layout="hstack" class="hstack">
          <span style="color: var(--color-text-secondary);">Card</span>
          <div class="spacer"></div>
          <span data-bind="transaction.cardLastFour">•••• 4242</span>
        </div>
      </div>

    </section>

    <!-- Sticky Bottom Action -->
    <footer data-layout="vstack" class="vstack">
      <button data-component="PrimaryButton" data-action="reportIssue" style="background: var(--color-accent); padding: var(--space-md); border-radius: var(--radius-card); border: none; font-weight: 600;">
        Report an Issue
      </button>
    </footer>

  </main>

</body>
</html>
```

3. Add a Translation Rule Block to AGENTS.md

An HTML Living Spec only matches an MCP server's precision when your coding agent has strict translation rules in its root instructions ( or .cursorrules):
markdown

* Mobile HTML Living Spec Rules

When implementing screens from `specs/*.html`:
1. **Never generate WebViews or HTML.** Translate DOM nodes into native UI components.
2. **Units:** Treat every `px` value in `:root` or inline styles as `dp` (Android Compose) or `pt` (iOS SwiftUI). Map font sizes to scalable typography (`MaterialTheme.typography` or SwiftUI `.font()`).
3. **Layouts:** Map `data-layout="vstack"` to `Column` / `VStack`, `hstack` to `Row` / `HStack`, `zstack` to `Box` / `ZStack`, and `scroll-list` to `LazyColumn` / `LazyVStack`.
4. **Components:** Any element with `data-component="X"` must import and use the existing component `X` from our design system module rather than building custom primitives.
5. **Data & Actions:** Bind `data-bind` attributes to properties on the screen's `UiState` / `ObservableObject`, and wire `data-action` attributes to intent/event callbacks.
Use code with caution.

4. Closing the Visual Verification Loop (Replacing Bidirectional MCP)

The one capability an MCP server has that a static file lacks is pushing screenshots back to the design canvas. You can replicate this locally on mobile:
1. Have your agent build the screen from specs/*.html.
2. Instruct the agent to run a headless UI snapshot test (e.g., Paparazzi or Roborazzi on Android; swift-snapshot-testing on iOS) or capture an emulator screenshot via adb exec-out screencap -p > actual.png / xcrun simctl io booted screenshot actual.png.
3. Open specs/*.html in a headless browser at 390x844 to capture expected.png and have your vision-capable agent compare expected.png against actual.png to self-correct spacing or alignment drift.
If you'd like, let me know:
• Your mobile UI stack (SwiftUI, Jetpack Compose, Kotlin Multiplatform, Flutter, etc.)
• Whether you want a cross-platform component mapping table or a headless visual diff script (adb / simctl + Playwright)
I can tailor the exact AGENTS.md rules and verification setup for your project.



### What will specs.md will contain:
- Color Palette
    - Background color: Background, Surface, SurfaceElevated, Surface Bright
    - Brand: Primary, Secondary, Primary Light, Primary Dark
    - Semantic : Success/Done, Streak/Amber, Accent/Pink, Destructive/Red
    - Text: Text Primary, Text Secondary, Text Tertiary, Border
    - Day Picker (App Specific): Day Selected, Day Unselected
- Typography (Download the ttf fonts and supply along the html design spec file)
    - Heading: 
        - Dispaly (Heading 1) <FontName> <weight>, - - Heading (Heading 2) <FontName> <weight> , - Title (Heading 3), 
        - Body, 
        - Caption, 
        - etc
- App Designed app Screens
- etc
