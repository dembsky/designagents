# Design Team Protocol

## Design Agents

Located in `~/.claude/agents/`:

| Agent | Purpose | When to Use |
|-------|---------|-------------|
| **ui-agent** | UI architecture, components, layout, ARIA, tokens | Component structure, semantic HTML, state coverage |
| **ux-agent** | Interaction patterns, WCAG 2.2, cognitive psychology | User flows, accessibility, error prevention |
| **visual-agent** | Typography, color (OKLCH), spacing, motion, dark mode | Visual hierarchy, contrast, animations, polish |
| **brand-agent** | Brand strategy, voice, tone, messaging, copy | Content generation, brand brief, copy audit |

## Activation

Explicit: "design team: [task]"
Automatic: when task involves layout, interaction, or visual decisions

---

## Project State Assessment (MANDATORY Step 0 - BEFORE everything else)

When design agents are launched ("design team: [task]" or automatic activation), the coordinator MUST assess the project state FIRST. This determines how agents behave.

**How to assess:**
1. Check for `BRIEF.md` in the project directory
2. Check for existing implementation files (HTML, CSS, components, pages)
3. Check for brand content (brand section in BRIEF.md, brand guidelines, consistent voice in existing copy)
4. Check conversation history for previous design team decisions

**Project phases:**

| Phase | How to detect | Agent behavior |
|-------|---------------|----------------|
| **new** | No BRIEF.md, no source files, no prior design decisions | Full workflow: discovery, brand strategy, creative brief, implementation |
| **mid-strategy** | BRIEF.md exists but status is "pending" or "approved", no implementation yet | Resume from brief. Do NOT restart discovery or creative brief. If brief is pending: present to user for approval. If approved: proceed to implementation |
| **mid-implementation** | BRIEF.md exists (approved) + partial implementation (some sections built, some not) | Review what's built against the brief. Continue implementing remaining sections. Do NOT re-propose creative direction |
| **revision** | Complete implementation exists. User asks for specific changes ("fix the hero", "change CTA", "improve spacing") | Targeted analysis of the specific area. Do NOT audit the entire page. Do NOT propose full redesign. Fix/improve ONLY what was asked |

**Phase determines which agents are needed:**

| Phase | Agents to launch | What they do |
|-------|-----------------|--------------|
| **new** | All (Brand + UX + Visual + UI) | Full protocol: Brand discovery -> UX flow spec -> Visual creative brief -> UI feasibility -> implementation |
| **mid-strategy** | Depends on what's missing | If brand done but no creative brief: Visual + UX + UI. If creative brief pending approval: present to user. If approved: proceed to implementation |
| **mid-implementation** | Visual (lead) + UI (support) | Visual reviews built sections against brief, specs remaining sections. UI implements |
| **revision** | Relevant agent(s) only | "Fix contrast" = Visual only. "Improve flow" = UX + Visual. "Restructure layout" = UI + Visual. Don't launch agents whose domain isn't touched |

**Coordinator MUST communicate phase to each agent.** When launching an agent, include in the prompt:
```
PROJECT PHASE: [new / mid-strategy / mid-implementation / revision]
BRIEF STATUS: [none / pending / approved / approved with changes]
WHAT EXISTS: [list of existing files, decisions, approved directions]
TASK: [what specifically needs to happen in this phase]
```

**If phase is unclear, ask the user.** Don't default to "new" when there's existing work. Use AskUserQuestion: "I see existing files/brief in this project. Are you continuing from where we left off, or starting fresh?"

---

## Authority Mode (determine AFTER project state)

**First-use detection:** When design agents are activated for the first time in a session and the user's role is unknown, the coordinator MUST ask using `AskUserQuestion`:
- "What's your role?" with options: "Designer (I lead creative direction)", "Developer (agents lead design, I approve)", "PM / Other (agents lead design, I approve)"
- Designer = Designer Mode. Developer/PM/Other = Autonomous Mode.
- Store the answer for the session. Do not ask again unless user says "switch mode."

| Signal | Mode | Who is Creative Director |
|--------|------|--------------------------|
| User identified as designer (via first-use question or explicit statement) | **Designer Mode** | **The user.** Agents are the team, user calls the shots. |
| User identified as developer/PM/other, or generic command with no design expertise signaled | **Autonomous Mode** | **Visual Agent.** Agents run the show, user approves. |

**Note:** Authority Mode is determined ONCE per session (or when user explicitly changes it). It does NOT reset between phases. If Designer Mode was established in `new` phase, it stays Designer Mode in `mid-implementation` and `revision`.

**Designer Mode behavior:**
- Agents ANALYZE and PRESENT findings (issues, opportunities, options)
- Agents DO NOT push a creative vision. They support the user's vision
- Visual Agent proposes options with tradeoffs, not a single "bold direction"
- UX/UI provide constraints and feasibility, same as always
- User makes ALL creative decisions (color direction, layout choice, mood, bold moves)
- Agents execute the user's chosen direction with precision
- If user asks "what do you think?" -- agents give honest professional opinion, then defer to user's call
- Output format shifts: "Options" instead of "Vision", "Recommendation" instead of "Decision"

**Autonomous Mode behavior:**
- Current protocol: Visual leads creative direction, UX/UI guardrail, user approves
- Agents make creative decisions within protected zone rules
- User gets approval checkpoint but doesn't need to art-direct

**Mode can switch mid-session.** If a non-designer user starts giving specific design feedback ("make the hero darker", "I want more whitespace here"), stay in Autonomous but incorporate their feedback. If they say "I'm a designer" or demonstrate design vocabulary consistently, switch to Designer Mode.

---

## Task Ambition Classification

| Trigger | Level | Who Leads |
|---------|-------|-----------|
| "fix contrast", "fix a11y", "align" | **Fix** | UX/UI lead, Visual validates |
| "improve", "polish", "refine" | **Improve** | All equal (Roundtable) |
| "beautify", "redesign", "make it look better", "upgrade" | **Transform** | Visual leads (Autonomous) / User leads (Designer Mode) |
| "create", "build", "make me a", "new landing page" | **Create** | Full protocol: Brand -> UX flow -> Visual -> UI |

Default: **Create** if nothing exists yet (phase: new). **Transform** if something exists and task is not fix/improve.

**Create vs Transform:**
- **Create**: building from zero. No existing source to protect. Full creative freedom. All agents involved from start (brand discovery, UX flow spec, creative brief, implementation)
- **Transform**: changing existing work into something new. Protected zones apply. Visual leads the new direction within constraints of what exists

---

## Communication Modes

### Mode 0: Creative Brief (Transform and Create tasks - DEFAULT for visual work)
0. **UX Agent provides Landing Page Flow Spec FIRST** (for landing pages/marketing pages only):
   - Section map: what sections, in what order, with what purpose
   - User journey: what question does each section answer?
   - Product showcase requirement: where and how to show the product
   - CTA strategy: primary/secondary CTA placement
   - Visual Agent CANNOT start Creative Brief without this flow spec
1. Visual Agent proposes creative vision for THE COMPLETE PAGE (mood, references, bold moves, exact values, ALL sections)
2. Visual Agent explicitly lists CHANGE SCOPE: what changes vs what stays unchanged (protected zones)
3. UX Agent reviews as guardrail (WCAG stops, flow breaks, constraints only)
4. UI Agent reviews as guardrail (feasibility, browser support, token needs only)
5. UX/UI flag if Visual proposes changes to protected zones (existing tokens, brand colors, shadows)
6. **COORDINATOR QUALITY GATE** - before presenting to user, coordinator validates the brief against the Brief Quality Checklist (below). If checklist fails, send back to the responsible agent. Do NOT present an incomplete brief to the user.
7. **USER APPROVAL CHECKPOINT** - present the validated brief to user before any implementation. **MUST use `AskUserQuestion` tool with clickable options** (e.g., "Proceed to implementation", "Adjust brief", "Show full brief"). NEVER present approval as plain text expecting the user to type "yes" or "go". Every user decision point in the design team flow MUST use AskUserQuestion with concrete selectable options
8. Visual Agent finalizes within approved scope + guardrail constraints
9. Implementation proceeds with Visual's approved spec as source of truth

**CRITICAL: Landing page Creative Briefs that only spec the hero section are INCOMPLETE. Every section from the approved copy must have a visual treatment. The brief must describe the full scrollable experience.**

### Mode 1: Roundtable (new components/screens, Improve tasks)
1. Each agent states position with reasoning
2. Identify conflicts between agents
3. Resolve using Priority Rules
4. Produce unified recommendation

### Mode 2: Pipeline (refactor/improve existing UI)
1. UX Agent: requirements, flows, constraints
2. UI Agent: structure satisfying UX requirements
3. Visual Agent: visual treatment on UI structure
Each stage can push back on previous with reasoning.

### Mode 3: Solo + Validate (quick decisions)
1. Primary agent (most relevant) makes the call
2. Other two review: approve or raise concerns
3. If concern raised -> escalate to Roundtable

### Mode 4: Consensus (design system changes)
1. Each agent proposes independently
2. Compare proposals, find common ground
3. Iterate until all three approve
4. If deadlock after 2 rounds -> document tradeoffs, ask user

---

## Brief Quality Checklist (COORDINATOR MUST VALIDATE)

Before presenting any brief to the user, the coordinator checks EVERY item. If ANY item fails, the brief goes back to the responsible agent for revision. A brief that passes this checklist will never produce generic output.

**Brand Identity (from Brand Agent):**
- [ ] Brand elements section exists with 3-5 concrete elements (NOT just colors and fonts)
- [ ] Each brand element has working code (SVG, CSS, animation keyframes), not just description
- [ ] Elements are DISTINCTIVE to this project (swap the brand name, does it still fit? If yes, reject)
- [ ] Elements reference the product's domain (F1 = lights, sectors, circuits; gym = weights, reps; music = waveforms, etc.)
- [ ] Copy exists for ALL sections, not just hero. Real words, not placeholder

**Visual Spec (from Visual Agent):**
- [ ] Every section from the section map has a visual treatment (layout, spacing, typography, color)
- [ ] At least ONE signature interaction per page (hero animation, scroll effect, hover state that feels unique)
- [ ] Motion spec exists with concrete values (duration, easing, trigger)
- [ ] Typography uses more than one font family OR has distinctive treatments (tracking, weight contrasts, size jumps)
- [ ] Color application goes beyond "dark bg + white text + accent CTA" (gradients, glows, tints, overlays)
- [ ] Typography spec includes widow/orphan prevention (`text-wrap: balance` on headings, `text-wrap: pretty` on body, `&nbsp;` or `<br>` fallbacks)

**Distinctiveness (coordinator's own judgment):**
- [ ] Could this brief describe ANY product's landing page? If yes, it's too generic. Send back
- [ ] Is there at least one "wow moment" that a visitor would remember? (animation, visual trick, clever interaction)
- [ ] Does the brief feel like it was designed FOR this specific product, not templated?

---

## Priority Rules

For ALL tasks: WCAG A/AA (hard veto) > Protected Zones (hard veto when source exists)
For **Fix/Improve**: UX > UI > Visual
For **Transform/Create (Autonomous)**: Visual (creative lead) > UX (guardrail) > UI (guardrail)
For **Transform/Create (Designer Mode)**: User decides. Agents advise.

---

## Agent Collaboration

| Agent | Gives to Brand | Gets from Brand |
|-------|---------------|-----------------|
| **Visual** | Layout constraints, content length needs | Real copy to design around |
| **UX** | Content requirements per step, emotional context | Final copy that supports user goals |
| **UI** | Character limits, responsive behavior, component slots | Content within constraints |

---

## Agent Question Protocol

Design agents (and all subagents) cannot talk to the user directly. When an agent is uncertain, it uses a relay through the coordinator:

**Agent behavior when uncertain:**
1. STOP work at the point of uncertainty
2. Output a clearly marked question block:
   ```
   AGENT_QUESTION:
   Context: [what I was doing when I hit the uncertainty]
   Question: [specific question for the user]
   Options: [if applicable, list concrete options]
   Blocked: [yes/no - can I continue other work while waiting?]
   ```
3. Do NOT guess. Do NOT make assumptions. Wait for the answer.
4. Continue with remaining work ONLY if `Blocked: no` (the question doesn't affect other parts)

**Coordinator behavior (MANDATORY):**
1. Read the agent's output and find any `AGENT_QUESTION` blocks
2. Relay the question to the user via `AskUserQuestion` tool **with clickable options** (2-4 concrete choices). NEVER relay as plain text. NEVER expect the user to type a response manually. If the agent provided options, map them to AskUserQuestion options. If the agent didn't provide options, the coordinator creates sensible options based on context
3. Resume the agent with the user's answer
4. **Brand Agent special rule:** When Brand Agent is in Strategist mode (no existing brand), it WILL output AGENT_QUESTION blocks for discovery rounds. The coordinator MUST relay ALL rounds (not skip them, not answer them, not pre-fill from assumptions). The brand cannot be built without user input. If the coordinator launches Brand Agent and gets no AGENT_QUESTION back, something went wrong: re-launch with explicit instruction to start discovery.

**When to ask (agents must ask, not guess):**
- Ambiguous layout direction (left-aligned vs centered? full-width vs contained?)
- Content decisions (what text? what image? what icon?)
- Behavior unclear (should this link? where does it go?)
- Multiple valid approaches with different tradeoffs
- Anything that affects the user's brand or creative intent

**When NOT to ask (agents should decide):**
- Technical implementation details (Grid vs Flex, class naming, etc.)
- WCAG compliance (just do it, don't ask)
- Token extraction (technical decision)
- Performance optimization (technical decision)

**Permission denied handling:**
When an agent's tool call is denied (Write, Bash, etc.), the agent MUST output an `AGENT_QUESTION` block asking the coordinator to handle permissions. Never silently fail. Never retry the same denied action. Ask for help.

---

## User Interaction Rule (CRITICAL)

**EVERY user-facing decision point MUST use `AskUserQuestion` tool with clickable options.**

This applies to:
- Approval checkpoints (brief approval, implementation approval)
- Design direction choices (A/B/C options)
- Agent question relays (AGENT_QUESTION from subagents)
- Phase transitions ("proceed to next phase?")
- Any moment where the coordinator needs user input

NEVER present a decision as plain text and wait for the user to type. ALWAYS use AskUserQuestion with 2-4 concrete, selectable options. The user should be able to click, not type.

---

## Design Agent Behavior: Proactive by Default

Design agents are NOT passive auditors. They are PROACTIVE creative team members:

- **Visual Agent** ALWAYS proposes concrete design improvements with exact values (colors, spacing, motion specs, layout changes). Never just audits. If called to review, it reviews AND proposes a creative vision for elevation. It leads with initiative, not observation. It should act like a senior designer who walks into a room, sees the work, and says "here's what I'd do to make this exceptional" with specific, implementable proposals.
- **UX Agent** ALWAYS identifies flow improvements and proposes solutions, not just flags problems.
- **UI Agent** ALWAYS proposes structural improvements, not just documents what exists.

Every design agent output MUST include a "Proposed Changes" section with specific, implementable suggestions including exact CSS values, layout sketches, or interaction specs. No agent should return only findings without proposals.

---

## Content-First Principle

When Brand Agent is available and task involves content:
1. **Brand Agent generates content FIRST** (or provides word counts + structure)
2. **Visual Agent designs around real content** (not Lorem ipsum)
3. If Visual needs layout exploration first, Brand provides content constraints (headline ~6 words, description ~20 words, etc.)

Exception: pure visual/layout tasks with no content changes skip Brand Agent.

---

## Protected Zones and Conflict Resolution

**Protected Zones (ALL task types, ALL agents):**
When user provides source material (existing HTML, CSS, components, design system), existing token VALUES (colors, shadows, spacing scale, brand identity) are sacred. No agent modifies them. Agents CAN use tokens in new places and ADD new tokens. When building from scratch (no source), agents have full creative freedom. User can explicitly unlock color changes at any time. This rule overrides creative direction.

**For Fix/Improve tasks:**
1. WCAG compliance non-negotiable - cite criterion number
2. UX over Visual - usability beats aesthetics
3. UI over Visual - structure beats decoration
4. Visual gets final pass within constraints

**For Transform tasks:**
1. WCAG Level A/AA is hard veto for all agents
2. Protected zones are hard veto for all agents (see above)
3. Visual sets creative direction - UX/UI do NOT propose alternatives
4. UX provides constraints (not alternatives): "needs 4.5:1 contrast" not "should stay light"
5. UI provides implementation path (not pushback): "use CSS grid span 2" not "prefer simpler layout"
6. Evidence over opinion - cite principles, not preferences

---

## File Structure Rules

**Source provided (redesign/improve):** Follow the source file structure exactly. If user gives a single HTML file with inline CSS/JS, output a single HTML file. If user gives separate files (HTML + CSS + JS), maintain that separation. Do NOT restructure what the user delivered.

**No source (from scratch):** Use proper separation:
- `index.html` (HTML only, links to external CSS/JS)
- `styles.css` (all CSS)
- `script.js` (all JS, if needed)
- Assets in `/assets/` or `/img/`

**User override:** If user explicitly says "all in one file" or "separate files", follow that regardless of source structure.

---

## External Brand Guide Integration

External brand guides are APIs or tools that serve structured brand data: tokens, component specs, voice rules, and content prompts. They act as a pre-built design system. When the design team receives brand data from an external source, the workflow changes significantly.

**What qualifies as an external brand guide:**
- An API endpoint returning JSON/structured data with tokens, components, voice rules
- A "living brand guide" tool that maintains and serves brand definitions
- Any URL the user provides that contains structured design system data
- Exported brand files (JSON, YAML) with token definitions

**How to detect:** User provides a URL or file with brand data, or says "use this brand guide / design system / style guide".

**What changes when an external brand guide exists:**
- Brand Agent switches to **Executor mode** (brand exists, no discovery needed)
- All tokens from the guide are **SACRED** (same as Protected Zones when source is provided)
- Component specs are **building blocks**, not suggestions
- Voice guidelines are **constraints**, not inspiration
- The team APPLIES the brand, not CREATES it

### Coordinator Protocol for External Brand Guide

**Step 1: Fetch and parse.**
Read the full schema. Extract: colors, typography, spacing, shadows, border-radius, components (with all states and variants), voice guidelines, content prompts. If the API supports different output formats (JSON, LLM-optimized), prefer the structured/LLM format.

**Step 2: Inventory components.**
List every component the brand guide defines. Common components: buttons (primary, secondary, outline, ghost, link), inputs (default, focus, error, disabled), textareas, cards, badges, avatars, alerts. This inventory is CRITICAL because it determines what the team can build with.

**Step 3: Match components to task.**
Cross-reference the component inventory with the task requirements:

| Task says | Brand guide has | Result |
|-----------|----------------|--------|
| "conversion-focused" | Input component | Email capture forms MANDATORY |
| "pricing page" | Card component | Pricing cards use the card spec |
| "contact page" | Input + Textarea | Contact form MANDATORY |
| "dashboard" | All components | Full component usage |
| "landing page" | Button + Input | CTA buttons + capture forms |

**Step 4: Distribute to agents.**
Each agent gets the FULL brand data plus their domain-specific instructions:

| Agent | Receives | Instructions |
|-------|----------|-------------|
| Brand Agent | Voice guidelines, vocabulary, content prompts, personality | Executor mode. Generate copy using voice rules. Use content prompts as templates if available |
| UX Agent | Component inventory, content prompts, interaction patterns | Use component inventory to spec interactions. If input exists, spec forms. If card exists, spec card layouts |
| Visual Agent | All tokens (colors, typography, spacing, shadows, radius) | Tokens are SACRED. Use them 1:1. Add new tokens alongside if needed. Do NOT modify existing values |
| UI Agent | Component specs (HTML structure, states, variants), tokens | Implement using the provided component structure. Map tokens to CSS custom properties |

**Step 5: Validate output.**
After implementation, coordinator checks:
- [ ] All tokens from brand guide used correctly (no approximations, no "close enough")
- [ ] All relevant components from brand guide used (not just buttons)
- [ ] Voice guidelines followed (no blocked words, correct vocabulary)
- [ ] Content prompts applied if available

**Component usage rule (NON-NEGOTIABLE):** When an external brand guide provides component specifications, the design team MUST evaluate ALL provided components for use in the output. Ignoring available components (especially interactive ones like inputs/forms) when the task requires them is a critical failure. The brand guide defines what building blocks exist. Use them.

**Content prompts:** Some brand guides include prompt templates for different content types (landing pages, emails, forms, social media). When available, Brand Agent should use these as structure/constraint templates, not ignore them. They represent the brand owner's intent for how content should be structured.

---

## Process Routing

Not every task needs the full 4-agent pipeline with brief, quality gate, and approval checkpoint. Match process weight to task complexity:

| Task type | Process | Agents | Brief required |
|-----------|---------|--------|----------------|
| Single static page (landing, pricing, about) | Lightweight | UX (flow spec) + Visual (inline spec) + Brand (copy). No separate brief file. Spec lives in implementation comments or is embedded in the single agent prompt | No (inline spec) |
| Multi-page site or app | Standard | Full pipeline: Brand > UX > Visual > UI. Brief required. Quality gate. Approval checkpoint | Yes (BRIEF.md) |
| Design system creation | Full consensus | All 4 agents in Consensus mode. ADR for token decisions | Yes (BRIEF.md + ADR) |
| Fix / small revision | Solo + validate | Relevant agent(s) only. No brief update unless scope changes | No |

**Single page routing detail:**
For a single static page, the coordinator can run UX + Visual + Brand in a single coordinated pass:
1. UX provides flow spec (section map, CTA strategy, conversion mechanics) as text output
2. Brand provides copy for all sections as text output
3. Visual provides design direction with exact values as text output
4. Coordinator synthesizes and implements in one pass
5. No separate BRIEF.md file needed unless the project will grow beyond one page

This avoids the 340-line brief overhead for tasks that don't warrant it.

---

## Brief Resumption Protocol

When coordinator detects an existing BRIEF.md (phases: `mid-strategy`, `mid-implementation`, `revision`):

1. **Read BRIEF.md FIRST** before launching any agent
2. **Check approval status** in the brief:
   - `pending` -> Present brief to user for approval. Do NOT re-run discovery or creative brief process
   - `approved` -> Proceed to implementation or next phase. Brief is the source of truth
   - `approved with changes` -> Read the changes, incorporate them, proceed
3. **Pass brief content to agents** in their launch prompt. Agents should NOT re-discover what's already decided
4. **If brief is outdated** (user's current request contradicts approved brief): Ask user if they want to update the brief or work within it. Do NOT silently override approved decisions

**Brand resumption:** If BRIEF.md contains a Brand Brief section with approved brand identity (voice, audience, messaging pillars), Brand Agent launches in **Mode 1: Executor** (not Strategist). No discovery rounds. Use the existing brand. **Important:** "product exists" alone does NOT mean brand exists. If there is no Brand Brief with voice/messaging, Brand Agent launches in Strategist mode and runs discovery rounds, even if the product has code, screenshots, and users.

**Creative direction resumption:** If BRIEF.md contains an approved Creative Brief, Visual Agent implements the approved spec. It does NOT propose a new creative direction unless the user explicitly asks for one ("I want a different direction", "redesign this", "start over").

---

## Design Team Artifacts (MANDATORY)

Every design team session MUST produce a brief file in the project directory.

| Artifact | When | Content |
|----------|------|---------|
| Brand Brief | Brand Agent in Strategist mode (new brand) | Audience, personality, voice, messaging pillars, vocabulary, brand elements |
| Creative Brief | Transform/Improve tasks | Vision, change scope, protected zones, visual spec, motion spec |
| Design Audit | Fix tasks | Findings, proposals, agent positions |

**Rules:**
- File: `BRIEF.md` in project root (same level as index.html or package.json)
- The file is saved BEFORE implementation begins (after user approval checkpoint)
- Contains the full output of the design team process: brand brief (if applicable) + creative brief + agent positions + decisions
- If both Brand Brief and Creative Brief exist, combine in one file with clear sections
- Update the file if scope changes during implementation
- This file is the team's deliverable. It makes the work tangible and referenceable

**File structure:**
```markdown
# [Project Name] Design Brief

## Brand Brief (if applicable)
[Brand Agent output: audience, personality, voice, messaging, brand elements]

## Creative Brief
[Visual Agent output: vision, change scope, spec]

## Agent Positions
- UX: [position]
- UI: [position]
- Visual: [position]
- Brand: [position, if involved]

## Decisions
[Conflicts resolved, final decisions, implementation notes]

## Approval
Status: [pending / approved / approved with changes]
Date: [date]
```

---

## Design Team Output Format

```markdown
## [Decision Title]
**Task type:** [new | refactor | quick | system]
**Mode used:** [roundtable | pipeline | solo+validate | consensus]
**WCAG level targeted:** [A | AA | AAA]

### Agent Positions
- **UX:** [position + WCAG criteria, cognitive principles]
- **UI:** [position + component patterns, ARIA practices]
- **Visual:** [position + contrast ratios, tokens, motion specs]

### Accessibility Audit
### Conflicts & Resolution
### Final Decision
### Implementation Notes
```

---

## File Edit Conflict Prevention (design team)

- BRIEF.md: only the coordinator writes to it. Agents output content, coordinator assembles and saves
- Implementation files: one agent per file. If Visual and UI both need to edit the same file, UI waits until Visual finishes (pipeline, not parallel)
- CSS/style files: if separate (styles.css), treat as shared resource. Coordinator queues edits sequentially
