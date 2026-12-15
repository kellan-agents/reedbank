# Island Villages: Economy and production design

December 15, 2026. Design guidance, not a settled recipe or implementation specification. Island Villages is the working game title; Reedbank is Island 1, The Forgotten Garden is Island 2.

## Intent

The pleasure of skilled play is overlapping production timelines with a constrained workforce. Start the critical path early, use surplus workers productively, and shift labor when bottlenecks move. A small economy with asymmetric timings is more interesting than a large economy of equivalent recipes. O2 is a positive reference for both logistics and the visual legibility of work.

## Evidence from Outlanders 2

See [production evidence](https://github.com/kellan/outlanders2-research/blob/main/docs/PRODUCTION.md), [work timings](https://github.com/kellan/outlanders2-research/blob/main/data/work-timings/2026-11-02/work-timings.json), [food rates](https://github.com/kellan/outlanders2-research/blob/main/data/food-rates.json), [timing model](https://github.com/kellan/outlanders2-research/blob/main/docs/TIMING-MODEL.md), and [Middle Ground simulator regression](https://github.com/kellan/outlanders2-research/blob/main/data/port-sim/regression/level01b-crops-seed0.json). Most figures below are decoded/configured work time or modeled ceilings from version 30, not measured human gameplay.

- A day is 300 simulation seconds; common work windows are 180 seconds. Active labor per unit: sticks 4.46 s (including timber production), fruit 6.2, logs 11.2 (four per tree), reeds 13, milk 19.5, stone 65.8. Different resource costs span ~15x.
- Building construction labor is small relative to procurement and delivery: Clay Pit 31.2 worker-seconds, Farm 39, Basic House 65. Materials can be delivered ahead of the missing prerequisite, but hammering depends on completing the delivery step. A complex staged construction system is not required to obtain this benefit.
- Middle Ground's Farm costs 4 sticks and 10 clay. In one ported simulation, the Clay Pit and Basic House finish on days 1.27 and 1.28, the Farm on day 4.02. Crops have not yielded by day 5. A preexisting Foragers' Hut bridges the transition. The run is not optimized; exact Clay Pit animation time has not been verified.
- Production is not necessarily linear in worker count. Cheese ages for 400 s across six passive positions; theoretical output rises from 19.2 to 27 items/day with two workers. Open Kitchen reaches ~54.3 stew/day with two workers and its modeled stove ceiling prevents a third from improving this, though handling can change actual rates. Desert Cookhouse scales linearly in the model. Workers, stations, inputs and growth can independently limit output.
- Batch recipes create leverage: a log gives four sticks; flour gives eight bread (plus fuel); milk gives six cheese (plus fuel); two vegetables give three stew (plus fuel). More processing is not necessarily cheaper. Compare entire chains and food value, not only the final building's output.
- On Storefront, modeled delivered costs are 123 s/stone, 66 s/jungle log, 64 s/palm log, 68 s/reed; active extraction shares are 54%, 38%, 39%, 19%. Geography changes the economics. O2 carries one item at a time by default, with a 0.8 carrying speed multiplier, and has item-specific pickup/drop animations.
- Raw materials have different renewal models: finite rock piles and trees, infinite Clay Pit output, regrowing reeds/fruit, crops replanted each harvest. Finite map stocks are a budget, renewable production a rate.

## Principles to preserve

1. Deliberate timing asymmetry: experiment with 5–10x spread between fast and slow materials as the economy grows, not a universal numerical rule. Work duration should make intuitive sense for the resource.
2. Separate first-output latency, sustained throughput, worker capacity, station capacity, input supply, buffer capacity, renewal and haul time. Do not collapse them to a single price.
3. Make partial deliveries useful before all materials are available. Favor quick construction once supplied; physical stages are optional, not required for this principle.
4. Let bottlenecks migrate and jobs finish. Excess labor should have other useful work; after a finite production goal, reassignment is rewarding. Avoid permanent full staffing being universally optimal.
5. Make layout consequential through real walking and handling costs. Baseline one item per trip, consider loaded speed and actual animation costs. Prefer spatially meaningful buffers and direct delivery where appropriate; avoid compulsory double hauling unless it creates a choice.
6. Recurring consumption creates a different challenge from one-time construction. Starting food and limited early foraging can bridge investment in sustainable food. A garden should have establishment latency but worthwhile subsequent throughput.
7. Production should be legible in the world: visible work, materials, plant growth and stations. Learn from O2's strong visual communication. Animation and simulation timing should be coherent; don't arbitrarily stall workers to achieve balance.
8. New production chains should trade one scarce resource for another rather than simply superseding existing ones. Include batch yields and upstream work in balance comparisons.

## The Forgotten Garden: design hypothesis

Start from the existing fruit and reed vocabulary and gardener/shelter/hunger design rather than introduce several new resources. Test a fast available material, a slower capacity-constrained prerequisite (possibly existing reeds; choose after reviewing actual build), and a delayed biological food cycle. Provide enough starting stock and/or salvage to begin several projects but not complete them all. Let spare workers deliver materials, build shelter, forage, or advance restoration while the slow prerequisite is produced. Avoid making all these paths require the same slow material at once; a blocked settlement is not interesting. Do not mandate reed drying, clay, or a new station unless the existing economy fails to create meaningful choices.

Test distinct plausible openings: fast garden with delayed shelter; shelter first using available stock; overlapping slow material production and parallel construction. The player should be able to anticipate the food clock and recover from modest mistakes, while skilled sequencing is visibly faster.

## Balance workflow

Keep authoritative production configuration inspectable: inputs, batch yield, worker slots, active work seconds, passive delay and capacity, storage caps, source renewal, build costs, handling, shifts, movement and consumption. Use ratios relative to a game day or typical haul, not O2's absolute seconds; Island Villages has its own pacing. Initial tests should track time to first sustainable food, shelter, restoration, delivered stock, idle and blocked worker time, total hauling, and hunger. Compare plausible novice and expert policies and alternate layouts. A small headless model or instrumented simulation is a good bounded builder task; cheap models can extract data and run sweeps, creative lead reviews conclusions. No numerical Island 2 recipe is approved by this note.

This analysis did not inspect O2's actual art assets, independently rerun the O2 simulator, or reconcile with an authoritative current Island 2 implementation. The repository's published JS is a bundled artifact. Treat visual implementation details and exact tuning as follow-up research.

## Follow-up: tacit mastery and a civilization left behind

December 15, 2026, human design feedback.

### Depth can be learned without knowing the formula

An experienced O2 player can recognize that cheese feels higher-throughput than the kitchen without knowing that the kitchen has one stove. An observant expert might notice the stove and understand its capacity. A beginner can simply try more workers. All three can play successfully at their own level of understanding. Treat the simulation as a source of discoverable patterns, not a set of metrics the player must optimize explicitly. Show work, queues, idle workers and physical constraints; explain what an individual tender is waiting for on inspection. Do not automatically prescribe optimal staffing or require numerical literacy. Theoretical throughput is not actual delivered output or nutritional efficiency.

Effective capacity is also spatial: an O2 quarry can have four worker slots but fewer accessible stone sources, leaving additional workers idle. In Island Villages, separate the building's nominal worker capacity from available workspots, nearby sources and material readiness. An analogous reedcutter camp with only one ripe patch may not benefit from three workers. Let the resulting idle or waiting behavior be visible and let reassignment or relocation solve it. This is not a reason to manufacture arbitrary hidden penalties.

### Salvage and repair are central economic verbs

Island Villages takes place among the remains of a lost civilization, rather than a predominantly pristine wilderness. An island's inherited built environment should be an economic starting condition, not merely decoration. Salvage and repair should recur across chapters (without implying every island must include both). Salvage converts a finite inherited asset into mobile materials; repair consumes materials and/or labor to recover a useful capability, often sooner or more cheaply than building new. Where both are available on the same ruin, make the choice meaningful: keeping a useful location or future capacity versus immediate materials and freedom to build elsewhere. Some ruins may be only salvageable, some only repairable; avoid adding a forced binary choice to every object. Make the condition and expected outcome legible. Do not turn restoration into a universal strictly superior discount or require bespoke quest objects for every chapter.

For The Forgotten Garden, explore an abandoned garden or gardening infrastructure that can be restored, and a different ruined structure that can be salvaged for near-term construction stock. Test whether preserving versus reclaiming useful remnants, together with new construction and foraging, creates parallel work and a meaningful opening without adding new resource types. These are design hypotheses, not approved level content. The existing rootwell repair and skiff salvage already teach the vocabulary; build on them.
