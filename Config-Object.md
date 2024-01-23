# === UNDER CONSTRUCTION ===

# Overview
The `config` object provides access to a variety of configuration-related features, including getting information about a copilot skill, updating skill chat questions, etc.

The following example creates an instance of the Max SDK, and calls the `max.config.get_copilot_skill()` function on the `config` object.

```
from answer_rocket import AnswerRocketClient

max = AnswerRocketClient()

max_copilot_skill = max.config.get_copilot_skill()
```

# Functions

## get_copilot()

Gets the copilot.  Parameters are not needed, since the Max SDK always runs in the context of a copilot.

`get_copilot() -> MaxCopilot`

```
Parameters:
  None

Returns:  returns an instance of the MaxCopilot object.

Examples:

max_copilot = max.config.get_copilot()
```

## get_copilot_skill()

Gets the copilot skill.  Parameters are not needed, since the Max SDK always runs in the context of a copilot skill.

`get_copilot_skill() -> MaxCopilotSkill`

```
Parameters:
  None

Returns:  returns an instance of the MaxCopilotSkill object.

Examples:

max_copilot_skill = max.config.get_copilot_skill()
```
