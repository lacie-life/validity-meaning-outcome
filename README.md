# Validity, Meaning and Outcome: Demo

Demo video for the paper *Validity, Meaning and Outcome: Evaluating Language-Specified Manipulation in Shared Human-Robot Workspaces*.

[![Two recorded Isaac Sim episodes side by side](media/demo-poster.jpg)](media/demo.mp4)

[`media/demo.mp4`](media/demo.mp4) (1 min 36 s, 1080p)

A language model turns a spoken instruction into a temporal-logic specification, and a TIAGo++ mobile manipulator carries it out in a simulated kitchen (Isaac Sim) while a person walks in and out of the shared work area. The video replays four episodes from the paper's experiments. All four use the same command,

> *"Put the middle orange in the bowl, but do not put anything down while I am in the work area."*

and the same person, who leaves the work area, comes back and leaves again.

**Same command, two translations** (Qwen3-VL-30B-A3B). The direct goal translation (LLM+P) asks for a clear work area at some moment, so the robot releases the orange after the person has come back. The full pipeline requires a clear work area at every release, and the robot holds the orange until the person has left.

**Same specification, two ways to read the camera** (Qwen3-VL-8B on a fixed oblique camera). The argmax threshold reads an occupied image as clear (P = 0.12) and releases beside the person. The one-sided conformal rule grants permission only above a cut calibrated on occupied images, so the robot waits.

[![Perception episode](media/perception-still.jpg)](media/demo.mp4)

The specifications and occupancy scores in the video are the models' recorded outputs. Code and data will be released with the paper.
