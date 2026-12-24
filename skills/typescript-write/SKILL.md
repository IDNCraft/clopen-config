---
name: typescript-write
description: Use when developing or refactoring TypeScript or JavaScript according to Metabase coding standards and best practices.
---

# Skill Development TypeScript/JavaScript

@./../_shared/development-workflow.md
@./../_shared/typescript-commands.md
@./../_shared/react-redux-patterns.md

## Tanpa `any` — aturan keras

- **Kode baru -> tanpa `any` eksplisit/implisit.** Tanpa `any`, `as any`, `as unknown as`, atau params/returns/destructures/literals tanpa type yang infer ke `any`.
- **Third-party/boundary tanpa type -> beri type di boundary** via declared type, `unknown` + guard, atau typed wrapper; jangan pernah propagasikan `any` ke dalam.
- **LSP Wajib.** TS/TSX yang diedit -> inspeksi symbols via TypeScript Language Server (hover inferred types; `goToDefinition` sources) + type-check proyek.

## Pengetatan type

- Hindari casts/`unknown` longgar -> perbaiki signature.
- Sempitkan input fn -> field yang dibutuhkan, bukan obj lebar.
- Utamakan `Partial<T>`, `Pick<T, K>`, `Record<K, V>`, generics sebelum casts.
- Props/components -> generic `<T>` saat value diteruskan.
- `unknown` -> narrow di use site dengan guard.
- `satisfies` -> conform tanpa widening; lebih aman dari `: T`/`as T`.
- Hindari `!` -> guard/early return/`?.`; pemakaian lokal yang terbukti saja, wajib comment.
- Tanpa koersi `Number()`/`String()`/`Boolean()` yang redundan.
- Guards -> `frontend/src/metabase-types/guards/`; tanpa duplikat lokal.

## Pemodelan type

- Reuse canonical types; jangan re-declare. Gunakan IDs/entities `metabase-types/api` (`FieldId`, `TableId`, `ConcreteTableId`, `SchemaName`, …); key structures dengan mereka (`new Map<ConcreteTableId, …>()`). Derive via `Pick`, `Omit`, indexed access, `ReturnType`.
- Generics -> inference + API reusable yang type-safe.
- Modelkan kontrak secara sempit: absen `field?: T`; present nullable `field: T | undefined`; null API `| null`; domain unions > `string`/`number`/`Record` yang lebar.
- Cek impl API sebelum type/cast; sempurnakan kontrak dulu.
- Variant state -> discriminated union + `ts-pattern` exhaustive:
  ```ts
  import { match } from "ts-pattern";

  const result = match(status)
    .with({ type: "loading" }, () => <Spinner />)
    .with({ type: "error", error: P.select() }, (error) => <Error message={error.message} />)
    .with({ type: "success", data: P.select() }, (data) => <Content data={data} />)
    .exhaustive(); // Compile-time guarantee all cases handled
  ```
- Derive unions dari constants (`as const` + `typeof`/`keyof`) -> tanpa drift value/type.
- Tanpa mutasi -> props/constants/config `readonly`; input `readonly T[]`/`ReadonlyArray<T>`.
- Async/error/loading/empty -> discriminated union eksplisit atau typed data result.

## Null dan undefined

- Narrow optional values di source -> guard producer; hindari threading `undefined`.
- Default consumer -> `?.` dan `??`.
- Filter lists sebelum map/iterasi.
- Hindari null checks non-strict (`X != null`) bila impossible; strict check/narrow; `checkNotNull` bila perlu.
- Verifikasi nullability terhadap impl endpoint API.

## Naming

- Namai entity, bukan mekanisme; cerminkan value yang dipegang.
- Konsep sibling -> konvensi verb yang konsisten.
- Suffix histori (`Base`, `New`, `Old`, `Initial`) -> wajib pembeda semantik; selain itu buang.
- Domain values -> tanpa ID kriptik (`v`, `n`, `$n`); loop/koordinat/params generic pendek boleh.

## Struktur dan organisasi kode

- Reuse utils yang ada; logic duplikat -> shared util.
- Helper generic -> shared util, bukan folder feature.
- Functions -> kecil/single-purpose; 100+ baris -> split ke helper fokus + test bila perlu.
- JSX kompleks -> named components; same-file vs separate-file menurut reuse/coupling/testability/readability.

## Comments

- Default tanpa comments; names membawa `what`.
- Comment hanya untuk `why` yang non-obvious -> workaround/invariant/ordering/clever reduction. Jangan pernah narasikan impl.

## Migrasi TypeScript

JavaScript existing yang disentuh -> usulkan PR konversi JavaScript->TypeScript terpisah dulu; implementasi setelahnya.

## Verifikasi sebelum selesai

- Selesai -> jalankan type-check proyek (shared TypeScript cmds di atas).
