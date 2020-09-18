## With consumer

```typescript jsx
function FormTextField(props: { name: string; validate?: FieldValidator<string>; label: string }) {
   return (
      <Field<string> name={props.name} validate={props.validate}>
         {({ field }) => {
            const showError = Boolean(field.touched && field.error);

            return (
               <TextField
                  value={field.value}
                  onChange={e => field.setFieldValue(e.target.value)}
                  onBlur={() => field.setFieldTouched(true)}
                  helperText={showError ? field.error : undefined}
                  error={showError}
               />
            );
         }}
      </Field>
   );
}
```

## With hook

```typescript jsx
function FormTextField(props: { name: string; validate?: FieldValidator<string>; label: string }) {
   const field = useField<string>({name: props.name, validate: props.validate});

   const showError = Boolean(field.touched && field.error);

   return (
      <TextField
         value={field.value}
         onChange={e => field.setFieldValue(e.target.value)}
         onBlur={() => field.setFieldTouched(true)}
         helperText={showError ? field.error : undefined}
         error={showError}
      />
   );
}
```


