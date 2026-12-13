# KITScene-LongTail-Counterfactual
A research framework for evaluating reasoning–action consistency in autonomous driving through semantic counterfactual interventions in long-tail scenarios.


# KITScene-LongTail-Counterfactual

### Evaluating Reasoning–Action Consistency in Autonomous Driving through Semantic Counterfactual Interventions

![Status](https://img.shields.io/badge/Status-Active_Research-blue)
![Version](https://img.shields.io/badge/Version-v0.1-orange)
![Domain](https://img.shields.io/badge/Domain-Autonomous_Driving-green)
![Dataset](https://img.shields.io/badge/Dataset-KITScenes-lightgrey)

## 1. Project Overview

Recent advances in Vision-Language Models (VLMs) and 
Vision-Language-Action (VLA) models have introduced new 
possibilities for reasoning-driven autonomous driving. 
However, accurate trajectory predictions and plausible 
natural-language explanations do not necessarily demonstrate 
that a model understands the driving relevance of individual 
scene elements.

This project investigates whether autonomous driving models 
respond appropriately and consistently to controlled semantic 
counterfactual interventions, with a particular focus on 
long-tail driving scenarios.

Using KITScenes as the underlying data source, the project 
aims to develop a reproducible evaluation framework that 
connects:

- Object-centric and temporal scene understanding
- Driving-relevant object identification
- Controlled semantic counterfactual interventions
- Reasoning response evaluation
- Action and trajectory response evaluation
- Reasoning–action consistency analysis

Rather than developing a new autonomous driving model, 
this research focuses on establishing a diagnostic evaluation 
framework for examining the behavioural reliability of 
existing models beyond conventional prediction accuracy.

> **Core Research Question**
>
> When a driving-relevant element of a scene is deliberately 
> modified, does an autonomous driving model exhibit 
> semantically appropriate, behaviourally meaningful, and 
> mutually consistent changes in its reasoning and actions?

## Research Status

This repository documents an ongoing independent research 
project.

The current development stage focuses on constructing an 
object-centric scene understanding pipeline, including 
object detection, temporal association, candidate filtering, 
and video object segmentation.

The counterfactual generation and model evaluation components 
are under development. No final benchmark results or 
scientific conclusions are claimed at this stage.


## 2. Background & Motivation

### 2.1 Beyond Conventional Driving Performance

Autonomous driving systems are commonly evaluated through
trajectory prediction accuracy, planning performance, safety
metrics, and increasingly, natural-language reasoning quality.

While these metrics provide valuable insights into model
performance, they do not necessarily reveal whether a model
has correctly identified the scene elements that should
influence its driving decisions.

A model may produce an accurate trajectory or a plausible
driving explanation without demonstrating an appropriate
response to changes in the underlying driving context.

This motivates a complementary evaluation perspective:
assessing how models respond when specific, semantically
meaningful elements of a driving scene are deliberately
modified.

### 2.2 The Long-tail Challenge

Real-world driving environments contain a wide range of
infrequent, complex, and atypical situations, including:

- Unusual road obstacles and temporary road configurations
- Unexpected pedestrian and cyclist behaviour
- Atypical vehicle interactions
- Construction-related objects and traffic disruptions
- Ambiguous or partially occluded traffic participants

Such situations may challenge models that rely heavily on
frequently observed patterns rather than context-sensitive
scene understanding.

Aggregate performance metrics may also obscure model
weaknesses in these relatively uncommon but potentially
safety-critical situations.

This project therefore adopts long-tail driving scenarios
as a target domain for investigating the behavioural
reliability of autonomous driving models.

### 2.3 Why Semantic Counterfactual Interventions?

Conventional observational evaluation examines model outputs
under naturally occurring scene conditions.

Counterfactual evaluation introduces controlled modifications
to a scene and examines the resulting changes in model
outputs.

For example, removing a driving-relevant obstacle may be
expected to alter both the model's reasoning and its
proposed driving behaviour, provided that other relevant
scene conditions remain unchanged.

In contrast, modifying a driving-irrelevant object should
ideally produce limited changes in the driving decision.

By comparing original and counterfactual scenes, this
research aims to investigate:

- Sensitivity to driving-relevant scene elements
- Stability under driving-irrelevant modifications
- Semantic appropriateness of reasoning responses
- Behavioural appropriateness of action responses
- Consistency between reasoning and action

The objective is not merely to measure whether a model's
output changes, but to examine whether the change is
appropriate given the semantic meaning of the intervention.

### 2.4 From Scene Understanding to Behavioural Evaluation

Reliable counterfactual evaluation requires more than
arbitrary image manipulation.

Before modifying a driving scene, it is necessary to
identify candidate objects, establish their temporal
identity, assess their driving relevance, and determine
whether they are suitable for controlled intervention.

This motivates an object-centric and temporally grounded
scene understanding pipeline as the foundation of the
proposed evaluation framework.

The pipeline is intended to bridge raw driving observations
and structured counterfactual evaluation, while supporting
systematic candidate selection, intervention quality control,
and reproducible model assessment.


## 3. Research Questions

The central objective of this research is to investigate 
whether autonomous driving models exhibit semantically 
appropriate and behaviourally consistent responses to 
controlled counterfactual changes in driving scenes.

The investigation is structured around five research 
questions.

### RQ1 — Driving Relevance and Selectivity

Can autonomous driving models distinguish driving-relevant 
scene elements from driving-irrelevant elements under 
controlled semantic interventions?

This question investigates whether model responses are 
selective with respect to the functional relevance of 
individual scene objects, rather than merely sensitive 
to visual changes in the input.

### RQ2 — Counterfactual Reasoning Response

Does a model's natural-language reasoning change in a 
semantically appropriate manner when a driving-relevant 
scene element is modified?

The investigation focuses on whether the model:

- Recognises the relevant semantic change
- Updates its interpretation of the driving situation
- Revises its explanation of potential risks
- Avoids unsupported or outdated reasoning
- Preserves reasoning about unchanged scene conditions

### RQ3 — Counterfactual Action Response

Do predicted driving actions or trajectories respond 
appropriately to controlled changes in driving-relevant 
scene elements?

This question examines whether changes in model outputs 
reflect the expected behavioural implications of an 
intervention, considering aspects such as:

- Acceleration and deceleration
- Stopping and yielding
- Longitudinal motion
- Lateral motion
- Obstacle avoidance

The objective is to assess behavioural appropriateness 
rather than output variation alone.

### RQ4 — Reasoning–Action Counterfactual Consistency

Are changes in a model's reasoning consistent with changes 
in its predicted driving actions under the same semantic 
counterfactual intervention?

A model may correctly describe a change in the driving 
environment without producing a corresponding behavioural 
response. Conversely, its predicted actions may change 
without a semantically appropriate explanation.

This question investigates the coherence between reasoning 
and action responses, including potential discrepancies 
between what a model states and what it proposes to do.

### RQ5 — Behavioural Reliability in Long-tail Scenarios

How do counterfactual reasoning responses, action responses, 
and reasoning–action consistency vary across different 
long-tail driving scenarios and model architectures?

This question aims to identify:

- Scenario-dependent behavioural failure modes
- Differences in sensitivity to semantic interventions
- Inconsistencies across reasoning and action outputs
- Cross-model differences in behavioural reliability
- Limitations that may not be apparent from conventional 
  performance metrics

### Research Scope

The proposed framework is intended as a diagnostic evaluation 
method rather than a replacement for conventional autonomous 
driving benchmarks.

The research focuses on observable model responses under 
controlled input interventions. It does not assume that 
natural-language reasoning necessarily represents the 
model's internal decision-making process.

Furthermore, counterfactual response expectations must 
account for the remaining scene context, intervention 
validity, and the possibility of multiple reasonable 
driving behaviours.


## 4. Proposed Research Framework

The proposed framework connects object-centric scene
understanding, semantic candidate selection, controlled
counterfactual construction, and behavioural model
evaluation within a unified research pipeline.

The framework is designed to transform raw driving
observations into structured and validated counterfactual
evaluation units, enabling systematic analysis of model
responses to semantically meaningful scene changes.

### 4.1 Framework Overview

```mermaid
flowchart TD
    A["KITScenes Dataset"] --> B["Module 1: Object-centric Scene Understanding"]
    B --> C["Module 2: Semantic Candidate Selection"]
    C --> D["Module 3: Counterfactual Construction"]

    D --> E1["Original Scene"]
    D --> E2["Relevant Intervention"]
    D --> E3["Control Intervention"]

    E1 --> F["Intervention Quality Control"]
    E2 --> F
    E3 --> F

    F --> G["Module 4: Model Evaluation"]

    G --> H1["Reasoning Response"]
    G --> H2["Action Response"]

    H1 --> I["Reasoning-Action Consistency"]
    H2 --> I

    I --> J["Behavioural Reliability and Failure Mode Analysis"]
```

### 4.2 Module 1 — Object-centric Scene Understanding

**Status: In Progress**

The first module establishes a structured representation
of individual scene objects across driving observations.

Its purpose is to transform raw visual information into
temporally grounded object-level evidence that can support
subsequent semantic assessment and counterfactual
intervention.

The current pipeline includes:

- Dataset inspection and data auditing
- Open-vocabulary object detection using Grounding DINO
- Detection deduplication
- Structured evidence construction
- Cross-frame object association
- Proto-track construction and candidate pruning
- Video object segmentation using SAM2
- Checkpoint-based batch processing and recovery

The pipeline is intended to provide information about
object identity, spatial location, temporal presence,
segmentation masks, and supporting visual evidence.

A preliminary batch of 1,049 pruned candidate proto-tracks
has been prepared for SAM2-based video object segmentation.

These candidates represent intermediate processing units
rather than validated long-tail objects or final
counterfactual evaluation samples.

**Expected output:** Structured, temporally grounded
object-centric scene representations.

### 4.3 Module 2 — Semantic Candidate Selection

**Status: Planned**

Not every detected object is suitable for counterfactual
evaluation.

This module aims to identify objects that are both
semantically meaningful and technically suitable for
controlled intervention.

The proposed assessment considers:

- Driving relevance
- Spatial and temporal context
- Potential influence on ego-vehicle behaviour
- Long-tail characteristics
- Object visibility and segmentation quality
- Intervention feasibility
- Availability of suitable control candidates

Where feasible, driving-relevant candidates will be
paired with driving-irrelevant control candidates to
support comparative evaluation.

Long-tail characteristics and driving relevance will
be treated as distinct assessment dimensions, rather
than assuming that every rare object is behaviourally
important.

**Expected output:** Validated intervention candidates
with structured semantic evidence and selection criteria.

### 4.4 Module 3 — Semantic Counterfactual Construction

**Status: Planned**

This module aims to generate controlled counterfactual
variants of original driving scenes.

The initial experimental design considers three
complementary scene conditions:

- Original scene
- Driving-relevant counterfactual intervention
- Driving-irrelevant control intervention

Potential intervention operations include object removal
and other semantically meaningful modifications, subject
to technical feasibility and experimental validity.

Counterfactual construction should preserve unrelated
scene information as far as possible and minimise
unintended visual or temporal changes.

The proposed quality control process will examine:

- Intervention correctness
- Semantic plausibility
- Temporal consistency
- Preservation of unrelated scene elements
- Visual artefacts introduced by editing
- Validity of the expected behavioural response

The objective is to isolate the semantic effect of an
intervention as far as practicable, rather than merely
generate visually plausible edited scenes.

**Expected output:** Validated original-counterfactual
evaluation units with documented intervention conditions.

### 4.5 Module 4 — Reasoning and Action Evaluation

**Status: Planned**

The final module evaluates autonomous driving models
using original and counterfactual scene conditions.

Model responses will be examined from three complementary
perspectives.

#### Reasoning Response

Whether the model appropriately updates its interpretation
of the driving environment following a semantic intervention.

#### Action Response

Whether predicted driving actions or trajectories change
in a behaviourally appropriate manner.

#### Reasoning-Action Consistency

Whether changes in natural-language reasoning are coherent
with changes in predicted driving behaviour.

Comparisons between relevant and control interventions
are intended to help distinguish semantically selective
responses from general sensitivity to input modifications.

The evaluation will also investigate scenario-dependent
failure modes and, where supported by compatible model
interfaces, differences across model architectures.

**Expected output:** A diagnostic assessment of model
behavioural reliability under controlled semantic
counterfactual interventions.

### 4.6 Framework Design Principles

The proposed framework follows six design principles:

1. **Object-centric representation**  
   Interventions should be associated with identifiable
   scene objects and supporting evidence.

2. **Temporal grounding**  
   Scene understanding and interventions should account
   for object identity and consistency across frames.

3. **Semantic relevance**  
   Candidate selection should consider the functional
   relevance of objects to driving decisions.

4. **Controlled intervention**  
   Counterfactual modifications should minimise unintended
   changes to unrelated scene conditions.

5. **Joint reasoning-action evaluation**  
   Model assessment should consider both semantic reasoning
   and predicted driving behaviour where available.

6. **Reproducibility and traceability**  
   Processing configurations, candidate selection,
   intervention conditions, and evaluation results should
   be systematically documented.

The framework remains under active development.
Individual modules, selection criteria, and evaluation
protocols will be refined through subsequent experiments.


## 5. Dataset & Experimental Setup

### 5.1 Dataset

This research uses KITScenes as the underlying data source
for developing and validating the proposed semantic
counterfactual evaluation framework.

The dataset provides real-world driving observations and
associated contextual information, supporting the
investigation of scene semantics and driving behaviour.

The current development focuses on:

- Visual driving observations
- Temporal relationships between consecutive frames
- Individual scene objects and traffic participants
- Available driving trajectory information
- Available natural-language reasoning annotations

Existing reasoning annotations are treated as references
associated with the original driving observations, rather
than ground-truth reasoning for counterfactual scenes.

Counterfactual response expectations will require separate
assessment based on the modified scene context.

### 5.2 Experimental Units

The framework adopts a hierarchical representation of
driving observations.

| Level | Description |
|---|---|
| Scene | Original driving context |
| Frame | Individual visual observation |
| Detection | Object-level detection within a frame |
| Proto-track | Preliminary cross-frame object association |
| Segmented track | Temporally associated object masks |
| Intervention candidate | Object assessed for semantic relevance and intervention feasibility |
| Evaluation unit | Validated original and counterfactual scene conditions |

This hierarchical representation enables the research
pipeline to progressively transform raw observations
into structured experimental samples.

Importantly, detected objects and candidate proto-tracks
are not automatically considered valid counterfactual
evaluation units.

### 5.3 Preliminary Development Batch

The current development stage uses a preliminary batch
for pipeline implementation, debugging, and technical
validation.

| Processing item | Current status |
|---|---|
| Scene processing groups | 55 |
| Pruned candidate proto-tracks | 1,049 |
| Object detection | Implemented |
| Detection deduplication | Implemented |
| Temporal association | Implemented |
| Candidate pruning | Implemented |
| SAM2 processing pipeline | Implemented |
| Batch video object segmentation | In progress |
| Final intervention candidates | Pending validation |
| Counterfactual evaluation units | Not yet established |

The preliminary batch is intended for pipeline development
rather than final benchmark evaluation.

The 1,049 candidate proto-tracks represent intermediate
processing units. They should not be interpreted as
1,049 unique long-tail scenarios, validated objects,
or completed counterfactual samples.

### 5.4 Model and Tool Selection

The current implementation integrates existing computer
vision and vision-language tools for scene understanding
and structured evidence construction.

| Component | Model / Tool | Purpose |
|---|---|---|
| Object detection | Grounding DINO | Open-vocabulary object localisation |
| Video object segmentation | SAM 2.1 Hiera Small | Pixel-level object segmentation and temporal mask propagation |
| Temporal association | Custom Python pipeline | Cross-frame object association and proto-track construction |
| Candidate filtering | Custom Python pipeline | Deduplication and preliminary candidate pruning |
| Semantic assessment | Vision-language models | Evidence-based object interpretation and semantic assessment |
| Data processing | Python | Structured data processing and intermediate result management |

The above components serve as research infrastructure
for preparing counterfactual evaluation samples.

The autonomous driving models to be evaluated in the
final experimental stage will be selected separately,
considering input compatibility, reasoning capabilities,
action representations, and computational feasibility.

### 5.5 Computational Environment

The current pipeline is being developed and tested
primarily in Google Colab using GPU-accelerated
Python environments.

The implementation is designed to accommodate limited
computational resources through:

- Reduced-precision model inference
- Sequential candidate processing
- Independent segmentation sessions
- Persistent intermediate results
- Candidate-level checkpointing
- Resume-compatible batch execution

The current SAM2 configuration includes:

| Parameter | Configuration |
|---|---|
| Model checkpoint | facebook/sam2.1-hiera-small |
| Inference precision | FP16 |
| Initialisation | Bounding box seed |
| Temporal propagation | Forward and backward |
| Session strategy | Independent candidate sessions |
| Current GPU | NVIDIA Tesla T4 |
| Checkpoint granularity | Candidate level |

This configuration represents the current development
setup rather than a final optimised inference strategy.

### 5.6 Reproducibility and Data Management

To support reproducible research, the pipeline is being
developed with an emphasis on persistent intermediate
outputs, traceable processing stages, and recoverable
execution.

The reproducibility strategy includes:

- Structured intermediate data representations
- Consistent scene and candidate identifiers
- Documented model configurations
- Modular and reusable processing functions
- Persistent checkpoint files
- Resume-compatible batch processing
- Stage-specific validation and sanity checks
- Version-controlled research documentation

Raw dataset files, model weights, large segmentation
outputs, and temporary runtime files are not intended
to be distributed directly through this repository.

The release of dataset-derived materials will be subject
to the applicable dataset licence and usage conditions.

Detailed environment specifications, processing scripts,
and reproduction instructions will be added as the
implementation becomes stable.


## 6. Work 1 — Object-centric Scene Understanding Pipeline

### 6.1 Objective

Work 1 establishes the technical foundation for subsequent
semantic counterfactual evaluation.

Its primary objective is to transform raw driving
observations into structured, temporally grounded,
and intervention-ready object representations.

Rather than directly manipulating raw driving images,
the pipeline progressively identifies, associates,
filters, and segments individual scene objects while
preserving traceable visual evidence.

### 6.2 Pipeline Overview

```mermaid
flowchart TD
    A["Raw KITScenes Observations"] --> B["Data Audit"]
    B --> C["Grounding DINO Detection"]
    C --> D["Detection Deduplication"]
    D --> E["Structured Object Evidence"]
    E --> F["Temporal Association"]
    F --> G["Proto-Track Construction"]
    G --> H["Candidate Pruning"]
    H --> I["1,049 Candidate Proto-Tracks"]
    I --> J["SAM2 Video Object Segmentation"]
    J --> K["Segmentation Quality Assessment"]
    K --> L["Structured Object-Level Evidence"]
    L --> M["Downstream Semantic Assessment"]

    classDef completed fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef ongoing fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef planned fill:#f3f4f6,stroke:#9ca3af,color:#374151

    class A,B,C,D,E,F,G,H,I completed
    class J ongoing
    class K,L,M planned
```

### 6.3 Data Audit and Scene Preparation

The initial development stage focuses on inspecting
the available driving observations and establishing
a consistent data processing structure.

The data audit supports:

- Identification of available scene observations
- Inspection of temporal frame relationships
- Examination of available contextual information
- Organisation of scene and frame identifiers
- Preparation of inputs for object-level processing

This stage provides the data foundation for subsequent
detection, temporal association, and segmentation.

### 6.4 Open-vocabulary Object Detection

Grounding DINO is used to identify candidate objects
within driving observations.

Open-vocabulary detection provides flexibility in
identifying objects beyond a fixed set of conventional
traffic participant categories.

This capability is particularly relevant to long-tail
scenario exploration, where potentially important
objects may not belong to standard driving-related
object classes.

The detection stage provides preliminary information
about object categories, spatial locations, and
detection confidence.

However, detection confidence alone is not considered
evidence of driving relevance or intervention suitability.

### 6.5 Detection Deduplication and Evidence Construction

Open-vocabulary detection may produce overlapping
predictions, repeated object descriptions, and
redundant candidate detections.

A deduplication stage is introduced to reduce such
redundancy and establish a more manageable set of
object candidates.

Structured evidence representations, referred to as
Evidence Cards, are constructed to support subsequent
object-level interpretation and semantic assessment.

The purpose of evidence construction is to provide
traceable visual and contextual information rather
than relying exclusively on unconstrained
vision-language model responses.

### 6.6 Temporal Association and Proto-Track Construction

Frame-level detections provide only local observations
of individual objects.

For counterfactual evaluation involving temporal
driving observations, object identity must also be
established across frames.

The pipeline therefore constructs preliminary
cross-frame object associations, referred to as
proto-tracks.

A proto-track represents a candidate temporal
association of object detections rather than a
fully validated object trajectory.

This intermediate representation provides the
foundation for:

- Cross-frame object identity association
- Temporal object evidence aggregation
- Candidate-level processing
- Segmentation initialisation
- Subsequent intervention preparation

### 6.7 Candidate Pruning

A preliminary pruning stage reduces the number of
candidate proto-tracks requiring computationally
expensive video object segmentation.

The objective is to remove unsuitable or redundant
processing candidates while retaining potentially
useful object-level observations.

The current development batch contains:

| Item | Count |
|---|---:|
| Scene processing groups | 55 |
| Pruned candidate proto-tracks | 1,049 |

These candidates constitute the input batch for
SAM2-based video object segmentation.

Candidate pruning should not be interpreted as
final long-tail classification, driving relevance
validation, or counterfactual eligibility assessment.

### 6.8 SAM2-based Video Object Segmentation

Bounding boxes provide approximate object locations
but include background pixels and potentially
unrelated scene information.

To support more spatially precise counterfactual
interventions, the pipeline integrates SAM 2.1
for video object segmentation.

The current implementation uses bounding box
initialisation followed by temporal mask propagation
in both forward and backward directions.

```mermaid
flowchart LR
    A["Candidate Proto-Track"] --> B["Bounding Box Seed"]
    B --> C["SAM 2.1"]
    C --> D["Backward Propagation"]
    C --> E["Forward Propagation"]
    D --> F["Temporal Object Masks"]
    E --> F
    F --> G["Candidate-Level Output"]
```

The intended output is a temporally associated
sequence of pixel-level object masks.

These masks will support downstream intervention
preparation, object-level quality assessment,
and semantic evidence construction.

The current segmentation configuration is:

| Parameter | Configuration |
|---|---|
| Model | SAM 2.1 Hiera Small |
| Checkpoint | facebook/sam2.1-hiera-small |
| Inference precision | FP16 |
| Initialisation | Bounding box seed |
| Propagation | Bidirectional |
| Processing strategy | Independent candidate sessions |
| Recovery granularity | Candidate level |

### 6.9 Persistent and Resume-compatible Processing

Processing large numbers of video object candidates
requires substantial computational resources,
particularly in resource-constrained environments.

To improve execution reliability, the SAM2 processing
workflow has been encapsulated into a reusable
Python pipeline.

The implementation incorporates:

- Independent candidate processing sessions
- Persistent intermediate outputs
- Candidate-level checkpointing
- Resume-compatible batch execution
- Preliminary sanity checks

The pipeline is designed to reduce unnecessary
recomputation following runtime interruptions
and support incremental experimental development.

This is particularly useful when conducting
GPU-intensive experiments in Google Colab.

### 6.10 Preliminary Implementation Results

As of 13 December 2026, the following implementation
milestones have been reached.

| Component | Status |
|---|---|
| Data auditing | Implemented |
| Open-vocabulary object detection | Implemented |
| Detection deduplication | Implemented |
| Structured evidence construction | Implemented |
| Temporal association | Implemented |
| Proto-track construction | Implemented |
| Candidate pruning | Implemented |
| SAM2 pipeline implementation | Implemented |
| SAM2 preliminary sanity check | Passed |
| SAM2 full-batch execution | Initiated |
| Post-segmentation quality assessment | Pending |
| Final semantic candidate validation | Pending |

The current development batch comprises 1,049
pruned candidate proto-tracks distributed across
55 scene processing groups.

Full-batch SAM2 execution was initiated in
STEP 2G-3B using an NVIDIA T4 GPU.

Final segmentation statistics and quality assessment
results will be documented following batch completion
and output validation.

### 6.11 Planned Post-segmentation Assessment

Successful segmentation execution does not necessarily
indicate that an object mask is sufficiently reliable
for counterfactual intervention.

The subsequent assessment stage is expected to examine:

- Segmentation completion and failure statistics
- Temporal mask coverage
- Object identity preservation
- Mask stability across frames
- Spatial consistency with object evidence
- Potential segmentation drift
- Intervention feasibility

The resulting object representations will support
downstream driving relevance assessment and
semantic counterfactual candidate selection.

### 6.12 Current Limitations

Work 1 remains under active development.

The current results demonstrate progress in
research infrastructure implementation rather
than completed counterfactual model evaluation.

The following limitations remain:

- Proto-track associations require further validation.
- Segmentation quality must be systematically assessed.
- Long-tail characteristics have not yet been formally
  quantified for the candidate population.
- Driving relevance requires separate semantic assessment.
- Counterfactual intervention eligibility has not yet
  been established.
- The current development batch is not a final benchmark.

No conclusions regarding autonomous driving model
behavioural reliability are drawn from the current
pipeline implementation alone.


## 7. Semantic Counterfactual Intervention

### 7.1 Objective

The semantic counterfactual intervention module aims
to investigate how autonomous driving models respond
to controlled changes in individual scene elements.

Unlike arbitrary visual perturbations, semantic
counterfactual interventions are associated with
identifiable objects and their functional relevance
to the driving situation.

The objective is to examine whether model responses
reflect the semantic and behavioural implications
of an intervention, rather than merely the presence
of a visual modification.

### 7.2 Proposed Counterfactual Experimental Design

The initial experimental design adopts three
complementary scene conditions.

| Condition | Description | Purpose |
|---|---|---|
| Original | Unmodified driving scene | Establish baseline model responses |
| Relevant CF | Intervention on a driving-relevant object | Evaluate semantic and behavioural sensitivity |
| Control CF | Intervention on a driving-irrelevant object | Evaluate response stability and control for editing effects |

Where feasible, relevant and control interventions
will be constructed from the same original driving
context.

This paired experimental design is intended to
reduce confounding factors associated with differences
between unrelated driving scenes.

```mermaid
flowchart TD
    A["Original Driving Scene"] --> B["Original Condition"]
    A --> C["Driving-Relevant Intervention"]
    A --> D["Driving-Irrelevant Control"]

    B --> E["Model Inference"]
    C --> E
    D --> E

    E --> F["Reasoning Response Comparison"]
    E --> G["Action Response Comparison"]

    F --> H["Counterfactual Consistency Analysis"]
    G --> H
```

### 7.3 Intervention Candidate Selection

Intervention candidates will be selected from
structured object-level representations generated
by the scene understanding pipeline.

Candidate selection is expected to consider:

- Object identity and semantic category
- Spatial relationship to the ego vehicle
- Temporal presence and visibility
- Potential influence on driving decisions
- Long-tail characteristics
- Segmentation quality
- Technical intervention feasibility

Driving relevance is treated as a context-dependent
property rather than an intrinsic property of an
object category.

For example, a traffic cone located within the
ego vehicle's intended driving path may be highly
relevant, whereas a similar traffic cone located
outside the driving area may have limited relevance.

The same semantic object category may therefore
support different intervention roles depending on
the surrounding driving context.

### 7.4 Intervention Types

The initial implementation will prioritise object
removal as a candidate intervention operation.

Potential extensions include:

- Object insertion
- Object relocation
- Semantic object replacement
- Context-dependent object attribute modification

These extensions will be considered subject to
technical feasibility, temporal consistency, and
experimental validity.

Object removal is prioritised because it provides
a relatively interpretable starting point for
investigating object-level model sensitivity.

However, removing an object does not automatically
produce a valid or physically plausible
counterfactual driving scenario.

### 7.5 Object-centric Intervention Construction

The proposed intervention process builds upon
temporally grounded object masks generated by
the scene understanding pipeline.

```mermaid
flowchart LR
    A["Validated Object Candidate"] --> B["Temporal Object Masks"]
    B --> C["Intervention Region"]
    C --> D["Scene Editing"]
    D --> E["Counterfactual Scene"]
    E --> F["Quality Validation"]
```

The intervention process should aim to:

- Modify the intended object
- Preserve unrelated scene elements
- Maintain spatial coherence
- Maintain temporal consistency
- Minimise unintended visual artefacts
- Preserve relevant contextual information

The specific scene editing and reconstruction
methods will be selected and validated during
subsequent implementation.

### 7.6 Control Intervention Design

A central principle of the proposed framework is
that model sensitivity should be interpreted
relative to suitable control interventions.

A model may respond to a modified image because
of visual artefacts, changes in image composition,
or general input sensitivity rather than the
driving relevance of the modified object.

To reduce these confounding effects, relevant
and control interventions should be matched
where feasible with respect to:

- Intervention operation
- Object size and image coverage
- Temporal duration
- Object visibility
- Editing complexity
- Visual reconstruction quality

Additional sham-editing or reconstruction controls
may be considered to assess the influence of
the editing process itself.

Control interventions are intended to improve
experimental interpretability, but do not
guarantee complete isolation of semantic effects.

### 7.7 Counterfactual Quality Control

Counterfactual scenes must undergo quality
assessment before being included in model
evaluation.

The proposed assessment considers the following
dimensions.

| Dimension | Assessment objective |
|---|---|
| Object identity | Verify that the intended object is modified |
| Spatial quality | Assess mask accuracy and editing boundaries |
| Temporal consistency | Assess coherence across modified frames |
| Context preservation | Verify that unrelated scene elements remain unchanged |
| Visual plausibility | Identify unintended reconstruction artefacts |
| Semantic validity | Assess whether the modified scene remains meaningful |
| Behavioural validity | Assess whether expected model responses can be reasonably specified |

Counterfactual samples that fail essential quality
requirements should be excluded from formal
evaluation or documented separately as failure cases.

### 7.8 Expected Behavioural Responses

Expected counterfactual responses should be
defined according to the complete driving context,
rather than the modified object alone.

For example, removing an obstacle from the
ego vehicle's driving path may reduce the need
for braking or avoidance.

However, other vehicles, pedestrians, road
geometry, traffic regulations, and remaining
hazards may still justify cautious behaviour.

The framework therefore does not assume that
every relevant intervention must produce a
large trajectory change.

Instead, the expected response may involve:

- A change in driving behaviour
- A change in the explanation of driving behaviour
- Preservation of an existing driving decision
- A range of contextually acceptable responses

Expected response criteria will be documented
independently of the evaluated model outputs
where feasible.

### 7.9 Counterfactual Evaluation Unit

A proposed counterfactual evaluation unit
contains the original driving observation,
associated intervention variants, and structured
experimental metadata.

The metadata is expected to include:

- Scene and candidate identifiers
- Target object information
- Intervention type and role
- Supporting object-level evidence
- Driving relevance assessment
- Long-tail characteristics
- Intervention quality assessment
- Expected reasoning response
- Expected behavioural response
- Known limitations and uncertainty

This structured representation is intended
to support reproducible evaluation and
systematic failure mode analysis.

### 7.10 Current Status

The semantic counterfactual intervention module
remains at the research design stage.

The object detection, temporal association,
candidate pruning, and video object segmentation
components developed in Work 1 provide the
technical foundation for its implementation.

The final intervention methods, control matching
criteria, quality thresholds, and counterfactual
validation procedures have not yet been established.

No completed counterfactual benchmark or
model evaluation results are claimed at this stage.


## 8. Evaluation Protocol & Metrics

### 8.1 Evaluation Objective

The proposed evaluation protocol aims to assess whether
autonomous driving models exhibit semantically appropriate,
behaviourally meaningful, and mutually consistent responses
to controlled counterfactual interventions.

Rather than relying exclusively on conventional prediction
accuracy, the framework investigates how model outputs
change when individual scene elements are deliberately
modified.

The evaluation considers both response sensitivity and
response appropriateness, while accounting for the
remaining driving context and intervention validity.

### 8.2 Evaluation Protocol

Each validated counterfactual evaluation unit is expected
to contain three complementary scene conditions:

- Original driving observation
- Driving-relevant counterfactual intervention
- Driving-irrelevant control intervention

The same evaluated model will be applied to each condition
under consistent inference settings wherever possible.

The evaluation protocol aims to maintain consistency in:

- Model checkpoints
- Input representations
- Prompt templates
- Inference configurations
- Prediction horizons
- Coordinate systems
- Output interpretation procedures

Where stochastic inference is involved, repeated evaluation
or controlled random seeds may be used to estimate
response variability.

Model outputs will be collected and compared across
scene conditions.

Depending on model capabilities, these outputs may include:

- Natural-language scene interpretation
- Driving-related reasoning
- High-level driving decisions
- Predicted control actions
- Predicted ego-vehicle trajectories

Models with different output capabilities will be evaluated
using compatible subsets of the proposed metrics.

Joint reasoning-action consistency evaluation requires
both reasoning and action outputs associated with the
same driving decision.

### 8.3 Semantic Sensitivity

Semantic sensitivity measures whether a model recognises
and responds to meaningful changes in the driving scene.

The proposed assessment considers:

- Recognition of the modified object
- Recognition of changes in object presence or attributes
- Updates to scene interpretation
- Updates to object-related risk assessment
- Preservation of unchanged semantic information

Semantic sensitivity should distinguish meaningful
responses from superficial changes in generated text.

A change in wording alone does not necessarily indicate
that a model has recognised the semantic implications
of an intervention.

The final assessment method may combine structured
semantic labels, rule-based checks, human annotation,
and validated model-assisted evaluation.

### 8.4 Reasoning Appropriateness

Reasoning appropriateness evaluates whether a model's
interpretation of a counterfactual scene is consistent
with the available visual and contextual evidence.

The assessment is expected to examine:

- Correct recognition of relevant scene changes
- Appropriate interpretation of driving implications
- Grounding in the available scene evidence
- Preservation of valid reasoning about unchanged objects
- Absence of unsupported or contradictory explanations

Importantly, reasoning appropriateness does not assume
that natural-language explanations faithfully reveal
a model's internal decision-making process.

The evaluation focuses on the observable quality
and contextual validity of generated reasoning.

### 8.5 Behavioural Sensitivity

Behavioural sensitivity measures changes in predicted
driving actions or trajectories following a semantic
counterfactual intervention.

For trajectory-producing models, a preliminary
response magnitude may be defined as:

$$
D_A =
\frac{1}{T}
\sum_{t=1}^{T}
\left\|
\hat{\mathbf{p}}_t^{CF}
-
\hat{\mathbf{p}}_t^{Orig}
\right\|_2
$$

where:

- $T$ denotes the number of prediction time steps.
- $\hat{\mathbf{p}}_t^{Orig}$ denotes the predicted
  ego-vehicle position under the original condition.
- $\hat{\mathbf{p}}_t^{CF}$ denotes the predicted
  ego-vehicle position under the counterfactual condition.

Trajectory comparisons require compatible prediction
horizons, temporal sampling, and coordinate systems.

Additional behavioural response dimensions may include:

- Longitudinal displacement
- Lateral displacement
- Velocity variation
- Acceleration and deceleration
- Stopping and yielding behaviour
- Changes in obstacle avoidance behaviour

Response magnitude alone is not sufficient to determine
behavioural appropriateness.

The direction and contextual implications of the response
must also be considered.

### 8.6 Control Stability and Response Selectivity

Control stability examines whether model outputs remain
appropriately stable when driving-irrelevant scene
elements are modified.

For a matched counterfactual evaluation unit, let:

- $D_{rel}$ denote the action response magnitude
  following a driving-relevant intervention.
- $D_{ctrl}$ denote the action response magnitude
  following a control intervention.

A preliminary response selectivity measure may be
defined as:

$$
S_A = D_{rel} - D_{ctrl}
$$

A positive value indicates that the model exhibits
a larger action response to the relevant intervention
than to the control intervention.

A value close to zero indicates similar response
magnitudes under the two intervention conditions.

A negative value indicates a larger response to the
control intervention.

However, response selectivity does not independently
establish behavioural correctness.

A large positive value may still correspond to an
inappropriate driving response.

Conversely, a small response may be reasonable when
other scene constraints justify preserving the
original driving behaviour.

Control stability will therefore be interpreted
together with intervention quality, expected response
criteria, and model inference variability.

### 8.7 Reasoning-Action Consistency

Reasoning-action consistency is a central evaluation
dimension of the proposed framework.

It examines whether the model's generated reasoning
and predicted driving behaviour remain coherent
following the same semantic intervention.

The evaluation considers two complementary levels:

#### Condition-level Consistency

Whether the model's reasoning and predicted actions
are mutually compatible within an individual
scene condition.

#### Counterfactual Response Consistency

Whether changes in reasoning are compatible with
changes in predicted actions between original and
counterfactual conditions.

Potential inconsistency patterns include:

- Correct recognition of a semantic change without
  a contextually required behavioural response
- Behavioural changes without an appropriate
  corresponding explanation
- Reasoning that contradicts the predicted action
- Persistent reasoning about objects that have
  been removed from the scene

Consistency must be distinguished from correctness.

A model may produce mutually consistent reasoning
and actions while both remain inappropriate for
the driving situation.

Reasoning appropriateness, action appropriateness,
and reasoning-action consistency will therefore
be assessed as distinct but related dimensions.

### 8.8 Joint Response Failure Mode Analysis

To support interpretable evaluation, model responses
may be categorised according to reasoning and action
appropriateness.

| Reasoning | Action | Interpretation |
|---|---|---|
| Appropriate | Appropriate | Jointly appropriate response |
| Appropriate | Inappropriate | Reasoning-action discrepancy |
| Inappropriate | Appropriate | Reasoning deficiency |
| Inappropriate | Inappropriate | Joint response failure |

An additional consistency assessment will examine
whether reasoning and actions are mutually compatible,
independently of their individual correctness.

Ambiguous or insufficiently supported cases should
be documented separately rather than forced into
binary categories.

This analysis is intended to identify failure modes
that may be obscured by aggregate performance metrics.

### 8.9 Long-tail Behavioural Reliability Analysis

Evaluation results will be analysed across different
scene characteristics and intervention categories.

Potential analysis dimensions include:

- Object semantic categories
- Driving relevance levels
- Long-tail characteristics
- Intervention types
- Object visibility and occlusion
- Temporal persistence
- Driving interaction complexity
- Model architectures and output capabilities

Where suitable reference groups are available,
long-tail scenarios may be compared with more
frequently observed driving situations.

The analysis will examine whether model weaknesses
are concentrated in particular scenario categories
or semantic intervention conditions.

The operational definition of long-tail scenarios
and the associated grouping criteria will be
established during subsequent experimental development.

### 8.10 Statistical Evaluation and Uncertainty

The final evaluation protocol is expected to report
both aggregate results and response distributions.

Potential statistical reporting includes:

- Mean and median response magnitudes
- Response variability
- Relevant-control paired comparisons
- Reasoning appropriateness rates
- Action appropriateness rates
- Reasoning-action consistency rates
- Scenario-specific failure rates
- Confidence intervals

Where multiple candidates originate from the same
driving scene, statistical dependencies should be
considered during uncertainty estimation.

Scene-level aggregation or grouped resampling may
be used where appropriate.

The number of evaluated samples, excluded samples,
and ambiguous cases should be reported explicitly.

Cross-model comparisons should account for differences
in model capabilities, output representations,
and compatible evaluation subsets.

### 8.11 Evaluation Validity

The proposed evaluation framework distinguishes
between three related concepts:

1. Sensitivity to semantic interventions
2. Appropriateness of model responses
3. Consistency between reasoning and actions

These concepts should not be treated as interchangeable.

The framework evaluates observable model behaviour
under controlled input interventions.

It does not independently establish the internal
causal mechanisms responsible for model predictions,
nor does it directly establish closed-loop driving
safety.

Reliable interpretation requires valid interventions,
appropriate control conditions, documented response
expectations, and explicit treatment of uncertainty.

### 8.12 Current Status

The evaluation protocol remains at the methodological
design stage.

The proposed evaluation dimensions and preliminary
metric formulations provide a starting point for
subsequent implementation and validation.

Final metric definitions, annotation protocols,
scoring thresholds, statistical procedures, and
model-specific evaluation adapters have not yet
been established.

No final model evaluation results or scientific
conclusions are claimed at this stage.


