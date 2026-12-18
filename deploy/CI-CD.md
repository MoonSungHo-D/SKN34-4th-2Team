# main CI/CD 운영

이 설정은 기존 Django EC2·AI EC2·S3·CloudFront를 사용한다. 새 서버는 만들지 않는다.

- develop/main 대상 PR 및 두 브랜치의 push에서 자동 검증한다. 배포 스크립트 테스트, React 테스트·빌드, API/AI 이미지 빌드·회귀 테스트를 유지한다.
- 개인 저장소 소유자가 [verify-and-deploy](https://github.com/MoonSungHo-D/SKN34-4th-2Team/actions/workflows/deploy.yml) → Run workflow → main → **AWS 운영 배포** 체크 → Run workflow 순서로 실행한다.
- 체크하지 않거나 다른 브랜치를 선택하면 검증만 한다. 배포 실행과 재실행은 최초 실행자와 재실행자가 모두 저장소 소유자여야 한다. 이전 버전의 실행을 재실행하면 당시 워크플로가 적용되므로 최신 main에서 새로 실행한다.
- 배포용 산출물 저장과 업로드는 수동 배포에만 수행한다. 검증에 성공하면 deploy 작업에서 OIDC로 AWS 역할을 사용한다. 장기 AWS 키나 EC2 SSH 키를 GitHub에 저장하지 않는다.
- 역할: `arn:aws:iam::711425439897:role/skn34-github-main-deploy`. 정책은 `iam/github-main-*.json`. 기존 ECR 2개, EC2 2대의 SSM 명령, 웹 버킷, CloudFront invalidation에 한정한다.

## 배포 순서

### 문서 변경 분기

모든 PR·push에서 `changes` 작업이 변경 분류 테스트와 파일 비교를 실행한다. 문서만 바뀌면 `verify`와 `deploy` 작업은 건너뛴다. 워크플로 자체는 완료 상태를 남겨 PR 검사 대기가 발생하지 않게 한다.

- 문서 범위: 각 폴더의 `README.md`, `docs/` 아래 Markdown·PDF·이미지·XLSX, `assets/readme_image/` 아래 이미지. 정확한 확장자는 `deploy/changed_scope.py`에 정의한다.
- 그 외 변경은 전체 검증 대상이다. 앱 코드·환경 설정·의존성·워크플로 변경이 문서와 섞여 있어도 전체 검증한다. 프롬프트 등 실행에 쓰일 수 있는 다른 위치의 Markdown은 문서로 간주하지 않는다.
- PR은 base와 head의 merge-base부터 전체 변경을, push는 이벤트의 before부터 after까지 비교한다. 이름 변경은 이전·새 경로를 모두 검사하므로 코드를 문서 경로로 이동해도 생략하지 않는다.
- 이력 조회 오류는 작업 실패로 처리한다. 새 브랜치의 첫 push 및 수동 실행은 전체 검증한다. 수동 배포를 선택하면 문서만 바뀌었어도 배포한다.

### 수동 배포

1. 테스트를 통과한 동일 이미지 산출물을 ECR에 push하고 digest를 고정한다.
2. 각 서버의 현재 이미지·환경 파일을 `/opt/skn34-lms/releases/<commit>-<run>-<attempt>/`에 권한 제한 백업한다.
3. 새 이미지를 pull하고 Django `migrate --check`로 DB 스키마가 이미 준비됐는지 확인한다. 자동 migration은 하지 않는다.
4. worker의 새 작업 수신을 잠시 멈추고 처리 중인 작업이 끝나기를 기다린다.
5. AI → API/worker 순서로 교체한다. 준비 응답과 worker 작업 등록 확인 후 Nginx를 갱신하고 worker 수신을 재개한다.
6. React 파일을 올린다. 기존 해시 자산은 삭제하지 않고 index를 마지막에 교체한다.
7. CloudFront 갱신 완료, 공개 index 일치, 익명 API 401 응답을 확인한다.

## 유지되는 운영 설정

서버에 적용된 Compose 오버레이와 production_settings.py를 그대로 사용한다. 이번 파이프라인은 운영 설정 파일 업데이트를 자동 적용하지 않는다. 해당 파일 변경은 별도 검토·반영이 필요하다.
`.env`는 이미지 선택 키만 변경한다. OpenAI/GitHub/DB 비밀값, AI 캐시, 비활성화된 정기 작업을 유지한다. 현재 공부방 GitHub 인증과 자동 출제는 시연 범위에서 제외되어 있다.

## 실패와 복구

- 확인된 배포 실패: 시도한 두 서버 모두 이전 이미지로 복구하고 worker 수신을 재개한다. 업로드 중 덮어쓴 기존 비해시 웹 파일도 복원하고 CDN을 다시 갱신한다. 새로 추가된 파일과 해시 자산은 남겨둔다.
- DB는 자동 변경하지 않아 이전 이미지로 되돌리는 동안 schema undo를 하지 않는다.
- SSM 결과가 장시간 불명확한 경우에는 진행 중인 적용과 복구가 충돌하지 않도록 자동 복구를 시작하지 않는다. `release-result.json` 및 Actions 요약의 명령 ID를 확인한 후 수동 복구한다.
- Actions 강제 종료·러너 유실에서는 자동 복구가 보장되지 않는다. EC2의 위 백업 경로와 SSM 이력으로 확인해야 한다.
- 배포는 순차 교체이므로 잠깐의 요청 실패 가능성이 있으며 무중단 구성이 아니다.
- 커밋의 기능 검증이 끝난 다음 develop→main을 병합한다. 이 CI/CD PR 자체는 main 기능 최종 배포 승인을 의미하지 않는다.

## 검증 범위

PR의 verify job은 AWS 운영 권한 없이 실행된다. main 배포 및 OIDC 실제 인증의 최종 확인은 최초 main 배포 시 수행된다. 부분 회귀 테스트와 상태 확인은 실제 사용자 첨삭 품질·전체 화면 동작 검증을 대체하지 않는다.

## 원본 팀 저장소의 GitHub OIDC 식별자

아래 값은 원본 팀 저장소 기준이며 개인 포크에 그대로 적용하지 않는다.
`repo:SKNETWORKS-FAMILY-AICAMP@169222902/SKN34-4th-2Team@1373784236:ref:refs/heads/main`

AWS 신뢰 정책은 위 값과 `aud=sts.amazonaws.com`을 정확히 일치시킨다. 이름만 있는 과거 형식으로 되돌리면 `AssumeRoleWithWebIdentity`가 거절된다. 다른 저장소에 적용할 때는 그 저장소의 실제 식별자를 확인하며, 오류를 피하려고 와일드카드로 범위를 넓히지 않는다.
