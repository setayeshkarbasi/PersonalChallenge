# Breed Buddy: dog-breed matching quiz (SwiftUI)

A small iOS app that recommends dog breeds based on a short lifestyle quiz.
Built as a **personal challenge during the Apple Developer Academy** (December 2024), to practise SwiftUI navigation, state management and data modelling.

## What it does

1. **Home screen:** start the quiz.
2. **Quiz:** 5 multiple-choice questions about lifestyle, dog experience, training effort, health-risk tolerance and walking style.
3. **Results:** a list of recommended breeds. Tap a breed for its detail page.

## How it is built

| Part | Implementation |
|---|---|
| UI | SwiftUI: `NavigationView`, `NavigationLink`, `ScrollView`, `List` |
| State | `@State` dictionary of selected answers, keyed by question `UUID` |
| Data model | `DogQuizQuestion` struct + `DogQuizQuestionType` enum; questions held in an `ObservableObject` with `@Published` |
| Recommendation logic | Rule-based filter in `ResultsView`: answer combinations map to breed lists, with a fallback to all breeds |

```
Models/   DogQuizQuestion.swift (quiz data model)
Views/    ContentView → QuestionnaireView → ResultsView → DogDetailView
```

## Known limitations (and what I would do next)

- **Fragile matching:** the rules compare exact answer text, so small differences (curly vs straight apostrophes, shortened sentences) make most answers fall back to "all breeds". Next step: match on an enum or question ID instead of strings.
- **Only 3 of 5 answers are used** in the recommendation. Next step: a weighted score per breed across all answers.
- **5 hard-coded breeds.** Next step: load breed data (size, energy, trainability, health) from a JSON file and rank breeds by score.
- A duplicate, unused question model (`QuestionData.swift`) is still in the repo.

## Run it

Requirements: macOS with Xcode 16 or later (iOS 18 simulator).

```bash
git clone https://github.com/setayeshkarbasi/PersonalChallenge.git
open "PersonalChallenge/personal challenge.xcodeproj"
```
Then press **Run** (⌘R) with an iPhone simulator selected.

---
Setayesh Karbasi · [GitHub](https://github.com/setayeshkarbasi)
