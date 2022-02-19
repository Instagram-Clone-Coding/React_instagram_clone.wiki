## svg에 ReactComponent로 가져오고, `theme`의 값(색)을 적용하기
> [stackoverflow: How to get the theme outside styled-components?](https://stackoverflow.com/questions/40796973/how-to-get-the-theme-outside-styled-components)

1. 채울 svg 속성을 svg 파일에서 "current"로 변경

```ts
// cut.svg -> CutIcon
<svg
    aria-label="자르기 선택"
    fill="current" // 이렇게!
    height="16"
    role="img"
    viewBox="0 0 24 24"
    width="16"
>
    <path
        d="M10 20H4v-6a1 1 0 00-2 0v7a1 1 0 001 1h7a1 1 0 000-2zM20.999 2H14a1 1 0 000 2h5.999v6a1 1 0 002 0V3a1 1 0 00-1-1z"
    ></path>
</svg>
```


2. `styled-component`가 주는  `useTheme()` hook을 이용하여 `styled-component` 밖에서도 theme 객체를 읽어내어 svg ReactComponent에 적용
```ts
import styled, { useTheme } from "styled-components";

const Cut = ({ currentWidth }: CutProps) => {
    const theme = useTheme();
    
    // return문 일부에서(svg ReactComponent)
                    <button>
                        <CutIcon
                            fill={
                                handlingMode === "ratio"
                                    ? theme.font.default_black
                                    : theme.color.bg_white
                            }
                        />
                    </button>
// ... 생략
}
```

