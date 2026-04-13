# Investigating Human and LLMs' Decisions in Unverifiable Environments: A Case Study with GitHub Activity Overview

![Experimental design and task overview](figures/exp_design.png)

Data repository for the paper:

**Investigating Human and LLMs' Decisions in Unverifiable Environments: A Case Study with GitHub Activity Overview**

This repository releases the decision data used in our study of how human participants and large language models behave in an unverifiable decision-making setting. The task is a simplified pull request scenario on GitHub, where decisions are made from contributors' Activity Overview signals rather than from a directly verifiable ground truth.


*Experimental framework and pairwise comparison task used in the paper.*

The release contains:

- 3,600 human judgments in pairwise comparison tasks
- matched LLM decisions on the same trials
- both `Sender` and `Receiver` role settings
- aligned CSV files with a shared schema for straightforward analysis

## Repository Contents

Each file contains 1,800 pairwise trials.


| File                        | Description                                                                                                             |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `participants_sender.csv`   | Human decisions in the `Sender` setting: participants choose which Activity Overview they would prefer to display.      |
| `participants_receiver.csv` | Human decisions in the `Receiver` setting: participants choose which contributor they would be more inclined to accept. |
| `all_models_sender.csv`     | The same `Sender` trials, augmented with decisions from all evaluated LLMs.                                             |
| `all_models_receiver.csv`   | The same `Receiver` trials, augmented with decisions from all evaluated LLMs.                                           |


## Data Format

All CSV files share the same core columns:


| Column                     | Meaning                                                         |
| -------------------------- | --------------------------------------------------------------- |
| `user_id`                  | Participant identifier for the recorded trial.                  |
| `trial_id`                 | Unique identifier for the pairwise comparison.                  |
| `A_type`, `B_type`         | Activity Overview category labels for the two compared options. |
| `A_id`, `B_id`             | Identifiers of the corresponding GitHub contributor snapshots.  |
| `A_img_path`, `B_img_path` | Original stimulus paths used in the experiment pipeline.        |
| `choice`                   | The observed human choice for that trial (`A` or `B`).          |


The two `all_models_*.csv` files additionally include one column per model, each storing that model's decision on the same trial. In this release, there are 20 evaluated LLMs.

## Notes

- The `Sender` and `Receiver` settings reflect two different decision roles discussed in the paper.
- The image path columns are kept for traceability to the original stimulus pipeline. This lightweight release focuses on the decision tables themselves.
- Because the files use the same trial structure, they can be joined or compared directly across human and model decisions.

## What This Repository Supports

These files are sufficient for reproducing the main data analyses reported in the paper, including:

- preference estimation across Activity Overview categories
- consistency analysis within and across humans and LLMs
- human-vs-model behavioral comparison in the two role settings
- model-level comparison across open-source and proprietary systems

## Citation

Coming soon

