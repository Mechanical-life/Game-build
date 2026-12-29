# Mobile Action Game Delivery Check

## Put the basics ahead of new systems

- List what the player sees and touches in the first minute before building. Cover the character, the app icon, movement direction, attack feel, and smoothness, and treat each one as a delivery requirement rather than polish for later.

- Hold new systems until the basics pass. Adding quests, weather, or multiplayer modes does not offset a character that does not look human or a joystick that moves the wrong way.

- Search `muse.skill_search` for the animation, modeling, portrait, and performance skills that already exist before building or fixing. Read the closest matches and apply them together, since component skills do not check the assembled build.

## Verify characters as the player sees them

- Render or screenshot every selectable character variant at the size and distance the player actually sees. View the images yourself with `muse.read` instead of trusting the code that generated them.

- Check the framing the user asked for in the image itself. When full-body art is requested, confirm head, torso, legs, and feet are all visible after cropping and card layout, and reject a half-body crop that only looked right in the source file.

- Check the in-game model from the front, the side, and the gameplay camera. Confirm a readable face, hair silhouette, torso, arms with hands, and legs with feet, and confirm variants the user asked for, such as two genders per class, are distinguishable at play distance.

- Match the select art to the in-game model. Keep hair, outfit colors, and signature items consistent so the character the player picks is the character they control.

- Treat placeholder shapes standing in for a character as unfinished work. A colored circle or block figure on the select screen or in the world fails this check however complete the systems behind it are.

## Prove controls, combat, and smoothness with numbers

- Derive the camera basis before wiring input. Write down the forward and right vectors for the chosen yaw convention, then test joystick right, left, up, and down against screen direction in every camera mode the game offers.

- Test analog movement as well as direction. Confirm a small push walks slowly, a full push runs, and the walk cycle speed follows the actual movement speed without sliding feet.

- Test basic attack facing with fixed cases. Confirm a target in front within range and inside the facing cone is hit, a target to the side or behind is missed, and the game does not silently auto-turn or lock on unless that behavior was designed and stated.

- Check all four combat feedback cases one by one. Cover the player hitting an enemy, the player being hit, the enemy attacking with a readable wind-up that leaves a dodge window, and the enemy being hit with stagger, knockback, and a death reaction.

- Give each feedback case at least two channels. Pair motion with one of a flash, a damage number, a screen effect, hit-stop, or a sound, so a hit never reads as nothing happening.

- Measure frame time on the weakest target you can test, not only a frames-per-second counter. Confirm the adaptive quality tiers change pixel ratio, particles, and effects without rebuilding the scene, and state plainly when real-device smoothness is still unverified.

## Exhaust free routes before paid ones

- Compare the free asset routes first when character quality falls short. Weigh generated art in the requested framing, free or CC0 models with their license and rig retargeting cost, and an upgraded procedural model, and say what each route can and cannot reach.

- Propose a paid model or animation service only after that comparison. State what the payment buys that the free routes do not, so the user chooses with the trade-off in view.

- Audit any third-party skill or asset pack before installing it. Read its scripts, network and credential access, and license, and absorb the method into a skill you write when the pack cannot be verified.

## Verify the package and its labels

- Ship a real app icon at every density the platform needs, including the adaptive icon where the platform uses one. Verify the packaged resources point at it, since a default icon means this part was never done.

- Check the packaged app name in every locale the build ships. Use the exact names the user gave, keep separate-language names separate unless the user asked to combine them, and read the labels back from the built package rather than the source files.

- Check the select screen and heads-up display at a short landscape height and with a display cutout. Confirm no card, title, joystick, or skill button is cropped or overlapping on a small screen.

- Confirm the version code rises, the signing type is stated, and installing over the previous build keeps saved data. Say clearly when a build is a debug-signed test package rather than a release.

- Lead the delivery report with the shortfalls and separate verified from unverified. Name what is still placeholder or below the requested quality first, since code checks, numeric direction tests, and package inspection do not prove touch feel, animation quality, or frame rate on the user's device.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user for a screenshot or a short clip from their device when a basic still fails after a numeric test passes. Their view settles framing, layout, and character likeness faster than another code read.

- Ship one character done to the target quality before multiplying variants. A single approved model and portrait set the bar that the rest can be checked against.
