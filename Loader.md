```typescript jsx
function CustomLoader() {
   return <FormLoader>{({ loading }) => <>{loading ? 'Loading...' : null}</>}</FormLoader>;
}
```