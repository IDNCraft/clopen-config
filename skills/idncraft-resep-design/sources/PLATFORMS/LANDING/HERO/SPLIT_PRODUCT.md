# Hero Pattern: Split Product

> **Category**: B2B SaaS / Product Showcase / Interactive Tools
> **Classification**: Balanced 50/50 Product Preview Hero
> **Key Signature**: Asymmetric two-column layout placing high-conviction value proposition on the left and an interactive, inspectable UI preview on the right.

---

## 1. Overview & Ideal Use Case

### When to Use

- SaaS products where visual UI clarity is the primary selling trigger.
- When prospective users need to see the actual software interface, diff view, or editor before converting.
- Products with a high-utility workflow that can be understood in a single screenshot or live sandbox.

### When NOT to Use

- Abstract concepts without any tangible UI or software artifacts.

---

## 2. Layout & Wireframe Architecture

### Desktop Layout (1280px Grid)

```text
+----------------------------------------------------------------------------------+
| LEFT COLUMN (50% / 6 Cols)                  | RIGHT COLUMN (50% / 6 Cols)        |
|                                             |                                    |
| H1: Ship code directly                      | +--------------------------------+ |
| from prompt to merged                       | | Mac Window Frame (3 dots)      | |
| pull request.                               | | src/engine/orchestrator.ts     | |
|                                             | | PR #89 • MERGEABLE             | |
| Body: Automate routine boilerplate,         | +--------------------------------+ |
| run integration tests in sandboxed          | | // Autonomous refactor:        | |
| worktrees, and review agentic pull          | | - legacySingleThreadRunner()   | |
| requests with cryptographic confidence.     | | + parallelAgentSwarm(workers:8)| |
|                                             | |                                | |
| [Start Shipping Free] [View Interactive Demo]| | [✓] 18 tests passed (0.14s)   | |
|                                             | |              [Inspect Branch]  | |
| Avatars + 'Trusted by 4,200+ engineers'     | +--------------------------------+ |
+----------------------------------------------------------------------------------+
```

### Mobile Collapse Strategy

- Left column (headline, copy, and CTAs) displays first.
- Right column (product frame) stacks directly underneath with full width and touch scroll.

---

## 3. Visual Tokens & Craft

- **Background**: `octa-starfield` CSS class (`ASSETS/CSS/octa-starfield.css`).
- **Product Container**: Surface `oklch(0.141 0.005 285.823)`, radius `14px`, hairline border `1px solid rgba(255,255,255,0.08)`.
- **Top Bar Window Controls**: 3 subtle dots (red, yellow, green) with opacity 0.6.
- **Diff Highlights**: Inset green highlight `rgba(214, 246, 226, 0.1)` for additions, red highlight for removals.
- **Specular Bevel**: `inset 0 1px 0 rgba(255, 255, 255, 0.06)`.

---

## 4. Runnable HTML Demo Component

```html
<!-- TRYLLE_AGENTIC: Split Product Hero Demo -->
<section class="relative min-h-screen w-full px-4 sm:px-6 lg:px-8 py-20 flex items-center justify-center font-sans antialiased text-[oklch(0.985_0_0)]" style="background: oklab(0.1507 0.00091143 -0.00317164);">
  <div class="max-w-7xl w-full mx-auto grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">

    <!-- Left Column: Copy & Actions (6 Cols) -->
    <div class="lg:col-span-6 flex flex-col items-start text-left">

      <h1 class="text-4xl sm:text-5xl lg:text-[56px] font-semibold tracking-[-0.035em] leading-[1.1] text-white">
        Ship code directly from prompt to merged pull request.
      </h1>

      <p class="mt-6 text-base sm:text-lg text-[oklch(0.705_0.015_286.067)] font-[450] leading-relaxed max-w-xl">
        Automate routine boilerplate, run integration tests in sandboxed worktrees, and review agentic pull requests with cryptographic confidence.
      </p>

      <div class="mt-8 flex flex-wrap items-center gap-3">
        <!-- Variant 4: Ship Green -->
        <button class="px-5 py-2.5 text-sm font-medium text-white rounded-lg transition-transform active:scale-[0.98] shadow-[inset_0_1px_0_rgba(255,255,255,0.4),0_2px_8px_rgba(0,0,0,0.3)] border border-white/20" style="background: oklch(0.627 0.194 149.214);">
          Start Shipping Free
        </button>
        <!-- Variant 2: Neutral Surface -->
        <button class="px-5 py-2.5 text-sm font-medium text-[oklch(0.985_0_0)] rounded-lg transition-colors hover:bg-white/[0.08] border border-white/10" style="background: oklch(0.28 0 0);">
          View Interactive Demo
        </button>
      </div>

      <!-- Trust Social Proof -->
      <div class="mt-12 flex items-center gap-4 text-xs text-white/50 border-t border-white/10 pt-6 w-full">
        <div class="flex -space-x-2">
          <div class="w-7 h-7 rounded-full border border-black bg-neutral-700 flex items-center justify-center text-[10px] text-white font-bold">MK</div>
          <div class="w-7 h-7 rounded-full border border-black bg-neutral-600 flex items-center justify-center text-[10px] text-white font-bold">JS</div>
          <div class="w-7 h-7 rounded-full border border-black bg-neutral-800 flex items-center justify-center text-[10px] text-white font-bold">AL</div>
        </div>
        <span>Trusted by <strong class="text-white font-medium">4,200+ software engineers</strong> shipping production code</span>
      </div>
    </div>

    <!-- Right Column: Interactive Diff / Product Frame (6 Cols) -->
    <div class="lg:col-span-6 w-full">
      <div class="rounded-[14px] border border-white/10 shadow-[inset_0_1px_0_rgba(255,255,255,0.08),0_12px_40px_rgba(0,0,0,0.5)] overflow-hidden" style="background: oklch(0.141 0.005 285.823);">

        <!-- Window Title Bar -->
        <div class="flex items-center justify-between px-4 py-3 border-b border-white/10 bg-white/[0.02]">
          <div class="flex items-center gap-2">
            <span class="w-2.5 h-2.5 rounded-full bg-[#ff5f56]/70"></span>
            <span class="w-2.5 h-2.5 rounded-full bg-[#ffbd2e]/70"></span>
            <span class="w-2.5 h-2.5 rounded-full bg-[#27c93f]/70"></span>
            <span class="ml-2 text-xs font-mono text-white/60">src/engine/orchestrator.ts</span>
          </div>
          <span class="text-[11px] font-mono px-2 py-0.5 rounded bg-white/5 text-emerald-400 border border-emerald-500/20">PR #89 • MERGEABLE</span>
        </div>

        <!-- Code Diff Inspection -->
        <div class="p-5 font-mono text-xs leading-relaxed overflow-x-auto space-y-1">
          <div class="text-white/40">// Autonomous refactor: optimize task scheduling</div>
          <div class="text-white/70">export async function scheduleExecution(pipeline: Pipeline) {</div>
          <div class="text-white/50 pl-4">const context = await buildSandboxWorktree();</div>
          <div class="bg-red-500/10 text-red-300 pl-4 py-0.5 rounded -mx-2 px-2 border-l-2 border-red-500">
            - const results = await legacySingleThreadRunner(pipeline);
          </div>
          <div class="bg-emerald-500/10 text-emerald-300 pl-4 py-0.5 rounded -mx-2 px-2 border-l-2 border-emerald-500">
            + const results = await parallelAgentSwarm(pipeline, { workers: 8 });
          </div>
          <div class="text-white/70 pl-4">return verifyChecksum(results);</div>
          <div class="text-white/70">}</div>
        </div>

        <!-- Live CI Execution Footer -->
        <div class="px-5 py-3 border-t border-white/10 bg-white/[0.01] flex items-center justify-between text-xs font-mono">
          <div class="flex items-center gap-2 text-emerald-400">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/></svg>
            <span>All 18 unit tests passed (0.14s)</span>
          </div>
          <button class="px-3 py-1 rounded text-[11px] font-semibold text-white bg-[#0071e3] hover:bg-[#0071e3]/80 transition">
            Inspect Branch
          </button>
        </div>

      </div>
    </div>

  </div>
</section>
```
