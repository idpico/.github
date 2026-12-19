# IDPico Engineering

**Official-spec passport, visa, and ID photo verification built on deterministic computer vision and zero-storage privacy.**

- Website: [https://idpico.com](https://idpico.com)
- About IDPico: [https://idpico.com/about/](https://idpico.com/about/)
- Privacy Policy: [https://idpico.com/privacy-policy/](https://idpico.com/privacy-policy/)
- Contact: [support@idpico.com](mailto:support@idpico.com)

---

## Core Engineering Principles

1. **Zero generative AI face retouching:** Official passport and visa photos are measured, aligned, and cropped deterministically. Facial skin, eyes, ears, and expressions are never synthetically altered.
2. **In-memory & browser-local privacy:** Browser prep tools and binary pre-checks run locally with zero image uploads. Server-side compliance checks run strictly in volatile RAM and discard images immediately after responding.
3. **Zero third-party SDK telemetry:** Client-side WebAssembly bundles strip upstream analytics loggers so no usage pings leave the user's browser.
4. **Honest pass/fail boundaries:** Unfixable photo defects (glare, harsh side shadows, closed eyes, cropped crowns) display actionable retake coaching rather than pushing a download; known software blind spots are disclosed openly.

---

## Public Repositories

- **`photo-spec-checks`** — Zero-dependency MIT-licensed JavaScript utility for checking JPEG Baseline (`SOF0`) vs. Progressive (`SOF2`), `APP2` ICC color profiles (including Apple Display P3 `mluc` UTF-16BE), EXIF orientation, 24-bit color depth, and exact integer US Department of State `20:1` JPEG compression math locally in Node or any modern browser.

---

*IDPico is an independent software utility operated by Homestead Goods LLC (Wyoming, United States) and is not affiliated with any government agency or embassy.*
