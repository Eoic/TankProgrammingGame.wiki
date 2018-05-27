# `GameLogger`
## Methods

### `log(message)`
| Name          | Type          | Default       | Description   |
| ------------- | ------------- | ------------- | ------------- |
| `message`     | string        | false         |  Prints message to the game console  |

### `setLevel(LOG_LEVEL)`
| Name          | Type          | Default       | Description    |
| ------------- | ------------- | ------------- | -------------  |
| `LOG_LEVEL`     | enum        | false         | Sets log level |

# `LOG_LEVEL`
| Enumerator     | Description   |
| -------------  | ------------- |
| `INFO`         |  Game logger with this level outputs white text
| `WARN`         |  Game logger with this level outputs orange text
| `DANGER`       |  Game logger with this level outputs red text

# `Robot` _`static`_
## Members

## Methods

### `moveForward()` <br>
Moves your robot forwards.

### `moveBack()`
Moves your robot backwards.