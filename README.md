# CS453 - Individual AI Project (Phase 1)

## Student & Project Information
* **Student ID:** 09231001
* **Chosen Project:** Library Retrieval Agent
* **Generated Variant:** 0 (road A-D removed, target G)

## Project Overview
This repository contains the Phase 1 implementation of the CS453 Individual AI Project, modeling an intelligent agent, its environment, legal state transitions, and search algorithms (DFS and A*) to solve assigned missions.

## Repository Files
* `project.ipynb`: Main Jupyter Notebook containing the PEAS description, problem formulation, simulator implementation, uninformed search (DFS), informed search (A* with admissible heuristic), mission outputs, and sources/AI disclosure.
* `README.md`: Project documentation, file structure, dependencies, and execution instructions.

## Dependencies
* Python 3.x
* Standard Python libraries (`copy`, `platform`, `heapq`)
* Google Colab or Jupyter Notebook environment

## How to Run
1. Open `project.ipynb` in Google Colab: [Open in Colab](https://colab.research.google.com/github/Alaa001Alaa/09231001/blob/master/project.ipynb)
2. In Colab, select **Runtime > Restart session and run all** to execute all cells cleanly from top to bottom.
3. Verify the mission outputs for both the uninformed search (DFS) and A* search tasks.

## Sources & AI Assistance Disclosure
* **Supplied Data:** The map data, the `make_variant` helper and the `HEURISTICS` tables come from the CS453 two-week project workbook and were used unchanged.
* **Adapted Code:** No course starter code was adapted. The simulator, DFS and A* were written for this task from my own algorithmic design and logic, with AI help as disclosed below.
* **AI Disclosure:** Claude and ChatGPT were used to translate instructions, organize thoughts, refine English explanations, and generate initial code snippets from my design ideas. All logic and outputs were verified by me.

## Phase 2
- `project.ipynb`: Phase 1
- `phase2_data.ipynb`: Phase 2 (data preparation)

Run: open `phase2_data.ipynb` in Colab, then Runtime > Restart session and run all.
No CSV upload is needed (the data is embedded in the notebook).

## Phase 3
- `phase3_classifier.ipynb`: mission delay predictor
Run: open it in Colab, then Runtime > Restart session and run all.
No CSV upload is needed (the data is embedded).
