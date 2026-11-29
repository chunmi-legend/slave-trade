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

## 만드는 순서 (쉽게)

### 한눈에 보기

| 장면 | 방법 |
|---|---|
| ① 리버풀 항구, ③ 보니 항구 (항해사가 두 번 나옴) | **사진 2단계 + 영상** (아래 1~4단계) |
| ② 화물칸, ④ 중간 항로, ⑤ 클라크슨 (한 번만 나옴) | **프롬프트만 넣고 바로 영상** |

같은 사람이 두 장면에 나오면 얼굴이 달라지기 쉽습니다. 그래서 ①③만 사진을 먼저 만들어 얼굴을 고정합니다.

### ①③ 장면 만드는 법

**1단계. 항해사 얼굴 사진 만들기 (나노바나나)**

아래 "인물 기준 사진"의 항해사 프롬프트를 나노바나나에 넣어 얼굴 사진을 한 장 만듭니다. 마음에 드는 얼굴이 나올 때까지 다시 뽑고, 저장해 둡니다.

**2단계. 영상의 첫 화면 사진 만들기 (나노바나나)**

1단계 사진을 첨부하고 아래처럼 요청합니다. ①은 리버풀 항구, ③은 보니 강입니다.

①용:
```
Using the man in the attached photo, create a photorealistic first-person view image:
he stands on a busy Liverpool dock in 1788, facing the camera and looking slightly down
at the viewer. Tall wooden sailing ship behind him, sailors hauling barrels, seagulls.
35mm film look, no text.
```

③용:
```
Using the man in the attached photo, create a photorealistic first-person view image:
he stands on the deck of a wooden sailing ship anchored in a wide West African river lined
with mangroves in 1788, humid haze, facing the camera with an irritated look.
35mm film look, no text.
```

사진 단계에서 깃발, 옷차림, 배 모양이 시대에 맞는지 확인하세요. 영상보다 사진에서 고치기가 훨씬 쉽습니다.

**3단계. 영상 만들기 (Flow 또는 Gemini 앱)**

- Flow: **Frames to Video**를 고르고, 2단계 사진을 첨부합니다.
- Gemini 앱: 2단계 사진을 첨부합니다. 첨부한 사진이 영상의 첫 장면이 됩니다.

그다음 아래 "장면별 영상 프롬프트"에서 **공통 문장 + 그 장면의 문장**을 붙여 넣고 만듭니다.

**4단계. 저장하고 올리기**

`thomas-1.mp4`, `thomas-3.mp4`라는 이름으로 이 폴더에 올립니다.

### ②④⑤ 장면 만드는 법

사진 없이, "장면별 영상 프롬프트"의 **공통 문장 + 그 장면의 문장**을 그대로 넣고 만들면 됩니다.

### 꼭 알아 둘 점: 사진을 넣는 두 가지 방식

Flow에서 사진을 넣는 방식은 두 가지입니다. 메뉴 이름은 업데이트에 따라 조금 다를 수 있습니다.

| 방식 | 사진이 하는 일 | 넣어야 할 사진 |
|---|---|---|
| **Frames to Video** (첫 장면으로) | 사진이 **영상의 첫 화면** 그대로 쓰이고, 거기서부터 움직임 | 배경까지 다 담긴 **장면 사진** (2단계 사진) |
| **Ingredients to Video** (재료로) | 사진 속 **사람을 기억해서** 새 장면에 등장시킴 | **얼굴 사진** (1단계 사진) |

얼굴만 있는 증명사진을 Frames to Video에 넣으면 영상이 그 증명사진에서 시작해 버립니다. 그래서 이 안내서는 **2단계에서 장면 사진을 만들어 Frames to Video에 넣는 방법**을 추천합니다. 한 단계가 더 있지만 얼굴과 배경을 미리 확정할 수 있어 가장 확실합니다.

Ingredients to Video에 1단계 얼굴 사진을 넣고 프롬프트만 써도 됩니다. 한 번에 끝나지만, 얼굴이 조금씩 달라질 수 있습니다. 일부 모델(Quality)에서는 이 기능이 안 될 수 있으니, 그럴 때는 Fast나 Lite 모델을 고르세요.

## 인물 기준 사진 (나노바나나 프로)

항해사는 장면 ①③에 나옵니다. 선장과 클라크슨은 한 번씩만 나오므로 기준 사진 없이 만들어도 괜찮지만, 얼굴을 미리 정해 두고 싶으면 아래 프롬프트를 쓰세요.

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

## 추가 영상: 갈래 영상과 배드 엔딩

선택에 따라 다른 영상이 나오는 장면입니다. 파일이 없으면 영상 없이 넘어가거나 배드 엔딩 글만 나오므로, 하나씩 천천히 만들어도 됩니다.

| 파일 | 언제 나오나 | 내용 |
|---|---|---|
| `thomas-3-water.mp4` | ③에서 "물을 더 나눠 준다"를 골랐을 때 | 물을 받은 사람이 토머스를 바라보고, 항해사가 소리친다. 끝나면 ④로 이어짐 |
| `thomas-3-obey.mp4` (예전 이름 `thomas-bad-3.mp4`) | ③에서 "시킨 일만 하고 고개를 돌린다"를 골랐을 때 | 항해사가 "잘했다, 시키는 대로만 하면…"이라고 칭찬한다. 끝나면 전환 카드 뒤 ④로 이어짐 |
| `thomas-bad-5.mp4` | ⑤에서 "입을 다문다"를 골랐을 때 | **배드 엔딩 No. 01: 침묵.** 끝나면 "처음부터 다시" |

배드 엔딩은 토머스가 **결과를 바꿀 수 있었는데도 침묵한 선택**(⑤ 증언을 거부함) 하나뿐입니다. ③의 "시킨 일만 한다"는 그 시대 선원 대부분이 그랬던 선택이라 배드 엔딩으로 두지 않고, 그 선택이 노예무역을 굴러가게 했다는 결과만 보여 준 뒤 이야기를 이어 갑니다. (학생 피드백: 시킨 대로 했는데 배드 엔딩이 나오는 것이 이해되지 않는다) 배드 엔딩 글에는 "대부분의 선원도 그랬다"는 역사적 사실을 함께 적어, 한 사람의 잘못이 아니라 수많은 사람의 침묵으로 노예무역이 굴러갔음을 보여 줍니다.

### `thomas-3-water.mp4` (③과 같은 항해사 첫 화면 사진을 쓰면 좋아요)
```
Historical reconstruction for a school history museum. First-person point of view on the deck of
the same wooden ship anchored in a West African river with mangroves, humid haze. Adult African
men and women in shackles sit on the deck. Only a wooden water ladle enters the frame from the
camera's position; an adult African woman takes a sip, then lifts her head and looks quietly into
the camera with dignity. After a moment the first mate's voice shouts from off-screen in English:
"Enough! Get back to work!" Somber, non-graphic, no injuries. About 8 seconds, no text on screen.
```
자막: 그만해! 일이나 하라고!

### `thomas-3-obey.mp4` (예전 이름 `thomas-bad-3.mp4`)
```
First-person point of view from the rail of the same wooden ship at dusk. The ship is setting
sail; the mangrove coast of the West African river slowly recedes. Sailors haul ropes, muffled
sounds come from below deck through a grating. The first mate steps next to the camera, pats the
viewer's shoulder off-screen and says calmly in English: "Good lad. Do as you're told and you'll
do well on this ship." Somber mood, non-graphic. About 8 seconds, no text on screen.
```
자막: 잘했다. 시키는 대로만 하면 이 배에서 잘 지낼 거다.

### `thomas-bad-5.mp4` (⑤와 같은 클라크슨이 나오게 해 주세요)
```
A grey morning on a Liverpool dock in the 1790s, first-person point of view. Behind, another
wooden sailing ship is being loaded with cargo for Africa. Thomas Clarkson (tall, reddish hair,
dark coat, white cravat) closes his small notebook, looks into the camera with quiet
disappointment and says in English: "Then I'll find someone who will speak." He turns and walks
away into the crowd. About 6-8 seconds, no text on screen.
```
자막: 그럼 말해 줄 다른 사람을 찾아보겠습니다.

올리면 대사 시간에 맞춰 자막을 고치겠습니다.

### 사진 없이 프롬프트만으로 만들 때 (배드 엔딩 두 편)

같은 인물의 얼굴이 크게 나오면 앞 장면과 다른 사람처럼 보일 수 있습니다. 사진 없이 만들 때는 **얼굴을 보여 주지 않는 아래 프롬프트**를 쓰세요. 얼굴을 맞추고 싶으면 `ref/` 폴더의 기준 사진을 넣으면 됩니다.
- `ref/mate.jpg`: ③ 영상에서 뽑은 항해사
- `ref/clarkson.jpg`: ⑤ 영상에서 뽑은 클라크슨

**`thomas-3-obey.mp4` (항해사는 목소리만)**
```
First-person point of view from the rail of a wooden sailing ship at dusk, 1788. The ship is
setting sail; the mangrove coast of a wide West African river slowly recedes into the haze.
Sailors in linen shirts haul ropes in the background, muffled sounds come from below deck
through a wooden grating. From just off-screen beside the camera, a gruff man's voice says
calmly in English: "Good lad. Do as you're told and you'll do well on this ship."
No one looks at the camera. Somber, non-graphic. About 8 seconds, no text on screen.
```

**`thomas-bad-5.mp4` (클라크슨은 뒷모습)**
```
A grey morning on a Liverpool dock in the 1790s, first-person point of view. A wooden sailing
ship is being loaded with cargo for Africa. A tall young gentleman in a dark frock coat, seen
from behind, closes a small notebook and says over his shoulder in English, in a disappointed
voice: "Then I'll find someone who will speak." He walks away into the crowd of dock workers
without turning around. About 6-8 seconds, no text on screen.
```
