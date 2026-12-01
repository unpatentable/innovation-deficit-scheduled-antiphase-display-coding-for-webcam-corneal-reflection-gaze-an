# Deficit-Scheduled Antiphase Display Coding for Webcam Corneal-Reflection Gaze Anchors

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital Media & Entertainment](https://unpatentable.org/innovation/?domain=digital-media-entertainment)
**Subdomain:** [Gaming Innovations](https://unpatentable.org/innovation/?domain=digital-media-entertainment&subdomain=gaming-innovations)

---

### Why We Invented This Technology
People with severe motor impairments (ALS, spinal muscular atrophy, cerebral palsy, high spinal cord injury, muscular dystrophy; plausibly low millions worldwide, my estimate) can often play games and socialise online only through eye-gaze input. The one search I ran found the same class of hardware sold at about $250-360 as a consumer gaming tracker and at roughly €9,000-$15,000 as a dedicated assistive unit, with the consumer device reportedly licence-restricted to gaming-assist use and lacking Mac/Linux drivers. If nothing changes, those without insurance or grant cover, and most people in low-income countries, stay locked out of play, community and often communication. The search did not confirm the patent side: that one vendor's portfolio on pupil-centre/corneal-reflection tracking is the cause is my recollection, not a verified finding, and should be checked with a freedom-to-operate review.

### The Innovation
## Abstract
Webcam gaze trackers are precise enough frame-to-frame but drift in accuracy with posture and lighting, forcing tiring recalibration. This concept turns the monitor into the tracker's illuminator. The display adds a faint, spatially antiphase, near-isoluminant chromatic code whose total emitted flux change is zero. Diffuse reflections from skin and room therefore cancel, and only the mirror-like corneal image of the screen survives per-pixel demodulation. That image yields a self-scaled, head-pose-invariant absolute gaze anchor. An irrigation-style balance controller injects code only when native game content supplies too little signal and accumulated bias uncertainty exceeds what the current task tolerates. No hardware is added to a $10–20 webcam.

## Background & Prior Work
Using the screen's corneal reflection for gaze is published. Iqbal & Lee (2008) used monitor refresh flicker with a high-speed camera. ScreenGlint (Huang et al., 2017) used the passive phone-screen glint relative to the iris. HiFiGaze (Kim et al., CHI 2026) uses known screen content to isolate the reflection, and reports degradation on dark content. US 2015/0022435 discloses an imperceptible "latent image" in display output read from the eye. US 10,485,420 inserts calibration patterns among VR frames. EP2309307A1 computes gaze from a screen pattern's corneo-scleral reflection. Cross-ratio and homography-normalised methods (Yoo & Chung; Hansen et al.) use four infrared LEDs at the screen corners.

None of the reviewed disclosures (patents read as search snippets only) describes three things:
- a zero-net-flux antiphase code that optically nulls diffuse reflection;
- signed dipole demodulation at webcam resolution;
- demand-and-deficit scheduling of code injection.

## Competitive Landscape & Strategic Edge
Tobii-class devices rely on dedicated infrared illuminators, custom sensors and licensed software stacks. Open webcam projects (WebGazer, OpenTrack-style head trackers, appearance-based networks) need no hardware but lack a physical absolute reference. Their bias wanders as a wheelchair or bed user's posture changes.

The blind spot is that screen reflections in the eye are treated as noise, or as a passive cue that fails on dark scenes. Nobody treats the reference signal as a managed resource, supplied only where native content falls short. A software-only anchor layer can sit beneath any open tracker and any game, and it avoids dedicated infrared illuminator hardware altogether. Whether it also avoids every vendor patent is a freedom-to-operate question this report does not settle.

## Core Concept
**Inversions.** Three assumptions are reversed. Screen reflections become the measurement carrier instead of a nuisance. The display actively interrogates the eye instead of being watched passively. Recalibration is triggered by a measured information deficit, not by a schedule or a user action.

**Anchor geometry.** The cornea is a convex mirror of radius r ≈ 7.8 mm and focal length 3.9 mm. Take a camera in the screen plane and small angles. A screen point L reflects at image offset (r/2)·l from the corneal-centre projection. The iris centre appears at d·g. Here l and g are the angular offsets of L and of the optical axis from the camera direction, and d ≈ 4.2–5.2 mm is the distance from corneal centre to iris plane. The screen point L* whose reflection coincides with the iris centre therefore fixes gaze:

G = C + k·(L* − C) + o, with k = r/(2d) ≈ 0.75–0.93

C is the camera position in screen coordinates. o = D·tan κ is the visual-axis offset, and D is recovered from reflection size. k and κ are anatomical constants, calibrated once with 2–5 points and stored in a portable user profile.

**Antiphase code ("fertigation").** A click-through compositor overlay or engine shader adds a sinusoidal perturbation to the image the display is already delivering.
- The left half gets +δx(t) and the right half −δx(t), with δx = α·sin(2π·fx·t).
- The top half gets +δy(t) and the bottom half −δy(t), at fy.
- For 30 fps cameras, fx = 7.5 Hz and fy = 5 Hz. For 60 fps cameras, 15 Hz and 10 Hz.
- The perturbation is near-isoluminant: ΔB = δ and ΔG = −0.10·δ in linear light, which gives zero Rec.709 luminance change.
- α is chosen from the ladder {0.02, 0.04, 0.08, 0.12} of full scale, with 250 ms raised-cosine ramps.

Each code sums to zero over the screen. Every diffuse reflector (skin, sclera, iris, walls) integrates the whole screen and receives no net modulation. Only specular surfaces that spatially resolve the two halves retain the code. This suppresses room flicker and removes the dominant interference optically.

**Demodulation.**
1. Warp each eye region per frame into an iris-centred canonical frame, using a similarity transform from iris-centre and eye-corner landmarks. Upsample 4× and linearise gamma.
2. Downsample the composited frame buffer to 16×9 cells. Compute the mean M(t) and the antisymmetric modes mx(t) = left − right and my(t) = top − bottom. These contain native content plus any injected code.
3. Estimate display-to-camera latency τ by cross-correlating M(t) with cheek-skin brightness.
4. Over N = 24 frames (0.8 s) within a detected fixation (fast-tracker velocity below 15°/s), solve per pixel by least squares: y_u(t) = β0 + βM·M(t−τ) + βx(u)·mx(t−τ) + βy(u)·my(t−τ) + ε.
5. The maps βx and βy are signed dipoles, the reflected screen halves. Take the reflected screen centre s_c as the centroid of |βx| + |βy|.
6. Compute dipole moments px = Σ u·βx(u). They are invariant to symmetric optical blur because Σβx = 0. With lobe mass Qx = ½Σ|βx|, the screen-to-image Jacobian columns are jx = 2px/(W·Qx) and jy = 2py/(H·Qy), with a one-time point-spread correction on Q.
7. Then L* = S0 + J⁻¹·(u_iris − s_c), where S0 is the screen centre.

Because J is measured in every anchor, viewing distance and head translation cancel. Anchors are accepted only if the regression F-test passes (p < 0.01) and lobe parity matches mirror geometry. Spectacle reflections are rejected by spatial scale, since their sign boundary spans hundreds of pixels rather than about ten.

**Deficit scheduler (soil-water balance).** Bias uncertainty U (deg²) is treated as root-zone depletion: U ← U + E − R − I.
- Accrual E is the "evapotranspiration" term: E = c0·Δt + ch·‖Δpose‖² + cl·|Δillumination|. Starting values are c0 = 0.002 deg²/s and ch = 0.05 deg² per deg² of head rotation. Both are refitted from anchor residuals.
- Each accepted anchor of variance σa² removes U²/(U + σa²). The removal is credited to R ("rainfed", content-borne) when α = 0 and to I ("irrigation") otherwise.
- The management-allowed depletion is demand-aware: MAD = (θmin/4)². θmin is the smallest active target's angular size, reported by the game or defaulting to 4°.
- Injection occurs only when U > MAD and the predicted content-borne anchor signal-to-noise ratio is below 4. That prediction comes from the band-limited variance of mx and my after projecting out M.
- α is the smallest ladder step predicted to reach a ratio of 4. Injection stops at U < 0.5·MAD.

Motion-rich gameplay is thus mostly rainfed. Static menus and dark scenes, the reported weak spot of content-only methods, receive brief minimal supplemental code.

**Fusion and output.** Any open fast tracker (landmark or appearance regression, 30–60 Hz, one-euro filtered) supplies low-latency relative gaze. Anchor residuals are interpolated over screen position and head pose by ordinary kriging. The variogram is exponential, with range about 10° on screen and 15° of head rotation, and nugget σa². The corrected gaze is the fast estimate plus the kriged bias. It is emitted as a virtual HID pointer or gamepad axis and as a UDP stream. Anchors correct only slowly varying bias, so they add no latency.

## Physics & Logical Feasibility
A 24-inch monitor (531 × 299 mm) at 550 mm forms a 3.8 × 2.1 mm corneal image. A 1080p webcam with a 70° field of view samples 2.49 px/mm, so the image spans about 9.4 × 5.3 px. Tear-film Fresnel reflectance is ((1.336 − 1)/(1.336 + 1))² ≈ 2.1%. A 200 cd/m² screen therefore gives about 4 cd/m², against an estimated 6 cd/m² for a brown iris at 250 lux.

The following are estimates, not measurements:
- **Code amplitude:** about 1–3 digital counts at α = 0.08.
- **Noise reduction:** regression over 24 frames reduces noise by √(2/24) ≈ 0.29.
- **Centroid precision:** σc ≈ (σ/a)·w/√(12·N) ≈ 0.14 px over about 50 pixels.
- **Sensitivity:** d·sin 1° ≈ 73–91 µm, or 0.18–0.23 px per degree.
- **Resulting anchor error:** 0.6–0.8° from the reflection term, and roughly 1–1.5° per anchor once iris-centre error is included.

A 33 ms exposure attenuates a 7.5 Hz code by only sinc ≈ 0.90. Prerequisites are manual exposure and white balance, and video compression that preserves count-level chroma changes.

## Implementation Readiness & Key Constraints
A roadmap of about nine months fits under $50,000.
1. **Months 1–3:** offline prototype in Python/OpenCV with recorded video and a synthetic-eye bench (a 15.6 mm steel ball as corneal proxy) to verify dipole demodulation.
2. **Months 3–6:** real-time overlay and capture on Windows (Desktop Duplication), Linux (PipeWire) and macOS (ScreenCaptureKit), plus virtual HID output.
3. **Months 6–9:** visibility psychophysics and a pilot with 10–15 users, including wheelchair users, under ethics approval.

Hardware is about twenty assorted webcams (roughly $400).

Key constraints:
- MJPEG chroma quantisation may erase sub-count signals. Mitigations are uncompressed YUY2 region capture, higher α, or 1440p cameras.
- Eyelid occlusion in downward gaze.
- Exclusive-fullscreen games require borderless mode or a shader plug-in.

## Utility & Purpose
The system gives severely motor-impaired players and computer users a drift-resistant absolute gaze reference using only a commodity webcam and the monitor they already own. It removes repeated explicit recalibration, a major fatigue and caregiver burden. It tolerates posture shifts typical of wheelchair, bed and ventilator users. A one-time anatomical profile travels across devices. Immediate uses are gaze pointing, dwell selection and camera or aim control in games, on-screen keyboards, and communication software. All are delivered through standard HID interfaces, so existing titles work unmodified.

## Potential Applications & Impact
Beyond assistive gaming, the anchor layer can retrofit any webcam tracker used in several settings:
- usability research;
- remote reading and attention studies;
- telepresence gaze correction;
- low-cost foveated streaming;
- classroom accessibility in low-income regions.

Game engines could expose target-size demand through a small open API, letting accuracy be provisioned per scene. The broader methodological ripple is treating a sensing reference as a budgeted resource governed by a mass-balance controller. Supply is opportunistic first and supplemental second. The same pattern applies to structured-light depth cameras, camera-display calibration, and visible-light communication that coexists with content. Open publication keeps the antiphase zero-flux coding and the deficit scheduler available to every vendor and community project.

## Market/Adoption Feasibility (If Applicable)
Marginal cost per user is zero beyond a $10–20 webcam. Distribution is a free download and an engine plug-in. Processing is two small regions regressed over 24 frames and is negligible on integrated CPUs. Adoption barriers are per-camera variability, user trust in visible-light tracking, and integration with assistive software ecosystems. Enabling factors are ubiquitous 1080p–1440p webcams, mature open face-landmark models, standard screen-capture APIs, and existing open keyboards and communication tools that accept pointer input. Clinical procurement channels may still demand certified devices, so community and gaming channels come first.

## Risk & Counterarguments
- **Marginal signal:** the signal is close to the noise floor. Dark irises under bright room light, heavy compression or small laptop screens may push anchors beyond 2°.
- **Visibility:** tritan flicker at 5–7.5 Hz may be faintly visible at higher α.
- **Photosensitivity:** the code is balanced, near-isoluminant and far below general-flash luminance thresholds, but photosensitive users warrant conservative defaults: lower α, sub-3 Hz codes with longer windows, and an off switch.
- **Occlusion and glare:** eyeglass glare, ptosis and nystagmus reduce the anchor yield.
- **Legal:** existing display-illumination patents require a freedom-to-operate review.
- **Privacy:** corneal images can reveal screen content, so processing must stay local.

## Open Questions & Future Research Directions
- What are the detection thresholds for antiphase tritan codes across displays, ages and colour-vision types?
- How do the cancellation of diffuse signal and the anchor error behave with OLED, HDR and variable-refresh panels?
- Can binocular anchors estimate κ and k without any explicit calibration?
- Would spatially finer balanced codes (quadrupoles, or Hadamard sets) improve the Jacobian on larger screens?
- Can the accrual coefficients be learned per user as "crop coefficients" for specific conditions such as dystonic movement?
- Should the scheduler exploit loading screens and cut-scenes preferentially?
- How does performance scale with 4K webcams and phone cameras?

## Novelty Threshold Justification
**Medium Novelty.** The core idea of reading gaze from the display's own corneal reflection is published ([ScreenGlint](https://www.semanticscholar.org/paper/fcba7fa09f8bcbb203cf09b149558dabbfc47d13), [Iqbal & Lee](https://link.springer.com/chapter/10.1007/978-3-540-88906-9_14), [HiFiGaze](https://arxiv.org/abs/2603.19588)). So is hiding an imperceptible pattern in display output ([US 2015/0022435](https://patents.justia.com/patent/20150022435)). The concept was therefore narrowed to three elements not found in the reviewed material:
- a spatially antiphase, zero-net-flux chromatic code that cancels diffuse reflection, leaving a signed dipole whose blur-invariant moments give sub-pixel, self-scaled anchors;
- a unified regression in which injected code merely tops up native-content modes;
- a demand-aware soil-water-balance controller that injects only the measured deficit.

Patent claims were not read in full.

## References & Prior Art Checks
- Iqbal & Lee, 2008: https://link.springer.com/chapter/10.1007/978-3-540-88906-9_14
- Huang et al., ScreenGlint, CHI 2017: https://www.semanticscholar.org/paper/fcba7fa09f8bcbb203cf09b149558dabbfc47d13
- Kim et al., HiFiGaze, CHI 2026: https://arxiv.org/abs/2603.19588
- US 2015/0022435: https://patents.justia.com/patent/20150022435
- EP2309307A1: https://patents.google.com/patent/EP2309307A1/en
- US 10,485,420: https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10485420
- Nitschke et al., display-camera calibration from eye reflections: https://www.researchgate.net/publication/220135734
- From recall: Yoo & Chung 2005 (cross-ratio); Hansen et al. 2010 (homography normalisation); Guestrin & Eizenman 2006; Allen et al. 1998 (FAO-56); Papoutsaki et al. 2016 (WebGazer).

**Prior art searched:**
1. Query: `gaze estimation corneal reflection of display screen as light source temporally modulated screen pattern webcam "screen reflection" glint`. Results used: Iqbal & Lee; ScreenGlint; Nitschke et al.
2. Query: `patent eye tracking using display as illumination source coded modulated display pixels corneal reflection demodulation known displayed content gaze`. Results used: US 2015/0022435; EP2309307A1.
3. Query: `HiFiGaze known screen content corneal reflection gaze refinement; "latent image" display gaze tracking US20150022435 complementary frames imperceptible reflection eye`. Results used: HiFiGaze; US 10,485,420. This search returned nothing further on US 2015/0022435.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/deficit-scheduled-antiphase-display-coding-for-webcam-corneal-reflection-gaze-anchors)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-deficit-scheduled-antiphase-display-coding-for-webcam-corneal-reflection-gaze-anchors)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-deficit-scheduled-antiphase-display-coding-for-webcam-corneal-reflection-gaze-anchors)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Deficit-Scheduled-Antiphase-Display-Coding-for-Webcam-Corneal-Reflection-Gaze-Anchors.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Deficit-Scheduled-Antiphase-Display-Coding-for-Webcam-Corneal-Reflecti.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Deficit-Scheduled-Antiphase-Display-Coding-for-Webcam-Corneal-Reflec.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/DRSJtaCemkSXIvSiK7009g__OS1Ul1nT4p2gi_N136I)
- [View Implementation Guide on Arweave](https://arweave.net/duFkYR3ES3zdkFVFJ7E3NcmS3ZZgwjmYBdzoKNBkYTg)

**Suggested Citation:**
> Unpatentable.org (2026). *Deficit-Scheduled Antiphase Display Coding for Webcam Corneal-Reflection Gaze Anchors.* Defensive Publication Series.
> https://unpatentable.org/innovation/deficit-scheduled-antiphase-display-coding-for-webcam-corneal-reflection-gaze-anchors

---

```json
{
  "domain": "Digital Media & Entertainment",
  "subdomain": "Gaming Innovations",
  "published": "2026-12-01",
  "arweave_main_tx": "DRSJtaCemkSXIvSiK7009g__OS1Ul1nT4p2gi_N136I",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "duFkYR3ES3zdkFVFJ7E3NcmS3ZZgwjmYBdzoKNBkYTg",
  "value_unlocked": "$28B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
