# atlas-blackmarket

A hidden blackmarket script for FiveM with **QBCore** and **ESX** support.

## 🚀 Features
- Hidden dealer ped (no blips, no markers, no text).
- Interaction via **qb-target** or **ox_target**.
- Dealer is **always available** (24/7).
- Supports **QBCore** and **ESX** frameworks.
- Purchases use **cash** by default.
- Configurable **items, weapons, and prices**.
- Optional **police dispatch alerts**.

## ⚙️ Installation
1. Place `atlas-blackmarket` into your `resources` folder.
2. Add to `server.cfg`:
   ```
   ensure atlas-blackmarket
   ```
3. Configure `config.lua` to set dealer location, items, and dispatch.

## 📌 Dependencies
- `qb-target` or `ox_target`
- `qb-menu` (for QBCore)

## 🔧 Config Example
```lua
Config.Dealer = {
    coords = vector3(1122.1, -3194.6, -40.4),
    heading = 90.0,
    model = "g_m_y_mexgoon_02"
}

Config.Target = "qb-target"
Config.Currency = "cash"
Config.Dispatch = "cd_dispatch"
Config.DispatchChance = 25

Config.Items = {
    { name = "weapon_pistol", label = "Pistol", price = 15000, type = "weapon" },
    { name = "weapon_knife", label = "Knife", price = 5000, type = "weapon" },
    { name = "lockpick", label = "Lockpick", price = 1000, type = "item" }
}
```

## 👮 Dispatch
Supports `cd_dispatch`, `ps-dispatch`, `qb-policejob`, or disable with `none`.

## 📜 License
Free to use and modify. Please credit **Atlas Scripts** if shared.
