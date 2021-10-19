Text에 색을 주는 것은 사실 Python에 특화된 것은 아닌, ANSI escape code를 사용하는 것

# 1. 색 표현 예시
`print('\033[95m' + '안녕' + '\033[96m' + '하세요' + '\033[0m')`

![1](https://user-images.githubusercontent.com/89845801/137872913-c9f649cf-5222-4978-bf06-7d447007a045.png)

텍스트 앞에 '\033[' 을 주고, 뒤에 어떤 숫자와 'm' 을 붙인 것을 넣어 색이 변경

# 2. Escape 코드 (색 변경을 위한 시작 코드)
'\033[' 이것을 설명드리면

이 기호는 Escape sequences 중에서 Control Sequence Introduce (CSI) 를 나타내는 코드입니다.

Terminal 창에 뭔가 특수한 역할을 하는 명령을 주는 시작 코드라고 이해하시면 됩니다.


숫자가 왜 033 이냐 하면, 033 은 oct 로 ESC 코드를 나타내는 것으로,

'\033[' 은 '\xb1[' 이나 '\u001b['  로 대체해서 사용해도 동일한 효과를 볼 수 있습니다.

`\033[  =  \xb1[  =  \u001b[`

