# get_next_line

파일 디스크립터에서 호출할 때마다 한 줄씩 읽어 반환하는 C 함수다.

42 과제이며, 정적 변수(`static`)로 호출 사이에 상태를 유지하는 방법을 다룬다. 필수 파트는 읽다 남은 내용을 `static` 버퍼 하나에 보관한다. 보너스 파트는 여러 파일을 번갈아 읽을 수 있도록 연결 리스트로 구현했다.

| 항목 | 내용 |
|---|---|
| 유형 | 42 과제 |
| 기간 | 2022.08 |
| 인원 | 개인 |
| 언어 | C |

## 과제 개요

`char *get_next_line(int fd)`를 작성한다. 반복해서 호출하면 파일 디스크립터 `fd`가 가리키는 내용을 한 줄씩 돌려준다.

- 반환하는 줄은 끝의 `\n`을 포함한다. 마지막 줄이 `\n` 없이 EOF에 닿으면 `\n` 없이 반환한다.
- 읽을 것이 없거나 오류가 나면 `NULL`을 반환한다.
- 파일 전체를 먼저 읽어 두지 않는다. 한 줄을 반환하는 데 필요한 만큼만 `read`한다.
- 한 번에 읽는 크기는 컴파일 옵션 `-D BUFFER_SIZE=n`으로 정한다. 평가할 때 이 값이 바뀐다.
- 쓸 수 있는 외부 함수는 `read`, `malloc`, `free`뿐이다. libft, `lseek`, 전역 변수는 금지다.

보너스 파트는 정적 변수 하나로 여러 `fd`를 동시에 관리한다. 예를 들어 `fd` 3, 4, 5를 번갈아 호출해도 각각 읽던 위치를 잃지 않아야 한다. 이 저장소는 보너스 파트까지 구현했다.

## 주요 기능

- 한 줄 단위 읽기: 호출할 때마다 다음 줄을 `malloc`한 문자열로 반환한다. 개행으로 끝나지 않는 마지막 줄도 반환한다.
- 버퍼 크기 지정: `-D BUFFER_SIZE=n`으로 `read` 크기를 정한다. 지정하지 않으면 1024다.
- 여러 `fd` 번갈아 읽기 (보너스 파트): `fd`마다 버퍼를 따로 두어 서로의 읽기 위치에 영향을 주지 않는다.
- 버퍼 자동 해제 (보너스 파트): EOF에 닿거나 오류가 나면 해당 `fd`의 버퍼를 해제한다.

## 기술 스택

- C
- `cc`로 직접 컴파일 (Makefile 없음)

## 빌드 및 실행

Makefile과 `main` 함수는 저장소에 없다. 소스 파일을 호출하는 쪽 프로그램과 함께 컴파일한다.

```bash
# 필수 파트
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c -o gnl

# 보너스 파트
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line_bonus.c get_next_line_utils_bonus.c main.c -o gnl

./gnl <파일 경로>
```

`main.c`는 직접 작성한다. 보너스 파트로 빌드할 때는 `get_next_line.h` 대신 `get_next_line_bonus.h`를 포함한다. 다음은 파일을 끝까지 한 줄씩 출력하는 예시다.

```c
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include "get_next_line.h"

int	main(int argc, char **argv)
{
	char	*line;
	int		fd;

	if (argc != 2)
		return (1);
	fd = open(argv[1], O_RDONLY);
	if (fd < 0)
		return (1);
	line = get_next_line(fd);
	while (line)
	{
		printf("%s", line);
		free(line);
		line = get_next_line(fd);
	}
	close(fd);
	return (0);
}
```

반환된 문자열은 호출한 쪽에서 `free`한다.

확인한 환경은 Ubuntu 24.04, gcc 13.3.0이며 `BUFFER_SIZE`는 1, 42, 9999, 기본값으로 실행했다.

## 아키텍처

```text
get_next_line.c / .h         필수 파트: static 버퍼 하나로 fd 하나를 읽는다
get_next_line_utils.c        메모리, 문자열 보조 함수
get_next_line_bonus.c / .h   보너스 파트: fd별 노드의 연결 리스트
get_next_line_utils_bonus.c  필수 파트와 같은 보조 함수
```

과제 규칙에 따라 필수 파트와 보너스 파트는 별도의 파일 묶음이고, 한 번에 한쪽만 컴파일한다.

### 필수 파트

`get_next_line` 안의 `static char read_buf[BUFFER_SIZE + 1]`이 호출 사이에 남은 내용을 보관한다. 버퍼를 앞에서부터 훑다가 `\n`을 만나면 거기까지를 반환하고, 버퍼 끝까지 `\n`이 없으면 지금까지의 내용을 결과 문자열에 이어 붙인 뒤 `read`로 버퍼를 다시 채운다.

이어 붙이기는 `join` 함수 하나가 맡는다. `join`은 버퍼 앞쪽에서 필요한 길이만큼을 결과 문자열 뒤에 복사하고, 버퍼의 나머지를 `ft_memmove`로 앞으로 당긴 뒤 빈 자리를 0으로 채운다. 그래서 버퍼는 항상 "아직 반환하지 않은 내용"으로 시작하고, 다음 호출은 별도의 위치 변수 없이 버퍼의 처음부터 읽으면 된다.

`join`은 붙일 내용이 없을 때도 `NULL`을 반환할 수 있어, 반환값만으로는 `malloc` 실패를 구별할 수 없다. 그래서 실패 여부는 `int *err` 인자에 따로 표시해 호출한 쪽에 알린다.

### 보너스 파트

정적 변수는 연결 리스트의 머리인 `static t_stream *stream` 하나다. 노드 `t_stream`은 `fd`, 그 `fd` 전용 버퍼, 다음 노드 포인터를 가진다.

- `search_stream`: 리스트에서 `fd`에 해당하는 노드를 찾고, 없으면 새로 만들어 끝에 붙인다.
- `get_line`: 찾은 노드의 버퍼로 필수 파트와 같은 방식으로 한 줄을 만든다. `join`은 필수 파트의 것과 같다.
- `clear_stream`: EOF나 오류를 만나면 해당 노드를 리스트에서 떼어 해제한다.

### 보조 함수

`ft_strlen`, `ft_calloc`, `ft_memset`, `ft_memcpy`, `ft_memmove`는 이전 과제 libft에서 작성한 함수다. 과제가 libft 사용을 금지하므로 필요한 다섯 개만 `get_next_line_utils.c`로 옮겼다.

## 개발 과정

### 2022.12 BUFFER_SIZE 기본값 변경
- 헤더에 정의한 `BUFFER_SIZE` 기본값을 42에서 1024로 변경

### 2022.08 보너스 파트 구현
- `fd`를 인덱스로 쓰는 `static char read_buf[OPEN_MAX][BUFFER_SIZE + 1]` 2차원 배열로 여러 `fd`를 지원
- 다음 날 `fd`별 `t_stream` 노드의 연결 리스트로 교체하고, 노드를 해제하는 `clear_stream` 추가

처음에는 `OPEN_MAX` 크기의 배열로 구현했다가 연결 리스트로 바꿨다. 배열은 접근이 빠르지만 `OPEN_MAX`라는 환경마다 다른 값에 크기가 묶인다. 여러 OS에서 개발해 본 경험이 있어 이 의존을 없애고, 크기가 고정되지 않게 하고 싶었다. 이후 과제에서 계속 쓸 함수라 미리 고쳐 두었다. 필수 파트의 구조는 크게 바꾸지 않고 리스트를 다루는 함수만 더했다.

동료 평가에서는 코드가 짧고 읽기 쉽다는 점, 보너스 파트를 연결 리스트로 구현한 점, 오류를 주소값 인자로 전달해 처리한 점이 좋게 언급되었다.

### 2022.08 필수 파트 구현
- `static` 버퍼 하나와 `join` 함수로 `get_next_line` 구현
- libft에서 작성한 보조 함수 다섯 개를 `get_next_line_utils.c`로 옮김
- 같은 날 `join` 수정: 개행 문자를 따로 붙이던 인자를 없애고, 할당 실패를 `err` 포인터로 알리며 실패 시 이어 붙이던 문자열을 해제

최대한 적은 함수로 기능을 구현하는 것을 목표로 리팩토링을 여러 번 했다. 다만 읽기 쉬우면서 함수 수가 적은 코드로 압축하다 보니, 유지보수 관점에서 성능이나 함수의 책임 분산까지는 고려하지 못한 점이 아쉽다.
