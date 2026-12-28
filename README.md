# 심야 주파수 (가제) — 음성 데이터

추리 어드벤처 게임 《심야 주파수》의 **음성 팩 배포용 저장소**입니다.

- 음성 팩(zip, OGG Vorbis)은 [Releases](https://github.com/leeyonghe/detective/releases)에 언어·버전별로 올라갑니다.
- 게임은 `voice/manifest_{lang}.json`을 읽고, 플레이 중인 화에 필요한 팩만 필요할 때 내려받습니다.
- 음성은 선택 요소입니다. 내려받지 못해도 게임은 텍스트로 진행됩니다.

## manifest 형식 (`voice/manifest_ko.json`)
| 필드 | 설명 |
|---|---|
| `version`, `release_tag` | 음성 팩 버전과 릴리스 태그 |
| `base_url` | 팩 다운로드 주소 접두어 |
| `packs[]` | `id`(common/part1/part2/part3), `file`, `size`, `sha256`, `episodes`(이 팩이 필요한 화 번호) |

음성은 Qwen3-TTS로 생성했습니다.
