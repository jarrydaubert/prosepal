# ProsePal

We make ProsePal, an iPhone app that helps people find the right words for
life’s meaningful moments.

You might know exactly what you want to say or be staring at a blank card.
ProsePal helps you find a starting point and shape a message that sounds like
you, from a quick thank-you to a note of sympathy. You decide what to say
and when to share it.

We want ProsePal to be the app you reach for when a personal message matters.
That means exceptional writing assistance, a natural iPhone experience and
care for the private details you entrust to us.

## Working on ProsePal

The SwiftUI app, Swift package and tests live in `prosepal-ios/`. The backend
lives in `supabase/`.

Agents start with [AGENTS.md](AGENTS.md). Source/tests describe implementation;
[ProsePal iOS in Linear](https://linear.app/jgf-projects/project/prosepal-ios-300804eeeb06) owns unresolved work and intended changes.

- [PRODUCT](docs/PRODUCT.md): scope and settled product constraints.
- [ARCHITECTURE](docs/ARCHITECTURE.md): ownership and dependency boundaries.
- [RUNBOOK](docs/RUNBOOK.md): build, validation, staging and release procedures.
- [CONFIGURATION](docs/CONFIGURATION.md): exact keys and where to supply them.
- [WRITING EVALUATION](docs/WRITING_EVALUATION.md): synthetic evaluation protocol.

Local build (macOS, Xcode with iOS 26 SDK and Swift 6.2 or later):

```bash
cd prosepal-ios
swift build
```
