# Nx

- 현재 가장 많은 기능을 제공하는 모노레포를 위한 도구. 개발자 생산성 향상, CI 성능 최적화, 코드 품질 유지를 위한 최고 수준의 도구
- 오픈 소스이면서 Nx Cloud 유료 상품을 통해 원격 캐싱 및 분산 태스크 수행과 같은 수준 높은 기능을 간편하게 제공
- 버전이 올라가면서 사용법이 추가되거나 바뀔 수 있음. 설정을 다양하고 세밀하게 할 수 있음. 중요한 것은 사용자가 어떻게 사용하게 하려는 것인지에 대한 방향성.

## Nx 주요 기능 - Run Task
- nx는 단일 스페이스 혹은 전체 워크 스프레이스들에 대한 태스크 수행 명령어를 가짐
- 단일 워크스페이스 태스크 실행 - nx build my-app
- 전체 워크스페이스들에 대한 태스크 실행 - nx run-many -t build
- 전체 워크스페이스들에 대한 여러 태스크 실행 - nx run-many -t build test

## Nx 주요 기능 - Cache Task Results
- 캐싱 기능을 제공. 태스크 실행 명령어를 실행하면, 여러방식의 설정 파일로부터 캐싱을 어떻게 하는지 체크
- nx.json / project.json / package.json 등을 이용해서 설정

## Nx 주요 기능 - Use Remote Caching
- Nx Cloud를 활용해서 손쉽게 사용이 가능 - nx connect-to-nx-cloud

## Nx 주요 기능 - Distribution Task Execution
- 레포지토리의 핵심이 수정되어 모든 작업을 CI에서 실행해야 하는 경우, 성능을 개선할 수 있는 유일한 방법은 에이전트 작업을 더 추가하고 작업을 효율적으로 병렬화하는 것.
- Nx Cloud에 연결하고(nx connect-to-nx-cloud), CI에서 DTE를 활성화합니다. (nx generate @nrwl/workspace:ci-workflow --ci=github)

## Nx 주요 기능 - Explore the Graph
- 모노레포 안에 있는 모든 패키지 간의 의존성 그래프를 생성합니다.
- 인터렉티브합니다. (nx graph)

## Nx 주요 기능 - Automate Updating Dependencies
- 사용하는 package versions 들을 업데이트 하거나, 여러가지 도구들의 설정을 업데이트 하거나 심지어 소스코드도 마이그레이션을 자동으로 수행

## Nx 주요 기능 - Enforce Module Boundaries
- 코드 분석을 사용하여 프로젝트가 서로의 잘 정의된 공용 API 에만 의존할 수 있도록 합니다.
- 또한 프로젝트가 서로 의존할 수 있는 방식에 선언적으로 제약을 가할 수 있음
- Lint 설정을 이용해서 선언적으로 설정한 내용을 바탕으로 제약을 가할 수 있음

## Nx 주요 기능 - Integrate with Editors
- Nx Console for VSCode

## NX 주요 기능 - Plugin Features
- 공통적으로 사용 가능한 실행기나 코드를 생성해내는 생성기를 플러그인으로 작성하고 서로 공유할 수 있습니다.

## 정리
- nx는 가장 강력한 기능들을 가지고 있는 모노레포 빌드 시스템
- 간단하게 사용할 수도 있고, 수 많은 세부 옵션을 이용해서 프로젝트를 세밀하게 설정할 수 있음
- 캐싱과 오케스트레이션을 위한 좋은 도구이며, 메이커가 직접 제공하는 클라우드 서비스를 통해 원격 캐싱과 분산 작업 수행이 가능
- 업데이트가 빠르게 이뤄지고 있으며, 반드시 사용하지 않는 기능들도 많이 가지고 있음