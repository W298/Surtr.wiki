# Volumetric Approximate Convex Decomposition

Pre-Frature 방법의 경우, Impact Point 나 상황에 상관없이 항상 일정한 방법으로 쪼개지기 때문에 Reality 가 낮다.  
Real-Time 에서 작동하면서도 Impact Point 에 따라 Dynamic 하게 오브젝트를 Fraturing 하는 방법으로 제안된 것이 VACD 이다.

VACD 는 미리 Visual Mesh 를 사용자가 지정한 노드를 기준으로 Convex 로 Decomposition 하는  
Mesh Preparation 작업을 거친다. 물론 이는 Fully Automatic 하게 적용할 수도 있다.

Collision Handling, 실제 Fracturing 작업을 직접 Visual Mesh 에 적용하는 것이 아닌,  
**Convex Decomposition 으로 만들어진 Convex 들을 기준으로 동작한다.**

Non-Convex 한 Visual Mesh 를 Convex 로 Decomposition 하여 계산하기 때문에  
훨씬 효율적인 연산이 가능해지고, **부분 파괴**, **재귀적 파괴**에 대한 구현이 가능해진다.

-> Impact Point 에서 일정 거리 밖에 있는 Convex 에 대해서는 하나의 Rigidbody 로 처리한다.

<img src="https://github.com/W298/Surtr/assets/25034289/78c501c8-066c-4679-b241-2a89a77692af" width="200px" />
<img src="https://github.com/W298/Surtr/assets/25034289/3c6076bf-2117-4295-a31e-d49f7f783b86" width="200px" />

![](https://github.com/W298/Surtr/assets/25034289/ae634a1b-1eb4-4526-8e7d-9451cf4e39c2)

## Off-line Mesh Preparation

![](https://github.com/W298/Surtr/assets/25034289/9f34be59-cdad-4a08-8d59-a434f1e40875)

Convex Decomposition 은

VHACD (Voxelized Hierarchical Convex Decomposition)
CoACD (Approximate Convex Decomposition for 3D Meshes with Collision-Aware Concavity and Tree Search)

와 같이 여러 Method 들이 제시되었으나, 결국 특정 파라미터를 이용하여 자동으로 쪼개지기 때문에  
Fracture 를 표현하는 작업에서는 불리하다.

VACD 는 사용자가 노드를 두고, 그 노드를 기준으로 Decomposition 하기 때문에 더 유리하다.

### 1. Approximate Convex Hull
- 전체 Mesh Vertex 들을 포함하는 Convex Hull 을 생성한다.
- Incremental Convex Hull Algorithm 을 조건에 맞게 응용한 알고리즘을 사용한다.

<img src="https://github.com/W298/Surtr/assets/25034289/9210682a-c960-4c0f-860c-62a4487a815e" width="450px" />

### 2. Voronoi Decomposition
- 사용자가 지정한 Node 를 기반으로 Voronoi Cell 을 생성한다.
    - 이때 Bounding Box 를 사용한다.
    - Convex Hull 내부에 생성할 수도 있으나, 결국 이후 Convex Fitting 단계에서 다시 계산하므로 불필요할 수도 있겠다.
- 3D Voronoi Cell 들을 생성해야 한다.

<img src="https://github.com/W298/Surtr/assets/25034289/a24f6194-c95f-4d4f-8642-336654741143" width="250px" />  
<img src="https://github.com/W298/Surtr/assets/25034289/8a34fa36-c21f-4bac-9151-aa5e7ba748ec" width="250px" />

### 3. Mesh Clipping
- 위에서 생성한 Voronoi Cell 을 하나의 Convex 로 보고서, 이를 기준으로 Mesh 를 Clipping 한다
    - 이 과정에서 새로운 Triangle 들이 생길 것으로 보인다.
- 만일 한 Cell 내부에 연결되지 않은 Mesh 들이 존재할 경우, Convex 를 분리하는 작업을 수행한다. (Island Detection)

### 4. Convex Fitting
- 위에서 생성한 Convex 들은 아직 완벽하게 Mesh 에 맞춰져 있지 않으므로, 1번에서 사용한 알고리즘을 바탕으로 Fitting 을 진행한다.

![](https://github.com/W298/Surtr/assets/25034289/1df58ee8-11bd-4bad-9c53-73ab46461637)

위 과정을 통해 Voronoi Cell 기반의 Convex Decomposition 이 수행된다.

## Real-time fracturing

![](https://github.com/W298/Surtr/assets/25034289/eed74472-15f6-4980-825b-3e49b134e6dd)

![](https://github.com/W298/Surtr/assets/25034289/9c6d9626-0608-4479-a99c-a35165b874ce)

### 1. Define Fracture Pattern
- 런타임 이전에 적용할 Fracture Pattern 을 Voronoi Cell 을 이용하여 생성해 둔다.
- 3D Voronoi 또는 2D Voronoi 둘 다 사용이 가능할 것으로 보인다.

### 2. Alignment, Intersection
- Impact 가 발생하게 되면, Impact Point 에 맞추어 위에서 정의한 패턴을 맞춰준다.
- 이후 이전에 생성해 두었던 Convex 들과, Fracture Pattern 을 Intersection 하여 더 작은 조각으로 쪼개지게 된다.
- 이때 부분 파괴를 적용하려면, Impact Point 를 기준으로 구 내부에 있는 조각만 쪼개고, 나머지는 형태를 유지시킨다.

![](https://github.com/W298/Surtr/assets/25034289/08242972-8410-400f-9771-f2d192dffb38)

![](https://github.com/W298/Surtr/assets/25034289/fc44fdb5-b494-4446-893d-b791eecb675b)

![](https://github.com/W298/Surtr/assets/25034289/1a0493c6-b29e-4436-a76c-6478d18299e3)

## 현재 진행상황

![](https://github.com/W298/Surtr/assets/25034289/6e07982b-60c4-41f3-b3f3-91341f16b43a)
<VMACH (70000)>

Renderer 설정 및 Volume Maximize Approximate Convex Hull (논문 알고리즘) 의 Intermediate Hull 까지 구현 완료.
Intermediate Hull 의 Normal 들을 이용하여 k-dop 구현 진행중...

### Off-line Mesh Preparation
- [ ] Convex Hull Algorithm Implementation
- [ ] Create 3D Voronoi Cells
- [ ] Mesh Clipping with 3D Voronoi Cells
- [ ] Convex Fitting Test
- [ ] Test Convex Decomposition with various models

### Real-time fracturing
- [ ] Generating Fracture Pattern
- [ ] Intersection Testing