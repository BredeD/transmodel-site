# National Access Node IDs

A national access node ID is the key that lets data about a stop place, quay or parking area travel between systems — timetables, journey planners, apps, ticketing — and arrive referring to the same physical location. Without agreed IDs, operators and authorities end up mapping between their own versions of the same place, and cross-border information exchange falls apart at every border.

Member states publishing public transport data under the MMTIS Regulation each need a national ID structure. NAPCORE's analysis across European countries ([Deliverable 2.4.2](#source)) groups current approaches into three structures and sets out which to adopt and why. This page summarises that analysis in enough depth for both the decision-makers signing off on a national ID strategy and the teams building it.

## The three structures

NAPCORE's technical analysis groups current national approaches into three structures. Each tab below describes one — what it is, how it is used in practice, and why it does or does not hold up as a basis for EU-wide interoperability. Structure A is the pattern NAPCORE recommends for new work; the others are included to explain the trade-offs in full.

<div class="structure-choice" markdown>

=== "Structure A — meaningless, stable IDs"

    Structure A gives each access node an opaque numeric identifier with no embedded meaning. Context — country, registry, object type — sits in the prefix; everything else about the access node (region, mode, operator, accessibility, parent-child relationships) is held as attributes.

    A Structure A identifier typically takes this shape:

    ```
    [Country]:[Codespace]:[Transmodel Concept]:[Number]
    ```

    The country code identifies the member state; the codespace identifies the registry assigning the ID; the Transmodel concept is the object type (`StopPlace`, `Quay`, `Parking`) in the NeTEx profile; the number is opaque and persistent. A concrete instance of this pattern is `NO:NSR:StopPlace:12345`.

    Structure A is the pattern NAPCORE recommends for new work. The ID is stable over time — it does not break when administrative regions are reorganised, places renamed, or mode classifications changed. Because meaning lives in attributes, the structure accommodates all transport modes without reworking the ID itself, and it maps naturally onto Transmodel/NeTEx concepts. The trade-off is that the structure needs a central registry to issue and maintain IDs, and the identifier is not human-readable — you cannot tell anything about the stop from the ID alone.

=== "Structure B — IDs with embedded context"

    Structure B encodes meaningful information directly into the identifier. What is encoded varies between implementations: some national systems embed a geographic reference (a region code, an administrative area, a NUTS code); others embed the transport mode (a numeric range dedicated to rail, say, or a prefix that identifies a specific transport category). In practice, Structure B identifiers are built from a small number of components that together describe both *where* the access node is and *what kind of* access node it is.

    Structure B works in settings where decentralised assignment benefits from readable context, where regional or mode-based governance is already well established, and where there is an operational need for human-legible identifiers that justifies the embedded semantics. NAPCORE recognises it as a viable foundation for EU-wide interoperability provided the ID properties described below are respected.

    The risk Structure B carries is tied to exactly what makes it attractive: because meaning is baked into the identifier, the ID becomes vulnerable to changes in the underlying scheme. A regional reorganisation, a mode reclassification, or a change in administrative coding can force IDs to be reissued or drift into inconsistency. Cross-border harmonisation is also harder: the semantics one country embeds do not map cleanly onto another's.

=== "Structure C — non-harmonised IDs"

    Structure C covers systems where IDs are assigned by individual operators without a national registry and without enforced governance. Identifiers typically begin from 1 within each operator or each route, which means the same identifier commonly refers to different physical stops across different operators.

    Operationally, Structure C IDs function — passengers get information, operators run services — but the identifiers only make sense inside each operator's own data. Nothing holds up at national or European level: duplicate identifiers proliferate, mobility hubs cannot be represented consistently, and any data exchange that crosses operator boundaries depends on mapping tables that have to be maintained by hand. Integrating new modes — shared mobility, demand-responsive transport, aviation — under the same regime is effectively impossible.

    NAPCORE's conclusion is clear: Structure C is not retained as a basis for EU-wide IDs. Countries currently relying on it should plan a migration to Structure A or B and establish the national registry needed to sustain it.

</div>

## What NAPCORE recommends — and why

Across the technical analysis, NAPCORE converges on a single preference: Structure A is the first choice, Structure B remains a valid alternative where context justifies it, and Structure C should not be carried forward. The reasoning is straightforward. Structure A is the pattern most forgiving of change — administrative reforms, mode reclassifications and operator reshuffles happen often enough that an identifier scheme tied to them will eventually break under its own weight. Structure B can be a sound choice where a national system is already mature, decentralised and well-governed, but the embedded semantics are a long-term liability that a new registry does not have to inherit.

The recommendation translates into concrete paths depending on where a country stands today. A country building a new national registry should adopt Structure A directly; the attribute-based approach is the one that carries interoperability furthest. A country already running Structure A or B should keep it — the cost of migrating between viable structures outweighs the benefit — and instead verify that the ID properties and attribute coverage described below are in place. A country on Structure C has the most work ahead: establishing a national registry and migrating identifiers, with Structure A the preferred target for centralised systems and Structure B appropriate where decentralised assignment is already a given.

Two sector-specific notes apply on top of this. For rail services governed by SERA, ERA-defined identifiers take precedence, with Structure A or B used for the access nodes that feed into each station or multimodal hub. For aviation, the IATA airport code is carried as an attribute — not as part of the access node ID itself — and the access nodes that make up the airport hub are identified using Structure A or B in the normal way.

## Building it in practice

Beyond the choice of structure, three things determine whether a national ID system actually works as intended: the properties the IDs themselves need to have, how multimodal hubs and their internal relationships are modelled, and how the registry is governed.

The **properties of the ID itself** are the same regardless of whether the underlying structure is A or B. Every access node ID must be unique at national level, persistent for the lifetime of the access node, and never reused once retired. It must be published through the national registry rather than held privately by any single operator, and it must carry an object type from the Transmodel family — `StopPlace`, `Quay`, `Parking`, and so on — so that systems consuming the ID can interpret it consistently. If any one of these properties is missing, cross-system use of the ID will fail sooner or later.

**Multimodal hubs and the parent-child relationships inside them** are the next area where design choices matter. A stop place can contain several quays; a mobility hub can group together several stop places alongside parking and shared mobility access. NAPCORE's recommendation is to express these parent-child relationships as attributes — a quay's `StopPlaceRef` pointing to its parent, for example — rather than embedding them inside the identifier. The practical consequence is that reorganising a hub or renaming one of its constituent parts does not cascade into reissued identifiers downstream. Some national systems do embed the hierarchy in the ID itself, with each segment reflecting one level of the chain; this works locally but is harder to standardise across borders, which is why the recommendation goes the other way.

**Governance** is where the mature national models converge on a common pattern, even when the specifics differ. A central registry publishes authoritative IDs and guarantees their uniqueness. Regional authorities or transport operators own the content for their area — they add new stops, retire old ones, maintain the attributes — and the arrangement is anchored in national legislation and documented in national handbooks maintained alongside the registry. What varies between countries is the mechanics: whether IDs are assigned centrally and distributed, or assigned locally and registered centrally; whether the registry is run directly by a ministry, by the national access point operator, or by a public transport authority. What does not vary is the principle: one authoritative source of identifiers, clear ownership for content, and a legal and procedural framework that holds the arrangement together.

Several national profiles and registries document the attribute set that typically surrounds an access node ID — modes served, address and coordinates, accessibility details, parent-child relationships and so on. Teams designing a new registry should treat these as reference material rather than reinvent the catalogue from scratch; the Nordic NeTEx profile's stops section, the Netherlands NeTEx profile's stop accessibility structure, VDV Schrift 432, the Austrian NeTEx profile's Stop Places section, the Swedish Stop Registry, Swiss SLOID, and the Belgian NeTEx Stop Places application profile between them cover almost everything a new scheme will need to consider.

## Source {#source}

This page summarises **NAPCORE Deliverable 2.4.2 — Access Node Identifiers** (Task 2.4). The full report contains detailed country-by-country analysis, pros/cons tables, and additional governance case studies. For the latest published version, contact NAPCORE.
