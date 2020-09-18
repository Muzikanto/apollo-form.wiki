### create custom query for read for state

```typescript
import { makeApolloFormQuery } from 'apollo-form';

const myFormQuery = makeApolloFormQuery('my-form');

function useMyFormState() {
    return useQuery(myFormQuery);
}

function Form() {
   return (
      <ApolloForm
         name='my-form'
         ...
      >
         ...
      </ApolloForm>
   );
}

```