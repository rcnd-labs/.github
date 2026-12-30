# rcnd labs 🦝

작지만 쓸모 있는 도구를 만들어 갑니다. 최소한의 리소스의 서버에서 동작하지만, 상용환경에서 사용할 수 있는 정도의 퍼포먼스와 기능을 제공하는 제품을 만들려고 합니다.
기본적으로 Go 를 기반으로 개발하지만, 다양한 기술을 더해서, 서버, 데스크탑 앱, iOS 앱 등을 만들고 있습니다.

## 공개 프로젝트

| 프로젝트 | 소개 |
|---|---|
| [**zzul**](https://github.com/rcnd-labs/zzul) | 별도의 DB 서버 없이 운영하는 경량 단축 URL 서비스. 실행 파일 하나로 간단하게 설치가 가능합니다. 내부적으로 SQLite 를 사용하며, Litestream 으로 복제·복구합니다. ([안내 페이지](https://rcnd-labs.github.io/zzul/)) |
| [**licnt**](https://github.com/rcnd-labs/licnt) | 쿠키를 쓰지 않는 경량 웹 방문 분석 서비스. Cloud Run 에서 SQLite 와 Litestream 으로 운영하며, 방문 수 집계와 관리자 화면, 통계 조회 API 를 제공합니다. |
| [**lipot**](https://github.com/rcnd-labs/lipot) | 가벼운 Key-Value 저장 서버. 경량 VM 하나에서 운영이 가능하며, SQLite 를 기반으로 합니다. Value의 TTL·버전을 관리하며, API Key를 통한 인증을 제공합니다. |
| [**rcnd-go**](https://github.com/rcnd-labs/rcnd-go) | RCND 프로젝트들이 함께 쓰는 Go 라이브러리. 앱의 라이프사이클, 컨텍스트 관리, 로깅, `database/sql` 기반의 DB 사용 등을 위한 공통을 제공합니다. |

## 라이선스와 후원

공개 프로젝트는 MIT 라이선스입니다. 도움이 되었다면 [커피 한 잔](https://buymeacoffee.com/rcndlabs)으로 응원해 주세요.
