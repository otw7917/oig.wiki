### Day1

> [!important]
> DEPTH, CONTEXT
>
> 그런데 Apple HIG에 의하면 **_Depth_**, **_Context_**를 표현함으로써 배경에 뭐가 있는지, 화면에 떠있는것을 표현함으로써 사용자에게 집중도를 높이는 설계를 하고 있었던것!

- 요즘 보면 반투명한 UI를 많이 쓰는걸 볼 수 있다.
- 테슬라 센터콘솔에 보면 여러 컴포넌트들이 반투명하게 떠있는걸

- 아무 생각 없이 볼때는 아 이제 이런 반투명한 요소들을 넣을 정도로 css, 이걸 구동하는 엔진의 영역이 좋아졌네 정도로만 생각했다.

### Day2

> [!important]
>
> - **cva** => “변화 가능한 class 조합”을 구조화하고 제어하려는 목적을 갖고 있음

- **cva**
- shadcn/ui를 설치하면 twMerge, cva가 제공되는데 맘에 든다

- **variants**
- 다양한 스타일을 조합할수 있다.
- 조절하고 싶은 속성들만 정의하면 된다.

```ts
const headerStyles = cva(
  "fixed w-full h-16 flex items-center justify-between border-b z-50",
  {
    variants: {
      blur: {
        none: "",
        sm: "backdrop-blur-sm",
        md: "backdrop-blur-md",
        lg: "backdrop-blur-lg",
      },
      bg: {
        light: "bg-white/30 dark:bg-black/30",
        dark: "bg-black/50",
      },
      px: {
        normal: "px-4",
        wide: "px-8",
      },
    },
    defaultVariants: {
      blur: "lg",
      bg: "light",
      px: "normal",
    },
  }
);
```

- 위에 코드 처럼 해놓으면 컴포넌트에서 스타일 설계도 처럼 볼 수 있다.
- 개발자는 -> blur, bg, px 를 내가 제어할수 있구나!
- 디자이너 -> 토큰을 여기다가 추가하기도 쉽고 가능함

### Day3

> [!TIP] 
> 카카오톡 OG 초기화 팁
> **SEO 를 위한 메타데이터**
>
> 카카오톡의 경우 자체적으로 캐시처리를 하는데 이걸 확인해보고 싶으면
> https://developers.kakao.com/tool/debugger/sharing
> 여기 들어가서 본인 url을 입력 -> 카카오 OG 캐시 초기화

### Day4

> [!important] 
> 디자인 토큰을 잘 활용해보자

- **oklch**

  - OKLCH는 색을 사람 눈의 지각(perception)에 더 가깝게 표현하도록 설계된 색 공간입니다.
  - 구성 요소:
  - O (Lightness) — 색의 밝기
  - C (Chroma) — 색의 채도(순도)
  - H (Hue) — 색상의 각도(색상환 상 위치)

- **디자인 토큰**
  - 일관성 유지
    - 동일한 역할(예: primary, accent, muted)에 이름 붙인 토큰을 쓰면, UI 전반에 일관된 색상·스페이싱·타이포그래피를 보장할 수 있다!
    - 예) 만약 컨테이너에 bg-primary를 줬다면 text-primary-foreground를 주면 텍스트가 컨테이너의 색상에 따라 적절하게 보일 수 있다.
  - 유지보수 용이
    - 토큰 값만 :root에서 수정해주면 시스템 전반에 적용 가능
  - 테마 관리
    - 라이트/다크 모드, 브랜드별 커스텀 테마 등 여러 테마를 적용할 때, 토큰 맵(mapping)만 다르게 지정하면 전체 테마를 손쉽게 전환
      -> 결과적으로 개발자, 디자이너간 소통 용이 🫡

### Day5

- 앞으로 LLM으로 인해 공식문서(API, 클라우드)들은 적어도 깊게 찾고 찾는거 보다 검색을 통해 사용자가 원하는 정보를 정확하게 보여주는게 중요할거 같다.
- 그런 의미에서 `SearchBox` 인터페이스는 앞으로 점점 더 고도화 될것으로 여겨진다.
- 애플의 spotlight, 각종 공식문서들의 commnad+k 를 통해서 검색박스가 모달로 떠있는것을 보고 비슷하게 구현해보고 싶었다.

**shortcut**

- command+k, / 같은 shortcut 로 검색창을 뛰우는데
- **`keydown`**, `keyup`, `keypress` 같은 이벤트 리스너가 있다.
- `keypress`
  - 문자 키를 누르고 있을 때(반복) 발생합니다.
  - 비문자(Shift, Ctrl, F1 등)에 대해서는 발생하지 않고, 스펙상 Deprecated 경향이 있어 새 코드는 -> keydown/keyup을 권장합니다.
- `keyup`
  - 사용자가 버튼을 눌렀다가 떼는 순간.
