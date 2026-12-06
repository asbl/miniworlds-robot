# miniworlds-robot

`miniworlds-robot` is a small extension library for miniworlds. It provides
robot worlds with a restricted, configuration-driven API for learners.

The library builds everything from miniworlds worlds and actors. It does not
load pygame sprites or expose pygame primitives.

The package is intentionally kept separate from the miniworlds core package so
it can later live in its own repository and be published on PyPI.

## Robot abilities

Each world activates a subset of the robot API via `robot_abilities`. A robot
only exposes methods that are enabled in its world; calling anything else raises
a clear `AttributeError`.

| Ability       | Method          | Description |
|---------------|-----------------|-------------|
| `step`        | `robot.step()`        | Move one tile forward if the destination is free |
| `turn_left`   | `robot.turn_left()`   | Rotate 90° counter-clockwise |
| `turn_right`  | `robot.turn_right()`  | Rotate 90° clockwise |
| `on_leaf`     | `robot.on_leaf()`     | `True` if the robot shares its tile with a leaf |
| `remove_leaf` | `robot.remove_leaf()` | Remove a leaf on the robot's tile; returns `bool` |
| `can_move`    | `robot.can_move()`    | `True` if the next `step()` would succeed |
| `position`    | `robot.position`      | Current tile as `(column, row)` |

`can_move` lets learners write conditional loops without peeking into the
robot's internals:

```python
while robot.can_move():
    robot.step()
```

## Example

```python
from miniworlds_robot import load

world, robot = load("basic", position=(1, 1))

robot.step()
robot.turn_left()

print(world.is_solved())
world.run()
```

Worlds can also be loaded from JSON URLs, including GitHub `blob` links:

```python
from miniworlds_robot import load

world, robot = load(
    "https://github.com/asbl/miniworlds-robot-worlds/blob/main/worlds/01-sequences/sequence_01_straight_line.json"
)
```

## World JSON format

`world_config_from_json()` reads this format. Unknown fields are rejected at
every level, so typos fail loudly instead of silently falling back to defaults.

| Field | Type | Default | Meaning |
|-------|------|---------|---------|
| `name` | `str` | required | World name, also used as the config identifier |
| `concept` | `str` | `None` | Optional grouping metadata, e.g. `"loops"` |
| `columns` | `int` | `10` | Grid width in tiles |
| `rows` | `int` | `10` | Grid height in tiles |
| `tile_size` | `int` | `40` | Tile edge length in pixels |
| `background` | RGB(A) integers | light green | Background colour in debug mode |
| `debug` | `bool` | `False` | Start in the plain block visual mode |
| `objects` | list of `{"kind", "position"}` | `[]` | Pre-placed actors; `kind` is `leaf`, `mushroom` or `tree` |
| `target` | object | empty | Win condition, see below |
| `robot_abilities` | list of ability names | `step`, `turn_left`, `turn_right` | Abilities the robot exposes |
| `start_position` | `[int, int]` | `None` | Start tile used by `load()`; `load_robot()` ignores it |

`target` accepts `robot_position`, `robot_direction`, `robot_steps` and
`objects`. Any field that is omitted is not checked, so
`{"robot_position": [5, 1]}` alone only requires the robot to reach that tile.
