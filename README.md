# Game Dev Studio CLI

A simple command-line project management tool for a game development studio. Use it to manage users, projects, tasks, and generate a studio report from persisted JSON data.

## Features

- Create and view users with roles and email addresses
- Create and manage game projects with titles and descriptions
- Add and list tasks tied to projects
- Update task status and assign tasks to users
- Generate a studio report showing shipped games and overall project statistics
- JSON-based persistence through `data/studio.json`

## Installation

Recommended options:

### Using `pip`

```bash
python3 -m pip install -r requirements.txt
```

### Using `pipenv`

```bash
pipenv install --dev
```

The repository requires Python 3.10 or newer.

## Running the CLI

From the project root, use `python main.py` followed by one of the available commands.

```bash
python main.py --help
```

If no command is supplied, the CLI will print the help message and exit.

## Available Commands

### User commands

- `add-user --name NAME --role ROLE [--email EMAIL]`
  - Add a new studio user.
  - `ROLE` must be one of `lead`, `senior`, `junior`, `intern`, `artist`, `designer`.

- `list-users`
  - List all registered users.

- `view-user USER`
  - Show details for a single user by name.

### Project commands

- `add-project --user USER --title TITLE [--description DESCRIPTION]`
  - Create a new project and assign it to a user.

- `list-projects [--user USER]`
  - List all projects or filter by a specific user.

- `view-project PROJECT`
  - Display details for a project by title.

### Task commands

- `add-task --project PROJECT --title TITLE`
  - Add a task to a project.

- `list-tasks [--project PROJECT]`
  - List all tasks or tasks for a specific project.

- `update-status --task TASK --status STATUS`
  - Update task status to `backlog`, `in-progress`, `playtesting`, or `shipped`.

- `assign-task --task TASK --user USER`
  - Assign a task to a user.

### Report command

- `studio-report`
  - Generate a summary report of studio metrics and shipped games.

## Example Usage

```bash
python main.py add-user --name "Alice" --role lead --email alice@studio.com
python main.py add-project --user "Alice" --title "Awesome Game" --description "A fast-paced platformer"
python main.py add-task --project "Awesome Game" --title "Build main menu"
python main.py update-status --task "Build main menu" --status in-progress
python main.py assign-task --task "Build main menu" --user "Alice"
python main.py studio-report
```

## Data Persistence

The CLI stores its data in `data/studio.json`. The file is automatically created when the CLI runs for the first time.

Data categories include:

- `users`
- `projects`
- `tasks`

## Project Structure

- `main.py` - CLI entrypoint and argument parser
- `utils.py` - JSON persistence manager (`StudioDataManager`)
- `cli/commands.py` - command implementations and output formatting
- `models/user.py` - `User` model
- `models/project.py` - `Project` model
- `models/task.py` - `Task` model
- `tests/` - unit tests for models, persistence, and commands

## Testing

Run the test suite with `pytest` from the repository root:

```bash
pytest
```

## Dependencies

- `rich` — optional pretty printing and tables for CLI output
- `pytest` — test runner

## Notes

- The CLI does not currently support deleting users, projects, or tasks through the command line, but the persistence layer includes those operations.
- Task and project lookup use case-insensitive title matching for command names.
- If `rich` is not installed, the CLI falls back to plain text output.
