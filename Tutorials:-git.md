## Tutorials

인터액티브 (Interactive)
- <https://try.github.io>

English
- <http://sp18.datastructur.es/materials/guides/using-git.html>

한글
- <https://github.com/KennethanCeyer/tutorial-git> 👍
- <https://nolboo.kim/blog/2013/10/06/github-for-beginner/>

## 디카페 리포
위 투토리얼중 하나를 골라 해보셨다고 가장하겠습니다 (특히 따봉 해놓은 링크는 엄청 잘 나와있습니다).

### 1. 클론잉
일단 터미널에서 디카페 폴더를 원하는 장소로 들어갑니다. 
```
cd <원하시는 폴더>
```

저는 여기서 `/Users/bohuim/Documents/`에 받도록 하겠습니다.  
<img src="https://i.imgur.com/PfaxQRS.png" alt="iterm cd" height="400" />

리포의 링크를 따와서  
<img src="https://i.imgur.com/yM3Q9wL.png" alt="Get github repo link" height="300" />

터미널에서 클론을 해주시고  
```
git clone https://github.com/berkeley-decafe/decafe-sp18.git
```

폴더로 들어가줍니다
```
cd decafe-sp18
```

<img src="https://i.imgur.com/Pz3cHNl.png" alt="cd into repo" height="400" />



### 2. 그룹 브랜치 & 폴더
새로 클론된 리포는 보통 `master`브랜치에서 있는데, 자신의 그룹 `groupX`브랜치로 옴겨줍시다.  
자신의 그룹번호는 단톡의 사진에서 참고하시고, 저는 `group2`입니다.

일단 자신의 `groupX`로 옴기는걸 시도
```
git checkout groupX
```

이미 누군가가 만들었다면 밑에처럼 스위치를 했다고 뜹니다.  
<img src="https://i.imgur.com/dy3qbnz.png" alt="cd into repo" height="400" />


아직 아무도 안했다면 에러를 던지니, `checkout`을 하면서 만들어 줍시다.
```
git checkout -b groupX
```
<img src="https://i.imgur.com/x3nCkFk.png" alt="cd into repo" height="400" />

그리고 같은 이름의 그룹 폴더가 없으면 만들어주세요
```
mkdir groupX
```


### 3. 푸쉬
위에서 만드신 그룹폴더에 원하시는 작업을 하시면 됩니다.

그러면 `status`를 돌렸을때 뭔가 바뀌거나 아직 더해지지 않은 파일/폴더가 있다고 뜨는데
<img src="https://i.imgur.com/QpoyCEy.png" alt="git status after work" height="400" />

더하고 커밋을 해줍니다.
```
git add -A
git commit -m "Did some preprocessing work"
```
<img src="https://i.imgur.com/CkG6gvh.png" alt="git add & push" height="400" />

그리고 마지막으로 깃헙에 같은 `groupX`브랜치로 푸시를 해주시면
```
git push origin groupX
```
<img src="https://i.imgur.com/MjPrFVl.png" alt="cd into repo" height="400" />

깃헙에 브랜치가 생기셨다는걸 확인할 수 있습니다.  
<img src="https://i.imgur.com/a1A33pK.png" alt="cd into repo" height="200" />

일단 여기서 클론, 에딧, 푸시는 **끝**. 
 
이미 작업을 하고있는 깃 리포는 풀 `pull`, 머지 `merge`, 리배이스 `rebase` 라는 좀 더 어려운 커멘드들이 있습니다.