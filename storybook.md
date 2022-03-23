# Storybook

An interface that allows us to develop and test components in isolation 

### Writing Stories
When you create a component, you will also need to create a corresponding story file.  The file name is formatted using the component name, in upper camel case, followed by `.stories.js`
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
//we can use named exports to create variations of the component, i.e. "stories" 
export const Primary = Template.bind({});
Primary.args = { background: '#ff0', label: 'Button' };
```