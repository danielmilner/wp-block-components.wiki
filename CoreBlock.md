The `CoreBlock` can be used to display any of the blocks supported by `wp-block-components`. When using the `CoreBlock`, you only need to import one component and it will take care of the rest.

## Importing the component

```js
import { CoreBlock } from 'wp-block-components';
```

## Example usage

```js
{blocks.map((block, index) => {
  return <CoreBlock key={index} block={block} />
})}
```