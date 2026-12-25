# Stay Local

Save the small places you shop in, in 3D. Later, walk through them again in the app and buy from the shop. I call this experiential shopping. It is for small local shops in towns and cities, and the people who visit them.

Idea stage. Nothing sold, no partner signed, and no shop or shopper has tried it yet.

## Links

- Final project report (start here, EN/JA): https://tubaali.github.io/stay-local-jp/report/
- Slides: https://tubaali.github.io/stay-local-jp/
- 3D prototype: https://tubaali.github.io/stay-local-jp/prototype/
- Project history (one page, Fall 2026): https://tubaali.github.io/stay-local-jp/history/

## Build log

- 20 Aug 2026: first sketch, as a pitch deck, inspired by T9 HAKODATE.
- Before 7 Dec: interviews with four people who run local businesses (izakayas, stays, food shops) about Order the Shop, my weekly-build idea. They could do its flyer research themselves. A direct link to their visitors looked more useful, so Stay Local became my final project.
- 7 to 8 Dec: slides and a 3D guest room in Hakodate with made-up makers, as a proposal for a pilot at a small stay.
- 8 Dec: VR controls rebuilt after they were hard to use (tested only in a Quest 3 emulator). Added a Zoom out button. Every item is now a real product with a link to the shop that sells it.
- 8 Dec, small pivot: from one guest room to any small place you shop in (guest rooms, shops, markets, studios, in towns and cities). Added a second demo place, a craft and food shop, and a "My places" gallery. The name Stay Local stays for now.
- Final presentation: mixed to positive. Some said visitors forget a place once they are home. Not solved yet; it is the biggest risk.

## Slides

`index.html`. Nine slides, mostly photos, EN/JA.

- `←` / `→`, space, or swipe to move
- `L` or the button to switch English and 日本語
- Add `?ja` to the URL to open in Japanese, `#4` to open on slide 4

## 3D prototype

`prototype/index.html`. One file, three.js from a CDN, no build step.

- Drag to look around, scroll or pinch to zoom.
- "My places" shows the saved places: Room 203 (a guest room) and Corner shop. Both are made up and built by hand, not scanned.
- Tap a numbered dot or an item to see the real product: maker, story, materials, price and shipping, checked on 8 Dec 2026. The 3D models are simple stand-ins.
- "Buy from ..." opens the product on the shop's own page (its own site or its Rakuten store). The prototype sells nothing itself.
- "Zoom out" (in the item panel, or the floating button) goes back to the whole place.
- "Items here" lists the items in the current place. "Save for later" adds an item to "Saved items", grouped by place, each with its buy link. Saved items are kept only until the page is closed.
- "Add a place" in My places opens a `.glb` file (for example a phone scan from Polycam or Scaniverse) as a new place. Item tags are not added to loaded scans yet.
- AR: shows the place as a small model on a table. Needs Chrome on Android with WebXR. iPhone Safari has no WebXR, so the button is disabled there. Not yet tried on a real phone.
- VR: needs a WebXR headset browser such as Meta Quest. Works with either controller or with bare hands (pinch). Tested only in an emulator so far.
  - Point at a blue number or an item and pull the trigger to open its card. The card has "Save for later" and "Close", and follows you if you turn away.
  - Point at the floor and pull the trigger to move there. Thumbstick left or right turns 30°.
  - Grip closes the card. A or X shows the help panel, which also has "Exit VR".
- Deep links: `?noscan` skips the intro, `?nowelcome` hides the welcome card, `#place=shop` opens a place, `#item=teaset` opens an item, `#items` opens the list, `#places` opens My places.

Of the 15 products, 7 are made in or near Hakodate. The rest come from elsewhere in Hokkaido and Japan. In the demo shop, each Buy button goes to the shop that really sells the item. In real use, it would go to the shop you visited.

## Still open

Who scans each shop and tags its items, how a shop would pay (a fee is planned but not decided), and how to count orders that happen on the shop's own page.

## Photo credits

All from Wikimedia Commons. `hero.jpg`, `market.jpg`, `brick.jpg` and `motomachi.jpg` are in Hakodate. The rest are example photos from elsewhere in Japan.

| File | Photo | Author | License |
|---|---|---|---|
| `img/hero.jpg` | [Aerial view of Hakodate at night](https://commons.wikimedia.org/wiki/File:Aerial_view_of_Hakodate_at_night.jpg) | Fumikas Sagisavas | CC0 |
| `img/market.jpg` | [Hakodate Asaichi, Hokkaido](https://commons.wikimedia.org/wiki/File:Hakodate_Asaichi_Hokkaido_Japan05bs5.jpg) | 663highland | CC BY 2.5 |
| `img/street.jpg` | [Shōtengai of Nakano, interior](https://commons.wikimedia.org/wiki/File:Sh%C5%8Dtengai_of_Nakano_Interior.jpg) | Charlie fong | CC BY-SA 4.0 |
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

`img/prototype.jpg` and `img/prototype-shop.jpg` are screenshots of the prototype. Photos were resized and cropped. CC BY-SA photos stay under CC BY-SA.
