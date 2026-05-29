# evolvefit — a fitness tracker app (kotlin multiplatform)

this was my **final exam project in my 3rd year at university**. a gym + nutrition tracking app that runs on both android and ios from one codebase. i used it to get my hands on **kotlin multiplatform** and **compose multiplatform** — i'd done a bit of android before but never shared UI code across platforms, so this was the project i used to figure out how that actually works.

it tracks your workouts, logs meals and water, shows weekly progress, and suggests workout routines and meals based on your goals.

---

## what's inside

- **onboarding + auth** — multi-step signup flow
- **home dashboard** — weekly progress, today's calories/water, suggested workouts
- **nutrition** — log meals, track water, browse meal suggestions with full nutrition info
- **workouts** — workout plans, an exercise library with guides, progress tracking, a rest timer
- **profile** — settings, profile info, light + dark theme

## tech stack

- kotlin multiplatform (KMP) — shared logic for android + ios
- compose multiplatform — shared UI
- room — local database
- koin — dependency injection
- ktor — networking
- coil — image loading
- type-safe navigation

the project is split into `composeApp/` (the shared android/ui code) and `iosApp/` (the ios entry point).

---

## screenshots

home dashboard:

<img width="280" alt="home" src="https://github.com/user-attachments/assets/1405881a-5f36-4dcb-9f04-2ebc75f9ed4b" />

nutrition tracking + meal suggestions:

<img width="220" alt="nutrition" src="https://github.com/user-attachments/assets/4b1dfa38-0593-444d-8515-7cdd153a06f5" />
<img width="220" alt="add meal" src="https://github.com/user-attachments/assets/59ef9705-181e-4d17-ae85-425dd410163f" />
<img width="220" alt="suggested meals" src="https://github.com/user-attachments/assets/6f91196e-70db-4151-886d-f40c8ce81a7d" />

workouts (plans, exercise library, timer):

<img width="220" alt="workout plans" src="https://github.com/user-attachments/assets/18a2acf4-9858-4361-8511-493e33703247" />
<img width="220" alt="exercise list" src="https://github.com/user-attachments/assets/b6e6b621-55e2-45e2-b868-43e38abe110d" />
<img width="220" alt="timer" src="https://github.com/user-attachments/assets/597e3a1a-f190-46f7-883b-51dcd69e1ba6" />

light + dark theme:

<img width="220" alt="dark" src="https://github.com/user-attachments/assets/22e10a4c-5cb1-404a-9299-aed19e95fb88" />
<img width="220" alt="light" src="https://github.com/user-attachments/assets/860e23d5-e406-4f5c-a3fe-bb4ea001f650" />

---

## run it

you'll need android studio (with the kotlin multiplatform plugin) and JDK 17+.

```bash
git clone https://github.com/akmaltoyirov42-spec/evolvefit-android.git
# open the folder in android studio, let gradle sync
# add any required keys in local.properties
# pick the composeApp config and run on an emulator or device
```

for ios you need a mac with xcode and you open the `iosApp/` project there.

---

## what's next

- swap the workout/meal suggestions to actually use the user's goals + history instead of static lists — basically a small recommendation step
- add a real backend so progress syncs across devices instead of staying local in room
- write some tests for the nutrition/calorie logic, it's the part most likely to have bugs
- try running the ios build properly on a mac, so far i've mostly been on the android side

---

## notes

this is built on top of the open-source [Cairo-Squad/EvolveFit](https://github.com/Cairo-Squad/EvolveFit) project (MIT). i used it to learn kotlin multiplatform — credit for the original app and design goes to them. the screenshots above are from the original project.
