# 📖 Game Jolt API Documentation

Welcome to the official documentation. To ensure the plugin works correctly, please follow the setup instructions below.

---

## 🛠️ Configuration (Mandatory)
Before calling any API functions, you must provide your game credentials in the Godot Project Settings:

> Go to **Project Settings** and fill in your **Game ID** and **Private Key** in these fields:
> - `Application > Game Jolt API > game_id`
> - `Application > Game Jolt API > private_key`

---

## 🧩 API Modules
The functions are divided into specialized modules. Click on a module to see the available functions:

* **[Data Store Module](https://github.com/Tio-Henry/Game-Jolt-API/wiki/Data-Store-Module)** - Cloud storage for user and global data.
* **[Time Module](https://github.com/Tio-Henry/Game-Jolt-API/wiki/Time-Module)** - Get the current server time from Game Jolt.
* **[Scores Module](https://github.com/Tio-Henry/Game-Jolt-API/wiki/Scores-Module)** - Manage leaderboards and high scores.
* **[Sessions Module](https://github.com/Tio-Henry/Game-Jolt-API/wiki/Sessions-Module)** - Handle user sessions and online status.
* **[Trophies Module](https://github.com/Tio-Henry/Game-Jolt-API/wiki/Trophies-Module)** - Unlock and manage game achievements.
* **[Users Module](https://github.com/Tio-Henry/Game-Jolt-API/wiki/Users-Module)** - Authenticate users and fetch profile data.
* **[Advanced Module](https://github.com/Tio-Henry/Game-Jolt-API/wiki/Advanced-Module)** - Plugin Core

---

## 💡 Quick Tip
Since this plugin is asynchronous, remember to always use the `await` keyword:

```gdscript
await GameJoltAPI.user_login("Username", "Token")