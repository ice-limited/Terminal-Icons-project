# Terminal-Icons — PowerShell 7 Upgrade Project

## Project Overview

Upgrade the **Terminal-Icons** PowerShell module to fully support **PowerShell 7 (PS7 / pwsh)**,
while maintaining **full backward compatibility with Windows PowerShell 5.1**.

The upstream source is tracked as a git submodule:

```
path:   Terminal-Icons/
remote: git@github.com:ice-limited/Terminal-Icons.git
branch: main
```

To initialise locally after cloning this repo:

```powershell
git submodule update --init --recursive
```

---

## Repository Layout

```
Terminal-Icons/          ← this repo (project root)
├── CLAUDE.md            ← you are here
├── .gitmodules
└── Terminal-Icons/      ← git submodule (ice-limited fork)
    ├── Terminal-Icons/  ← the actual PowerShell module
    │   ├── Terminal-Icons.psd1   (manifest — PowerShellVersion = '5.1' → keep '5.1', add PS7 support)
    │   ├── Terminal-Icons.psm1   (module loader)
    │   ├── Public/               (exported cmdlets)
    │   ├── Private/              (internal helpers)
    │   └── Data/                 (glyphs, themes)
    ├── build.ps1
    ├── psakeFile.ps1
    └── CHANGELOG.md
```

---

## Upgrade Goals

| # | Goal |
|---|------|
| 1 | Keep `PowerShellVersion = '5.1'` in `.psd1` — ensure module loads on both PS5.1 and PS7 |
| 2 | Set `CompatiblePSEditions = @('Core', 'Desktop')` to declare dual-edition support |
| 3 | Audit all `Private/` and `Public/` functions — replace PS7-only constructs with PS5.1-compatible equivalents, or guard with version checks |
| 4 | Replace `Export-ModuleMember` patterns with proper manifest exports |
| 5 | Migrate theme storage path logic (`Get-ThemeStoragePath`) to use `$env:XDG_CONFIG_HOME` on Linux/macOS under PS7; fall back to `$env:APPDATA` on PS5.1/Windows |
| 6 | ANSI escape handling: use `$PSStyle` on PS7, fall back to `${escape}[…m` raw sequences on PS5.1 |
| 7 | Validate Nerd Font v3 glyph rendering under Windows Terminal + PS7 and Windows PowerShell 5.1 |
| 8 | Update `build.ps1` / `psakeFile.ps1` to support both `pwsh` and `powershell` as build hosts |
| 9 | Add Pester 5.x test suite — run against both PS7 (`pwsh`) and PS5.1 (`powershell`) |
| 10 | Publish to PSGallery with `PowerShellVersion = '5.1'` and `CompatiblePSEditions = @('Core', 'Desktop')` |

---

## Team Roles

### 🧑‍💻 Dev Lead

**Responsibilities**
- Owns the overall upgrade architecture and final merge decisions
- Resolves cross-cutting concerns (cross-platform paths, module manifest schema, build pipeline)
- Reviews and approves all PRs before merge
- Keeps `CHANGELOG.md` and semantic versioning consistent

**Key files to own**
`Terminal-Icons.psd1`, `Terminal-Icons.psm1`, `build.ps1`, `psakeFile.ps1`

**Working conventions**
- Branch naming: `feat/<topic>`, `fix/<topic>`, `chore/<topic>`
- All breaking changes require a semver minor or major bump
- Commit messages follow Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`)

---

### 🎨 UX/UI

**Responsibilities**
- Ensures icon and colour theme visual output is correct under PS7 / Windows Terminal / iTerm2 / VS Code terminal
- Validates `$PSStyle` ANSI sequences render identically to the legacy `${escape}[…m` strings
- Manages the Nerd Font v3 glyph set in `Data/glyphs.ps1`
- Owns `Show-TerminalIconsTheme` output formatting

**Key files to own**
`Data/glyphs.ps1`, `Data/*.psd1` (themes), `Private/ConvertTo-ColorSequence.ps1`,
`Public/Show-TerminalIconsTheme.ps1`

**Acceptance criteria**
- All 500 + glyphs render correctly with a Nerd Font v3 font installed
- Light and dark colour themes produce correct contrast in both Windows Terminal and VS Code
- `$PSStyle` path is used when `$PSVersionTable.PSVersion.Major -ge 7`; legacy path used otherwise

---

### 🧪 QA

**Responsibilities**
- Writes and maintains the Pester 5.x test suite
- Runs tests against both `pwsh` (PS7) and `powershell` (PS5.1 / Windows only)
- Defines and tracks code coverage targets (target: ≥ 80 % line coverage)
- Owns CI pipeline configuration (GitHub Actions)
- Files regression bugs with repro steps and expected vs. actual output

**Key files to own**
`tests/` directory, `.github/workflows/ci.yml`

**Test matrix**

| OS | Shell | Must Pass |
|----|-------|-----------|
| Windows | pwsh 7.4 | ✅ |
| Windows | powershell 5.1 | ✅ |
| macOS | pwsh 7.4 | ✅ |
| Linux (Ubuntu) | pwsh 7.4 | ✅ |

**Test categories**
- `Unit` — individual Private/Public functions in isolation
- `Integration` — full `Import-Module` + theme load cycle
- `Visual` — golden-file comparison of `Show-TerminalIconsTheme` ANSI output

---

### 🔒 Security Expert

**Responsibilities**
- Reviews all code for injection risks (path traversal, arbitrary code execution via theme XML)
- Audits `Import-CliXml` usage in theme loading — validate schema before deserialisation
- Ensures `Get-ThemeStoragePath` cannot be hijacked via environment variable manipulation
- Reviews any network-touching code (PSGallery publish, update checks)
- Approves the PSGallery publish workflow secrets configuration

**Key files to own**
`Private/Get-ThemeStoragePath.ps1`, `Private/Import-ColorTheme.ps1`,
`Private/Import-IconTheme.ps1`, `Private/Import-Preferences.ps1`,
`.github/workflows/publish.yml`

**Threat model highlights**
- Theme XML files loaded from `$env:APPDATA` / `$env:XDG_CONFIG_HOME` — untrusted if shared profile
- `$escape` + colour string interpolation — verify no user-controlled data reaches escape sequences
- Build secrets (`PSGALLERY_API_KEY`) must use GitHub Actions OIDC or encrypted secrets, never hardcoded

---

## Meeting Notes

ทุกครั้งที่มีการประชุม ให้บันทึกสรุปการประชุมไว้ที่ `meetings/YYYY-MM-DD_<topic>.md` โดยมีโครงสร้างดังนี้:

```markdown
# Meeting — <Topic> (YYYY-MM-DD)

**ผู้เข้าร่วม:** <รายชื่อ>
**วาระ:** <หัวข้อหลัก>

## สรุปการตัดสินใจ
- ...

## Action Items
| ผู้รับผิดชอบ | งาน | กำหนดส่ง |
|---|---|---|
| | | |

## หมายเหตุ
...
```

- ไฟล์ทุกไฟล์ใน `meetings/` ให้ commit เข้า repo เพื่อให้ทีมทุกคนเข้าถึงได้
- ถ้าประชุมหลายครั้งในวันเดียวกัน ให้ต่อท้ายด้วย `_1`, `_2` เป็นต้น

---

## Conventions for Claude

- **Language**: Target PS5.1 syntax as the baseline; add PS7 enhancements behind `$PSVersionTable.PSVersion.Major -ge 7` version guards.
- **Style**: PascalCase functions, `Verb-Noun` naming, approved verbs only (`Get-Verb` list).
- **No breaking public API changes** without Dev Lead sign-off.
- **All new functions** must work on PS5.1. Use `#Requires -Version 7.0` only for PS7-exclusive helper functions; otherwise use runtime version guards.
- **Pester tests** must accompany any new Public function.
- **Do not commit** directly to `main`. Use feature branches + PR.
- When editing theme data, always validate glyphs exist in `Data/glyphs.ps1` before referencing.
- Prefer `$PSStyle.Foreground.*` over raw ANSI when running on PS7; fall back to `${escape}[38;2;…m` on PS5.
