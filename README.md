# After Hours

A furniture store you can visit after it closes. Twelve pieces of furniture have learned to walk by falling over.

Nobody animated them. Each piece has hinges at the hip and the knee, a small trained network drives every joint, and the physics runs live in the page.

## Open it

The page needs a web server, because browsers do not load its files from a folder.

```
npx serve .
```

Then open the address it prints. Any static web host works too, also in a subfolder. Nothing is loaded from another site.

## What you can do

- **Rewind training**: move the slider back and the chair forgets how to walk. Moving it changes the network, not an animation.
- **Book +**, **Tilt**, **Nudge**: load it, tilt the floor, or give it a shove.
- **Wake them all**: all twelve go down the aisle. **Shop lights** ends the night.
- **Build your own**: choose three to six legs, pull the seat longer, pick a finish, set it down, and it walks off. Its networks were never trained on that piece.

## What is inside

| Files | What they are |
| --- | --- |
| `index.html`, `*.js` | the page, built from our TypeScript and three.js |
| `mujoco.wasm` | the physics, MuJoCo |
| `bodies/` | the body of each piece for the physics |
| `looks/` | the shape of each piece |
| `furniture-policies/`, `unseen-policies/` | the trained networks, and the ones saved while they were learning |
| `aisle.bin`, `shelf.bin`, `window.bin` | the bounced light, worked out beforehand |

Made by ReplayMakes. This content was made with AI. The software by others is listed in `THIRD-PARTY.md`.
