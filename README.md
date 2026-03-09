# canopy/debounce-throttle

Debounce and throttle utilities for The Elm Architecture in Canopy.

## Installation

```
canopy install canopy/debounce-throttle
```

## Modules

### Debounce

Classic debounce: delays an action until input stops arriving for a specified duration. Each new input resets the delay timer. Only the most recent input fires.

Use cases: search-as-you-type, auto-save, form validation after typing stops.

### Throttle

Rate limiting: ensures an action fires at most once per time window. Supports three edge modes:

- **Leading** -- fire immediately on first input, suppress for the duration
- **Trailing** -- accumulate inputs, fire the latest when the window closes
- **Both** -- fire immediately on first input AND fire trailing when window closes

Use cases: resize handlers, scroll handlers, button click protection.

## Quick Start

### Debounce a search input

```canopy
import Debounce

type Msg
    = SearchInput String
    | DebounceMsg (Debounce.Msg String)
    | PerformSearch String

debounceConfig : Debounce.Config String Msg
debounceConfig =
    Debounce.config
        { delay = 300
        , onEmit = PerformSearch
        , toMsg = DebounceMsg
        }

type alias Model =
    { searchDebounce : Debounce.Debounce String }

init : Model
init =
    { searchDebounce = Debounce.init 300 }

update : Msg -> Model -> ( Model, Cmd Msg )
update msg model =
    case msg of
        SearchInput query ->
            let
                ( debounce, cmd ) =
                    Debounce.push debounceConfig query model.searchDebounce
            in
            ( { model | searchDebounce = debounce }, cmd )

        DebounceMsg debounceMsg ->
            let
                ( debounce, cmd ) =
                    Debounce.update debounceConfig debounceMsg model.searchDebounce
            in
            ( { model | searchDebounce = debounce }, cmd )

        PerformSearch query ->
            -- Fires 300ms after the last keystroke
            ( model, performSearch query )
```

### Throttle resize events

```canopy
import Throttle

type Msg
    = WindowResized Int Int
    | ThrottleMsg (Throttle.ThrottleMsg Size)
    | HandleResize Size

type alias Size =
    { width : Int, height : Int }

throttleConfig : Throttle.ThrottleConfig Size Msg
throttleConfig =
    Throttle.config
        { interval = 150
        , edge = Throttle.Leading
        , onEmit = HandleResize
        , toMsg = ThrottleMsg
        }

type alias Model =
    { resizeThrottle : Throttle.Throttle Size }

init : Model
init =
    { resizeThrottle = Throttle.init 150 Throttle.Leading }
```

## How It Works

Both modules use the **sequence number pattern** for cancellation instead of process IDs:

1. Each `push` increments a sequence number and schedules a `Process.sleep`
2. When the timeout fires, it checks if the sequence number still matches
3. If it matches, the value is emitted; if not, the timeout is silently ignored

This is simpler and more reliable than process cancellation -- no race conditions, no process management, the model is the single source of truth.

## API Summary

### Debounce

| Function | Description |
|----------|-------------|
| `init` | Create initial debounce state |
| `config` | Create debounce configuration |
| `push` | Push a new value, resetting the timer |
| `update` | Handle internal timeout messages |
| `cancel` | Discard pending value |
| `flush` | Emit pending value immediately |
| `isPending` | Check if a value is waiting |
| `pending` | Get the pending value |
| `withDelay` | Change the delay duration |

### Throttle

| Function | Description |
|----------|-------------|
| `init` | Create initial throttle state |
| `config` | Create throttle configuration |
| `push` | Push a value into the throttle |
| `update` | Handle internal window expiry messages |
| `cancel` | Clear pending and reopen window |
| `flush` | Emit trailing value immediately |
| `isThrottled` | Check if window is closed |
| `hasTrailing` | Check if a trailing value is queued |
| `withInterval` | Change the interval duration |
| `withEdge` | Change the edge behavior |

## Dependencies

- `canopy/core` (Process.sleep, Task, Platform.Cmd)

No FFI or kernel JavaScript required -- this is 100% pure Canopy.

## License

BSD-3-Clause
