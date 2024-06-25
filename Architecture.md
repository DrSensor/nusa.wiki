# Memory Layout

## Series
Each [datatype](../Data-Type) are backed by Series.
<a href="https://www.tldraw.com/s/v2_c_Qpr92qBMl3toAMkpwet_a?viewport=-415%2C-464%2C2623%2C1317&page=page%3A4HwxL6YZVQEurrkoGaFlj">
  <picture>
    <source media="(prefers-color-scheme: dark)"
            srcset="https://github.com/DrSensor/nusa/assets/4953069/dd37d8af-0919-48f2-8a92-f2432c49a06a">
    <img alt="Memory Layout"
         src="https://github.com/DrSensor/nusa/assets/4953069/8f5108e9-fc07-44c6-97d0-ee0539f7ddaa">
  </picture>
</a>

- Each bit in **NULL byte** represent an **instance that is nullable**.
- Each bit in **UI byte** represent an **instance that bind into the DOM**. This make it possible to build highly optimized ECS system for game physics and \<canvas\> rendering. This BitSet exist because UI update can prevent fast SIMD operation (cuz it iterate all possible instance and compare the change).
- Each bit in **RG byte** represent an **instance that is part of reactive graph**. This value is set(1) when the instance being read inside `effect` or `computed` closure. It back to be unset(0) when: the `effect.stop()` for that closure, or it's not being read when the `effect.run()`;
- Each 2 bit (TriState) in **Cache byte** represent **the cache state of an instance**. It only set(0x11) if [_RG_ or _UI_] _bit_ is set while the instance value change. (the algorithm is verbose, see [reactively](https://milomg.dev/2022-12-01/reactivity/) for more info)

## Module
Collection of [Series](#series). Some people call it Table.

<img?

## Glossary
- BitSet - a memory efficient array of boolean. Each index only has 1 bit.
- TriState - like BitSet but able to hold value 0-3 on each index. Each index has 2 bit.