# [LG CNS 8기] 3일차 TIL ::: Git 8강 - GitHub 원격 저장소와 Push·Pull 실습

## 오늘의 학습 키워드
- -u :  **`--set-upstream`**의 줄임말. 첫 푸시와 함께 로컬 main이 origin/main을 추적하도록 설정하는 명령

## 공부한 내용
- github repository 원격 목록 확인 
```
    $git remote -v
    origin  https://github.com/littlebeluga/git_demo.git (fetch)
    origin  https://github.com/littlebeluga/git_demo.git (push)
```

- git clone : 관리 내역을 포함하여 로컬로 받는 명령여
- git push -u origin main
    - -u는 **`--set-upstream`**의 줄임말
    - 첫 푸시와 함께 로컬 main이 origin/main을 추적하도록 설정하는 명령
    - 로컬 브랜치가 앞으로 어떤 원격 브랜치를 기본으로 추적할지 설정
    - 이후에는 git push 만 사용 가능

- git pull : 원격에서 변경된 내역 로컬 sync 맞추기
- push 하기 전에는 항상 pull 받은 후 진행 : merge, rebase
    - git pull --no-rebase ( merge )