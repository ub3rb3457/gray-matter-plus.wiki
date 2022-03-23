An interface that allows us to develop and test components in isolation 

## Writing Stories

When you create a component, you will also need to create a corresponding story file.  The file name is formatted using the component name, in upper camel case, followed by `.stories.js`

### Component Story Format

This is how we structure the stories within our '_stories_' file.  Using this outline we can define as many different stories about our component as we need 

```js
// Button.stories.js
//the component is loaded into the story
import Button from './Button.vue';
//the default export should contain the component
export default {
  component: Button,
};
//this allows us to pass properties to our component more easily
const Template = (args) => ({
  components: { Button },
  setup() {
    return { args };
  },
  template: '<Button v-bind="args" />',
});
//here's where we use named exports to create variations of the component, i.e. "stories" 
export const Primary = Template.bind({});
Primary.args = { background: '#ff0', label: 'Button' };
```

### Testing

Interaction and unit testing are rolled into your story files
```js
// Button.stories.js
import { within, userEvent } from '@storybook/testing-library';
import { expect } from '@storybook/jest';
import { Button } from './Button';

export default { 
  component: Button,
  argTypes: {
    onClick: { action: true },
  }, 
};

export const Demo = {
  play: async ({ args, canvasElement }) => {
    const canvas = within(canvasElement);
    await userEvent.click(canvas.getByRole('button'));
    await expect(args.onClick).toHaveBeenCalled();
  },
};
  
```