# PM Council

A Claude skill that debates what to build with senior PM personas, including a Red Team, then takes it through Architect, Dev and QA with approval gates.

## Install

1. [Download pm-council.zip](../../releases/latest/download/pm-council.zip).
2. In Claude, turn on code execution and file creation.
3. Go to Customize > Skills, upload a skill, and select the zip.

## Use

Start a new chat and type:

> Run the PM Council on: <your idea, target user, constraints>

Only want the decision? Add "stop after the Decision Spec".

## What you get

- The decision, and why the runner-up lost
- Must / Should / Won't scope
- A ranked feature backlog with effort, dependencies and phases
- Given/When/Then acceptance criteria
- Metrics with success and kill thresholds
- Risks, open decisions and a short debate log

## The gates

| Gate | Passes when |
|---|---|
| G0 | You approve the decision spec |
| G1 | The design is reviewed against the spec |
| G2 | Tests are green and lint is clean |
| G3 | QA finds no open serious defects |
| G4 | You accept it after real use |

Building and testing need code execution. Anything that could not be run is marked untested.
