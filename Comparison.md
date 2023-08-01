# Nusa micro-syntax vs JS fine-grained reactivity

## Reactive Computation

### unidirectional

#### in Nusa
```html
<input ~ .value="(foo,bar)~>ret:call">
```

#### in JS (mostly)
```jsx
const result = computed(
  () => call(foo.value, bar.value)
);
<input value={result}/>
```

#### in SolidJS
```jsx
const result = () => call(foo(), bar());
<input value={result()}/> // dunno if it can be inlined 🤔
```

#### in Svelte
```svelte
<script>
$: value = call(foo. bar)
</script>
<input {value}>
```

### bidirectional

#### in Nusa
```html
<input ~ .value="(foo,bar)<~>ret:call" @change=call>
```

#### in JS (mostly)
```jsx
const listen = (event) => {
  const ret = call(event.target.value)
  untrack(() => {
    foo.value = bar.value = ret
  })
  event.target.value = ret
};
const result = computed(() => 
  call(foo.value, bar.value)
);
<input value={result} onchange={listen}/>
```


## Side Effect

#### in Nusa
```html
<input ~ .value="(foo,bar)~>call">
```

#### in JS (vanilla)
```js
const input = document.querySelector("input")
effect(current => {
  call(foo.value, bar.value)
  input.value = current // value can be either foo or bar, depend on which signal are changed 
})
```