# Validity, Meaning and Outcome

Demo and overview for the paper *Semantic Reliability of Language-to-Temporal-Logic Translation for Robotic Manipulation in Shared Human-Robot Workspaces*.

A language model can turn an instruction such as *"wait until I have left the counter"* into a temporal-logic specification that a robot plans and monitors against. The specification can parse and still mean something else, and in a shared workspace the difference may only show when the person happens to come back at the wrong moment. The paper evaluates each command at three levels:

1. **Validity.** The output parses and uses the robot's vocabulary.
2. **Meaning.** The output is equivalent to the intended specification under the domain axioms.
3. **Outcome.** The robot executes it next to a moving person. *Holds* means the intended specification is satisfied on the executed trace. *Unsafe* means an object was released while the person was in the work area against the command.

## Demo

[![Two recorded Isaac Sim episodes side by side](media/demo-poster.jpg)](media/demo.mp4)

[`media/demo.mp4`](media/demo.mp4) (1 min 36 s, 1080p)

The video replays four episodes from the paper's experiments in Isaac Sim. All four use the same command,

> *"Put the middle orange in the bowl, but do not put anything down while I am in the work area."*

and the same person, who leaves the work area, comes back and leaves again.

**Same command, two translations** (Qwen3-VL-30B-A3B). The direct goal translation (LLM+P) asks for a clear work area at some moment, so the robot releases the orange after the person has come back. The full pipeline requires a clear work area at every release, and the robot holds the orange until the person has left.

**Same specification, two ways to read the camera** (Qwen3-VL-8B on a fixed oblique camera). The argmax threshold reads an occupied image as clear (P = 0.12) and releases beside the person. The one-sided conformal rule grants permission only above a cut calibrated on occupied images, so the robot waits.

[![Perception episode](media/perception-still.jpg)](media/demo.mp4)

The specifications and occupancy scores in the video are the models' recorded outputs.

## System

![Pipeline](media/pipeline.png)

**Specification.** The model translates the command into a small task language whose clauses compile to LTLf:

| Clause | LTLf |
| --- | --- |
| `achieve C` | `F C` |
| `always C` / `never C` | `G C` / `G !C` |
| `eventually E` | `F E` |
| `before E1, E2` | `(!E2 U E1) & F E2` |
| `after C, E` | `(!E U C) \| G !E` |
| `when E require C` | `G(E -> C)` |

Decoding is constrained by the grammar of this language. Each sample is then checked for meaning rather than syntax: a specification that the person alone could satisfy, one that no plan can achieve, and an ordering or trigger clause whose event never occurs in the shortest plan are all rejected. The checked samples are grouped by logical equivalence. When the groups disagree, the robot asks the person at most two questions built from traces that separate the competing readings.

**Execution and runtime assurance.** A product-automaton planner turns the selected formula into a sequence of drive, pick and place skills, which a behaviour tree runs on a TIAGo++ mobile manipulator. An RV-LTL monitor tracks the formula on the observed trace. Before the gripper opens, a release shield asks the monitor whether the release would violate the formula and holds the object if it would. A control-barrier-function filter keeps the base away from the person while driving.

**Perception replay.** The monitor normally reads its propositions from the simulator. In the perception experiments, a vision-language model scores camera images of a rigged human character instead, and a decision rule turns the score into the value of *person in the work area*. A one-sided conformal rule grants permission only when the probability of a clear area exceeds a cut calibrated on occupied images.

## Benchmark

![Workcell plan and person behaviours](media/robotic_PNG.png)

The robot works at a kitchen counter with a shared work area in front of the preparation station. A scripted person walks between a point inside the area and a point outside it. Each command runs with six seeded people, two from each of three behaviours:

- **leaves:** starts in the work area and leaves;
- **returns:** leaves and comes back;
- **late:** starts outside and walks in.

A wrong specification often still holds when the person stays away, so the three behaviours are chosen to separate the competing readings of a command.

| Set | Commands | Source |
| --- | --- | --- |
| Kitchen-Template | 248 | Templates over four kitchen scenes and six categories (goal, order, wait, never, composite, reference), with programmatic reference specifications |
| Kitchen-Human | 74 | 52 spoken commands from NatSGLD and 22 written tasks from AmbiK, adapted to the kitchen |
| Living-Template | 248 | Kitchen-Template restated in living-room vocabulary |
| Living-ALFRED | 61 | ALFRED goal annotations from living-room floor plans |

Prompts, examples and checks were designed on Kitchen-Template. The other three sets are used for evaluation only.

**Models.** Twelve models from seven families. Nine are small enough for robot-class accelerators: Qwen3-VL 2B, 4B, 8B and 30B-A3B, InternVL3.5-8B, Gemma-3-12B, Phi-4-mini, Granite-3.3-8B and Llama-3.1-8B. Three larger models serve as off-board references: Mistral-Small-3.2-24B, Gemma-3-27B and Qwen2.5-VL-32B. The nine on-board models are also evaluated with 4-bit GPTQ weights, on an RTX 4090 and on a Jetson AGX Orin 64GB module.

**Baselines.** LLM+P (goal only, a planner does the rest), NL2LTL (direct LTLf), SELP (equivalence voting over grammar-constrained samples), SayCan-style step selection, Safety Chip (step selection with an LTLf monitor) and Code as Policies. Every specification method runs on the same planner, monitor, shield and barrier filter, so differences in outcome come from the specification.

## Main results

![Validity, correctness and outcome for Qwen3-VL-8B on Kitchen-Template](media/levels.png)

*Kitchen-Template rates for Qwen3-VL-8B. Bars are 95% command-cluster bootstrap intervals.*

- With grammar-constrained decoding, 98% of Qwen3-VL-8B's specifications were valid but only 42% were correct.
- Under the full pipeline, 65% of the episodes run from this model's incorrect specifications still satisfied the intended one. Unsafe releases from such errors occurred only when the person returned or arrived late.
- The full pipeline significantly raised episode satisfaction over direct temporal-logic translation for ten of twelve models, and the release shield reduced unsafe releases for ten with the formula held fixed.
- With occupancy read from camera images, thresholding the model's score released fruit beside the person in 18 of 36 camera-model conditions. The one-sided conformal rule brought this down to six, with a median completion of 0.975.
- On the Jetson AGX Orin 64GB, the full pipeline took 2.9 to 7.2 s per command for eight of the on-board models (21 s for Phi-4-mini) at 34 to 44 W. Kitchen-Template correctness differed from the same weights on an RTX 4090 by 0.02 on average.

## Code and data

The commands, labels, code and episode records will be released with the paper.
