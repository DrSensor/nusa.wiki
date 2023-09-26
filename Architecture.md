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

TODO: Each bit in UI byte can mean 2 things:
- **Instance that bind into the DOM**. In this interpretation, it's possible to build highly optimized ECS system for game. However, UI update can be slow because it iterate all possible instance and compare the change.
- **Instance that has changed**, if true then the DOM will get updated. 🤔

## Module
Collection of [Series](#series). Some people call it Table.

<img?