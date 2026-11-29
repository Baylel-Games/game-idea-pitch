---
name: game-idea-pitch
description: "Create or refine a game idea pitch with a visual brief, story and gameplay flow diagrams, a tiny playable HTML demo, a one-page pitch menu, and about ten sentences. Use for pitching and trying a core game concept, rather than full game development or investor decks."
---

# Game Idea Pitch

Make the game understandable by trying it: the reader should perform the core action, see its consequence, and understand why doing it is interesting.

## Check the brief before pitching

Before generating pitch visuals or the playable file, check that these four inputs are established. Read the conversation, existing project, and supplied references first; reuse clear answers instead of asking again.

| Required input | Ask when missing |
| --- | --- |
| Color palette | What colors or palette reference should the game use? |
| Asset style | What should the assets look like: for example pixel art, blocky low-poly, hand-drawn, or another reference style? |
| Camera view | How should we see the game: for example top-down, side-on, isometric, or first-person? Clarify framing or zoom only when it affects understanding the mechanic. |
| Story and flow | What is the premise and player goal, what happens first, and how does the repeated action lead to progression or a payoff? |

Bundle only the unanswered items into one concise request, with a few concrete options when helpful. Ask the user before filling missing choices yourself. Continue independent concept analysis while waiting, but hold pitch visuals and the playable file until these inputs are resolved. If the user explicitly delegates a choice, make it and state it briefly; do not add a confirmation round. An explicit "no story" is a valid answer and calls for a premise-and-goal diagram without invented lore.

A clear reference can establish palette, asset style, or camera; inspect it and briefly name the direction being carried forward. Do not treat an ambiguous reference as an answer to everything. If sources conflict, ask which direction to follow. Keep the four settled choices together in a short working brief so the visuals, diagrams, and demo use the same direction.

## Establish the playable idea

Use the user's concept, references, and constraints first. Identify the player-controlled thing, repeated action, resulting state change, and main decision or execution challenge. Preserve the idea's defining rule; do not silently redesign it to make the pitch easier to illustrate.

After the four-input brief is settled, resolve any remaining essential gameplay rules with a focused question or a clearly labeled small proposal. A proposal must not silently fill or contradict a required brief input. When the user asks for invention, develop a concrete concept; when the user has supplied a concept, distinguish additions from their established rules. Do not assume mobile, combat, procedural generation, upgrades, or monetization.

Be critical before polishing: if the loop is contradictory or the claimed hook has no consequence in play, identify the specific gap briefly and offer a concrete repair. A simple game can be compelling through timing, skill, discovery, or expression; do not force strategic depth into every concept.

## Deliver one self-contained HTML file

Default to one HTML file that opens locally, with its styles, scripts, and necessary assets embedded. Avoid build steps, servers, external libraries, and network requests when the mechanic does not need them. The user should be able to open the file and play.

Use a one-page pitch menu with a title, a strong visual, a concise explanation, and one clear Play action. Play opens a small mechanics demo in the same file. Include a way back to the pitch and a replay action after a completed or failed attempt. A few contextual text popups can explain a rule at the moment it matters; do not interrupt every action or build a tutorial system.

Include compact, visible diagrams in that pitch menu:

- **Story or player journey:** the starting situation, player goal, and intended payoff; use the agreed premise when there is no narrative.
- **Gameplay flow:** player input, the resulting state change, its reward or consequence, and the next action. Show the actual loop, meaningful branches, and progression or ending when they exist.

Combine these into one diagram if both readings remain clear. Use brief labels and directional arrows that explain what changes; do not invent stages, upgrades, endings, or story beats to fill a template. Distinguish the playable slice from any planned progression. Render the diagrams with embedded SVG or HTML/CSS so they remain visible offline; an unrendered flowchart code block is not a delivered diagram.

Aim for eight to ten short sentences across the menu and contextual pitch text together. Follow the user's requested medium and length; ten sentences is a useful budget, not a reason to add filler. Keep buttons, object labels, and ordinary gameplay status brief.

Allocate the copy to the hook, player input, consequences, main challenge, repeating loop, and goal or failure condition where relevant. Describe progression or variation only when it follows from known rules. Prefer concrete verbs and visible outcomes over genre lists, lore, feature inventories, and claims such as "addictive" or "endlessly replayable."

Count all authored pitch prose toward the budget, including complete sentences in images, captions, hints, popups, and end screens. Titles and brief object/action labels can be fragments, but do not hide paragraphs in labels. Avoid repeating the pitch outside the file.

## Build the smallest honest interaction

Implement the core input and the rule that makes it interesting, with observable consequences. A Play button that only runs a predetermined animation is not a playable demo. Support the relevant mouse/touch input and a simple keyboard or native-button equivalent when practical.

Prefer one playfield, a small set of objects, and a short repeatable attempt. Add a goal or failure condition when needed to expose the challenge; label any rules invented for the demonstration. Do not add levels, upgrades, economy, accounts, audio menus, or secondary systems merely to make it resemble a finished game.

Keep timing costs real: if charging takes time, the simulation must advance while charging and an instant pointer jump must not bypass that cost. Make spatial and state changes follow the actual rules. Outcomes should depend on the player's input, not a scripted success path.

## Make the visuals do explanatory work

- Compose an actual play situation, using the game's camera and spatial relationships when known. Let the pitch menu's main visual show the same mechanic as the playable view.
- Show cause and effect: input, contact or state transition, and changed outcome. Make the meaningful choice or challenge visible through timing, distance, cost, or another concrete constraint.
- Keep object shapes, identities, scale, camera, and color meanings consistent between menu art, hints, and gameplay. Use motion paths and impact cues when they clarify a real event.
- Prefer a few strong silhouettes, ample separation, and restrained accents to detail that disappears at the intended viewing size. Pair color with shape or labels.
- Use canvas, vector shapes, and ordinary HTML for simple exact mechanics. Use image generation when illustrative art materially communicates the game's identity or feel; follow the available image-generation guidance and embed necessary assets for local use. Keep precise labels outside generated imagery when needed for legibility.
- Produce visible, working visuals, not only an image prompt or a description of future artwork. If interaction is unavailable, explain the limitation and provide a clearly labeled storyboard fallback. A visual pitch board or slides remain alternatives when the user requests them.

Do not imply a concept image is a working game, actual screenshot, validated prototype, or proof that the game feels good. Use references to guide composition and visual language without claiming the user's game already matches them.

## Review before delivering

Confirm that all four brief inputs are resolved, including any choices explicitly delegated to you. Check that the palette, asset style, and camera match that brief, and that the story and gameplay diagrams are present, readable on desktop and narrow layouts, and consistent with the actual demo. Resolve missing answers or mismatches before presenting the pitch as ready.

Open the delivered HTML in a browser, read the pitch, and play the main interaction. Check desktop and narrow layouts, menu-to-play navigation, the primary input, its timing cost, the visible consequence, and replay after a terminal state when present. Check that the attempt is completable and that failure can happen under the stated rules.

Check release outside the playfield, pointer cancellation, held-key repeat, and returning from an inactive tab when relevant. Clear held input safely; do not let a background-tab delay cause an unintended jump in the simulation. Resolve clipped labels, unreadable text, and controls that depend only on hover.

For collisions, confirm the moving hit area actually intersects the target. For state-based mechanics, make the changed state visible. Connecting two pictures with an arrow does not establish either relationship.

Check that the pitch's rules agree with the running demo and its visible states. Keep the deliverable a basic playable pitch unless the user requests broader development. Report what was actually exercised and any material limitation without claiming a validated production game.
