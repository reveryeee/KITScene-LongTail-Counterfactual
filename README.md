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

