# Hero Pattern: Command Center

> **Category**: Developer Tools / Cloud Infrastructure / AI Orchestration
> **Classification**: Operational Telemetry Hero
> **Key Signature**: Dense operational dashboard preview with live status indicators, system topology, and actionable CLI triggers.

---

## 1. Overview & Ideal Use Case

### When to Use

- Infrastructure, DevOps, Cloud platforms, AI agent swarms, and mission-critical SaaS.
- Products where the user value is immediate visibility, real-time control, and operational confidence.
- When the product has actual live data, active agent status, or runtime metrics to showcase.

### When NOT to Use

- Consumer lifestyle products, purely editorial long-form blogs, or single-action waitlist forms.

---

## 2. Layout & Wireframe Architecture

### Desktop Layout (1280px Grid)

```text
+----------------------------------------------------------------------------------+
|                                                                                  |
| H1: Mission-critical control plane for autonomous agents.                        |
| Lead: Deploy, observe, and debug distributed AI agent swarms in real time        |
|       with deterministic Git worktrees and live operational telemetry.            |
|                                                                                  |
| [Deploy Agent Cluster]   [Explore Architecture Docs]                             |
|                                                                                  |
| +------------------------------------------------------------------------------+ |
| | TOP BAR: ● ● ●  cluster-prod-east • p99 latency: 14ms        ● HEALTHY      | |
| +------------------------------------------------------------------------------+ |
| | [Left Panel: Active Workers]  | [Center: Live Trace Stream] | [Right: Node   | |
| | agent-indexer-01 [RUNNING]    | $ git checkout -b feat/...  |  Telemetry]    | |
| | agent-coder-04 [TESTING]      | 10:42:01 analyzing...       | CPU: 24.8%     | |
| | agent-reviewer-02 [IDLE]      | 10:42:03 cargo build [OK]   | Mem: 1.4GB/8GB | |
| |                               | ✓ PR #104 ready for review  | Uptime: 99.998%|
| +------------------------------------------------------------------------------+ |
+----------------------------------------------------------------------------------+
```

### Mobile Collapse Strategy

- Headline & CTAs take 100% viewport height or first screen fold.
- Command Center dashboard collapses into a simplified single-tab card with horizontal scrolling tabs (`Agents`, `Logs`, `Metrics`).

---

## 3. Visual Tokens & Craft

- **Background**: `neon-grid` CSS class (`ASSETS/CSS/neon-grid.css`).
- **Background Frame**: Secondary surface `oklch(0.141 0.005 285.823)` with radius `14px`.
- **Specular Highlight**: `inset 0 1px 0 rgba(255, 255, 255, 0.08)`.
- **Border**: `1px solid rgba(255, 255, 255, 0.08)`.
- **Status Dots**: Pulsing emerald green dot `oklch(0.627 0.194 149.214)` with `animate-pulse`.
- **Code & Telemetry**: Monospace font (`JetBrains Mono`), font size `13px`, line-height `1.4x`.

---

## 4. Copy Hierarchy

1. **Display H1**: Sentence case, 48px - 64px, weight 600, tracking `-0.035em`.
2. **Lead Paragraph**: 18px - 19px, weight 450, color muted gray.
3. **Action Pair**: Primary conversion action (Deploy Agent Cluster) + Secondary technical documentation (Explore Architecture Docs).

---

## 5. Runnable HTML Demo Component

```html
<!-- TRYLLE_AGENTIC: Command Center Hero Demo -->
<section class="relative min-h-screen w-full px-4 sm:px-6 lg:px-8 pt-20 pb-16 flex flex-col items-center justify-center font-sans antialiased text-[oklch(0.985_0_0)]" style="background: oklab(0.1507 0.00091143 -0.00317164);">
  <div class="max-w-7xl w-full mx-auto flex flex-col items-center text-center">

    <!-- Environment Pill -->
    <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full text-[11px] font-semibold tracking-wider uppercase border border-white/10 bg-white/[0.03] shadow-[inset_0_1px_0_rgba(255,255,255,0.06)] mb-6">
      <span class="w-2 h-2 rounded-full animate-pulse" style="background: oklch(0.627 0.194 149.214);"></span>
      <span class="text-[oklch(0.705_0.015_286.067)]">Agent Cluster v3.8 • 18 Nodes Active</span>
    </div>

    <!-- H1 Headline -->
    <h1 class="text-4xl sm:text-5xl lg:text-6xl font-semibold tracking-[-0.035em] leading-[1.1] max-w-4xl text-white">
      Mission-critical control plane for autonomous agents.
    </h1>

    <!-- Subtitle -->
    <p class="mt-5 text-base sm:text-lg max-w-2xl text-[oklch(0.705_0.015_286.067)] font-[450] leading-relaxed">
      Deploy, monitor, and debug distributed AI agent swarms in real time with deterministic Git worktrees and unified telemetry.
    </p>

    <!-- CTAs -->
    <div class="mt-8 flex flex-wrap items-center justify-center gap-3">
      <!-- Variant 4: Ship Green -->
      <button class="inline-flex items-center justify-center px-5 py-2.5 text-sm font-medium text-white rounded-lg transition-transform active:scale-[0.98] shadow-[inset_0_1px_0_rgba(255,255,255,0.4),0_2px_8px_rgba(0,0,0,0.3)] border border-white/20" style="background: oklch(0.627 0.194 149.214);">
        Deploy Agent Cluster
      </button>
      <!-- Variant 1: Translucent Glass -->
      <button class="inline-flex items-center justify-center px-5 py-2.5 text-sm font-medium text-white rounded-lg transition-colors hover:bg-white/[0.2] border border-white/10 shadow-[inset_0_1px_0_rgba(255,255,255,0.15)]" style="background: oklab(0.999994 0.0000455678 0.0000200868 / 0.15);">
        Explore Architecture Docs
      </button>
    </div>

    <!-- Command Center Panel -->
    <div class="mt-14 w-full max-w-5xl rounded-[14px] border border-white/10 text-left overflow-hidden shadow-[inset_0_1px_0_rgba(255,255,255,0.08),0_8px_32px_rgba(0,0,0,0.4)]" style="background: oklch(0.141 0.005 285.823);">

      <!-- Panel Header Bar -->
      <div class="flex items-center justify-between px-4 py-3 border-b border-white/10 bg-white/[0.02]">
        <div class="flex items-center gap-2">
          <span class="w-3 h-3 rounded-full bg-white/20"></span>
          <span class="w-3 h-3 rounded-full bg-white/20"></span>
          <span class="w-3 h-3 rounded-full bg-white/20"></span>
          <span class="ml-2 text-xs font-mono text-white/60">cluster-prod-east • p99 latency: 14ms</span>
        </div>
        <div class="flex items-center gap-2 text-xs font-mono">
          <span class="inline-block w-2 h-2 rounded-full" style="background: oklch(0.627 0.194 149.214);"></span>
          <span class="text-white/80">HEALTHY</span>
        </div>
      </div>

      <!-- Dashboard Body: 3-column layout -->
      <div class="grid grid-cols-1 md:grid-cols-3 divide-y md:divide-y-0 md:divide-x divide-white/10 text-xs font-mono">

        <!-- Left: Agent Tree -->
        <div class="p-4 space-y-3">
          <div class="text-[11px] uppercase tracking-wider text-white/40 font-semibold">Active Workers</div>
          <div class="flex items-center justify-between py-1.5 px-2 rounded bg-white/[0.02] border border-white/5">
            <span class="text-white/90">agent-indexer-01</span>
            <span class="text-[10px] px-1.5 py-0.5 rounded text-white" style="background: oklch(0.627 0.194 149.214);">RUNNING</span>
          </div>
          <div class="flex items-center justify-between py-1.5 px-2 rounded bg-white/[0.02] border border-white/5">
            <span class="text-white/90">agent-coder-04</span>
            <span class="text-[10px] px-1.5 py-0.5 rounded text-white bg-blue-500/20 text-blue-400">TESTING</span>
          </div>
          <div class="flex items-center justify-between py-1.5 px-2 rounded bg-white/[0.02] border border-white/5">
            <span class="text-white/90">agent-reviewer-02</span>
            <span class="text-[10px] px-1.5 py-0.5 rounded text-white/50 bg-white/10">IDLE</span>
          </div>
        </div>

        <!-- Center: Live Execution Log -->
        <div class="p-4 space-y-2 col-span-1 md:col-span-1 bg-black/20">
          <div class="text-[11px] uppercase tracking-wider text-white/40 font-semibold">Live Trace Stream</div>
          <div class="text-white/70 space-y-1">
            <p><span class="text-blue-400">$</span> git checkout -b feat/agentic-cache</p>
            <p><span class="text-white/40">10:42:01</span> analyzing codebase dependencies...</p>
            <p><span class="text-white/40">10:42:03</span> cargo build --release <span class="text-green-400">[OK]</span></p>
            <p><span class="text-white/40">10:42:05</span> 48 tests passed (0 errors)</p>
            <p class="text-emerald-400">✓ Pull request #104 ready for review</p>
          </div>
        </div>

        <!-- Right: Telemetry Metrics -->
        <div class="p-4 space-y-3">
          <div class="text-[11px] uppercase tracking-wider text-white/40 font-semibold">Node Telemetry</div>
          <div>
            <div class="flex justify-between text-white/60 mb-1">
              <span>CPU Utilization</span>
              <span class="text-white">24.8%</span>
            </div>
            <div class="w-full h-1.5 rounded-full bg-white/10 overflow-hidden">
              <div class="h-full bg-[#0071e3]" style="width: 25%;"></div>
            </div>
          </div>
          <div>
            <div class="flex justify-between text-white/60 mb-1">
              <span>Memory Pool</span>
              <span class="text-white">1.4 GB / 8 GB</span>
            </div>
            <div class="w-full h-1.5 rounded-full bg-white/10 overflow-hidden">
              <div class="h-full" style="width: 18%; background: oklch(0.627 0.194 149.214);"></div>
            </div>
          </div>
          <div class="pt-2 border-t border-white/5 flex justify-between text-white/50">
            <span>Uptime: 99.998%</span>
            <span class="text-emerald-400">SOC2 Type II</span>
          </div>
        </div>

      </div>

    </div>

  </div>
</section>
```
