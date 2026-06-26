# PS7 Upgrade — Technical Design Plan

> ออกมาจากการประชุม Technical Design วันที่ 2026-06-26
> ดูบันทึกการประชุมได้ที่ [`meetings/2026-06-26_technical-design.md`](../meetings/2026-06-26_technical-design.md)

---

## 1. Module Manifest (`Terminal-Icons.psd1`)

### การเปลี่ยนแปลง

```powershell
# ก่อน
PowerShellVersion = '5.1'

# หลัง
PowerShellVersion    = '7.0'
CompatiblePSEditions = @('Core', 'Desktop')
FunctionsToExport    = @(
    'Add-TerminalIconsColorTheme',
    'Add-TerminalIconsIconTheme',
    'Format-TerminalIcons',
    'Get-TerminalIconsColorTheme',
    'Get-TerminalIconsGlyphs',
    'Get-TerminalIconsIconTheme',
    'Get-TerminalIconsTheme',
    'Invoke-TerminalIconsThemeMigration',
    'Remove-TerminalIconsTheme',
    'Set-TerminalIconsIcon',
    'Set-TerminalIconsTheme',
    'Show-TerminalIconsTheme'
)
```

### เหตุผล
- `CompatiblePSEditions = @('Core', 'Desktop')` ทำให้ PS5.1 (Windows Desktop) ยังโหลดได้ในระหว่าง transition
- ระบุ `FunctionsToExport` ใน manifest แทน `Export-ModuleMember` ใน `.psm1` ตาม best practice PS7

---

## 2. Cross-Platform Theme Storage Path (`Get-ThemeStoragePath`)

### Logic ใหม่

```powershell
function Get-ThemeStoragePath {
    if ($PSVersionTable.PSVersion.Major -ge 7) {
        if ($IsWindows) {
            return Join-Path $env:APPDATA 'Terminal-Icons'
        }
        # macOS / Linux
        $xdg = $env:XDG_CONFIG_HOME
        if ([string]::IsNullOrEmpty($xdg)) {
            $xdg = Join-Path ([System.Environment]::GetFolderPath('UserProfile')) '.config'
        }
        # Security: ป้องกัน path traversal
        $resolved = [System.IO.Path]::GetFullPath((Join-Path $xdg 'Terminal-Icons'))
        if (-not $resolved.StartsWith([System.IO.Path]::GetFullPath($xdg))) {
            throw "Invalid theme storage path detected."
        }
        return $resolved
    }
    # PS5.1 fallback (Windows only)
    return Join-Path $env:APPDATA 'Terminal-Icons'
}
```

### Security Notes
- `XDG_CONFIG_HOME` ต้องผ่าน `GetFullPath()` + prefix check ทุกครั้ง
- ไม่ใช้ string concatenation โดยตรงกับ env var

---

## 3. ANSI Color Sequence (`ConvertTo-ColorSequence`)

### Strategy

```powershell
function ConvertTo-ColorSequence {
    param([hashtable]$ColorData)

    $useNative = $PSVersionTable.PSVersion.Major -ge 7

    $result = @{}
    foreach ($key in $ColorData.Keys) {
        $rgb = $ColorData[$key]  # @{ R=255; G=128; B=0 }
        if ($useNative) {
            $result[$key] = @{
                Foreground = $PSStyle.Foreground.FromRgb($rgb.R, $rgb.G, $rgb.B)
                Background = $PSStyle.Background.FromRgb($rgb.R, $rgb.G, $rgb.B)
            }
        } else {
            $esc = [char]27
            $result[$key] = @{
                Foreground = "${esc}[38;2;$($rgb.R);$($rgb.G);$($rgb.B)m"
                Background = "${esc}[48;2;$($rgb.R);$($rgb.G);$($rgb.B)m"
            }
        }
    }
    return $result
}
```

### เหตุผล
- `$PSStyle` เป็น PS7 built-in — ไม่มีใน PS5.1 จึงต้องมี version guard
- Raw ANSI fallback ยังคงรองรับ PS5.1 บน Windows Terminal

---

## 4. Theme Loading Security (`Import-ColorTheme` / `Import-IconTheme`)

### Schema Validation Pattern

```powershell
# หลังจาก Import-CliXml
$theme = Import-CliXml -Path $themePath

# Validate required properties
$requiredProps = @('Name', 'Types')
foreach ($prop in $requiredProps) {
    if (-not $theme.PSObject.Properties[$prop]) {
        throw "Invalid theme file '$themePath': missing property '$prop'."
    }
}

# Validate Name ไม่มีอักขระอันตราย
if ($theme.Name -match '[/\\<>:"|?*]') {
    throw "Theme name contains invalid characters."
}
```

### เหตุผล
- `Import-CliXml` deserialises arbitrary types — schema check ลด attack surface จาก malicious theme file
- Theme name ที่มี path separator อาจถูกใช้ใน path injection ได้

---

## 5. Build Pipeline

### `build.ps1` / `psakeFile.ps1`

```powershell
# ก่อน
Exec { powershell -NonInteractive -Command "..." }

# หลัง
Exec { pwsh -NonInteractive -Command "..." }
```

### `.github/workflows/ci.yml` (skeleton)

```yaml
name: CI

on: [push, pull_request]

jobs:
  test:
    strategy:
      matrix:
        os: [windows-latest, macos-latest, ubuntu-latest]
        shell: [pwsh]
        include:
          - os: windows-latest
            shell: powershell  # PS5.1

    runs-on: ${{ matrix.os }}

    steps:
      - uses: actions/checkout@v4
        with:
          submodules: recursive

      - name: Install Pester
        shell: ${{ matrix.shell }}
        run: Install-Module Pester -MinimumVersion 5.0 -Force -Scope CurrentUser

      - name: Run Tests
        shell: ${{ matrix.shell }}
        run: |
          $cfg = New-PesterConfiguration
          $cfg.Run.Path = './tests'
          $cfg.CodeCoverage.Enabled = $true
          $cfg.CodeCoverage.CoveragePercentTarget = 80
          Invoke-Pester -Configuration $cfg
```

---

## 6. Pester Test Structure

```
tests/
├── Unit/
│   ├── Get-ThemeStoragePath.Tests.ps1
│   ├── ConvertTo-ColorSequence.Tests.ps1
│   ├── Import-ColorTheme.Tests.ps1
│   └── Import-IconTheme.Tests.ps1
├── Integration/
│   └── Module.Tests.ps1          # Import-Module + full theme load
├── Visual/
│   ├── Show-TerminalIconsTheme.Tests.ps1
│   └── fixtures/
│       ├── expected_dark.ansi
│       └── expected_light.ansi
└── TestHelpers.ps1
```

---

## 7. Sprint Breakdown

### Sprint 1 — Foundation (สัปดาห์ที่ 1–2)

| # | งาน | Role | Branch |
|---|-----|------|--------|
| S1-1 | Bump manifest + `CompatiblePSEditions` + `FunctionsToExport` | Dev Lead | `feat/manifest-ps7` |
| S1-2 | Remove `Export-ModuleMember` จาก `.psm1` | Dev Lead | `feat/manifest-ps7` |
| S1-3 | Refactor `Get-ThemeStoragePath` cross-platform | Dev Lead | `feat/cross-platform-path` |
| S1-4 | Pester 5.x scaffold + CI workflow skeleton | QA | `feat/test-infra` |
| S1-5 | Refactor `ConvertTo-ColorSequence` ให้ใช้ `$PSStyle` | UX/UI | `feat/psstyle-colors` |
| S1-6 | Audit `Get-ThemeStoragePath` path traversal | Security | `fix/security-path` |
| S1-7 | เพิ่ม schema validation ใน `Import-CliXml` | Security | `fix/security-xml` |
| S1-8 | Unit tests: `Get-ThemeStoragePath`, `ConvertTo-ColorSequence` | QA | `feat/test-infra` |

### Sprint 2 — Integration & Visual (สัปดาห์ที่ 3–4)

| # | งาน | Role | Branch |
|---|-----|------|--------|
| S2-1 | Integration test: `Import-Module` + theme load cycle | QA | `feat/integration-tests` |
| S2-2 | Golden-file fixtures สำหรับ Visual test | QA | `feat/visual-tests` |
| S2-3 | Visual validation บน Windows Terminal, VS Code, iTerm2 | UX/UI | `feat/visual-validation` |
| S2-4 | CI matrix ครบ 4 combinations | QA | `feat/ci-matrix` |
| S2-5 | Review + approve `.github/workflows/publish.yml` | Security | `feat/publish-workflow` |
| S2-6 | ปรับ `build.ps1` ให้ใช้ `pwsh` | Dev Lead | `chore/build-pwsh` |

### Sprint 3 — Polish & Publish (สัปดาห์ที่ 5)

| # | งาน | Role | Branch |
|---|-----|------|--------|
| S3-1 | Close coverage gaps (target ≥ 80%) | QA | `chore/coverage` |
| S3-2 | CHANGELOG.md + semver bump | Dev Lead | `chore/release` |
| S3-3 | PSGallery dry-run publish | Dev Lead | `chore/release` |
| S3-4 | Final security sign-off | Security | — |
| S3-5 | PSGallery publish | Dev Lead | `chore/release` |

---

## 8. Definition of Done

- [ ] `pwsh -c "Import-Module ./Terminal-Icons"` ไม่มี error บน Windows, macOS, Linux
- [ ] `powershell -c "Import-Module ./Terminal-Icons"` ไม่มี error บน Windows (PS5.1)
- [ ] Pester ผ่านทุก test, coverage ≥ 80%
- [ ] `Show-TerminalIconsTheme` แสดง icon + color ถูกต้องบน Windows Terminal และ VS Code
- [ ] Security Expert sign-off เสร็จแล้ว
- [ ] PSGallery publish สำเร็จด้วย `PowerShellVersion = '7.0'`
