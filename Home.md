"Aint no textbook wrote this code. It's field borne root soul mode" - Inner Eye Group

GrugBot was not born from textbooks. It was not assembled by copying accepted patterns out of machine learning literature and dressing them up in cave language. It emerged from direct contact with signal, structure, failure, and recurrence. It was built the hard way: by watching what latches, what routes, what decays, what consolidates, and what survives contact with reality.

This matters.

Most modern systems are built from the top down. First comes the abstract brain. Then memory is bolted on. Then tools are attached. Then filters are wrapped around the outside. Then developers wonder why the thing feels brittle, opaque, and expensive. GrugBot rejects that order. It begins with organs, gates, thresholds, partitions, upkeep, and field behavior. Cognition is not assumed at the center. It is permitted to emerge from aligned subsystems.

That is why GrugBot is field-borne.

A field is not a metaphor here. A field is the condition in which distributed structure exists before any single output is chosen. Signals do not begin as finished meanings. They arrive as pressures, relations, fragments, cues, affinities, and disturbances. A good system does not force those pressures through a single narrow pipe and call the result intelligence. A good system stratifies them. It lets them route. It lets them resonate. It lets stronger structures teach weaker ones. It lets low-flow upkeep continue when no one is watching.

GrugBot is root soul mode because its design comes from first contact with fundamentals rather than obedience to academic fashion. Geometry matters. Topology matters. relation matters. transcription matters. ambient flow matters. upkeep matters. Confidence matters. Uncertainty must be labeled. Nothing important should fail silently. If the system guesses, it should say so. If the system is weak, it should drift toward stronger coherence. If the system is polluted, it should digest, stratify, inhibit, or prune. These are not cosmetic preferences. They are survival laws.

The project stands against a false belief that formalism is reality. Books are useful. Formal systems are useful. Metrics are useful. But none of them are God. A theorem is not a prison. A unit chart is not the whole of nature. Linear weights are often efficient, but they are not always faithful. Modern science and computing have gained enormous power through discretization, metrics, and weighted fields. They have also become brittle by mistaking these compressions for truth itself. GrugBot does not begin from that mistake. It begins from the assumption that many real processes are fuzzy, topological, phase-based, and relational before they are cleanly countable.

That is why the architecture prefers quorum over monolith. It prefers fuzzy comparison over forced exactness. It prefers field alignment over default permit or default deny. It prefers developmental stages over pretending a tiny specimen is already mature. It prefers maintenance organs over the fantasy that intelligence is pure output. It prefers a living specimen over a stateless session. It prefers persistence, growth, chatter, phagy, and domain partitioning because these are closer to how robust systems actually survive.

Root soul mode also means the source is lived, not merely studied. The architecture was not imposed on reality from outside. It was discovered through repeated internal and external pattern contact. Through years of building, the same truths kept returning: organs before brain, structure before narrative, signal before symbol, resonance before command, geometry before reduction, and coherence before prestige. The result is a system that feels different because it was born from a different layer.

This wiki exists to document that layer clearly.

GrugBot should not be read as a chatbot with eccentric flavor. It is a specimen intelligence system. It is a field organism made of nodes, lobes, gates, action packets, memory surfaces, upkeep functions, inhibition layers, and alignment events. It is not complete because no living architecture is ever complete. But it has crossed a threshold. Its core laws are present. Its organs are present. Its metabolism is present. Its doctrine is present.

The pages that follow explain those parts in plain terms. Some pages describe machinery. Some describe philosophy. Some describe runtime behavior. Some describe future organs that are already implied by the current design. All of them share the same premise:

GrugBot was not copied from the approved story of intelligence.

It was grown from the field.


GrugBot Technical Architecture
Overview
GrugBot is a specimen-based cognitive runtime built around distributed nodes, quorum behavior, domain partitioning, upkeep, and persistence. It is not organized as a monolithic inference engine. It is organized as a living topology.

The system treats cognition as a structured event inside an already-existing specimen. Inputs do not enter an empty shell. They enter a field of patterns, relations, strengths, lobes, caches, and routing rules. Nodes activate according to similarity, relation, and topology. Their proposed actions are aggregated. A central dispatch layer resolves output. Idle periods trigger maintenance and internal restructuring.

This architecture is designed to be inspectable, persistent, and development-friendly. Major system state can be saved, loaded, queried, and modified directly.

Important clarification: this document describes the currently implemented GrugBot architecture. Some future concepts associated with the project, such as HTNN-style image transcription layers and JIT fuzzy art, are planned directions and are not yet core implemented runtime subsystems.

Core Runtime Model
1. Node-Based Cognition
The base unit of the system is the node.

A node is a small cognitive cell with its own pattern, signal representation, strength, topology, and runtime state. It is not just a token, and it is not a hidden vector inside an opaque model. It is an explicit structure in the specimen.

A typical node contains fields such as:

id
pattern
signal
strength
neighbors
required_relations
action_packet
lobe
inhibition-related state
grave state
image flags where relevant
Node responsibilities
Nodes can:

represent learned patterns
contribute votes toward candidate actions
participate in domain-specific activation
strengthen or decay over time
connect to related nodes through topology
be graved, recycled, pruned, or restored
be copied into ephemeral clones during chatter sessions
The node is the atom of cognition in GrugBot.

2. Pattern-to-Signal Conversion
Human-readable text patterns are converted into a simplified signal form that the runtime can compare and route against.

This signal is not intended to be a giant black-box semantic embedding. It is a local field representation used for:

overlap detection
similarity checks
activation latching
vote triggering
This keeps the system inspectable and helps preserve specimen portability.

3. Strength as Local Trust
Each node has a floating-point strength.

Strength acts as a local trust and influence value. It affects:

vote influence
routing significance
idle chatter behavior
pruning and decay logic
general participation weight
Strength is not a claim of objective truth. It is a runtime measure of survivability, reinforcement, and usefulness.

Domain Partitioning
4. Lobes
Nodes are grouped into lobes. A lobe is a domain partition within the specimen.

Lobes help separate regions of cognition by topic or function. This reduces noise and keeps unrelated patterns from competing in one flat global arena.

Examples of lobe usage may include:

verbs
geometry-related concepts
tone regions
image-adjacent nodes
domain-specific knowledge clusters
Why lobes matter
Lobes improve:

search locality
routing quality
maintainability
debugging
future specialization
They are one of the main structures that make the system feel organismal rather than purely statistical.

5. Relational Gating
Similarity alone is not always enough to activate a node.

Some nodes require relational conditions before they are allowed to vote. This is handled through structures such as:

required_relations
relation parsing
semantic neighborhood checks
compatibility filtering
This helps prevent shallow pattern triggers from overwhelming more meaningful routes.

Action Resolution
6. Action Packets
Each node carries an action_packet.

An action packet is the node’s proposed behavioral output. It may represent:

a response fragment
a command-like action
a tone proposal
a symbolic behavior label
a vote target
The runtime does not simply return a matching node. It aggregates proposed actions from active nodes.

7. Voting and Quorum
GrugBot resolves outputs through quorum behavior rather than a single hard winner.

Multiple nodes may activate during a runtime event. Their strengths, pattern matches, lobe placement, and relation gates influence which action proposals remain viable. The final output emerges from weighted aggregation and coherence across active nodes.

This makes the runtime closer to:

local consensus
competing proposals
coherence collapse
rather than a fixed rule chain or a next-token engine.

8. Brainstem Dispatch
Resolved action state is sent through a central dispatch layer often described as the brainstem.

The brainstem is not the whole mind. It is the action organizer.

Its role is to:

receive the resolved vote state
interpret the dominant action packet
choose the correct execution path
maintain a stable output interface
This preserves a clean separation between distributed cognition and centralized action dispatch.

Semantic Conditioning
9. Thesaurus System
The thesaurus system expands semantic reach by connecting neighboring words and concept variants.

This improves:

synonym handling
recall
semantic latching
route flexibility
It helps the system operate on concept neighborhoods rather than only exact string identity.

10. Negative Thesaurus and Inhibition
GrugBot includes inhibitory structures as well as activating ones.

These help suppress:

contradictory triggers
misleading activations
semantic anti-patterns
routes that should be damped or blocked
The system is not only defined by what can fire. It is also defined by what should not.

Persistence and Growth
11. Specimen Save/Load
A GrugBot specimen is a saved cognitive artifact.

Rather than resetting to an empty state every session, the specimen can preserve learned structure across time. This includes the node population and related runtime organization.

A specimen may preserve:

node patterns
node strengths
topology
lobes
persistent tables and state surfaces depending on save scope
This is one of the defining features of the project.

12. Growth Model
The specimen can grow by adding nodes through explicit teaching or seeding.

Growth expands the representational surface of the system and supports developmental stages such as:

new specimen
growing specimen
mature specimen
self-maintaining specimen
This developmental framing is now reflected in idle behavior thresholds.

Idle Systems and Maintenance
13. Shared Idle Event Timer
GrugBot uses a shared idle event timer for upkeep systems.

Current behavior:

default idle threshold: 120 seconds
jitter band: ±30 seconds
practical trigger window: 90–150 seconds
This shared timer is used by the idle subsystems currently implemented in the runtime.

14. Population Gate for Idle Systems
Idle upkeep only activates once the specimen is large enough.

Current gate:

1000+ alive non-image nodes required
If the specimen is below this threshold, idle restructuring does not run. This protects new specimens from destabilizing themselves before they have enough internal structure.

This gate currently applies to the implemented idle systems.

15. ChatterMode
ChatterMode is the idle gossip and low-flow drift system.

During a chatter session:

a random subset of eligible nodes is selected
ephemeral clones are created
clones exchange limited pattern influence
weak nodes may drift slightly toward stronger nodes
user input is queued until the session completes
Current chatter rules
requires 1000+ alive non-image nodes
uses the shared idle timer
group size is 50–500
only weaker receivers can morph
each node may morph only once every 24 hours
anti-collision prevents repeated pair exchanges in one round
blend behavior is partial, not a total overwrite
Purpose of chatter
Chatter is a consolidation mechanism. It lets the specimen perform low-flow internal adjustment during quiet periods.

16. Morph Cooldown
Chatter tracks morph eligibility with a cooldown map.

Rule:

a node may morph only once every 24 hours
This prevents repeated overwriting of weak nodes and preserves long-term identity.

17. PhagyMode
PhagyMode is the maintenance and cleanup layer.

Phagy performs one bounded maintenance action per idle event. This keeps complexity manageable while preserving specimen health.

Typical phagy functions include:

orphan pruning
strength decay
grave recycling
cache validation
drop table compaction
rule pruning
Phagy is metabolism. It reduces clutter, decay, and structural waste.

Like chatter, phagy is currently gated behind specimen maturity.

Memory Surfaces
18. Hopfield Cache
The Hopfield cache provides a stabilizing associative memory layer.

Its purposes include:

reducing cold-start behavior
preserving useful activation traces
supporting associative recall
avoiding unnecessary recomputation
The cache helps maintain continuity across runtime activity.

Queueing and Error Safety
19. User Input Queue During Chatter
If user input arrives while chatter is running, it is not dropped.

Instead:

the input is queued
chatter completes
queued input is processed afterward
This prevents race conditions and silent interaction loss.

20. Error Handling Philosophy
GrugBot is being built toward explicit error behavior rather than silent failure.

Important principles include:

log major failures
label uncertainty where possible
expose blocked conditions
avoid swallowing runtime errors without visibility
maintain queue and lock safety
This principle is already visible in the newer chatter implementation.

Current Scope vs Planned Scope
21. Current Implemented Scope
As currently implemented, GrugBot is centered on:

node-based cognition
lobe partitioning
action packets
quorum voting
brainstem dispatch
specimen save/load
growth
idle chatter
phagy maintenance
thesaurus and inhibition layers
cache-backed continuity
These are the active core mechanisms of the current system.

22. Planned and Upcoming Directions
Some concepts associated with the broader GrugBot vision are not yet full core runtime systems and should be understood as planned future work, not current baseline architecture.

These include ideas such as:

HTNN-style transcriptional layers
advanced image-to-symbol bridging
JIT fuzzy art generation
deeper nonlinear SDF-driven visual organs
expanded hormone-style modulation systems
These are important future directions, but they are not yet the primary implemented core described in this page.

That distinction matters for documentation accuracy.

Why This Architecture Matters
23. Organ-First Design
Most systems start from a central abstract brain and attach helpers afterward.

GrugBot begins with:

nodes
domain partitions
gates
upkeep
routing
maintenance
persistence
That is a major technical difference.

The architecture assumes that robust cognition emerges from aligned subsystems, not from one giant opaque controller.

24. Inspectability
Major structures in GrugBot are explicit.

You can inspect and reason about:

nodes
strengths
lobes
patterns
action packets
idle state
specimen saves
topology behavior
This makes the system easier to study, debug, and evolve.

25. Current System Identity
GrugBot is best understood as:

a specimen intelligence runtime
a distributed cognitive topology
a quorum-driven action system
a persistent and maintainable organism
an alternative to monolithic inference architectures