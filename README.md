# asus

프로젝트 설명은 계획이 정해지면 채울 예정입니다.

## Claude Code 스킬

- `.claude/skills/grilling/`: 계획이나 결정을 질문으로 검증하는 스킬입니다. Claude Code에서 `/grilling`으로 호출합니다.
  출처: [mattpocock/skills](https://github.com/mattpocock/skills) (커밋 58af1d7), MIT 라이선스(같은 폴더의 `LICENSE` 참고).

### 발표 자료 디자인 스킬 (PICKIT 영상 「클로드로 디자이너급 발표 자료 만드는 스킬 5가지」)

- `.claude/skills/frontend-slides/`: 애니메이션이 들어간 HTML 발표 자료를 만들거나 PPT를 웹으로 바꿉니다. `/frontend-slides`.
  출처: [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) (커밋 9906a34), MIT 라이선스.
- `.claude/skills/ui-ux-pro-max/`: 스타일, 색상표, 폰트 조합 등 UI/UX 디자인 데이터를 검색합니다. `/ui-ux-pro-max`.
  출처: [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) (커밋 e9d49ee), MIT 라이선스. 테스트 폴더는 뺐습니다.
- `.claude/skills/impeccable/`: 화면 디자인을 비평하고 다듬습니다. `/impeccable`. 처음 실행할 때 체크섬으로 확인하는 실행 파일을 내려받습니다.
  출처: [pbakaus/impeccable](https://github.com/pbakaus/impeccable) (커밋 dfc1d23), Apache 2.0 라이선스.
- `.claude/skills/humanizer/`: AI가 쓴 티가 나는 문장을 자연스럽게 고칩니다. `/humanizer`.
  출처: [blader/humanizer](https://github.com/blader/humanizer) (커밋 772ddef), MIT 라이선스.
- PPTX: Anthropic의 `pptx` 스킬은 Claude에 기본으로 들어 있어 따로 넣지 않았습니다.

각 폴더에 원본 `LICENSE`가 있습니다.
