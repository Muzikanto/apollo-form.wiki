### With consumer

```typescript jsx
function FormTextFieldArray(props: { name: string; validate: FieldValidator<string[]> }) {
   return (
      <FieldArray<string> name={props.name} validate={props.validate}>
         {({ field }) => {
            return (
               <>
                  {field.value.map((el, i) => {
                     return (
                        <Grid item xs={3} key={'arr-field' + i}>
                           <FormTextField
                              key={'test' + i}
                              name={props.name + '.' + i}
                              label={props.name + '.' + i}
                           />
                        </Grid>
                     );
                  })}

                  <Grid item xs={3}>
                     <Box display='flex'>
                        <Button onClick={() => field.push((field.value.length + 1).toString())}>
                           push
                        </Button>
                        <Button onClick={() => field.pop()}>pop</Button>
                     </Box>
                  </Grid>
               </>
            );
         }}
      </FieldArray>
   );
}
```

### With hook

```typescript jsx
function FormTextFieldArray(props: { name: string; validate?: FieldValidator<string>; label: string }) {
   const field = useFieldArray<string>({ name: props.name, validate: props.validate });

   const showError = Boolean(field.touched && field.error);

   return (
      <>
         {field.value.map((el, i) => {
            return (
               <Grid item xs={3} key={'arr-field' + i}>
                  <FormTextField
                     key={'test' + i}
                     name={props.name + '.' + i}
                     label={props.name + '.' + i}
                  />
               </Grid>
            );
         })}

         <Grid item xs={3}>
            <Box display='flex'>
               <Button onClick={() => field.push((field.value.length + 1).toString())}>push</Button>
               <Button onClick={() => field.pop()}>pop</Button>
            </Box>
         </Grid>
         {showError ? field.error : null}
      </>
   );
}
```