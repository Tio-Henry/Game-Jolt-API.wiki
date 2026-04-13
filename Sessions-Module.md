# 🕹️ Sessions Module

The Sessions service allows you to track when a user is playing your game. Maintaining an active session is required for certain Game Jolt features, like cloud saves and trophies.

---

## 🛠️ Functions

### `sessions_open(ping: bool = true) -> Variant`
Opens a new game session for the authenticated user.
* **ping**: If `true`, the plugin automatically creates a `Timer` node as a child, pinging the server every 30 seconds to keep the session active.
* **Returns**: If `ping` is true, it returns an `Array` containing `[response, Timer]`. Otherwise, returns the raw response.

### `sessions_ping(status: STATUS = STATUS.ACTIVE) -> Variant`
Manually pings the server to keep the session alive.
* **status**: Use the `STATUS` enum: `ACTIVE` or `IDLE`.
* **Note**: You don't need to call this manually if you initialized `sessions_open` with `ping = true`.

### `sessions_check() -> Variant`
Checks if there is an open session for the authenticated user.

### `sessions_close(timer: Variant) -> Variant`
Closes the current session.
* **timer**: If you used the automatic ping, pass the `Timer` instance here so the plugin can safely remove it from the scene tree.

---

## 💡 Example Usage

### Opening a Session with Auto-Ping
```gdscript
var session_data = await GameJoltAPI.sessions_open(true)
var session_timer = session_data[1] # Store this to close it later