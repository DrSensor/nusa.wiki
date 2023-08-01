## Nusa micro-syntax vs JS fine-grained reactivity

### Reactive Computation

#### unidirectional

##### in Nusa
```html
<input ~ .value="(a,b)~>ret:call">
```

##### in JS (mostly)
```jsx
const result = computed(
  () => call(a.value, b.value)
);
<input value={result}/>
```

##### in SolidJS
```jsx
const result = () => call(a(), b());
<input value={result()}/> // dunno if it can be inlined 🤔
```

##### in Svelte
```svelte
<script>
$: value = call(a. b)
</script>
<input {value}>
```

## Side Effect

#### in Nusa
```html
<input ~ .value="(a,b)~>call">
```

#### in JS (vanilla)
```js
const input = document.querySelector("input")
effect(current => {
  call(a.value, b.value)
  input.value = current // value either a or b, depend on which are changed 
})
```