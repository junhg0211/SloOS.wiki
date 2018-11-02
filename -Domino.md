**도미노**는 2018년 스치가 새로 개발한 [슬로 OS](https://github.com/junhg0211/SloOS/wiki)에서 사용하기 위해 개발한 프로그래밍 언어이다. 깃허브 프로젝트는 [이 링크](https://github.com/junhg0211/SloOS/projects/1)를 통해 확인할 수 있다.

# 구문
## 기본
### set-raw
`set-raw $<변수_이름> <_값>`
* ex) `set-raw $hello 'Hello, world!'`

### set
`set $<변수_이름> <변수형> [<파라미터_이름> <값>]`

## window
### window-set
`window-set <x|y|title_height|width|height|title|normal_border_color|highlighted_border_color|background_color> <값>`
* `x`: int
  * 화면의 최초 x좌표를 설정한다.
  * 기본값은 `0`
* `y`: int
  * 화면의 최초 y좌표를 설정한다.
  * 기본값은 `0`
* `title_height`: int
  * 창의 `title` 부분의 높이를 설정한다.
  * 기본값은 `24`
* `width`: int
  * 창의 가로 폭을 설정한다.
  * 기본값은 `150`
* `height`: int
  * 창의 세로 높이를 설정한다.
  * 기본값은 `150`
* `title`: str
  * 창의 타이틀을 설정한다.
  * 기본값은 파일명 또는 `'BuckerWindow'`
* `normal_border_color`: tuple | list
  * 창이 비활성화 되어있을 때의 보더 색상을 설정한다.
  * 기본값은 slo/bucker.ini의 `[window]normal_border_color`
  * ex) `window-set normal_border_color (222, 222, 222)`
* `highlighted_border_color`: tuple | list
  * 창이 활성화 되어있을 때의 보더 색상을 설정한다.
  * 기본값은 slo/bucker.ini의 `[window]highlighted_border_color`
  * ex) `window-set highlighted_border_color (31, 33, 37)`
* `background_color`: tuple | list
  * 창에 아무 요소도 없을 때의 창의 색을 설정한다.
  * 기본값은 slo/bucker.ini의 `[window]background_color`

### window-add
`window-add <변수형> [<파라미터_이름> <값>]`
* ex) `window-add Text text 'Hello' x 300`

#### Text
`window-add Text [<x|y|text|text_format> <값>]`
* `x`: int
  * 화면의 최초 x좌표를 설정한다.
  * 기본값은 `0`
* `y`: int
  * 화면의 최초 y좌표를 설정한다.
  * 기본값은 `0`
* `text`: str
  * `TextArea` 속의 내용물을 설정한다.
  * 기본값은 `''`
* `text_format`: TextFormat
  * 폰트를 설정한다.
  * 기본값은 `TextFormat(slo.slo['appearance']['font'], 18, color.background)`

#### TextArea
`window-add TextArea [<x|y|width|height|value|text_format|background_color|writable> <값>]`
* `x`: int
  * 화면의 최초 x좌표를 설정한다.
  * 기본값은 `0`
* `y`: int
  * 화면의 최초 y좌표를 설정한다.
  * 기본값은 `0`
* `width`: int
  * 창의 가로 폭을 설정한다.
  * 기본값은 `self.window.width`
* `height`: int
  * 창의 세로 높이를 설정한다.
  * 기본값은 `self.window.height`
* `value`: str
  * `TextArea` 속의 내용물을 설정한다.
  * 기본값은 `''`
* `text_format`: TextFormat
  * 폰트를 설정한다.
  * 기본값은 `TextFormat(slo.slo['appearance']['domino_font'], 18, color.text)`
* `background_color`: tuple | list
  * 배경 색을 설정한다.
  * 기본값은 `color.background`
* `writable`: bool
  * 글씨를 쓸 수 있는지 여부를 설정한다.
  * 기본값은 `True`