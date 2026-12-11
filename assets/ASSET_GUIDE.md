# 길냥이의 영역 확장 (냥펀치 퇴근길) — 그래픽 에셋 제작 가이드 (`assets/`)

이 폴더(`punchking/assets/`)에 아래 파일명으로 **배경 투명 PNG**를 넣어두면, 코드 수정 없이 게임에 **자동으로 즉시 적용**됩니다!  
아직 그리지 않은 파일은 기본 그래픽으로 자동 표시되므로 **1장씩 넣으며 바로 확인**할 수 있습니다.

---

## 기본 제작 규격 & 화풍 기준
- **파일 포맷**: 배경 투명 **PNG** (`.png`)
- **권장 해상도**: 앞발·방해꾼·간식 모두 **`512 × 512px` 정사각형** 통일 (캐릭터 중앙 정렬, 사방 여백 10~15%)
- **타이틀 로고**: 가로 `800px` 내외 투명 PNG (`logo.png`)
- **화풍 키워드 (스티커 / 꼴라쥬 힐링 2D)**:
  - 삐뚤빼뚤한 손그림 느낌, **굵은 다크 브라운(`#2d2424`) 외곽선**, 단순화된 귀여운 형태
  - **명암·그라데이션 없음** (플랫 파스텔 채색)
  - 캐릭터 바깥에 **두꺼운 흰색 스티커 테두리(마진)**가 둘러진 다이컷 스티커/꼴라쥬 스타일

> 💡 **나노바나나 공통 스타일 프롬프트 예시**:  
> `cute cozy 2D hand-drawn wobbly doodle illustration, thick dark brown ink outline, simplified charming proportions, flat pastel colors with NO shading and NO gradient, die-cut sticker style with thick crisp white border margin around the subject, isolated on solid light gray background, healing casual Korean indie game art style, no text`

---

## 1순위: 1인칭 고양이 앞발 & 꾸미기 스킨
> **오른쪽 앞발 기준**으로 1장만 그리면 왼쪽 앞발은 게임에서 자동으로 좌우 반전됩니다.

### 방법 A: 낱장 포즈별 PNG (원하는 것만 추가해도 자동 연동)
| 파일명 | 설명 | 비고 |
|---|---|---|
| `hand_idle.png` | 기본 가드 고양이 앞발 (치즈냥) | 필수 1순위 |
| `hand_windup.png` | 냥펀치 직전 뒤로 살짝 당긴 앞발 | 선택 (없으면 `hand_idle` 사용) |
| `hand_punch_1.png` | 뻗어 나가는 중간 동작 | 선택 (없으면 `hand_punch` 사용) |
| `hand_punch_2.png` | 냥펀치 임팩트 정점 (앞으로 뻗은 솜방망이) | 선택 (없으면 `hand_punch` 사용) |
| `hand_punch.png` | 단일 냥펀치 포즈 (간편용) | `punch_1`/`punch_2` 없을 때 대체 |
| `hand_hook.png` | 3타 가로 냥펀치(후려치기) 포즈 | 선택 사항 |
| `hand_uppercut.png` | 코앞 KO / 크리 어퍼컷 포즈 (핑크 젤리 보임) | 선택 사항 |
| `hand_swipe.png` | 발톱 살짝 세운 스와이프 포즈 | 선택 사항 |

### 방법 B: 스프라이트 시트 1장으로 한 번에 넣기
| 파일명 | 규격 & 재생 방식 |
|---|---|
| `hand_punch_sheet.png` | **`512×512` 정사각 프레임을 가로로 4~6칸 나란히 이어붙인 PNG** (예: 4프레임 = `2048×512`). 왼쪽부터 `[예비 → 뻗기 → 임팩트]` 순서로 그려 넣으면 자동 재생됩니다. |

### 꾸미기 앞발 스킨
| 파일명 | 설명 |
|---|---|
| `skin_keyboard.png` | 턱시도 냥이 앞발 (까만 털 + 흰 양말) |
| `skin_tumbler.png` | 꽁치 생선 몽둥이 |
| `skin_corpcard.png` | 핑크 솜방망이 |
| `skin_gauntlet.png` | 호랑이 줄무늬 앞발 |

---

## 2순위: 앞길 막는 퇴근길 방해꾼 & 고양이 간식
> 모든 방해꾼 파일은 뒤에 `_hit`을 붙인 파일(예: `mob_crowd_hit.png`)을 추가로 넣으면 **냥펀치 맞고 깜짝 놀란 표정**으로 자동 전환됩니다!

### 일반 방해꾼 (🔴 탭 연타)
| 파일명 | 설명 |
|---|---|
| `mob_crowd.png` | 퇴근길 직장인 커플/인파 (`🧍‍♂️🧍‍♀️`) |
| `mob_phone_m.png` / `mob_phone_f.png` | 폰 보며 걷는 스몸비 남자 / 여자 (`📱🚶‍♂️` / `📱🚶‍♀️`) |
| `mob_bag.png` | 큰 백팩 멘 직장인 (`🎒🚶‍♂️`) |
| `mob_splitter.png` | 짐 많은 퇴근 행인 (`🎒🧍‍♂️`) |
| `mob_barrier.png` | 길목 공사 바리케이드 (`🚧`) |
| `mob_luggage.png` | 대형 캐리어 (`🧳`) |
| `mob_heavy_crowd.png` | 꽉 막힌 퇴근 인파벽 (`🧍‍♂️🧍‍♀️🧍‍♂️`) |
| `mob_heavy_luggage.png` | 대형 짐·바리케이드벽 (`🧳🚧🧳`) |
| `mob_rush_m.png` / `mob_rush_f.png` | 좌·우 2열 뛰는 퇴근 행인 (`🏃‍♂️` / `🏃‍♀️`) |

### 특수 방해꾼 (🩵🟣 스와이프)
| 파일명 | 설명 |
|---|---|
| `mob_guard_briefcase.png` | 서류가방으로 앞 막는 직장인 (`💼🚶`) |
| `mob_guard_headphone.png` | 헤드폰 쓰고 눈 감고 걷는 직장인 (`🎧🚶`) |
| `mob_guard_boxes.png` | 쇼핑백·박스 잔뜩 안고 가는 퇴근러 (`📦🚶`) |
| `mob_guard_dog.png` | 리드줄 잡은 강아지 산책러 (`🐕🚶`) |
| `mob_guard_security.png` | 방패/경비원 (`🛡️👮`) |
| `mob_dash_kickboard_m.png` / `mob_dash_kickboard_f.png` | 쌩쌩 전동킥보드 남자 / 여자 (`🛴💨`) |
| `mob_dash_luggage.png` | 굴러오는 캐리어 (`🧳💨`) |

### 고양이 간식 & 버프 (🟢 스와이프)
| 파일명 | 설명 |
|---|---|
| `item_coffee.png` | 츄르 한 스푼 / 원펀치 (`🐟`) |
| `item_shield.png` | 택배 박스 방패 / 쉴드 (`📦`) |
| `item_energy.png` | 캣닢 에너지 / 피버+회복 (`🌿`) |

### 구역별 보스
| 파일명 | 설명 |
|---|---|
| `boss_1.png` | 1구역: 퇴근길 부장님 행렬 |
| `boss_2.png` | 2구역: 우르르 퇴근 인파벽 |
| `boss_3.png` | 3구역: 지하철 개찰구 행렬 |
| `boss_4.png` | 4구역: 야식 배달 라이더 행렬 |
| `boss_5.png` | 5구역: 대형 택배 트럭과 짐벽 |

---

## 3순위: 타이틀 로고, 타격 이펙트 & 구역별 배경 소품
| 파일명 | 설명 |
|---|---|
| `logo.png` | 타이틀 손글씨 로고 (넣으면 텍스트 제목 자동 대체) |
| `fx_hit.png` 또는 `fx_hit_1.png` ~ `fx_hit_5.png` | 냥펀치 타격 시 랜덤으로 터지는 손그림 별/발바닥 이펙트 (여러 장 넣으면 다양하게 나옴) |
| `bg_alley_1.png` / `bg_alley_2.png` | 1구역(골목) 좌우 소품 (화분·담벼락·우체통·전봇대 등) |
| `bg_crosswalk_1.png` / `bg_crosswalk_2.png` | 2구역(횡단보도) 좌우 소품 (가로등·신호등·가로수) |
| `bg_subway_1.png` / `bg_subway_2.png` | 3구역(지하철 앞) 좌우 소품 (출구 표지판·자판기) |
| `bg_store_1.png` / `bg_store_2.png` | 4구역(편의점 앞) 좌우 소품 (편의점 간판/어닝·야외 테이블) |
| `bg_rooftop_1.png` / `bg_rooftop_2.png` | 5구역(옥상 아지트) 좌우 소품 (옥상 난간·화분·물탱크) |
