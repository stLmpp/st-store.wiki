# Store

## Creating a store:

```typescript
import { Injectable } from '@angular/core';
import { Store } from '@stlmpp/store';

export interface MyStateModel {
  text: string;
  flag: boolean;
  list: number[];
}

@Injectable({ providedIn: 'root' })
export class MyStore extends Store<MyStateModel> {
  constructor() {
    super({ name: 'my-store', initialState: { text: 'example text', flag: false, list: [1, 2] } })
  }
}
```

## Store options
| Name | Type | Description | Required | Default |
| - | - | - | - | - |
| name | `string` | Unique name of the store | Yes | `undefined` |
| initialState | `T` | Initial state of the store | Yes | `undefined` |
| cache | `number` | Timeout of the cache | No | `undefined` |
| persistKey | `keyof T` | Key of the state that will be persisted | No | `undefined` |
| persistStrategy | `StorePersistStrategy<T>` | Custom persistence strategy | No | `StorePersistLocalStorageStrategy` |

## Methods of the store
| Method  | Description   | Arguments |
| - | - | - |
| hasCache | Return a boolean indicating if the store has cache |  |
| setHasCache | Set the cache to true, and start the timeout | `hasCache: boolean` |
| selectHasCache | Returns an observable with the state of the cache |  |
| selectCache | Returns an observable with the cached state |  |
| selectState   | Returns an observable with the state |  |
| selectLoading | Returns an observable with the loading state |  |
| selectError   | Returns an observable with the error state, or null if it's not set |  |
| getState   | Returns a snapshot of the state |   |
| getLoading | Returns a snapshot of the loading state |  |
| getError   | Returns a snapshot of the error state, or null if it's not set |  |
| setLoading | Set the loading | `loading: boolean` |
| setError   | Set the error | `error: E` |
| set | Set the entire state | `state: T` |
| update | Update the state partially | `state: T \| Partial<T> \| ((oldState: T) => T)` |
| reset | Reset the state to its initial state |  |
| preUpdate | Middleware that is executed everytime the state is updated, the return will be the new state, you can override this method with your own implementation | `newState: T` |
| postUpdate | Middleware that is executed after every update (I do not recommend doing updates inside this method, because it will cause a recursive loop) |  |