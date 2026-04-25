---
project: three-mesh-bvh
module: example
analyzed_at: 2026-03-11
language: JavaScript (Three.js + HTML)
---

# 모듈 심층 분석: `example/`

## Step 1: 모듈 범위 확인

| 항목 | 수치 |
|------|------|
| HTML 파일 | 32개 |
| JS 파일 | 48개 |
| CSS 파일 | 1개 |
| 텍스처(PNG) | 4개 |
| 총 JS LOC | ~14,350 |
| 서브디렉토리 | `src/`, `utils/`, `pathtracing/`, `debug/`, `textures/` |

---

## Step 2: 모듈 개요

- **모듈명**: `example`
- **책임**: `three-mesh-bvh` 라이브러리의 모든 주요 기능을 시연하는 인터랙티브 데모 모음. 각 데모는 독립적인 HTML+JS 쌍으로 구성되어 특정 BVH 활용 유스케이스를 보여준다
- **파일 구성**:

### 데모 페이지 (HTML + JS 쌍) — 카테고리별 분류

#### 기본 레이캐스팅 & 공간 쿼리
| 파일 | LOC | 설명 | 주요 API |
|------|-----|------|----------|
| `raycast` | 333 | 다수 레이를 메시에 캐스팅하는 기본 벤치마크 | `acceleratedRaycast`, `computeBoundsTree`, `BVHHelper` |
| `shapecast` | 230 | 구/박스를 BVH에 대해 shapecast | `acceleratedRaycast`, `computeBoundsTree`, `BVHHelper` |
| `edgeIntersect` | 230 | 두 메시 간 교차 에지 검출 | `acceleratedRaycast`, `computeBoundsTree`, `SAH` |
| `triangleIntersect` | 272 | 두 삼각형의 교차 시각화 | `ExtendedTriangle` |
| `distancecast` | 485 | 두 메시 간 최근접 거리/점 시각화 (MarchingCubes 등장) | `acceleratedRaycast`, `computeBoundsTree`, `BVHHelper` |

#### 추가 지오메트리 타입
| 파일 | LOC | 설명 | 주요 API |
|------|-----|------|----------|
| `pointCloudIntersection` | 195 | PLY 포인트 클라우드에 대한 레이캐스트 | `PointsBVH`, `acceleratedRaycast`, `BVHHelper` |
| `lineIntersection` | 272 | 라인 지오메트리에 대한 레이캐스트 | `LineBVH`, `acceleratedRaycast`, `BVHHelper` |
| `skinnedMesh` | 342 | 스킨드 메시의 BVH 레이캐스트 + refit | `SkinnedMeshBVH`, `BVHHelper`, `getBVHExtremes` |
| `batchedMesh` | 328 | BatchedMesh 레이캐스트 | `computeBatchedBoundsTree`, `disposeBatchedBoundsTree`, `acceleratedRaycast` |

#### 도구 & 응용
| 파일 | LOC | 설명 | 주요 API |
|------|-----|------|----------|
| `sculpt` | 743 | BVH 기반 메시 스컬핑 (브러시 도구) | `CONTAINED`, `INTERSECTED`, `NOT_INTERSECTED`, `BVHHelper` |
| `collectTriangles` | 329 | 브러시로 삼각형 페인팅 | `CONTAINED`, `INTERSECTED`, `NOT_INTERSECTED` |
| `selection` | 306 | 라소/박스 선택으로 삼각형 선택 | `MeshBVH`, `BVHHelper` |
| `clippedEdges` | 482 | 클리핑 평면으로 잘린 모델의 단면 에지 표시 | `MeshBVH`, `BVHHelper`, `CONTAINED` |
| `voxelize` | 371 | 메시를 복셀로 변환 | `MeshBVH`, `GenerateMeshBVHWorker` |
| `sdfGeneration` | 372 | GPU 기반 SDF(Signed Distance Field) 생성 + 레이마칭 시각화 | `StaticGeometryGenerator`, `GenerateMeshBVHWorker` |
| `inspector` | 482 | BVH 옵션 인스펙터 — 전략/깊이별 시각화 + 벤치마크 | `SAH`, `CENTER`, `AVERAGE`, `getBVHExtremes`, `estimateMemoryInBytes`, `BVHHelper` |

#### 게임 & 물리
| 파일 | LOC | 설명 | 주요 API |
|------|-----|------|----------|
| `characterMovement` | 479 | FPS 스타일 캐릭터 물리 이동 (GLTF 환경) | `MeshBVH`, `BVHHelper`, `StaticGeometryGenerator` |
| `physics` | 502 | 구체 물리 시뮬레이션 (바운스, 충돌) | `MeshBVH`, `BVHHelper`, `StaticGeometryGenerator` |

#### 패스 트레이싱
| 파일 | LOC | 설명 | 주요 API |
|------|-----|------|----------|
| `gpuPathTracingSimple` | 216 | 간단한 GPU 레이트레이싱 (GLSL) | `MeshBVH`, `MeshBVHUniformStruct`, `BVHShaderGLSL`, `SAH` |
| `gpuPathTracing` | 354 | Lambert GPU 패스 트레이싱 | `MeshBVH`, `MeshBVHUniformStruct`, `BVHShaderGLSL` |
| `cpuPathTracing` | 1,078 | CPU 기반 패스 트레이서 (재질 샘플링, GGX, 직접 조명) | `acceleratedRaycast`, `computeBoundsTree`, `SAH`, `GenerateMeshBVHWorker` |
| `diamond` | 318 | 보석 굴절 패스 트레이싱 (GLSL) | `MeshBVH`, `MeshBVHUniformStruct`, `BVHShaderGLSL`, `SAH` |

#### ObjectBVH (씬 계층 BVH)
| 파일 | LOC | 설명 | 주요 API |
|------|-----|------|----------|
| `objectbvh_sceneRaycast` | 335 | 씬 전체에 대한 가속 레이캐스트 | `ObjectBVH`, `BVHHelper` |
| `objectbvh_frustumCulling` | 293 | BVH 기반 frustum culling | `ObjectBVH`, `BVHHelper`, `CONTAINED`, `INTERSECTED` |
| `objectbvh_characterMovement` | 506 | ObjectBVH 기반 캐릭터 이동 | `MeshBVH`, `ObjectBVH`, `BVHHelper` |
| `objectbvh_skinnedMeshes` | 197 | 스킨드 메시 + ObjectBVH 조합 | `ObjectBVH`, `BVHHelper` |

#### WebGPU
| 파일 | LOC | 설명 | 주요 API |
|------|-----|------|----------|
| `webgpu_gpuPathTracingSimple` | 251 | WebGPU 컴퓨트 셰이더 패스 트레이싱 | `MeshBVH`, `SAH`, `bvhIntersectFirstHit` (webgpu) |
| `webgpu_sdfGeneration` | 387 | WebGPU SDF 생성 | `MeshBVH`, `closestPointToPoint` (webgpu) |

#### 기타
| 파일 | LOC | 설명 | 주요 API |
|------|-----|------|----------|
| `asyncGenerate` | 309 | WebWorker 비동기 BVH 생성 | `ParallelMeshBVHWorker`, `MeshBVH`, `BVHHelper` |
| `3dtex_repro` | 375 | 3D 텍스처 재현(repro) 테스트 | `MeshBVH`, `MeshBVHUniformStruct` |
| `randomSampleDebug` | 167 | 랜덤 샘플링 디버그 시각화 | `MeshBVH` |

### 서브디렉토리

| 디렉토리 | 역할 |
|-----------|------|
| `src/` | 데모 전용 유틸리티 — `Selection.js` (라소/박스 선택), `computeSelectedTriangles.js`, `BVHRaycastUtils.js` |
| `utils/` | 데모 전용 재질/유틸 — SDF 생성/렌더 머티리얼, `edgeUtils.js`, `math/` (기하 헬퍼) |
| `pathtracing/` | CPU 패스 트레이서 지원 — `materialSampling.js` (BSDF), `ggxSampling.js` (GGX), `utils.js` (수학 유틸) |
| `debug/` | 디버그용 — `randomRaycastDebug.html/js` |
| `textures/` | matcap 텍스처 4개 (sculpt 데모용) |

---

## Step 3: Public API 분석

example 디렉토리는 라이브러리가 아니라 데모 모음이므로, "Public API"는 **다른 데모에서 재사용되는 내부 모듈**로 해석한다.

| 이름 | 타입 | 파일 | 설명 |
|------|------|------|------|
| `LassoSelection` | class | `src/Selection.js` | 라소(자유 곡선) 선택 도구 |
| `BoxSelection` | class | `src/Selection.js` | 사각 영역 선택 도구 |
| `computeSelectedTriangles` | function | `src/computeSelectedTriangles.js` | lasso/box 선택 내 삼각형 인덱스 계산 |
| `objectAcceleratedRaycast` | function | `src/BVHRaycastUtils.js` | ObjectBVH 기반 가속 레이캐스트 |
| `skinnedMeshAcceleratedRaycast` | function | `src/BVHRaycastUtils.js` | SkinnedMeshBVH 기반 가속 레이캐스트 |
| `GenerateSDFMaterial` | class | `utils/GenerateSDFMaterial.js` | SDF 생성용 셰이더 머티리얼 |
| `RayMarchSDFMaterial` | class | `utils/RayMarchSDFMaterial.js` | SDF 레이마칭 렌더 머티리얼 (WebGL) |
| `RayMarchSDFNodeMaterial` | class | `utils/RayMarchSDFNodeMaterial.js` | SDF 레이마칭 렌더 머티리얼 (WebGPU TSL) |
| `RenderSDFLayerMaterial` | class | `utils/RenderSDFLayerMaterial.js` | SDF 단면 레이어 렌더 머티리얼 (WebGL) |
| `RenderSDFLayerNodeMaterial` | class | `utils/RenderSDFLayerNodeMaterial.js` | SDF 단면 레이어 렌더 머티리얼 (WebGPU TSL) |
| `generateEdges` | function | `utils/edgeUtils.js` | 메시의 에지/실루엣 추출 |
| `bsdfSample`, `bsdfColor`, `bsdfPdf` | function | `pathtracing/materialSampling.js` | BSDF 재질 샘플링 (diffuse, specular, transmission) |
| `ggxDirection`, `ggxPDF`, ... | function | `pathtracing/ggxSampling.js` | GGX microfacet 분포 샘플링 |
| `coi-serviceworker.js` | ServiceWorker | 루트 | Cross-Origin Isolation을 위한 서비스 워커 (SharedArrayBuffer 지원) |

---

## Step 4: 내부 구현 분석

### 4.1 공통 패턴: 데모 초기화 구조

모든 예제가 동일한 패턴을 따른다:

```
1. Three.js 및 three-mesh-bvh import
2. 프로토타입 확장 (Mesh.prototype.raycast = acceleratedRaycast)
3. 파라미터 객체 선언 (GUI 바인딩용)
4. init() — 렌더러, 씬, 카메라, 조명, GUI, Stats 셋업
5. 지오메트리 로드 → BVH 생성
6. render() 또는 setAnimationLoop(render) — 애니메이션 루프
```

### 4.2 핵심 알고리즘: CPU 패스 트레이서 (`cpuPathTracing.js`)

가장 복잡한 예제 (1,078 LOC). 단계:

1. **씬 구성**: GLTF 모델 로드 → BVH 생성 (SAH 전략, WebWorker)
2. **레이 발사**: 카메라의 각 픽셀에서 레이 발사 (antialiasing 오프셋 적용)
3. **경로 추적** (bounces 횟수만큼):
   - `bvh.raycastFirst(ray)` 로 최근접 교차점 탐색
   - `bsdfSample()`로 재질 기반 반사/굴절 방향 결정
   - `bsdfColor()`로 색상 기여 계산
   - 직접 조명 샘플링 (광원에 대한 shadow ray)
4. **누적 렌더링**: `DataTexture`에 샘플 누적 → FullScreenQuad로 표시
5. **스캔라인 방식**: 한 줄씩 렌더링하여 점진적 결과 표시

### 4.3 핵심 알고리즘: 캐릭터 물리 이동 (`characterMovement.js`)

BVH를 물리 충돌 감지에 활용하는 패턴 (479 LOC):

1. `StaticGeometryGenerator`로 환경 메시 합치기
2. 합쳐진 지오메트리에 `MeshBVH` 생성
3. 매 프레임 `physicsSteps` 횟수만큼:
   - 중력 적용
   - 플레이어 캡슐(Line3)을 `bvh.shapecast()`로 환경과 교차 검사
   - 교차 시 삼각형 법선 방향으로 밀어내기
   - 플레이어 위치 보정

### 4.4 핵심 알고리즘: GPU 패스 트레이싱 (`gpuPathTracingSimple.js`)

CPU→GPU 브릿지 패턴 (216 LOC):

1. `MeshBVH` 생성 (CPU, SAH)
2. `MeshBVHUniformStruct.updateFrom(bvh)` → BVH → DataTexture 변환
3. GLSL 셰이더에서 `BVHShaderGLSL`의 함수 사용:
   - `bvhIntersectFirstHit(bvh, ray)` — GPU에서 BVH 순회
   - 교차점의 법선/UV 계산
4. FullScreenQuad로 전체 화면 렌더링

### 4.5 상태 관리

- **전역 상태**: 각 데모가 독립적인 모듈 수준 변수로 상태 관리 (renderer, scene, camera, mesh 등)
- **GUI 바인딩**: `lil-gui`를 통해 `params` 객체의 값을 실시간 조작
- **라이프사이클**: `init()` → `setAnimationLoop(render)` 패턴. 클린업 없음 (페이지 단위 생명주기)

### 4.6 사이드 이펙트

- **Three.js 프로토타입 수정**: 대부분의 데모에서 `Mesh.prototype.raycast = acceleratedRaycast` 등 전역 프로토타입 변경
- **외부 리소스 로드**: GitHub raw URL에서 GLTF, PLY, HDR 등 3D 에셋 다운로드
- **coi-serviceworker.js**: `SharedArrayBuffer` 지원을 위한 Cross-Origin Isolation 서비스 워커 등록

---

## Step 5: 의존 관계

### 이 모듈이 의존하는 다른 모듈

| 의존성 | 종류 | 사용처 |
|--------|------|--------|
| `three` | 외부 | 모든 데모 |
| `three/examples/jsm/*` | 외부 | OrbitControls, GLTFLoader, GUI, Stats, BufferGeometryUtils 등 |
| `three-mesh-bvh` (메인) | 내부 라이브러리 | 모든 데모 |
| `three-mesh-bvh/worker` | 내부 라이브러리 | `asyncGenerate`, `cpuPathTracing`, `sdfGeneration`, `voxelize` 등 |
| `three-mesh-bvh/webgpu` | 내부 라이브러리 | `webgpu_gpuPathTracingSimple`, `webgpu_sdfGeneration` |
| `stats.js` | 외부 | 대부분의 데모 (FPS 카운터) |
| `simplex-noise` | 외부 | `distancecast` (지형 생성) |
| `three/webgpu` | 외부 | WebGPU 데모 |

### 이 모듈에 의존하는 다른 모듈

- **Vite 빌드**: `vite.config.js`가 `example/` 내 모든 `.html`을 입력으로 번들링
- **README.md**: 모든 데모 링크가 README에 나열됨 (GitHub Pages 배포)
- **프로젝트 외부**: 사용자들이 API 사용법 참고 코드로 활용

### 의존 관계 그래프

```mermaid
graph TD
    subgraph "example/ 데모"
        RAY[raycast.js]
        SHAPE[shapecast.js]
        SCULPT[sculpt.js]
        CHAR[characterMovement.js]
        PHYS[physics.js]
        CLIP[clippedEdges.js]
        GPU_SIMPLE[gpuPathTracingSimple.js]
        GPU_PT[gpuPathTracing.js]
        CPU_PT[cpuPathTracing.js]
        DIAMOND[diamond.js]
        INSP[inspector.js]
        ASYNC[asyncGenerate.js]
        SELECT[selection.js]
        SDF[sdfGeneration.js]
        VOXEL[voxelize.js]
        OBJ_RAY[objectbvh_sceneRaycast.js]
        OBJ_FRUST[objectbvh_frustumCulling.js]
        WEBGPU_PT[webgpu_gpuPathTracingSimple.js]
    end

    subgraph "example/src/"
        SEL_CLASS[Selection.js]
        COMP_TRI[computeSelectedTriangles.js]
        BVH_UTILS[BVHRaycastUtils.js]
    end

    subgraph "example/utils/"
        GEN_SDF[GenerateSDFMaterial.js]
        RAY_MARCH[RayMarchSDFMaterial.js]
        EDGE[edgeUtils.js]
    end

    subgraph "example/pathtracing/"
        MAT_SAMP[materialSampling.js]
        GGX[ggxSampling.js]
        PT_UTILS[utils.js]
    end

    subgraph "라이브러리 (src/)"
        MAIN[three-mesh-bvh]
        WORKER[three-mesh-bvh/worker]
        WEBGPU[three-mesh-bvh/webgpu]
    end

    RAY & SHAPE & SCULPT & CHAR & PHYS & CLIP & INSP --> MAIN
    GPU_SIMPLE & GPU_PT & DIAMOND --> MAIN
    CPU_PT --> MAIN & WORKER
    ASYNC --> MAIN & WORKER
    SDF --> MAIN & WORKER
    VOXEL --> MAIN & WORKER
    OBJ_RAY & OBJ_FRUST --> MAIN
    WEBGPU_PT --> MAIN & WEBGPU

    SELECT --> SEL_CLASS & COMP_TRI
    COMP_TRI -->|"from '../..'"| MAIN
    OBJ_RAY --> BVH_UTILS
    SDF --> GEN_SDF & RAY_MARCH
    GEN_SDF -->|"from '../..'"| MAIN
    CLIP --> EDGE
    EDGE -->|"from '../..'"| MAIN
    CPU_PT --> MAT_SAMP & PT_UTILS
    MAT_SAMP --> GGX
```

---

## Step 6: 테스트 분석

example 디렉토리 자체에 대한 유닛 테스트는 **없다**. 그러나:

- **간접 테스트**: `test/` 디렉토리의 테스트들이 라이브러리 API를 검증하므로, 데모에서 사용하는 API의 정확성은 간접적으로 보장됨
- **시각적 검증**: 데모들이 사실상 **수동 통합 테스트** 역할. GitHub Actions CI에서 빌드는 확인하지만, 시각적 결과는 수동 확인
- **Puppeteer**: `devDependencies`에 `puppeteer`가 있으므로 자동 스크린샷/렌더 비교 가능성이 있으나, 현재 example에 대한 자동화된 시각적 테스트는 보이지 않음

**테스트되지 않은 영역**:
- 데모의 GUI 인터랙션 흐름
- 외부 모델 로드 실패 시 동작
- 다양한 브라우저/기기에서의 렌더링 결과
- WebGPU 데모의 호환성

---

## Step 7: 코드 품질 및 개선점

### 잘된 점

1. **체계적 분류**: 카테고리별로 잘 구분된 데모 모음 (기본, 도구, 게임, 패스 트레이싱, ObjectBVH, WebGPU)
2. **자기 완결적 구조**: 각 데모가 독립적인 HTML+JS 쌍으로 외부 의존 최소화
3. **점진적 복잡도**: `raycast` (기본) → `shapecast` → `sculpt` (응용) → `cpuPathTracing` (고급)으로 점진적 학습 경로 제공
4. **실용적 활용 사례**: 캐릭터 이동, 스컬핑, 라소 선택 등 실제 앱에서 사용할 수 있는 패턴 시연
5. **모든 주요 API 커버**: 라이브러리의 거의 모든 public API가 최소 하나의 데모에서 사용됨

### 복잡도가 높은 파일

| 파일 | LOC | 이유 |
|------|-----|------|
| `cpuPathTracing.js` | 1,078 | 전체 패스 트레이서 구현 (BSDF, 직접 조명, 누적 렌더링) |
| `sculpt.js` | 743 | 브러시 도구 + vertex displacement + 법선 재계산 |
| `edgeUtils.js` | 607 | 에지 추출 + 클리핑 평면 교차 + 삼각형 분할 |
| `objectbvh_characterMovement.js` | 506 | 물리 이동 + ObjectBVH + MeshBVH 조합 |

### 반복 패턴 및 중복 코드

1. **초기화 보일러플레이트 반복**: 거의 모든 데모에서 동일한 패턴 반복:
   ```js
   THREE.Mesh.prototype.raycast = acceleratedRaycast;
   THREE.BufferGeometry.prototype.computeBoundsTree = computeBoundsTree;
   THREE.BufferGeometry.prototype.disposeBoundsTree = disposeBoundsTree;
   ```
   → 공통 `setup.js`로 추출 가능

2. **렌더러/씬/카메라 셋업 중복**: `init()` 함수 내 렌더러, 씬, 카메라, 조명, Stats, GUI 셋업이 거의 동일
   → 공통 scaffolding 함수 or 템플릿으로 약 30-40 LOC씩 절약 가능

3. **캐릭터 물리 로직 중복**: `characterMovement.js`와 `objectbvh_characterMovement.js`에서 캡슐 충돌 + 밀어내기 로직이 유사하게 구현됨

### 개선 제안

1. **공통 셋업 모듈 추출**: 렌더러/씬/카메라 + 프로토타입 확장을 `utils/demoSetup.js`로 추출하면 각 데모를 20-40 LOC 줄일 수 있음
2. **외부 에셋 URL 중앙화**: GitHub raw URL이 여러 파일에 하드코딩되어 있음 → 상수 파일로 통합하면 URL 변경 시 일괄 수정 가능
3. **`from '../..'`` import**: `computeSelectedTriangles.js`, `edgeUtils.js`, `GenerateSDFMaterial.js`가 상대 경로 `'../..'`로 라이브러리를 import함. `'three-mesh-bvh'`로 통일하면 Vite resolve 설정에 의존하지 않아도 됨

---

## Step 8: 사용 예시

### 8.1 기본 레이캐스트 설정 (`raycast.js`)

```js
// src/index.js의 public API를 사용하여 Three.js 프로토타입 확장
import {
    acceleratedRaycast, computeBoundsTree, disposeBoundsTree,
    CENTER, SAH, AVERAGE, BVHHelper,
} from 'three-mesh-bvh';

THREE.Mesh.prototype.raycast = acceleratedRaycast;
THREE.BufferGeometry.prototype.computeBoundsTree = computeBoundsTree;
THREE.BufferGeometry.prototype.disposeBoundsTree = disposeBoundsTree;

// BVH 생성
const geom = new THREE.TorusKnotGeometry(10, 3, 400, 100);
geom.computeBoundsTree({ strategy: CENTER });

// 레이캐스트 (내부적으로 BVH 사용)
const raycaster = new THREE.Raycaster();
raycaster.firstHitOnly = true;
raycaster.intersectObjects([mesh]);
```

### 8.2 캐릭터 물리 이동 (`characterMovement.js`)

```js
import { MeshBVH, StaticGeometryGenerator } from 'three-mesh-bvh';

// 환경 메시 합치기 + BVH 생성
const staticGenerator = new StaticGeometryGenerator(environment);
const mergedGeometry = staticGenerator.generate();
const collider = new THREE.Mesh(mergedGeometry);
collider.geometry.boundsTree = new MeshBVH(mergedGeometry);

// 캡슐 충돌 검사
const capsule = new THREE.Line3(new THREE.Vector3(), new THREE.Vector3(0, 1, 0));
collider.geometry.boundsTree.shapecast({
    intersectsBounds: box => box.intersectsBox(playerBox),
    intersectsTriangle: tri => {
        tri.closestPointToSegment(capsule, closestOnTri, closestOnSegment);
        // 밀어내기 벡터 계산...
    }
});
```

### 8.3 GPU 패스 트레이싱 셰이더 연동 (`gpuPathTracingSimple.js`)

```js
import { MeshBVH, MeshBVHUniformStruct, BVHShaderGLSL, SAH } from 'three-mesh-bvh';

// CPU에서 BVH 생성
const bvh = new MeshBVH(knotGeometry, { maxLeafSize: 1, strategy: SAH });

// GPU 유니폼 전송
const bvhUniform = new MeshBVHUniformStruct();
bvhUniform.updateFrom(bvh);

// GLSL 셰이더에서 사용
const fragmentShader = `
    ${BVHShaderGLSL.common_functions}
    ${BVHShaderGLSL.bvh_struct_definitions}
    ${BVHShaderGLSL.bvh_ray_functions}

    uniform BVH bvh;

    void main() {
        uvec4 faceIndices; vec3 faceNormal, barycoord;
        float side, dist;
        bvhIntersectFirstHit(bvh, ray.origin, ray.direction, faceIndices, faceNormal, barycoord, side, dist);
    }
`;
```

### 8.4 ObjectBVH 씬 레이캐스트 (`objectbvh_sceneRaycast.js`)

```js
import { ObjectBVH, BVHHelper } from 'three-mesh-bvh';

// 씬 전체에 대한 BVH 생성
const sceneBVH = new ObjectBVH(container, { strategy: CENTER });
container.boundsTree = sceneBVH;

// 씬 레벨 레이캐스트
const intersects = [];
sceneBVH.raycast(raycaster, intersects);
```

### 8.5 라이브러리 API 사용 커버리지 매트릭스

| 라이브러리 API | 사용하는 데모 수 | 대표 데모 |
|---------------|-----------------|-----------|
| `acceleratedRaycast` | 15+ | `raycast` |
| `computeBoundsTree` | 15+ | `raycast` |
| `MeshBVH` | 12+ | `characterMovement` |
| `BVHHelper` | 15+ | `inspector` |
| `ObjectBVH` | 4 | `objectbvh_sceneRaycast` |
| `SkinnedMeshBVH` | 1 | `skinnedMesh` |
| `PointsBVH` | 1 | `pointCloudIntersection` |
| `LineBVH` | 1 | `lineIntersection` |
| `MeshBVHUniformStruct` | 4 | `gpuPathTracingSimple` |
| `BVHShaderGLSL` | 4 | `gpuPathTracingSimple` |
| `StaticGeometryGenerator` | 3 | `characterMovement` |
| `GenerateMeshBVHWorker` | 4 | `asyncGenerate` |
| `ParallelMeshBVHWorker` | 1 | `asyncGenerate` |
| `ExtendedTriangle` | 1 | `triangleIntersect` |
| `SAH` / `CENTER` / `AVERAGE` | 8+ | `inspector` |
| `CONTAINED` / `INTERSECTED` | 5+ | `sculpt` |
| `getBVHExtremes` | 2 | `inspector` |
| `estimateMemoryInBytes` | 1 | `inspector` |
| `computeBatchedBoundsTree` | 1 | `batchedMesh` |
| webgpu exports | 2 | `webgpu_gpuPathTracingSimple` |
