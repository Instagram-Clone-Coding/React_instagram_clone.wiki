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

## line-gradient로 input[type="range"] 표현하기
> 커스텀으로 input range 스타일을 바꾸고 싶을 때 사용합니다.
1. 기존 스타일 초기화(배경 퍼센트 색 제거 포함)
```css
& > input[type="range"] {
    -webkit-appearance: none;
    width: 100%;
    background: transparent;
}

& > input[type="range"]:focus {
    //  blue border 제거
    outline: none;
}
& > input[type="range"]::-ms-track {
    width: 100%;
    // 투명
    background: transparent;
    border-color: transparent;
    color: transparent;
}
& > input[type="range"]::-webkit-slider-thumb {
    -webkit-appearance: none;  // 동그란 원 기본 속성 제거
}
```

2. 각각 커스텀 스타일(생략)

3. react two way binding

```ts
value={scale}
onChange={scaleChangeHandler}
```
3. linear-gradient로 value값 배경색으로 나타내줌
> 주의: linear-gradient의 첫 번째 퍼센트가 작으면 그라데이션 처리되므로, 50%를 기준으로 to right, to left로 나눠줌

```ts
style={{
    background:
        scale >= 50
            ? `linear-gradient(to right, white ${scale}%, black ${
                  100 - scale
              }%)`
            : `linear-gradient(to left, black ${
                  100 - scale
              }%, white ${scale}%)`,
}}
```
<img width="177" alt="스크린샷 2022-02-22 오후 7 15 26" src="https://user-images.githubusercontent.com/78777345/155111473-3eebc010-b425-45c5-b5ba-bb0188c6b5f0.png">

