# Hephaestus ObjectPool

Part of the Hephaestus Core framework. A minimal first-in, first-out pool for reusable objects
that implement `IPoolableObject`.

## Dependencies

- Unity `2019.2` or newer.
- `com.svermeulen.extenject` `9.2.0-stcf3` (from OpenUPM). The package declares it, although its
  own code doesn't use Zenject.

## Installation

Add the scoped registries to `Packages/manifest.json`, then add the package:

```json
{
  "scopedRegistries": [
    {
      "name": "WTFGames",
      "url": "https://upm.wtfgames.com.ua/",
      "scopes": ["com.wtfgames.hephaestus"]
    },
    {
      "name": "package.openupm.com",
      "url": "https://package.openupm.com",
      "scopes": ["com.svermeulen.extenject"]
    }
  ],
  "dependencies": {
    "com.wtfgames.hephaestus.objectpool": "0.0.3"
  }
}
```

If your code uses assembly definitions, reference `WTFGames.Hephaestus.ObjectPool`.

## Usage

```csharp
using HephaestusMobile.ObjectPoolSubsystem;
using UnityEngine;

public class Bullet : MonoBehaviour, IPoolableObject
{
    public void Activate() => gameObject.SetActive(true);

    public void Deactivate() => gameObject.SetActive(false);
}
```

```csharp
var pool = new ObjectPoolManager();
pool.Initialize();

// Fill the pool up front.
var bullet = Instantiate(bulletPrefab);
bullet.Deactivate();
pool.AddObject(bullet);

// Take an object out.
var next = pool.ObjectsPool.Count > 0
    ? (Bullet)pool.GetObject()
    : Instantiate(bulletPrefab);
next.Activate();

// Return it when it is no longer needed.
next.Deactivate();
pool.AddObject(next);
```

## API

| Member | Description |
|---|---|
| `Initialize()` | Creates the empty queue. Call it before anything else. |
| `AddObject(item)` | Puts an object at the end of the queue. |
| `GetObject()` | Removes and returns the object at the front of the queue. |
| `ObjectsPool` | The underlying `Queue<IPoolableObject>`. |

## Behaviour

- `GetObject()` throws `InvalidOperationException` when the pool is empty. The pool never creates
  objects itself, so check `ObjectsPool.Count` first.
- The pool doesn't call `Activate()` or `Deactivate()`. That is up to the caller.
- Adding the same object twice stores it twice.
- There is no Zenject installer. Create the pool yourself or bind it in your own installer.

## License

Copyright (C) 2021-2026 Serhii Chechui (WTFGames).

Hephaestus ObjectPool is licensed under the [Mozilla Public License 2.0](https://mozilla.org/MPL/2.0/)
(`MPL-2.0`). See [LICENSE.md](LICENSE.md) for the full text.
