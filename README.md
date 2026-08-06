# Building a Python Command-Line Interface Tool

A modular Python CLI tool for managing tasks per user, built with `argparse` for
command parsing and object-oriented `Task` and `User` classes for the underlying
data model.

## Setup

**Note:** This project requires **Python 3.12**. If you don't have it installed,
use `pyenv` to install and select it before running `pipenv install`:

```sh
pyenv install 3.12
pyenv local 3.12
```

1. Clone the repository:
```sh
   git clone <repo-url>
   cd course-7-module-7-python-cli-tool-lab
```
2. Install dependencies:
```sh
   pipenv install --python $(pyenv which python)
```
3. Enter the virtual environment:
```sh
   pipenv shell
```
4. Run the test suite:
```sh
   pytest -x
```

## Classes

### `Task` (`lib/models.py`)

Represents a single task.

- **Attributes:**
  - `title` — the task's title
  - `completed` — boolean, defaults to `False`
- **Methods:**
  - `complete()` — marks the task as completed and prints a confirmation message

### `User` (`lib/models.py`)

Represents a user who owns a list of tasks.

- **Attributes:**
  - `name` — the user's name
  - `tasks` — list of `Task` objects belonging to this user
- **Methods:**
  - `add_task(task)` — adds a task to the user's list and prints a confirmation message
  - `get_task_by_title(title)` — returns the matching task, or `None` if not found

## CLI Commands (`lib/cli_tool.py`)

Run the tool with:

```sh
python -m lib.cli_tool [command]
```

- **`add-task <user> <title>`** — creates the user if they don't exist, then adds
  a new task with the given title
- **`complete-task <user> <title>`** — looks up the user and task, then marks the
  task as complete. Prints an error message if either isn't found

### Examples

```sh
python -m lib.cli_tool add-task Alice "Submit report"
# 📌 Task 'Submit report' added to Alice.

python -m lib.cli_tool complete-task Alice "Submit report"
# ✅ Task 'Submit report' completed.
```

## Testing

All functionality is covered by pytest tests in the `testing/` directory:

```sh
pytest -x
```

## Dependencies

This project's dependencies are tracked in `requirements.txt`:

```sh
pip freeze > requirements.txt
```
