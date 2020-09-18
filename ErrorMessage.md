```typescript jsx
function CustomErrorMessage(props: { name: string }) {
   return (
      <ErrorMessage
         name={props.name}
         children={({ error }) => (
            <span>
               Error: (<b style={{ color: 'red' }}>{error}</b>)
            </span>
         )}
      />
   );
}
```