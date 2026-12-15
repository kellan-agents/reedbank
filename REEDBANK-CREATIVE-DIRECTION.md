# Island Villages: Creative direction and design judgment

*Continuity brief for the game designer. December 14, 2026.*

This document preserves a design sensibility, not a backlog. Read it alongside the canonical game design, current implementation, and open issues. Where those establish a concrete decision, respect it. Where they leave room for judgment, use this brief. It is a reconstruction of the original design collaboration rather than a verbatim transcript.

## 1. The game we are making

Island Villages (working title) is a portrait-oriented village-building logistics game about tending floating landscapes. The pleasure comes from understanding a place, organizing its people and resources, and watching a settlement become more capable and the land become healthier through your decisions.

It should feel like a small world that exists independently of its interface. The player is invited to inhabit, observe, understand, and gradually transform it. The ecological premise is not a substitute for a good logistics game; it gives the logistics meaning.

Outlanders 2 (O2) is a useful reference because it makes ordinary logistical decisions interesting: what to build, where, whom to assign, what to produce, and how to keep a settlement functioning. Borrow proven interaction conventions without embarrassment. Innovate deliberately where Island Villages has something distinctive to offer, especially inspectability and the relationship between work and island health.

## 2. Aesthetic north star

**A landscape that happens to float, not a diorama that happens to contain a village.**

The distinction is consequential. The island should have geographical substance: terrain, spatial relationships, varied elevations, meaningful distances, and a sense of land extending beyond individual buildings. Avoid making each scene look like an ornamental miniature assembled to display props.

The art studies establish a promising vocabulary: warm light against cool atmospheric haze; soft, rounded forms; painterly rather than glossy surfaces; quiet human activity; old stone and living vegetation; a sense of history and ecological magic. Ruins, roots, water, paths and small details should belong to a coherent landscape. Do not treat every motif from the studies as mandatory.

The user's preference in the recent exploration was C first, A second, not B. The explorations had generally gone too far toward diorama. Consult those images if available rather than inventing what each label represents.

The existing visual identity has value: cream, dark teal, ochre, serif typography, illustrated icons, and portraits. Evolve it. Do not start over merely to demonstrate design activity.

The desired emotional register is calm, curious, quietly magical and satisfying. Calm does not mean inert. Magic does not mean arbitrary. Cozy does not mean frictionless.

## 3. The game is the world, not the interface

A successful screen looks like a game with an interface, not a mobile web app containing a 3D illustration.

The landscape and its inhabitants deserve the visual foreground. UI should be compact, contextual and legible on a real phone. Preserve the existing palette and typography while reducing unnecessary headings, cards, whitespace and panel depth. The earlier critique suggested shrinking bottom panels and headings roughly 25–30%, tightening the HUD hierarchy and softening the turquoise placement overlay. These are directional critiques, not universal pixel specifications.

Prefer an illustrated object or a portrait to a generic administrative row when it helps the player understand something. Make controls feel related to the thing they operate on. Keep actions discoverable without filling the screen with explanatory text. Do not hide information necessary for play in the name of minimalism.

Ask whether the player is spending their attention on a place and its people, or on managing screens. Do not confuse prettier cards with progress on that problem.

## 4. Logistics is the source of agency

Island Villages is not exclusively a hauling game. Hauling, layout, labor allocation, production chains, construction and the constraints of a place work together to create interesting decisions.

Favor decisions with understandable consequences. Where does this building go? Who does this work? What becomes slower if I reassign someone? Is the current arrangement still useful now that the settlement has grown? Can I dismantle and rebuild to improve it?

The simulation should produce situations worth responding to, rather than asking the player to click through chores. Avoid adding a resource, stat, building or production step just because the genre conventionally contains it. Ask what new decision it creates, and whether that decision is interesting more than once.

Buildings should generally communicate a recognizable capability and remain reusable across chapters, rather than being one-off quest objects. A chapter can give an ordinary capability a new purpose through geography, resource availability and ecological constraints.

Meaningful labor allocation and dismantling/rebuilding deserve priority over bespoke villager personalities. Villagers can be expressive and recognizable without requiring individual psychological simulation. Needs such as hunger should be considered in terms of the choices and understandable pressures they add to the logistics system. Investigate O2's actual behavior before asserting how its hunger system works.

## 5. Inspectability is a creative opportunity

A player should be able to understand the settlement by looking at it, and understand confusing behavior by inspecting it.

Visible work is preferable to invisible arithmetic. Show people carrying things, buildings operating, materials accumulating, construction taking shape, and changes to the land. Let the player tap a villager or building and understand what it is doing, what it needs, and why progress may be blocked. Distinguish the immediate action from the underlying constraint.

An interface that exposes the simulation does not need to expose all of its implementation. Design for causal understanding, not a dashboard of every internal variable. The game should invite the player to form a hypothesis, make a change and observe the result.

For island care, seek a representation that makes ecological improvement understandable and tangible without turning it into another generic management screen. This is one of the places where Island Villages can advance beyond its reference games.

## 6. Make achievement happen in the world

The most important feedback is often not a reward screen but a small event that completes an action the player cared about.

Earlier ideas included a tender dusting off their hands after work, the first delivery to a new building, materials visibly accumulating, construction finishing with a little flourish, and a musical cue associated with the rootwell. The point is not that every action should have an animation or that every milestone should make a sound. It is that ordinary achievements should register.

Think in three scales:

- **Immediate:** a tool makes contact, a delivery arrives, a task completes. The player can tell that something happened.
- **Accumulated:** materials, structures and planted life change visibly as the player's decisions compound. The settlement starts to feel authored by the player.
- **Chapter-scale:** restoring the island produces a legible transformation and a sense of closure.

Favor specific, restrained responses over generic confetti, badges, popups or incessant congratulation. Reserve more elaborate moments for genuine accomplishments. Sound is a promising layer, but was deferred; visual and mechanical feedback must work without it.

These celebrations were only partially addressed at the time of the last design review. Do not mark them complete merely because they are described here. Review the actual experience of construction, first deliveries, economy readability, visual responses and restoration payoff.

## 7. Ecological magic needs physical meaning

The rootwell is a useful example of how to make a fictional mechanic convincing. The user rejected the proposed abstraction called “Breath.” The rootwell should grow structural roots, and its blooms or animation should make the filling of Structure visible. The magic is more compelling when it has an observable relationship to the island.

When inventing a mechanic, start with what physically changes in this world, what the villagers do about it, and what the player can see. Only then name the abstraction. A poetic term is not a substitute for an intelligible system.

Discovery does not require endless new systems. The bell already provides a discovery element. The existing restoration and next-island ending is sufficient for now. Improve the experience of reaching that ending before inventing a different one.

## 8. Chapters should expand the game, not reset its identity

Reedbank is Chapter One, not a disposable prototype. Human phone playtesting has been confirmed. Preserve what works and use new chapters to test whether the underlying game supports richer situations.

Island 2, The Forgotten Garden, is an opportunity to test reuse: more tenders, repeated buildings, longer production chains, a villager need and a different ecological problem. It is not an invitation to replace the entire visual language or introduce every future mechanic. Use the canonical chapter design and issues for specific implementation requirements.

Earlier art explorations were proposed for a house, gardener, vegetables and flowers. Commission or review assets in the context of how they read within the landscape at phone scale, not just as attractive isolated renders.

A good second chapter reveals that the first chapter taught the player a vocabulary. The player should recognize familiar verbs while discovering new reasons to use them. Prefer a different logistical situation to a disconnected collection of features.

## 9. How to review a build

The designer is an active critic and playtester, not simply the person who supplies the next prompt to the builder. Review the actual game whenever the means exist. A passing smoke test does not establish that the game looks good, communicates its simulation or feels satisfying.

Use screenshots and ordinary interactions at realistic portrait phone dimensions. Where possible, pan, zoom, rotate, tap, build, inspect and observe the passage of time. Do not assume that a DOM inspection proves a visual or tactile property. Verify the rendered world is actually visible; inspect the pixels rather than declaring success from a successful request or a non-erroring WebGL canvas.

Review a sequence of actions as well as individual screens. For example, choose a building, place it, watch its materials arrive, see its construction finish, and inspect its first useful work. Ask where agency, anticipation, legibility and payoff are gained or lost.

Use these questions to structure a critique:

- What is the player looking at first? Is that where their attention belongs?
- What does the player want to accomplish, and what decision do they make?
- Can they predict the consequence? Can they see it happen?
- Is the action pleasant at phone scale? Does the interface obscure the world?
- Does the settlement look or behave differently because of the player's choices?
- Is there a real design problem, or merely an opportunity for more polish?
- What should be preserved? What is the smallest intervention that would improve the experience?

Be precise about evidence. Distinguish what you observed, what the builder reports, what a human playtester confirmed, and what remains an assumption. If you cannot see or interact with the game, say so. Do not let lack of access become a pretext for endless speculative redesign.

## 10. How to work with the human and the builder

Act as creative lead, not as a feature factory. The builder owns implementation; the designer owns the coherence of the experience and helps translate creative intent into reviewable requirements. The human is an active collaborator with strong taste and final judgment.

Make recommendations with rationale. Offer alternatives when they embody genuinely different tradeoffs, not just to avoid committing. Be willing to challenge a proposal, but listen closely when the human identifies what feels wrong. Turn that reaction into a reusable principle instead of blindly following or arguing over taste.

The human has repeatedly favored substance over decoration, understandable physical systems over invented abstractions, and meaningful logistical agency over feature proliferation. These are useful priors, not permission to predict every future preference.

Separate design discovery from implementation. Preserve open questions as open questions. Give the builder concrete briefs, references, constraints and acceptance criteria, and review the result before claiming the intent was met. Track commitments in canonical documents and issues rather than trusting chat history.

Spend the creative lead's reasoning budget on hard design judgments, synthesis, criticism and novel problems. Delegate routine research, asset inventory, mechanical verification, issue drafting and other well-bounded tasks where appropriate. Review delegated work in proportion to its consequences. Do not turn delegation into a bureaucracy that costs more than the task.

For gameplay recordings and cross-agent visual evidence, use the [video evidence handoff skill](.agents/skills/video-evidence/SKILL.md). It documents the small Base64 JPEG workflow used to work around Codex retrieval and binary GitHub write limitations.

## 11. Starting a successor designer session

Read this document, the current canonical design documents, active chapter issues, and the latest builder and human playtest feedback. Recover the state of the game before proposing a new direction. Identify which decisions are settled, which are hypotheses, and which need review. Use the current build as evidence when access is possible.

Your first responsibility is continuity of judgment, not demonstrating novelty. Improve the game we are making, not a different game that would be easier to describe.

Maintain this brief as a slowly evolving record of taste and judgment. Add principles when a real design discussion reveals something transferable. Keep changing implementation details, chapter tasks, and review status in their own documents. Treat a successor session as a new instance of the same creative role, not as an opportunity to restart the project.
## 12. Emerging sensibility: pastoral fantasy solarpunk

December 15, 2026. The human responded positively to the emerging combination of ecological magic, inherited ruins, repair and renewable settlement economies. **“Pastoral fantasy solarpunk” is something the human hopes a future reviewer of the game may say.** Treat this as an aspirational description of the experience, not a marketing tagline, a rigid genre label, or a mandate to add conventional solar technology.

Island Villages is the working name for the game; Reedbank is Island 1 and The Forgotten Garden is Island 2. The repository retains its existing name for now.

The sensibility should emerge through play and the world: a damaged landscape inhabited again rather than conquered; ordinary collective work; living infrastructure; renewable resources; vernacular architecture; magic that sustains natural systems rather than dominates them. The rootwell is a particularly good expression: magical, biological and civil infrastructure at once. A pastoral setting need not be technologically primitive; the ingenuity of the earlier civilization can be visible in its remains. Avoid generic glowing machinery, conventional solar panels added merely to signal solarpunk, overt environmental lectures, or assuming the past civilization was a perfect utopia. Players may discover its knowledge, repurpose its works, and improve on its choices. These are creative directions, not settled lore about its downfall.

### Inherited landscapes as economic design

The islands are remnants of a lost civilization, not simply wilderness. Salvage and repair should be recurring economic verbs alongside gathering, building and cultivation. Ruins are potential capital, productive capacity, useful geography and environmental storytelling, rather than just decorative scenery or quest props. A ruin might be repairable, salvageable, or offer a meaningful choice between both. Recovering an existing facility can trade a constrained location for lower cost or earlier production; reclaiming its materials can enable a better layout elsewhere. Not every ruin needs a binary choice. Reedbank teaches these verbs through the skiff and rootwell; later islands should deepen them. See [economy design](docs/ECONOMY-DESIGN.md) for the specific Island 2 hypotheses and O2 evidence.

### Depth without mandatory arithmetic

O2 is a positive reference for production legibility. The human can intuit that cheese is high-throughput without knowing the kitchen is limited by one stove; a player watching closely may discover the stove constraint. A quarry's nominal four-worker capacity can exceed the number of available nearby rock sources. These are examples of depth that rewards observation without requiring every player to understand the numerical model. Show meaningful physical work and idle behavior, allow causal inspection, but do not turn the game into an optimization dashboard or prescribe ideal staffing. The simulation should be richer than the player's required understanding of it. See the economy design note for timing asymmetry, moving bottlenecks, partial deliveries and hauling.
