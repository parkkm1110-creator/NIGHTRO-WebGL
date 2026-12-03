# NIGHTRO WebGL 011 배포 기록

- 011 릴리스 태그는 `webgl-011-20261202`이며 배포 자산은 `Build_011.zip`이다.
- 첫 배포는 Actions에서 성공했지만 공개 페이지가 이전 빌드를 반환했다. 두 작업은 서로 다른 아티팩트를 같은 Pages 빌드 버전으로 제출했다. 이 배포 기록 커밋에서 같은 011 릴리스 태그로 Pages 워크플로를 다시 실행한다.

[011 릴리스](https://github.com/parkkm1110-creator/NIGHTRO-WebGL/releases/tag/webgl-011-20261202) · [첫 배포 실행](https://github.com/parkkm1110-creator/NIGHTRO-WebGL/actions/runs/46903072204)


## 2026-12-03 Build 014 재배포 (WebGL 엔진음 최초 시동 + 재시작 수정)
- Release tag: `webgl-014-20261203`
- Asset (`Build_011.zip` from `BuildTest/014`): 400904799 bytes, SHA-256 `8DEAB187351B72A547D30668EAAE813D64F9C9C7412D08F42D6974A459D24A60`
- Fix: `CSREngineAudioPlayer` WebGL loop defer during `AudioListener.pause` and loop re-arm on pause release.


## 2026-12-03 Build 016 재배포 (정상 에디터 재빌드 — 모바일 열간 입력 + 엔진음 핫픽스 통합)
- Release tag: `webgl-016-20261203`
- Asset (`Build_011.zip` from `BuildTest/016`, Missing Scripts=0, Errors=0): 400905952 bytes, SHA-256 `A4FC6886864B3D9B6EAB89D85F70F946C17838FDDB4565BDCE9B57B54F8330AD`
