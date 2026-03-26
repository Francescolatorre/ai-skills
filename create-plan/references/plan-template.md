# Plan Template

Use this template as the output structure. Fill in the sections based on the discussed plan.
Adapt section count and depth to the plan's complexity — this is a guide, not a straitjacket.

**Single Source of Truth:** All open work lives in `docs/plan.md`. Completed milestones are archived to `docs/plans/completed/<theme>.md`.

---

```markdown
# Plan — [Project Name]

## Übersicht

[1-3 Sätze: Was dieser Plan liefert, was er ersetzt/erweitert, warum jetzt]

## Vorbedingungen

| Abhängigkeit | Status | Verified | Begründung |
|---|---|---|---|
| [Milestone/Feature] | ✅/⬜ | [YYYY-MM-DD] | [Warum nötig] |

**Verified** = date the status was last checked against the actual codebase. Prevents stale ✅ claims.

## Blockers

| Blocker | Impact | Mitigation |
|---|---|---|
| [Known blocker] | [What it blocks] | [How to unblock] |

(Remove section if no blockers.)

## DAG Übersicht

```
[ASCII-Diagramm der Milestone-Abhängigkeiten — ALL open milestones in one graph]

[ID.1] ──→ [ID.3]
  │           ↑
  ├──→ [ID.2]─┘
  │
  └──→ [ID.4] (parallel)

✅ = abgeschlossen  🔶 = teilweise  ⬜ = offen
```

## Scope

| Version | Milestones | Beschreibung |
|---|---|---|
| v1 | [IDs] | [Was ist nutzbar] |
| v2 | [IDs] | [Was kommt dazu] |
| v3 | [IDs] | [Was kommt später] |

---

## [ID.1] — [Milestone Name]

**Ziel:** [Was ist nach diesem Milestone nutzbar/testbar?]

**Abhängigkeiten:** [Vorherige Milestones oder externe Abhängigkeiten]

### [ID.1.1] — [Sub-task Name]

**Ref:** [Referenz auf Spezifikation/Konzeptdokument, falls vorhanden]

```
[ID.1.1.1]  [Aufgabe]                                         ⬜
            Datei: [pfad/zur/datei.py]
            ├── [ ] [Konkrete Checkbox]
            ├── [ ] [Konkrete Checkbox]
            └── [ ] [Konkrete Checkbox]

[ID.1.1.2]  [Aufgabe]                                         ⬜
            Datei: [pfad/zur/datei.ts]
            ├── [ ] [Konkrete Checkbox]
            └── [ ] [Konkrete Checkbox]
```

### [ID.1.2] — [Sub-task Name]

```
[ID.1.2.1]  [Aufgabe]                                         ⬜
            ...
```

**Gate:** [`make check` grün | Contract Tests grün | spezifische Bedingung]

**Parallelisierbar:** [ID.1.1 (Backend) ∥ ID.1.2 (Frontend)]

---

[Weitere Milestones nach gleichem Schema]

---

## Parallelisierungs-Matrix

Alle Arbeitspakete, gruppiert nach maximal paralleler Ausführung:

### Phase A — [Beschreibung] (sofort)

| Track 1 (z.B. Backend) | Track 2 (z.B. Frontend) | Track 3 (z.B. Infra) |
|---|---|---|
| [ID.x Aufgabe] | [ID.y Aufgabe] | [ID.z Aufgabe] |

### Phase B — [Beschreibung] (nach Phase A)

| Track 1 | Track 2 |
|---|---|
| [ID.x Aufgabe] | [ID.y Aufgabe] |

### Phase C — [Beschreibung] (nach Phase B)

| Track 1 |
|---|
| [ID.x Aufgabe] |

---

## Completed

One-liner per done item. Full detail sections are archived to `docs/plans/completed/<theme>.md`.

| Milestone | Date | Theme | Summary |
|---|---|---|---|
| [ID.x] | [YYYY-MM-DD] | [theme-name] | [Was wurde geliefert] |
```

---

## Template-Regeln

1. **Single active file** — All open work in `docs/plan.md`. Completed milestone details are archived to `docs/plans/completed/<theme>.md`. When merging plans, consolidate into one DAG.

2. **Milestone-IDs** — Konsistentes Präfix verwenden (z.B. BF.1 für Bugfix, FC.1 für Feature). IDs durchnummerieren, nicht umbenennen.

3. **Dateipfade** — Wo bekannt, konkret angeben. Wo unklar, Verzeichnis + Beschreibung.

4. **Gates** — Jeder Milestone braucht ein Gate. Mindestens `make check` oder äquivalent. Contract-Tests wo zwei Systeme kommunizieren.

5. **Status-Marker** — ⬜ offen, 🔶 teilweise, ✅ abgeschlossen. Nur ⬜ in neuen Plänen.

6. **Refs** — Verweise auf Konzeptdokumente, User Stories oder Spezifikationen wo vorhanden.

7. **Parallelisierbar-Zeile** — Pro Milestone angeben, welche Sub-Tasks disjunkt sind.

8. **Scope-Tabelle** — Immer angeben, was v1/v2/v3 ist. Scope-Grenzen klar ziehen.

9. **Completed milestones** — Remove the full detail section from `plan.md`. Archive it to `docs/plans/completed/<theme>.md` (append with completion date header). Add a one-liner with theme reference to the Completed table. The active plan stays lean and focused on open work.

10. **Verified dates** — Prerequisites must have a date of last verification. Re-verify before starting dependent work. A stale ✅ is worse than an honest ⬜.

11. **Cleanup requires user validation** — Never move a milestone to Completed based on code/tests alone. The lifecycle is: Plan → Implement → **User validates** ("tested", "works", "confirmed") → Clean up. Only after explicit user confirmation: remove detail section, add to Completed table, update DAG. The plan is read-only during implementation — the code IS the status.
