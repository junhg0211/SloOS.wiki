**도미노**는 2018년 스치가 새로 개발한 [슬로 OS](https://github.com/junhg0211/SloOS/wiki)에서 사용하기 위해 개발한 프로그래밍 언어이다. 깃허브 프로젝트는 [이 링크](https://github.com/junhg0211/SloOS/projects/1)를 통해 확인할 수 있다.

# 구문
## 기본
### set
`set $<변수_이름> <_값>`
* ex) `set $hello 'Hello, world!'`

## window
### window-set
`window-set <x|y|title_height|width|height|title|normal_border_color|highlighted_border_color|background_color> <값>`
* `x`: int
  * 화면의 최초 x좌표를 설정한다.
* `y`: int
  * 화면의 최초 y좌표를 설정한다.
* `title_height`: int
  * 창의 `title` 부분의 높이를 설정한다.
* `width`: int
  * 창의 가로 폭을 설정한다.
* `height`: int
  * 창의 세로 높이를 설정한다.
* `title`: str
  * 창의 타이틀을 설정한다.
* `normal_border_color`: tuple | list
  * 창이 비활성화 되어있을 때의 보더 색상을 설정한다.
  * ex) `window-set normal_border_color (222, 222, 222)`
* `highlighted_border_color`: tuple | list
  * 창이 활성화 되어있을 때의 보더 색상을 설정한다.
  * ex) `window-set highlighted_border_color (31, 33, 37)`
* `background_color`: tuple | list
  * 창에 아무 요소도 없을 때의 창의 색을 설정한다.

### window-add
**추가 바람**