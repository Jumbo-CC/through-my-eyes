# Through My Eyes · product workspace and staging review

## Product direction
A simple, accessible tool for exploring and sharing how vision can differ. Preserve the existing white-and-blue design, sample landscape, local photo processing, optical prescription model and comparison controls. The interface itself is never affected by simulation.

## Ideas and feedback
- [x] Explore other visual impairments: five adjustable illustrative effects beyond prescription.
- [x] Both eyes and individual eyes, same prescription, astigmatism, calibration.
- [x] Hide/show on-image divider, flip sides, original or simulated only, accessible external slider.
- [x] Easier sharing: native image sharing where available, PNG save, copy text description.
- [ ] Validate terminology, effects and usability with people with lived experience.
- [ ] Explore combinations of vision differences only after validating individual effects.
- [ ] Collect anonymized usability feedback and distinguish observations from proposals. Do not post personal health data or prescription details here; this repository is public.

## Accessibility design decisions
Native form controls with explicit labels and visible keyboard focus; 48px major control targets; high-contrast and larger-text settings; no forced animation; no dependence on dragging; textual description of active effect and comparison; status announcements; responsive single-column layout and zoom not disabled. These are implementation choices, not a claim of WCAG compliance. A canvas is visual and descriptions cannot make its actual appearance available to a blind user.

## Simulation limitations
Cloudy, central/peripheral loss and reduced contrast are illustrative artistic models. Color transforms are approximate linear-RGB matrix examples with a nonclinical blend control. Prescription rendering retains the original heuristic optical model; actual vision depends on far more than prescription, camera angle or photograph. Not a diagnostic tool, a safety assessment, or a representation of all people with a condition. Do not use as an accessibility compliance simulator.

## Test on GitHub
Open a Codespace on staging. Open forwarded port 8000 under Ports, keeping it private. If needed run `python -m http.server 8000 --bind 0.0.0.0`. Stop Codespace when done. Codespaces may use included quota or incur charges.

## Verification
29 simulated DOM/canvas assertions passed: sample initialization, five effects and zero intensity identity, four color transforms, central/peripheral behavior, slider value and description, side flip, handle visibility, original/simulated views, same prescription, astigmatism, single eye description, reset, export canvas and label targets. JavaScript syntax passed. This is not a real browser, screenshot, screen reader or device test.

## Review checklist
- [ ] Mobile Safari and desktop Chrome: actual pixels update for slider, prescription and every effect.
- [ ] Photo upload/reset/error; portrait and landscape; PNG save, native share and clipboard fallback.
- [ ] VoiceOver and keyboard: focus order, labels, range values, selection, status and no traps.
- [ ] 200% zoom, narrow layout, contrast and text size, touch scrolling and divider gestures.
- [ ] Review with people with different visual impairments; verify simulation language with expert input.
- [ ] Owner explicitly approves release.

## Release history
Staging iteration only; main remains at 3fc6f43ccfaa6bda5e41424dd94af131e88d0aad. No deployment or merge without explicit owner approval.
