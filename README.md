# Turn-Based Mobile Game

A production native game for short, turn-based matches with model-backed turn validation and opponent moves.

The first client is iOS (UIKit and SwiftUI). Android follows on the same shared Kotlin Multiplatform core, with dedicated Compose UI. The shared module encodes structured game state, calls the model, and applies accepted turns so neither platform UI owns validation or opponent policy.

Full sources live in a private repository. [Request access](https://github.com/openformstudio/turn-based-mobile-game).

All rights reserved; see [LICENSE](LICENSE).

## Problem class

Turn-based mobile games fail in predictable engineering ways when the UI both judges turns and picks opponent moves: illegal actions slip through, opponents desync, and a second platform becomes a rewrite.

This project treats that as a **shared engine plus inference** problem: a Kotlin Multiplatform core, thin platform UI, and a language model that validates turns and returns the opponent’s next action. It is not a social network, a live-service backend, or a cross-platform UI toolkit experiment.

## Tech stack

| Layer | Choice |
|-------|--------|
| Shared core | Kotlin Multiplatform (state, encode, apply, model adapter) |
| Inference | Language model for turn validation and opponent next move |
| iOS | UIKit + SwiftUI |
| Android | Kotlin / Jetpack Compose (soon after iOS) |
| First matches | Local vs the model on one device (hosted inference adapter allowed; no multiplayer backend) |
| Delivery | GitHub, Xcode, Gradle |

React Native and Compose Multiplatform UI for iOS are out of scope. Native UI stays platform-dedicated; shared logic is the engine and the model contract, not a second JavaScript UI stack.

## General architecture

```mermaid
flowchart LR
  subgraph first [First_client]
    iOS["iOS · UIKit + SwiftUI"]
  end
  subgraph soon [Following]
    Android["Android · Compose"]
  end
  iOS --> KMP["KMP core"]
  Android --> KMP
  KMP --> Model["Language model"]
```

**Shared core, dedicated UI.** iOS ships first. Android is a new shell on the same module, not a port of Swift policy.

**Model in the match loop.** Human turns are validated by the model. The opponent seat is a next-action from the same adapter. UI does not decide either.

**Apply after accept.** Geometry that follows an accepted turn (scoring, extra turns, match end) runs in KMP so both clients stay aligned.

**Local play, two-store ready.** The first proof is a finished local match on iOS. Accounts and multiplayer are not required for that proof. Coding agents are not part of the app runtime.

## Engineering challenges

- **One inference contract** shared by iOS and Android, including tests that do not call a live vendor
- **UIKit board + SwiftUI chrome** without forking match state
- **Inference off the main thread**, with timeout and malformed-output handling
- **Hosted vs on-device** model runtime behind the same adapter
- **No hidden second ruleset** in the UI that silently “corrects” the model

## Key tech decisions

1. **iOS first.** UIKit and SwiftUI for the first production client; Android UI follows.
2. **KMP for the engine and the model boundary, not for pixels.** Dedicated Swift and Compose surfaces.
3. **Language model for validation and opponent moves** as product runtime, not as a later add-on bot.
4. **No multiplayer backend in the first proof.** A hosted model adapter is not a matchmaking service.
5. **Coding agents stay on the delivery plane.**
