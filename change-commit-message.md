# 커밋 메세지 바꾸기

### 목차  
[1. rebase로 편집모드 들어가기 ](#1-rebase로-편집모드-들어가기)  
[2. pick을 reword로 변경하기 ](#2-pick을-reword로-변경하기)  
[3. commit message 수정하기 ](#3-commit-message-수정하기)  
[4. 강제(force) push 수행하기 ](#4-강제force-push-하기)  

## 1. rebase로 편집모드 들어가기

```
git rebase HEAD~1 -i
```

터미널에서 위 명령어로 직전 commit message를 수정하기 위해 에디터(편집모드)로 들어간다.

![스크린샷 2023-10-05 오후 5.29.42.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/b30da6c0-cf83-445e-93e4-c7897231cef2/0b811f5f-6c9f-4c5b-8952-a64daf5d1057/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-10-05_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_5.29.42.png)

### ➕ 참고사항

위에서의 `HEAD~1`은 **바로 직전 commit**을 수정하고 싶을 경우이고,

좀더 전의 내용을 수정하고 싶다면 `HEAD~2`, `HEAD~3`처럼 수정이 필요한 commit이 **몇 번째 전인지** 고려하고, 그 숫자로 변경해 입력하면 된다.

## 2. pick을 reword로 변경하기

```
commit message 앞의 'pick' -> 'reword' 변경 후, esc -> :wq! -> enter
```

<aside>
💡 이때 Commit Message는 건들지마세요! 그 뒤에 바꿔야 합니다.

</aside>

`i` 키를 눌러서 수정 모드로 들어간다.

수정모드로 들어가면, 기존에 작성한 commit message가 보여 당장이라도 고치고 싶겠지만 잠시 참는다. message 앞쪽에 위치한 단어 `pick` 을 `reword`(Commit Message 수정명령어)로 바꾼다.

변경을 완료했다면 `esc -> :wq! -> enter`순으로 해당 내용을 저장한다. 

![스크린샷 2023-10-05 오후 5.30.07.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/b30da6c0-cf83-445e-93e4-c7897231cef2/9267e6cb-1055-4537-b21b-af8e44770d10/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-10-05_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_5.30.07.png)

## 3. commit message 수정하기

```
commit message 수정 후, esc -> :wq! -> enter
```

`i` 키를 눌러서 수정 모드로 들어간다.

commit message를 수정! step 2번에서처럼 `esc -> :wq! -> enter`로 에디터를 빠져나온다.

`git push origin 경로`로 commit을 push하는데 Step4를 보면 됩니다!

![스크린샷 2023-10-05 오후 5.30.41.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/b30da6c0-cf83-445e-93e4-c7897231cef2/551b2ac0-78c4-4960-983a-45b3c69681ea/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-10-05_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_5.30.41.png)

## 4. 강제(force) push 수행하기

```
git push origin 경로 --force
git push origin 경로 --f

예시) feature/#3 branch에서 작업중이라면?
**git push origin feature/#3 --force** 입력!
```

- `-force` (`-f`로도 표기가능) 명령어는 원격 저장소의 내용이 로컬 저장소의 내용과 일치하도록 원격 저장소의 변경사항들을 강제로 덮어씌운다.
- 만약 Protection rule 이 적용되어 있다면 rule 을 잠시 해제한 후 push 를 해야함 아래와 같은 문구가 뜰 것
    
    ![스크린샷 2023-10-05 오후 5.16.37.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/b30da6c0-cf83-445e-93e4-c7897231cef2/7cc75bfa-5aaa-4ab0-b9b9-138adb792216/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-10-05_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_5.16.37.png)
    
- 정상적으로 된 모습
    
    ![스크린샷 2023-10-05 오후 5.32.23.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/b30da6c0-cf83-445e-93e4-c7897231cef2/f0e86fb8-7c67-465a-9e77-98f657b0600e/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-10-05_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_5.32.23.png)
    

그리고 github를 가보면? 정상적으로 push가 이루어져 있는 것을 볼 수 있다.

- 비상탈출… rebase 상태에서 터미널을 꺼버리거나 하면 아래처럼 $ git rebase --abort 처럼 rebase 하기 이전으로 되돌릴 수 있다.

![스크린샷 2023-10-05 오후 5.34.03.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/b30da6c0-cf83-445e-93e4-c7897231cef2/4d34b98c-dd75-4ccf-a7cf-4b8ffb043542/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-10-05_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_5.34.03.png)

### **💥 주의사항**

force 명령어는 검색해보면 절대 사용하지 말라는 내용이 많을 정도로..원격 저장소의 commit들이 유실될 수 있어 굉장히 조심히 사용해야한다. 특히 해당 원격 저장소를 **다른 사용자들과 공유하는 상황이라면 사용하지 않는게 좋다.** (나는 혼자 수행하는 프로젝트에서 해당 문제가 발생해 사용했다.)

다른 사용자의 작업물에 강제로 덮어쓰기가 이루어져, 다른 사용자들의 작업과 원격 저장소 내용의 연결을 끊는 재앙을 가져올 수 있기 때문. 반드시 잘 알고 사용하자.