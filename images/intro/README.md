# 인트로 영상 만드는 법

이 폴더에 `intro.mp4`를 올리면, 학생이 사이트에 처음 들어왔을 때 영상이 자동으로 재생됩니다.

- 파일이 없으면 인트로는 나타나지 않고, 바로 홈 화면이 보입니다.
- 홈 화면으로 들어오거나 새로고침할 때마다 재생됩니다. 소리는 켜진 채 시작합니다(브라우저가 막으면 화면을 처음 누를 때 켜집니다).
- 홈 화면 맨 아래의 "인트로 영상 다시 보기"로 다시 볼 수 있습니다.
- 학생은 언제든 "건너뛰기"를 누르거나 Esc 키로 넘길 수 있습니다.

## 전체 흐름 (약 20초 + 마지막 장면 6초)

지금 올라간 `intro.mp4`는 Gemini(Veo)로 만든 10초짜리 장면 세 개(`gemini_generated_video_*.mp4`)를 잘라 이어 붙인 것입니다. 리버풀 0.3~6.3초, 보니 1.5~9.5초, 화물칸 1.5~9.5초를 썼습니다. 화물칸 장면은 처음 만든 영상(`7a5849d5`)이 실제보다 넓고 편안해 보여, 비좁은 선반과 사슬을 강조한 새 영상(`dc98495b`)으로 바꿨습니다.

| 시간 | 장면 | 화면에 나오는 자막 (사이트가 자동으로 띄움) |
|---|---|---|
| 0 ~ 6초 | ① 1780년대 리버풀 항구: 활기차게 화물을 싣는 선원들 | 1780년대, 영국 리버풀 항구. 배에 옷감과 총, 놋쇠 고리가 실립니다. |
| 6 ~ 13초 | ② 서아프리카 보니 강 하구: 카누로 실려 와 노예선에 오르는 사람들 | 서아프리카 보니 강 하구. 그 물건들은 사람과 맞바뀌었습니다. |
| 13 ~ 20초 | ③ 노예선 화물칸 안: 선반에 빽빽하게 눕혀진 사람들, 한 여성의 눈 | 배의 장부에 이 사람들은 "화물"로 적혔습니다. |
| 영상이 끝난 뒤 | 실제 사료: 브룩스호 도면(1789) + 마지막 문장 | 사이트가 자동으로 보여 줌 (영상에 넣지 않아도 됨) |

- 장면은 사이트의 '토머스'와 '아다' 이야기와 같은 시대, 같은 뱃길(리버풀 → 보니)로 맞췄습니다.
- 자막은 영상에 넣지 마세요. 사이트가 시간에 맞춰 띄웁니다.
- 영상 길이가 달라지면 `index.html`의 `INTRO.captions`에서 초를 고치면 됩니다.

## 장면별 프롬프트 (영어로 넣는 편이 결과가 좋아요)

대부분의 AI 영상 도구(Sora, Veo, Kling, Runway 등)는 한 번에 5~8초를 만듭니다. 장면 세 개를 따로 만든 뒤 이어 붙이세요.

**모든 장면에 공통으로 붙일 문장**

```
Photorealistic historical film, 1780s, shot on 35mm film, natural light, muted earthy colors,
handheld documentary camera, no text, no subtitles, no modern objects.
```

**① 리버풀 항구 (5~6초)**

```
A busy 18th-century Liverpool dock at dawn, 1785. A three-masted wooden merchant ship is moored
at a stone quay. Sailors in loose linen shirts, waistcoats and tricorn or knitted caps shout and
haul cargo aboard with ropes and wooden pulleys: bolts of patterned Indian cotton cloth, wooden
crates of flintlock muskets, barrels of brandy, and baskets of brass bracelets (manillas).
Seagulls, wet cobblestones, horse-drawn carts, smoke from chimneys. Lively, noisy, prosperous
atmosphere. Slow dolly shot along the quay toward the ship.
```

**② 보니 강 하구 (5~6초)**

```
A wide river mouth in West Africa lined with mangroves, 1785, humid haze. The same three-masted
ship lies at anchor. Large dugout canoes paddled by local boatmen bring African men and women
to the ship (adults only). The men are shackled in pairs at the ankles; their faces show fear, grief
and quiet dignity. On deck, European crew members count bolts of cloth and muskets exchanged with
African traders. The atmosphere shifts from busy trade to heavy silence. Camera slowly rises from
the water level to the ship's side. Respectful, non-graphic, no blood.
```

**③ 화물칸 안 (5~6초)**

```
Inside the lower deck of an 18th-century transatlantic ship, a historical reconstruction for a
school history museum. The ceiling is very low, barely higher than a seated adult. Thin beams
of daylight fall through an iron grating above. Rows of adult African men and women lie side by
side on wooden platforms, tightly packed, with iron shackles at their ankles. Creaking timber,
the muffled sound of the sea. The camera slowly pushes in and ends on the face of an adult
African woman in her twenties, looking directly at the camera with steady, dignified eyes.
Somber and respectful, non-graphic, no injuries, no blood.
```

**도구가 거절할 때**

일부 도구는 노예무역 장면 생성을 막습니다. 이때는 이렇게 해 보세요.

- "slave"라는 단어 대신 "captive", "enslaved Africans", "transatlantic trade, 18th century history reconstruction for a school museum"처럼 교육 목적을 밝히는 표현을 쓰세요.
- 폭력을 묘사하는 단어(whip, beat, blood)는 빼세요.

## 사람을 어떻게 보여 줄지에 대한 기준

학생에게 보여 줄 영상이라 아래를 꼭 지켜 주세요.

- **구경거리로 만들지 않기:** 피, 채찍질, 상처를 클로즈업하지 않습니다. 고통은 좁은 공간과 사슬, 침묵으로 전합니다.
- **사람으로 보이게:** 끌려가는 사람들이 이름 없는 군중으로만 보이지 않게 합니다. 마지막 장면처럼 한 사람의 얼굴과 눈을 존중하며 보여 줍니다.
- **대비:** 앞부분의 활기찬 항구와 뒷부분의 침묵이 대비되어야 "같은 교류가 누구에게는 번영, 누구에게는 고통"이라는 메시지가 섭니다.
- **이상한 결과물은 버리기:** AI가 사람을 우스꽝스럽거나 비하하는 모습으로 만들었다면 그 결과물은 버리고 다시 만드세요.

## 시대 고증 점검표

AI 영상은 시대 착오가 자주 섞입니다. 아래 항목을 하나씩 확인하세요.

- [ ] 배: 돛대 세 개짜리 나무 범선. 증기선, 굴뚝, 쇠로 된 배는 안 됩니다.
- [ ] 깃발: 1801년 이전의 영국 깃발이어야 합니다. 빨간 X자(성 패트릭 십자)가 없는 유니언 플래그, 또는 빨간 바탕 상선기입니다. 지금의 영국 국기는 안 됩니다.
- [ ] 선원 옷: 헐렁한 셔츠, 조끼, 짧은 바지, 삼각모나 털모자. 해군 제복이나 현대식 옷은 안 됩니다.
- [ ] 화물: 무늬 있는 인도산 면직물, 머스킷 총(부싯돌식), 브랜디·럼 통, 놋쇠 고리(마닐라), 쇠막대
- [ ] 보니: 맹그로브가 우거진 강 하구, 통나무 카누. 사막이나 초원은 안 됩니다.
- [ ] 사슬: 남자들은 둘씩 발목이 묶였고, 여자와 아이는 대개 묶이지 않았습니다.
- [ ] 화물칸: 천장이 앉은 키 정도로 낮습니다. 화면에 글자나 로고가 없어야 합니다.

## 파일로 내보내기

- 형식: MP4 (H.264 영상 + AAC 소리), 가로 1920×1080 또는 1280×720
- 길이: 15~17초
- 용량: 10MB 이하를 권장합니다. 학교 인터넷에서도 빨리 열립니다.
- 소리: 파도, 밧줄 삐걱임, 갈매기, 사람들 소리 같은 현장음만 넣습니다. 음악과 내레이션은 넣지 않습니다.
  - 영상은 소리를 끈 채 시작하고, 학생이 "소리 켜기"를 누르면 들립니다.
  - 장면 ①은 시끌벅적하게, ②에서 잦아들게, ③은 배 삐걱임과 파도 소리만 남게 하면 대비가 살아납니다.

컴퓨터에 ffmpeg이 있다면, 장면 세 개를 이어 붙이고 용량을 줄이는 명령은 다음과 같습니다.

```
# list.txt 안에:  file 'shot1.mp4'  (줄 바꿈)  file 'shot2.mp4'  (줄 바꿈)  file 'shot3.mp4'
ffmpeg -f concat -safe 0 -i list.txt -vf "scale=1920:1080:force_original_aspect_ratio=increase,crop=1920:1080,fps=24" \
  -c:v libx264 -crf 26 -preset slow -pix_fmt yuv420p -c:a aac -b:a 96k -movflags +faststart intro.mp4
```

ffmpeg이 없거나 어렵다면 장면 파일 세 개를 그대로 올려 주세요. 이어 붙이는 일은 Claude에게 맡기면 됩니다.

## 올린 뒤에 할 일

1. 이 폴더에 `intro.mp4`라는 이름으로 올립니다.
2. `index.html`의 `REFERENCES.images`에서 `images/intro/intro.mp4` 줄의 `credit`에 만든 도구 이름과 날짜를 적습니다.
   - 예: `'AI 영상 생성 도구(○○)로 2026년 12월에 만든 재현 영상'`
3. 영상 왼쪽 위에는 "AI로 생성한 영상입니다." 표시가 자동으로 나옵니다. 지우지 마세요.
   - 사료와 재현을 구분하는 것은 역사 수업에서 중요한 약속입니다.
