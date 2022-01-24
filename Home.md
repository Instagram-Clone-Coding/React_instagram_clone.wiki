# 에러
### 1. A non-serializable value was detected in an action, in the path:...
발생상황: `event.currentTarget.getBoundingRect()` 객체가 return하는 `DOMRect`를 action에 담아 dispatch하는 코드에서 에러가 발생했다.

이유: 엄청 큰 data를 하나의 `action`에 담아 `dispatch`할 경우 발생한는 에러
> 보통 api에서 받아온 data를 가공하지 않고 바로 action에 담는 경우(thunk나 일반 action이나 마찬가지)

해결: 큰 data를 잘게 쪼개서 action에 담아 dispatch하자. redux-toolkit이 제공하는 `prepare`를 사용하여 data를 가공한 뒤 dispatch하는 경우도 있다.