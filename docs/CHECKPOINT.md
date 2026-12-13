# PROJECT HAFIDZ-DUALBAR

## CHECKPOINT 05 — Initial Commit & Push

Date: 2026-12-13

### Device and Environment
- Device: Xiaomi Redmi Note 7
- Codename: Lavender
- ROM: Infinity-X v4.2 Unofficial
- Android: 17
- Kernel: SONiX-Rc6
- Root: KernelSU
- Terminal: Termux

### GitHub Repository
- Account: yulieafis-beep
- Repository: hafidz-dualbar
- Branch: main
- Remote: origin
- Protocol: SSH

### Completed
- [x] Git and OpenSSH installed
- [x] Git identity configured
- [x] SSH authentication successful
- [x] Repository cloned
- [x] Project directory structure created
- [x] README.md saved and verified
- [x] Initial commit created
- [x] Initial push to GitHub successful

### Initial Commit
- Commit: 74a124a
- Message: Initial commit: HAFIDZ-DUALBAR project structure
- Files committed: 6

### Pending
- [ ] Collect Android 10 DualBar tutorial
- [ ] Analyze original DualBar implementation
- [ ] Analyze Android 17 SystemUI structure
- [ ] Identify compatibility differences
- [ ] Design adaptation method
- [ ] Implement DualBar
- [ ] Test and document results

### Safety Rules
- Do not modify SystemUI before analysis is complete.
- Always preserve original files.
- Create backups before modifications.
- Work incrementally and verify every stage.

### Next Step
Collect and analyze the original Android 10 DualBar tutorial.

---

## CHECKPOINT 06 — Documentation Synced

Date: 2026-12-13

### Repository Status
- Branch: main
- Remote: origin
- Latest commit: e4e4a9a
- Documentation push: Successful

### Completed
- [x] CHECKPOINT 05 documented
- [x] Documentation committed
- [x] Documentation pushed to GitHub
- [x] GitHub synchronization confirmed

### Current Project Position
- Repository foundation completed.
- Android 10 tutorial not yet collected.
- Android 17 SystemUI analysis not started.
- No SystemUI modifications performed.

### Next Step
Collect the original Android 10 DualBar tutorial for analysis.

### Safety Rules
- Do not modify SystemUI before analysis is complete.
- Preserve original files.
- Create backups before modifications.
- Verify every stage.

## CHECKPOINT 07 — GitHub Sync Confirmed

Date: 2026-12-13

### Repository Status
- Branch: main
- Remote: origin
- Latest commit: 0fade97
- CHECKPOINT 06 push: Successful
- GitHub synchronization: Confirmed

### Completed
- [x] CHECKPOINT 06 committed
- [x] CHECKPOINT 06 pushed to GitHub
- [x] Remote update confirmed
- [x] Repository foundation secured

### Current Project Position
- Android 10 tutorial not yet collected.
- Android 17 SystemUI analysis not started.
- No SystemUI modifications performed.

### Next Step
Collect and analyze the original Android 10 DualBar tutorial.

### Safety Rules
- Do not modify SystemUI before analysis is complete.
- Preserve original files.
- Create backups before modifications.
- Verify every stage.

## CHECKPOINT 08 — Original Android 10 Tutorial Collected

Date: 2026-12-13

### Source Archive
- File: iPhone Duo Kw (A10).zip
- Archive inspection: Successful
- Total entries: 22
- Original archive preserved.
- No files installed or applied to SystemUI.

### Collected Components
- Guide.xml
- Credits.txt
- SystemUI/classes.dex
- SystemUI/res/layout/system_icons.xml
- SystemUI drawable resources for Wi-Fi and connectivity indicators.

### Initial Source Findings
- Tutorial introduces an iPhone Duo-style status bar.
- Custom views found:
  - IPhoneDuoNetworkView
  - IPhoneDuoBatteryView
- Custom layout wrappers found:
  - HideLayout
  - ShowLayout
- Preference controller:
  - SystemSettingSwitchPreference
- Additional layout component:
  - NetworkTrafficSB

### Items Requiring Further Analysis
- Identify classes and dependencies inside classes.dex.
- Verify custom view implementations and required resources.
- Check preference keys and dependency consistency.
- Compare the Android 10 layout with Infinity-X Android 17 SystemUI.
- Determine which components are incompatible or need adaptation.

### Current Project Position
- Original Android 10 tutorial collected and inspected.
- Android 17 SystemUI analysis not yet started.
- No SystemUI modifications performed.

### Next Step
Analyze the original tutorial components and dependencies before examining adaptation requirements.

### Safety Rules
- Do not modify SystemUI before analysis is complete.
- Preserve original files.
- Create backups before modifications.
- Verify every stage.

## CHECKPOINT 09 — Android 10 Source Analysis Progress

Date: 2026-12-13

### Source
- Original archive: iPhone Duo Kw (A10).zip
- Source preserved.
- Analysis performed without modifying SystemUI.

### Completed Analysis

#### 10A — Guide.xml
- [x] Preference keys identified.
- [x] Preference controller identified.
- [x] Dependency inconsistencies identified.
- [x] String resource issues identified.
- [x] NetworkTrafficSB reference identified.

#### 10B — classes.dex
- [x] DEX archive entry inspected.
- [x] Two main custom view classes identified:
  - IPhoneDuoBatteryView
  - IPhoneDuoNetworkView
- [x] Custom view inheritance and references recorded.
- [ ] Full bytecode method analysis pending.

#### 10C — system_icons.xml
- [x] Main LinearLayout identified.
- [x] HideLayout structure identified.
- [x] ShowLayout structure identified.
- [x] StatusIconContainer and BatteryMeterView identified.
- [x] NetworkTrafficSB and custom views identified.
- [x] Layout dependencies recorded.

### Important Findings
- Both layout wrappers use the same preference key.
- Both layouts contain a view with ID battery.
- Custom classes and ROM-specific resources require compatibility analysis.
- Direct application to Android 17 is not approved.

### Current Project Position
- Android 10 tutorial collected.
- Initial source analysis completed through Stage 10C.
- Full DEX bytecode analysis remains pending.
- Android 17 SystemUI analysis not started.
- No SystemUI modifications performed.

### Next Step
Stage 10D: Inventory drawable resources and investigate their dependencies.

### Safety Rules
- Do not modify SystemUI before analysis is complete.
- Preserve original files.
- Create backups before modifications.
- Verify every stage.

## CHECKPOINT 10 — Drawable and DEX Inventory

Date: 2026-12-13

### Stage 10D — Drawable Resources
- [x] 14 drawable XML files inventoried.
- [x] All 14 XML files parsed successfully.
- [x] Six normal Wi-Fi drawables identified.
- [x] Six unavailable Wi-Fi drawables identified.
- [x] Airplane and no-internet drawables identified.
- [x] Group and clip-path structures identified.
- [x] No external resource references found in drawable XML.

### Stage 10E — DEX Structure
- [x] DEX 039 inspected (18,760 bytes).
- [x] Two custom View classes identified.
- [x] Method inventories recorded.
- [x] Class fields and superclass relationships inspected.
- [x] Framework and SystemUI API references inventoried.
- [ ] Full bytecode instruction analysis pending.

### Important Compatibility Findings
- Both custom classes extend android.view.View.
- Battery view uses battery broadcasts and PowerManager.
- Network view uses ConnectivityManager, WifiManager and TelephonyManager.
- SystemUI integration references Dependency and DarkIconDispatcher.
- Android 17 compatibility remains unverified.

### Safety
- Original archive preserved.
- No SystemUI modifications performed.
- Full bytecode analysis remains pending.

## CHECKPOINT 11 — Partial Bytecode Analysis

Date: 2026-12-13

### Stage 10F — Partial Method Analysis

#### Battery View
- [x] readBatteryState() inspected.
- [x] Method size recorded: 350 code units.
- [x] Register count recorded: 8.
- [x] Battery preference keys identified:
  - iphone_duo_battery_percent
  - iphone_duo_charging_anim
  - iphone_duo_battery_rainbow
- [x] Battery state inputs identified:
  - BATTERY_CHANGED
  - level
  - scale
  - plugged
  - PowerManager.isPowerSaveMode()

#### Network View
- [x] readNetworkState() inspected.
- [x] Method size recorded: 180 code units.
- [x] Register count recorded: 7.
- [x] Network preference keys identified:
  - show_fourg_icon
  - airplane_mode_on
- [x] Connectivity and signal API references identified.
- [x] syncAnimationTargets() invocation identified.

#### Dynamic Drawable Resolution
- [x] Resources.getIdentifier() reference identified.
- [x] Five normal Wi-Fi resource levels identified.
- [x] Five unavailable Wi-Fi resource levels identified.

#### SystemUI Integration
- [x] DarkIconDispatcher references identified.
- [x] addDarkReceiver() reference identified.
- [x] removeDarkReceiver() reference identified.
- [x] Handler callback cleanup references identified.

### Pending Analysis
- [ ] Full bytecode control-flow reconstruction.
- [ ] Drawing and animation method analysis.
- [ ] Exception handler analysis.
- [ ] Full method-by-method verification.
- [ ] Android 17 API compatibility assessment.

### Project Safety
- Original Android 10 archive preserved.
- No SystemUI modifications performed.
- No Android 17 adaptation approved yet.
- Backup required before any future modification.

### Next Step
Continue Stage 10F with drawing, animation, and bytecode control-flow analysis.

## CHECKPOINT 12 — Drawing and Animation Analysis

Date: 2026-12-13

### Battery View
- [x] onDraw() drawing flow inventoried.
- [x] prepRing() identified.
- [x] drawRingAnimated() identified.
- [x] drawTopLabel() identified.
- [x] ensureRainbowShaders() identified.
- [x] getAnimatedLevel() identified.
- [x] drawBoltIcon() identified.
- [x] drawPercentText() identified.

### Network View
- [x] onDraw() drawing flow inventoried.
- [x] drawCenterIcon() identified.
- [x] drawBottom() identified.
- [x] drawDots() identified.
- [x] drawAirplaneIcon() identified.
- [x] drawBottomMode() identified.
- [x] getEffectiveDotLevel() identified.
- [x] syncAnimationTargets() identified.

### View Lifecycle
- [x] onAttachedToWindow() identified.
- [x] onDetachedFromWindow() identified.
- [x] run() methods identified.
- [x] DarkReceiver registration and cleanup identified.

### Pending Analysis
- [ ] Full animation bytecode reconstruction.
- [ ] Runnable scheduling and callback behavior.
- [ ] Complete control-flow analysis.
- [ ] Exception handler analysis.
- [ ] Android 17 compatibility assessment.

### Project Safety
- Original Android 10 archive preserved.
- No SystemUI modifications performed.
- Android 17 adaptation not approved.

### Next Step
Analyze getAnimatedLevel(), drawDots(), and run() methods in detail.

## CHECKPOINT 13 — Animation Bytecode Analysis

Date: 2026-12-13

### Scope
- Battery View: getAnimatedLevel(), run()
- Network View: drawDots(), syncAnimationTargets(), run()

### Findings
- Battery animation uses uptime-based timing.
- Network dot drawing uses trigonometric positioning and Canvas drawing.
- Both Views use Runnable-based updates and invalidate().
- Network View separates animation updates from slower state polling.
- Animation state is managed through dedicated fields in both Views.

### Verification Status
- [x] DEX source extracted and checksum recorded.
- [x] Target method structures inventoried.
- [x] Main field and method relationships identified.
- [ ] Exact animation constants and branch conditions verified.
- [ ] Full Runnable scheduling reconstructed.
- [ ] Complete exception-flow analysis.
- [ ] Android 17 compatibility assessment.

### Important Note
Previously identified timing constants and intervals remain preliminary
until their exact bytecode branches are independently verified.

### Project Safety
- Original Android 10 archive preserved.
- No SystemUI modifications performed.
- Android 17 adaptation not approved.

### Next Step
Continue detailed bytecode reconstruction, then begin Stage 10G:
Android 17 compatibility assessment.

## CHECKPOINT 14 — Network Animation Geometry Analysis

Date: 2026-12-13

### Scope
- Network View: drawDots()
- Network View: syncAnimationTargets()
- Relationship between animation targets and rendered dots.

### Preliminary Findings
- drawDots() uses Canvas drawing operations.
- Canvas.drawCircle() is part of the dot-rendering path.
- Math.toRadians() and Math.sin() are referenced.
- Paint alpha is updated during rendering.
- mDot and mTint are relevant fields in the drawing path.
- Four-dot rendering structure was identified in the
  preliminary analysis.

### Verification Status
- [ ] Complete drawDots() instruction-by-instruction reconstruction.
- [ ] Register mapping for X/Y coordinate calculations.
- [ ] Exact angle and radius formulas.
- [ ] Alpha interpolation and clamping conditions.
- [ ] Increasing-level and decreasing-level animation branches.
- [ ] Full syncAnimationTargets() state-transition reconstruction.
- [ ] Confirm all previously reported float constants.
- [ ] Re-verify Runnable scheduling and timing constants.
- [ ] Android 17 compatibility assessment.

### Important Note
The geometry, interpolation, and float constants listed in
previous analysis remain preliminary until independently
verified against the complete DEX instructions.

Previously reported animation intervals must also remain
subject to final bytecode verification.

### Project Safety
- Original Android 10 archive preserved.
- Source DEX remains unmodified.
- No SystemUI modifications performed.
- Android 17 adaptation not approved.

### Next Step
Complete register-level reconstruction of drawDots(),
then correlate its calculations with syncAnimationTargets().
Proceed to Stage 10G only after the source analysis is complete.

## CHECKPOINT 15 — Network Dot Level Logic Analysis

Date: 2026-12-13

### Scope
- Network View: getEffectiveDotLevel()
- Relationship with mWifiLevel, mSignalLevel,
  and mIsMobileData.
- Preparation for drawDots() reconstruction.

### Preliminary Findings
- getEffectiveDotLevel() is the method responsible
  for determining the effective network dot level.
- The previously proposed logic uses Wi-Fi level
  as the primary source.
- Mobile signal level is considered when Wi-Fi
  level is unavailable and mobile data is active.
- A maximum level of four dots was proposed.
- Exact fallback and clamping behavior remains
  subject to bytecode verification.

### Verification Status
- [ ] Complete instruction-by-instruction verification.
- [ ] Confirm all conditional branches.
- [ ] Confirm exact clamping behavior.
- [ ] Verify register-to-field mapping.
- [ ] Reconstruct drawDots() coordinate calculations.
- [ ] Verify alpha interpolation.
- [ ] Correlate dot level with syncAnimationTargets().
- [ ] Verify animation scheduling and timing.
- [ ] Android 17 compatibility assessment.

### Important Note
The proposed getEffectiveDotLevel() logic is
preliminary and must not be treated as a verified
bytecode reconstruction until independently checked.

### Project Safety
- Original Android 10 archive preserved.
- Source DEX remains unmodified.
- No SystemUI modifications performed.
- Android 17 adaptation not approved.

### Next Step
Verify getEffectiveDotLevel() directly against DEX
instructions, then continue register-level
reconstruction of drawDots().


## CHECKPOINT 16 — Network drawDots() Initial Analysis

Date: 2026-12-13

### Scope
- Network View: drawDots()
- Register-level reconstruction preparation.
- Canvas drawing references.
- Relationship with syncAnimationTargets().
- Preparation for coordinate and alpha verification.

### Preliminary Findings

#### drawDots()
- Method identified in original Android 10 DEX.
- Register count: 20.
- Incoming registers: 4.
- Instruction size: 261 code units.
- Exception handlers: None.

#### Identified Field References
- mDot
- mS
- mCx
- mCy
- mPrevDotLevel
- mTargetDotLevel
- mDotAnimStep

#### Related Method
- syncAnimationTargets() identified.
- Instruction size: 139 code units.
- Requires independent instruction-by-instruction verification.

### Verification Status
- [x] Original DEX identified.
- [x] drawDots() method identified.
- [x] Register count identified.
- [x] Main field references identified.
- [ ] Complete instruction disassembly.
- [ ] Verify all conditional branches.
- [ ] Map registers to fields and local values.
- [ ] Reconstruct exact dot coordinate calculations.
- [ ] Verify alpha interpolation.
- [ ] Reconstruct syncAnimationTargets().
- [ ] Verify animation scheduling and timing.
- [ ] Android 17 compatibility assessment.

### Important Note
The findings in this checkpoint are preliminary.
No complete drawDots() bytecode reconstruction has been approved.

Do not treat proposed coordinates, alpha calculations,
or animation behavior as verified until confirmed
against the original DEX instructions.

### Project Safety
- Original Android 10 archive preserved.
- Original DEX remains unmodified.
- No SystemUI modifications performed.
- Android 17 adaptation not approved.

### Next Step
Complete register-level disassembly of drawDots(),
then reconstruct syncAnimationTargets() and verify
the relationship between dot rendering and animation.

## CHECKPOINT 17 — Network Dot Rendering & Animation Analysis

Date: 2026-12-13

### Scope
- drawDots()
- syncAnimationTargets()
- run()
- Network dot rendering and animation behavior.

### Findings

#### getEffectiveDotLevel()
- [x] Method identified.
- [x] Wi-Fi priority identified.
- [x] Mobile-data fallback identified.
- [x] Cellular level clamping identified.

#### drawDots()
- [x] Method identified in original DEX.
- [x] Register count: 20.
- [x] Incoming registers: 4.
- [x] Instruction size: 261 code units.
- [x] Main drawing fields identified.
- [ ] Complete coordinate reconstruction.
- [ ] Horizontal spacing verification.
- [ ] Dot radius verification.
- [ ] Vertical animation calculation verification.
- [ ] Alpha interpolation verification.

#### syncAnimationTargets()
- [x] Method identified.
- [x] Instruction size: 139 code units.
- [x] Main transition fields identified.
- [ ] Complete instruction-level verification.
- [ ] Verify all transition branches.

#### run()
- [x] Animation runner identified in preliminary analysis.
- [ ] Verify animation step progression.
- [ ] Verify animation completion condition.
- [ ] Verify callback scheduling.
- [ ] Verify 16 ms and 400 ms intervals directly against DEX.
- [ ] Verify interaction with readNetworkState().

### Important Verification Note
The reported animation timing and detailed run() behavior
remain preliminary until independently verified against
the original DEX instructions.

Do not use unverified values as implementation constants.

### Project Safety
- Original Android 10 archive preserved.
- Original DEX remains unmodified.
- No SystemUI modifications performed.
- Android 17 adaptation not approved.

### Next Step
Complete the register-level reconstruction of drawDots(),
including dot coordinates, radius, vertical movement,
and alpha interpolation.

Then verify run() and syncAnimationTargets()
instruction by instruction.

### Project Status
Current phase: Android 10 source reverse engineering.
Implementation phase: Not started.

## CHECKPOINT 18 — Network View Rendering Reconstruction

Date: 2026-12-13

### Objective
Continue reconstructing the original Android 10 Network View
before any Android 17 adaptation.

### Source Integrity
- Original archive: iPhone Duo Kw (A10).zip
- Original DEX SHA-256:
  02c5357336aa71c3a7e5dc4b67b7f9c219c4d8490c9d2fa2cd7c01b06243ab31
- Original archive and DEX must remain unchanged.

### Findings
- getEffectiveDotLevel(): reconstructed.
- drawDots(): method identified, 20 registers,
  4 incoming registers, 261 code units.
- syncAnimationTargets(): method identified,
  139 code units.
- run(): animation runner identified.
- Latest reconstruction of drawing geometry and animation
  requires independent verification against original DEX.
- Reported animation intervals and step limits also
  require direct verification.

### Verification Status
- [x] Original source identified.
- [x] getEffectiveDotLevel() reconstructed.
- [x] drawDots() identified.
- [x] Main drawing fields identified.
- [ ] Verify drawDots() formulas and branches.
- [ ] Verify alpha interpolation.
- [ ] Complete syncAnimationTargets() verification.
- [ ] Complete run() verification.
- [ ] Analyze onDraw().
- [ ] Analyze view dimension initialization.
- [ ] Analyze mS, mCx, and mCy assignments.
- [ ] Analyze readNetworkState().
- [ ] Analyze center and bottom drawable rendering.
- [ ] Android 17 compatibility assessment.
- [ ] SystemUI implementation and testing.

### Project Safety
- Original Android 10 archive preserved.
- Original DEX unmodified.
- No SystemUI modifications approved.
- Android 17 adaptation not started.

### Next Step
CHECKPOINT 19 — Network View Lifecycle and Geometry Analysis.

Start with onDraw(), view dimensions, and coordinate initialization.

Current phase: Android 10 source reverse engineering.
Implementation phase: NOT STARTED.

# CHECKPOINT 21 — Network View Lifecycle Analysis Preparation

Date: 2026-12-13

## Project
DualBar — Android 10 Source Reverse Engineering

## Previous Checkpoint
CHECKPOINT 20 — Network View Lifecycle and Geometry Analysis

## 1. Identified Methods
- getEffectiveDotLevel()
- drawDots()
- syncAnimationTargets()
- run()

Note:
Detailed geometry and animation findings still require
independent instruction-level verification.

## 2. Current Analysis Target

### A. View Lifecycle
- [ ] Locate onDraw().
- [ ] Verify rendering method calls.
- [ ] Locate onMeasure().
- [ ] Locate onSizeChanged().
- [ ] Verify invalidate() usage.

### B. Geometry Initialization
- [ ] Locate mS initialization.
- [ ] Locate mCx initialization.
- [ ] Locate mCy initialization.
- [ ] Verify View dimensions and coordinate calculations.

### C. Network State
- [ ] Locate readNetworkState().
- [ ] Verify mWifiLevel updates.
- [ ] Verify mSignalLevel updates.
- [ ] Verify mIsMobileData updates.
- [ ] Verify airplane-mode handling.

### D. Drawable Rendering
- [ ] Verify center drawable selection.
- [ ] Verify bottom drawable selection.
- [ ] Verify drawable transition behavior.

## 3. Rendering Flow — Working Hypothesis

Network State
    |
readNetworkState()
    |
syncAnimationTargets()
    |
Animation Runner
    |
onDraw()
    |
drawDots() + Center Drawable + Bottom Drawable
    |
Status Bar

This flow is a working map, not a fully verified
method-call sequence.

## 4. Project Safety
- Original Android 10 archive preserved.
- Original DEX must remain unchanged.
- No SystemUI modifications performed.
- Android 17 adaptation not approved.

## 5. Next Step
CHECKPOINT 22 — Direct DEX Verification of Network View Lifecycle.

Priority:
1. Locate onDraw().
2. Verify actual rendering calls.
3. Locate dimension and coordinate initialization.
4. Trace readNetworkState().

## 6. Project Phase
Android 10 source reverse engineering.

Implementation phase: NOT STARTED.

## CHECKPOINT 38 — Battery View Analysis

### Class
IPhoneDuoBatteryView

### Method inventory
- Constructor
- arc()
- drawBoltIcon()
- drawPercentText()
- drawRingAnimated()
- drawTopLabel()
- ensureRainbowShaders()
- fillColor()
- getAnimatedLevel()
- makePaint()
- prepRing()
- readBatteryState()
- trackColor()
- updateTint()
- onAttachedToWindow()
- onDarkChanged()
- onDetachedFromWindow()
- onDraw()
- onLayout()
- onMeasure()
- run()

### Battery state
- Uses ACTION_BATTERY_CHANGED.
- Uses Context.registerReceiver().
- Reads Intent extras.
- Uses PowerManager.isPowerSaveMode().
- Reads Settings.System values.

### Visual engine
- Canvas.drawArc().
- Canvas.drawPath().
- SweepGradient.
- Matrix.
- Paint alpha.
- SystemClock.uptimeMillis().

### Important fields
- mLevel
- mCharging
- mPowerSave
- mShowPercent
- mRainbowStyle
- mRainbowFillShader
- mRainbowTrackShader
- mAnimStep
- mSplitProgress

### Lifecycle
- DarkReceiver registration and removal.
- Runnable cleanup.
- Battery state update.

### Pending
- Exact preference keys and defaults.
- Charging animation formula.
- Rainbow color configuration.
- Battery ring geometry.
- Android 17 API compatibility.
- Battery broadcast behavior validation.

### Safety
- Original DEX preserved.
- No SystemUI modification.
- Implementation not started.

### Next
CHECKPOINT 39 — Battery Settings & Animation Logic.


## CHECKPOINT 38 — Battery View Analysis

### Class
IPhoneDuoBatteryView

### Method inventory
- Constructor
- arc()
- drawBoltIcon()
- drawPercentText()
- drawRingAnimated()
- drawTopLabel()
- ensureRainbowShaders()
- fillColor()
- getAnimatedLevel()
- makePaint()
- prepRing()
- readBatteryState()
- trackColor()
- updateTint()
- onAttachedToWindow()
- onDarkChanged()
- onDetachedFromWindow()
- onDraw()
- onLayout()
- onMeasure()
- run()

### Battery state
- Uses ACTION_BATTERY_CHANGED.
- Uses Context.registerReceiver().
- Reads Intent extras.
- Uses PowerManager.isPowerSaveMode().
- Reads Settings.System values.

### Visual engine
- Canvas.drawArc().
- Canvas.drawPath().
- SweepGradient.
- Matrix.
- Paint alpha.
- SystemClock.uptimeMillis().

### Important fields
- mLevel
- mCharging
- mPowerSave
- mShowPercent
- mRainbowStyle
- mRainbowFillShader
- mRainbowTrackShader
- mAnimStep
- mSplitProgress

### Lifecycle
- DarkReceiver registration and removal.
- Runnable cleanup.
- Battery state update.

### Pending
- Exact preference keys and defaults.
- Charging animation formula.
- Rainbow color configuration.
- Battery ring geometry.
- Android 17 API compatibility.
- Battery broadcast behavior validation.

### Safety
- Original DEX preserved.
- No SystemUI modification.
- Implementation not started.

### Next
CHECKPOINT 39 — Battery Settings & Animation Logic.


## CHECKPOINT 38 — Battery View Analysis

### Class
IPhoneDuoBatteryView

### Method inventory
- Constructor
- arc()
- drawBoltIcon()
- drawPercentText()
- drawRingAnimated()
- drawTopLabel()
- ensureRainbowShaders()
- fillColor()
- getAnimatedLevel()
- makePaint()
- prepRing()
- readBatteryState()
- trackColor()
- updateTint()
- onAttachedToWindow()
- onDarkChanged()
- onDetachedFromWindow()
- onDraw()
- onLayout()
- onMeasure()
- run()

### Battery state
- Uses ACTION_BATTERY_CHANGED.
- Uses Context.registerReceiver().
- Reads Intent extras.
- Uses PowerManager.isPowerSaveMode().
- Reads Settings.System values.

### Visual engine
- Canvas.drawArc().
- Canvas.drawPath().
- SweepGradient.
- Matrix.
- Paint alpha.
- SystemClock.uptimeMillis().

### Important fields
- mLevel
- mCharging
- mPowerSave
- mShowPercent
- mRainbowStyle
- mRainbowFillShader
- mRainbowTrackShader
- mAnimStep
- mSplitProgress

### Lifecycle
- DarkReceiver registration and removal.
- Runnable cleanup.
- Battery state update.

### Pending
- Exact preference keys and defaults.
- Charging animation formula.
- Rainbow color configuration.
- Battery ring geometry.
- Android 17 API compatibility.
- Battery broadcast behavior validation.

### Safety
- Original DEX preserved.
- No SystemUI modification.
- Implementation not started.

### Next
CHECKPOINT 39 — Battery Settings & Animation Logic.


## CHECKPOINT 38 — Battery View Analysis

### Class
IPhoneDuoBatteryView

### Method inventory
- Constructor
- arc()
- drawBoltIcon()
- drawPercentText()
- drawRingAnimated()
- drawTopLabel()
- ensureRainbowShaders()
- fillColor()
- getAnimatedLevel()
- makePaint()
- prepRing()
- readBatteryState()
- trackColor()
- updateTint()
- onAttachedToWindow()
- onDarkChanged()
- onDetachedFromWindow()
- onDraw()
- onLayout()
- onMeasure()
- run()

### Battery state
- Uses ACTION_BATTERY_CHANGED.
- Uses Context.registerReceiver().
- Reads Intent extras.
- Uses PowerManager.isPowerSaveMode().
- Reads Settings.System values.

### Visual engine
- Canvas.drawArc().
- Canvas.drawPath().
- SweepGradient.
- Matrix.
- Paint alpha.
- SystemClock.uptimeMillis().

### Important fields
- mLevel
- mCharging
- mPowerSave
- mShowPercent
- mRainbowStyle
- mRainbowFillShader
- mRainbowTrackShader
- mAnimStep
- mSplitProgress

### Lifecycle
- DarkReceiver registration and removal.
- Runnable cleanup.
- Battery state update.

### Pending
- Exact preference keys and defaults.
- Charging animation formula.
- Rainbow color configuration.
- Battery ring geometry.
- Android 17 API compatibility.
- Battery broadcast behavior validation.

### Safety
- Original DEX preserved.
- No SystemUI modification.
- Implementation not started.

### Next
CHECKPOINT 39 — Battery Settings & Animation Logic.


## CHECKPOINT 38 — Battery View Analysis

### Class
IPhoneDuoBatteryView

### Method inventory
- Constructor
- arc()
- drawBoltIcon()
- drawPercentText()
- drawRingAnimated()
- drawTopLabel()
- ensureRainbowShaders()
- fillColor()
- getAnimatedLevel()
- makePaint()
- prepRing()
- readBatteryState()
- trackColor()
- updateTint()
- onAttachedToWindow()
- onDarkChanged()
- onDetachedFromWindow()
- onDraw()
- onLayout()
- onMeasure()
- run()

### Battery state
- Uses ACTION_BATTERY_CHANGED.
- Uses Context.registerReceiver().
- Reads Intent extras.
- Uses PowerManager.isPowerSaveMode().
- Reads Settings.System values.

### Visual engine
- Canvas.drawArc().
- Canvas.drawPath().
- SweepGradient.
- Matrix.
- Paint alpha.
- SystemClock.uptimeMillis().

### Important fields
- mLevel
- mCharging
- mPowerSave
- mShowPercent
- mRainbowStyle
- mRainbowFillShader
- mRainbowTrackShader
- mAnimStep
- mSplitProgress

### Lifecycle
- DarkReceiver registration and removal.
- Runnable cleanup.
- Battery state update.

### Pending
- Exact preference keys and defaults.
- Charging animation formula.
- Rainbow color configuration.
- Battery ring geometry.
- Android 17 API compatibility.
- Battery broadcast behavior validation.

### Safety
- Original DEX preserved.
- No SystemUI modification.
- Implementation not started.

### Next
CHECKPOINT 39 — Battery Settings & Animation Logic.



## CHECKPOINT 38 — Battery View Analysis

### Class
IPhoneDuoBatteryView

### Method inventory
- Constructor
- arc()
- drawBoltIcon()
- drawPercentText()
- drawRingAnimated()
- drawTopLabel()
- ensureRainbowShaders()
- fillColor()
- getAnimatedLevel()
- makePaint()
- prepRing()
- readBatteryState()
- trackColor()
- updateTint()
- onAttachedToWindow()
- onDarkChanged()
- onDetachedFromWindow()
- onDraw()
- onLayout()
- onMeasure()
- run()

### Battery state
- Uses ACTION_BATTERY_CHANGED.
- Uses Context.registerReceiver().
- Reads Intent extras.
- Uses PowerManager.isPowerSaveMode().
- Reads Settings.System values.

### Visual engine
- Canvas.drawArc().
- Canvas.drawPath().
- SweepGradient.
- Matrix.
- Paint alpha.
- SystemClock.uptimeMillis().

### Important fields
- mLevel
- mCharging
- mPowerSave
- mShowPercent
- mRainbowStyle
- mRainbowFillShader
- mRainbowTrackShader
- mAnimStep
- mSplitProgress

### Lifecycle
- DarkReceiver registration and removal.
- Runnable cleanup.
- Battery state update.

### Pending
- Exact preference keys and defaults.
- Charging animation formula.
- Rainbow color configuration.
- Battery ring geometry.
- Android 17 API compatibility.
- Battery broadcast behavior validation.

### Safety
- Original DEX preserved.
- No SystemUI modification.
- Implementation not started.

### Next
CHECKPOINT 39 — Battery Settings & Animation Logic.


## CHECKPOINT 44 — Repository & Source Integrity Audit

- Repository snapshot extracted and inspected.
- Branch main, HEAD 1de9666.
- 15 commits in transferred Git snapshot.
- docs/CHECKPOINT.md ends at checkpoint 21.
- PROJECT_STATUS.md and CHANGELOG.md are empty.
- analysis/source/classes.dex is untracked.
- DEX size: 18,760 bytes.
- DEX SHA256 matches original archive.

Field corrections:
- Confirmed: mRect, mBoltBounds, mBoltMatrix,
  mBoltPaint, mDrawBoltPath, mTextBounds.
- mRingBounds and mBoltPath are not confirmed.
- mS, mCx, mCy are not confirmed as fields.

Android 17:
- Target SystemUI.apk not present in inspected snapshot.
- Target compatibility remains unverified.

Safety:
- Original DEX unchanged.
- No SystemUI or ROM modification.
- Implementation not started.

Next:
CHECKPOINT 45 — Source Analysis Correction & Documentation Sync.


## CHECKPOINT 48 — Battery Geometry Bytecode Analysis

Verified from DEX instructions:

prepRing():
- Reads mS, mCx, mCy.
- Calls RectF.set().
- Calls Paint.setStrokeWidth().
- Checks mCharging, mPowerSave, and mRainbowStyle.
- Calls ensureRainbowShaders().
- Configures Paint shaders and colors.

drawRingAnimated():
- Reads mSplitProgress, mTrack, and mFill.
- Calls getAnimatedLevel().
- Calls arc() twice.
- Uses Math.min().

drawBoltIcon():
- Uses mBoltPath, mBoltBounds, mBoltMatrix,
  mDrawBoltPath, and mBoltPaint.
- Calls Matrix.reset().
- Calls Matrix.postTranslate().
- Calls Matrix.postScale().
- Calls Path.transform().
- Calls Canvas.drawPath().

Exact radius, stroke width, arc angles,
bolt coordinates, and animation interpolation
remain unverified.

Original DEX unchanged.
No SystemUI modification.
Implementation not started.

Next:
CHECKPOINT 49 — Measurement and Geometry
Constant Analysis.


## CHECKPOINT 60 — Direct SystemUI APK Audit

### Source
- Directly uploaded SystemUI.apk
- Size: 55,812,065 bytes
- ZIP entries: 4,325
- DEX files: 3
- resources.arsc: 16,578,132 bytes
- SHA256: 02c9a7fd26f49b7454efcdb2d894dca0babd442b43dd3b65ba9fe6eb8a1f3f13

### Confirmed resources
- system_icons.xml
- status_bar.xml
- super_status_bar.xml
- mobile_signal_group.xml
- status_bar_mobile_signal_group_new.xml
- status_bar_mobile_signal_group_inner.xml
- new_status_bar_wifi_group.xml
- status_bar_wifi_group_inner.xml

### Updated drawables
- ic_4g_mobiledata_updated.xml
- ic_4g_plus_mobiledata_updated.xml
- ic_lte_mobiledata_updated.xml
- ic_lte_plus_mobiledata_updated.xml

### DEX findings
- MobileSignalController
- ModernStatusBarMobileView
- MobileViewLogger
- MobileIconsViewModel
- StatusBarPipelineFlags
- StatusBarIconControllerImpl

### Limitations
- Include resource IDs not yet reliably resolved.
- Vector typed attributes not yet fully decoded.
- Runtime method-level binding path not yet traced.
- No APK modification performed.
- Original APK remains untouched.

### Next
CHECKPOINT 61 — Resource table resolution, vector attribute decoding and DEX class relationship analysis.

## CHECKPOINT 67 — Binder Data Flow to View Operations

### Source
- SystemUI.apk
- classes2.dex
- MobileIconBinder coroutine bytecode references

### Signal flow
getIcon():
- SignalIconModel.getLevel()
- getNumberOfLevels()
- getShowExclamationMark()
- ThemeIconController.getThemedSignalIcon()
- ImageView.setImageDrawable()
- SignalDrawable.setLevel()

### Network type flow
getNetworkTypeIcon():
- getSmallMobileData()
- Flow.distinctUntilChanged()
- Flow.combine()

### Network background
getNetworkTypeBackground():
- FrameLayout.setBackgroundResource()
- FrameLayout.setBackgroundTintList()
- ImageView.setImageTintList()

### Activity
getActivityInVisible():
- Dedicated coroutine collector

getActivityOutVisible():
- Dedicated coroutine collector

getActivityContainerVisible():
- Dedicated coroutine collector
- View visibility updates

### Content description
getContentDescription():
- Flow.distinctUntilChanged()
- View.setContentDescription()
- StatusBarIconView.setDecorColor()

### Visibility
- Multiple View.setVisibility() calls
- ViewGroup.requestLayout()

### Special finding
DEX contains:
- cellular
- satelliteV2

### Analysis
- Signal rendering is dynamic.
- Network type and small mobile data are combined.
- Network background is independently updated.
- Incoming and outgoing activity use separate collectors.
- Content description has its own collector.
- Exact ImageView-to-resource-name mapping remains unresolved.

### Implementation
Not started.
No APK modifications.

### Next
CHECKPOINT 68 — Resolve R$id and R$layout resource
symbols, then map binder constructor parameters to
actual layout components.
