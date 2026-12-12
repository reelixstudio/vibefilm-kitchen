# Everyone Turns Green Eventually: the prompts behind the final film
How to read it: each block is one asset that made it into the final cut, in build order. Prompts are verbatim apart from scrubbed IDs. "The man", "the woman" and "the suit man" are three invented characters; "@image_N" means the Nth attached reference, named under Inputs. Credit costs are the quoted draft prices.
## Cast faces (picked: the commuter, the helper, the latecomer)
Model: Nano Banana Pro · 16:9 · about 1 credit each · no reference images (kept fictional on purpose)
Inputs: none
```
LEAD option A — the motion-sick commuter. Ordinary man, early 30s, East Asian American, short neat black hair, clean-shaven, slim, navy bomber jacket over a plain white tee, black backpack on one shoulder. Medium shot from the waist up, slightly tired face. Photoreal candid still, 16:9. Shot on ARRI Alexa 35, 50mm lens, Kodak Vision3 500T, soft overhead fluorescent light, low contrast, natural skin texture with pores, no retouching, natural expression, not posed, plain neutral light-grey backdrop, no text, no logos. Fully fictional person, an ordinary everyday face, not resembling any celebrity.
HELPER option A — the kind stranger who helps. Ordinary woman, early 30s, Korean American, long straight dark hair, cream cable-knit cardigan over a white blouse, canvas tote bag, holding a small plain white tissue packet. Medium shot from the waist up, warm calm half smile. Photoreal candid still, 16:9. Shot on ARRI Alexa 35, 50mm lens, Kodak Vision3 500T, soft overhead fluorescent light, low contrast, natural skin texture with pores, no retouching, natural expression, not posed, plain neutral light-grey backdrop, no text, no logos. Fully fictional person, an ordinary everyday face, not resembling any celebrity.
LAST ARRIVAL option C — cheerful, totally unaware. Office worker, 40s, Japanese American, round tortoiseshell glasses, neat side part, charcoal suit and loosened tie, holding a paper coffee cup with no logo. Medium shot from the waist up, big beaming helpful grin. Photoreal candid still, 16:9. Shot on ARRI Alexa 35, 50mm lens, Kodak Vision3 500T, soft overhead fluorescent light, low contrast, natural skin texture with pores, no retouching, natural expression, not posed, plain neutral light-grey backdrop, no text, no logos. Fully fictional person, an ordinary everyday face, not resembling any celebrity.
```
## Character sheets (3 panels each)
Model: Nano Banana Pro · 16:9 · about 2 credits each
Inputs: the chosen face image for that character. The final man and woman sheets were re-rolled with the suit man's sheet attached as the layout reference, so the two full-body panels face opposite ways.
The same template was used for all three; only the outfit line changes.
```
Character sheet of the exact person in the reference image (same face, same hair, same build, same clothes). ONE single 16:9 image, three frames side by side on a clean neutral light-grey studio background: LEFT frame = full body including legs and shoes, standing, turned three-quarters to the left; MIDDLE frame = full body including legs and shoes, standing, turned three-quarters to the right (the opposite way); RIGHT frame = head-and-shoulders close-up of the face, looking slightly off camera. Wardrobe and colors identical in all three frames. Even soft studio light, photoreal, natural skin texture, no retouching, no text, no labels, no logos. Outfit: <OUTFIT LINE>
```
Outfit lines:
- Man: `navy bomber jacket over a plain white tee, black slim jeans, white low-top sneakers, black backpack on one shoulder. Neutral, slightly tired expression.`
- Woman: `cream cable-knit cardigan over a white blouse, light-wash straight jeans, white sneakers, canvas tote bag on her shoulder, a small plain white tissue packet in one hand. Calm warm half smile.`
- Suit man: `charcoal suit, white shirt, loosened grey tie, black leather shoes, a paper coffee cup with no logo in one hand. Big beaming friendly grin.`
## Train location: door view (crouch height)
Model: Seedream 5.5 · 16:9 · about 1 credit
Inputs: one still of the chosen lime-green train interior (the "same car design" reference)
```
Same train car design as the reference image (black seats with neon lime-green piping, neon lime-green poles and grab handles, lime light strip, brushed steel), but a NEW camera position: wide shot, 16:9, camera at crouching height about one meter off the floor, standing in the aisle and looking STRAIGHT at one side wall of the car, square-on. In frame: a closed double sliding door just left of center with two tall dark windows, the brushed-steel wall panel to its right with one large blank white poster frame at head height, a vertical neon lime-green grab pole and the end of a black seat with lime piping at the right edge, lime hand straps hanging at the top. The floor is NOT visible: the bottom edge of the frame cuts at knee height of a crouching person. Empty, no people. Remove all lettering and logos: no words anywhere, the poster frame is blank white. Photoreal, ARRI Alexa 35, 32mm lens, Kodak Vision3 500T, cool overhead fluorescent light, low contrast, soft film grain.
```
## Opening storyboard frame (start frame of clip A)
Model: Kling Image 4.0 · 16:9 · about 2 credits
Inputs: man sheet, woman sheet, the chest-height train plate
```
Candid film still inside the crowded train car of @image_3 (exact same wall, blank poster frame, lime poles, lime straps, doors on the right, same camera height and angle). Center-left of frame: the man from @image_1 (exact same face, hair, navy bomber jacket, white tee, black jeans), standing, slightly hunched, both hands gripping the black backpack that hangs in front of his waist, head turned a little to his left, eyes drifting up, lips pressed in a tight pout, pale and uneasy. Just to his right and half a step behind him: the woman from @image_2 (exact same face, long black hair, cream cable-knit cardigan, canvas tote), standing, one hand holding a lime hand strap overhead, glancing sideways at him with a flat, neutral face. Left edge of frame: the shoulder and back of an unnamed rider in a grey coat, cut off by the frame, out of focus. Behind them against the wall: two or three ordinary commuters, soft focus, faces not sharp, looking at their phones. Framing: medium-wide, from just above their heads down to mid-thigh, floor not visible. Nobody looks at the camera. Photoreal, ARRI Alexa 35, 35mm lens, Kodak Vision3 500T, cool overhead fluorescent light with a slight cyan-green cast, low contrast, soft film grain, natural skin texture. No text, no logos.
```
(Later board frames were redone as Seedream 5.5 2k at about 1.5 credits each, with the sibling frame that already worked attached "for framing only"; those prompts were not saved.)
## Clip A_v1 (0 to 13 s, the first gag)
Model: Seedance 2.5 · omni reference · 480p draft · 13 s · 16:9 · native audio on · about 39 credits
Inputs: start frame (the opening storyboard frame); man sheet; woman sheet; chest-height train view; three pose-target frames
```
GLOBAL STYLE: photoreal live-action comedy, observational, natural performances, fine film grain, deep focus, everything sharp, no motion blur.
SCENE: a crowded commuter subway car in motion. One continuous locked shot, no cuts.
REFERENCE ROLES: start frame = exact framing, blocking and crowd layout. @image_1 = THE MAN identity sheet. @image_2 = THE WOMAN identity sheet. @image_3 = THE CAR interior. @image_4, @image_5, @image_6 = pose targets for the beats named below.
CHARACTERS: THE MAN (@image_1): navy bomber jacket, white tee, dark trousers, black backpack held low in front by its top handle, short black hair. THE WOMAN (@image_2): cream cable-knit cardigan, white top, light jeans, long dark hair, canvas tote on her shoulder, one hand on an overhead strap. RIDERS: commuters in dark coats who always keep their backs or shoulders to the camera.
LOCATION: exactly @image_3: brushed stainless steel walls, lime-green poles, straps and trim, one blank white poster frame, door with dark windows, ceiling light strips.
FIRST FRAME AND BLOCKING: as the start frame. THE MAN center-left facing the camera in front of the poster, THE WOMAN to his right in profile-three-quarter, riders framing the edges with their backs to the camera.
FORMAT MODE: single continuous take, 13 s, 16:9.
OPTICS AND CAMERA: locked tripod at chest height, square-on to the far wall, 47° horizontal FOV, no movement, no zoom.
ACTION TIMING: 0-2.7s: THE MAN stands very still, tight pout, eyes drifting up, fighting nausea; THE WOMAN glances at him sideways. End: both still. 2.75-3.2s: a sudden wet gag sound "hup", THE MAN's cheeks puff out, shoulders jerk (pose @image_4); THE WOMAN's eyes snap to him; the riders' heads turn toward him, curious, faces still away from camera. End: everyone looking at him. 3.3-4.3s: THE MAN folds forward at the waist, one hand clamped over his mouth. End: hunched. 4.5-5.0s: still hunched, he lifts his free hand in a small apologetic wave to THE WOMAN, sheepish wince (pose @image_5). End: hand lowers. 5.0-9.5s: hunched, breathing through his nose, side-eyeing THE WOMAN; the riders slowly turn back. End: riders settled. 10.0-13.0s: THE MAN straightens, chin up, a forced tight closed-mouth smile at the ceiling, pretending he is fine (pose @image_6); THE WOMAN gives a wary side glance. End: smile held.
PHYSICS: the car sways gently with the rails; hanging lime straps swing slightly; coat hems and the tote shift with each sway; THE MAN's backpack swings a little when he folds.
LIGHTING: cool overhead fluorescent strips, even soft top light, lime reflections on the steel.
AUDIO: steady train hum and rail clatter rhythm throughout; one wet gag "hup" at 2.75s; THE MAN's nose breathing 5-9.5s; no music, no speech.
POSITIVE LOCKS: only THE MAN and THE WOMAN show faces; every rider stays back-to-camera for the whole shot. Exactly two named characters. The camera stays locked for all 13 s. The car interior stays exactly @image_3 throughout. Nothing readable anywhere; the poster stays blank white.
GRADE TARGET: neutral cool daylight-fluorescent, true lime greens, natural skin tones.
```
## Clip B_v2 (13 to 26 s, the build to the retch)
Model: Seedance 2.5 · omni reference · 480p draft · 13 s · 16:9 · about 39 credits
Inputs: start frame = last frame of A; man sheet; woman sheet; chest-height train view. No pose-target frames (they caused an in-clip dissolve).
Prompt text was not saved. Same house format as A, with this beat plan:
``` 13-19.5s: the forced smile holds, then fades; eyes drop; small swallows; silent apologetic glances to the riders (no words). 19.75s: a loud gulp, his eyes widen, he looks at her, she locks eyes; the riders turn (disgust). 21.25s: cheeks puff again, a second gag, hand clamps over his mouth, he leans forward; she leans back with a hand over her mouth; a rider covers his nose. 22-25.5s: rocking, puffed "o" mouth, wide eyes, fighting it. 25.75s: he lunges forward and down out of frame; a loud wet retch starts; she flinches; riders lurch away.
Sound: train hum, gulp at 19.75, gag at 21.25, retch from 25.75.
```
## Clip C_v3 (26 to 31 s, the whip and the drop to the door)
Model: Seedance 2.5 · omni reference · 480p draft · 5 s · 16:9 · about 15 credits
Inputs: start frame = last frame of B; man sheet; woman sheet; chest-height view; door view
Prompt text was not saved. Beat plan and locks:
``` 26-28.5s: fast whip left across the riders recoiling in a wave (backs and shoulders only, no faces), yelps and shuffling, the retch continues. 28.5-29.5s: the camera drops to crouch height at the doors and settles level: he kneels low with his hand at his face; she stands at his right, a hand on his back, looking down with a pained, concerned face. His voice starts softly: "Sorry… sorry…".
Locks: the floor near his face stays out of frame (hints only: a splatter sound, her shoe draws back, a quick nose wrinkle); riders' heads turned away; the camera stays level.
```
## Clip D_v1 (tissues, "I've done it before too")
Model: Seedance 2.5 · omni reference · 480p draft · 13 s · 16:9 · about 39 credits
Inputs: start frame = last frame of C; man sheet; woman sheet; door view
```
GLOBAL STYLE: photoreal live-action comedy, observational, natural understated performances, fine film grain, deep focus, everything sharp, no motion blur.
SCENE: inside a moving commuter subway car, right after THE MAN has been sick off-screen. One continuous locked shot, no cuts, no fades.
REFERENCE ROLES: start frame = exact framing, blocking and the first image of the shot. @image_1 = THE MAN identity sheet. @image_2 = THE WOMAN identity sheet. @image_3 = THE CAR door area interior.
CHARACTERS: THE MAN (@image_1): navy bomber jacket, white tee, dark trousers, short black hair, pale and sweaty. THE WOMAN (@image_2): cream cable-knit cardigan, white top, light jeans, long dark hair, canvas tote on her shoulder, packet of tissues in hand.
LOCATION: exactly @image_3: brushed stainless steel door, lime-green poles and trim, dark door windows, blank white poster frame.
FIRST FRAME AND BLOCKING: as the start frame. THE MAN low on the LEFT, kneeling and folded forward; THE WOMAN crouched beside him on the RIGHT. They stay on these sides for the whole shot.
FORMAT MODE: single continuous take, 13 s, 16:9.
OPTICS AND CAMERA: locked camera at crouch height beside the doors, level, 50° horizontal FOV, no movement, no zoom. The bottom edge of the frame stays at knee height so the floor never shows.
ACTION TIMING: 0-3.5s: THE MAN keeps his head low, face partly in his hands, murmuring to the floor: "Sorry… so sorry…". THE WOMAN shifts closer and gently holds out the tissues. End: tissues held out. 3.5-7.0s: THE MAN looks up at her, embarrassed, and waves ONE hand: "No no, I'll do it, it's dirty!". THE WOMAN keeps a calm small smile, still offering: "It's really fine. I've got plenty." End: tissues still offered. 7.0-13.0s: THE WOMAN laughs warmly and lightly touches his shoulder: "I've actually done it before too." THE MAN hesitates, then takes the tissues with a sheepish, grateful nod, still pale. End: both smiling a little, tissues in his hand.
PHYSICS: the car sways gently with the rails; the tote and cardigan hem shift with each sway; the tissue packet crinkles in their hands.
LIGHTING: cool overhead fluorescent strips, soft even top light, lime reflections on the steel.
AUDIO: steady train hum and rail clatter rhythm throughout; English dialogue exactly as written, quiet and close; THE MAN's voice hoarse and embarrassed, THE WOMAN's voice calm and warm, a soft laugh at 7s; tissue packet crinkle; no music.
POSITIVE LOCKS: only THE MAN and THE WOMAN in frame; nobody looks into the lens; THE MAN stays LEFT, THE WOMAN stays RIGHT; the floor and any mess stay out of frame; the camera stays locked for all 13 s; no text, no subtitles, no captions anywhere; the poster stays blank white.
GRADE TARGET: neutral cool daylight-fluorescent, true lime greens, natural skin tones, a slightly pallid tone on THE MAN.
```
## Clip E_v2 (her smile dies, she catches it)
Model: Seedance 2.5 · omni reference · 480p draft · 14 s · 16:9 · about 42 credits
Inputs: start frame = last frame of D; man sheet; woman sheet; door view
Lesson baked in: an earlier take drew liquid when someone "folds and retches", so her hand stays sealed over her mouth.
```
GLOBAL STYLE: photoreal live-action comedy, observational, natural understated performances, fine film grain, deep focus, everything sharp, no motion blur.
SCENE: inside a moving commuter subway car, seconds after THE WOMAN reassured THE MAN that cleaning up is fine. Then she looks down at his mess on the floor just below the frame, and it starts to get to her. One continuous locked shot, no cuts, no fades.
REFERENCE ROLES: start frame = exact framing, blocking and the first image of the shot. @image_1 = THE MAN identity sheet. @image_2 = THE WOMAN identity sheet. @image_3 = THE CAR door area interior.
CHARACTERS: THE MAN (@image_1): navy bomber jacket, white tee, dark trousers, short black hair, pale, tissues in hand. THE WOMAN (@image_2): cream cable-knit cardigan, white top, light jeans, long dark hair, canvas tote on her shoulder.
LOCATION: exactly @image_3: brushed stainless steel door, lime-green poles and trim, dark door windows, blank white poster frame.
FIRST FRAME AND BLOCKING: as the start frame. THE MAN crouched on the LEFT, THE WOMAN crouched on the RIGHT, close together. They stay on these sides for the whole shot.
FORMAT MODE: single continuous take, 14 s, 16:9.
OPTICS AND CAMERA: locked camera at crouch height beside the doors, level, 50° horizontal FOV, no movement, no zoom. The bottom edge of the frame stays at knee height so the floor never shows.
ACTION TIMING: 0-3.0s: THE WOMAN still smiling warmly says: "Really… it's fine." THE MAN wipes his mouth with a tissue. End: her smile still on. 3.0-8.0s: THE WOMAN's eyes drift down to the floor just below the bottom edge of frame, and she stares at it. Her smile slowly fades, her nose wrinkles, she swallows, one hand slides flat onto her stomach. She glances back at THE MAN and forces a tight polite little smile, then her eyes are pulled back down to the floor and she stares again. Both of her hands stay low; she never raises a hand. End: staring down, lips pressed, pale. 8.0-14.0s: THE MAN notices, leans in and touches her arm: "Oh no… I'm so sorry." THE WOMAN clamps one hand firmly over her mouth, cheeks puffed, and twists her upper body away toward the door, her back half to THE MAN; her shoulders jerk with a heave while her hand stays sealed over her mouth. Through her hand she says a muffled "Sorry…". THE MAN rubs her back, wide-eyed. End: her hand still over her mouth, turned away, shoulders hunched.
PHYSICS: the car sways gently with the rails; the cardigan and tote shift with each sway; her hair swings as she twists away.
LIGHTING: cool overhead fluorescent strips, soft even top light, lime reflections on the steel.
AUDIO: steady train hum and rail clatter rhythm throughout; English dialogue exactly as written, quiet and close; a hard swallow at 5s; a muffled gag behind her hand at about 11s; her muffled "Sorry…"; no music.
POSITIVE LOCKS: only THE MAN and THE WOMAN in frame; nobody looks into the lens; THE MAN stays LEFT, THE WOMAN stays RIGHT; her hand stays over her mouth from 9s to the end; nothing ever comes out of anyone's mouth, no liquid, no vomit, no mess anywhere in frame; the floor stays out of frame; the camera stays locked for all 14 s; no text, no subtitles, no captions anywhere; the poster stays blank white.
GRADE TARGET: neutral cool daylight-fluorescent, true lime greens, natural skin tones, THE WOMAN turning pale.
```
## Clip E tail fix (he catches it from her)
Model: Seedance 2.5 · start and end frame · 480p draft · 4 s · 16:9 · about 12 credits
Inputs: start frame from mid-E; end frame = first frame of F; man and woman sheets
```
GLOBAL STYLE: live-action cinematic subway comedy, naturalistic, handheld-free locked camera, 35 mm film look.
SCENE: subway car by the doors. She has just caught his sickness; now watching her heave sets HIM off again.
REFERENCE ROLES: start image = first frame. End image = last frame (he upright, hand on her back, she folded away toward the door). Character sheets = faces and wardrobe.
CHARACTERS: HIM = man in navy bomber jacket, white tee, holding a tissue. HER = woman in cream cable-knit cardigan and jeans.
PROP: white tissue in his right hand.
LOCATION: stainless subway car wall with lime-green grab rails, crouched at seat height; no floor in frame.
FIRST FRAME AND BLOCKING: he crouches left holding her forearm; she is right, hand clamped over her mouth.
FORMAT MODE: 16:9, one continuous shot.
OPTICS AND CAMERA: locked-off, 35 mm equivalent, 54° horizontal FOV, chest-height, no camera movement.
ACTION TIMING: 0.0–1.0 s she heaves behind her clamped hand and twists away toward the door, muffled "sorry…". 1.0–2.4 s HE catches it: eyes widen, his cheeks puff, he gags, his free hand with the tissue clamps over his own mouth, shoulders jerk once; he swallows hard. 2.4–4.0 s he forces it down, lowers the hand, takes a shaky breath and puts his hand back on her back as she stays folded away toward the door; end state = the end image exactly.
PHYSICS: real body weight; gag = diaphragm jerk and shoulder lift; nothing comes out.
LIGHTING: cool overhead fluorescent car light, soft lime bounce from the rails.
AUDIO: train hum, her muffled heave and "sorry…", his short muffled gag and hard swallow, shaky exhale. No music.
POSITIVE LOCKS: both mouths stay covered by a hand while gagging; nothing leaves anyone's mouth; nobody looks at the lens; faces match the sheets; frame ends exactly on the end image.
GRADE TARGET: cool steel greys, lime-green accents, soft contrast, matches the rest of the film.
```
## Clip F_v1 (the latecomer walks in)
Model: Seedance 2.5 · omni reference · 480p draft · 10 s · 16:9 · about 42 credits
Inputs: start frame = last frame of E; man, woman and suit-man sheets; door view
Prompt text was not saved. Beat plan from the shot plan and storyboard:
```
The latecomer (charcoal suit, glasses, coffee cup) walks in from the left, beaming, clueless: "Hey! Is everyone OK?" The man and woman look up at him in silent horror; they know he is next. His smile holds one beat too long; he checks on them, stares, acting fine with puffed cheeks; then all three cover their mouths and gag.
Locks: locked camera, floor out of frame, nothing comes out of anyone's mouth, only the three named characters show faces.
```
## Clip G_v1 (false relief, then the lurch)
Model: Seedance 2.5 · omni reference · 480p draft · 10 s · 16:9 · about 30 credits
Inputs: start frame = last frame of F; the three sheets; door view
Prompt text was not saved. Beat plan:
```
All three recover and wipe their mouths and share a tired, relieved laugh; the latecomer lifts his coffee: "We're okay!" The train lurches hard, everyone sways, faces freeze with puffed cheeks.
Locks: locked camera, floor out of frame, nothing visible comes out.
```
## Clip G tail fix (all three go at once)
Model: Seedance 2.5 · start frame · 480p draft · 5 s · 16:9 · about 15 credits
Inputs: start frame from the frozen puffed-cheek frame of G; the three sheets
```
GLOBAL STYLE: live-action cinematic subway comedy, naturalistic, locked camera, 35 mm film look.
SCENE: the false-relief ending. The train just lurched; all three freeze with puffed cheeks, then all three are sick at once.
REFERENCE ROLES: start image = first frame. Character sheets = faces and wardrobe.
CHARACTERS: SUIT = older man with glasses, grey suit, paper coffee cup, left. HIM = man in navy bomber jacket, center. HER = woman in cream cable-knit cardigan, right, by the door.
PROP: paper coffee cup in the suit man's hand.
LOCATION: stainless subway car wall with lime-green grab rails, crouched at seat height; no floor in frame.
FIRST FRAME AND BLOCKING: all three crouched in a row, cheeks puffed, frozen.
FORMAT MODE: 16:9, one continuous shot.
OPTICS AND CAMERA: locked-off, 35 mm equivalent, 54° horizontal FOV, chest-height, no camera movement.
ACTION TIMING: 0.0–0.6 s frozen, cheeks puffed, eyes wide. 0.6–1.4 s all three lurch forward at the same moment, hands NOT on their mouths: SUIT and HIM fold deep down, heads dropping low toward their knees and below the bottom of frame so the backs of their heads and shoulders face camera and their faces are fully hidden; HER twists away and buries her head toward the door, face hidden. 1.4–5.0 s three big synchronized heaves: backs arch, shoulders jerk up and down, the suit man's coffee cup sloshes in his hand; heads stay down the whole time, faces never shown.
PHYSICS: full-body retching: diaphragm jerks, shoulders and backs heave in rhythm, real weight.
LIGHTING: cool overhead fluorescent car light, soft lime bounce from the rails.
AUDIO: train hum, three loud overlapping retching heaves, coughs. No music.
POSITIVE LOCKS: heads stay down below the frame edge or turned fully away; faces of HIM and SUIT are hidden for the whole action; whatever they bring up stays out of frame below; nobody looks at the lens; wardrobe matches the sheets.
GRADE TARGET: cool steel greys, lime-green accents, soft contrast, matches the rest of the film.
```
## End card: title frame
Model: Seedream 5.5 · 2k · 16:9 · about 1.5 credits
Inputs: a heavily blurred last frame of the film as the background
```
Glossy, wobbly 3D lime-green jelly letters, slightly squished and queasy-looking, like they might wobble over, floating centered over the blurred subway background. Soft studio reflections, gentle drop shadow. "EVENTUALLY" smaller on a second line. Text exactly: EVERYONE TURNS GREEN EVENTUALLY. No faces, no extra words. Use the reference image as the exact blurred background, keep its colors and blur.
```
## End card: title animation
Model: Seedance 2.5 · start frame (blurred background) + end frame (title frame) · 480p draft · 5 s · no audio · about 15 credits
```
Locked camera, no camera movement. The background stays the same soft, blurred subway car from the first frame the whole time; nothing in the background moves or sharpens, no faces appear.
0.0–0.6 s: just the blurred background, still.
0.6–2.8 s: glossy lime-green 3D jelly letters drop in one at a time from above, left to right — E-V-E-R-Y-O-N-E, then T-U-R-N-S, then G-R-E-E-N — each letter plops down, squashes on landing and springs back with a wet wobble.
2.8–3.6 s: the smaller word EVENTUALLY slides up from below and plops into place under them.
3.6–5.0 s: all letters jiggle gently and sway together left and right like a moving train car, a little queasy, then settle exactly into the final frame.
Spell every word exactly: EVERYONE TURNS GREEN / EVENTUALLY. No other text, no logos. Soft studio reflections on the jelly, gentle drop shadow on the blur. End exactly on the last frame image.
```
## End card: survivors on the bench
Model: Seedance 2.5 · 480p draft · 5 s · about 15 credits
Inputs: start frame (three survivors on a bench, from Seedream 5.5); man, woman, suit-man sheets
```
GLOBAL STYLE: live-action cinematic subway comedy, naturalistic, locked camera, 35 mm film look.
SCENE: the aftermath. All three survivors sit side by side on the subway bench, wrecked, pale and drained, riding on in silence.
REFERENCE ROLES: start image = first frame and exact composition. @image_1 = HIM identity sheet. @image_2 = HER identity sheet. @image_3 = SUIT identity sheet.
CHARACTERS: SUIT = older man with glasses, grey suit, paper coffee cup, left. HIM = man in navy bomber jacket, white tee, center, tissue in hand. HER = woman in cream cable-knit cardigan, right.
PROP: paper coffee cup (suit), crumpled tissue (him).
LOCATION: subway car interior, bench along the wall, lime-green grab rails and hand straps overhead.
FIRST FRAME AND BLOCKING: the start image exactly: three in a row on the bench, slumped.
FORMAT MODE: 16:9, one continuous shot.
OPTICS AND CAMERA: locked-off, 35 mm equivalent, 54° horizontal FOV, seated eye height, no camera movement; hand straps sway gently with the train.
ACTION TIMING: 0.0–1.5 s all three sit slumped, swaying slightly with the train, staring ahead, exhausted. 1.5–3.0 s SUIT slowly looks down into his coffee cup, grimaces, and quietly sets it on the bench away from him; HIM dabs his mouth with the tissue and lets his head fall back against the window. 3.0–5.0 s HER lets out a long, shaky exhale and closes her eyes; all three sink lower, swaying together with the train, silent.
PHYSICS: real body weight, slack posture, gentle train sway moves all three together.
LIGHTING: cool overhead fluorescent car light, soft lime bounce from the rails.
AUDIO: steady train hum and rail clatter, the cup set down, one long exhale. No music, no dialogue.
POSITIVE LOCKS: all three stay seated in the same places as the start image; faces match the sheets; eyes look ahead or down, nobody looks at the lens; nothing leaves anyone's mouth; no floor mess shown.
GRADE TARGET: cool steel greys, lime-green accents, soft contrast, matches the rest of the film.
```
## Sound
Not generated from a saved prompt. The final mix used a licensed comedy pizzicato track plus generated sound effects (subway rumble loop, crowd murmur, a muffled station announcement, a three-note station chime, a cartoon retch, a wet cough, two gurgles, door close, train arrival), laid on the beat in the edit. Voices were re-recorded with a text-to-speech voice tool in a later version.