# Predictive Route Model

Version 3.3.0 Beta adds a deterministic predictive planner for the final part of an AI-controlled route. It is not a neural network and it does not replace BeamNG's global road follower. It is a receding-horizon model that combines the current road graph, the remaining native route, vehicle dimensions, nearby traffic, static geometry, and traversable surface estimates before choosing a physical path into the target trigger.

The implementation lives primarily in `autopilotPerception.lua`; `autopilot.lua` owns lifecycle and route handoff, while `taxiDriverAutopilotRecovery.lua` follows the selected polyline and applies vehicle-side collision braking.

## Why a second planning layer is needed

BeamNG AI normally finishes at a road node. A TaxiDriver pickup, destination, stop, or fuel trigger can be several metres away, behind a fence, inside a forecourt, or accessible only through an entrance that the nearest node does not describe. Straight-line steering toward the trigger can therefore miss the entrance, cross an unrelated road, or turn the vehicle around before the correct junction.

TaxiDriver separates the problem into two scales:

1. **Graph prefix:** select a plausible road entrance and follow the shortest route that remains aligned with the active trip.
2. **Local suffix:** connect that entrance to the physical trigger through collision-checked free space.

```mermaid
flowchart LR
  Pose["Vehicle pose q, heading and dimensions"] --> Starts["Two nearest graph start nodes"]
  Target["Physical trigger t"] --> Access["Nearby drivable access edges"]
  Remaining["Remaining native route R"] --> Align["Reference-alignment filter"]
  Starts --> Paths["BeamNG graph path candidates"]
  Access --> Paths
  Paths --> Align
  Align --> Prefix["Feasible graph prefixes"]
  Prefix --> Suffix["Collision-checked local suffixes"]
  Sensors["180° rays, vehicles, static geometry, surface"] --> Suffix
  Suffix --> Cost["Complete-route cost and tie-break score"]
  Cost --> Polyline["Densified executable polyline"]
  Polyline --> Controller["Vehicle Lua controller"]
```

## State and notation

Let the road network be the weighted graph

$$
G=(V,E), \qquad e=(v_a,v_b,w_e,d_e),
$$

where `V` contains BeamNG road nodes, `E` contains drivable links, $w_e$ is graph traversal cost, and $d_e$ is the edge drivability metadata. The current vehicle state is

$$
q=(p,\mathbf f,\mathbf l,\mathbf u,L,W),
$$

with world position $p$, vehicle-aligned forward/left/up basis $(\mathbf f,\mathbf l,\mathbf u)$, length $L$, and width $W$. The physical trigger is $t$. The remaining native route is the ordered reference polyline

$$
R=(r_0,r_1,\ldots,r_m).
$$

All strategic sensing uses the vehicle basis. This matters on hills and banked roads: a ray is not forced into the world's horizontal plane.

## 1. Access-edge generation

Every drivable edge within the configured access radius is considered; edges are not collapsed merely because they occupy the same angular sector around the target. This preserves two entrances that look similar from the target but are separated by a wall or fence.

For an edge from $a$ to $b$, the closest point to the target is

$$
\tau_e=\operatorname{clamp}\left(
\frac{(t-a)\cdot(b-a)}{\lVert b-a\rVert^2},0,1
\right),
$$

$$
x_e=a+\tau_e(b-a), \qquad \delta_e=\lVert t-x_e\rVert_{xy}.
$$

The current implementation retains access points with

$$
3\text{ m}\leq\delta_e\leq R_a,
$$

where $R_a$ is clamped to 40–110 m and defaults to 75 m. The lower bound avoids treating an edge that passes directly through the trigger as a separate entrance problem.

```mermaid
flowchart TD
  Edges["All road links near target"] --> Drive{"drivability > 0.05?"}
  Drive -->|no| Drop1[Reject]
  Drive -->|yes| Project["Project target onto edge"]
  Project --> Radius{"3 m ≤ target distance ≤ access radius?"}
  Radius -->|no| Drop2[Reject]
  Radius -->|yes| Keep["Keep access edge and both endpoints"]
```

## 2. Graph-prefix candidates

TaxiDriver takes both nodes of the road closest to the vehicle and both nodes of every access edge. At most four start/end combinations are requested from BeamNG's graph for each access edge:

$$
P_{ij}=\operatorname{ShortestPath}_G(s_i,a_j),
\qquad s_i\in\{s_a,s_b\},\quad a_j\in\{a_a,a_b\}.
$$

The access-edge projection $x_e$ is appended to the returned graph nodes. A candidate is rejected when its graph length is greater than 160 m or its first meaningful point lies behind the vehicle heading. The actual vehicle position, rather than a graph-centre point beside the car, becomes the first controller waypoint.

### Alignment with the current trip

Shortest graph distance alone is insufficient near parallel roads, divided carriageways, and closely spaced entrances. Each early prefix point $p_i$ is projected onto the remaining native route $R$.

For segment $[r_j,r_{j+1}]$:

$$
\hat\tau_{ij}=\operatorname{clamp}\left(
\frac{(p_i-r_j)\cdot(r_{j+1}-r_j)}{\lVert r_{j+1}-r_j\rVert^2},0,1
\right),
$$

$$
\hat p_{ij}=r_j+\hat\tau_{ij}(r_{j+1}-r_j).
$$

The projection with the smallest cross-track error is selected:

$$
e_i=\min_j\lVert p_i-\hat p_{ij}\rVert_{xy},
$$

and its cumulative progress along $R$ is $\sigma_i$. During the first 48 m of a candidate:

$$
e_i\leq
\begin{cases}
10\text{ m}, & \ell_i\leq24\text{ m},\\
16\text{ m}, & 24\text{ m}<\ell_i\leq48\text{ m},
\end{cases}
$$

$$
\sigma_i+5\text{ m}\geq\sigma_{i-1}.
$$

The second condition permits small graph noise but rejects a prefix that first drives backwards along the route. If at least 12 m were evaluated, the prefix must also advance by

$$
\sigma_{\max}\geq\min(10\text{ m},0.35\ell).
$$

The soft alignment penalty is

$$
A(P)=0.12\sum_i e_i.
$$

It ranks feasible start/end variants without allowing an unaligned shortcut to pass the hard envelope.

## 3. Local suffix model

At each feasible access point the planner builds an exact local connection to the trigger. A bowed candidate with lateral offset $o$ is sampled as

$$
c(u)=p_0+u(t-p_0)+\mathbf n\,o\sin(\pi u),
\qquad 0\leq u\leq1,
$$

where $\mathbf n$ is the planar normal to the access-to-target direction. Offsets are sampled from

$$
o\in\{0,\pm1.5,\pm3,\pm4.5\}\text{ m}.
$$

If the exact trigger is unreachable for a purely local fallback, endpoint rings from 0.8 to 6 m are available. A graph-assisted route, however, requires the exact endpoint; it may not hide a bad entrance by stopping on a loose ring around the target.

### Dynamic-object clearance

Nearby scene vehicles are represented by oriented projected dimensions. At a candidate point with local coordinates $(x_i,y_i)$, an object $k$ conflicts when both expanded-axis separations are negative:

$$
\Delta x_{ik}=|x_k-x_i|-\left(\frac L2+\frac{L_k}{2}+0.35\right),
$$

$$
\Delta y_{ik}=|y_k-y_i|-\left(\frac W2+\frac{W_k}{2}+0.35\right),
$$

$$
\Delta x_{ik}<0\ \land\ \Delta y_{ik}<0\quad\Rightarrow\quad\text{reject}.
$$

The clearance used for ranking is

$$
C_{\min}=\min_{i,k}\sqrt{\max(0,\Delta x_{ik})^2+\max(0,\Delta y_{ik})^2}.
$$

Ordinary map-tracked traffic and parked scene vehicles are merged. Nearby parked vehicles can be temporarily enrolled in `mapmgr` tracking so a disabled traffic car still participates in collision checks.

### Static geometry and vehicle footprint

Each path segment is tested by five parallel static rays at lateral offsets

$$
y\in\{-b,-\tfrac b2,0,\tfrac b2,b\},
\qquad b=\frac W2+0.30\text{ m}.
$$

This approximates the swept width of the body and catches a charger, post, or fence that falls just outside the centre ray. A hit more than 0.18 m before the end of a segment rejects that segment.

### Surface feasibility

Ground samples estimate centre height, left/right support height, longitudinal step, slope, and cross-slope. The path is rejected if the required step or inclination exceeds limits derived from vehicle dimensions and suspension-oriented defaults. Valid but uneven samples contribute the risk term $S_r$.

### Local candidate score

Every feasible local suffix receives

$$
S(c)=220-42E_t-1.8|o|-0.12L_c
+\min(18,2.2C_{\min})-3S_r,
$$

where $E_t$ is final trigger error and $L_c$ is local path length. Exact target error dominates the score by design.

## 4. Complete-route selection

The primary cost of a graph-assisted candidate is deliberately simple:

$$
J(P,c)=L_G(P)+L_c.
$$

For an access edge, the optimistic lower bound is

$$
B(P,e)=L_G(P)+\delta_e.
$$

Candidates are evaluated in ascending $B$. Once

$$
B>J_{best}+0.75\text{ m},
$$

remaining candidates are pruned because no local suffix can be shorter than the straight access-to-target distance. Complete routes are selected by minimum $J$; $S(c)$ breaks ties inside 0.75 m. This prevents a high-clearance 95 m detour from beating a feasible 68 m entrance.

```mermaid
flowchart TD
  Candidate["Next graph/access candidate"] --> Bound{"B > best J + 0.75 m?"}
  Bound -->|yes| Stop["Prune this and all later candidates"]
  Bound -->|no| Align{"Reference-aligned?"}
  Align -->|no| Candidate
  Align -->|yes| Suffix{"Exact local suffix feasible?"}
  Suffix -->|no| Candidate
  Suffix -->|yes| Cost["J = graph length + suffix length"]
  Cost --> Better{"Lower J, or score wins near tie?"}
  Better -->|yes| Save["Replace best route"]
  Better -->|no| Candidate
  Save --> Candidate
```

The chosen polyline is densified so adjacent graph waypoints are no more than 4 m apart. Densification does not change the geometric route; it prevents the low-speed controller from steering directly at a distant node across the inside of a curve.

## 5. Free-space sensing and local recovery graph

The approach planner shares its environment model with obstruction recovery. A 180° fan is cast in the active travel direction:

$$
\theta_k=10^\circ k,\qquad k=-9,-8,\ldots,9,
$$

$$
\mathbf d_k=\cos\theta_k\,\mathbf f_d+\sin\theta_k\,\mathbf l_d,
$$

where $(\mathbf f_d,\mathbf l_d)$ is the forward basis for drive and the reversed basis for reverse. Each direction again uses five width probes.

When a single smooth bypass is unavailable, a bounded spatial graph is built around the car. It uses radii

$$
\{4.5,9,15,22,30,39,49\}\text{ m}
$$

and 24 angular samples per ring. Candidate edges are collision- and surface-checked. A* minimizes

$$
g(n')=g(n)+L_{nn'}+1.6L_{nn'}\,I(x_{n'}<x_n-0.5)+0.015|y_{n'}|,
$$

with Euclidean goal distance as the heuristic. The extra term discourages reversing when forward space exists without making reverse motion impossible.

```mermaid
stateDiagram-v2
  [*] --> NativeRoute
  NativeRoute --> PredictAccess: target within 75 m
  PredictAccess --> NativeRoute: no aligned graph route / cooldown
  PredictAccess --> FollowPolyline: complete route selected
  FollowPolyline --> Arrived: physical trigger + low speed
  FollowPolyline --> Replan: static contact / no waypoint progress
  Replan --> SmoothBypass: minimum-offset corridor exists
  Replan --> SpatialGraph: smooth corridor unavailable
  Replan --> ReverseEscape: no forward graph and rear is clear
  SmoothBypass --> NativeRoute: obstruction passed
  SpatialGraph --> NativeRoute: local graph completed
  ReverseEscape --> Replan: 3–6 m escape completed
  Replan --> Waiting: no safe motion
  Waiting --> Replan: environment changes
```

## 6. Execution and replanning

At 75 m from a physical target, `autopilot.lua` asks for a graph-assisted plan. Failed attempts retry after two seconds; a failed active approach applies a ten-second cooldown before native routing is reconsidered. Traffic-signal holds and active intersection clearing suppress premature replanning.

The Vehicle Lua controller tracks the densified points, reduces speed near the final point, and requires both the completion radius and low vehicle speed before reporting success. It also records best distance and time without progress. Static contact within 1.65 m starts recovery after 1.5 seconds; ordinary no-progress recovery retains its longer configurable delay.

Straight and curved trajectory rays run independently of the strategic 330 ms planner snapshot. They estimate comfortable and emergency stopping interventions continuously at vehicle-update frequency, so visualization cadence does not reduce collision-braking responsiveness.

## Decision visualization

Enable **Settings → AI Driver → Visualize AI decisions** to render the model in world space.

| Color/shape | Meaning |
| --- | --- |
| Blue rays | sensor direction is clear to its sampled range |
| Red rays | static geometry or a vehicle blocked the sample |
| Red candidate path | rejected by collision, surface, alignment, or reachability checks |
| Amber candidate path | feasible but not selected |
| Green polyline/nodes | selected graph, local suffix, or recovery path |
| Text label | current planner mode, score/error, and clearance summary |

Rendering uses a cached model and does not recalculate the expensive terrain/space scan every frame.

## Complexity and limits

Let $A$ be the number of access edges, $P$ the number of valid graph start/end paths, $M$ the number of points in a candidate, and $O$ the number of nearby vehicles. The local collision phase is approximately $O(PMO)$ plus static/surface probes. Lower-bound ordering and the 0.75 m branch-and-bound condition normally stop evaluation well before all access paths need a suffix.

The model remains dependent on BeamNG road nodes, link drivability, terrain queries, static ray casts, and vehicle dimensions. It cannot infer a legal entrance absent from the map graph, distinguish every decorative mesh from a drivable surface, or guarantee human-level behavior on arbitrary community maps. The planner is deterministic geometry and graph search, not learned perception.

## Related pages

- [[AI Driver and Recovery]]
- [[Order Generation and Routing]]
- [[Architecture]]
- [[Configuration Reference]]
- [[Troubleshooting and Compatibility]]
