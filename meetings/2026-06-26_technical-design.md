# Meeting — Technical Design: PS7 Upgrade (2026-06-26)

**ผู้เข้าร่วม:** Dev Lead, UX/UI, QA, Security Expert
**วาระ:** ออกแบบ architecture สำหรับการ upgrade Terminal-Icons ให้รองรับ PowerShell 7 แบบ cross-platform

---

## สรุปการตัดสินใจ

### 1. Manifest & Compatibility
- `PowerShellVersion` ใน `.psd1` จาก `5.1` → `7.0`
- เพิ่ม `CompatiblePSEditions = @('Core', 'Desktop')` เพื่อรองรับทั้ง PS5.1 (Windows) และ PS7
- `FunctionsToExport` ใน manifest ต้องระบุครบ แทนการใช้ `Export-ModuleMember` ใน `.psm1`

### 2. Cross-platform Path (Get-ThemeStoragePath)
- **Windows**: ใช้ `$env:APPDATA\Terminal-Icons` (เหมือนเดิม)
- **macOS/Linux (PS7)**: ใช้ `$env:XDG_CONFIG_HOME/Terminal-Icons` หรือ `~/.config/Terminal-Icons` ถ้า `XDG_CONFIG_HOME` ไม่ได้ set
- ใช้ `$IsWindows` / `$IsMacOS` / `$IsLinux` guard — ตัวแปรเหล่านี้มีเฉพาะ PS7 ดังนั้นต้องมี version check ก่อน

### 3. ANSI / Color Sequence Strategy
- PS7: ใช้ `$PSStyle.Foreground.FromRgb(r, g, b)` สำหรับ foreground และ `$PSStyle.Background.FromRgb(r, g, b)` สำหรับ background
- PS5.1: fallback เป็น `${escape}[38;2;R;G;Bm` (raw ANSI)
- แยก logic ใน `Private/ConvertTo-ColorSequence.ps1` โดยใช้ version check: `if ($PSVersionTable.PSVersion.Major -ge 7)`

### 4. Theme Loading Security
- `Import-CliXml` ต้องมี schema validation ก่อน deserialise — ตรวจ property ที่จำเป็น (`Name`, `Icon`, `Color`) ทันทีหลัง import
- Path ที่รับจาก env var (`$env:XDG_CONFIG_HOME`) ต้อง sanitize — ห้าม path traversal (`..`)
- `$escape` + string interpolation: ตรวจให้แน่ใจว่าไม่มี user-controlled data ผ่านเข้า ANSI sequence

### 5. Test Infrastructure
- ใช้ **Pester 5.x** เท่านั้น — ไม่รองรับ Pester 4.x
- Test matrix: Windows pwsh 7.4, Windows ps 5.1, macOS pwsh 7.4, Linux pwsh 7.4
- Coverage target: ≥ 80% line coverage บน Public/ functions
- Golden-file test สำหรับ `Show-TerminalIconsTheme` output (บันทึก ANSI string ที่คาดหวังไว้ใน `tests/fixtures/`)

### 6. Build Pipeline
- `build.ps1` และ `psakeFile.ps1` ปรับให้ invoke ด้วย `pwsh` (ไม่ใช่ `powershell`)
- GitHub Actions CI: matrix build ครอบ 4 combinations ตาม test matrix
- PSGallery publish: ใช้ GitHub Actions encrypted secret สำหรับ `PSGALLERY_API_KEY` — ห้าม hardcode

### 7. Nerd Font v3 Glyphs
- `Data/glyphs.ps1` ใช้ Nerd Font v3 codepoints อยู่แล้ว (merged ใน v0.11.0)
- QA ต้องทำ visual validation บน Windows Terminal และ VS Code terminal

---

## Action Items

| ผู้รับผิดชอบ | งาน | กำหนดส่ง |
|---|---|---|
| Dev Lead | Bump `PowerShellVersion` → `7.0`, เพิ่ม `CompatiblePSEditions`, ระบุ `FunctionsToExport` ครบ | Sprint 1 |
| Dev Lead | Refactor `Terminal-Icons.psm1` — เอา `Export-ModuleMember` ออก | Sprint 1 |
| Dev Lead | ปรับ `build.ps1` / `psakeFile.ps1` ให้ใช้ `pwsh` | Sprint 1 |
| UX/UI | Refactor `ConvertTo-ColorSequence.ps1` ให้ใช้ `$PSStyle` บน PS7 | Sprint 1 |
| UX/UI | Visual test `Show-TerminalIconsTheme` บน Windows Terminal + VS Code + iTerm2 | Sprint 2 |
| Security Expert | Audit `Get-ThemeStoragePath` — path traversal + env var sanitisation | Sprint 1 |
| Security Expert | เพิ่ม schema validation หลัง `Import-CliXml` ใน `Import-ColorTheme` / `Import-IconTheme` | Sprint 1 |
| Security Expert | Review และ approve `.github/workflows/publish.yml` secrets config | Sprint 2 |
| QA | Set up Pester 5.x scaffold ใน `tests/` + CI workflow (`.github/workflows/ci.yml`) | Sprint 1 |
| QA | เขียน Unit tests สำหรับ `Get-ThemeStoragePath`, `ConvertTo-ColorSequence` | Sprint 1 |
| QA | เขียน Integration test: `Import-Module` + theme load cycle บน PS7 | Sprint 2 |
| QA | สร้าง golden-file fixtures สำหรับ Visual test | Sprint 2 |

---

## Sprint Plan

| Sprint | ระยะเวลา | เป้าหมาย |
|---|---|---|
| Sprint 1 | สัปดาห์ที่ 1–2 | Manifest, cross-platform path, `$PSStyle` color, security audit, test scaffold |
| Sprint 2 | สัปดาห์ที่ 3–4 | Integration tests, visual tests, CI matrix, publish workflow review |
| Sprint 3 | สัปดาห์ที่ 5 | Bug fix, coverage gap, PSGallery publish |

---

## หมายเหตุ

- รายละเอียด architecture เพิ่มเติมอยู่ใน [`docs/ps7-upgrade-plan.md`](../docs/ps7-upgrade-plan.md)
- ทุก branch ต้องผ่าน CI ทุก platform ก่อน merge
- Breaking change ใดๆ ต้องได้รับ sign-off จาก Dev Lead และ bump semver minor/major
