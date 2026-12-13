# HAFIDZ DUALBAR

Project experimental untuk mengadaptasi dan mengembangkan tampilan Status Bar Android 10 agar kompatibel dengan Infinity-X Android 17.

## DEVICE
- Device: Xiaomi Redmi Note 7
- Codename: Lavender
- ROM: Infinity-X v4.2 Unofficial
- Android: 17
- Kernel: SONiX-Rc6
- Root: KernelSU
- Environment: Termux (Android)

## PROJECT GOALS
- Menganalisis tutorial Dual Bar Android 10.
- Mempelajari struktur SystemUI Android 17.
- Mengadaptasi layout Status Bar.
- Mempertahankan fungsi ikon sistem.
- Mengembangkan tampilan Dual Bar.
- Mengutamakan metode backup dan recovery.

## PROJECT RULES
1. Jangan langsung memodifikasi SystemUI.
2. Analisis seluruh file sebelum perubahan.
3. Simpan file original.
4. Setiap perubahan harus terdokumentasi.
5. Lakukan pengujian secara bertahap.
6. Sediakan metode rollback.

## DIRECTORY
- docs/: Dokumentasi proyek.
- reference/: Tutorial dan referensi.
- original/: File asli.
- extracted/: Hasil ekstraksi.
- modified/: File hasil modifikasi.
- scripts/: Script otomatisasi.
- backup/: Cadangan.

## STATUS
Project initialized.
GitHub repository connected.
SSH authentication successful.
Directory structure created.

Next: Documentation and initial commit.

HAFIDZ-DUALBAR

Proyek eksperimen untuk menganalisis dan mengadaptasi tampilan Dual Bar Android 10 agar dapat dikembangkan pada Infinity-X Android 17.

DEVICE & ENVIRONMENT

- Device: Xiaomi Redmi Note 7
- Codename: Lavender
- ROM: Infinity-X v4.2 Unofficial
- Android: 17
- Kernel: SONiX-Rc6
- Root: KernelSU
- Environment: Termux
- Repository: https://github.com/yulieafis-beep/hafidz-dualbar
- Branch: main

PROJECT GOALS

1. Menganalisis tutorial Dual Bar Android 10.
2. Memahami struktur dan implementasi SystemUI.
3. Mempelajari kompatibilitas Android 17.
4. Mengadaptasi layout Status Bar.
5. Mempertahankan fungsi ikon sistem.
6. Mengembangkan tampilan Dual Bar.
7. Menyediakan backup dan metode rollback.

PROJECT RULES

1. Jangan memodifikasi SystemUI sebelum analisis selesai.
2. Selalu pertahankan file original.
3. Buat backup sebelum melakukan perubahan.
4. Dokumentasikan setiap perubahan.
5. Uji setiap tahap secara bertahap.
6. Jangan menggunakan hasil analisis sementara sebagai konstanta implementasi.
7. Pastikan metode rollback tersedia.

DIRECTORY STRUCTURE

- "docs/" — Dokumentasi dan checkpoint.
- "reference/" — Tutorial dan referensi.
- "original/" — File asli.
- "extracted/" — Hasil ekstraksi.
- "analysis/" — Hasil analisis.
- "modified/" — File hasil modifikasi.
- "scripts/" — Script otomatisasi.
- "backup/" — File cadangan.

---

CHECKPOINT 22 — NETWORK VIEW LIFECYCLE & DEX ANALYSIS

Date: 2026-12-13

1. Analysis Scope

Melanjutkan reverse engineering implementasi Dual Bar Android 10, khususnya:

- IPhoneDuoNetworkView
- View lifecycle
- Drawing pipeline
- Network state
- Drawable rendering
- View dimensions and coordinates

2. Original Source Integrity

Original archive:

"iPhone Duo Kw (A10).zip"

Original DEX:

"analysis/source/classes.dex"

DEX size:

"18,760 bytes"

SHA-256:

"02c5357336aa71c3a7e5dc4b67b7f9c219c4d8490c9d2fa2cd7c01b06243ab31"

Original DEX must remain unchanged.

3. DEX Method Findings

A. onDraw()

- Method ID: 118
- Code offset: 17812
- Registers: 6
- Incoming registers: 2
- Outgoing registers: 2
- Instruction size: 36 code units

Identified references:

- View.getWidth()
- View.getHeight()
- Math.min()
- drawCenterIcon()
- drawBottom()

The method is part of the main rendering pipeline.

B. onMeasure()

- Method ID: 120
- Code offset: 17932

Identified references:

- View.MeasureSpec.getSize()
- View.getResources()
- Resources.getDisplayMetrics()
- View.setMeasuredDimension()

Further dimension calculations require complete instruction-level verification.

C. onLayout()

- Method ID: 119
- Code offset: 17900

Identified references:

- View.onLayout()
- updateTint()

D. readNetworkState()

- Method ID: 121
- Code offset: 16892
- Registers: 7
- Incoming registers: 1
- Outgoing registers: 4
- Instruction size: 180 code units

Identified network-related fields:

- mWifiLevel
- mSignalLevel
- mNoNet
- mIsMobileData
- mIs4GPlus
- mShowFourG
- mRes4gPlus
- mResLtePlus
- mRes4g
- mResLte

Related resource lookup methods:

- getWifiNoAvailLevelRes()
- getWifiNoAvailRes()
- getWifiLevelRes()
- getStatusbarWifiRes()
- getNoInternetRes()
- getResId()

The method references network and signal APIs. Exact branch conditions and complete state-transition behavior still require further verification.

E. Rendering Methods

Identified method relationships:

"drawCenterIcon()"

- Calls drawSingleCenterIcon() through three invoke-direct references.

"drawBottom()"

- Calls drawBottomMode() through three invoke-direct references.

"drawBottomMode()"

- References drawAirplaneIcon().
- References drawDots().

"drawDots()"

- Registers: 20
- Incoming registers: 4
- Instruction size: 261 code units.

"syncAnimationTargets()"

- Instruction size: 139 code units.

These findings establish method relationships, not a complete reconstruction of every drawing branch.

4. Network State Analysis

Identified areas:

- Wi-Fi signal level.
- Cellular signal level.
- Mobile data state.
- Airplane mode.
- Internet availability.
- 4G/LTE drawable selection.

The exact decision logic and all conditional branches remain subject to further bytecode verification.

5. View Lifecycle Analysis

Methods identified:

- onAttachedToWindow()
- onDetachedFromWindow()
- onMeasure()
- onLayout()
- onDraw()
- run()

Previously identified lifecycle references include DarkIconDispatcher registration, removal, and tint updates.

Full callback cleanup and scheduling behavior still need verification.

6. Analysis Status

Completed

- [x] Original Android 10 archive identified.
- [x] Original DEX checksum recorded.
- [x] Network View class identified.
- [x] Main drawing methods identified.
- [x] onDraw() references inspected.
- [x] onMeasure() references inspected.
- [x] onLayout() references inspected.
- [x] readNetworkState() method metadata verified.
- [x] Main network-related fields identified.
- [x] Center and bottom drawing method relationships identified.
- [x] Original source integrity requirements documented.

Pending

- [ ] Complete onDetachedFromWindow() verification.
- [ ] Complete mS initialization analysis.
- [ ] Complete mCx and mCy coordinate analysis.
- [ ] Full readNetworkState() branch reconstruction.
- [ ] Full drawDots() instruction reconstruction.
- [ ] Verify dot coordinates and radius.
- [ ] Verify alpha interpolation.
- [ ] Complete syncAnimationTargets() reconstruction.
- [ ] Verify run() scheduling and animation timing.
- [ ] Analyze exception handlers.
- [ ] Analyze Android 17 SystemUI.
- [ ] Compare Android 10 and Android 17 APIs.
- [ ] Design compatibility approach.
- [ ] Implement and test Dual Bar.

7. Important Verification Notes

Some earlier geometry and animation interpretations remain preliminary.

Do not assume the following are fully verified:

- Exact dot positions.
- Animation intervals.
- Alpha interpolation formulas.
- Every network state transition.
- All rendering branch conditions.

Only use values confirmed against original DEX instructions for future implementation.

8. Project Safety

- Original Android 10 archive preserved.
- Original DEX remains unmodified.
- No SystemUI modifications approved.
- Android 17 adaptation has not started.
- Implementation phase has not started.

9. Next Checkpoint

CHECKPOINT 23 — Network View Coordinate & Lifecycle Verification

Priority:

1. Inspect onDetachedFromWindow().
2. Trace mS, mCx, and mCy assignments.
3. Verify View dimensions.
4. Continue instruction-level analysis of network rendering.
5. Verify animation scheduling and cleanup.

Current phase: Android 10 source reverse engineering.

Implementation phase: NOT STARTED.

---

GIT COMMIT & PUSH GUIDE

Run these commands from Termux.

1. Enter project directory

cd ~/hafidz-dualbar

2. Check repository status

git status --short --branch

3. Check remote repository

git remote -v

4. Add README changes

git add README.md

5. Create commit

git commit -m "docs: add checkpoint 22 network view analysis"

6. Push to GitHub

git push -u origin main

7. Verify latest commit

git log -1 --oneline

8. Check final status

git status --short --branch

If the working tree is clean, there should be no uncommitted changes.

If Git reports that there is nothing to commit, check whether README.md was actually saved.

If push is rejected because the remote contains changes, do not force push. Inspect the remote and reconcile changes first.

Repository:

https://github.com/yulieafis-beep/hafidz-dualbar

---

END OF README


 ============================================
HAFIDZ-DUALBAR
CHECKPOINT 29
CENTER & BOTTOM DRAWABLE ANALYSIS
============================================

SOURCE:
iPhone Duo Kw (A10).zip

DEX METHODS:
[x] getCenterDrawableRes identified
[x] drawCenterIcon identified
[x] drawSingleCenterIcon identified
[x] drawBottom identified
[x] drawBottomMode identified
[x] drawAirplaneIcon identified
[x] drawDots identified

RESOURCE INSPECTION:
[x] 14 drawable XML files inspected
[x] SHA-256 resource comparison completed
[x] Duplicate Wi-Fi drawable contents found
[x] No-internet drawable inspected
[x] Airplane drawable inspected

NOT VERIFIED:
[ ] Exact center drawable selection
[ ] Exact bottom drawable selection
[ ] Airplane icon selection conditions
[ ] Canvas coordinates
[ ] Animation transitions

PROJECT SAFETY:
- Original DEX preserved.
- Original drawable files preserved.
- No SystemUI modifications.
- Implementation not started.

NEXT:
CHECKPOINT 30
DRAWING METHOD BYTECODE ANALYSIS
============================================


### CHECKPOINT 38 — Battery View Analysis
- **Class:** `IPhoneDuoBatteryView` (21 methods, including ring & rainbow shader rendering, `ACTION_BATTERY_CHANGED` & `PowerManager.isPowerSaveMode()` state reads, and `DarkReceiver` / `Runnable` lifecycle cleanup).
- **Status:** Analysis completed; original DEX preserved, no SystemUI modification, implementation not started.
- **Next:** CHECKPOINT 39 — Battery Settings & Animation Logic.

### CHECKPOINT 44 — Repository & Source Integrity Audit
- **Repository & DEX:** Branch `main` (`HEAD 1de9666`, 15 commits); `analysis/source/classes.dex` untracked (18,760 bytes, SHA256 matches original archive).
- **Field & Compatibility Notes:** Confirmed fields `mRect`, `mBoltBounds`, `mBoltMatrix`, `mBoltPaint`, `mDrawBoltPath`, `mTextBounds`; Android 17 `SystemUI.apk` not present in snapshot; original DEX unchanged and no SystemUI/ROM modification.
- **Next:** CHECKPOINT 45 — Source Analysis Correction & Documentation Sync.

### CHECKPOINT 48 — Battery Geometry Bytecode Analysis
- **Bytecode Verified:** `prepRing()` (`RectF.set()`, `Paint.setStrokeWidth()`, `mCharging`/`mPowerSave`/`mRainbowStyle`, `ensureRainbowShaders()`), `drawRingAnimated()` (`mSplitProgress`, `mTrack`, `mFill`, `getAnimatedLevel()`, two `arc()` calls, `Math.min()`), and `drawBoltIcon()` (`mBoltPath`, `mBoltBounds`, `mBoltMatrix`, `mDrawBoltPath`, `mBoltPaint`, `Matrix.reset()`/`postTranslate()`/`postScale()`, `Path.transform()`, `Canvas.drawPath()`).
- **Status:** Exact dimensions, angles, bolt coordinates, and interpolation remain unverified; original DEX unchanged, no SystemUI modification, implementation not started.
- **Next:** CHECKPOINT 49 — Measurement and Geometry Constant Analysis.

### CHECKPOINT 60 — Direct SystemUI APK Audit
- **Source & Resources:** Directly uploaded `SystemUI.apk` (55,812,065 bytes, 4,325 ZIP entries, 3 DEX files, `resources.arsc` 16,578,132 bytes, SHA256 `02c9a7fd26f49b7454efcdb2d894dca0babd442b43dd3b65ba9fe6eb8a1f3f13`) with confirmed status bar / signal layouts and `ic_*_mobiledata_updated.xml` drawables.
- **DEX & Scope:** Audited signal and icon classes (`MobileSignalController`, `ModernStatusBarMobileView`, `MobileViewLogger`, `MobileIconsViewModel`, `StatusBarPipelineFlags`, `StatusBarIconControllerImpl`); include IDs, vector typed attributes, and runtime binding remain pending; original APK untouched.
- **Next:** CHECKPOINT 61 — Resource table resolution, vector attribute decoding and DEX class relationship analysis.

### CHECKPOINT 67 — Binder Data Flow to View Operations
- **Source & Flows:** `SystemUI.apk` (`classes2.dex`) `MobileIconBinder` coroutine references covering signal (`getIcon()`), network type (`getNetworkTypeIcon()` with `getSmallMobileData()`, `distinctUntilChanged()`, `combine()`), network background (`getNetworkTypeBackground()`), separate activity collectors, content description, and visibility/layout updates.
- **Findings & Status:** Found `cellular` and `satelliteV2` references; ImageView-to-resource-name mapping remains unresolved; implementation not started and no APK modifications.
- **Next:** CHECKPOINT 68 — Resolve R$id and R$layout resource symbols, then map binder constructor parameters to actual layout components.
