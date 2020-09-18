```typescript jsx
function Form() {
   const [initialState, setState] = React.useState({
      email: '1',
      password: '',
      deep: { one: '1' },
      arr: ['', '2', '31'],
   });

   return (
      <ApolloForm
         name='test'
         initialState={initialState}
         enableReinitialize
         validationSchema={validationSchema}
         validate={({ values }) => {
            if (values.email === '12') {
               return {
                  email: 'Not 12',
               };
            }

            return undefined;
         }}
         onSubmit={async ({ values }, form) => {
            await wait(1000);
            console.log('submit', values);
            form.reset({
               ...values,
               email: 'Reseted',
            });
         }}
         onChange={(state, form) => console.log('onChange: ', form.get().values)}
         resetOnUnmount
         resetOnSubmit
      >
         <Grid container spacing={2}>
            <Grid container item xs={12} spacing={2}>
               <Grid item xs={3}>
                  <FormTextField
                     name='email'
                     label='email'
                     validate={v => {
                        if (v.length === 1) {
                           return 'custom error';
                        }

                        return undefined;
                     }}
                  />
               </Grid>
               <Grid item xs={3}>
                  <FormTextField name='password' label='password' />
               </Grid>
               <Grid item xs={3}>
                  <FormTextField name='deep.one' label='Deep one' />
               </Grid>
            </Grid>
            <Grid container item xs={12} spacing={2}>
               <FormTextFieldArray
                  name='arr'
                  validate={arr => {
                     if (arr.filter(el => el.length === 0).length !== 0) {
                        return 'not empty in arr';
                     }

                     return undefined;
                  }}
               />
            </Grid>

            <Grid item xs={12}>
               <Divider />
            </Grid>
            <Grid item xs={12}>
               <FormConsumer>
                  {({ form }) => <Button onClick={() => form.reset()}>RESET</Button>}
               </FormConsumer>
               <FormConsumer>
                  {({ form }) => <Button onClick={() => form.validate(true)}>VALIDATE</Button>}
               </FormConsumer>
               <Submit>
                  {({ isValid, isSubmitted, loading }) => (
                     <Button type='submit' disabled={loading || (isSubmitted ? !isValid : false)}>
                        Submit
                     </Button>
                  )}
               </Submit>
            </Grid>

            <Grid item xs={12}>
               <Divider />
            </Grid>
            <Grid item xs={12} container spacing={2}>
               <Grid item xs={2}>
                  <StateConsumer>
                     {({ state: { isValid } }) => <>{'Is valid: ' + isValid.toString()}</>}
                  </StateConsumer>
               </Grid>
               <Grid item xs={2}>
                  <FormLoader>{({ loading }) => <>{'Loading ' + loading.toString()}</>}</FormLoader>
               </Grid>
               <Grid item xs={2}>
                  <StateConsumer selector={s => s.existsChanges}>
                     {({ state: existsChanges }) => (
                        <>{'Exists changes: ' + existsChanges.toString()}</>
                     )}
                  </StateConsumer>
               </Grid>
               <Grid item xs={2}>
                  <StateConsumer selector={s => s.isSubmitted}>
                     {({ state: isSubmitted }) => <>{'Is submitted: ' + isSubmitted.toString()}</>}
                  </StateConsumer>
               </Grid>
            </Grid>
            <Grid item xs={12}>
               <Divider />
            </Grid>

            <Grid item xs={3}>
               <ErrorMessage
                  name='password'
                  children={({ error }) => (
                     <span>
                        password-err: (<b style={{ color: 'red' }}>{error}</b>)
                     </span>
                  )}
               />
            </Grid>
            <Grid item xs={3}>
               <ErrorMessage
                  name='arr'
                  children={({ error }) => (
                     <span>
                        arr-err: (<b style={{ color: 'red' }}>{error}</b>)
                     </span>
                  )}
               />
            </Grid>
         </Grid>
      </ApolloForm>
   );
}
```