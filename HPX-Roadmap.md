_Last updated: 2026-12-11. See also: [[HPX Strategic Development Goals]]._
 
HPX reaches its development goals in three phases. First, 2.1.0 consolidates correctness, performance and platforms. Next, later releases open the runtime to compiler and AI/ML input. Finally, the long-term phase delivers the unified control plane, agentic AI orchestration, and safety and security by default. Each phase ends at a gate with measurable exit criteria. 2.1.0 is planned for mid-January 2027; later dates and owners are still open (see Open questions). The workstreams follow the areas of the strategic goals: standards, performance, distribution, portability, quality, observability and community.
 
## At a glance
 
![HPX roadmap: 3 phases, 9 lanes, 3 gates](https://raw.githubusercontent.com/wiki/TheHPXProject/hpx/pics/hpx-roadmap.png)
 
Read each lane left to right: Phase 1 lays the hooks (task sizes, annotations, measured machine settings, clean CI) that the control plane and agent work build on in Phases 2 and 3. Agentic AI work starts in Phase 2.
 
## Phase 1: consolidate (2.1.0)
 
Phase 1 makes the 2.0 foundations correct, measurable and stable, and lays the hooks the later phases build on. The 2.1.0 release is planned for mid-January 2027.
 
| Workstream | Deliverables |
| --- | --- |
| Standards | Fix open ranges and algorithm bugs (`search_n`, set operations, `make_heap` with `par`, sentinels, projections); sender policies and native sender paths for the parallel algorithms; P3552 `task<T>` with environments, allocators and scheduler affinity; P2300 `task_group` |
| Performance | Task sizes for all parallel algorithms and actions; stack size annotations; local-priority-tuned-fifo scheduler with its tuner; idle-worker spinning policy; machine-measured settings (`hpx_tune`); vectorized (datapar) algorithms |
| Distribution | Action annotations for component actions in reflection builds; correct segmented traversal at partition boundaries; distributed final merge for segmented `sort`; non-blocking collectives; supervision evicts fenced peers; robust parcelport startup and shutdown |
| Portability | Clang and MSVC modules builds green; `import std`; CUDA builds on Windows in CI; vcpkg, EasyBuild and Spack ports for 2.x |
| Quality and security | Fix the known races and deadlocks (run loop, `concurrent_vector`, timed waits, `stop_token`, `condition_variable`, child threads run directly); sharded CI on all platforms; REUSE compliance; hardened workflows; working `HPX_WITH_CONTRACTS=OFF` path; modules include only umbrella headers of other modules |
| Observability | Tracy as the default tracing back end, with optional call stacks; ITT parcel events; performance history graphs |
| Community | Manual pages for new tools and settings; documentation deployed per release; contributor conventions (AGENTS.md); release notes for 2.1.0 |
 
### Progress since the first version (2026-11-12 to 2026-12-11)
 
343 pull requests were merged to master in this period. Every Phase 1 workstream moved, and most of the original work items are now merged. Work also landed that the first version did not plan for Phase 1:
 
* **Native sender paths for the parallel algorithms** (scan, set, partition, sort and heap, merge, search, key-based and copy algorithms), on top of the sender policies for the legacy future algorithms.
* **P3552 `task<T>` phases 1 to 3** (environments and allocators, scheduler affinity, `with_error`), which the first version scheduled for Phase 2.
* **`hpx_tune` and the tuning module**, which measure the machine (idle behaviour, chunking, memory rates, parcels) and write the settings the schedulers and executors use. This is the first runtime component that turns measurements into decisions, an early piece of the control plane.
* **Vectorized algorithms**: datapar kernels for find, search, equal, mismatch, min/max, merge, scans, `copy_if`, heap and sort checks, `fill` and `replace`, a C++26 `std::simd` back end, and a reworked `hpx::sort` (IPS⁴o and IPS²Ra) with a new `hpx::radix_sort`.
* **Device conduits**: moving GPU memory below the parcelports through GPU-aware MPI, UCX (with shared memory on one node) and NCCL/RCCL. This starts the Phase 2 communication work and track item T4 (protocol choice per message).
* **Suspending fork-join executor** and executors that report their own costs and minimal chunk times.
 
### Phase 1 work items
 
Every 2.1.0 deliverable above, with its GitHub issues and pull requests. Status as of 2026-12-11. Rows marked *new* were added in this update.
 
| Workstream | Item | Tracking | Status |
| --- | --- | --- | --- |
| Standards | `ranges::search_n` compiles in all overloads | [#7937](https://github.com/TheHPXProject/hpx/issues/7937), [#7938](https://github.com/TheHPXProject/hpx/issues/7938); sender path [#8088](https://github.com/TheHPXProject/hpx/issues/8088), [#8257](https://github.com/TheHPXProject/hpx/issues/8257) | In review (sender path merged) |
| Standards | Correct results from parallel set operations | [#7932](https://github.com/TheHPXProject/hpx/issues/7932), [#7933](https://github.com/TheHPXProject/hpx/issues/7933), [#8065](https://github.com/TheHPXProject/hpx/issues/8065), [#8250](https://github.com/TheHPXProject/hpx/issues/8250) | Merged |
| Standards | Valid heaps from `make_heap` with `par` | [#7905](https://github.com/TheHPXProject/hpx/issues/7905), [#7910](https://github.com/TheHPXProject/hpx/issues/7910) | Merged |
| Standards | Ranges algorithms accept sentinels of a different type | [#8003](https://github.com/TheHPXProject/hpx/issues/8003), [#8004](https://github.com/TheHPXProject/hpx/issues/8004), [#8130](https://github.com/TheHPXProject/hpx/issues/8130), [#8191](https://github.com/TheHPXProject/hpx/issues/8191), [#8264](https://github.com/TheHPXProject/hpx/issues/8264), [#8305](https://github.com/TheHPXProject/hpx/issues/8305) | Merged |
| Standards | Sender policies for the legacy future algorithms | [#7983](https://github.com/TheHPXProject/hpx/issues/7983) | Merged |
| Standards | *new* Native sender support for the parallel algorithms | [#8083](https://github.com/TheHPXProject/hpx/issues/8083), [#8084](https://github.com/TheHPXProject/hpx/issues/8084), [#8085](https://github.com/TheHPXProject/hpx/issues/8085), [#8086](https://github.com/TheHPXProject/hpx/issues/8086), [#8087](https://github.com/TheHPXProject/hpx/issues/8087), [#8089](https://github.com/TheHPXProject/hpx/issues/8089), [#8090](https://github.com/TheHPXProject/hpx/issues/8090), [#8091](https://github.com/TheHPXProject/hpx/issues/8091), [#8256](https://github.com/TheHPXProject/hpx/issues/8256) | Merged |
| Standards | P3552 environments, allocators, scheduler affinity and `task<T>` | [#8043](https://github.com/TheHPXProject/hpx/issues/8043), [#8199](https://github.com/TheHPXProject/hpx/issues/8199), [#8341](https://github.com/TheHPXProject/hpx/issues/8341), [#8212](https://github.com/TheHPXProject/hpx/issues/8212) | Merged |
| Standards | *new* Ranges fixes: projections, list-initialized values, `starts_with`/`ends_with`, `partial_sort` | [#8201](https://github.com/TheHPXProject/hpx/issues/8201), [#8309](https://github.com/TheHPXProject/hpx/issues/8309), [#8342](https://github.com/TheHPXProject/hpx/issues/8342), [#8381](https://github.com/TheHPXProject/hpx/issues/8381), [#8239](https://github.com/TheHPXProject/hpx/issues/8239), [#8240](https://github.com/TheHPXProject/hpx/issues/8240), [#8308](https://github.com/TheHPXProject/hpx/issues/8308), [#8313](https://github.com/TheHPXProject/hpx/issues/8313), [#8361](https://github.com/TheHPXProject/hpx/issues/8361), [#8372](https://github.com/TheHPXProject/hpx/issues/8372), [#8238](https://github.com/TheHPXProject/hpx/issues/8238) | Merged |
| Standards | *new* `hpx::radix_sort`; sequential `push_heap`, `pop_heap`, `sort_heap` | [#7810](https://github.com/TheHPXProject/hpx/issues/7810), [#8427](https://github.com/TheHPXProject/hpx/issues/8427) | Merged |
| Standards | P2300-style `task_group` | none yet | Not started |
| Performance | Task sizes for all parallel algorithms | [#7837](https://github.com/TheHPXProject/hpx/issues/7837), [#7947](https://github.com/TheHPXProject/hpx/issues/7947), [#7966](https://github.com/TheHPXProject/hpx/issues/7966), [#7967](https://github.com/TheHPXProject/hpx/issues/7967), [#7968](https://github.com/TheHPXProject/hpx/issues/7968), [#8195](https://github.com/TheHPXProject/hpx/issues/8195), [#8268](https://github.com/TheHPXProject/hpx/issues/8268), [#8433](https://github.com/TheHPXProject/hpx/issues/8433), [#8435](https://github.com/TheHPXProject/hpx/issues/8435) | Merged |
| Performance | Stack size annotations; task size facilities in thread_support | [#8020](https://github.com/TheHPXProject/hpx/issues/8020), [#8028](https://github.com/TheHPXProject/hpx/issues/8028), [#8029](https://github.com/TheHPXProject/hpx/issues/8029), [#8114](https://github.com/TheHPXProject/hpx/issues/8114), [#8267](https://github.com/TheHPXProject/hpx/issues/8267), [#8281](https://github.com/TheHPXProject/hpx/issues/8281) | Merged |
| Performance | Task size annotations of member functions bound to actions | [#8122](https://github.com/TheHPXProject/hpx/issues/8122) | Merged |
| Performance | local-priority-tuned-fifo scheduler and its tuner | [#8035](https://github.com/TheHPXProject/hpx/issues/8035), [#8117](https://github.com/TheHPXProject/hpx/issues/8117), [#8198](https://github.com/TheHPXProject/hpx/issues/8198), [#8202](https://github.com/TheHPXProject/hpx/issues/8202), [#8374](https://github.com/TheHPXProject/hpx/issues/8374), [#8375](https://github.com/TheHPXProject/hpx/issues/8375), [#8402](https://github.com/TheHPXProject/hpx/issues/8402), [#8449](https://github.com/TheHPXProject/hpx/issues/8449), [#8463](https://github.com/TheHPXProject/hpx/issues/8463), [#8471](https://github.com/TheHPXProject/hpx/issues/8471), [#8472](https://github.com/TheHPXProject/hpx/issues/8472) | Merged |
| Performance | One idle worker keeps spinning instead of sleeping; idle settings per pool | [#8036](https://github.com/TheHPXProject/hpx/issues/8036), [#8259](https://github.com/TheHPXProject/hpx/issues/8259), [#8279](https://github.com/TheHPXProject/hpx/issues/8279), [#8283](https://github.com/TheHPXProject/hpx/issues/8283) | Merged |
| Performance | *new* `hpx_tune` and the tuning module | [#8293](https://github.com/TheHPXProject/hpx/issues/8293), [#8294](https://github.com/TheHPXProject/hpx/issues/8294), [#8316](https://github.com/TheHPXProject/hpx/issues/8316), [#8317](https://github.com/TheHPXProject/hpx/issues/8317), [#8321](https://github.com/TheHPXProject/hpx/issues/8321), [#8332](https://github.com/TheHPXProject/hpx/issues/8332), [#8338](https://github.com/TheHPXProject/hpx/issues/8338), [#8350](https://github.com/TheHPXProject/hpx/issues/8350), [#8401](https://github.com/TheHPXProject/hpx/issues/8401), [#8437](https://github.com/TheHPXProject/hpx/issues/8437) | Merged |
| Performance | *new* Executor costs, minimal chunk times, one-core fast paths | [#8258](https://github.com/TheHPXProject/hpx/issues/8258), [#8270](https://github.com/TheHPXProject/hpx/issues/8270), [#8315](https://github.com/TheHPXProject/hpx/issues/8315), [#8328](https://github.com/TheHPXProject/hpx/issues/8328), [#8366](https://github.com/TheHPXProject/hpx/issues/8366), [#8367](https://github.com/TheHPXProject/hpx/issues/8367) | Merged |
| Performance | *new* Topology: core kinds, cache info, NUMA-balanced placement | [#8269](https://github.com/TheHPXProject/hpx/issues/8269), [#8327](https://github.com/TheHPXProject/hpx/issues/8327), [#8389](https://github.com/TheHPXProject/hpx/issues/8389), [#8291](https://github.com/TheHPXProject/hpx/issues/8291) | Merged |
| Performance | False-sharing padding in the moodycamel queue | [#8034](https://github.com/TheHPXProject/hpx/issues/8034) | Merged |
| Performance | Work-requesting scheduler fixes and optimization | [#7921](https://github.com/TheHPXProject/hpx/issues/7921), [#7957](https://github.com/TheHPXProject/hpx/issues/7957), [#8162](https://github.com/TheHPXProject/hpx/issues/8162), [#8343](https://github.com/TheHPXProject/hpx/issues/8343) | Merged |
| Performance | Work-requesting scheduler runs child threads directly | [#7789](https://github.com/TheHPXProject/hpx/issues/7789), [#7803](https://github.com/TheHPXProject/hpx/issues/7803) | Merged |
| Performance | *new* Fork-join executors: suspending variant, dynamic chunks, single tasks | [#8244](https://github.com/TheHPXProject/hpx/issues/8244), [#8247](https://github.com/TheHPXProject/hpx/issues/8247), [#8295](https://github.com/TheHPXProject/hpx/issues/8295), [#8304](https://github.com/TheHPXProject/hpx/issues/8304), [#8311](https://github.com/TheHPXProject/hpx/issues/8311), [#8320](https://github.com/TheHPXProject/hpx/issues/8320), [#8445](https://github.com/TheHPXProject/hpx/issues/8445), [#8230](https://github.com/TheHPXProject/hpx/issues/8230) | Merged |
| Performance | *new* Vectorized (datapar) algorithms and back ends | [#8076](https://github.com/TheHPXProject/hpx/issues/8076), [#8168](https://github.com/TheHPXProject/hpx/issues/8168), [#8186](https://github.com/TheHPXProject/hpx/issues/8186), [#8245](https://github.com/TheHPXProject/hpx/issues/8245), [#8363](https://github.com/TheHPXProject/hpx/issues/8363), [#8392](https://github.com/TheHPXProject/hpx/issues/8392), [#8393](https://github.com/TheHPXProject/hpx/issues/8393), [#8394](https://github.com/TheHPXProject/hpx/issues/8394), [#8395](https://github.com/TheHPXProject/hpx/issues/8395), [#8396](https://github.com/TheHPXProject/hpx/issues/8396), [#8407](https://github.com/TheHPXProject/hpx/issues/8407), [#8408](https://github.com/TheHPXProject/hpx/issues/8408), [#8414](https://github.com/TheHPXProject/hpx/issues/8414), [#8425](https://github.com/TheHPXProject/hpx/issues/8425), [#8429](https://github.com/TheHPXProject/hpx/issues/8429), [#8436](https://github.com/TheHPXProject/hpx/issues/8436), [#8443](https://github.com/TheHPXProject/hpx/issues/8443) | Merged |
| Performance | *new* `hpx::sort` rework (IPS⁴o, IPS²Ra) | [#8470](https://github.com/TheHPXProject/hpx/issues/8470) | Merged 2026-12-10 |
| Distribution | Action macros apply to component actions in reflection builds | [#8019](https://github.com/TheHPXProject/hpx/issues/8019), [#8048](https://github.com/TheHPXProject/hpx/issues/8048), [#8232](https://github.com/TheHPXProject/hpx/issues/8232), [#8253](https://github.com/TheHPXProject/hpx/issues/8253) | Merged |
| Distribution | Segmented algorithms correct at partition boundaries | [#7999](https://github.com/TheHPXProject/hpx/issues/7999), [#8000](https://github.com/TheHPXProject/hpx/issues/8000), [#7881](https://github.com/TheHPXProject/hpx/issues/7881), [#7882](https://github.com/TheHPXProject/hpx/issues/7882), [#8125](https://github.com/TheHPXProject/hpx/issues/8125), [#8128](https://github.com/TheHPXProject/hpx/issues/8128), [#8136](https://github.com/TheHPXProject/hpx/issues/8136), [#8213](https://github.com/TheHPXProject/hpx/issues/8213), [#8221](https://github.com/TheHPXProject/hpx/issues/8221) | Merged |
| Distribution | Distributed final merge for segmented `sort` | [#8032](https://github.com/TheHPXProject/hpx/issues/8032), [#8033](https://github.com/TheHPXProject/hpx/issues/8033); prerequisite [#8184](https://github.com/TheHPXProject/hpx/issues/8184) | In review (no activity since 2026-11-16) |
| Distribution | Collectives keep requests for a later generation; all hierarchical collectives asynchronous | [#8055](https://github.com/TheHPXProject/hpx/issues/8055), [#8364](https://github.com/TheHPXProject/hpx/issues/8364) | Merged |
| Distribution | Supervision evicts fenced peers safely | [#7922](https://github.com/TheHPXProject/hpx/issues/7922), [#8027](https://github.com/TheHPXProject/hpx/issues/8027), [#8111](https://github.com/TheHPXProject/hpx/issues/8111), [#8220](https://github.com/TheHPXProject/hpx/issues/8220) | Merged |
| Distribution | *new* Remote calls of plain functions with `hpx::async<&func>` | [#7796](https://github.com/TheHPXProject/hpx/issues/7796), [#8132](https://github.com/TheHPXProject/hpx/issues/8132) | Merged |
| Distribution | *new* Device conduits: GPU-aware MPI, UCX, NCCL/RCCL | [#8137](https://github.com/TheHPXProject/hpx/issues/8137), [#8152](https://github.com/TheHPXProject/hpx/issues/8152), [#8165](https://github.com/TheHPXProject/hpx/issues/8165), [#8166](https://github.com/TheHPXProject/hpx/issues/8166), [#8234](https://github.com/TheHPXProject/hpx/issues/8234), [#8242](https://github.com/TheHPXProject/hpx/issues/8242), [#8265](https://github.com/TheHPXProject/hpx/issues/8265), [#8280](https://github.com/TheHPXProject/hpx/issues/8280), [#8290](https://github.com/TheHPXProject/hpx/issues/8290), [#8299](https://github.com/TheHPXProject/hpx/issues/8299) | Merged |
| Distribution | *new* Parcel encoding and serialization efficiency | [#8146](https://github.com/TheHPXProject/hpx/issues/8146), [#8167](https://github.com/TheHPXProject/hpx/issues/8167), [#8170](https://github.com/TheHPXProject/hpx/issues/8170), [#8182](https://github.com/TheHPXProject/hpx/issues/8182), [#8233](https://github.com/TheHPXProject/hpx/issues/8233), [#8235](https://github.com/TheHPXProject/hpx/issues/8235), [#8274](https://github.com/TheHPXProject/hpx/issues/8274) | Merged |
| Distribution | *new* Parcelport and bootstrap robustness at startup and shutdown | [#8067](https://github.com/TheHPXProject/hpx/issues/8067), [#8073](https://github.com/TheHPXProject/hpx/issues/8073), [#8079](https://github.com/TheHPXProject/hpx/issues/8079), [#8092](https://github.com/TheHPXProject/hpx/issues/8092), [#8112](https://github.com/TheHPXProject/hpx/issues/8112), [#8116](https://github.com/TheHPXProject/hpx/issues/8116), [#8140](https://github.com/TheHPXProject/hpx/issues/8140), [#8187](https://github.com/TheHPXProject/hpx/issues/8187), [#8194](https://github.com/TheHPXProject/hpx/issues/8194), [#8434](https://github.com/TheHPXProject/hpx/issues/8434), [#8440](https://github.com/TheHPXProject/hpx/issues/8440), [#8441](https://github.com/TheHPXProject/hpx/issues/8441), [#8468](https://github.com/TheHPXProject/hpx/issues/8468) | Merged |
| Portability | C++20 modules CI on Clang 22 and 23 | [#7671](https://github.com/TheHPXProject/hpx/issues/7671), [#8047](https://github.com/TheHPXProject/hpx/issues/8047), [#8121](https://github.com/TheHPXProject/hpx/issues/8121), [#8312](https://github.com/TheHPXProject/hpx/issues/8312), [#8340](https://github.com/TheHPXProject/hpx/issues/8340) | Merged (confirm [#7671](https://github.com/TheHPXProject/hpx/issues/7671) can close) |
| Portability | Module builds on MSVC 19.44 and newer, VS2026 modules CI | [#8059](https://github.com/TheHPXProject/hpx/issues/8059), [#8061](https://github.com/TheHPXProject/hpx/issues/8061), [#8066](https://github.com/TheHPXProject/hpx/issues/8066), [#8141](https://github.com/TheHPXProject/hpx/issues/8141), [#8160](https://github.com/TheHPXProject/hpx/issues/8160), [#8169](https://github.com/TheHPXProject/hpx/issues/8169), [#8190](https://github.com/TheHPXProject/hpx/issues/8190), [#8192](https://github.com/TheHPXProject/hpx/issues/8192) | Merged |
| Portability | *new* `import std` in module interface units | [#8098](https://github.com/TheHPXProject/hpx/issues/8098), [#8346](https://github.com/TheHPXProject/hpx/issues/8346), [#8405](https://github.com/TheHPXProject/hpx/issues/8405), [#8406](https://github.com/TheHPXProject/hpx/issues/8406), [#8409](https://github.com/TheHPXProject/hpx/issues/8409) | Merged |
| Portability | CUDA builds on Windows (nvcc; Clang experimental) | [#7974](https://github.com/TheHPXProject/hpx/issues/7974), [#8150](https://github.com/TheHPXProject/hpx/issues/8150), [#8171](https://github.com/TheHPXProject/hpx/issues/8171) | Merged |
| Portability | *new* HIP and thrust support, ROCm-aware MPI detection | [#8133](https://github.com/TheHPXProject/hpx/issues/8133), [#8134](https://github.com/TheHPXProject/hpx/issues/8134), [#8142](https://github.com/TheHPXProject/hpx/issues/8142), [#8148](https://github.com/TheHPXProject/hpx/issues/8148), [#8153](https://github.com/TheHPXProject/hpx/issues/8153) | Merged |
| Portability | vcpkg, EasyBuild and Spack ports for 2.x | none yet | Not started (follows the release) |
| Quality and security | Race and deadlock in `run_loop::push_back` | [#7890](https://github.com/TheHPXProject/hpx/issues/7890), [#7891](https://github.com/TheHPXProject/hpx/issues/7891), [#8113](https://github.com/TheHPXProject/hpx/issues/8113), [#8193](https://github.com/TheHPXProject/hpx/issues/8193) | Merged (confirm [#7890](https://github.com/TheHPXProject/hpx/issues/7890) can close) |
| Quality and security | Data race in `concurrent_vector` move assignment | [#7853](https://github.com/TheHPXProject/hpx/issues/7853), [#8390](https://github.com/TheHPXProject/hpx/issues/8390), [#8398](https://github.com/TheHPXProject/hpx/issues/8398), [#8404](https://github.com/TheHPXProject/hpx/issues/8404) | Related fixes merged (confirm [#7853](https://github.com/TheHPXProject/hpx/issues/7853)) |
| Quality and security | Timed waits on futures from non-HPX threads | [#7915](https://github.com/TheHPXProject/hpx/issues/7915), [#7952](https://github.com/TheHPXProject/hpx/issues/7952), [#8108](https://github.com/TheHPXProject/hpx/issues/8108), [#8210](https://github.com/TheHPXProject/hpx/issues/8210), [#8282](https://github.com/TheHPXProject/hpx/issues/8282) | Merged |
| Quality and security | Late wakeups after a `condition_variable` timed wait | [#7916](https://github.com/TheHPXProject/hpx/issues/7916), [#8163](https://github.com/TheHPXProject/hpx/issues/8163) | Merged |
| Quality and security | Self-deadlock and use-after-free in `stop_token` callbacks | [#8046](https://github.com/TheHPXProject/hpx/issues/8046) | Not merged (no activity since 2026-11-11) |
| Quality and security | Use after free when checking a child thread run directly | [#8062](https://github.com/TheHPXProject/hpx/issues/8062) | Merged |
| Quality and security | `shared_future` coroutines return the right type; coroutine frame lifetime | [#8063](https://github.com/TheHPXProject/hpx/issues/8063), [#8126](https://github.com/TheHPXProject/hpx/issues/8126) | Merged |
| Quality and security | *new* Other races and deadlocks in synchronization primitives and schedulers | [#8118](https://github.com/TheHPXProject/hpx/issues/8118), [#8164](https://github.com/TheHPXProject/hpx/issues/8164), [#8214](https://github.com/TheHPXProject/hpx/issues/8214), [#8345](https://github.com/TheHPXProject/hpx/issues/8345), [#8353](https://github.com/TheHPXProject/hpx/issues/8353), [#8357](https://github.com/TheHPXProject/hpx/issues/8357), [#8358](https://github.com/TheHPXProject/hpx/issues/8358), [#8371](https://github.com/TheHPXProject/hpx/issues/8371), [#8397](https://github.com/TheHPXProject/hpx/issues/8397), [#8459](https://github.com/TheHPXProject/hpx/issues/8459) | Merged |
| Quality and security | *new* Shutdown and fatal-error hangs | [#8301](https://github.com/TheHPXProject/hpx/issues/8301), [#8325](https://github.com/TheHPXProject/hpx/issues/8325), [#8354](https://github.com/TheHPXProject/hpx/issues/8354), [#8355](https://github.com/TheHPXProject/hpx/issues/8355) | Merged |
| Quality and security | Flaky `count_direct_children_7830` test | [#7943](https://github.com/TheHPXProject/hpx/issues/7943) | Open |
| Quality and security | *new* Timing-dependent tests made robust | [#8107](https://github.com/TheHPXProject/hpx/issues/8107), [#8109](https://github.com/TheHPXProject/hpx/issues/8109), [#8143](https://github.com/TheHPXProject/hpx/issues/8143), [#8205](https://github.com/TheHPXProject/hpx/issues/8205), [#8285](https://github.com/TheHPXProject/hpx/issues/8285), [#8292](https://github.com/TheHPXProject/hpx/issues/8292), [#8296](https://github.com/TheHPXProject/hpx/issues/8296), [#8314](https://github.com/TheHPXProject/hpx/issues/8314), [#8331](https://github.com/TheHPXProject/hpx/issues/8331), [#8465](https://github.com/TheHPXProject/hpx/issues/8465) | Merged |
| Quality and security | REUSE compliance and workflow hardening; DCO check | [#7991](https://github.com/TheHPXProject/hpx/issues/7991), [#7992](https://github.com/TheHPXProject/hpx/issues/7992), [#8077](https://github.com/TheHPXProject/hpx/issues/8077), [#8101](https://github.com/TheHPXProject/hpx/issues/8101) | Merged |
| Quality and security | Sharded CI portable to macOS and Windows; sharded modules workflows | [#8051](https://github.com/TheHPXProject/hpx/issues/8051), [#8066](https://github.com/TheHPXProject/hpx/issues/8066), [#8139](https://github.com/TheHPXProject/hpx/issues/8139) | Merged |
| Quality and security | Contracts warn about an ignored `HPX_WITH_CONTRACTS_MODE` only when it isn't the default | [#7716](https://github.com/TheHPXProject/hpx/issues/7716) | Merged |
| Quality and security | *new* Modules include only the umbrella headers of other modules | [#8227](https://github.com/TheHPXProject/hpx/issues/8227) | Merged |
| Quality and security | *new* Stack overflow handling: signal stacks, page size, watermarks | [#8288](https://github.com/TheHPXProject/hpx/issues/8288), [#8384](https://github.com/TheHPXProject/hpx/issues/8384), [#8387](https://github.com/TheHPXProject/hpx/issues/8387), [#8432](https://github.com/TheHPXProject/hpx/issues/8432) | Merged |
| Observability | Optional call stacks for Tracy messages; thread names and suspension zones | [#8005](https://github.com/TheHPXProject/hpx/issues/8005), [#8080](https://github.com/TheHPXProject/hpx/issues/8080), [#8158](https://github.com/TheHPXProject/hpx/issues/8158), [#8177](https://github.com/TheHPXProject/hpx/issues/8177), [#8207](https://github.com/TheHPXProject/hpx/issues/8207), [#8149](https://github.com/TheHPXProject/hpx/issues/8149) | Merged |
| Observability | Tracy as the default tracing back end | none yet | Not started |
| Observability | *new* ITT parcel events documented; gdb commands for HPX threads | [#8203](https://github.com/TheHPXProject/hpx/issues/8203), [#8307](https://github.com/TheHPXProject/hpx/issues/8307) | Merged |
| Observability | *new* Performance history: change attribution, log time axis, heatmap | [#8102](https://github.com/TheHPXProject/hpx/issues/8102), [#8323](https://github.com/TheHPXProject/hpx/issues/8323), [#8368](https://github.com/TheHPXProject/hpx/issues/8368) | Merged |
| Community | *new* `hpx_tune` manual page; documentation deployed per tag and branch; AGENTS.md conventions | [#8316](https://github.com/TheHPXProject/hpx/issues/8316), [#8329](https://github.com/TheHPXProject/hpx/issues/8329), [#8007](https://github.com/TheHPXProject/hpx/issues/8007), [#8196](https://github.com/TheHPXProject/hpx/issues/8196) | Merged |
 
**Exit criteria (gate G1):** 2.1.0 released with no open correctness issues in its milestone, performance tests at or above the 2.0.0 baseline on the reference Linux cluster, and green CI on Linux, Windows and macOS.
 
### 2.1.0 readiness (target mid-January 2027)
 
About five weeks remain, two of them over the holidays. The question for 2.1.0 is no longer whether the planned features land; most have. The question is whether the large amount of recent change can be stabilized in time.
 
**Can land by mid-January.** These are small and already have code:
 
* `ranges::search_n` ([#7938](https://github.com/TheHPXProject/hpx/issues/7938)): rebased and reviewed on 2026-11-30, ready for a final review.
* `stop_token` callbacks ([#8046](https://github.com/TheHPXProject/hpx/issues/8046)): a contained fix with tests, but it has been idle since 2026-11-11. It needs an owner to rebase it. This is a correctness fix, so G1 depends on it.
* Flaky `count_direct_children_7830` ([#7943](https://github.com/TheHPXProject/hpx/issues/7943)): fix it or quarantine it before the release candidate.
* Close or retarget the issues whose fixes merged: [#7671](https://github.com/TheHPXProject/hpx/issues/7671), [#7853](https://github.com/TheHPXProject/hpx/issues/7853), [#7890](https://github.com/TheHPXProject/hpx/issues/7890), [#7837](https://github.com/TheHPXProject/hpx/issues/7837).
 
**At risk.** This can land only if someone picks it up before the freeze:
 
* Distributed final merge for segmented `sort` ([#8033](https://github.com/TheHPXProject/hpx/issues/8033)): it has been idle since 2026-11-16, and its prerequisite ([#8184](https://github.com/TheHPXProject/hpx/issues/8184)) has merged. If it isn't in review again by the freeze, move it to 2.2.
 
**Move out of 2.1.0.** These have not started, or they depend on the release itself:
 
* P2300 `task_group`: no work exists yet; move to Phase 2.
* Tracy as the *default* back end: switching the default this late is risky. Ship Tracy as the recommended back end in 2.1.0 and switch the default in 2.2.
* vcpkg, EasyBuild and Spack ports: these follow the release tag, so plan them for the weeks after 2.1.0.
 
**Main risk: stabilization, not features.** Merges ran at about a dozen per day. Several large performance changes merged in the last days before this update: the `hpx::sort` rework, adaptive spinning and wake rules in the tuned scheduler, and vectorized algorithm dispatch. The device conduits and the parcel fast path are also new. Each of these affects the G1 performance and green-CI criteria. Suggested schedule:
 
| Date | Step |
| --- | --- |
| 2026-12-18 | Feature freeze: after this date only fixes and the items above merge |
| 2026-12-18 to 2027-01-04 | Soak: full performance runs against the 2.0.0 baseline on the reference cluster; triage the 2.1.0 milestone |
| 2027-01-05 | 2.1.0-rc1 and a draft of the release notes (343+ PRs, grouped by the workstreams above) |
| 2027-01-15 | 2.1.0, if no rc1 regressions remain open; otherwise rc2 and a release one week later |
 
New features that are opt-in (the device conduits, the parcel fast path, the Clang CUDA build on Windows) can ship marked experimental. That way they don't hold back G1.
 
## Phase 2: open the runtime (releases after 2.1.0)
 
Phase 2 turns the runtime into a platform others can steer: the information the scheduler already uses becomes an interface, and the first prototypes of the overarching goals run on it.
 
| Workstream | Deliverables |
| --- | --- |
| Control plane | Clang/MLIR metadata for HPX constructs and `get_compiler_metadata()` on executors; a VariantRegistry with predicate-based selection; telemetry exported in one stable schema; a JIT service prototype; fast ML models for chunking and variants (see Unified control plane track) |
| Agentic AI | Single-chip agent runtime with a Python lifecycle API and a LangGraph adapter; heterogeneous CPU and accelerator scheduling; checkpoint and recovery of agent state; Ray and HPX bridge for multi-chip runs (see Agentic AI runtime track) |
| Safety and security | Tiered security CI with sanitizers, fuzzing and merge gates; C++26 contracts on internal and public APIs; serialization and parcelports that reject malformed or unauthenticated input; optional encrypted communication between localities; OpenSSF best practices for the supply chain; signed, reproducible releases with an SBOM; formal incident response; IACE design and prototype (see Safety and security track) |
| Standards | P2300 `task_group` (moved from 2.1.0); P3179 parallel range queries; public API and namespace policy formalized (HEP 2); deprecations scheduled. P3552 `task<T>` landed early, in 2.1.0 |
| Performance | NUMA hints honoured by every scheduler; work-requesting schedulers on the tuning policy; no regressions on the performance history graphs |
| Distribution | Zero-copy serialization of action arguments; MPI interoperation in multithreaded and funneled modes; distributed final merge for segmented `sort` if it misses 2.1.0; device conduits (GPU-aware MPI, UCX, NCCL/RCCL) out of experimental status, with protocol choice per message |
| Portability | macOS kept green; SYCL alongside CUDA and HIP; vcpkg, EasyBuild and Spack ports tracking each release |
| Observability | Tracy as the default tracing back end; performance counters and `hpx_tune` measurements exported as control plane telemetry |
| Community | A predictable release cadence with patch releases; documentation and examples current with each release; mentoring through GSoC and good first issues |
 
**Exit criteria (gate G2):** one compiler extension and one learned decision component driving scheduling end to end, one agentic workflow running across localities, and sanitizer-clean CI.
 
## Phase 3: unified control plane (long term)
 
Phase 3 delivers the three overarching goals as supported features, not prototypes.
 
1. **Unified control plane.** Scheduling, placement, memory and communication decisions are coordinated across the stack from program intent, runtime telemetry and AI/ML coordination. A full AI loop with continuous retraining and safe fallbacks, memory and communication policies driven by compiler annotations, and an OpenMP entry path. Applications opt in through standard executors and policies; hand-tuned settings become the fallback.
2. **Agentic AI orchestration.** HPX is a supported execution layer for agent frameworks, running long-lived and short-lived agents across nodes with the same API, with adapters for LangGraph, PydanticAI and CrewAI, deterministic replay, causal tracing and isolation and resource limits per agent.
3. **Safe and secure by default.** Intent-aware capability checks on every security-sensitive remote operation; Landlock-based runtime containment derived from those capabilities; AI-driven vulnerability detection in CI; Python (and possibly Rust) bindings as memory-safe entry points; signed releases with an SBOM as standard.
 
**Exit criteria (gate G3):** the control plane improves utilization over the hand-tuned baseline on representative HPC and AI workloads, and an external agent framework runs on HPX in production.
 
## Unified control plane track (HeliX)
 
The control plane goal is carried by HeliX, a four-year effort that closes the loop between compiler and runtime on top of HPX. The compiler makes HPX constructs visible, emits persistent intent metadata and code variants; the runtime consumes them at decision points (placement, scheduling, batching, protocol and variant choice) and feeds telemetry back for offline tuning and online JIT specialization, steered by lightweight AI/ML models.
 
| Thrust | Deliverables | Phase |
| --- | --- | --- |
| T1 Compiler-visible constructs and metadata contract | Clang recognizes `hpx::async`, `hpx::for_each` and executors and attaches IR metadata (operation counts, strides, dependencies, cost estimates) kept in ELF sections or sidecar files; an MLIR dialect for HPX tasks, futures, algorithms and remote calls; `get_compiler_metadata()` on executors and policies, queried in under 100 ns | 2 |
| T2 Variant families | The compiler emits variants per kernel (schedules, AoS and SoA layouts, vectorization, tree, ring or GPU collectives); a VariantRegistry selects by predicates over system state, with small ML models for ambiguous cases; telemetry prunes unused variants and finds missing ones | 2 |
| T3 Telemetry loop and JIT | An LLVM ORC JIT service in HPX re-specializes kernels off the critical path (target 10 to 50 ms, else keep the current variant); watchdogs on performance counters trigger it on phase shifts; a persistent, distributed cache of compiled variants | 2 to 3 |
| T4 Memory and communication control plane | Layout descriptors drive NUMA and GPU placement; lifetime analysis enables arena allocation; prefetch hints for pointer chasing; communication regions set batching per region; compiler-extracted communication schedules; per-message protocol choice across MPI, UCX and libfabric | 2 to 3 |
| T5 Standards-aligned migration | Compiler-visible executors behind the standard parallel algorithms and executors; an OpenMP front end that lowers to HPX executors; pluggable CUDA, HIP and SYCL back ends with safe defaults | 2 to 3 |
| AI-driven optimization | Gradient-boosted trees (under 1 µs inference) for frequent choices such as chunk size; neural and RL models for placement, repartitioning and aggregation; continuous retraining from telemetry with validation and safe fallbacks; multi-objective weights for throughput, energy and tail latency | 3 |
 
Yearly milestones: Year 1, a minimal demo in which Clang/MLIR emits metadata, registers two variants and HPX picks between them. Year 2, memory and communication co-design, fast ML models for chunking and variants, the OpenMP front end and GPU parity. Year 3, the full AI loop with retraining and fallbacks, multi-node GPU scaling and a portability study on two CPU and two GPU generations against MPI+OpenMP+CUDA and Kokkos. Year 4, partner application case studies on scientific applications and emerging accelerators, packaged releases and upstreaming into HPX and, where feasible, LLVM/MLIR.
 
Phase 1 already supplies the first hooks: task sizes and stack size annotations are runtime-visible intent of exactly the kind the metadata contract formalizes. `hpx_tune` and the tuning module measure the machine and turn the measurements into scheduler and executor settings, and executors now report their own costs. These are the offline half of the telemetry loop, before any learned model is involved. Earlier adaptive chunk-size work that combined compile-time features with runtime measurements gave 12 to 35% speedups over fixed policies.
 
Risks specific to this track: metadata and inference overhead eating the gains (strict budgets, per-loop rather than per-iteration decisions, caching), cold starts for learned models (conservative defaults, bounded exploration), and dependence on compiler extension points (keep the metadata schema compiler-independent and publish it).
 
## Agentic AI runtime track
 
The agentic AI goal is carried by a native distributed agent runtime, first targeted at a heterogeneous agentic AI platform: a chip that pairs many RISC-V CPU cores with integrated AI accelerators. Agents stay in the frameworks people already use; HPX runs them underneath, routing reasoning to CPU cores and tool execution to accelerators, so developers no longer pin threads and write custom schedulers by hand.
 
The gaps it closes: existing agent frameworks ignore hardware topology, cluster orchestrators know nothing about accelerator affinity or agent state, and none of them offer deterministic replay, native checkpointing of agent state or core-level observability.
 
| Layer | What it provides |
| --- | --- |
| Python API | Framework-agnostic agent lifecycle: `deploy()`, `execute()`, `checkpoint()`, `recover()`, inspect |
| Framework adapters | LangGraph graph nodes become HPX actions; PydanticAI tool schemas become a distributed tool registry; CrewAI tasks become heterogeneous execution plans; a small interface for other frameworks |
| Native execution | HPX schedules actions across CPU cores and accelerators with topology and affinity awareness; Ray handles multi-node placement and supervision, one Ray actor plus one HPX locality per chip, linked through an HPX parcelport bridge |
 
First analysis: [RayX](https://github.com/byekrang/RayX), an early-stage bridge in which Ray actors launch HPX executables that communicate through an HPX parcelport, shows that the Ray and HPX integration is feasible. The milestone 2 bridge builds on it.
 
Second analysis: [langX](https://github.com/RohanOnKeys/langX) runs LangGraph graph nodes as HPX actions on worker localities, with HPX supervision fencing and a coordinator-side commit fence. In 760 failure runs on up to five Rostam nodes (killed, frozen and replaced workers, and a coordinator crash resumed from a checkpoint), every run kept the stock LangGraph final state with no lost step and no outbox effect applied twice, the "survive a node failure without losing work" property of milestone 2, measured on CPUs.
 
| Capability | Deliverables | Phase |
| --- | --- | --- |
| Short-lived agents | Spawn an agent for one step and retire it cheaply as an HPX task or action, so large numbers of short-lived agents cost little more than long-lived ones | 2 |
| Heterogeneous scheduling | Profile agent phases (CPU-bound reasoning vs compute-bound tools) and route work automatically; model on-chip and inter-chip interconnects in a parcelport | 2 |
| Deterministic execution and replay | Reproducible scheduling for a given input and hardware configuration; step-by-step replay of a failed run | 2 to 3 |
| Checkpointing and recovery | Extend HPX checkpointing to Python agent state (reasoning history, tool outputs, model context); resume after a crash; pause, migrate to another chip and resume | 2 |
| Observability | Per-action records of core, latency, cross-chip messages and accelerator use, built on the Tracy and performance counter work; a utilization and latency dashboard; causal tracing and a replay UI | 2 to 3 |
 
Milestones, about 12 months in total:
 
1. **Single-chip runtime (months 1 to 3).** Python lifecycle API, a LangGraph adapter, HPX scheduling across CPU cores and accelerators, restart on crash.
2. **Distributed coordination (months 4 to 6).** Production-ready Ray and HPX bridge, documented determinism guarantees, checkpoint and recovery across chips, a monitoring dashboard. Exit: five or more agents on two or more chips survive a node failure without losing work.
3. **Framework ecosystem (months 7 to 12).** PydanticAI and CrewAI adapters, replay UI and causal tracing, SLA monitoring of latency, throughput and failure rates.
 
Risks specific to this track: determinism across mixed-precision accelerators and non-deterministic model sampling (record and replay model outputs rather than re-sampling), access to the target hardware (develop against simulators first), and adapters drifting as agent frameworks change (keep the adapter interface small and versioned).
 
## Safety and security track
 
The safety and security goal is carried by a two-year program that makes safety, security and privacy requirements at every stage of HPX development. It removes whole classes of vulnerabilities (memory safety, concurrency, logic errors) instead of fixing bugs one at a time, and it covers both threats to applications that use HPX and threats to the HPX codebase and supply chain.
 
| Thrust | Deliverables | Phase |
| --- | --- | --- |
| Security-focused CI/CD | Fast pre-merge checks (linters, unit tests) plus scheduled heavy jobs (ASan, TSan, UBSan, LSan, fuzzing, CodeQL, clang-tidy); merges blocked on critical findings; a regression test or minimized fuzz input required for every fixed defect; dependency and secret scanning; OpenSSF best practices (builds on the REUSE and workflow hardening done in Phase 1) | 2 |
| Hardened builds and SBOM | Hardened standard library builds; reproducible, signed release artifacts with provenance; a software bill of materials published with every release | 2 |
| API hardening | C++26 contract specifiers and assertions on internal and user-facing APIs, active in debug and CI builds and off in release builds; bounds checks, safe integer arithmetic and stricter type safety following the standard library hardening proposals; a hardened HPX API build | 2 |
| Hardened communication | Serialization and parcelports reject malformed or unauthenticated input (fuzzed, see above); optional encrypted communication between localities | 2 |
| API call sequencing | Finite-automaton runtime monitors that detect calls in the wrong order or on objects in invalid states | 2 to 3 |
| Intent-Aware Capability Enforcement (IACE) | Security-sensitive parcels carry an intent; the runtime admits a request only if capability, intent, target policy and runtime context all allow it, and authority never widens along asynchronous delegation chains | 2 (design, prototype) to 3 |
| Runtime sandboxing | Landlock-based containment that turns IACE capabilities and intents into OS restrictions on files, network, processes and IPC, adapts as tasks spawn and delegate, runs without root and under Slurm | 3 |
| AI-driven vulnerability detection | A pluggable CI analyzer with domain-adapted open-weight models that finds both conventional vulnerabilities and IACE policy violations, tuned for cost through quantization and staged analysis | 3 |
| Memory-safe language bindings | Python bindings for the most important HPX APIs; Rust bindings as a stretch goal | 3 |
| Community and incident response | Formal vulnerability reporting and triage with a permanent responder; security champions; train-the-trainer program reaching about 240 people; secure coding guidance in the developer and user docs | 2 to 3 |
 
Runtime sandboxing and AI-driven detection depend on the hardened CI/CD and the IACE prototype, so they start once both are in place. Each milestone ships as an HPX security release for early user feedback.
 
Risks specific to this track: fuzzing and sanitizer runs are compute-intensive (mitigated by sampling, scheduled runs and donated compute), stricter checks can slow contributors (fast pre-merge tier, clear guidance, mentoring), and tool noise (tuned rule sets, triage by security champions).
 
## Success metrics
 
| Area | Metric | Target | Phase |
| --- | --- | --- | --- |
| Performance | Performance test results vs the 2.0.0 baseline on the reference Linux cluster | No regression | 1 |
| Control plane | Speedup vs MPI+OpenMP+CUDA and Kokkos baselines, or equal speed with less developer effort | Statistically significant | 3 |
| Control plane | Decision quality vs an oracle best-of-variants | Gains traced to specific metadata and knobs | 3 |
| Control plane | Overhead budgets: metadata query, tree inference, JIT latency | < 100 ns, < 1 µs, 10 to 50 ms off the critical path | 2 |
| Control plane | Portability | Two CPU and two GPU generations | 3 |
| Safety and security | CWEs and CVEs found with SARD and Juliet | 50% reduction | 3 |
| Safety and security | ASan, TSan and UBSan failures per release | 60% reduction | 3 |
| Safety and security | Mean time from vulnerability report to confirmed fix | 14 days | 2 |
| Safety and security | Test coverage of scheduler, parcel and AGAS modules | 80% | 3 |
| Safety and security | Parsers and RPC interfaces under continuous fuzzing | 5 interfaces | 2 |
| Safety and security | IACE violations caught per release | Operational | 3 |
| Safety and security | Security releases with an SBOM and published security posture | 4 releases | 2 to 3 |
| Agentic AI | Agents on one chip scheduled across CPU cores and accelerators, without manual pinning | LangGraph agent running end to end | 2 |
| Agentic AI | Multi-agent system that survives a node failure | 5+ agents on 2+ chips, no lost work | 2 |
| Agentic AI | Hardware utilization under agent workloads | Above 85% | 3 |
| Agentic AI | Framework adapters in active use | 3 or more | 3 |
| Community | People trained through the train-the-trainer program | 240 | 2 to 3 |
 
## Dependencies and risks
 
| Risk | Affects | Mitigation |
| --- | --- | --- |
| Compiler support for modules and reflection lags (Clang crashes, MSVC regressions) | Phases 1 and 2 | Keep non-module builds first-class; narrow, version-guarded workarounds; report upstream |
| Upstream stdexec and P2300 APIs keep moving | Phases 1 and 2 | Track stdexec closely, keep the re-export layer thin |
| Compiler extensions need partners outside the project | Phase 2 control plane | Define the metadata interface first, so any compiler can target it |
| Learned decisions cost more than they save | Phases 2 and 3 | Measure against the hand-tuned baseline; keep decisions off the hot path; fall back to the tuner |
| Agentic workloads differ from HPC tasks (I/O-bound, long waits) | Phase 2 agentic AI | Prototype with real agent workflows early and adjust the scheduler from measurements |
| A high merge rate just before 2.1.0 (about a dozen PRs a day, large scheduler and sort changes in December) | Phase 1 gate | Feature freeze, a performance soak against the 2.0.0 baseline, ship opt-in features as experimental |
| Contributor time is limited | All phases | Small, reviewable slices; GSoC and mentoring; phases ordered so each one ships value on its own |
 
## Open questions
 
* [x] Target date for 2.1.0: mid-January 2027 (see 2.1.0 readiness)
* [ ] Target dates for gates G2 and G3
* [ ] Owners for the stalled 2.1.0 items: `stop_token` callbacks ([#8046](https://github.com/TheHPXProject/hpx/issues/8046)) and the distributed `sort` merge ([#8033](https://github.com/TheHPXProject/hpx/issues/8033))
* [ ] Whether the 2026-12-18 feature freeze holds, given the December merge rate
* [ ] Release cadence: a fixed number of feature releases a year, or release when ready
* [ ] Owners for each workstream, in particular the control plane and agentic AI prototypes
* [ ] Which compiler extension and which agent framework to partner with first
* [ ] Whether Phase 3 warrants a 3.0 version with API breaks