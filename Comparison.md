# micro-syntax
Comparison between Nusa micro-syntax vs various JS framework for reactive programming. This exclude variable/signal and function/listener declaration to bind.

## Data Binding

### single value
Change `input.value` to `foo` when it's changed.

#### in Nusa
```html
<input ~ .value="foo">
```

### multiple value
Change `input.value` to `foo` or `bar` if one of them are changed.

#### in Nusa
```html
<input ~ .value="foo bar">
```


## Data Flow

#### in Nusa
```html
<input ~ .value="foo~>bar">
<!-- or -->
<input ~ .value="bar<~foo">
```

#### in JS (mostly)
```jsx
effect(() => { bar.value = foo.value });
<input value={bar}/>
```


## Reactive Computation

### unidirectional

#### in Nusa
```html
<input ~ .value="(foo,bar)~>ret:call">
<!-- or -->
<input ~ .value="ret:call<~(foo,bar)">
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
<!-- or -->
<input ~ .value="ret:call<~>(foo,bar)" @change=call>
```

#### in JS (mostly)
```jsx
function listen(event) {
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
<!-- or -->
<input ~ .value="call<~(foo,bar)">
```

#### in JS (vanilla)
```js
const input = document.querySelector("input")
effect(current => {
  call(foo.value, bar.value)
  input.value = current // value can be either foo or bar, depend on which signal are changed 
})
```