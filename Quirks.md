## Table of Contents

- [Self parameters](#self-parameters)
- [Immutable types](#immutable-types)
- [Upcasting](#upcasting)
- [Reference equality](#reference-equality)
- [Debugging proxies](#debugging-proxies)
- [Module-scope state](#module-scope-state)
- ["Why is [some function] not available?"](#why-is-some-function-not-available)
- [Web/Node.js API](webnodejs-api)
- [Reacting to a hot-reload](#reacting-to-a-hot-reload)

## Self parameters

In case you get tired of constantly wiring the `Self` node to your TSU functions, you can enable the `Use Self Parameter` setting in `Project Settings -> Plugins -> TypeScript for Unreal`. Whatever name you put into `Self Parameter Name` will have the `DefaultToSelf` metadata assigned to it, which means wiring that parameter will become optional.

Note that you can **not** use the parameter name `self` or `this`, because those are reserved by Blueprint and TypeScript respectively. Also note that changing these settings mean you'll have to recompile all your existing TSU blueprints.

## Immutable types

Certain types in Blueprint, such as `Vector`, `Rotator` and `Transform` are marked as immutable. You'll see this represented in their typings as having `readonly` properties. This means that they can never be modified.

In Blueprint itself this never really becomes an issue, since you always "break" and "make" those types if you want to modify a specific property on them, meaning you always create new instances instead of modifying existing ones.

In TypeScript however this leads to something as simple as `player.position.x = 5` becoming disallowed, and instead you have to do `player.position = player.position.withX(5);`.

## Upcasting

You can do upcasting with the help of `instanceof` and TypeScript's control flow analysis.

```ts
export function tryJump(actor: Actor) {
    actor.jump(); // Error: Property 'jump' does not exist on type 'Actor'
    if (actor instanceof Character) {
        actor.jump(); // OK!
    }
}
```

## Reference equality

Because of how TSU is implemented, equality between references can be potentially dangerous. So something like...

```ts
export function test(player: BP_Player) {
    // Don't do this
    if (player.mesh === player.mesh) {
        console.log('Success!');
    }
}
```

... might seem harmless (and nonsensical), but can in some cases fail. This is because `.mesh` is a property, and will inside its getter create a new object (sometimes), meaning the equality check can fail. What you should do instead is rely on any equality method that might be available, like...

```ts
export function test(player: BP_Player) {
    // Do this instead
    if (player.mesh.equals(player.mesh)) {
        console.log('Success!');
    }
}
```

Also note that because of this, using references as keys for `Map` is inadvisable, as is using `Array` methods like `indexOf` or `includes` when dealing with arrays of references.

## Debugging proxies

While debugging you might encounter certain Blueprint properties where its type is `Proxy`. This is due to implementation details with regards to struct and array properties. At runtime [proxies](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy) are completely transparent, but when debugging you will (unfortunately) see its real `Proxy` type.

If you're already familiar with proxies you might be inclined to look at its `[[Target]]` in hopes of seeing the actual underlying property, but you should instead look for the `actualObject` or `actualArray` property inside the `[[Handler]]` of the proxy.

Example of a struct property (with the desired property marked in red):

![struct example](https://user-images.githubusercontent.com/4884246/55078874-610e7080-509b-11e9-998f-8976313ef230.png)

Example of an array property (with the desired property marked in red):

![array example](https://user-images.githubusercontent.com/4884246/55077280-a0d35900-5097-11e9-9c1e-ded80138bef7.png)

## Module-scope state

You might be tempted to store state in the module-scope of a file, like...

```ts
let count = 0;
export function foo(thing: BP_Thing) {
    console.log(count++);
}
```

... but keep in mind that the context in which things are executed might get reset at any moment (due to hot-reloading or other factors). Exported functions in TSU are assumed to be "pure", in the sense that they don't rely on any persistent state within the JavaScript context itself. Instead, do something like...

```ts
export function foo(thing: BP_Thing) {
    console.log(thing.count++);
}
```

## "Why is [some function] not available?"

Certain nodes/functions in Blueprint are bespoke, and not available in the reflection API that TSU relies on. This include nodes like `Add Static Mesh Component`, `Timeline` and `Delay`.

The workaround for components/timelines is to do something like...

```ts
const component = new TimelineComponent(parent);
component.registerComponent();
// ...
parent.addOwnedComponent(component);
```

In the case of `Delay`, you can instead use `setTimeout`. Keep in mind though that `Delay` in Blueprint will simply stop the execution if there is an ongoing delay, whereas `setTimeout` will create an additional delay instead.

Also remember that you can always wrap missing functionality inside a Blueprint function and call that from TypeScript instead.

If there's anything you feel is missing or is inconvenient then please feel free to [open an issue][isu] about it.

## Web/Node.js API

TSU only implements a minimal subset of the API's that JavaScript developers might be familiar with, like `console.log` and `setTimeout`. As such, stuff like [WebSocket][wbs] or other [web API's][wap] are not available. The same applies to any Node.js API's you might usually reach for, like `fs`, `path` or `process`.

## Reacting to a hot-reload

If for whatever reason you would like to perform something at the time of a hot-reload, you can have your Blueprint class implement the `TsuHotReloadListenerInterface` under `Edit Class Settings`. This will give you access to the `Post Hot Reload` event in your Blueprint graph.

[isu]: https://github.com/mihe/tsu/issues
[wap]: https://developer.mozilla.org/en-US/docs/Web/API
[wbs]: https://developer.mozilla.org/en-US/docs/Web/API/WebSocket