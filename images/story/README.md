# 토머스 이야기 실사 영상 만드는 법

"이야기 따라가기"의 **토머스** 다섯 장면을 실사 인터랙티브 영상으로 바꿉니다.

## 영상 규칙
- **1인칭 시점:** 화면이 곧 토머스의 눈입니다. 토머스는 화면에 나오지 않고, 어른 등장인물들이 카메라를 보며 말을 겁니다.
- **영어 대사와 한국어 자막:** 대사는 영어로 하고, 한국어 자막은 사이트가 띄웁니다. 영상에 글자를 넣지 마세요.
- **선택지는 영상 뒤에:** 영상이 끝나면 선택지가 나타납니다. 학생은 "건너뛰고 선택하기"를 눌러 바로 넘어갈 수도 있습니다.

## 파일 이름

이 폴더에 아래 이름으로 올리면 바로 나옵니다. 없는 장면은 지금처럼 글로만 나옵니다.

| 파일 | 장면 | 말하는 사람 |
|---|---|---|
| `thomas-1.mp4` | 리버풀 항구, 1788년 봄 | 일꾼을 모으는 항해사 |
| `thomas-2.mp4` | 희망호의 화물칸 | 늙은 선원 |
| `thomas-3.mp4` | 서아프리카 보니 항구 | 항해사 |
| `thomas-4.mp4` | 중간 항로 | 선장 |
| `thomas-5.mp4` | 다시 리버풀, 1789년 | 토머스 클라크슨 |

## 먼저: 인물 기준 사진 (나노바나나 프로)

항해사는 장면 ①③에 나오고, 같은 배가 ②③④에 나옵니다. 먼저 기준 사진을 만들어 두고, Flow의 **Ingredients to Video**나 **Frames to Video**에 함께 넣으면 장면이 달라져도 같은 사람, 같은 배로 보입니다.

**항해사 (장면 ①③)**
```
Photorealistic portrait, 1788 Liverpool. A weathered English merchant ship's first mate in his
forties, sunburnt face, short dark beard, wearing a faded blue wool jacket, linen shirt, neck
scarf and a black tricorn hat. Natural daylight, 35mm film look, neutral background.
```

**선장 (장면 ④)**
```
Photorealistic portrait, 1788. A stern English merchant ship captain in his fifties, clean-shaven,
grey hair tied back, dark blue long coat with brass buttons, white cravat, tricorn hat.
Overcast sea light, 35mm film look.
```

**토머스 클라크슨 (장면 ⑤)**
```
Photorealistic portrait, 1789 England. A tall English gentleman in his late twenties with reddish
hair, earnest face, dark frock coat, white cravat, holding a small notebook. Warm candlelight in
a tavern, 35mm film look.
```

## 장면별 영상 프롬프트

모든 장면에 공통으로 붙일 문장:
```
Photorealistic historical film, 1788, 35mm film look, natural light. First-person point of view:
the camera is the eyes of the viewer, the viewer is never visible, no hands in frame.
The character speaks directly into the camera in English with a northern English accent.
No text, no subtitles on screen. About 8 seconds.
```

**① 리버풀 항구 (`thomas-1.mp4`)**
```
A busy Liverpool dock in spring 1788, tall wooden sailing ship moored behind, sailors hauling
barrels, seagulls. The first mate walks up to the camera, looks down at the viewer and says:
"Looking for work, lad? The Hope sails for Africa on the next tide."
He pauses, then says: "Good wages when we're home. Can you haul a rope?"
```
자막: 일자리 찾나, 꼬마? '희망호'가 다음 물때에 아프리카로 떠난다. / 돌아오면 임금도 두둑하지. 밧줄은 당길 줄 아나?

**② 희망호의 화물칸 (`thomas-2.mp4`)**
```
The dim cargo hold of an 18th-century wooden ship. Bales of patterned Indian cloth and crates of
muskets are stacked at the back. In front, carpenters hammer low wooden shelves built in tiers,
so close together a person could not sit up between them. An old grey-bearded sailor taps the
low beam above the camera and says: "Mind your head down here, boy."
He nods at the carpenters: "They're building the shelves for the passage home."
```
자막: 여기선 머리 조심해라, 꼬마. / 목수들이 돌아가는 뱃길에 쓸 선반을 짜고 있다.

**③ 보니 항구 (`thomas-3.mp4`)**
```
Historical reconstruction for a school history museum. Deck of the same ship anchored in a wide
West African river lined with mangroves, humid haze. In the background, canoes bring adult
African men and women in shackles alongside the ship; their faces are tired and dignified.
The first mate turns sharply to the camera and says: "Don't just stand there gawking!"
Then: "Fetch the water bucket and get back to work."
Somber, non-graphic, no injuries, no blood.
```
자막: 멍하니 서 있지 마라! / 물통 가져오고 일이나 해.

**④ 중간 항로 (`thomas-4.mp4`)**
```
Deck of the same ship in the middle of the grey Atlantic, heavy swell, overcast sky. A sick
sailor coughs, leaning against the rail. Muffled sounds come from below through a wooden grating.
The captain stands before the camera and says coldly: "Keep them below, I said."
Then: "Every day we lose is money lost."
Somber, non-graphic.
```
자막: 아래에 가둬 두라고 했다. / 하루 늦을 때마다 돈이 날아간다.

**⑤ 다시 리버풀 (`thomas-5.mp4`)**
```
A dim Liverpool dockside tavern in 1789, candlelight, sailors drinking in the background.
Thomas Clarkson sits across the table from the camera, opens his notebook and says politely:
"My name is Thomas Clarkson."
Then, leaning forward: "I'm told you sailed on the Hope. Will you tell me what you saw?"
```
자막: 제 이름은 토머스 클라크슨입니다. / 희망호를 타셨다고 들었어요. 보신 것을 말씀해 주시겠어요?

## 주의할 점
- **아이를 화면에 넣지 마세요.** 토머스는 열다섯 살이라 화면에 나오지 않게 했습니다(1인칭 시점). ③에 나오는 끌려온 사람들도 모두 성인으로 만들어야 생성이 거절되지 않습니다. 이야기 본문에 나오는 열두 살 아이는 영상에 넣지 않고 글로만 남겨 둡니다.
- **대사가 달라져도 괜찮습니다.** AI가 대사를 조금 바꾸거나 시간이 달라지면, 영상을 올린 뒤 알려 주세요. 자막 문장과 시간을 맞춰 고치겠습니다. 자막은 `index.html`의 토머스 장면 `subs`에 있습니다.
- **고증 점검:** 1801년 이전의 영국 깃발, 증기선이나 굴뚝 없는 나무 범선, 시대에 맞는 옷인지 확인하세요. 인트로 안내서(`images/intro/README.md`)의 점검표를 그대로 쓰면 됩니다.
- **AI 표시:** 영상 왼쪽 위에 "AI로 생성한 영상입니다." 표시가 자동으로 나옵니다.
