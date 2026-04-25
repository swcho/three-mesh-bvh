---
project: three-mesh-bvh
analyzed_at: 2026-03-11
language: JavaScript / TypeScript (three.js ecosystem)
---

# three-mesh-bvh 전체 분석

## Phase 1: 프로젝트 개요

### 프로젝트 목적

three-mesh-bvh는 [three.js](https://threejs.org/) 메시에 대한 레이캐스팅과 공간 쿼리를 가속하기 위한 **Bounding Volume Hierarchy(BVH)** 구현체다. 80,000 폴리곤 모델에 대해 500개 레이를 60fps로 캐스팅할 수 있으며, 레이캐스팅 외에도 shapecast, 거리 계산, 충돌 감지, GPU 패스 트레이싱 등 다양한 공간 쿼리를 지원한다. npm 패키지 `three-mesh-bvh` (v0.9.9)로 배포되며, `three >= 0.159.0`을 peer dependency로 갖는다.

### 기술 스택

| 항목 | 내용 |
|------|------|
| **언어** | JavaScript (ES Modules), TypeScript (타입 선언) |
| **런타임** | 브라우저 (WebGL/WebGPU) |
| **핵심 의존성** | `three` (peer dependency) |
| **빌드** | Rollup (UMD/ESM 번들), Rollup preprocess (템플릿 → direct/indirect 코드 생성) |
| **예제 서버** | Vite |
| **테스트** | Vitest + jsdom |
| **린트** | ESLint 9 + TypeScript `--noEmit` |

### 디렉토리 구조

```
three-mesh-bvh/
├── src/                          # 소스 코드 (76파일, ~13,500 LOC)
│   ├── core/                     # BVH 핵심 로직
│   │   ├── BVH.js                # 추상 BVH 기반 클래스
│   │   ├── BVHNode.js            # 노드 데이터 구조
│   │   ├── Constants.js          # 상수 (전략, 노드 포맷 등)
│   │   ├── GeometryBVH.js        # BufferGeometry 기반 BVH
│   │   ├── MeshBVH.js            # 삼각형 메시 BVH (직렬화 포함)
│   │   ├── LineBVH.js            # 라인 지오메트리 BVH
│   │   ├── PointsBVH.js          # 포인트 클라우드 BVH
│   │   ├── ObjectBVH.js          # 씬 오브젝트 계층 BVH
│   │   ├── SkinnedMeshBVH.js     # 스킨 메시 BVH
│   │   ├── build/                # BVH 구축 알고리즘
│   │   │   ├── buildTree.js      # 재귀적 트리 분할
│   │   │   ├── splitUtils.js     # CENTER/AVERAGE/SAH 분할 전략
│   │   │   ├── sortUtils.js      # 파티셔닝
│   │   │   ├── computeBoundsUtils.js
│   │   │   ├── buildUtils.js     # 노드 → ArrayBuffer 팩킹
│   │   │   └── geometryUtils.js  # 인덱스/범위 유틸
│   │   ├── cast/                 # 공간 쿼리 알고리즘
│   │   │   ├── raycast.template.js         # 레이캐스트 (템플릿)
│   │   │   ├── raycastFirst.template.js    # 최근접 레이캐스트
│   │   │   ├── shapecast.js                # Shape 캐스트
│   │   │   ├── bvhcast.js                  # BVH-vs-BVH 캐스트
│   │   │   ├── closestPointToPoint.js      # 최근접 점 탐색
│   │   │   ├── closestPointToGeometry.template.js
│   │   │   ├── intersectsGeometry.template.js
│   │   │   ├── refit.template.js           # BVH 리피팅
│   │   │   └── *.generated.js              # 생성된 direct/indirect 변형
│   │   └── utils/                # 노드 버퍼 접근, 반복 유틸
│   ├── math/                     # 수학 유틸리티
│   │   ├── ExtendedTriangle.js   # SAT 기반 삼각형 교차 검사
│   │   ├── OrientedBox.js        # OBB (Oriented Bounding Box)
│   │   ├── SeparatingAxisBounds.js
│   │   └── MathUtilities.js
│   ├── objects/                  # Three.js 헬퍼 오브젝트
│   │   └── BVHHelper.js          # 디버그 시각화 헬퍼
│   ├── utils/                    # 유틸리티
│   │   ├── ExtensionUtilities.js # Three.js 프로토타입 확장
│   │   ├── StaticGeometryGenerator.js # 스킨드메시 → 정적 지오메트리
│   │   ├── TriangleUtilities.js
│   │   └── ...
│   ├── webgl/                    # WebGL 셰이더 통합
│   │   ├── MeshBVHUniformStruct.js  # BVH → GPU 텍스처 변환
│   │   ├── VertexAttributeTexture.js # 버퍼 → 텍스처 래퍼
│   │   ├── BVHShaderGLSL.js
│   │   └── glsl/                 # GLSL 셰이더 코드
│   ├── webgpu/                   # WebGPU WGSL 셰이더
│   │   ├── bvh_ray_functions.wgsl.js
│   │   ├── common_functions.wgsl.js
│   │   └── distance_functions.wgsl.js
│   ├── workers/                  # WebWorker 비동기 생성
│   │   ├── GenerateMeshBVHWorker.js
│   │   ├── ParallelMeshBVHWorker.js
│   │   └── utils/
│   ├── debug/                    # 디버그/검증 유틸
│   │   └── Debug.js
│   ├── index.js                  # 메인 진입점
│   └── index.d.ts                # TypeScript 타입 선언
├── build/                        # 빌드 산출물 (UMD, ESM)
├── test/                         # Vitest 테스트
├── example/                      # 데모 예제 (Vite 기반)
├── benchmark/                    # 벤치마크 스크립트
├── scripts/                      # 빌드/유지보수 스크립트
└── docs/                         # 문서
```

### 아키텍처 패턴

1. **Template Method 패턴**: `BVH` 추상 클래스가 `writePrimitiveBounds()`, `getRootRanges()` 등을 추상 메서드로 선언하고, 서브클래스(`GeometryBVH`, `MeshBVH`, `LineBVH`, `PointsBVH`, `ObjectBVH`)가 구현
2. **코드 생성 (Preprocessing)**: `*.template.js` 파일을 rollup preprocess 플러그인으로 `*.generated.js`와 `*_indirect.generated.js`로 복제하여 direct/indirect 접근 분기 제거 → 런타임 분기 오버헤드 최소화
3. **Packed ArrayBuffer**: 트리 노드를 `Float32Array`/`Uint32Array`로 팩킹하여 GC 없이 캐시 친화적으로 저장
4. **Monkey Patching**: Three.js 프로토타입(`Mesh.prototype.raycast`)을 확장 함수로 교체
5. **GPU Bridge**: CPU에서 구축한 BVH를 `DataTexture`로 변환하여 WebGL/WebGPU 셰이더에서 BVH 순회 가능

---

## Phase 2: 진입점 및 실행 흐름

### 진입점

- **라이브러리 진입점**: `src/index.js` — 모든 public API를 re-export
- **Worker 진입점**: `src/workers/index.js`
- **WebGPU 진입점**: `src/webgpu/index.js`

### 유스케이스 1: BVH 생성 및 레이캐스트

```mermaid
sequenceDiagram
    participant User as 사용자 코드
    participant Ext as ExtensionUtilities
    participant GBVH as GeometryBVH
    participant BVH as BVH (base)
    participant Build as buildTree
    participant Split as splitUtils
    participant Ray as raycast

    User->>Ext: geometry.computeBoundsTree()
    Ext->>GBVH: new MeshBVH(geometry, options)
    GBVH->>GBVH: ensureIndex(geometry)
    GBVH->>BVH: this.init(options)
    BVH->>Build: buildPackedTree(bvh, options)
    Build->>BVH: bvh.computePrimitiveBounds()
    Build->>Build: buildTree(bvh, bounds, offset, count)
    Build->>Split: getOptimalSplit(CENTER|AVERAGE|SAH)
    Split-->>Build: {axis, pos}
    Build->>Build: partition → 재귀 좌/우 분할
    Build->>Build: populateBuffer → ArrayBuffer 팩킹
    Build-->>BVH: bvh._roots = [ArrayBuffer]
    BVH-->>GBVH: 초기화 완료
    GBVH-->>Ext: geometry.boundsTree = bvh

    User->>Ext: mesh.raycast(raycaster, intersects)
    Ext->>GBVH: bvh.raycastObject3D(mesh, raycaster)
    GBVH->>Ray: raycast(bvh, root, side, ray, ...)
    Ray->>Ray: BVH 노드 순회 (IS_LEAF 체크)
    Ray->>Ray: intersectTris (리프에서 삼각형 교차)
    Ray-->>GBVH: hit results
    GBVH-->>User: intersects[]
```

### 유스케이스 2: Shapecast (형상 쿼리)

```mermaid
sequenceDiagram
    participant User as 사용자 코드
    participant MBVH as MeshBVH
    participant SC as shapecast.js

    User->>MBVH: bvh.shapecast({ intersectsBounds, intersectsTriangle })
    MBVH->>SC: shapecast(bvh, root, intersectsBounds, intersectsRange, boundsTraverseOrder)
    SC->>SC: BufferStack.setBuffer(root)
    SC->>SC: shapecastTraverse(nodeIndex)
    Note over SC: 리프: intersectsRangeFunc(offset, count)
    Note over SC: 내부노드: intersectsBoundsFunc(box) → CONTAINED이면 범위 전체 반환
    Note over SC: boundsTraverseOrder로 좌/우 순서 결정
    SC-->>MBVH: boolean result
    MBVH-->>User: true/false
```

### 유스케이스 3: GPU 패스 트레이싱 데이터 전송

```mermaid
sequenceDiagram
    participant User as 사용자 코드
    participant Uni as MeshBVHUniformStruct
    participant VAT as VertexAttributeTexture

    User->>Uni: uniform.updateFrom(bvh)
    Uni->>Uni: bvhToTextures(bvh, boundsTexture, contentsTexture)
    Note over Uni: BVH 노드 → R32G32B32A32F 텍스처로 변환
    Uni->>VAT: position.updateFrom(geometry.attributes.position)
    Uni->>VAT: index.updateFrom(geometry.index)
    Note over VAT: BufferAttribute → DataTexture 변환
    Uni-->>User: shader uniforms ready
    Note over User: GLSL 셰이더에서 bvh_ray_functions로 BVH 순회
```

---

## Phase 3: 핵심 모듈 심층 분석

### 3.1 `BVH` (src/core/BVH.js — 359 LOC)

- **책임**: BVH 자료 구조의 추상 기반 클래스. 트리 빌드, 노드 탐색, shapecast, bvhcast 등 프리미티브 타입에 독립적인 공통 로직 제공
- **주요 메서드**:
  - `init(options)` — BVH 빌드 트리거
  - `writePrimitiveBounds(i, buffer, offset)` — 추상: 프리미티브 바운드 기록
  - `computePrimitiveBounds(offset, count, targetBuffer)` — center+half-extents 형태로 변환
  - `shapecast(callbacks)` — 일반적 형상 쿼리
  - `bvhcast(otherBvh, callbacks)` — BVH 대 BVH 교차 쿼리
  - `getBoundingBox(target)` — 루트 바운딩 박스 반환
  - `shiftPrimitiveOffsets(offset)` — 인덱스 오프셋 조정
- **데이터 모델**: `_roots: ArrayBuffer[]` (팩킹된 노드 트리), `primitiveBuffer`, `_indirectBuffer`

### 3.2 `GeometryBVH` (src/core/GeometryBVH.js — 158 LOC)

- **책임**: `BufferGeometry` 기반 BVH의 공통 기반. 인덱스 관리, indirect 버퍼, 생성자에서 기하 검증
- **주요 export**: `GeometryBVH`, `generateIndirectBuffer()`
- **의존 관계**: `BVH`, `BufferUtils`, `geometryUtils`

### 3.3 `MeshBVH` (src/core/MeshBVH.js — 625 LOC)

- **책임**: 삼각형 메시 전용 BVH. 레이캐스트, closestPoint, intersectsGeometry, 직렬화/역직렬화 등 전체 API 제공
- **주요 export**: `MeshBVH`
- **주요 메서드**:
  - `static serialize(bvh)` / `static deserialize(data, geometry)`
  - `raycast(ray, side)` / `raycastFirst(ray, side)` — 레이캐스트
  - `raycastObject3D(object, raycaster, intersects)` — Three.js 통합
  - `closestPointToPoint(point, target, minThreshold, maxThreshold)`
  - `closestPointToGeometry(otherGeometry, otherMatrix, target1, target2)`
  - `intersectsSphere(sphere)` / `intersectsBox(box, boxMatrix)`
  - `intersectsGeometry(mesh, otherGeometry, otherMatrix)`
  - `refit(nodeIndices)` — 동적 갱신
  - `shapecast(callbacks)` — 삼각형 레벨의 형상 쿼리
- **핵심 알고리즘**: 직접(direct) vs 간접(indirect) 인덱스 접근. `.template.js` → `.generated.js` 코드 생성으로 indirect 분기를 컴파일 타임에 제거하여 성능 최적화
- **의존 관계**: `GeometryBVH`, `OrientedBox`, `ExtendedTrianglePool`, cast 모듈 (generated)

### 3.4 `ObjectBVH` (src/core/ObjectBVH.js — 614 LOC)

- **책임**: 씬 오브젝트 계층(Mesh, InstancedMesh 등)에 대한 BVH. 오브젝트 레벨 레이캐스트와 frustum culling 등 지원
- **주요 메서드**: `raycast()`, `raycastFirst()`, `intersectsSphere()`, `intersectsBox()`, `closestPointToPoint()`
- **특이점**: composite ID (objectId + instanceId를 비트 마스크로 합침)

### 3.5 빌드 시스템 (src/core/build/)

- `buildTree.js` (146 LOC): 재귀적 top-down BVH 구축
  1. 루트 노드 바운드 계산 (`getBounds`)
  2. `getOptimalSplit`으로 분할 축/위치 결정
  3. `partition`으로 프리미티브 재배열
  4. 재귀하여 좌/우 서브트리 생성
  5. `populateBuffer`로 BVHNode 트리 → 팩킹된 ArrayBuffer 변환
- `splitUtils.js` (309 LOC): 3가지 분할 전략
  - **CENTER**: 중심 바운드의 가장 긴 축 중점 분할
  - **AVERAGE**: 프리미티브 중심의 평균으로 분할
  - **SAH (Surface Area Heuristic)**: 32-bin binned SAH로 최적 분할 탐색
- `nodeBufferUtils.js`: 팩킹된 ArrayBuffer에서 노드 필드 접근 매크로
  - 노드 크기: 32 bytes (6 × float32 바운드 + uint32 offset/count + uint32 splitAxis)
  - `IS_LEAF`, `OFFSET`, `COUNT`, `LEFT_NODE`, `RIGHT_NODE` 등

### 3.6 캐스트 시스템 (src/core/cast/)

- `shapecast.js` (214 LOC): 범용 형상 쿼리. `intersectsBounds` → `intersectsRange` 콜백 패턴으로 사용자 정의 쿼리 지원. `boundsTraverseOrder`로 가까운 노드 우선 순회
- `raycast.template.js`: 재귀적 AABB-ray 교차 후 리프에서 삼각형 교차 테스트
- `bvhcast.js` (317 LOC): 두 BVH의 동시 순회로 교차 쌍 탐색
- `closestPointToPoint.js`: shapecast 기반, `boundsTraverseOrder`로 거리순 순회하여 최근접 점 탐색
- `refit.template.js`: 리프 노드부터 상향으로 바운드 재계산 (동적 업데이트용)

### 3.7 수학 라이브러리 (src/math/)

- `ExtendedTriangle.js`: Three.js `Triangle` 확장. SAT(Separating Axis Theorem) 기반 삼각형-삼각형, 삼각형-OBB 교차 검사. 퇴화(degenerate) 삼각형 처리 포함
- `OrientedBox.js`: OBB(Oriented Bounding Box). SAT 기반 교차 검사. BVH 노드의 바운드를 월드 공간으로 변환하여 비교할 때 사용
- `SeparatingAxisBounds.js`: 축 투영 범위 계산

### 3.8 WebGL 통합 (src/webgl/)

- `MeshBVHUniformStruct.js` (190 LOC): CPU BVH → GPU DataTexture 변환. `bvhBounds`(Float32), `bvhContents`(Uint32), `position`, `index` 텍스처 세트
- `VertexAttributeTexture.js` (309 LOC): BufferAttribute → DataTexture 래퍼. Float/Int/UInt 타입 지원
- `BVHShaderGLSL.js` + `glsl/`: GLSL 셰이더 코드 문자열. 구조체 정의, ray-BVH 순회, 거리 함수 등 패스 트레이싱용 셰이더

### 3.9 WebGPU 통합 (src/webgpu/)

- WGSL 셰이더 코드 문자열: `bvh_ray_functions.wgsl.js`, `distance_functions.wgsl.js`, `common_functions.wgsl.js`

### 3.10 Workers (src/workers/)

- `GenerateMeshBVHWorker.js`: 단일 WebWorker에서 BVH 비동기 생성
- `ParallelMeshBVHWorker.js`: SharedArrayBuffer 기반 병렬 BVH 생성 (여러 부분 범위를 동시에 구축)

---

## Phase 4: 모듈 관계도

```mermaid
graph TD
    subgraph "Public API (index.js)"
        INDEX[index.js]
    end

    subgraph "Core Hierarchy"
        BVH[BVH.js<br/>추상 기반 클래스]
        GBVH[GeometryBVH.js<br/>BufferGeometry 기반]
        MBVH[MeshBVH.js<br/>삼각형 메시]
        LBVH[LineBVH.js<br/>라인 지오메트리]
        PBVH[PointsBVH.js<br/>포인트 클라우드]
        SBVH[SkinnedMeshBVH.js<br/>스킨드 메시]
        OBVH[ObjectBVH.js<br/>씬 오브젝트 계층]
    end

    subgraph "Build"
        BUILD_TREE[buildTree.js]
        SPLIT[splitUtils.js]
        SORT[sortUtils.js]
        BUILD_UTILS[buildUtils.js]
        GEOM_UTILS[geometryUtils.js]
    end

    subgraph "Cast"
        RAYCAST[raycast *.generated.js]
        SHAPECAST[shapecast.js]
        BVHCAST[bvhcast.js]
        CLOSEST_PT[closestPointToPoint.js]
        CLOSEST_GEOM[closestPointToGeometry *.generated.js]
        INTERSECTS_GEOM[intersectsGeometry *.generated.js]
        REFIT[refit *.generated.js]
    end

    subgraph "Math"
        ETRI[ExtendedTriangle.js]
        OBB[OrientedBox.js]
        SAB[SeparatingAxisBounds.js]
    end

    subgraph "GPU Integration"
        UNI[MeshBVHUniformStruct.js]
        VAT[VertexAttributeTexture.js]
        GLSL[BVHShaderGLSL.js + glsl/]
        WGSL[webgpu/ WGSL shaders]
    end

    subgraph "Utils & Extensions"
        EXT[ExtensionUtilities.js]
        SGG[StaticGeometryGenerator.js]
        HELPER[BVHHelper.js]
    end

    subgraph "Workers"
        GEN_WORKER[GenerateMeshBVHWorker]
        PAR_WORKER[ParallelMeshBVHWorker]
    end

    INDEX --> BVH & GBVH & MBVH & LBVH & PBVH & SBVH & OBVH
    INDEX --> EXT & ETRI & OBB & UNI & VAT & GLSL & SGG & HELPER

    GBVH -->|extends| BVH
    MBVH -->|extends| GBVH
    LBVH -->|extends| GBVH
    PBVH -->|extends| GBVH
    SBVH -->|extends| GBVH
    OBVH -->|extends| BVH

    BVH --> BUILD_TREE & SHAPECAST & BVHCAST
    BUILD_TREE --> SPLIT & SORT & BUILD_UTILS
    GBVH --> GEOM_UTILS

    MBVH --> RAYCAST & CLOSEST_PT & CLOSEST_GEOM & INTERSECTS_GEOM & REFIT
    MBVH --> OBB & ETRI
    ETRI --> SAB
    OBB --> SAB

    UNI --> VAT
    EXT --> MBVH

    GEN_WORKER --> MBVH
    PAR_WORKER --> GEN_WORKER
```

순환 의존 없음. 계층 구조가 명확하게 단방향으로 흐름.

---

## Phase 5: 상태 관리 및 데이터 흐름

### 전역 상태

- **전역 상태 없음**: 라이브러리는 무상태(stateless) 설계. BVH 인스턴스가 모든 데이터를 소유
- `/* @__PURE__ */`로 선언된 모듈 수준 임시 변수(`_tempBox`, `_ray` 등): GC 부담 최소화를 위한 재사용 객체. 외부에서 접근 불가

### 데이터 흐름 (단방향)

```
BufferGeometry.position/index
    ↓ [빌드]
GeometryBVH.computePrimitiveBounds()
    ↓
buildTree() → BVHNode 트리
    ↓ [팩킹]
populateBuffer() → ArrayBuffer (_roots)
    ↓ [쿼리]
raycast/shapecast → BufferStack에서 Float32/Uint32 뷰로 접근
    ↓ [GPU 전송 - 선택적]
MeshBVHUniformStruct → DataTexture
    ↓
GLSL/WGSL 셰이더에서 BVH 순회
```

### 주요 데이터 변환 지점

1. **지오메트리 → 프리미티브 바운드**: `computePrimitiveBounds()` — center + half-extents 형식
2. **BVHNode 트리 → ArrayBuffer**: `populateBuffer()` — DFS 순서로 팩킹 (32 bytes/node)
3. **ArrayBuffer → GPU 텍스처**: `bvhToTextures()` — RGBA Float32 텍스처에 bounds, Int32 텍스처에 contents
4. **Indirect buffer**: 프리미티브를 재정렬하지 않고 간접 인덱스 배열로 매핑

### 외부 연동

- **Three.js**: 프로토타입 확장(`Mesh.prototype.raycast`) 또는 직접 BVH API 사용
- **WebWorker**: `postMessage`로 지오메트리 데이터 전송, 직렬화된 BVH 수신
- **GPU**: `DataTexture` uniform으로 셰이더에 전달

---

## Phase 6: 설정 및 환경

### BVH 생성 옵션 (`DEFAULT_OPTIONS`)

| 옵션 | 기본값 | 설명 |
|------|--------|------|
| `strategy` | `CENTER` | 분할 전략 (CENTER, AVERAGE, SAH) |
| `maxDepth` | `40` | 최대 트리 깊이 |
| `maxLeafSize` | `10` | 리프 노드 최대 프리미티브 수 |
| `useSharedArrayBuffer` | `false` | SharedArrayBuffer 사용 여부 |
| `setBoundingBox` | `true` | 지오메트리 바운딩 박스 자동 설정 |
| `indirect` | `false` | 간접 인덱싱 사용 (원본 인덱스 보존) |
| `verbose` | `true` | 경고 메시지 출력 |
| `onProgress` | `null` | 빌드 진행 콜백 |

### 빌드 스크립트

| 명령어 | 설명 |
|--------|------|
| `npm start` | Vite 개발 서버 + rollup 템플릿 watch |
| `npm run build` | 템플릿 생성 → UMD/ESM 번들 빌드 |
| `npm test` | 빌드 후 vitest 실행 |
| `npm run lint` | ESLint + TypeScript 타입 체크 |
| `npm run benchmark` | 벤치마크 실행 |

### 로컬 개발 환경 셋업

```bash
git clone https://github.com/gkjohnson/three-mesh-bvh.git
cd three-mesh-bvh
npm install
npm start          # localhost에서 예제 서버 실행
```

빌드 과정:
1. `rollup-templating.config.js`가 `*.template.js` → `*.generated.js` + `*_indirect.generated.js` 생성
2. `rollup.config.js`가 `src/index.js` → `build/index.umd.cjs` + `build/index.module.js` 번들링

---

## Phase 7: 코드 품질 관찰

### 잘된 점

1. **컴파일 타임 코드 생성**: indirect/direct 분기를 빌드 타임에 제거하여 런타임 분기 비용 제거. 성능에 민감한 inner loop에서 특히 효과적
2. **팩킹된 ArrayBuffer 노드 저장**: GC 없이 캐시 라인에 맞춘 연속 메모리로 BVH 저장. 대규모 지오메트리에서 메모리/성능 모두 우수
3. **`/* @__PURE__ */` 어노테이션**: 트리 셰이킹 최적화를 위한 순수 표시를 모든 모듈 수준 상수에 적용
4. **SAH 분할 전략**: 32-bin binned SAH로 정확한 비용 모델 기반 트리 구축
5. **TypeScript 타입 선언**: JS 소스에 별도 `.d.ts` 파일로 타입 안전성 제공
6. **직렬화/역직렬화**: BVH를 저장/전송 가능. 버전 호환성 처리 포함
7. **Template Method 패턴의 깔끔한 활용**: 다양한 프리미티브 타입(삼각형, 라인, 포인트, 오브젝트)에 대해 코드 중복 최소화

### 개선 가능한 점

1. **`.generated.js` 파일이 git에 포함**: 빌드 산출물이 소스 트리에 섞여 있어 코드 리뷰 혼란 가능. `.gitignore`에 추가하고 빌드 시 생성하는 것이 바람직
2. **모듈 수준 임시 변수의 재진입 안전성**: `_ray`, `_tempBox` 등 모듈 수준 변수가 여러 메서드에서 공유됨. 재귀나 콜백 내에서 의도치 않은 덮어쓰기 가능성 존재 (일부는 `PrimitivePool`로 해결하고 있음)
3. **`ObjectBVH`가 `three-mesh-bvh` 자기 자신을 import**: `src/core/ObjectBVH.js`에서 `from 'three-mesh-bvh'`로 import. 패키지 자체의 exports 설정에 의존하므로 빌드 환경에 따라 문제 가능

### 복잡도가 높은 영역

1. **`splitUtils.js` SAH 구현** (src/core/build/splitUtils.js): 32-bin binned SAH는 올바르게 이해하려면 Surface Area Heuristic 이론 배경 필요
2. **`shapecast.js`의 CONTAINED 최적화** (src/core/cast/shapecast.js): `CONTAINED` 반환 시 리프의 하위 전체를 즉시 반환하는 최적화 경로가 복잡
3. **팩킹된 노드 버퍼 접근** (src/core/utils/nodeBufferUtils.js): `Float32Array`/`Uint16Array` 뷰를 혼합하여 노드 필드에 접근. 인덱스 계산 오류 위험
4. **`ObjectBVH`의 compositeId 비트 인코딩**: objectId와 instanceId를 비트 마스크로 합성

### 잠재적 이슈

- **성능**: SAH 전략은 빌드 시간이 CENTER보다 상당히 오래 걸림. 동적 씬에서 빈번한 리빌드 시 고려 필요
- **메모리**: 대규모 씬에서 `_roots` ArrayBuffer가 상당한 메모리 사용. `indirect` 모드 사용 시 추가 간접 버퍼 메모리
- **브라우저 호환성**: `SharedArrayBuffer`는 cross-origin isolation 필요 (`COOP`/`COEP` 헤더). `ParallelMeshBVHWorker`는 이를 전제함

---

## Phase 8: 빠른 참조 가이드

### 필수 파일 읽기 순서

1. [src/index.js](../src/index.js) — Public API 전체 구조 파악
2. [src/core/BVH.js](../src/core/BVH.js) — 추상 기반 클래스, 핵심 데이터 모델
3. [src/core/MeshBVH.js](../src/core/MeshBVH.js) — 가장 완전한 BVH 구현, 전체 API
4. [src/core/build/buildTree.js](../src/core/build/buildTree.js) — BVH 구축 알고리즘
5. [src/core/cast/shapecast.js](../src/core/cast/shapecast.js) — 범용 쿼리 엔진

### 핵심 용어 사전

| 용어 | 설명 |
|------|------|
| **BVH** | Bounding Volume Hierarchy. AABB(Axis-Aligned Bounding Box) 트리 |
| **SAH** | Surface Area Heuristic. 최적 분할 비용 계산 방법 |
| **Shapecast** | 임의의 형상(구, 박스 등)에 대한 BVH 쿼리 |
| **BVHcast** | 두 BVH 간의 교차 검사 |
| **Indirect** | 프리미티브 인덱스를 간접 배열로 매핑. 원본 인덱스 수정 불필요 |
| **Packed buffer** | BVH 노드를 연속 ArrayBuffer에 팩킹한 형태. 32 bytes/node |
| **Refit** | 프리미티브 변형 후 BVH 바운드를 상향 재계산 |
| **`_roots`** | BVH 루트 노드들의 ArrayBuffer 배열. 보통 단일 루트 |
| **Generated files** | `*.template.js`에서 preprocess로 생성된 direct/indirect 변형 |
| **OBB** | Oriented Bounding Box. 회전된 바운딩 박스 |
| **SAT** | Separating Axis Theorem. 볼록 다면체 교차 판별 |

### 자주 수정되는 파일

- `src/core/MeshBVH.js` — 새 쿼리 메서드 추가, 버그 수정
- `src/core/cast/*.template.js` — 캐스트 알고리즘 수정 (generated 파일 자동 재생성)
- `src/core/build/splitUtils.js` — 분할 전략 튜닝
- `src/utils/ExtensionUtilities.js` — Three.js API 변경 대응
- `src/index.d.ts` — 타입 선언 갱신

### 디버깅 팁

1. **BVH 시각화**: `BVHHelper`를 씬에 추가하여 BVH 노드 바운드를 시각적으로 확인
   ```js
   import { BVHHelper } from 'three-mesh-bvh';
   const helper = new BVHHelper(mesh);
   scene.add(helper);
   helper.update();
   ```
2. **BVH 유효성 검증**: `validateBounds(bvh)`로 모든 노드의 바운드가 자식을 포함하는지 검사
3. **통계 확인**: `getBVHExtremes(bvh)`로 트리 깊이, 리프 크기 분포 등 확인
4. **메모리 추정**: `estimateMemoryInBytes(bvh)`로 BVH 메모리 사용량 추정
5. **Indirect 모드**: 원본 인덱스가 변경되면 안 되는 경우 `indirect: true` 옵션 사용
6. **성능 프로파일링**: `SAH` 전략은 빌드가 느리지만 쿼리가 빠름. 정적 씬에 적합
