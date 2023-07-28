# How to use

Here is the final [example](https://github.com/maarsalien/frida-android-mod-menu-example). but i will be explaining how to create it from scratch.

1. **Initialize a nodejs typescript project and install dependencies.**

```bash
npm init -y
npm i -D @types/frida-gum frida-compile typescript
```

In this example i will be targeting an unity game [Subway Surfers](https://play.google.com/store/apps/details?id=com.kiloo.subwaysurf&hl=en&gl=US). so to simplifly the process of hooking i will be using the library [frida-il2cpp-bridge](https://www.npmjs.com/package/frida-il2cpp-bridge), install it using

```bash
npm i -D frida-il2cpp-bridge
```

It is not mandatory, you can still follow along using the Native [Interceptor](https://frida.re/docs/javascript-api/#interceptor) provided by Frida.

2. **Create a `tsconfig.json` file and add the following to it.**

<details>
  <summary>Click to expand code snippet</summary>

```json
{
  "compilerOptions": {
    "target": "esnext",
    "module": "esnext",
    "rootDir": "./src",
    "moduleResolution": "node",
    "outDir": "./dist",
    "removeComments": true,
    "noEmit": true,
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "strict": true,
    "skipLibCheck": true
  }
}
```

</details>

3. **Add the following scripts to your `package.json` file.**

<details>
  <summary>Click to expand code snippet</summary>

```json
{
  "scripts": {
    "spawn": "frida -U -f com.kiloo.subwaysurf -l dist/agent.js --auto-reload --kill-on-exit",
    "watch": "frida-compile src/index.ts -o dist/agent.js -w",
    "build": "frida-compile src/index.ts -o dist/agent.js -c"
  }
}
```

</details>

4. **Create an utility file `src/utils.ts` and add the following to it.**

<details>
  <summary>Click to expand code snippet</summary>

```ts
export function sleep(ms: number) {
  return new Promise((resolve) => setTimeout(resolve, ms));
}

export async function getActivity(activityName: string) {
  let activity;

  Java.choose(activityName, {
    onMatch: (obj) => {
      activity = obj;
    },
    onComplete: () => {},
  });

  return activity as unknown as Java.Wrapper;
}

export async function ensureModulesInitialized(...modules: string[]) {
  while (modules.length > 0) {
    const md = modules.pop();
    if (!md) return;

    if (!Module.findBaseAddress(md)) {
      console.log(`Waiting for ${md} to be initialized...`);
      await sleep(100);
      modules.push(md);
    }
  }
}

export function JavaIl2CppPerform(fn: () => void) {
  Java.perform(() => Il2Cpp.perform(fn));
}
```

</details>

5. **Create a `src/index.ts` file and add the following to it.**

<details>
  <summary>Click to expand code snippet</summary>

```typescript
import "frida-il2cpp-bridge";
import {
  getActivity,
  JavaIl2CppPerform,
  ensureModulesInitialized,
} from "./util.js";

const APP_MAIN_ACTIVITY = "com.unity3d.player.UnityPlayerActivity";
const modules = ["libil2cpp.so", "libunity.so", "libmain.so"];

type Il2CppThis = Il2Cpp.Object | Il2Cpp.Class;

JavaIl2CppPerform(async () => {
  const MainActivity = await getActivity(APP_MAIN_ACTIVITY);
  const appExternalFilesDir =
    MainActivity.getApplicationContext().getExternalFilesDir("");

  await ensureModulesInitialized(...modules);
  Java.openClassFile(appExternalFilesDir + "/menu.dex").load();

  main().catch((e) => console.error(e));
});
```

</details>

Here the classes dex file has be renamed **menu.dex**, make sure it match the name of the dex file you have copied to the target apk external files directory.

Now we are ready to start working on the menu.
Create the main function and add the following code to it.

<details>
  <summary>Click to expand code snippet</summary>

```typescript
async function main() {
  const MainActivity = await getActivity(APP_MAIN_ACTIVITY);
  const Menu = Java.use('com.maars.fmenu.Menu');
  const PInteger = Java.use('com.maars.fmenu.PInteger');
  const PBoolean = Java.use('com.maars.fmenu.PBoolean');

  ...
}
```

</details>

Let break down the code above.

- `MainActivity` is the main activity of the game. we will use it to get the context then it window manager to add our menu view to it.

- `Menu` is the main class of the mod menu. it contains all the methods we need to interact with the menu.

- `PInteger` is a class that we will use to pass integer state values to the menu.

- `PBoolean` is a class that we will use to pass boolean state values to the menu.

Why `PInteger` and `PBoolean`? because we can't pass primitive types to the menu. we need to pass objects since object are passed by reference we will use them as pointers to our states.

Now for hooking i have dumped the game using [Il2CppDumper GUI](https://github.com/AndnixSH/Il2CppDumper-GUI) and found some interesting class and methods in the assembly. now let hook them using the library [frida-il2cpp-bridge](https://www.npmjs.com/package/frida-il2cpp-bridge).

<details>
  <summary>Click to expand code snippet</summary>

```typescript
const Assembly = Il2Cpp.domain.assembly("Assembly-CSharp");

const Currency = Assembly.image.class("SYBO.Subway.Meta.Currency");
const MovingTrain = Assembly.image.class("SYBO.Subway.MovingTrain");
const WalletModel = Assembly.image.class("SYBO.Subway.Meta.WalletModel");
const Achievement = Assembly.image.class("SYBO.Subway.Meta.Achievement");
const UpgradesModel = Assembly.image.class("SYBO.Subway.Meta.UpgradesModel");
const CharacterMotor = Assembly.image.class(
  "SYBO.RunnerCore.Character.CharacterMotor"
);
const ScoreMultiplierManager = Assembly.image.class(
  "SYBO.Subway.ScoreMultiplierManager"
);
```

</details>

Now let create some state for our hooks.

<details>
  <summary>Click to expand code snippet</summary>

```typescript
const currency = PInteger.of(0);
const powerupLevel = PInteger.of(0);
const isFreezeTrain = PBoolean.of(false);
const scoreMultiplier = PInteger.of(0);
const isFreeIAP = PBoolean.of(false);
const isNoGravity = PBoolean.of(false);
const isNoCollision = PBoolean.of(false);
const isUnlockAllAchievements = PBoolean.of(false);
const isNoBoundaries = PBoolean.of(false);
```

</details>

Now that we have the states we can start creating the menu.

<details>
  <summary>Click to expand code snippet</summary>

```typescript
const menu = Menu.$new(MainActivity);

menu.startCollapse("Player");
menu.Switch("No Gravity", isNoGravity);
menu.Switch("No Collision", isNoCollision);
menu.Switch("No Boundaries", isNoBoundaries);
menu.endCollapse();

menu.startCollapse("Gameplay");
menu.Switch("Freeze Train", isFreezeTrain);
menu.InputNum("Score Multiplier", scoreMultiplier);
menu.endCollapse();

menu.startCollapse("Unlockables");
menu.SeekBar("Powerup Level", powerupLevel, 0, 6);
menu.Switch("Unlock all achievements", isUnlockAllAchievements);
menu.endCollapse();

menu.startCollapse("Store");
menu.InputNum("Currency", currency);
menu.Switch("Free IAP's", isFreeIAP);
menu.endCollapse();
```

</details>

Now the menu is ready, we can write our hooks, thanks to the library [frida-il2cpp-bridge](https://www.npmjs.com/package/frida-il2cpp-bridge) we don't even need to worry about offsets since we gonna be hooking by method name.

<details>
  <summary>Click to expand code snippet</summary>

```typescript
UpgradesModel.method("GetPowerupLevel").implementation = function (
  this: Il2CppThis,
  powerupId: Il2Cpp.String
) {
  if (powerupLevel.get() > 0) return powerupLevel.get();
  return this.method("GetPowerupLevel").invoke(powerupId);
};

ScoreMultiplierManager.method("get_BaseMultiplierSum").implementation =
  function () {
    if (scoreMultiplier.get() > 0) return scoreMultiplier.get();
    return this.method("get_BaseMultiplierSum").invoke();
  };

MovingTrain.method("Update").implementation = function () {
  if (isFreezeTrain.get()) return;
  this.method("Update").invoke();
};

Currency.method("get_IsIAP").implementation = function () {
  if (isFreeIAP.get()) return false;
  return this.method("get_IsIAP").invoke();
};

WalletModel.method("GetCurrency").implementation = function (
  this: Il2CppThis,
  type: number
) {
  if (currency.get() > 0) return currency.get();
  return this.method("GetCurrency").invoke(type);
};

CharacterMotor.method("ApplyGravity").implementation = function () {
  if (isNoGravity.get()) return;
  this.method("ApplyGravity").invoke();
};

CharacterMotor.method("IsChangingLaneTowardsBoundary").implementation =
  function (this: Il2CppThis, direction: number) {
    if (isNoBoundaries.get()) return false;
    return this.method("IsChangingLaneTowardsBoundary").invoke(direction);
  };

CharacterMotor.method("CheckFrontalImpact").implementation = function (
  this: Il2CppThis,
  impactState: Il2Cpp.Object
) {
  if (isNoCollision.get()) return false;
  return this.method("CheckFrontalImpact").invoke(impactState);
};

CharacterMotor.method("CheckSideImpact").implementation = function (
  this: Il2CppThis,
  impactState: Il2Cpp.Object
) {
  if (isNoCollision.get()) return false;
  return this.method("CheckSideImpact").invoke(impactState);
};

Achievement.method("get_IsTierCompleted").implementation = function () {
  if (isUnlockAllAchievements.get()) return true;
  return this.method("get_IsTierCompleted").invoke();
};
```

</details>

Now lastly we need to add the menu view to the window manager. this must be done on the main thread.

```typescript
Java.scheduleOnMainThread(() => {
  menu.attach();
});
```

Build your code using `npm run build`.\
Now you can inject the code to the game using frida. you can use the following command to inject the code to the game.
`npm run spawn`

Make sure frida server is running on your phone and the game is installed on your phone.

Now you can enjoy your mod menu.
