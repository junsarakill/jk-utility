# jk-utility

```markdown
# jk-utility 서브모듈(Submodule) 연동 및 관리 가이드

이 문서는 jk-utility 레포지토리를 다른 프로젝트(메인 레포지토리)의 Git 서브모듈로 추가하고 관리하는 절차를 안내합니다.

---

## 1. 서브모듈 추가 (최초 1회)

메인 레포지토리의 루트 디렉토리에서 아래 명령어를 실행하여 서브모듈을 등록합니다.

```bash
# 기본 경로(루트/jk-utility)에 추가할 경우
git submodule add https://github.com/junsarakill/jk-utility.git

# 특정 하위 폴더(예: libs/jk-utility)에 추가할 경우
git submodule add https://github.com/junsarakill/jk-utility.git libs/jk-utility
```

명령어를 실행하면 `.gitmodules` 파일과 서브모듈 디렉토리가 생성됩니다. 변경 사항을 메인 레포지토리에 커밋합니다.

```bash
git add .gitmodules jk-utility
git commit -m "Add jk-utility as a submodule"
git push origin main
```

---

## 2. 서브모듈이 포함된 프로젝트 클론(Clone)하기

서브모듈이 적용된 메인 레포지토리를 새로 클론할 때는 서브모듈의 코드까지 함께 받아와야 합니다.

### 방법 A: 클론과 동시에 서브모듈 초기화 (권장)
```bash
git clone --recurse-submodules <메인_레포지토리_URL>
```

### 방법 B: 일반 클론 후 수동으로 서브모듈 가져오기
이미 `git clone`을 진행한 상태라면 아래 명령어를 순서대로 입력합니다.
```bash
git submodule init
git submodule update
```

---

## 3. 서브모듈 최신 버전으로 업데이트하기

원본 `jk-utility` 레포지토리에 새로운 커밋이 올라왔을 때, 메인 프로젝트에 반영하는 방법입니다.

```bash
# 서브모듈의 원격 저장소 최신 커밋 가져오기 및 병합
git submodule update --remote --merge
```

업데이트 후에는 메인 레포지토리에서 변경된 서브모듈의 커밋 포인터를 기록해 주어야 합니다.

```bash
git add jk-utility
git commit -m "Update jk-utility submodule to latest version"
git push origin main
```

---

## 4. 서브모듈 제거하기

프로젝트에서 더 이상 서브모듈을 사용하지 않을 때 완전히 삭제하는 절차입니다. (경로가 `jk-utility`인 경우 기준)

```bash
# 1. 서브모듈 등록 해제
git submodule deinit -f jk-utility

# 2. .git/modules 내부의 캐시 디렉토리 삭제
rm -rf .git/modules/jk-utility

# 3. Git 추적에서 제거 및 디렉토리 삭제
git rm -f jk-utility

# 4. 변경 사항 커밋
git commit -m "Remove jk-utility submodule"
```

## 5. 서브모듈 사용 설정

서브모듈 스크립트를 바로 사용하지 않고, JKUtility.ahk 로 상속 받아 사용하여 메인 레포지토리 별로 커스텀하여 사용합니다.

```bash
#Include Lib/jk-utility-for-jk-bg-utilities/JKUtilityBase.ahk

class JKUtility extends JKUtilityBase
{

}
```
