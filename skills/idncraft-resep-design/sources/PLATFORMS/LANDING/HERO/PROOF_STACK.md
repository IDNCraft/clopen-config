# Hero Pattern: Proof Stack

> **Category**: Enterprise SaaS / Performance Critical Infrastructure / FinTech
> **Classification**: Metric-Heavy Social Proof Hero
> **Key Signature**: Large numerical benchmarks, verified customer metrics, and certification badges positioned directly in the initial viewport fold.

---

## 1. Overview & Ideal Use Case

### When to Use

- High-stakes B2B tools where purchasing decisions are made by technical leaders or risk managers.
- When PRD contains verified speedups, uptime figures, cost reductions, or Fortune 500 adoption stats.
- When convincing proof outweighs emotional marketing.

### When NOT to Use

- Greenfield startups with zero real metrics or mock placeholder data.

---

## 2. Layout & Wireframe Architecture

### Desktop Layout (1280px Grid)

```text
+----------------------------------------------------------------------------------+
|                                                                                  |
| H1: The verified enterprise platform for autonomous code delivery.               |
| Subhead: Empirically proven to compress pull-request lifecycles from days        |
|          to seconds with zero manual merge regressions.                           |
|                                                                                  |
| [Schedule Technical Briefing]     [Download Benchmark Study (PDF)]               |
|                                                                                  |
| +------------------------------------------------------------------------------+ |
| | [Metric Card 1]       | [Metric Card 2]       | [Metric Card 3]              | |
| | 10x                   | 99.999%               | < 140ms                      | |
| | Faster PR Turnaround  | Guaranteed SLA Uptime | Agent Dispatch Latency       | |
| +------------------------------------------------------------------------------+ |
|                                                                                  |
| Powering autonomous delivery at engineering-first companies                      |
| Monotone Logos: DATACORP  CLOUDFLOW  SYNTHEX  OCTA_CORE  VORTEX.IO              |
+----------------------------------------------------------------------------------+
```

### Mobile Collapse Strategy

- Metric cards switch to a 2x2 grid or single-column stack.
- Customer logos scroll horizontally in a fade-out carousel.

---

## 3. Visual Tokens & Craft

- **Background**: `constellation.webp` as actual `background-image` on `body` with `background-size: cover`, `background-attachment: fixed`, plus dark gradient overlay via `body::before` pseudo-element.
- **Metric Numbers**: 40px - 48px, weight 600, color `oklch(0.985 0 0)`, letter-spacing `-0.02em`, `font-mono`.
- **Card Backgrounds**: Surface `oklch(0.141 0.005 285.823)`, radius `10px`, inner bevel `inset 0 1px 0 rgba(255,255,255,0.05)`.
- **Logos**: Filter `grayscale(100%) opacity(0.5)` with hover transition to `opacity(0.9)`.

---

## 4. Runnable HTML Demo Component

```html
<!-- TRYLLE_AGENTIC: Proof Stack Hero Demo -->
<section class="relative min-h-screen w-full px-4 sm:px-6 lg:px-8 py-20 flex flex-col items-center justify-center font-sans antialiased text-[oklch(0.985_0_0)]" style="background: oklab(0.1507 0.00091143 -0.00317164);">
  <div class="max-w-6xl w-full mx-auto flex flex-col items-center text-center">

    <!-- H1 Headline -->
    <h1 class="text-4xl sm:text-5xl lg:text-6xl font-semibold tracking-[-0.035em] leading-[1.1] max-w-4xl text-white">
      The verified enterprise platform for autonomous code delivery.
    </h1>

    <!-- Lead Body -->
    <p class="mt-5 text-base sm:text-lg text-[oklch(0.705_0.015_286.067)] font-[450] max-w-2xl leading-relaxed">
      Empirically proven to compress pull-request lifecycles from days to seconds with zero manual merge regressions.
    </p>

    <!-- CTAs -->
    <div class="mt-8 flex flex-wrap items-center justify-center gap-3">
      <button class="px-5 py-2.5 text-sm font-medium text-white rounded-lg transition-transform active:scale-[0.98] shadow-[inset_0_1px_0_rgba(255,255,255,0.4),0_2px_8px_rgba(0,0,0,0.3)] border border-white/20" style="background: oklch(0.627 0.194 149.214);">
        Schedule Technical Briefing
      </button>
      <button class="px-5 py-2.5 text-sm font-medium text-white rounded-lg transition-colors hover:bg-white/[0.08] border border-white/10" style="background: oklch(0.28 0 0);">
        Download Benchmark Study (PDF)
      </button>
    </div>

    <!-- 3-Column Proof Stack Grid -->
    <div class="mt-16 w-full grid grid-cols-1 md:grid-cols-3 gap-6 text-left">

      <!-- Metric 1 -->
      <div class="p-6 rounded-[14px] border border-white/10 shadow-[inset_0_1px_0_rgba(255,255,255,0.06),0_8px_24px_rgba(0,0,0,0.3)]" style="background: oklch(0.141 0.005 285.823);">
        <div class="text-4xl sm:text-5xl font-bold tracking-tight text-white mb-2 font-mono">10x</div>
        <div class="text-sm font-semibold text-white/90 mb-1">Faster PR Turnaround</div>
        <div class="text-xs text-[oklch(0.705_0.015_286.067)] leading-relaxed">
          Autonomous testing and conflict resolution reduces average merge time from 42 hours to 4 minutes.
        </div>
      </div>

      <!-- Metric 2 -->
      <div class="p-6 rounded-[14px] border border-white/10 shadow-[inset_0_1px_0_rgba(255,255,255,0.06),0_8px_24px_rgba(0,0,0,0.3)]" style="background: oklch(0.141 0.005 285.823);">
        <div class="text-4xl sm:text-5xl font-bold tracking-tight text-white mb-2 font-mono">99.999%</div>
        <div class="text-sm font-semibold text-white/90 mb-1">Guaranteed SLA Uptime</div>
        <div class="text-xs text-[oklch(0.705_0.015_286.067)] leading-relaxed">
          Multi-region air-gapped sandboxes ensure zero downtime for enterprise production deployment pipelines.
        </div>
      </div>

      <!-- Metric 3 -->
      <div class="p-6 rounded-[14px] border border-white/10 shadow-[inset_0_1px_0_rgba(255,255,255,0.06),0_8px_24px_rgba(0,0,0,0.3)]" style="background: oklch(0.141 0.005 285.823);">
        <div class="text-4xl sm:text-5xl font-bold tracking-tight text-white mb-2 font-mono">&lt; 140ms</div>
        <div class="text-sm font-semibold text-white/90 mb-1">Agent Dispatch Latency</div>
        <div class="text-xs text-[oklch(0.705_0.015_286.067)] leading-relaxed">
          P99 worktree initialization and execution trigger across distributed edge clusters.
        </div>
      </div>

    </div>

    <!-- Customer Logos Bar -->
    <div class="mt-16 pt-8 border-t border-white/10 w-full flex flex-col items-center">
      <div class="text-xs font-mono tracking-wider text-white/40 uppercase mb-6">
        Powering autonomous delivery at engineering-first companies
      </div>
      <div class="flex flex-wrap items-center justify-center gap-8 sm:gap-12 opacity-60">
        <span class="font-bold text-lg tracking-wider text-white font-mono">DATACORP</span>
        <span class="font-bold text-lg tracking-wider text-white font-mono">CLOUDFLOW</span>
        <span class="font-bold text-lg tracking-wider text-white font-mono">SYNTHEX</span>
        <span class="font-bold text-lg tracking-wider text-white font-mono">OCTA_CORE</span>
        <span class="font-bold text-lg tracking-wider text-white font-mono">VORTEX.IO</span>
      </div>
    </div>

  </div>
</section>
```
