# React and NextJS

## Component Naming
Component names should use PascalCase. This is the convention for React components. PascalCase just means that the first letter of each word is capitalised, as opposed to camelCase, where the first letter of the first word is lowercase.

For example,
```js
const ComponentName = () => <div>Component</div>
```

## Image element 
When you create an image, use the image component from [DaisyUI](https://daisyui.com/components/image/).

This will automatically resize the image to the correct size, and will also lazy load the image. This is important for performance. It's also just as easy to use as a regular image tag.

For instance, in the following situation:
```js
<img src='/images/profile.jpg' width={200} height={200} />
```

Prefer to do this instead,
```js
<Image src='/images/profile.jpg' width={200} height={200} />
```

## Element IDs using "useId"
Use the "useId" hook to generate the IDs for elements. For the sake of correctness, using hardcoded IDs can cause issues when the element is used in more than 1 place on the same page.

For instance, in the case of:
```js
const ComponentName = () => {
  return <div>
    <label htmlFor="input-id">Label</label>
    <input id="input-id" type="text" />
  <div>
}
```

Prefer
```js
import { useId } from "react";

const ComponentName = () => {
  const id = useId();

  return <div>
    <label htmlFor={id}>Label</label>
    <input id={id} type="text" />
  <div>
}
```

