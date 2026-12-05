WSL(Ubuntu) 환경에서 `git clone` 후 별도의 복잡한 외부 라이브러리 없이 **`gcc`나 `make`만으로 즉시 컴파일하고 실행**해 볼 수 있는 초간결·교육용 C언어 GitHub 오픈소스 프로젝트 5가지입니다.

1. **`antirez/kilo` (약 1,000줄 텍스트 에디터)**
* **특징:** Redis 창시자가 외부 라이브러리 없이 순수 C언어 단일 파일(`kilo.c`)로 만든 터미널용 텍스트 에디터입니다.
* **학습 포인트:** 포인터, 동적 메모리, 파일 입출력, 터미널 제어 등 C언어 총복습에 최고입니다.
* **실행:** `git clone [https://github.com/antirez/kilo](https://github.com/antirez/kilo)` → `make` → `./kilo`


2. **`c-algorithms` (핵심 자료구조·알고리즘 모음)**
* **특징:** 연결 리스트, 이진 트리, 해시 테이블, 큐, 스택 등이 깔끔한 표준 C 코드로 구현되어 있습니다.
* **학습 포인트:** 수업에서 배운 구조체와 포인터가 실제 라이브러리 형태로 어떻게 모듈화되는지 확인하기 좋습니다.
* **실행:** `git clone [https://github.com/fragglet/c-algorithms](https://github.com/fragglet/c-algorithms)`


3. **`TheAlgorithms/C` (주제별 초단위 예제 백과사전)**
* **특징:** 정렬, 탐색, 수학, 비트 연산, 자료구조 등 수백 개의 단일 `.c` 파일이 폴더별로 정리되어 있습니다.
* **학습 포인트:** 프로젝트 전체를 빌드할 필요 없이 원하는 `.c` 파일 하나만 골라 `gcc 파일명.c -o run`으로 바로 실습할 수 있습니다.
* **실행:** `git clone [https://github.com/TheAlgorithms/C](https://github.com/TheAlgorithms/C)`


4. **`brenns10/lsh` (나만의 리눅스 셸 만들기)**
* **특징:** 리눅스 터미널(셸)의 동작 원리(`fork`, `exec`, 파이프, 명령행 인자 파싱)를 수백 줄의 C 코드로 구현한 교육용 프로젝트입니다.
* **학습 포인트:** WSL 리눅스 환경과 시스템 프로그래밍(`argc`, `argv`와 프로세스)을 연결해 이해하기 좋습니다.
* **실행:** `git clone [https://github.com/brenns10/lsh](https://github.com/brenns10/lsh)`


5. **`tidwall/json.c` (초경량 JSON 파서)**
* **특징:** 단 2개의 파일(`json.c`, `json.h`)로 구성된 초고속 JSON 파서입니다.
* **학습 포인트:** 문자열 처리와 포인터 연산만으로 복잡한 데이터를 어떻게 구조화하는지 볼 수 있는 실무형 코드입니다.
* **실행:** `git clone [https://github.com/tidwall/json.c](https://github.com/tidwall/json.c)`



---

**수업 실습 추천:** 1학년 학생들에게는 파일 하나씩 바로 컴파일해 볼 수 있는 `TheAlgorithms/C`로 시작해, C언어 전체를 관통하는 `antirez/kilo`를 최종 도전 과제로 제시하면 가장 효과적입니다.
