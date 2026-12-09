# Alcoyoonbin Frontend

## 기술 스택

| 영역                 | 기술               |
| -------------------- | ------------------ |
| UI                   | React + TypeScript |
| 개발 환경            | Vite               |
| 스타일               | SCSS + CSS Modules |
| 디자인 토큰          | CSS Variables      |
| 라우팅               | React Router       |
| 전역 클라이언트 상태 | Redux Toolkit      |
| 서버 상태            | TanStack Query     |
| API 통신             | Axios              |
| 아이콘               | Lucide React       |

## 로컬 실행

1. `yarn install`로 의존성을 설치합니다.
2. `yarn dev`로 개발 서버를 실행합니다.

## 폴더 구조

```

src/
├── app/                              # 애플리케이션 초기 설정
│   ├── router/
│   │   └── index.tsx                 # 전체 라우팅 설정
│   └── providers/
│
├── pages/                            # 화면 단위 페이지 관리
│   ├── Login/
│   │   └── LoginPage.tsx             # 로그인 페이지
│   ├── Dashboard/
│   │   └── DashboardPage.tsx         # 대시보드 페이지
│   ├── Task/
│   │   ├── TaskListPage.tsx          # 업무 목록 페이지
│   │   └── TaskDetailPage.tsx        # 업무 상세 화면
│   ├── Product/
│   │   ├── ProductListPage.tsx       # 상품 목록 페이지
│   │   ├── ProductRegisterPage.tsx   # 상품 등록 페이지
│   │   ├── ProductDetailPage.tsx     # 상품 상세 페이지
│   │   └── ProductApprovalPage.tsx   # 상품 승인 페이지
│   └── Order/
│       ├── OrderListPage.tsx         # 발주 목록 페이지
│       ├── OrderRegisterPage.tsx     # 발주 등록 페이지
│       └── OrderDetailPage.tsx       # 발주 상세 페이지
│
├── features/                         # 기능별 컴포넌트 및 비즈니스 로직
│   ├── auth/                         # 로그인 및 인증 관련 기능
│   ├── dashboard/                    # 대시보드 관련 기능
│   │
│   ├── task/                         # 업무관리 관련 기능
│   │   ├── components/              # 업무관리 전용 컴포넌트
│   │   │   └── index.ts             # 업무 컴포넌트 export 관리
│   │   ├── hooks/                   # 업무관리 전용 커스텀 훅
│   │   │   └── index.ts             # 업무 훅 export 관리
│   │   ├── api/                     # 업무 조회, 등록, 삭제 API
│   │   │   └── index.ts             # 업무 API export 관리
│   │   ├── types/                   # 업무 관련 타입 정의
│   │   │   └── index.ts             # 업무 타입 export 관리
│   │   └── utils/                   # 업무 관련 유틸리티 함수
│   │       └── index.ts             # 업무 유틸리티 export 관리
│   │
│   ├── product/                      # 상품관리 관련 기능
│   │   ├── components/              # 상품관리 전용 컴포넌트
│   │   │   ├── ProductForm/         # 상품 입력 폼
│   │   │   ├── ProductImageUpload/  # 상품 이미지 업로드
│   │   │   ├── ProductOptionTable/  # 상품 옵션 테이블
│   │   │   └── index.ts             # 상품 컴포넌트 export 관리
│   │   ├── hooks/                   # 상품 관련 상태 및 로직
│   │   │   └── index.ts             # 상품 훅 export 관리
│   │   ├── api/                     # 상품 조회, 등록, 수정 API
│   │   │   └── index.ts             # 상품 API export 관리
│   │   ├── types/                   # 상품 관련 타입 정의
│   │   │   └── index.ts             # 상품 타입 export 관리
│   │   └── utils/                   # 원가, 마진 계산 및 입력값 검증
│   │       └── index.ts             # 상품 유틸리티 export 관리
│   │
│   └── order/                        # 발주관리 관련 기능
│       ├── components/              # 발주관리 전용 컴포넌트
│       │   └── index.ts             # 발주 컴포넌트 export 관리
│       ├── hooks/                   # 발주관리 전용 커스텀 훅
│       │   └── index.ts             # 발주 훅 export 관리
│       ├── api/                     # 발주, 입고, 검수 관련 API
│       │   └── index.ts             # 발주 API export 관리
│       ├── types/                   # 발주 관련 타입 정의
│       │   └── index.ts             # 발주 타입 export 관리
│       └── utils/                   # 발주 금액 및 수량 계산 함수
│           └── index.ts             # 발주 유틸리티 export 관리
│
├── shared/                           # 프로젝트 전역 공통 모듈
│   ├── components/                  # 공통 UI 컴포넌트
│   │   ├── Button/                  # 버튼
│   │   ├── Input/                   # 입력 필드
│   │   ├── Select/                  # 선택 필드
│   │   ├── Modal/                   # 모달
│   │   ├── Table/                   # 테이블
│   │   ├── Pagination/              # 페이지네이션
│   │   ├── Checkbox/                # 체크박스
│   │   ├── Badge/                   # 상태 표시
│   │   ├── Loading/                 # 로딩 UI
│   │   └── index.ts                 # 공통 컴포넌트 export 관리
│   │
│   ├── hooks/
│   │   └── index.ts                 # 공통 커스텀 훅 export 관리
│   ├── utils/
│   │   └── index.ts                 # 공통 유틸리티 함수 export 관리
│   ├── constants/
│   │   └── index.ts                 # 공통 상수 export 관리
│   ├── types/
│   │   └── index.ts                 # 공통 타입 export 관리
│   └── api/
│       └── index.ts                 # 공통 API 모듈 export 관리
│
├── layouts/                          # 페이지 공통 레이아웃
│   ├── MainLayout/                  # 관리자 메인 레이아웃
│   ├── AuthLayout/                  # 로그인 레이아웃
│   ├── Header/                      # 상단 헤더
│   ├── Sidebar/                     # 사이드바 및 메뉴
│   └── index.ts                     # 레이아웃 export 관리
│
├── store/                            # Redux 전역 상태 관리
│   └── index.ts                     # Redux Store 설정 및 export
│
├── assets/                           # 정적 리소스
│   ├── images/                       # 이미지
│   ├── icons/                        # 아이콘
│   └── fonts/                        # 폰트
│
├── styles/                           # 전역 스타일 관리
│   ├── _variables.scss              # 색상, 폰트, 간격 등 디자인 변수
│   ├── _mixins.scss                 # SCSS 공통 믹스인
│   ├── _reset.scss                  # 브라우저 기본 스타일 초기화
│   └── global.scss                  # 전역 스타일
│
├── App.tsx                           # 최상위 애플리케이션 컴포넌트
└── main.tsx                          # 애플리케이션 진입점

```

#### Directory Rules

- pages/ : 라우팅에 연결되는 페이지 단위의 화면을 관리하다.
- features/ : 특정 업무에 종속된 컴포넌트, API, 커스텀 훅 및 비즈니스 로직을 관리한다.
- shared/ : 특정 업무에 종속되지 않는 공통 컴포넌트 및 재상용 가능한 모듈을 관리한다.
- layouts/ : 페이지의 공통 레이아웃을 관리한다.
- store/ : Redux를 활용한 전역 상태를 관리한다.
- assets/ : 이미지, 아이콘, 폰트 등 정적 리소스를 관리한다.
- styles/ : 전역 스타일 및 디자인 시스템 관련 스타일을 관리한다.

#### Development Conventions

- 컴포넌트 및 페이지 이름은 PascalCase를 사용한다.
- 일반 함수 및 커스텀 훅은 camelCase를 사용한다.
- 커스텀 훅은 use 접두사를 사용한다.
- 컴포넌트별 스타일은 SCSS Modules를 사용한다.
- 특정 기능에서만 사용하는 코드는 해당 features 내부에서 관리한다.
- 여러 기능에서 공통으로 사용하는 범용 코드는 sheared에서 관리한다.
- 불필요한 폴더 및 파일은 사전에 생성하지 않고 개발 과정에서 필요한 경우 추가한다.
- 데스트콥과 모바일 환경을 고려하여 반응형 UI를 구현한다.

#### Import & Export Conventions

- Barrel Export 패턴을 적용하여 외부에서 사용하는 모듈을 index.ts에서 관리한다.
- 컴포넌트, 커스텀 훅, 유틸리티 함수, API, 타입 등은 역할별로 export를 관리한다.
- Path Alias(@/)를 적용하여 src/ 기준으로 경로를 사용한다.
- 외부에 공개할 모듈만 명시적으로 export한다.
- 순환 참조를 방지하기 위해 동일 모듈 내부의 파일은 직접 import 한다.
- 불필요한 Barrel File 생성 및 과도한 중첩 export는 지양한다.
