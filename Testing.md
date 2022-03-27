### Storybook 

Tests that are written inside the Components' '_stories_' file  
```js
//
Primary.play = async ({ canvasElement }) => {
  // Starts querying the component from its root element
  const canvas = within(canvasElement);
  expect(canvas.getByText('Button')).toBeInTheDocument()
};
```