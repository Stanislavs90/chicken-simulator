# Chicken simulator

A 3D chicken game that runs in the browser, built with [three.js](https://threejs.org). Pick a breed, choose hen or rooster, name your chicken, and work your way up from the bottom of the pecking order.

**Play:** https://chicken-simulator.stanislavlabs.com

## The chickens

Rhode Island Red, Leghorn, Barred Rock, Buff Orpington, Silver Wyandotte, Australorp, Silkie and Polish. Each has its own plumage, comb, build and flying ability, and each can be a hen or a rooster.

## Things to do

- Scratch up worms, catch grasshoppers and take a dust bath
- Lay eggs and hatch five chicks that follow you around (hens)
- Crow from somewhere high and call the hens to a snack (roosters)
- Flutter to the top of the haystack and ride a sheep
- Raid the vegetable garden and eat from the sleeping dog's bowl
- Cross the road, and stop a car
- Hide when the hawk comes over
- Win stare-downs until you top the pecking order
- Roost with the flock at dusk

A day lasts about ten minutes.

## Controls

| Key | Action |
|---|---|
| WASD or arrows | Walk |
| Shift | Run |
| Space | Flap (hold to climb) |
| Q | Scratch |
| E | Peck |
| H | Cluck or crow |
| T | Call the hens or chicks over |
| F | Do what the red button says |
| M | Sound on or off |
| Drag / scroll | Look around / zoom |

Phones and tablets get a joystick and buttons.

## How it works

Everything is in `index.html`, with no build step and no image or sound files.

- **Feathers:** instanced feathers laid in overlapping rows, with bars, streaks and lacing drawn in the shader from each breed's colours.
- **Walking:** the head holds still while the body moves under it, then darts forward, and the legs are solved so the hock bends backwards.
- **The flock:** the other chickens wander, scratch, compete for food, run for cover and walk up the ramp to roost at dusk.
- **Ground:** scratching wears a bare patch in the grass where you dig.
- **Sound:** clucks, crowing, peeps, the hawk and the traffic are synthesised with the Web Audio API and placed around you.

three.js 0.170.0 loads from the jsDelivr CDN, so the game needs an internet connection. Progress is saved in the browser.

## Run it locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000.
