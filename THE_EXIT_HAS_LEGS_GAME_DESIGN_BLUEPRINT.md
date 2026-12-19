# THE EXIT HAS LEGS
## Complete Game Design Blueprint

**Project codename:** Runaway  
**Working commercial title:** The Exit Has Legs  
**Alternative commercial title:** Catch That Door!  
**Genre:** Comedic chase platformer / Character-driven rage game  
**Primary platform:** Poki  
**Secondary platform:** CrazyGames  
**Development model:** Solo developer assisted by AI coding agents  
**Presentation:** 2D illustrated platformer  
**Target audience:** Casual players, rage-game enthusiasts, younger audiences, streamers, speedrunners and competitive friends  
**Document status:** Creative direction and implementation-ready game design specification  
**Version:** 1.0

---

# 1. Executive Game Summary

> **You are playing a platformer. You reach the exit. The exit gets up and runs away.**

The Exit Has Legs is a comedic platformer in which the objective is not simply to reach the end of a level, but to catch an intelligent, cowardly, mischievous living door that desperately does not want to be caught.

The door runs, jumps, hides, panics, deceives, celebrates, makes mistakes and manipulates the environment to escape.

The player must learn to anticipate its behavior, exploit its weaknesses, manipulate its escape routes and eventually outsmart it.

The game begins as a straightforward chase.

It evolves into a battle of prediction.

It ends with a personal rivalry.

The central design innovation is that **the exit is simultaneously the objective, the opponent, the source of comedy and the primary gameplay system.**

Instead of constructing a platformer around hundreds of unrelated traps, the game constructs an entire experience around the increasingly sophisticated relationship between two characters.

## 1.1 Product specification

| Dimension | Design target |
|---|---|
| Core objective | Catch the living exit door |
| Primary gameplay | Movement, prediction, interception and environmental manipulation |
| Controls | Left, right, jump |
| Camera | Fixed-screen side view, with limited exceptions |
| First meaningful interaction | Within 5 seconds of gameplay |
| First surprise | Within 10 seconds |
| Typical early room | 10–25 seconds |
| Typical advanced room | 30–75 seconds |
| Retry delay | Approximately 200–400 ms |
| Initial release | 24 handcrafted rooms |
| Worlds | Four themed chapters |
| Intended first completion | Approximately 25–45 minutes for an average new player, subject to testing |
| Replay modes | Room mastery, speedrunning, chase challenges |
| Art style | Expressive geometric slapstick cartoon |
| Technical foundation | TypeScript with Phaser 3 |
| Physics | Custom deterministic platforming |
| Multiplayer | Excluded from initial release |
| Procedural generation | Excluded from campaign |
| Gameplay language dependency | Minimal |
| Primary emotional experience | Amusement → frustration → prediction → triumph |

All timing, difficulty and completion targets in this document are initial design hypotheses, not measured player behavior.

---

# 2. Final Premise and Player Fantasy

## 2.1 The premise

The player is a tiny, extremely determined character attempting to leave a mysterious building.

There is nothing obviously unusual about the building.

There are corridors, offices, decorative plants, elevators, waiting areas and emergency exits.

Except for one small problem.

**The exits are alive.**

And they hate being used.

Whenever the player approaches an exit, the door develops a personality and attempts to escape.

At first, the door simply moves away.

Eventually, it begins to:

- Anticipate approaches.
- Jump over the player.
- Hide amongst furniture.
- Pretend to be an ordinary door.
- Activate machinery.
- Throw obstacles into the player's path.
- Celebrate premature victories.
- Use other doors as accomplices.
- Accidentally sabotage its own escape.
- Challenge the player directly.

The game never needs to explain why the doors are alive.

Their existence is treated as completely normal.

That is part of the joke.

## 2.2 The player character

The protagonist is provisionally named **Pip**.

Pip is not a warrior, superhero, adventurer or professional athlete.

Pip is simply somebody who wants to leave.

### Personality

- Determined.
- Increasingly irritated.
- Physically expressive.
- Occasionally overconfident.
- Surprisingly athletic.
- Completely silent.

Pip's tiny body and oversized head make reactions readable even on mobile screens.

Pip should feel like a physical representation of the player's emotional state.

When the player misses the door by a few pixels, Pip desperately reaches toward it.

When a door escapes for the fifth time, Pip clenches both fists.

When the player stands still, Pip occasionally looks directly toward the camera as though asking:

*Are you seeing this?*

## 2.3 The antagonist

The antagonist is a living door named **Douglas**, although the game does not need to introduce him through text.

Douglas is a coward pretending to be a genius.

He has:

- Two thin legs.
- Enormous shoes.
- Two highly expressive eyes.
- Flexible eyebrows.
- A brass handle that doubles as a visual expression device.
- A rectangular body that bends slightly through squash-and-stretch animation.

His personality should combine:

- Childish mischief.
- Excessive confidence.
- Cowardice.
- Competitive pride.
- Physical incompetence.
- Occasional unexpected intelligence.

Douglas is not evil.

He is simply committed to preventing the player from using him.

## 2.4 Emotional fantasy

The game should create the following progression:

| Stage | Player emotion | Internal reaction |
|---|---|---|
| Discovery | Curiosity | "Wait, did that door move?" |
| Surprise | Amusement | "THE DOOR HAS LEGS?" |
| Pursuit | Determination | "Come here!" |
| Deception | Frustration | "I knew it would do that!" |
| Learning | Competence | "It jumps when I get close." |
| Manipulation | Cleverness | "What happens if I approach from the other side?" |
| Mastery | Confidence | "I can predict where it will land." |
| Reversal | Mischief | "Now you're trapped." |
| Capture | Triumph | "FINALLY!" |

The strongest emotional objective is not anger.

It is **personal, playful determination**.

---

# 3. Unique Selling Proposition

## The exit is the boss fight

Most platformers use an exit as a passive completion condition.

The Exit Has Legs transforms that passive completion condition into the central source of gameplay.

The entire game can be explained through one animated image:

```text
                       !!
                     ┌─────┐
                     │ o o │
         !!!         │    ●│
        (•̀_•́)      └─────┘
         /|\          /   \
         / \         👟   👟

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

The player wants the door.

The door wants absolutely nothing to do with the player.

This gives the game five valuable properties.

### 1. An immediately understandable conflict

No complicated narrative or tutorial is required.

### 2. A recognizable mascot

The running door can become the game's icon, thumbnail, promotional image and recurring antagonist.

### 3. A natural learning system

Players learn the personality and behavior of an opponent rather than memorizing disconnected traps.

### 4. A natural source of comedy

The central gameplay interaction creates the joke.

### 5. A scalable design foundation

A small set of movement behaviors and environmental systems can generate dozens of distinct encounters.

## The central marketing sentence

> **A platformer where the finish line is terrified of you.**

---

# 4. Creative Evolution From the Selected Concept

Before committing to the final design, the original concept should be challenged.

The original idea is strong as a hook, but a hook alone is not enough to sustain a complete game.

## 4.1 The original weaknesses

If implemented literally, the original game might be:

1. The player runs toward a door.
2. The door moves away.
3. The player runs toward it again.
4. The door moves away again.
5. Eventually, the player catches it.

This becomes repetitive extremely quickly.

The initial joke might sustain thirty seconds.

The game needs a mechanic that sustains thirty minutes.

Three creative directions were considered.

---

## Evolution A — The Runaway Platformer

### Concept

The game is fundamentally a traditional platformer, except that the exit escapes whenever approached.

Each room introduces a different trick.

Examples:

- The door grows legs.
- The door moves to the ceiling.
- The door hides.
- The door becomes miniature.
- The door acquires a jetpack.
- The door teleports.

### Strengths

- Strong immediate comedy.
- Easy to communicate.
- Technically straightforward.
- Excellent short-form content potential.

### Weaknesses

- Content-intensive.
- Risks becoming a collection of unrelated jokes.
- Weak long-term mastery.
- Players may solve rooms through trial and error rather than skill.
- Limited replayability once surprises are known.

**Assessment:** Excellent opening structure, insufficient foundation for the entire game.

---

## Evolution B — The Intelligent Chase

### Concept

The door becomes a real movement opponent.

It observes the player, selects escape routes, prepares actions and attempts to avoid interception.

The player learns its behavior and manipulates it.

For example:

- Approaching from the left makes it flee right.
- Cornering it encourages it to jump over the player.
- Its eyes reveal where it intends to move.
- Its legs bend before it jumps.
- Once it commits to an escape, it cannot change its mind immediately.
- It becomes vulnerable after certain maneuvers.

### Strengths

- Develops actual mastery.
- Creates an understandable rivalry.
- Supports repeated attempts.
- Allows multiple solutions.
- Produces player-generated comedy.
- Creates meaningful movement decisions.

### Weaknesses

- Requires careful behavior design.
- Can become frustrating if the door feels too intelligent.
- Needs predictable movement rules.
- Poor navigation implementation could damage the entire experience.

**Assessment:** Strongest core gameplay foundation.

---

## Evolution C — The Door Hunter

### Concept

The player must manipulate a room to trap the door.

The game becomes a combination of platforming and hunting.

Players can:

- Block escape routes.
- Activate barriers.
- Launch themselves with springs.
- Force the door into enclosed spaces.
- Trick the door into activating its own traps.

### Strengths

- Considerable puzzle depth.
- Excellent opportunities for surprising interactions.
- Makes environments meaningful.
- Encourages creative solutions.

### Weaknesses

- Risks becoming slower and more analytical.
- Can overwhelm casual players.
- Requires more complex level design.
- May dilute the simplicity of the original chase.

**Assessment:** Excellent supporting layer, not the best standalone foundation.

---

## 4.2 Comparative evaluation

| Dimension | Runaway Platformer | Intelligent Chase | Door Hunter |
|---|---:|---:|---:|
| Immediate comprehension | 10 | 10 | 8 |
| Original identity | 8 | 9 | 9 |
| Mastery potential | 5 | 10 | 9 |
| Comedy potential | 10 | 10 | 9 |
| Replayability | 5 | 9 | 8 |
| Solo feasibility | 10 | 8 | 7 |
| Mobile suitability | 10 | 9 | 9 |
| Content scalability | 6 | 9 | 8 |

## 4.3 Final creative decision

The approved direction combines all three, but with a clear hierarchy.

```text
                 THE EXIT HAS LEGS
                         │
         ┌───────────────┼───────────────┐
         │               │               │
   INTELLIGENT       ENVIRONMENTAL     AUTHORED
      CHASE            HUNTING         SURPRISES
         │               │               │
        60%             25%             15%
```

These percentages express creative emphasis, not a required distribution of gameplay time.

**The player should primarily win by understanding and outsmarting the door.**

Environmental interaction and authored surprises support that relationship.

---

# 5. Closest Comparable Games and Differentiation

The following comparisons are design references, not claims of identical gameplay or verified market equivalence.

| Reference | Relevant design principle | Our differentiation |
|---|---|---|
| Level Devil | Environmental expectation-breaking | The deception comes primarily from a recurring opponent |
| Trees Hate You | Hostile world personality | A single expressive antagonist anchors the experience |
| Trap Adventure 2 | Memorable surprise failures | Surprises expose consistent, reusable rules |
| QWOP | Interaction creates the challenge | Familiar controls, unusual pursuit decisions |
| Getting Over It | Mastery through a focused system | Short encounters with little accumulated progress loss |
| Jump King | Commitment and anticipation | Both characters commit to readable movement |
| The Impossible Quiz | Challenging assumptions | Solutions are primarily physical rather than textual |
| Trollface Quest | Comedic unconventional solutions | Real-time platforming remains central |
| Untitled Goose Game | Mischievous character-driven interactions | The mischievous character is the player's opponent |
| Tag-style playground games | Prediction and interception | Authored rooms turn pursuit into movement puzzles |

The distinctive opportunity lies at the intersection of:

**Platforming + tag + physical comedy + behavioral puzzles.**

---

# 6. Design Pillars

These pillars should govern every major implementation decision.

## Pillar 1 — The door is the game

Remove the door from a room.

If the room remains essentially the same gameplay experience, the design has probably drifted into generic platforming.

Obstacles should influence the relationship between the player and the door.

## Pillar 2 — Predict, don't merely pursue

Running directly toward the door must work initially.

Later, the player must learn to:

- Read.
- Anticipate.
- Intercept.
- Corner.
- Manipulate.
- Exploit.

The best captures should happen because the player predicted the door's next decision.

## Pillar 3 — Funny first, difficult second

A failed attempt should ideally produce at least one of:

- A funny visual outcome.
- New information.
- A spectacular near miss.
- An opportunity for immediate recovery.
- A clear skill improvement target.

Difficulty without one of these rewards should be questioned.

## Pillar 4 — The door cheats emotionally, not mechanically

Douglas should look like a shameless cheater.

Underneath the presentation, he must follow reliable rules.

He cannot secretly teleport whenever the player is about to win.

He cannot change a committed jump in midair merely because the player predicted it.

He cannot gain speed because the player is performing well.

His personality is unpredictable.

His underlying movement is learnable.

## Pillar 5 — The player is always close to revenge

Failure should not remove the player from the emotional interaction for long.

No unnecessary death menus.

No lengthy animation lockouts.

No forced cutscenes between attempts.

No advertisement after every failed jump.

## Pillar 6 — Three inputs, considerable depth

The entire campaign must remain playable with:

- Left.
- Right.
- Jump.

Additional complexity should come from situations, not additional buttons.

---

# 7. Core Gameplay Loop

## 7.1 Moment-to-moment loop

```text
         Observe the door
                 ↓
        Choose an approach
                 ↓
       Trigger its reaction
                 ↓
      Read its movement tell
                 ↓
    Predict its committed action
                 ↓
      Chase / Jump / Intercept
                 ↓
        ┌────────┴────────┐
        │                 │
      Catch             Miss
        │                 │
      Victory       Door relocates
                          │
                  Learn and adjust
                          │
                          └─────→ Repeat
```

## 7.2 Room-level loop

1. Enter a room.
2. Identify the door.
3. Understand the available routes.
4. Approach the door.
5. Discover its current behavior.
6. Attempt interception.
7. Adapt to its response.
8. Manipulate the environment if necessary.
9. Catch the door.
10. Experience a short comedic capture animation.
11. Continue to the next room.

## 7.3 Long-term loop

1. Meet a new door behavior.
2. Observe it in a safe situation.
3. Learn to counter it.
4. Encounter a variation.
5. Combine it with an existing mechanic.
6. Demonstrate mastery in a chapter finale.
7. Unlock the next chapter.

---

# 8. Detailed Mechanics and Rules

This is the central gameplay specification.

The numbers below are initial tuning values intended to provide another development agent with a coherent starting point. They must be validated through prototypes.

---

## 8.1 Measurement system

Use a consistent logical measurement system rather than tying gameplay directly to physical screen pixels.

### Reference room

- Logical width: 20 units.
- Logical height: 11.25 units.
- Reference rendering resolution: 1280 × 720.
- One logical unit: 64 reference pixels.
- Standard room aspect ratio: 16:9.
- Simulation target: Fixed 60 Hz.

Actual display resolution may differ.

All gameplay movement, gravity, platform positions and capture areas should be defined in logical units.

---

## 8.2 Core mechanic A — Responsive player movement

The player must feel excellent to control before the door becomes complicated.

### Initial movement specification

| Property | Initial value |
|---|---:|
| Player standing collision width | 0.68 units |
| Player collision height | 1.25 units |
| Maximum horizontal speed | 6.5 units/second |
| Time to reach maximum speed | 90–120 ms |
| Ground direction reversal | Approximately 90 ms |
| Air control | 85% of ground steering |
| Maximum jump height | 2.5 units |
| Time to jump apex | 0.42 seconds |
| Total full jump duration | Approximately 0.84 seconds |
| Maximum ideal horizontal jump distance | Approximately 5.46 units |
| Coyote time | 100 ms |
| Jump buffer | 120 ms |
| Minimum short-hop height | Approximately 0.9 units |

### Player interaction

- Press left or right to run.
- Press jump to jump.
- Release jump early for a shorter jump.
- Reverse direction in the air to adjust trajectory.

### Required behavior

- Movement must feel responsive.
- Jump height must be consistent.
- Landing should not introduce unnecessary delay.
- Player animation must never override movement responsiveness.
- Collision geometry should be slightly more forgiving than visible character extremities.

### Why it matters

The player will be failing because the door tricked them.

They must not feel as though the movement system tricked them.

### Implementation implications

Use a custom kinematic character controller, with predictable gravity and manually controlled acceleration.

Do not use uncontrolled rigid-body movement for Pip.

---

## 8.3 Core mechanic B — Automatic capture

The player catches Douglas automatically when sufficiently close.

There is no grab button.

### Exact starting rule

A catch succeeds when:

1. The player and the door are within the defined capture area.
2. Neither is separated by a solid obstacle.
3. The door is physically present in the playable space.
4. The player is not already in a confirmed death state.

Initial capture geometry:

- Horizontal center separation: At most 0.78 units.
- Vertical center separation: At most 0.95 units.

The capture check uses the combined interaction areas of the two characters, not visual pixel-perfect hand contact.

### Important rules

- The door can be caught while running.
- The door can be caught while jumping.
- The door can be caught while preparing an escape.
- The door can be caught while celebrating.
- The door can be caught before an expected scripted behavior occurs.

**If the player genuinely intercepts the door, the game must respect that success.**

### Feedback

When capture becomes valid:

- Pip reaches forward.
- Douglas's eyes expand.
- Movement stops for approximately 50 ms.
- The handle rotates violently.
- Douglas folds into a normal doorway.
- Pip confidently walks through.

The animation should last approximately 500–750 ms and become shorter or skippable during repeated mastery runs.

### Risk

Overly generous capture geometry could trivialize interceptions.

Overly narrow capture geometry will produce infuriating near misses.

A development overlay showing the true capture volume is required during testing.

---

# 9. The Signature Mechanic: Read, Commit, Catch

This is the most important design addition to the original concept.

Douglas does not simply flee continuously.

He makes decisions.

Every meaningful escape follows three stages.

```text
          READ                COMMIT                RECOVER

       Looks right           Runs right          Stops to breathe

        ┌─────┐              ┌─────┐              ┌─────┐
        │  👀 │              │ > < │              │ - - │
        │    ●│              │    ●│              │    ●│
        └─────┘              └─────┘              └─────┘
          / \                  /  \                  / \
```

## Stage 1 — Read

Douglas notices the player.

His eyes, legs, posture and sound effects indicate what he intends to do.

Examples:

- Looks right before running right.
- Looks upward before jumping.
- Bends his knees before vaulting.
- Shifts his weight before changing lanes.
- Grins before attempting a fake-out.

## Stage 2 — Commit

Douglas executes a selected maneuver.

Once committed:

- He cannot freely redirect himself.
- He cannot cancel because the player anticipated him.
- His trajectory follows authored rules.
- The player can intercept him.

## Stage 3 — Recover

Douglas needs a short period before performing another major escape.

During recovery, he might:

- Catch his breath.
- Reposition his shoes.
- Look over his shoulder.
- Celebrate.
- Attempt to recover his balance.
- Lie face-down after a bad landing.

This is a natural vulnerability window.

## Why it works

The player learns to read a character instead of memorizing a trigger.

Early players chase.

Experienced players predict.

Expert players manipulate the decision before it happens.

That progression is the core mastery curve of the game.

---

# 10. Door Behavior System

## 10.1 Intended intelligence

Douglas should appear intelligent without requiring genuinely advanced artificial intelligence.

He does not need:

- Machine learning.
- Generative behavior.
- Large-scale navigation.
- Runtime-generated obstacle courses.
- Unrestricted pathfinding.

He requires:

- Authored movement options.
- A small deterministic decision system.
- Strong character animation.
- Reliable behavioral tells.
- Carefully placed escape opportunities.

## 10.2 Door state model

```text
                       IDLE
                         │
               Player approaches
                         │
                       ALERT
                         │
                 Choose maneuver
                         │
                    ANTICIPATE
                         │
             ┌───────────┼───────────┐
             │           │           │
            BOLT       VAULT       SPECIAL
             │           │           │
             └───────────┼───────────┘
                         │
                      RECOVER
                         │
                 Return to observation
                         │
                       IDLE

           CAPTURE may interrupt any playable state.
```

Special situations may introduce hiding, celebrating or environmental interactions, but these must remain compatible with the same central state system.

---

## 10.3 Core door maneuver A — The Bolt

Douglas rapidly runs away from the player.

### Exact rule

When Pip enters the door's awareness range and an eligible horizontal escape route exists, Douglas may choose to sprint toward its destination.

| Property | Starting value |
|---|---:|
| Normal awareness range | 3.2 units |
| Anticipation | 180–250 ms |
| Standard sprint speed | 8.5 units/second |
| Typical sprint distance | 4–6 units |
| Normal recovery | 250–400 ms |
| Exhausted or corner recovery | 800–1,200 ms |

Douglas is faster than Pip while sprinting.

He cannot sprint indefinitely.

### Player counters

- Cut across his intended route.
- Use a shorter path.
- Force him toward a wall.
- Approach him from another direction.
- Catch him during recovery.
- Exploit environmental barriers.

### Feedback

- Eyes turn toward the destination.
- One shoe scrapes the ground.
- A small dust puff appears when he accelerates.
- Shoes squeak when he stops.

### Risk

If Douglas simply outruns Pip forever, the game becomes a repetitive chase.

Every room using The Bolt must provide a reachable interception, a vulnerable recovery or a finite escape route.

---

## 10.4 Core door maneuver B — The Vault

Douglas jumps over Pip when cornered or approached aggressively.

### Exact rule

The Vault is a committed jump that crosses the player's approach lane and lands at an authored point.

Initial values:

| Property | Starting value |
|---|---:|
| Anticipation | 220–300 ms |
| Jump height | 3.2 units above departure floor |
| Horizontal travel | 5–6 units |
| Airborne duration | Approximately 720 ms |
| Landing recovery | 350–550 ms |

The route is chosen during anticipation.

Once airborne, Douglas cannot move the landing destination to dodge the player.

### Intended interactions

If Pip continues running underneath Douglas, the door escapes behind him.

If Pip jumps early enough toward Douglas, the two may collide in the air.

If Pip stops and reverses, he can pursue the landing point.

### Counterplay

- Intercept during ascent.
- Meet the door near the apex.
- Predict where it lands.
- Bait the jump and reverse.
- Use an elevated platform to reach its flight path.

### Comedy

Douglas tucks his knees dramatically while vaulting.

If caught in the air, his eyes grow enormous before Pip pulls him back toward the ground.

---

## 10.5 Core door maneuver C — The Panic Stop

Douglas sometimes stops abruptly at the edge of danger.

### Exact rule

When a movement route terminates at a hazard or closed barrier, Douglas performs a short braking animation.

He cannot instantly reverse direction.

Initial braking and recovery duration:

- Early game: 900 ms.
- Midgame: 650 ms.
- Late game: 450–550 ms.

### Player interaction

Players can intentionally drive Douglas toward unsafe routes, then catch him while he desperately attempts to stop.

### Environmental combination

A player might close a barrier after Douglas has already committed to a sprint.

Douglas must honor the sprint, collide with the barrier and suffer a longer recovery.

This is one of the most important supporting interactions.

---

## 10.6 Advanced door maneuver — The Fake-Out

Douglas pretends to prepare one movement before revealing his true intention.

This mechanic must not invalidate the fundamental fairness rule.

### Exact rule

A fake-out consists of two clearly different stages:

1. A theatrical fake preparation.
2. A genuine, fully committed movement tell.

Example:

- Douglas looks dramatically to the right.
- He lifts one shoe.
- He grins.
- His eyes snap left.
- His real movement preparation begins.
- He runs left.

The final committed movement must still be readable.

### Fake-out identification

The false tell always includes a distinctive visual cue:

**Douglas briefly raises one eyebrow.**

The genuine tell never includes that eyebrow movement.

### Restrictions

- Never introduced during a difficult platforming sequence.
- Introduced in a hazard-free room.
- Not combined with randomized movement.
- Not permitted to occur repeatedly without a real maneuver.
- Used selectively in the final chapter.

### Why it works

The player initially believes the door has learned to lie.

Eventually, the player learns to recognize when Douglas is lying.

The joke evolves into mastery.

---

## 10.7 Door movement selection rules

Each room contains authored escape points and routes.

A door at a given location might have:

- A horizontal sprint route.
- A vault route.
- A route toward a spring.
- A retreat toward a barrier.
- A special environmental interaction.

Douglas evaluates only the routes available at his current location.

### Selection priorities

1. Exclude unavailable routes.
2. Exclude routes that were already physically blocked when the decision began.
3. Consider the player's approach direction.
4. Prefer routes leading away from the immediate approach.
5. Prefer a Vault when cornered, if available.
6. Apply the room's specific authored personality rule.
7. Resolve ties with a consistent authored priority.

Douglas does not simulate the player's future input.

He responds only to visible player state at the decision moment.

### Commitment rule

Once Douglas begins a genuine maneuver, his selected destination is locked.

If a barrier closes afterward, he must react physically to the obstacle.

He cannot recalculate and escape through a different route.

### Anti-stalemate rule

Every room must have a defined behavior for prolonged unsuccessful chase loops.

Examples:

- Douglas becomes overconfident after three clean escapes.
- Douglas pauses to celebrate.
- Douglas becomes progressively breathless.
- A route leads him toward a dead end.
- The environment creates an exploitable opportunity.

A designer may not depend on the player chasing an endlessly faster door.

---

# 11. Supporting and Advanced Mechanics

Only mechanics that strengthen the central chase should be included.

## 11.1 Supporting mechanic — Escape route barriers

### Rule

A floor-mounted pressure plate permanently raises or lowers a connected barrier for the remainder of the attempt.

Both Pip and Douglas can activate the plate by stepping on it.

### Visual language

- Large flat plate.
- Colored cable connecting it to the corresponding barrier.
- Barrier markings matching the plate's color and shape.
- Visible movement when activated.

### Gameplay applications

- Block Douglas's escape route.
- Open a shortcut for Pip.
- Activate a barrier while Douglas is already sprinting.
- Bait Douglas into activating a plate himself.
- Jump over a plate that should not be activated.

### Comedy application

Douglas sprints confidently toward safety.

Pip activates a floor plate.

A barrier rises.

Douglas runs directly into it and slowly slides down.

### Implementation implications

The barrier uses a small set of deterministic states:

- Inactive.
- Activating.
- Active.

The barrier must not materialize inside a character. If occupied, its physical blocking begins once the space is clear, with visible warning.

---

## 11.2 Supporting mechanic — Springs

### Rule

Springs launch either character along a clearly indicated trajectory.

Two spring types are sufficient:

- Vertical.
- Diagonal.

### Starting behavior

- Fixed launch vector.
- No uncontrolled bouncing.
- Approximately one second or less of airborne travel.
- Limited horizontal adjustment for Pip.
- Complete route commitment for Douglas.

### Player uses

- Launch toward Douglas.
- Intercept a Vault.
- Reach an elevated escape route.
- Predict Douglas's landing position.
- Force Douglas into an undesirable destination.

### Risks

Springs should never launch players toward hazards outside the visible screen.

---

## 11.3 Supporting mechanic — Conveyor belts

### Rule

A conveyor adds a fixed horizontal velocity to grounded characters.

Starting speed:

- Standard conveyor: 2.5 units/second.
- Advanced conveyor: 3.5 units/second.

### Player uses

- Gain enough speed to intercept Douglas.
- Move against an escaping door.
- Accelerate toward a jump.
- Force Douglas to struggle against movement.

### Comedy

Douglas runs dramatically while remaining almost stationary.

He looks down.

He realizes what is happening.

He begins running even harder.

### Implementation implication

The conveyor must use the same underlying movement rules for both characters.

---

## 11.4 Supporting mechanic — Crumbling platforms

### Rule

A platform begins breaking when either character steps on it.

It collapses after a visible 400–600 ms warning.

The platform remains absent for the remainder of the attempt unless the room explicitly shows a restoration mechanism.

### Player uses

- Remove an escape route.
- Force Douglas to jump.
- Cut off pursuit by mistake.
- Create a trap for Douglas.

### Anti-softlock requirement

Every room containing permanently collapsing terrain must retain either:

- A valid completion route.
- A quick automatic reset.
- An immediate, visible manual restart.

---

## 11.5 Advanced mechanic — Door exhaustion

This is an important personality system as well as an accessibility mechanism.

### Rule

Some encounters use a visible sequence of two or three major consecutive escapes.

After the final escape in that sequence, Douglas becomes briefly exhausted.

He leans forward, pants and cannot initiate another escape for a defined duration.

### Suggested durations

| Encounter type | Exhaustion duration |
|---|---:|
| Early training | 1.2 seconds |
| Standard | 0.8 seconds |
| Advanced | 0.6 seconds |

### Design purpose

- Prevent endless chasing.
- Reward persistence.
- Create beginner-friendly capture opportunities.
- Provide predictable timing for skilled players.
- Support visual comedy.

Expert players should often be able to capture Douglas before exhaustion occurs.

---

## 11.6 Advanced mechanic — The Decoys

### Rule

Several identical-looking doors appear in one room.

Only one is Douglas.

The real door retains a persistent physical clue.

Examples:

- Its shoes are visible underneath.
- Its eyes follow Pip.
- Its handle trembles.
- It occasionally tries to suppress a laugh.

Decoy doors are physical props, not extra autonomous opponents.

### Wrong selection

A false door may:

- Open onto a brick wall.
- Release a small harmless puff of air.
- Reveal Douglas hiding behind it.
- Cause Pip to stumble briefly.

Wrong selections should normally cost time rather than cause arbitrary death.

### Scope restriction

No more than four simultaneous door-shaped objects in a normal room.

---

## 11.7 Advanced mechanic — Environmental sabotage

Douglas can interact with existing level mechanisms.

Examples:

- Step on a pressure plate.
- Trigger a spring.
- Release a rolling office chair.
- Close a gate behind himself.
- Cause a platform to collapse.

These interactions must rely on visible mechanisms.

Douglas may not produce hazards from nowhere simply because the player is winning.

---

## 11.8 Optional mechanic — The revenge capture

If Douglas has escaped multiple times in one room, capturing him may trigger a more exaggerated victory animation.

Examples:

- Pip folds Douglas like a suitcase.
- Pip catches Douglas by one shoe.
- Douglas's legs continue running while held above the floor.
- Douglas tries to walk away while already open.
- Pip slowly turns the handle while maintaining eye contact.

This does not change gameplay or scoring.

It is a reward for persistence.

---

# 12. Mechanic Interaction Matrix

The following combinations should be explored before introducing additional systems.

| Mechanic A | Mechanic B | Emergent interaction |
|---|---|---|
| Bolt | Barrier | Douglas runs into a newly raised gate |
| Bolt | Conveyor | Douglas changes environmental speed |
| Bolt | Crumbling floor | Douglas destroys his own escape route |
| Vault | Spring | Pip intercepts Douglas in midair |
| Vault | Elevated platform | Pip attacks the predictable apex |
| Vault | Barrier | Douglas jumps over a blocked escape route |
| Panic Stop | Pressure plate | Douglas accidentally activates a mechanism |
| Exhaustion | Conveyor | A tired Douglas is carried toward Pip |
| Decoys | Player positioning | Douglas reveals himself by tracking Pip |
| Fake-Out | Crumbling floor | Douglas commits to a dangerous side |
| Spring | Pressure plate | Landing activates a distant barrier |
| Celebration | Conveyor | Douglas celebrates while being moved into danger |

The game should extract depth from these interactions before commissioning more mechanics.

---

# 13. Gameplay Examples

## Example A — The obvious chase

Pip approaches Douglas.

Douglas sprints five units away.

Pip continues running.

Douglas reaches a wall, panics and tries to brake.

Pip catches him during the braking animation.

**Lesson:** Douglas is fast, but cannot escape forever.

---

## Example B — The predicted jump

Douglas stands near a wall.

Pip approaches.

Douglas bends his knees.

Instead of continuing forward, Pip jumps.

Douglas attempts to vault overhead.

Pip catches him in midair.

The intended escape becomes the capture.

**Lesson:** Douglas's preparation reveals his next action.

---

## Example C — The manufactured accident

Douglas stands near a metal gate.

Pip approaches from the left.

Douglas commits to a sprint toward the gate.

Pip steps on a floor plate during the sprint.

The gate closes.

Douglas hits the gate, compresses into a rectangular accordion and slides down.

Pip catches him.

**Lesson:** The player can exploit commitment through environmental manipulation.

---

## Example D — The unnecessary celebration

Douglas successfully dodges Pip twice.

He reaches a conveyor belt and begins celebrating.

The conveyor slowly carries him backward.

Pip stops moving.

Douglas notices Pip getting closer.

He looks at the floor.

His celebration turns into panic.

Pip catches him without taking another step.

**Lesson:** The best strategy is not always to chase.

---

## Example E — The unexpected shortcut

The intended path requires crossing three platforms to reach Douglas.

A skilled player discovers that a spring can launch Pip directly into the door's escape trajectory.

They complete the room in four seconds rather than twenty.

**Design decision:** Allow the shortcut.

Unexpected skill-based solutions are desirable when they do not corrupt progression.

---

# 14. Opening and Onboarding

The opening is one of the most commercially important parts of the game.

The player must discover the premise before a conventional menu or tutorial can interrupt their curiosity.

## 14.1 First five seconds

The game begins with an ordinary room.

```text
┌──────────────────────────────────────────┐
│                                          │
│                   EXIT                   │
│                    ↓                     │
│                   ┌─────┐                │
│                   │     │                │
│     Pip           │    ●│                │
│      ●            │     │                │
│     /|\           └─────┘                │
│     / \                                  │
│━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━│
└──────────────────────────────────────────┘
```

Pip stands on the left.

A completely ordinary door stands several steps away.

There are no enemies.

There are no spikes.

There is no introductory monologue.

Minimal movement hints appear near Pip.

The player begins moving.

---

## 14.2 First fifteen seconds

As Pip approaches the door:

1. The door's handle trembles.
2. Two eyes open.
3. The eyes look at Pip.
4. Two tiny legs unfold beneath the frame.
5. Douglas takes three embarrassed steps backward.
6. He freezes and pretends nothing happened.

The first surprise happens.

If Pip approaches again, Douglas runs toward the right wall.

He brakes badly.

Pip catches him.

The room ends.

### The first joke must not kill the player

The player should receive amusement and an early victory before being asked to tolerate significant frustration.

---

## 14.3 First thirty seconds

Room 2 introduces the first meaningful escape.

Douglas stands closer to a wall.

Pip runs toward him.

Douglas bends his knees and jumps over Pip.

He lands behind the player.

Pip must turn around.

Douglas briefly laughs, then catches his breath.

The player can:

- Run back and catch him.
- Anticipate the jump on the next approach.
- Catch him during the jump.

There is no lethal hazard.

The first genuine challenge is learning how Douglas behaves.

---

## 14.4 First minute

Room 3 introduces a shallow gap with a visible hazard below.

Douglas waits on the far side.

When Pip approaches the gap, Douglas deliberately leans forward as if daring the player to jump.

Pip jumps.

Douglas prepares to flee.

If Pip jumps accurately and continues moving, capture is possible.

If Pip hesitates or misses the jump, Pip falls.

Douglas looks downward, pauses and produces a tiny celebratory dance.

Pip respawns immediately.

The game has now demonstrated:

- Movement.
- Jumping.
- A living exit.
- Pursuit.
- Counterplay.
- Comedy.
- Failure.
- Instant recovery.

Room 4 can then introduce interception more explicitly.

### Onboarding objective

After the first minute, the player should understand:

> This door reacts to me. I can learn what it will do. I need to be smarter than it.

---

# 15. Level and Content Structure

## 15.1 Content model

The campaign uses handcrafted rooms.

Procedural generation is rejected for the initial release because the game depends heavily on:

- Comedic timing.
- Precise movement geometry.
- Readable opponent behavior.
- Tested solutions.
- Carefully constructed surprises.

Each room should have a purpose beyond simply increasing difficulty.

## 15.2 Why 24 rooms?

The initial proposal suggested a much larger campaign.

That would be unnecessary before validating the central chase.

The revised campaign uses four chapters, each containing six rooms.

Each chapter generally includes:

1. Introduction of a behavior or system.
2. Variation.
3. Counterplay.
4. Combination.
5. Unexpected reversal.
6. Mastery encounter.

This provides meaningful structure while remaining feasible for one developer.

If testing reveals that certain rooms are repetitive, reduce the count rather than retain filler.

---

# 16. Complete Campaign

## Chapter 1 — JUST AN ORDINARY DOOR

**Theme:** Clean office corridors and cheerful exit signage.  
**Purpose:** Establish the central rivalry and fundamental movement rules.

| Room | Name | Primary gameplay | Intended lesson |
|---|---|---|---|
| 1 | Excuse Me? | First escape | The exit is alive |
| 2 | Behind You | First Vault | Turn and pursue |
| 3 | A Small Inconvenience | Jump across gap | Chase while platforming |
| 4 | I Saw That | Midair interception | Read movement preparation |
| 5 | Out of Breath | Consecutive escapes | Exploit recovery |
| 6 | Nowhere to Run | Bolt and Vault combination | Predict committed movement |

### Chapter finale

Douglas believes he has trapped Pip on the wrong side of a small gap.

He performs an unnecessarily elaborate victory dance.

Pip can interrupt the dance with a well-timed jump.

The door learns that the player is becoming dangerous.

---

## Chapter 2 — EMPLOYEES ONLY

**Theme:** Industrial maintenance areas, pressure plates and mechanical gates.  
**Purpose:** Teach the player to manipulate escape routes.

| Room | Name | Primary gameplay | Intended lesson |
|---|---|---|---|
| 7 | Push Here | First pressure plate | Environment controls routes |
| 8 | Mind the Gate | Gate interception | Commitments can be exploited |
| 9 | Going Somewhere? | Alternative approach routes | Position influences decisions |
| 10 | You Pressed It | Door-operated plate | Douglas follows the same rules |
| 11 | Wrong Button | Choosing when not to activate a plate | Restraint and jumping |
| 12 | Security Breach | Gates, elevation and pursuit | Engineer an interception |

### Chapter finale

Douglas attempts to close three security barriers between himself and Pip.

The player exploits the final mechanism to trap Douglas inside his own security checkpoint.

---

## Chapter 3 — EXPRESS DELIVERY

**Theme:** Conveyor belts, springs, transportation equipment and dispatch machinery.  
**Purpose:** Develop movement mastery and environmental comedy.

| Room | Name | Primary gameplay | Intended lesson |
|---|---|---|---|
| 13 | Special Delivery | First spring | Fixed launch trajectories |
| 14 | Air Traffic | Spring and Vault | Midair interception |
| 15 | Wrong Way | Conveyor movement | Environment affects both actors |
| 16 | Keep Celebrating | Conveyor and recovery | Sometimes waiting is optimal |
| 17 | Fragile | Crumbling platforms | Escape routes can disappear |
| 18 | Return to Sender | Springs, belts and collapsing terrain | Combine movement systems |

### Chapter finale

Douglas attempts to launch himself out of Pip's reach.

An environmental interaction redirects the chase until Douglas is transported directly toward the player.

A skilled player may catch him before the final sequence.

---

## Chapter 4 — THE DOOR KNOWS

**Theme:** The building becomes increasingly absurd, theatrical and hostile.  
**Purpose:** Test understanding of Douglas's behavior.

| Room | Name | Primary gameplay | Intended lesson |
|---|---|---|---|
| 19 | Definitely Not Me | Decoy doors | Observe personality clues |
| 20 | Trust Me | First Fake-Out | Identify false preparation |
| 21 | Read My Eyes | Fake-Out and genuine Vault | Distinguish intention from performance |
| 22 | Emergency Exit | Door-operated environmental sabotage | Predict environmental consequences |
| 23 | One Step Ahead | Multiple legitimate routes | Combine prediction and manipulation |
| 24 | The Last Door | Multi-phase final chase | Complete mastery of the rivalry |

---

# 17. Detailed Representative Level Designs

## Level 1 — Excuse Me?

### Difficulty

1/10.

### Objective

Catch the door for the first time.

### Layout

```text
0                  10                    20
│                   │                     │

      P                 D          E

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

- Pip starting position: x = 3.
- Douglas starting position: x = 11.
- First escape point: x = 14.
- Final escape point: x = 17.
- Continuous floor.
- No hazards.

### Sequence

1. Douglas initially appears completely ordinary.
2. At approximately 2.6 units of separation, Douglas reveals his legs.
3. Douglas retreats to the first escape point.
4. When approached again, Douglas runs to the final escape point.
5. Douglas attempts to brake near the wall.
6. He remains vulnerable until caught.

### Unexpected element

The first appearance of Douglas's legs.

### Success condition

Automatic capture.

### Failure condition

None.

The first room cannot kill or trap the player.

### Expected learning

The exit moves, but can be caught.

---

## Level 4 — I Saw That

### Difficulty

3/10.

### Objective

Learn to intercept Douglas's Vault.

### Layout

```text
                  Vault path
                 ↗────────↘
                /          \
                             
     P          L          D   │
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━│
```

- Pip starts at x = 4.
- Douglas starts at x = 15.
- Leftward landing point at x = 9.
- Right wall at x = 17.
- No hazards.

### Door behavior

When approached from the left:

1. Douglas looks upward.
2. Douglas bends his knees.
3. Douglas vaults toward x = 9.
4. Douglas recovers.
5. If approached again, Douglas can perform a mirrored vault.

After two consecutive successful escapes, Douglas becomes exhausted.

### Solutions

**Beginner:** Chase until Douglas becomes exhausted.

**Intermediate:** Stop and reverse toward the landing point.

**Advanced:** Jump into Douglas's flight path.

### Unexpected element

Douglas initially believes that jumping over Pip is an unbeatable tactic.

After being caught in midair, Douglas looks directly toward the camera in disbelief.

### Intended learning

The door is vulnerable during committed movement.

---

## Level 8 — Mind the Gate

### Difficulty

4/10.

### Objective

Trap Douglas using a pressure-operated barrier.

### Layout

```text
                             Gate
                              ↓
                              ·
                              ·
   P            D   [A]       ·      E
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
                     └────────┘
                     Connection
```

- Pip begins at x = 2.
- Douglas begins at x = 9.
- Plate at x = 10.5.
- Barrier at x = 14.
- Escape destination at x = 16.

The plate's activation behavior is specified for this encounter: it is activated by Pip, while its visible human-footprint marking distinguishes it from shared plates introduced later.

### Sequence

1. Pip approaches.
2. Douglas commits to a sprint toward x = 16.
3. Pip follows.
4. Pip steps on the pressure plate.
5. The gate rises before Douglas reaches it.
6. Douglas collides with the gate.
7. Douglas enters extended recovery.
8. Pip catches him.

### Important tuning requirement

The plate position, sprint anticipation, destination and gate activation speed must be tested together. The gate is allowed to rise after Douglas commits, but the intended beginner solution must not require a frame-perfect trigger.

### Alternative solution

A sufficiently early interception is accepted.

### Unexpected element

Douglas visibly stretches against the barrier before collapsing into a temporary rectangular accordion.

### Intended learning

You can manipulate the destination after Douglas commits.

---

## Level 10 — You Pressed It

### Difficulty

5/10.

### Objective

Make Douglas activate his own trap.

### Layout

```text
             Elevated shortcut
           ━━━━━━━━━━━━━━━━━

                              Gate
                                ↓
     P        D        [A]       ·         E
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Environment

- A shared pressure plate.
- A clearly connected gate.
- An elevated route that allows Pip to avoid the plate.
- A sprint route that crosses the plate.

### Sequence

1. Pip observes that the plate activates for either character.
2. Pip approaches Douglas from his left.
3. Douglas runs right.
4. Douglas steps directly on the plate.
5. His own escape route becomes blocked.
6. Pip catches him during recovery.

### Complication

If Pip approaches from the opposite direction, Douglas chooses a different route.

The player must influence where he wants to go.

### Unexpected element

Douglas looks down at the button he just pressed, slowly looks at the closed gate and then looks toward Pip.

### Intended learning

The environment is a shared system, not exclusively a player tool.

---

## Level 14 — Air Traffic

### Difficulty

6/10.

### Objective

Use a spring to intercept Douglas in the air.

### Layout

```text
                  X
           ↗             ↖
        ↗                   ↖

       S                     D
━━━━━━━┛                     ┗━━━━━━
              Safe lower route
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

- Pip approaches a diagonal spring on the left.
- Douglas waits on the upper-right platform.
- Douglas's Vault travels left.
- Pip's launch trajectory travels right.
- The trajectories overlap near the middle.

### Player interaction

1. Approach until Douglas begins the Vault preparation.
2. Move onto the spring.
3. Launch.
4. Adjust horizontal position in midair.
5. Capture Douglas during the crossing.

### Failure

Missing the interception causes Pip to land on a safe lower floor.

The player can climb back into position without an automatic death.

### Beginner solution

After several unsuccessful Vault cycles, Douglas lands on the lower route briefly while exhausted.

### Advanced solution

Capture him during the first airborne crossing.

### Memorable moment

Both characters fly through the air with arms and legs extended.

Douglas's expression changes from confidence to horror as he realizes the trajectories intersect.

---

## Level 16 — Keep Celebrating

### Difficulty

3/10 on understanding, 6/10 on first encounter.

### Objective

Discover that chasing can be unnecessary.

### Layout

```text
                                     D
               ← ← ← ← ← ← ← ← ← ←
      P     ═════════════════════════
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Scenario

Douglas stands near the far end of a conveyor belt moving left.

When Pip approaches, Douglas dodges successfully and begins a prolonged celebration on the belt.

### Interaction

If the player chases aggressively, Douglas becomes alarmed and escapes to an alternate platform.

If the player stays outside his alert range, Douglas continues celebrating.

The conveyor carries him toward the player.

At the end of the celebration, Douglas is temporarily unable to react.

### Successful completion

Pip catches Douglas while he is carried toward him.

A skillful alternative interception remains possible.

### Unexpected element

The correct response is to stop pursuing.

### Learning objective

Observe the opponent and environment before acting.

This room functions as a comedic breather between demanding movement encounters.

---

## Level 19 — Definitely Not Me

### Difficulty

5/10.

### Objective

Identify and catch the real Douglas.

### Layout

```text
       A         B         C         D
     ┌───┐     ┌───┐     ┌───┐     ┌───┐
     │   │     │   │     │   │     │   │
     │  ●│     │  ●│     │  ●│     │  ●│
     └───┘     └───┘     └───┘     └───┘

 P
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

One door is Douglas.

Three are stationary decoys.

### Persistent clue

Douglas's eyes follow Pip.

When Pip reverses direction, Douglas's pupils move immediately.

Additionally, a tiny portion of his shoes remains visible.

### Wrong interaction

Approaching a decoy causes it to open.

Possible reveals:

- A brick wall.
- A frightened janitor.
- A smaller decorative door.
- A photograph of Douglas laughing.

The decoy remains open afterward, reducing repeated punishment.

### Correct interaction

Douglas panics, reveals himself and initiates a normal escape maneuver.

### Intended learning

Douglas's character animation is mechanically meaningful.

---

## Level 23 — One Step Ahead

### Difficulty

8/10.

### Objective

Combine positioning, barriers and airborne interception.

### Layout

```text
                  Upper lane
          ━━━━━━━━D━━━━━━━
          ↑               ↓
       Spring          Escape route

       [A]             |Gate|
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
                 Lower lane
```

### Situation

Douglas has two primary escape routes:

- A sprint followed by a drop.
- A vault toward a raised platform.

Pip can approach from either side by using the spring and lower route.

A pressure plate controls the gate near the lower escape destination.

### Solutions

**Environmental solution**

Force the sprint, then close the gate after the commitment.

**Movement solution**

Approach from the opposite side, induce the Vault and intercept through the spring route.

**Expert solution**

Catch Douglas during the first genuine preparation tell.

### Complication

Douglas uses one Fake-Out before selecting his first maneuver.

### Design constraint

The Fake-Out always resolves before the genuine route locks.

Once the route flashes through Douglas's physical preparation, no retargeting is allowed.

### Expected learning

The player can manufacture the desired movement rather than passively react.

---

# 18. Final Encounter — The Last Door

The final chapter should end with an encounter that celebrates every major system without introducing a complicated new mechanic.

## 18.1 Presentation

Pip enters a large, unusually quiet lobby.

Douglas stands at the opposite end.

He is wearing:

- Oversized athletic shoes.
- A headband.
- Protective knee pads.
- An unnecessarily serious expression.

Behind him is an enormous decorative exit sign.

Douglas stretches his legs.

Pip rolls his shoulders.

A tiny bell rings.

The chase begins.

## 18.2 Structure

The finale contains three short connected rooms rather than a single prolonged boss fight.

### Phase 1 — The professional

**Focus:** Pure prediction.

Douglas combines:

- The Bolt.
- The Vault.
- One Fake-Out.
- Shortened recovery windows.

No complicated environment is present.

The player must demonstrate that they understand his movement.

Capturing him completes the checkpoint.

Douglas wriggles free during a brief transition and runs into the next area.

### Phase 2 — The mastermind

**Focus:** Environmental manipulation.

The player encounters:

- Two routes.
- A spring.
- A shared pressure plate.
- A moving conveyor.
- A security gate.

Douglas attempts to use the same equipment against Pip.

The player can choose between an interception solution or a gate-trap solution.

Capturing him completes the second checkpoint.

Douglas loses one oversized shoe and begins the final chase wearing mismatched footwear.

### Phase 3 — The coward

All the complicated environmental equipment disappears.

The player enters a room resembling the first room of the game.

A flat floor.

A wall.

Douglas.

Pip.

Douglas attempts every trick he has learned.

He:

1. Pretends to be an ordinary door.
2. Attempts a familiar Bolt.
3. Attempts a familiar Vault.
4. Tries a Fake-Out.
5. Becomes exhausted.
6. Tries to walk away very, very slowly while maintaining eye contact.

Every maneuver remains interruptible through legitimate capture.

The player is now better than Douglas.

The final encounter should make the player feel how much they have learned.

## 18.3 Ending

Pip catches Douglas.

For the first time, Douglas stops struggling.

Pip turns the handle.

The door opens.

Bright sunlight fills the screen.

Pip walks through.

Silence.

The camera remains on Douglas.

Douglas sighs with relief.

Then he looks offscreen.

A second tiny character enters the building.

Douglas's eyes widen.

His legs slowly unfold again.

Cut to title.

**THE EXIT HAS LEGS**

The ending establishes the possibility of more content without requiring a sequel or role-reversal system.

---

# 19. Difficulty and Progression

## 19.1 Difficulty philosophy

The game must escalate through understanding, not merely tighter timing.

There are five difficulty dimensions.

| Dimension | Meaning |
|---|---|
| Execution | How precisely the player must move |
| Prediction | How accurately the player must anticipate Douglas |
| Observation | How carefully the player must read clues |
| Manipulation | How effectively the player uses the environment |
| Pressure | How quickly the player must make decisions |

A room should generally emphasize one or two dimensions.

Not all five simultaneously.

## 19.2 Proposed campaign difficulty

```text
Difficulty
10 │
 9 │                                          ●
 8 │                               ●      ● ●
 7 │                     ●       ●   ●  ●
 6 │             ●     ●   ●   ●
 5 │         ●     ● ●       ●       ●
 4 │       ●   ●
 3 │     ●
 2 │   ●
 1 │ ●
   └────────────────────────────────────────────
     1     6      12      16     20        24

         Introduction → Mastery → Finale
```

This is an illustrative curve. Exact difficulty must be derived from playtests.

Important: easier comedic rooms appear after challenging rooms.

The campaign should breathe.

## 19.3 Difficulty escalation methods

### Preferred methods

- Introduce a new readable behavior.
- Add another legitimate escape route.
- Combine two familiar environmental systems.
- Require earlier prediction.
- Reduce excessive recovery windows.
- Require better positioning.
- Create multiple plausible solutions.
- Ask the player to recognize when not to act.

### Prohibited methods

- Arbitrarily accelerating Douglas beyond readable limits.
- Secretly altering gravity.
- Removing coyote time.
- Changing input rules without clear communication.
- Adding invisible collision.
- Ignoring valid captures.
- Spawning unavoidable hazards.
- Randomizing correct solutions.

---

# 20. Failure, Retry and Checkpoints

## 20.1 Types of failure

The game distinguishes between a missed capture and an actual death.

### Soft failure

Douglas escapes successfully.

The attempt continues.

Examples:

- Missing a jump interception.
- Choosing the wrong route.
- Approaching a decoy.
- Being tricked by a Fake-Out.

Soft failures should be the majority.

### Hard failure

Pip enters a lethal hazard or falls outside the playable room.

The room restarts.

Examples:

- Falling into a pit.
- Landing on a clearly marked hazard.
- Being crushed by an explicitly dangerous moving obstacle.

## 20.2 Failure sequence

| Time | Event |
|---|---|
| 0 ms | Valid death collision |
| 0–50 ms | Tiny impact pause |
| 50–180 ms | Quick expressive failure animation |
| 180–320 ms | Reset room state |
| 250–400 ms | Player regains control |

For normal gameplay, the exact sequence can overlap to achieve the fastest readable restart.

A manual restart should be even faster.

## 20.3 Failure comedy

Douglas reacts differently depending on the situation.

Examples:

- Looks into the pit.
- Gives Pip an unnecessarily small wave.
- Performs a tiny victory dance.
- Attempts to suppress a laugh.
- Pretends nothing happened.
- Looks disappointed by an exceptionally bad jump.
- Starts celebrating, then slips.

These reactions should occur during the player's reset rather than delaying it.

Repeated failures should reduce animation length and reaction frequency.

## 20.4 Progress protection

- Every room is a checkpoint.
- Completing a room permanently unlocks it.
- The final encounter has a checkpoint after each phase.
- Death never removes completed rooms.
- Reloading restores completed progress and the most recent available checkpoint where supported.
- Restarting a chapter is voluntary.

## 20.5 Stuck-player assistance

After repeated failures, the game may provide an optional context-specific hint.

Example:

- After several missed Vault interceptions, briefly emphasize Douglas's knee bend.
- After repeated gate failures, pulse the connecting cable.
- After repeated pursuit loops, emphasize the landing point through a subtle dust mark.

Hints should not automatically solve the encounter.

An optional assist setting may provide:

- Slightly longer door preparation.
- Longer exhaustion.
- Slightly larger capture tolerance.

Assisted and standard speed records must remain separate.

---

# 21. Replayability Design

The game should remain interesting after its surprises are known.

Its strongest repeatable value comes from movement mastery and discovering faster captures.

## 21.1 Room mastery

Each completed room records:

- Best completion time.
- Number of successful door escapes during the best clean run.
- Whether the room was completed without death.

The standard completion condition remains simply catching Douglas.

## 21.2 The First Catch achievement

A room receives a special visual stamp if the player catches Douglas before he completes a single escape maneuver.

Only rooms designed to support this challenge carry the stamp.

This creates a natural advanced objective:

> Can I catch him before he even gets away?

The stamp is not awarded simply for replaying a room. The player must demonstrate an improvement.

## 21.3 Speedrun mode

Unlocked after completing the campaign.

Features:

- Continuous room progression.
- Automatic timing.
- Shortened capture animations.
- Optional split display.
- Instant room restart.
- Local personal best.
- Standardized room configurations.

No randomized escape routes or assistance changes during competitive runs.

## 21.4 Door Rush

An optional post-launch mode using existing mechanics.

The player enters a sequence of small, proven chase configurations.

Every successful capture immediately begins another chase.

The goal is to catch as many doors as possible in 60 seconds.

This mode should only be built if the basic chase remains enjoyable without authored surprises.

## 21.5 Discoverable comedy

Some encounters contain optional interactions that are not required for completion.

Examples:

- Douglas imitates Pip's idle animation.
- A hidden shoe is left behind after an unusually fast interception.
- Two decoy doors argue silently through their handles.
- A sustained stare causes Douglas to become visibly uncomfortable.
- Douglas attempts to stay perfectly still while his legs slowly carry him away.

These reward experimentation without adding an artificial collectible economy.

---

# 22. World Personality and Humour

## 22.1 The world

The building should resemble an ordinary workplace managed by people who have accepted that doors are troublesome living creatures.

The environment contains subtle visual evidence of this.

Examples:

- A parking sign for doors.
- A shoe rack beside an exit.
- An emergency exit sign showing a running door instead of a running person.
- A wall chart measuring door height.
- A maintenance worker repairing a door's shoelaces.
- A motivational poster of a doorway completing a marathon.
- Door-shaped employee photographs.
- A corridor marked with miniature starting blocks.

These details should remain background entertainment, not visual noise.

## 22.2 Comedy categories

### Physical comedy

Douglas collides with things, slips, stretches, fails to brake and becomes trapped by his own decisions.

### Character comedy

Douglas is smug when winning and unbelievably cowardly when losing.

### Expectation comedy

The exit violates an assumption about how platformers work.

### Reversal comedy

A mechanism Douglas uses against Pip becomes the mechanism that captures him.

### Timing comedy

A brief silence before Douglas realizes what has happened can be funnier than a lengthy animated reaction.

### Player-generated comedy

Unexpected captures, missed jumps and environmental interactions generate unscripted moments.

## 22.3 The comedy rule

Whenever possible, the punchline should be playable.

Instead of showing an animation of Douglas running into a barrier, let the player cause it.

Instead of showing an animation of Douglas falling from a platform, let the player remove the route.

The best joke occurs when the player thinks:

> I made that happen.

---

# 23. Visual Art Direction

## 23.1 Approved visual identity

**Expressive geometric cartoon with a polished editorial-illustration aesthetic.**

The environment should look clean and orderly.

The characters should look flexible, expressive and slightly ridiculous.

The visual contrast is essential.

Straight architectural lines make the door's exaggerated movement funnier.

### Style characteristics

- Bold silhouettes.
- Rounded geometric shapes.
- Flat color regions.
- Restrained shading.
- Thick, consistent character outlines.
- Minimal texture.
- Exaggerated footwear.
- Expressive squash and stretch.
- Strong separation between playable objects and scenery.

Avoid excessive pixel art nostalgia, elaborate gradients, pseudo-realistic rendering and generic glossy mobile-game assets.

---

## 23.2 Colour palette

### Main identity

| Use | Colour | Hex |
|---|---|---|
| Main ink | Deep navy | `#20263A` |
| Pip body | Warm yellow | `#FFD447` |
| Pip highlight | Pale cream | `#FFF2B7` |
| Douglas body | Coral red | `#F3544A` |
| Douglas shadow | Deep vermilion | `#BE3535` |
| Door handle | Brass yellow | `#F7B83F` |
| Background | Warm off-white | `#F4F0E7` |
| Secondary architecture | Muted blue-gray | `#BFCBD0` |
| Interactive objects | Bright cyan | `#22C6C8` |
| Hazard accent | Hot orange | `#FC732D` |
| Success | Mint green | `#50CA89` |

### Visual hierarchy

1. Douglas's coral-red body.
2. Pip's yellow body.
3. Active threats and interactive mechanisms.
4. Playable environment.
5. Decorative background.

Douglas must remain the most visually recognizable object in almost every room.

---

## 23.3 Pip character specification

### Proportions

- Oversized rounded head.
- Small torso.
- Flexible thin limbs.
- Large black shoes.
- Circular hands.
- Expressive eyebrows.

### Approximate visible dimensions

- Height: 1.4–1.6 logical units.
- Head: Approximately half the visible height.
- Body width: Approximately 0.8 logical units.
- Animation extremities may extend beyond physical collision geometry.

### Required animations

| Animation | Purpose |
|---|---|
| Idle | Character personality |
| Look left/right | Awareness |
| Run | Basic movement |
| Hard reversal | Responsive movement |
| Jump anticipation | Visual feedback without input delay |
| Ascend | Jump clarity |
| Fall | Trajectory readability |
| Land | Weight |
| Reach | Near-capture tension |
| Grab | Successful capture |
| Frustrated idle | Emotional connection |
| Failure | Slapstick |
| Victory | Payoff |

The protagonist should be identifiable even at small thumbnail sizes.

---

## 23.4 Douglas character specification

### Proportions

- Tall rectangular body.
- Slightly rounded upper corners.
- Heavy dark outline.
- Brass circular handle.
- Flexible black legs.
- Oversized shoes.
- Expressive oval eyes.

### Approximate visible dimensions

- Resting height: 2.1–2.4 logical units.
- Body width: 1.1–1.3 logical units.
- Legs unfold approximately 0.45–0.65 units beneath the door body.

### Required expressions

| Expression | Trigger |
|---|---|
| Ordinary | Initial disguise |
| Suspicious | Player approaching |
| Alarmed | Alert range entered |
| Smug | Successful escape |
| Concentrated | Genuine maneuver preparation |
| Dishonest | Fake-Out |
| Terrified | Imminent capture |
| Exhausted | Recovery |
| Confused | Unexpected environmental outcome |
| Defeated | Capture |

### Required animations

- Legs emerging.
- Foot shuffle.
- Sprint.
- Braking.
- Vault preparation.
- Vault.
- Landing.
- Exhaustion.
- Eye tracking.
- Fake-Out.
- Celebration.
- Collision compression.
- Looking down.
- Panic.
- Defeat.
- Ordinary-door restoration.

Douglas requires more animation investment than any other asset in the game.

---

## 23.5 Chapter environmental design

| Chapter | Visual theme | Distinguishing scenery |
|---|---|---|
| 1 | Cheerful office | Plants, windows, posters, painted walls |
| 2 | Maintenance department | Cables, safety stripes, metal barriers |
| 3 | Dispatch department | Conveyor rollers, springs, directional arrows |
| 4 | Executive absurdity | Oversized signage, dramatic lighting, door portraits |

The geometry remains visually consistent across chapters.

The player should not need to relearn what a solid platform looks like.

---

## 23.6 Camera

### Standard approach

Fixed camera for the overwhelming majority of rooms.

Advantages:

- Players see the complete chase space.
- Mobile movement is easier to understand.
- Hazards remain visible.
- Door prediction is more reliable.
- Implementation complexity decreases.

### Camera effects

- Subtle impact shake.
- Small capture emphasis.
- Limited transition movement.
- Optional short zoom for major comedic moments.

Never move the camera unpredictably during precision jumping.

A reduced-motion setting disables camera shake and decorative zoom.

---

## 23.7 Hazard and interaction communication

Hazards must be distinguishable through shape as well as color.

Examples:

- Spikes use triangular silhouettes.
- Dangerous pits have broken floor edges and warning indicators.
- Springs show arrow direction.
- Plates have raised rims and physical connector cables.
- Active conveyors show animated directional movement.
- Crumbling platforms have visible cracks.
- Shared pressure plates display both a shoe and a door-foot pictogram.

The player must understand the difference between deceptive character behavior and reliable environmental communication.

---

## 23.8 Typography and interface

Use a rounded, bold, highly legible sans-serif typeface with licensed distribution rights.

Suggested direction:

- Rounded uppercase display typography.
- Slightly irregular title lettering.
- Dark outlines.
- Bright flat fills.
- Minimal text.
- Large tap targets.

The title treatment should visually incorporate the running door.

Avoid ornate typography during gameplay.

---

# 24. Audio Direction and Game Feel

## 24.1 Music

The music should resemble an escalating animated chase.

### Instrumentation

- Pizzicato strings.
- Muted brass.
- Bass clarinet.
- Marimba.
- Woodblocks.
- Light percussion.
- Upright bass.

### Musical character

- Playful.
- Slightly mischievous.
- Rhythmic.
- Not excessively frantic.
- Easy to tolerate during repeated attempts.

### Chapter progression

| Chapter | Musical direction |
|---|---|
| 1 | Curious, restrained, playful |
| 2 | Mechanical rhythm and percussion |
| 3 | Fast-moving chase music |
| 4 | Dramatic mock-serious orchestration |

Do not restart the entire music track every time the player dies.

Frequent restarts would become irritating.

---

## 24.2 Douglas's sound identity

Douglas should be recognizable through sound alone.

| Event | Sound direction |
|---|---|
| Eyes opening | Tiny double pop |
| Legs emerging | Elastic boing |
| First step | Rubber shoe squeak |
| Sprint | Rapid exaggerated footsteps |
| Vault preparation | Brief spring compression |
| Vault | Rising whistle |
| Panic braking | Rubber skid |
| Wall collision | Hollow wooden bonk |
| Exhaustion | Wheezy hollow breathing |
| Fake-Out | Tiny mischievous trill |
| Celebration | Short kazoo flourish |
| Capture | Handle click and wooden clunk |

Douglas's sounds must remain intelligible without becoming exhausting.

Use several variations for repeated sound categories.

---

## 24.3 Pip's sound identity

Pip should sound lighter and more controlled.

- Soft rhythmic footsteps.
- Clear jump sound.
- Small landing tap.
- Quick sliding sound on reversal.
- Determined capture grunt.
- Short cartoon impact on failure.

Avoid repeated verbal insults, screaming or extensive dialogue.

---

## 24.4 Timing and physical feedback

| Event | Recommended initial timing |
|---|---:|
| Small landing squash | 60–90 ms |
| Direction reversal stretch | 60–100 ms |
| Door preparation squash | 180–300 ms |
| Successful capture hit-stop | 40–60 ms |
| Door collision impact | 60–80 ms |
| Failure impact emphasis | 30–50 ms |
| Celebration reaction | 300–700 ms during recovery |
| Room transition | 150–250 ms |

Effects must not create ambiguous input delay.

The player controller remains responsive immediately after any intended gameplay pause ends.

## 24.5 Audio settings

Provide independent controls for:

- Music.
- Sound effects.
- Master mute.

Browser audio must begin or resume only after a permitted user interaction.

All sounds must pause or mute appropriately when the game loses focus, enters an advertisement or receives a relevant platform lifecycle event.

---

# 25. UI, UX and Controls

## 25.1 Keyboard controls

| Action | Input |
|---|---|
| Move left | A / Left Arrow |
| Move right | D / Right Arrow |
| Jump | Space / W / Up Arrow |
| Restart room | R |
| Pause | Escape / P |
| Confirm | Enter / Space |
| Menu navigation | Arrows / Mouse |

## 25.2 Mouse controls

Mouse is used for:

- Menu interaction.
- Settings.
- Level selection.
- On-screen control buttons if desired.

The campaign does not require mouse aiming or pointer hovering.

## 25.3 Touch controls

```text
┌─────────────────────────────────────────┐
│  08 / 24                          Ⅱ     │
│                                         │
│                  GAME                   │
│                                         │
│                                         │
│   ◀       ▶                     ⤴       │
└─────────────────────────────────────────┘
```

### Touch layout

- Left and right movement zones in the lower-left.
- Jump zone in the lower-right.
- Controls remain partially transparent.
- Each control has a significantly larger touch region than its visible icon.
- Support simultaneous movement and jumping.
- Track multiple fingers independently.
- Allow sliding between left and right without lifting a finger.

### Recommended accessibility settings

- Left-handed layout.
- Control-size adjustment.
- Control-opacity adjustment.
- Reduced motion.
- Enhanced visual tells.

### Important touch rule

The player must not need to lift a directional finger to press jump.

Incorrect multi-touch handling can ruin an otherwise excellent browser platformer.

---

## 25.4 Responsive presentation

The game is designed primarily for landscape play.

On portrait screens:

- Preserve the playable room's aspect ratio.
- Use remaining vertical space for larger touch controls and UI.
- Offer a non-blocking recommendation to rotate the device for a larger view.
- Never crop essential routes or Douglas's movement.

Test portrait readability before approving release. If the characters become too small on narrow devices, redesign the mobile layout rather than relying solely on a rotation message.

---

## 25.5 Main menu

The first-time player should enter gameplay with minimal friction.

A conventional menu can appear on subsequent visits.

### Returning-player menu

```text
         THE EXIT HAS LEGS

             [ CONTINUE ]

             [  LEVELS  ]

             [  RECORDS ]

               ⚙    ♪
```

Douglas occasionally attempts to walk away from the title.

Pip quietly pulls him back.

The menu itself should not deceive the player about real navigation controls.

## 25.6 HUD

During gameplay:

- Current room number.
- Pause button.
- Optional restart button.
- Optional timer.

No lives.

No currency.

No energy meter.

No permanent advertising overlays within the playfield.

Douglas's physical behavior communicates his state rather than requiring a large opponent status bar.

## 25.7 Pause menu

- Resume.
- Restart.
- Level selection.
- Settings.
- Return to title.

The simulation freezes completely while paused.

## 25.8 Victory flow

Standard room completion:

1. Douglas is caught.
2. Brief capture animation.
3. Room-complete indicator.
4. Automatic progression after a short interval.

The player can skip the remaining completion animation with a fresh confirmation input.

At chapter completion:

- Display chapter achievement.
- Show optional mastery information.
- Offer continuation.
- Provide a suitable opportunity for platform-controlled commercial breaks when permitted.

## 25.9 Failure flow

No conventional game-over screen.

Pip respawns automatically.

Manual restart is available at any time during active gameplay.

---

# 26. Technical Architecture Recommendation

## 26.1 Recommended technology stack

### Primary recommendation

**TypeScript + Phaser 3 + custom kinematic character movement**

This is the simplest appropriate foundation for the approved design.

| Technology | Evaluation |
|---|---|
| TypeScript | Strong recommendation for behavior systems and maintainability |
| Phaser 3 | Strong recommendation for browser-first 2D scenes, input and rendering |
| Native Canvas | Viable, but requires more custom engine work |
| PixiJS | Excellent rendering alternative if a custom simulation framework is preferred |
| Three.js | Unnecessary for this 2D design |
| Unity WebGL | Additional footprint and workflow complexity without a clear design advantage |
| Godot | Viable alternative, but not required for this scope |

Use a stable, tested engine version and verify compatibility with both target portals before committing to production.

## 26.2 Technical design principles

- Separate simulation from presentation.
- Use deterministic movement.
- Keep level definitions data-driven.
- Avoid per-level hardcoded gameplay systems.
- Keep platform SDK integration outside core gameplay.
- Use a shared input abstraction.
- Make the simulation directly testable.
- Use reusable animation components.
- Keep all campaign content locally available after loading.

---

## 26.3 Core system architecture

```text
                    PLATFORM LAYER
           Poki / CrazyGames / Local Testing
                           │
                  Application Lifecycle
                           │
          ┌────────────────┼────────────────┐
          │                │                │
        Input           Save Data         Audio
          │                │                │
          └────────────────┼────────────────┘
                           │
                    Game Session
                           │
                     Room Manager
                           │
            ┌──────────────┼──────────────┐
            │              │              │
       Player System   Door System   Environment
            │              │              │
            └──────────────┼──────────────┘
                           │
                  Collision Simulation
                           │
                Capture / Failure Rules
                           │
                  Animation and Effects
                           │
                        Renderer
```

## 26.4 Core technical systems required

### Player controller

Responsibilities:

- Input interpretation.
- Ground movement.
- Air steering.
- Jump buffering.
- Coyote time.
- Ground detection.
- Collision response.
- Capture interaction.

### Door controller

Responsibilities:

- Awareness.
- State transitions.
- Route selection.
- Commitment locking.
- Maneuver execution.
- Recovery and exhaustion.
- Expression selection.
- Door-environment interactions.

### Room manager

Responsibilities:

- Load room definition.
- Spawn characters.
- Initialize environmental states.
- Resolve room completion.
- Reset attempts.
- Manage checkpoints.
- End illegal or unsolvable simulation states.

### Environmental controller

Responsibilities:

- Platforms.
- Hazards.
- Plates.
- Gates.
- Springs.
- Conveyor belts.
- Crumbling terrain.
- Special room events.

### Presentation controller

Responsibilities:

- Character animation.
- Expression transitions.
- Sound.
- Particles.
- Screen effects.
- Room transitions.

### Progression controller

Responsibilities:

- Unlocked rooms.
- Completed chapters.
- Personal records.
- Settings.
- Tutorial completion.
- Assist mode status.

---

## 26.5 Door route architecture

Each room defines a small navigation graph.

```text
             [Escape Point B]
                    │
                  Vault
                    │
[Start A] ──Bolt── [Point C] ──Bolt── [Point D]
                    │                       │
                  Drop                    Brake
                    │                       │
               [Point E]              [Dead End]
```

Each route definition should contain:

- Origin.
- Destination.
- Maneuver type.
- Valid approach directions.
- Environmental prerequisites.
- Anticipation duration.
- Movement duration.
- Recovery duration.
- Availability conditions.
- Selection priority.
- Collision response.
- Optional associated expression.
- Optional exhaustion contribution.

This is a constrained behavioral graph, not general-purpose navigation AI.

The design advantage is that every meaningful escape can be tested.

---

## 26.6 Character movement and collision

### Recommended approach

Use basic geometric collision:

- Axis-aligned rectangular collision volumes.
- Explicit ground and wall detection.
- Swept or sub-stepped collision for fast movement.
- A separate interaction volume for capture.

No realistic angular momentum, uncontrolled bouncing or articulated rigid-body simulation is necessary.

### Collision priority

Within a simulation step:

1. Read input.
2. Evaluate committed movement.
3. Resolve platform obstruction.
4. Resolve environmental triggers.
5. Determine capture and lethal intersections with their times of occurrence.
6. Apply the earliest valid outcome.
7. Resolve state transitions and presentation.

If a valid capture and lethal contact occur effectively simultaneously, favor capture within a small, documented tolerance.

This prevents cases where the player visibly catches Douglas but still loses the room.

### Critical constraints

- Capture cannot occur through solid walls.
- Fast movement cannot pass through a valid capture volume undetected.
- Jump trajectories must not vary with rendering frame rate.
- Reset must restore every gameplay-relevant state.
- Door animations must not determine collision unpredictably.

---

## 26.7 Level authoring requirements

The level architecture should support editing the following without modifying core gameplay logic:

- Starting positions.
- Solid rectangles.
- Platform types.
- Hazard geometry.
- Door escape points.
- Door routes.
- Pressure plate connections.
- Spring trajectories.
- Conveyor direction.
- Initial environmental states.
- Fake-Out availability.
- Exhaustion sequences.
- Recovery timings.
- Chapter theme.
- Room hints.
- Capture challenges.

A small internal level-editing overlay is valuable if it allows the solo developer to move route points and test encounters quickly.

A public level editor is unnecessary.

---

## 26.8 Asset production strategy

### Recommended approach

Use reusable character parts rather than commissioning hundreds of separate full-character frames.

Douglas can be assembled from:

- Door body.
- Left eye.
- Right eye.
- Eyebrows.
- Handle.
- Two legs.
- Two shoes.
- Expression overlays.

Pip can use a similarly compact structure.

Core body motion can be achieved through authored transforms, with a limited number of dedicated art poses for important expressions.

### Estimated asset families

| Asset family | Initial scope |
|---|---|
| Pip | One modular character |
| Douglas | One modular character |
| Door facial expressions | Approximately 10 core expressions |
| Character action animations | Approximately 25–35 reusable actions across both characters |
| Environment themes | Four modular kits |
| Environmental mechanisms | Five primary reusable families |
| Decorative props | Approximately 20–30 reusable props |
| Music | Two to four evolving loops |
| Sound effects | Approximately 30–50 short variations |
| UI | One consistent illustrated interface kit |

These are production planning estimates, not fixed asset quotas.

---

# 27. Browser and Platform Requirements

## 27.1 Research and verification status

I do not have live web access in this conversation, so I cannot verify the latest Poki or CrazyGames documentation, current acceptance criteria, SDK versions or contractual requirements. The following is a provisional platform-readiness specification based on established browser engineering practices and known portal integration patterns, not a claim that a current official compliance review has been performed.

The development agent must verify the current official documentation before implementation of platform-specific integrations and again before submission:

- **Poki for Developers:** https://developers.poki.com/
- **CrazyGames Developer Documentation:** https://docs.crazygames.com/

Do not treat the numerical performance targets below as publisher-mandated thresholds.

## 27.2 Requirements classification

| Area | Design decision | Classification |
|---|---|---|
| Browser execution | Run directly in a modern browser without a native installation | Essential product requirement |
| HTML5 technology | Use web-native rendering and input | Recommended architecture |
| Desktop support | Full keyboard and mouse-menu usability | Essential product requirement |
| Mobile support | Full touch-playable campaign | Essential product requirement |
| Responsive sizing | Adapt to changing iframe and viewport dimensions | Essential product requirement |
| Exact platform resolution limits | Verify against current publisher documentation | Unknown |
| Exact download-size limits | Verify against current publisher documentation | Unknown |
| SDK initialization | Implement the publisher's required initialization sequence | Platform-dependent; current details unverified |
| Gameplay lifecycle events | Report active gameplay and stops as required by each SDK | Platform-dependent |
| Advertising | Use approved publisher mechanisms and permitted placements | Platform-dependent |
| Audio interruption | Pause or mute during ad interruptions | Essential integration behavior |
| Tab visibility | Pause simulation and prevent uncontrolled input on focus loss | Recommended engineering requirement |
| Save data | Support local progress with compatible platform storage where required | Platform-dependent |
| Cloud saves | Implement only if supported and useful | Optional / platform-dependent |
| External analytics | Use only permitted providers and approved collection practices | Platform-dependent |
| Privacy and data collection | Minimize collection and comply with applicable rules | Mandatory where legally or contractually applicable |
| External links | Avoid unnecessary external navigation | Recommended; publisher restrictions must be checked |
| Multiplayer infrastructure | Not required | Excluded |
| Account creation | Not required | Excluded |
| In-game purchases | Not required | Excluded |

## 27.3 Platform integration architecture

Create three interchangeable platform configurations:

1. Local development.
2. Poki.
3. CrazyGames.

The actual game must behave identically across them except for approved platform services.

Core gameplay must not directly depend on either portal SDK.

The platform adapter should handle:

- Initialization.
- Loading progress reporting where supported.
- Gameplay start.
- Gameplay stop.
- Commercial interruptions.
- Audio suspension.
- Save services.
- Relevant platform settings.
- Error fallback.

Exact callback names, SDK loading procedures and supported APIs must be determined from the current official documentation.

---

## 27.4 Gameplay lifecycle

The game must recognize at least these operational states:

```text
Loading
   ↓
Ready
   ↓
Playing ─────────→ Paused
   │                 │
   │                 └────→ Playing
   │
   ├──────────────→ Advertisement interruption
   │                         │
   │                         └────→ Resume safely
   │
   ├──────────────→ Room complete
   │
   └──────────────→ Campaign complete
```

Whenever gameplay is interrupted:

- Freeze active simulation.
- Prevent buffered inputs from unexpectedly firing.
- Suspend or mute audio as appropriate.
- Preserve the exact current gameplay state.
- Resume only after the interruption has ended.

No door may move during a commercial break.

No player may die during a focus-loss event.

---

## 27.5 Advertising design

Commercial interruptions should respect the emotion of a rage game.

The player frequently fails and immediately wants revenge.

Interrupting that motivation repeatedly risks destroying the experience.

### Preferred opportunities

- Between chapters.
- At campaign completion.
- Between batches of completed rooms.
- At other natural breaks allowed by the portal.

### Avoid

- Immediately after every death.
- During active pursuit.
- During a jump.
- Between a player's successful interception and its payoff.
- Immediately after the first room.
- Between rapid retries.

The exact timing and frequency must follow each publisher's current SDK guidance and commercial policies.

### Rewarded video

Not necessary for the first release.

Do not design core progress around watching advertisements.

Possible optional later uses, only if permitted:

- An optional cosmetic accessory.
- An extra replay-viewing feature.
- Access to a nonessential novelty challenge.

Hints, retries and basic completion should not require advertisement viewing.

---

## 27.6 Internal performance targets

| Metric | Internal target |
|---|---|
| Initial compressed download | Preferably under 5 MB |
| Complete compressed asset package | Preferably under 10–15 MB |
| Desktop framerate | Stable 60 FPS |
| Typical mobile framerate | Stable 60 FPS where practical |
| Minimum supported-device behavior | Stable, playable 30 FPS rendering with consistent simulation |
| Core gameplay simulation | Fixed timestep |
| Room reset | Under 400 ms |
| Interaction latency | No intentional gameplay input delay |
| Initial gameplay availability | Within a few seconds under typical broadband conditions |
| Active autonomous opponents | One |
| Network dependency | None after necessary assets are loaded, apart from platform services |

These targets should be adjusted after actual measurements.

## 27.7 Browser compatibility testing

Test at minimum:

- Chrome on Windows.
- Edge on Windows.
- Firefox on desktop.
- Safari on macOS.
- Chrome on Android.
- Safari on iOS.
- Portal iframe environments.
- Embedded contexts with restricted storage.
- Lower-performance integrated-GPU devices.
- Devices with varying aspect ratios and pixel densities.

Account for:

- Browser zoom.
- High-DPI screens.
- Dynamic mobile viewport resizing.
- Touch cancellation.
- Page visibility changes.
- Audio context restrictions.
- Orientation changes.
- Local storage unavailability.
- WebGL context loss where relevant.

---

# 28. Solo-Development Feasibility

## 28.1 Technical difficulty assessment

| System | Difficulty | Risk |
|---|---|---|
| Basic player movement | Low | Low |
| Basic platform collision | Low–medium | Low |
| Automatic capture | Low | Medium tuning risk |
| Standard room loading | Low | Low |
| Bolt behavior | Low | Low |
| Vault behavior | Medium | Medium |
| Fake-Out behavior | Low–medium | Medium design risk |
| Escape route graph | Medium | Medium |
| Environmental mechanisms | Medium | Medium |
| Mobile controls | Medium | Medium |
| Character animation | Medium | High creative importance |
| Level authoring | Medium | High production importance |
| Platform integration | Medium | Requires current documentation |
| Save system | Low–medium | Low |
| Replay statistics | Low | Low |
| Music and sound production | Medium | Moderate |
| Overall project | Medium | Appropriate for a disciplined solo developer |

The highest risk is not programming complexity.

The highest risk is the amount of iteration required to make Douglas consistently entertaining.

---

# 29. First-Release Scope

## 29.1 Essential features

These are required for the game to express its intended identity.

### Gameplay

- Responsive three-input platforming.
- Automatic capture.
- Read–Commit–Recover system.
- The Bolt.
- The Vault.
- Panic braking.
- Exhaustion.
- Deterministic escape routes.
- Full campaign progression.
- Clear victory and failure behavior.
- Instant retries.

### Content

- Four chapters.
- Approximately 24 purposeful rooms.
- Multiple final encounter phases.
- A designed opening.
- A concluding character payoff.

### Presentation

- Distinctive Pip character.
- Expressive Douglas character.
- Genuine behavioral animation tells.
- Functional visual feedback.
- Character-driven comedy.
- Music and sound effects.

### Product

- Keyboard controls.
- Touch controls.
- Responsive presentation.
- Progress saving.
- Pause and restart.
- Level selection.
- Audio settings.
- Required portal integration.

---

## 29.2 Important features

These substantially improve the finished product.

- Pressure plates and barriers.
- Springs.
- Conveyors.
- Crumbling platforms.
- Fake-Out behavior.
- Decoy encounter.
- Mastery stamps.
- Best-time tracking.
- Contextual assistance.
- Reduced-motion support.
- Speedrun mode.
- Improved capture animations.

If development becomes constrained, reduce the number of variants rather than removing the core behavioral identity.

---

## 29.3 Optional features

- Door Rush mode.
- Additional room packs.
- Cosmetic shoes.
- More character idle interactions.
- Replay clips.
- Additional musical variations.
- Daily preconfigured challenges.
- Advanced accessibility options.
- Additional completion challenges.

These must not delay validation of the central game.

---

## 29.4 Explicitly excluded from the first release

- Online multiplayer.
- Real-time online leaderboards requiring custom servers.
- Public level editor.
- User-generated content.
- Machine-learning opponent.
- Procedural campaign generation.
- Full role-reversal campaign.
- Inventory.
- Combat.
- Weapons.
- Character upgrade trees.
- Virtual currencies.
- Loot systems.
- Daily login streaks.
- Real-time multiplayer physics.
- Open-world exploration.
- Extensive voice acting.
- Lengthy narrative cutscenes.
- Complex ragdoll simulation.
- 3D environments.

These are not required to make the selected concept excellent.

---

# 30. Production Roadmap and Implementation Priorities

The production schedule assumes a competent full-time solo developer using advanced AI-assisted coding, reusable assets, original compact artwork and frequent manual playtesting.

It excludes publisher review delays and major unexpected redesigns.

## Phase 1 — Prove the chase

**Estimated duration:** 4–7 working days.

### Deliverables

- One graybox room.
- Pip movement.
- Automatic capture.
- Basic Douglas placeholder.
- The Bolt.
- The Vault.
- Recovery.
- Manual restart.
- Basic keyboard and touch input.
- Capture and collision debugging overlays.

### Do not build yet

- Main menu.
- Campaign.
- Cosmetics.
- Advertising.
- Polished backgrounds.
- Additional environmental mechanics.

### Exit criteria

The chase must be enjoyable using primitive shapes.

A tester should understand the situation without explanation and voluntarily attempt another interception.

If this does not happen, improve the interaction before producing more content.

---

## Phase 2 — Vertical slice

**Estimated duration:** 8–12 additional working days.

### Deliverables

- Four complete rooms.
- Finished representative Pip artwork.
- Finished representative Douglas artwork.
- Full behavioral tells.
- First pressure plate and barrier.
- First environmental capture.
- Music and core sound effects.
- Mobile-friendly presentation.
- Room completion flow.
- Save and resume foundation.

### Selected rooms

1. Excuse Me?
2. Behind You.
3. I Saw That.
4. Mind the Gate.

These demonstrate the entire game's promise in miniature.

### Exit criteria

A new player must experience:

- Immediate understanding.
- A memorable reveal.
- A meaningful miss.
- A successful prediction.
- A self-caused environmental joke.
- A desire to continue.

---

## Phase 3 — Production systems

**Estimated duration:** 5–8 additional working days.

### Deliverables

- Data-driven room architecture.
- Door route editor or debugging overlay.
- Full environmental mechanism set.
- Room state validation.
- Progression.
- Level selection.
- Settings.
- Basic platform adapter.
- Reusable environment art kits.

### Exit criteria

A new ordinary room can be assembled without writing a new gameplay subsystem.

---

## Phase 4 — Campaign production

**Estimated duration:** 12–20 additional working days.

### Deliverables

- Remaining campaign rooms.
- Chapter introductions.
- Difficulty progression.
- Combined mechanisms.
- Fake-Out and decoy encounters.
- Final three-phase chase.
- Ending.
- Mastery targets.

Simple rooms may require only a few hours of authoring.

Important encounters may require one or more days of iteration.

Do not measure progress solely through completed room count.

---

## Phase 5 — Polish, platform integration and QA

**Estimated duration:** 10–15 additional working days.

### Deliverables

- Cross-browser and real-device testing.
- Portal SDK integration.
- Performance optimization.
- Audio interruption handling.
- Asset compression.
- Final animation polish.
- Frustration balancing.
- Softlock prevention.
- Save-data testing.
- Thumbnail and promotional art.
- Publishing preparation.

---

## 30.1 Overall estimated schedule

| Milestone | Cumulative working time |
|---|---:|
| Playable prototype | 4–7 days |
| Polished vertical slice | 12–19 days |
| Production-ready foundation | 17–27 days |
| Complete campaign | 29–47 days |
| Release candidate | 39–62 days |

**Realistic total estimate: approximately 8–13 full-time working weeks.**

Budget additional contingency if the solo developer must also learn character illustration, animation or audio production.

A shorter release is possible, but rushing Douglas's personality or movement tuning would undermine the main commercial advantage.

---

# 31. Testing Requirements

## 31.1 The most important prototype question

> Is chasing the door entertaining before the game has elaborate levels, polished artwork or elaborate surprises?

If the answer is no, the game is not ready for production.

---

## 31.2 Initial playtest plan

Recruit approximately 15–30 independent testers for early qualitative validation.

Include different levels of gaming familiarity.

Suggested groups:

- Casual browser-game players.
- Experienced platformer players.
- Mobile-first players.
- People unfamiliar with rage games.
- Players accustomed to difficult games.

Avoid relying exclusively on friends who already understand the concept.

Do not explain the central trick before they play.

Observe whether they discover it naturally.

---

## 31.3 Behavioral validation targets

The following are proposed internal decision thresholds, not industry benchmarks.

| Question | Initial validation target |
|---|---|
| Does the player understand the objective? | Most testers within 5 seconds of active play |
| Does the first reveal create a reaction? | Clear visible or verbal reaction from a substantial majority |
| Does the player retry after a meaningful failure? | At least 75% of observed first meaningful failures followed by another attempt |
| Does the player understand why they missed? | Most players can explain the result after two or three encounters |
| Does the player discover anticipation? | A majority demonstrate prediction during the first chapter |
| Does the player blame the controls? | Fewer than 15% report persistent control-related frustration |
| Does the door feel unfair? | Investigate any repeated accusation tied to a valid capture or movement tell |
| Does the player want another room? | A clear majority choose to continue after the vertical slice |

Use these as signals for revision rather than statistically conclusive acceptance criteria.

---

## 31.4 Questions to ask after testing

Do not start by asking whether the game was fun.

Ask more specific questions.

1. What did you think the door was going to do?
2. When did you realize you could predict it?
3. Which failure was funniest?
4. Which failure felt least fair?
5. Did you ever feel that the game ignored your input?
6. Did you feel that the door changed its mind unfairly?
7. Did you try to trick the door?
8. Were you trying to finish the level or personally catch Douglas?
9. Which room would you show a friend?
10. Would you replay any room to catch the door faster?

These questions reveal whether the intended relationship actually exists.

---

## 31.5 Gameplay telemetry

If permitted by the publisher and applicable privacy requirements, record minimal anonymous gameplay events.

Useful measurements:

- Room started.
- Room completed.
- Attempt count.
- Time to first movement.
- Time to first reveal.
- Door maneuvers completed.
- Interceptions during anticipation.
- Midair interceptions.
- Missed captures.
- Hazard deaths.
- Manual restarts.
- Hints used.
- Assist activation.
- Room abandonment.
- Device input category.

Do not collect unnecessary personal information.

The purpose is to find design problems, not maximize compulsive play.

---

## 31.6 Technical QA checklist

### Movement

- Jump buffering works consistently.
- Coyote time works at all supported frame rates.
- Short and full jumps are reliable.
- Touch reversal is responsive.
- Character cannot pass through thin platforms at speed.

### Douglas

- Every genuine maneuver has a readable preparation.
- Committed destinations cannot change illegally.
- Every route terminates in a valid state.
- Douglas cannot leave the playable area unexpectedly.
- Douglas may be caught during every physically reachable vulnerable state.
- Exhaustion occurs reliably.
- No infinite escape loops exist.

### Environmental systems

- A barrier cannot create a permanent character overlap.
- Pressure plates activate correctly for the designated actors.
- Springs launch consistently.
- Conveyor velocity does not change with frame rate.
- Collapsed platforms restore after a restart.
- Alternate solutions cannot cause corrupted progression.

### Progression

- Every room can be completed.
- Every room can be restarted.
- Completion unlocks the correct next room.
- Final checkpoints restore correctly.
- A damaged save does not prevent play.
- Missing storage produces a graceful session-only fallback.

### Platform integration

- No audio plays unexpectedly before permitted interaction.
- Losing focus pauses gameplay.
- Returning focus does not execute stale inputs.
- Ad interruption freezes characters.
- Gameplay resumes without duplicate audio.
- SDK initialization failure is handled according to current platform guidance.
- Layout remains usable inside publisher embeds.

---

# 32. Red-Team Design Review

A skeptical creative director should assume that a good pitch can still become a mediocre game.

The following weaknesses have been identified and addressed.

## Risk 1 — It is a single joke stretched into an entire game

### Problem

A door running away is hilarious the first time.

By the twentieth room, that alone is insufficient.

### Solution

Build mastery around readable preparation, committed maneuvers, positioning and environmental counterplay.

The player gradually changes from a pursuer into a manipulator.

**Revision incorporated:** The Read–Commit–Catch system is mandatory.

---

## Risk 2 — It becomes a generic troll platformer

### Problem

Adding unrelated hidden spikes and collapsing floors might make the game resemble existing deceptive platformers too closely.

### Solution

Every major obstacle must influence Douglas's behavior, create a route decision or enable a capture.

A room containing only conventional platforming followed by a stationary door is unacceptable.

**Revision incorporated:** The door-removal test is a core design pillar.

---

## Risk 3 — The opponent feels impossible

### Problem

If Douglas always moves faster, always predicts Pip and always finds a new escape route, players will quit.

### Solution

- Finite authored routes.
- Committed movement.
- Readable preparation.
- Recovery.
- Exhaustion.
- Multiple solutions.
- No adaptive cheating.

**Revision incorporated:** Every chase requires a proven reachable capture opportunity.

---

## Risk 4 — The door becomes too predictable

### Problem

If Douglas always runs away in exactly the same direction, players solve the encounter immediately.

### Solution

Increase variety through approach-dependent route selection, environmental state, positioning and combinations.

Do not rely on hidden random decisions.

**Revision incorporated:** Douglas's choices are conditional but deterministic.

---

## Risk 5 — The player catches Douglas too easily

### Problem

Holding right and jump could solve most rooms.

### Solution

Test rooms against a small set of naïve strategies:

- Constant movement.
- Continuous jumping.
- Repeated direction reversal.
- Standing still.
- Repeatedly approaching from one side.

Some early rooms may deliberately accept these strategies.

Later mastery rooms should require more intentional decisions.

**Revision incorporated:** Every advanced room requires a documented counterplay objective.

---

## Risk 6 — The environment overwhelms the characters

### Problem

Conveyors, machinery, gates, decorations and hazards could visually overwhelm Douglas's subtle facial tells.

### Solution

- Strong character color contrast.
- Simple geometry.
- Restrained environmental animation.
- Clear priority between foreground and background.
- Fixed camera.

**Revision incorporated:** Maximum environmental complexity is limited by legibility, not engine capacity.

---

## Risk 7 — The mobile version feels inferior

### Problem

Midair interception may be significantly harder with touch buttons.

### Solution

- Large multi-touch zones.
- Strong input buffering.
- Adjustable controls.
- Generous interaction volumes.
- Beginner recovery opportunities.
- Test every campaign room on actual phones.

Do not make desktop precision the standard and then merely add touch buttons afterward.

**Revision incorporated:** Mobile is a primary test environment from the first prototype.

---

## Risk 8 — Animations make the controls feel slow

### Problem

Cartoon squash, anticipation and comedic reactions can accidentally interfere with player control.

### Solution

Separate physical simulation from cosmetic presentation.

Douglas's anticipation is a gameplay mechanic.

Pip's jump animation is not permission to delay jumping.

**Revision incorporated:** Player movement has no unnecessary animation lock.

---

## Risk 9 — Production scope becomes excessive

### Problem

The original idea included dozens of personalities, gadgets, multiplayer modes and large numbers of levels.

### Solution

Reduce Douglas to a single coherent personality with a small behavioral vocabulary.

Reuse environmental systems.

Launch with a focused campaign.

**Revision incorporated:** Four chapters, 24 purposeful rooms, no multiplayer or unrestricted AI.

---

## Risk 10 — The game is entertaining to watch but not to play

### Problem

Creators may enjoy the character animation while ordinary players experience repeated frustration.

### Solution

The player must be able to create, interrupt or prevent the comedy.

Capturing Douglas early must always be respected.

Every major joke should have a learnable counter.

**Revision incorporated:** The door's mastery system takes priority over preserving scripted punchlines.

---

# 33. What Must Be Validated Before Full Production

The design is creatively promising, but four unproven assumptions remain.

## Assumption 1

Players find the running-door reveal funny enough to motivate continued play.

### Validation

Test the first room without prior explanation.

## Assumption 2

Players naturally understand door preparation as behavioral information.

### Validation

Observe whether players begin jumping or reversing before Douglas moves.

## Assumption 3

The difference between pursuit and interception creates satisfying mastery.

### Validation

Compare early and later attempts in the same Vault room.

If players continue blindly pursuing after multiple attempts, improve the tells and environment.

## Assumption 4

The chase remains fun after the initial novelty disappears.

### Validation

Let players replay completed rooms without adding new jokes.

If replay becomes entirely uninteresting, strengthen positioning, movement shortcuts and mastery goals.

Do not attempt to hide a weak core loop behind a growing collection of distractions.

---

# 34. Explicit Anti-Goals

These requirements must survive the transition from design document to implementation.

## Do not:

1. Turn Douglas into a generic moving platform.
2. Make the door teleport whenever the player approaches.
3. Implement genuinely unbeatable opponent behavior.
4. Use random deaths as the primary challenge.
5. Change player controls between levels.
6. Require more than three basic gameplay inputs.
7. Add a combat system.
8. Add generic enemies to fill empty rooms.
9. Turn the experience into a conventional precision platformer.
10. Build a long tutorial.
11. Depend on extensive written jokes.
12. Make players watch lengthy failure animations.
13. Remove valid captures to preserve scripted scenes.
14. Include partially invisible hazards without meaningful communication.
15. Add online infrastructure before validating the single-player game.
16. Replace readable character animation with generic particles.
17. Prioritize room quantity over distinct gameplay situations.
18. Build meaningless progression currencies.
19. Add monetization that obstructs rapid retries.
20. Sacrifice mobile responsiveness for desktop-only precision.
21. Treat advanced AI behavior as inherently better than simple authored behavior.
22. Replace the finishing condition of physically catching Douglas with merely reaching a location.
23. Dilute the rivalry by introducing a large cast of unrelated antagonists.
24. Overcomplicate the narrative.
25. Allow technical convenience to determine the character's personality.

---

# 35. Creative Approval

## What makes this game special?

The Exit Has Legs takes one of the most familiar objects in video game history—the exit—and gives it something it almost never has:

**A personal objection to being reached.**

That transformation creates a naturally understandable conflict.

It also creates a complete design framework, not merely a visual joke.

The game can develop from simple pursuit into a layered interaction between observation, anticipation, positioning and environmental manipulation.

## The strongest mechanics

### 1. Read–Commit–Catch

Douglas communicates his intended movement, commits to it, and becomes vulnerable to a player who understands him.

This is the mastery foundation.

### 2. Shared environmental rules

The door can suffer from the mechanisms it uses against Pip.

This creates comedy, cleverness and opportunities for alternative solutions.

### 3. Automatic interception

The player does not need complicated commands.

Movement itself is enough to express skill.

### 4. Character-driven exhaustion

Douglas's physical inability to escape indefinitely creates approachable difficulty and personality simultaneously.

### 5. Environmental reversal

The player can turn Douglas's confidence against him.

The most satisfying capture is often one caused by Douglas's own mistake.

---

## The most memorable gameplay moments

1. The first time the ordinary exit grows legs.
2. Douglas attempting to pretend he did not just move.
3. The first time Pip catches him during a Vault.
4. Douglas running into a barrier the player activated.
5. Douglas accidentally activating his own trap.
6. Douglas celebrating on a conveyor belt that carries him backward.
7. Douglas trying to disguise himself while his eyes follow Pip.
8. The player recognizing a Fake-Out and refusing to fall for it.
9. Douglas losing one oversized shoe during the final chase.
10. Returning to the ordinary first room and realizing how easily the player can now defeat him.

---

## Why players might enjoy it

The game offers several complementary rewards.

- **Immediate amusement:** The premise is inherently absurd.
- **Personal motivation:** Douglas becomes an opponent the player wants to defeat.
- **Competence:** The player gradually learns to read him.
- **Agency:** The player can influence his decisions.
- **Mastery:** Difficult captures become repeatable.
- **Discovery:** Environments contain unusual interaction possibilities.
- **Revenge:** Every failed pursuit creates an immediate reason to try again.
- **Spectacle:** Captures and failures are visually understandable to observers.

The game does not need players to enjoy suffering.

It needs them to enjoy becoming better at catching an increasingly ridiculous opponent.

---

## What distinguishes it from comparable games?

A conventional rage platformer often asks:

> Can you survive what the developer placed in your path?

The Exit Has Legs asks:

> Can you figure out what this little coward is about to do?

That distinction shifts the experience away from anonymous environmental punishment and toward a relationship with a recognizable character.

The environment provides the stage.

Douglas provides the conflict.

The player provides the solution.

---

# 36. The Three Elements That Must Survive Implementation

If development becomes difficult, expensive or time-consuming, cut optional content before compromising these three elements.

## 1. Douglas must feel alive

His eyes, shoes, hesitation, fear, confidence and physical behavior are not cosmetic extras.

They are the game's identity.

A rectangular object moving between coordinates is not enough.

## 2. Douglas must be outsmartable

His behavior must create opportunities for prediction.

He can deceive the player.

He can surprise the player.

He can make the player angry.

But when the player correctly anticipates him, the game must honor that success.

## 3. The player must want immediate revenge

Movement must be responsive.

Failure must be brief.

The joke must remain entertaining.

The next opportunity must appear almost immediately.

If the player fails and thinks, *I know exactly what I'll try next*, the design is working.

---

# 37. One-Page Design DNA Summary

*This section can be supplied directly to the next AI development agent as the project's permanent creative reference.*

---

## THE EXIT HAS LEGS — DESIGN DNA

### High concept

A comedic 2D rage platformer in which the player must catch a living exit door that runs, jumps, tricks, panics and attempts to escape.

### Commercial hook

**The finish line is terrified of you.**

### Player fantasy

Outsmart an annoying, expressive opponent who continuously tries to escape.

### Core emotional progression

```text
Curiosity → Surprise → Laughter → Frustration
    → Prediction → Mastery → Revenge → Triumph
```

### Characters

**Pip:** Tiny, determined yellow protagonist.

**Douglas:** Coral-red living door with expressive eyes, thin legs, oversized shoes, a brass handle and enormous confidence that disappears whenever capture becomes imminent.

### Controls

- Left.
- Right.
- Jump.
- Automatic capture.

### Core gameplay loop

Observe Douglas → Approach → Read his preparation → Predict his committed escape → Intercept or manipulate the environment → Catch him → Progress.

### Signature rule

Douglas always follows:

**READ → COMMIT → RECOVER**

The player can learn his intentions.

Douglas cannot randomly cancel a committed escape.

Valid captures must always be honored.

### Primary door behaviors

- Bolt.
- Vault.
- Panic Stop.
- Recovery.
- Exhaustion.
- Fake-Out.

### Supporting mechanics

- Pressure plates.
- Gates.
- Springs.
- Conveyors.
- Crumbling platforms.
- Decoys.
- Shared environmental interactions.

### Movement targets

- Player speed: 6.5 logical units/second.
- Jump height: 2.5 units.
- Jump duration: approximately 0.84 seconds.
- Coyote time: 100 ms.
- Jump buffer: 120 ms.
- Door sprint speed: approximately 8.5 units/second.
- Door preparation: approximately 180–300 ms.
- Fast room restart: under 400 ms.
- Standard room: 20 × 11.25 logical units.

Values are initial tuning targets.

### Campaign

| Chapter | Purpose |
|---|---|
| 1. Just an Ordinary Door | Learn pursuit and interception |
| 2. Employees Only | Manipulate escape routes |
| 3. Express Delivery | Master environmental movement |
| 4. The Door Knows | Outsmart Douglas's combined behaviors |

Approximately 24 handcrafted rooms.

### Art identity

Expressive geometric slapstick cartoon.

Warm yellow protagonist.

Coral-red door.

Dark navy outlines.

Muted architectural environments.

Clear interactive objects.

Exaggerated character animation.

### Audio identity

Playful chase music, squeaky shoes, wooden impacts, mischievous musical reactions and carefully timed silence.

### Technical foundation

- TypeScript.
- Phaser 3.
- Custom kinematic player movement.
- Deterministic door behavior.
- Authored escape route graphs.
- Fixed-timestep simulation.
- Data-driven rooms.
- Independent platform integration adapters.
- Keyboard and multi-touch support.

### Platform objective

Lightweight HTML5 browser game for Poki and CrazyGames, with current official SDK and publishing requirements verified before submission.

### Non-negotiable rules

- The door is the game.
- Movement must feel excellent.
- The player must be able to outsmart Douglas.
- Comedy should emerge primarily through gameplay.
- Never invalidate a legitimate capture.
- Never introduce unlimited unfair escaping.
- No lengthy retry interruptions.
- No unnecessary gameplay systems.
- Prioritize character personality over content quantity.
- Test the fundamental chase before producing the campaign.

### First prototype requirement

Build one room containing:

- Pip.
- Douglas.
- Running.
- Jumping.
- Automatic capture.
- The Bolt.
- The Vault.
- Readable preparation.
- Recovery.
- Instant restart.

**Prove that catching the door is entertaining before building anything else.**

---

# Final Creative Director's Verdict

## GREENLIGHT — PROTOTYPE AND VERTICAL SLICE

The Exit Has Legs deserves to enter development because it offers a rare combination of:

- An immediately understandable premise.
- A distinctive central character.
- A strong visual marketing hook.
- Accessible controls.
- Significant room for mastery.
- Natural physical comedy.
- Browser-first technical feasibility.
- Manageable solo-development scope.

The full campaign should receive its production greenlight only after the chase and character behavior have been validated with real players.

The greatest mistake would be to approach this project as an ordinary platformer with a moving finish line.

**It is a game about a relationship.**

A relationship between a tiny character who desperately wants to leave and an exceptionally annoying door who would rather run a marathon than allow that to happen.

Build that relationship well, and the levels, comedy, frustration and replayability have a strong foundation to grow from.