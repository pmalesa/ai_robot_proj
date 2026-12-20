# AI Robot Project
A simple PoC project for navigation robot that incorporates LLMs.

## Create a virtual environment

```sh
python -m venv .ai_robot_venv
source .ai_robot_venv/bin/activate
pip install -r requirements.txt
```

## Activate the environment and run the robot

```sh
source .ai_robot_venv/bin/activate
python -m src
```

## Erase and reinstall all packages

If the environment is active, run `deactivate` first.

```sh
python -m venv --clear .ai_robot_venv
source .ai_robot_venv/bin/activate
pip install -r requirements.txt
```
