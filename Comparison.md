## Nusa micro-syntax vs JS fine-grained reactive framework

### Reactive Computation

#### in Nusa
```html
<input ~ .value="(a,b)~>ret:call">
```

#### in JS (mostly)
```jsx
const result = computed(
  () => call(a.value, b.value)
);
<input value={result}/>
```

#### in SolidJS
```jsx
const result = () => call(a(), b());
<input value={result()}/> // dunno if it can be inlined 🤔
```

#### in Svelte
```svelte
<script>
$: value = a + b
</script>
<input {value}>
```