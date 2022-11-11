# Styling

## DaisyUI Colours
Don't create your own colours. Having 6 different shades of blue across the system causes inconsistency and confusion. Use the colours from our DaisyUI theme.

For example, in this case,
```js
<h1 className="text-center text-indigo-500">Sample Components</h1>
```

Prefer,
```js
<h1 className="text-center text-primary">Sample Components</h1>
```

## DaisyUI Components
For example, when you create an input, use the input component from [DaisyUI](https://daisyui.com/components/input/).

## Conditional Styling
Sometimes, you might need to apply a different style based on a condition. Instead of cluttering your code with if statements, you can simply use the Classnames library.

First, import it.

```js
import cx from 'classnames'
```

To use Classnames, you pass it into the className property of the element, like in the example below.

```js
<h1 className={cx('mt-5', error ? 'text-error' : 'text-success')}>Hello!</h1>
```

In this example, we use a ternary operator to change the colour of the ```h1``` component to ```text-error``` if ```error``` is true, and ```text-success``` otherwise. ```mt-5``` is applied regardless of the error.

It is also possible to use the component's properties to directly pass in utility classes to the ```cx()``` function, as shown below.

```js
export default function exampleComponent({ className }) {
  ...
    <h2 className={cx(className, 'mx-auto')}></h2>
  ...
}
```

When using Classnames, do take note of the following conventions:
* If your component only accepts one property to pass to the ```cx()``` function, set the property name to ```className```
* Add the optional/conditional styles before your element's mandatory styles, for example:
```js
<h3 className={cx(className, success ? 'text-success' : 'text-error', 'mx-auto')}></h2>
```