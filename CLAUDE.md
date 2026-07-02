# CLAUDE.md — Moon Rock Sorter

## Project Identity

**Project Name:** Moon Rock Sorter  
**Genre:** Kids educational sorting game  
**Platform:** Unity mobile game for iOS and Android  
**Target Age:** 4–7 years old  
**Core Mechanic:** Drag moon rocks into matching bins by color, shape, size, or object type.  
**Design Goal:** A calm, cheerful, educational game that feels like play, not school.

Moon Rock Sorter is a simple space-themed game where a child helps an astronaut and a friendly robot sort moon rocks, gems, crystals, and alien eggs. The game should be visually clear, positive, forgiving, and easy for young children to understand without reading.

---

## Core Design Pillars

### 1. Simple Touch-First Play
The player should immediately understand the interaction:

- Drag a rock.
- Drop it into the matching bin.
- Get a happy reaction.
- Continue until all rocks are sorted.

The game should be playable with one finger on a phone or tablet.

### 2. Educational Without Feeling Like School
The game teaches:

- Colors
- Shapes
- Sizes
- Matching
- Categorization
- Same vs. different
- Basic visual logic

Avoid quizzes, worksheets, scoring pressure, harsh failure, or text-heavy instruction.

### 3. Positive Feedback Only
Incorrect answers should never punish the child. Wrong rocks should gently bounce back with kind robot feedback.

Do not use:

- Harsh buzzers
- Red X marks as the main feedback
- Failure screens
- Timers in early levels
- Negative scoring

Use:

- Soft bounce-back animation
- Friendly robot hint
- Gentle sound
- Visual highlighting

### 4. Short Sessions
Each level should be playable in 1–3 minutes. A child should feel successful quickly.

### 5. Expandable, Data-Driven Progression
The project should be designed so new planets, rock types, sorting rules, and collection items can be added without rewriting core gameplay.

---

## Target Player Experience

The ideal first-time player experience:

1. The child sees a blue rock wiggle.
2. The blue bin glows.
3. The child drags the rock into the blue bin.
4. The robot chirps happily.
5. The astronaut celebrates.
6. Another rock appears.
7. The child repeats the action and completes the level.

The child should not need to read instructions to understand the first level.

---

## Recommended Unity Version and Setup

Use Unity 6 or current LTS if Unity 6 is unavailable.

Recommended project setup:

- 2D project or 2D-in-3D URP setup
- Portrait orientation preferred for mobile
- Touch-first input
- TextMeshPro for all text
- Sprite-based UI and objects
- Simple animation using Animator, DOTween if available, or lightweight scripted tweens

Do not introduce complex 3D systems unless explicitly requested.

---

## Scene Structure

Use a simple scene structure:

```text
Assets/
  Scenes/
    Boot.unity
    MainMenu.unity
    PlanetMap.unity
    Gameplay.unity
    CollectionBook.unity
```

For early phases, it is acceptable to keep everything in `Gameplay.unity` until the core loop is verified.

---

## Folder Structure

Create and maintain a clean folder structure:

```text
Assets/
  Art/
    Characters/
    Rocks/
    Bins/
    Backgrounds/
    UI/
  Audio/
    Music/
    SFX/
  Prefabs/
    Characters/
    Rocks/
    Bins/
    UI/
  Scenes/
  Scripts/
    Core/
    Data/
    Gameplay/
    UI/
    Audio/
    Save/
    Utilities/
  ScriptableObjects/
    Levels/
    Rocks/
    Bins/
    Planets/
    Rewards/
  Resources/
  Settings/
```

Keep scripts organized by responsibility. Avoid dumping all scripts into one folder.

---

## Coding Standards

Use clear, simple, maintainable C#.

### General Rules

- Use PascalCase for public classes, methods, and properties.
- Use camelCase for private fields and local variables.
- Use `[SerializeField] private` fields instead of public fields when exposing values in the Inspector.
- Keep MonoBehaviours focused and small.
- Prefer events for communication between systems where appropriate.
- Avoid hardcoding level data directly into gameplay scripts.
- Avoid large god classes.
- Avoid unnecessary inheritance trees.
- Avoid overengineering.

### Required Style

Good:

```csharp
[SerializeField] private RockData rockData;
[SerializeField] private Transform returnPoint;
```

Avoid:

```csharp
public RockData rockData;
public Transform returnPoint;
```

### Null Safety

- Validate required serialized references in `Awake` or `OnValidate` where useful.
- Log clear warnings if setup is missing.
- Do not allow silent null reference failures.

### Mobile Performance

- Avoid frequent allocations during dragging.
- Avoid expensive `FindObjectOfType` calls in update loops.
- Avoid physics-heavy solutions unless necessary.
- Cache references.
- Keep UI and sprite counts reasonable.

---

## Core Gameplay Systems

### 1. GameManager
Responsible for high-level game state.

Suggested responsibilities:

- Current game mode
- Starting levels
- Handling level completion
- Coordinating transitions

Do not place drag logic, bin logic, or save logic directly inside GameManager.

---

### 2. LevelManager
Responsible for loading and running levels.

Suggested responsibilities:

- Load `LevelData`
- Spawn rocks
- Spawn or configure bins
- Track sorted rock count
- Determine when level is complete
- Notify reward/progression systems

---

### 3. RockDragController
Responsible for player interaction with rocks.

Expected behavior:

- Tap or touch rock
- Rock scales slightly up
- Rock follows finger
- Rock stays visually above finger
- Rock can be released over a bin
- If correct, rock is accepted
- If incorrect, rock returns to start position

Important:

- Dragging should feel smooth.
- Touch targets should be generous.
- Rock should not be hidden completely under the finger.

---

### 4. SortableRock
Represents an individual rock or object.

Each rock should reference `RockData`.

Suggested properties from data:

- Rock ID
- Color type
- Shape type
- Size type
- Object type
- Sprite
- Collection item ID
- Audio variant

---

### 5. SortingBin
Represents a bin that accepts certain rocks.

Suggested responsibilities:

- Know what sorting category it represents
- Know what value it accepts
- Highlight when a rock is dragged nearby
- Accept correct rocks
- Reject incorrect rocks
- Play bin animation on correct match

---

### 6. SortingRuleSystem
Responsible for determining whether a rock belongs in a bin.

This should be flexible enough to support:

- Color sorting
- Shape sorting
- Size sorting
- Object type sorting
- Combination sorting later

Example categories:

```csharp
public enum SortingCategory
{
    Color,
    Shape,
    Size,
    ObjectType,
    ColorAndShape
}
```

Example color values:

```csharp
public enum RockColor
{
    None,
    Blue,
    Red,
    Yellow,
    Green,
    Purple,
    Orange
}
```

Example shape values:

```csharp
public enum RockShape
{
    None,
    Circle,
    Star,
    Triangle,
    Square,
    Diamond
}
```

Example size values:

```csharp
public enum RockSize
{
    None,
    Small,
    Medium,
    Large
}
```

Example object types:

```csharp
public enum RockObjectType
{
    Rock,
    Gem,
    Crystal,
    AlienEgg,
    MeteorChunk,
    FossilRock
}
```

---

## Data-Driven Design

Use ScriptableObjects for level, rock, bin, planet, and reward data.

### RockData
Suggested file:

```text
Assets/Scripts/Data/RockData.cs
```

Suggested fields:

- string rockId
- string displayName
- RockColor color
- RockShape shape
- RockSize size
- RockObjectType objectType
- Sprite gameplaySprite
- Sprite collectionSprite
- AudioClip pickupSound
- AudioClip correctSound

Rock IDs should be stable and lowercase:

```text
rock_blue_circle_small
rock_red_star_medium
crystal_purple_large
alien_egg_spotted_small
```

---

### BinData
Suggested fields:

- string binId
- SortingCategory sortingCategory
- RockColor acceptedColor
- RockShape acceptedShape
- RockSize acceptedSize
- RockObjectType acceptedObjectType
- Sprite icon
- Color binColor

---

### LevelData
Suggested fields:

- string levelId
- string planetId
- SortingCategory sortingCategory
- List<RockData> rocks
- List<BinData> bins
- string rewardId
- int difficulty
- bool isTutorialLevel

Level IDs should be stable:

```text
moon_001_color_blue_red
moon_002_color_yellow_blue
moon_003_shape_circle_star
mars_001_shape_triangle_star
crystal_001_type_gem_crystal
```

---

### PlanetData
Suggested fields:

- string planetId
- string displayName
- Sprite planetIcon
- Sprite background
- List<LevelData> levels
- bool startsUnlocked

Planet IDs:

```text
moon
mars
crystal_planet
egg_planet
rainbow_planet
```

---

### RewardData
Suggested fields:

- string rewardId
- string displayName
- Sprite rewardSprite
- RewardType rewardType
- string collectionCategory

Possible reward types:

```csharp
public enum RewardType
{
    RockDiscovery,
    PlanetSticker,
    RobotSticker,
    AstronautSticker,
    SpecialItem
}
```

---

## Drag-and-Drop Rules

### Correct Drop
When a rock is dropped on the correct bin:

1. Disable further dragging for that rock.
2. Move rock into bin or play drop animation.
3. Play correct sound.
4. Trigger sparkle or pop effect.
5. Robot reacts happily.
6. LevelManager increments sorted count.
7. If all rocks are sorted, complete the level.

### Incorrect Drop
When a rock is dropped on the wrong bin:

1. Rock gently bounces back to its original position.
2. Play soft incorrect sound.
3. Robot gives a kind hint.
4. Bin may wiggle gently.
5. No points are lost.

### Drop Outside Bin
If released outside a valid bin:

- Return rock to starting position.
- No penalty.
- Optional soft drop sound.

---

## Feedback Requirements

### Correct Feedback
Use at least two forms of feedback:

- Visual: sparkle, pop, bin glow, robot animation
- Audio: happy chime or robot beep

### Incorrect Feedback
Use gentle feedback:

- Visual: soft wiggle or bounce
- Audio: soft boop
- Robot: encouraging hint

Avoid anything that feels like failure.

### Level Complete Feedback
On completion:

- Robot dances
- Astronaut celebrates
- Stars/confetti/sparkles appear
- Reward item is shown
- Continue button appears

---

## Tutorial Requirements

The first level should teach through animation, not text.

Recommended tutorial:

1. One blue rock appears.
2. Blue bin glows.
3. Robot points to the blue bin.
4. Rock wiggles.
5. Player drags rock to bin.
6. Correct feedback plays.
7. Repeat with red rock.
8. End level.

Keep tutorial skippable from a parent/debug menu, but not necessary in child-facing UI for MVP.

---

## UI Requirements

### Child-Facing UI

- Large buttons
- Minimal text
- High-contrast icons
- Friendly rounded shapes
- No small close buttons
- No external links
- No ads
- No account prompts

### Gameplay UI

Required:

- Progress indicator, such as `0/6`
- Pause/settings button
- Large bins
- Clear icons on bins

Optional:

- Star meter
- Hint button
- Planet name

### Settings UI

Include eventually:

- Music on/off
- Sound effects on/off
- Voice on/off
- Tap-to-select mode
- Reset progress behind parent gate

---

## Accessibility Requirements

Do not rely on color alone.

For color sorting, bins and rocks should eventually support:

- Color
- Icon
- Pattern
- Shape marker

Examples:

- Blue bin could have water-drop icon.
- Red bin could have heart or circle icon.
- Yellow bin could have sun icon.

Additional accessibility goals:

- Large touch targets
- No required reading
- Optional tap-to-select mode
- No fast reaction requirements in early levels
- Calm sounds
- No flashing effects

---

## Child Safety Requirements

This is a game for young children. Follow these rules strictly.

Do not include:

- Child-facing ads
- External links in child-facing screens
- Chat
- User-generated content
- Account creation
- Location tracking
- Behavioral ad tracking
- Loot boxes
- Daily pressure mechanics
- Dark patterns

Purchases, if added later, must be parent-gated.

Recommended monetization:

- Paid app
- Or free demo with parent-gated one-time full unlock

---

## Save System

Use simple local save data.

Save:

- Completed levels
- Stars per level
- Current planet
- Collection discoveries
- Settings
- Tutorial completion
- Total rocks sorted

Do not save personal data.

Suggested save format:

- JSON in persistent data path
- Stable version number
- Simple migration support if needed later

---

## Audio Guidelines

### Music

- Gentle
- Playful
- Space-themed
- Calm enough for repetition

### Sound Effects

Correct:

- Happy chime
- Sparkle
- Robot chirp

Incorrect:

- Soft boop
- Gentle bounce

Avoid:

- Harsh buzzers
- Startling sounds
- Loud failure tones

---

## Art Guidelines

### Overall Style

- Bright cartoon style
- Soft outlines
- Rounded shapes
- Friendly characters
- High contrast
- Minimal clutter

### Rocks

Each rock must be visually distinct.

Important:

- Clear silhouette
- Clear color
- Clear shape
- Readable at phone size

### Bins

Bins should be large and obvious.

Each bin should show:

- Icon
- Color or pattern
- Clear accepted category

### Characters

Astronaut:

- Cheerful
- Curious
- Supportive
- Simple animations

Robot:

- Friendly helper
- Happy beeps
- Encouraging gestures
- Celebration animation

---

## MVP Scope

Build the smallest playable version first.

### MVP Must Include

- One gameplay scene
- One moon background
- One astronaut placeholder
- One robot placeholder
- Drag-and-drop rocks
- Color sorting
- Shape sorting
- Size sorting if simple enough
- 2–3 bins per level
- 10 playable levels
- Correct feedback
- Incorrect feedback
- Level complete screen
- Basic local progress save

### MVP Should Not Include Yet

- Multiple planets
- Collection book
- In-app purchases
- Advanced mixed sorting
- Complex animations
- Voice acting
- Large content library
- Parent portal

Do not overbuild the MVP. Verify the core sorting loop first.

---

## Full Game Scope

After the MVP is stable, add:

- Planet map
- 5 planets
- 50–75 levels
- Collection book
- Gems
- Crystals
- Alien eggs
- Planet stickers
- Tap-to-select accessibility mode
- More animations
- Parent settings
- Premium unlock or paid app setup

---

## Suggested Development Phases

### Phase 1 — Core Sorting Prototype
Goal: Build the basic playable loop.

Include:

- Gameplay scene
- Draggable rocks
- Sorting bins
- Color sorting rule
- Correct drop behavior
- Incorrect bounce-back
- Simple progress count
- Level complete trigger

Do not include collection, planets, or advanced UI yet.

---

### Phase 2 — Feedback and Feel
Goal: Make sorting satisfying.

Include:

- Rock pickup animation
- Rock drop animation
- Correct sparkle
- Incorrect bounce
- Bin highlight
- Robot happy animation placeholder
- Astronaut celebration placeholder
- Basic SFX hooks

---

### Phase 3 — Data-Driven Levels
Goal: Move from hardcoded prototype to reusable level data.

Include:

- RockData ScriptableObject
- BinData ScriptableObject
- LevelData ScriptableObject
- LevelManager loads level definitions
- At least 10 levels

---

### Phase 4 — Shapes and Sizes
Goal: Add more educational variety.

Include:

- Shape sorting
- Size sorting
- Shape bin icons
- Size bin icons
- Tutorial hints for new rules

---

### Phase 5 — Save and Progression
Goal: Track player progress.

Include:

- Completed levels
- Stars or simple completion markers
- Basic local save
- Level select screen or simple next-level flow

---

### Phase 6 — Planet Map
Goal: Add progression structure.

Include:

- PlanetData
- Planet map screen
- Locked/unlocked planets
- Moon and Mars content

---

### Phase 7 — Collection Book
Goal: Add long-term motivation.

Include:

- Collection item data
- Discovered item tracking
- Silhouette/colored item states
- Rewards after levels

---

### Phase 8 — Special Items
Goal: Add variety.

Include:

- Gems
- Crystals
- Alien eggs
- Object type sorting
- New planet backgrounds

---

### Phase 9 — Accessibility and Parent Settings
Goal: Make the game safer and more inclusive.

Include:

- Tap-to-select mode
- Audio toggles
- Parent gate for external/purchase/reset actions
- Colorblind-friendly icons or patterns

---

### Phase 10 — Release Polish
Goal: Prepare for app store release.

Include:

- Final UI polish
- Final sounds
- Performance pass
- Device testing
- Privacy review
- App icons
- Screenshots
- Store description

---

## Testing Expectations

Every phase should be tested in the Unity Editor and on at least one physical mobile device when possible.

### Core Tests

- Rock can be dragged smoothly.
- Rock follows finger/mouse correctly.
- Correct bin accepts rock.
- Wrong bin rejects rock.
- Rock returns if dropped outside bin.
- Level completes after all rocks are sorted.
- No null reference errors.
- UI works at phone resolution.
- Touch targets are large enough.

### Child Usability Tests

When possible, observe whether a child can:

- Understand what to do without reading.
- Drag rocks successfully.
- Identify the correct bins.
- Recover from mistakes without frustration.

---

## Implementation Guardrails

### Do

- Keep the first version small.
- Use ScriptableObjects for data.
- Keep gameplay systems modular.
- Make all feedback gentle and positive.
- Prioritize readability over cleverness.
- Use placeholder art when needed.
- Keep everything mobile-friendly.

### Do Not

- Add ads.
- Add accounts.
- Add analytics that collect personal data.
- Add complicated economies.
- Add timers in early levels.
- Add punishment mechanics.
- Add unnecessary 3D systems.
- Build a huge planet map before the core sorting loop works.
- Hardcode all levels into scripts.

---

## Claude Code Behavior Expectations

When working on this project:

1. Make additive, focused changes.
2. Explain what files were created or modified.
3. Keep each phase small enough to test.
4. Avoid rewriting unrelated systems.
5. Preserve stable IDs once created.
6. Prefer simple Unity-native solutions.
7. Do not introduce packages unless requested.
8. Use placeholder sprites or simple generated shapes when art is missing.
9. Keep mobile usability in mind at all times.
10. End each phase with a clear test checklist.

---

## Definition of Done for Core Prototype

The core prototype is done when:

- A level loads.
- Rocks appear.
- Bins appear.
- The player can drag rocks.
- Correct rocks are accepted.
- Incorrect rocks bounce back.
- Progress updates.
- The level completes.
- The robot or placeholder reacts happily.
- No major errors appear in the console.

---

## Overall Vision Reminder

Moon Rock Sorter should feel like a cozy space adventure for young children.

The heart of the game is simple:

```text
Drag a rock.
Find its match.
Hear the robot cheer.
Discover something new.
```

Every feature should support that joyful loop.
