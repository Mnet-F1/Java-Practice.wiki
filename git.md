> 만약에 기억이 안난다면 구글링을 하는게 좋다!
> 

# 1. commit 과 push

## 1-1. CLI 환경

> git 환경설정을 다 끝냈다는 가정 하에 진행함!
> 

cli 환경에서 작업을 한다면 ide(intellij, eclipse, vsc)의 자체 터미널에서 하는게 편하다!!

### 1-1-1. 상태

커밋하려는 파일의 상태를 아래 세가지가 있다.

- 업데이트
- 스테이징
- 커밋
- 푸쉬

### 1-1-2. 상태 확인

![image](https://github.com/Mnet-F1/Java-Practice/assets/114975279/730e4752-a9c2-46f2-b798-f7417ac72aad)

가동 시키시오 라고 되어 있는 걸 시키세요 라고 바꿔봤음

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/07e72954-852d-4c20-a39d-75eef9eec1fb/Untitled.png)

그러면 

첫번째 단계인 ‘업데이트 상태에 들어감

아래의 명령어를 확인해서 상태를 확인해본다

```bash
git status // 커밋할 파일 상태 확인
```

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/40a90272-e52f-4f10-a7ed-4a35fe7b617a/Untitled.png)

이렇게 뜸

그러면 이 파일의 내용이 변경되었고 커밋할 준비가 된것

그럼 이제 **스테이징** 을 해보자

아래의 명령어를 사용하면 스테이징이 된다

```bash
git add . // 파일 스테이징
```

.이라는건 모든 파일을 스테이징 시키겠다는 것임 만약에 변동된 파일이 많고 커밋을 따로 따로 하고싶다면 * 대신 파일 경로 명을 적으면 된다

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ca298738-cba5-4539-9637-4e369f538f7e/Untitled.png)

중요한점은 . 을 사용해서 모든 파일을 스테이징 하지 않을거라면 파일 경로를 적어줘야한다

다시 git.status를 사용해서 상태를 확인해보자

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/0d814831-336e-4da8-b9d6-99cf01f52081/Untitled.png)

아까랑은 다르게 스테이징이 되어있고 만약 취소 하려면

```bash
 git restore —staged 파일경로명
```

을 사용하라고 되어있다

전체 파일을 취소하고 싶다면

```bash
git reset
```

을 사용하면 된다

### 1-1-3. 커밋하기

우리는 커밋할 준비를 마쳤다!!!

아래의 명령어를 사용하면 커밋 메세지를 작성하고 커밋을 할 수 있다

```bash
git commit -m "커밋 내용"
```

다음 다시 git status 명령어로 상태를 확인 해보면

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d7c8c5ad-c1d7-461e-8471-772dac9fdcd9/Untitled.png)

현재 커밋이 되어있다는 메세지가 나온다

<aside>
💡 커밋과 푸쉬?
여기서 커밋과 푸쉬를 헷갈려하는 사람들이 많은 데 커밋을 했다는건 로컬에 저장되어있는 상태이다
원격 저장소(git hub)에는 올라가 있지 않은 상태임! 다음에 설명 하겠지만 커밋을 쭉 해서 로컬에 저장을 해놓고 마지막에 push하는게 올바른 방법!!

</aside>

### 1-1-4. 푸쉬하기

아래의 명령어를 사용하면 해당 브랜치에 push가 가능하다

```bash
git push origin main
```

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c1155bc0-ff82-4d9f-8685-969f7e4b6717/Untitled.png)

이런식으로 나오면서 푸쉬가 완료된다

### 1-1-5. 정리

쭉 정리를 해보자면

1. 파일 변경
2. git add 사용하여 스테이징
3. git commit -m을 사용하여 로컬에 커밋
4. git push 로 원격에 푸쉬

# GUI 환경

너무 어렵다고?? 그럼 GUI로 하자

다시 수정을 좀 해보자

모든 ide에는 이런 버튼이 있다. git, github와 ide를 연동하는 방법은 다 다르기 때문에 각자 구글링…

intellij 기준으로 설명하겠음

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f8f027cb-9d09-4a81-9702-3d660e2ec73a/Untitled.png)

수정을 하면 저기 노란 버튼이 있는데 이게 gui용 인터페이스다

파일을 하나 수정했더니 이렇게 changes에 올라가 있다 위의 cli기준으로 보면 업데이트 상태이다

여기서 원하는 파일을 체크하자

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/69743bbc-cc5e-4ae1-9397-1d7613783776/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d02bc84a-30df-4b04-b088-d2bab8d112ef/Untitled.png)

이렇게 체크하면 cli환경에서 스테이징 상태가 된다

다음 메세지를 작성하고 커밋을 누르면 커밋이 되고 옆에 커밋 및 푸쉬를 누르면 푸쉬까지 된다

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/5cc233db-6f72-4a76-975b-c6c0731f7348/Untitled.png)

원하는 파일 커밋을 쭉 하고 마지막에 브랜치 버튼을 누르고 푸쉬를 하면 그간에 커밋했던 내용이 전부 푸쉬된다

# 2. 왜 cli?

쭉 봤을 때 gui 가 훨씬 쉽다는걸 느낄 수 있다. 실제로도 간단한 푸쉬같은 경우는 gui로 진행한다

근데 왜 cli를 사용할까???

경로가 꼬였을 경우에 무조건 필요하다

일부러 충돌을 내면 좀 귀찮아서 설명을 하자면 꼬이는 경우에는 여러가지 경우의 수가 있다.

## 2-1. remote 경로 꼬임

remote라는 건 내 로컬과 원격 저장소(git hub)의 연결 통로다

이게 꼬일 수 있다 (clone이나 degit 하다보면)

그럴 때 경로를 확인해야하는데 gui 환경에서는 불가능하다

명령어를 써야하는데

```bash
git remote -v
```

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c7060e97-09b7-4c92-bb4d-7ea2a5ea2729/Untitled.png)

이 명령어를 사용하면 내가 연결해 놓은 원격 저장소의 주소가 보인다 협업시 clone이나 degit 할때 원격을 항상 확인해야한다. 나중에 fork workspace를 할때 upStream 이라는 원격을 두개 사용하기 때문에 잘 확인해야한다

## 2-2. 병합 오류

merge를 시킬 때 서로 다른 사람이 같은 경로의 줄을 건드리면 병합 오류가 난다 물론 깃허브에서 잡아줄 때도 있지만 심각한 경우 못잡아줄 때도 있다(진짜 있었다) 그럴땐 ide로 와서 명령어를 써서 해결해야한다

1. 해당 브랜치로 간다

```bash
git switch 브랜치 이름
```

1. 머지한다

```bash
git merge main
```

1. 충돌난 부분을 해결한다
2. 다시푸쉬한다

## 2-3. 협업

이건 충돌은 아니지만 협업할때 순서이다(이거 모르면 현업가서 힘들다)

프로젝트를 진행하고 있다고 생각하고

1. 작업이 끝나면 main브랜치를 풀 받는다

```bash
git pull origin main
```

1. 충돌난 부분이 있다면 팀장에게 가서 보고 후 수정한다
2. 해결 후 다시 푸쉬한다

## 2-4. 결론

평소엔 gui 를 사용하고 문제가 생기면 cli 사용이 필수적이다 (미리미리 연습하면 좋다) 만약에 프로젝트 때 팀장이 걸렸는데 이게 숙지가 안되어있다면….음….