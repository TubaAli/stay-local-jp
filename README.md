# Stay Local Japan

Small stays fill their guest rooms with goods from nearby makers: tableware, sweets, sake, cushions, bedding, lamps, art. Guests use them during the stay, tap an item to read its story, and can have it shipped home. The stay gets a share of each sale. Makers ship only after an order.

## Links

- Slides: https://tubaali.github.io/stay-local-jp/
- 3D room prototype: https://tubaali.github.io/stay-local-jp/prototype/
- Project history (one page, Fall 2026): https://tubaali.github.io/stay-local-jp/history/

## Slides

`index.html`. Eight slides, mostly photos, EN/JA.

- `←` / `→`, space, or swipe to move
- `L` or the button to switch English and 日本語
- Add `?ja` to the URL to open in Japanese, `#4` to open on slide 4

## 3D room prototype

`prototype/index.html`. One file, three.js from a CDN, no build step.

- Drag to look around, scroll or pinch to zoom.
- Tap a numbered dot or an item to see its maker, story, materials, price and shipping note.
- "Items in this room" lists everything. "Ship-home list" collects picks. Checkout is a demo and places no order.
- "Load a room scan" opens a `.glb` file (for example a phone scan exported from Polycam or Scaniverse) in place of the demo room. Item tags are not added to loaded scans yet.
- AR: shows the room as a small model on a table. Needs Chrome on Android with WebXR. iPhone Safari has no WebXR, so the button is disabled there.
- VR: needs a WebXR headset browser such as Meta Quest. Works with either controller or with bare hands (pinch).
  - Point at a blue number or an item and pull the trigger to open its card. The card has "Add to ship-home list" and "Close", and follows you if you turn away.
  - Point at the floor and pull the trigger to move there. Thumbstick left or right turns 30°.
  - Grip closes the card. A or X shows the help panel, which also has "Exit VR".
- Deep links: `?noscan` skips the intro, `#item=teaset` opens an item, `#items` opens the list.

The room is hand-built, not a real scan. All makers, stories and prices are made-up samples and are labeled that way in the app.

## Status

Idea stage. Nothing sold, no partners signed. The deck is a proposal for a pilot at [T9 HAKODATE](https://t9-hakodate.jp/) (a 5-room stay in a 1920 building in Hakodate) with local makers. Still open: the stay's share per sale, who covers breakage or loss, and a real contact address.

## Photo credits

All from Wikimedia Commons. Only the first, `brick.jpg` and `motomachi.jpg` are in Hakodate. The rest are example photos from elsewhere in Japan.

| File | Photo | Author | License |
|---|---|---|---|
| `img/hero.jpg` | [Aerial view of Hakodate at night](https://commons.wikimedia.org/wiki/File:Aerial_view_of_Hakodate_at_night.jpg) | Fumikas Sagisavas | CC0 |
| `img/hands.jpg` | [Japanese wheel pottery workshop 02](https://commons.wikimedia.org/wiki/File:Japanese_wheel_pottery_workshop_02.jpg) | Lodz Design | CC BY 2.0 |
| `img/potter.jpg` | [Japanese wheel pottery workshop](https://commons.wikimedia.org/wiki/File:Japanese_wheel_pottery_workshop.jpg) | Lodz Design | CC BY 2.0 |
| `img/tea.jpg` | [Shizuoka bancha, second infusion](https://commons.wikimedia.org/wiki/File:Shizuoka_bancha_-_second_infusion.jpg) | Difference engine | CC BY-SA 4.0 |
| `img/sake.jpg` | [Japanese sake bottles and glasses](https://commons.wikimedia.org/wiki/File:Japanese_sake_bottles_and_glasses.jpg) | Culture Japon | CC BY-SA 4.0 |
| `img/wagashi.jpg` | [Wagashi closeup 14](https://commons.wikimedia.org/wiki/File:Wagashi_closeup_14.jpg) | Douglas Perkins | CC0 |
| `img/weaver.jpg` | [Iyo-Kasuri Museum 3, Matsuyama](https://commons.wikimedia.org/wiki/File:Iyo-Kasuri-Museum_3(Matsuyama_City).JPG) | Jyo81 | CC BY 3.0 |
| `img/indigo.jpg` | [Iyo-Kasuri 1, Matsuyama](https://commons.wikimedia.org/wiki/File:Iyo-Kasuri_1_(Matsuyama_City).JPG) | Jyo81 | CC BY 3.0 |
| `img/room.jpg` | [Rakusui-en, Ayame no Ma, Fukuoka](https://commons.wikimedia.org/wiki/File:Rakusui-en_the_Ayame_no_Ma_and_the_roji_Hakata-ku_Fukuoka_20241121.jpg) | Hirho | CC BY-SA 4.0 |
| `img/brick.jpg` | [Kanemori Red Brick Warehouse](https://commons.wikimedia.org/wiki/File:Kanemori_Red_Brick_Warehouse.jpg) | OraMAAG | CC BY 4.0 |
| `img/motomachi.jpg` | [Motomachi Catholic Church, Hakodate](https://commons.wikimedia.org/wiki/File:Motomachi_Catholic_Church_in_Hakodate_Hokkaido_Japan01n.jpg) | 663highland | CC BY 2.5 |

`img/prototype.jpg` is a screenshot of the prototype. Photos were resized and cropped. CC BY-SA photos stay under CC BY-SA.
