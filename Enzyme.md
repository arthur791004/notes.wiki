# [Shallow Rendering](http://airbnb.io/enzyme/docs/api/shallow.html)
- When
  - useful to constrain yourself to testing a component as a unit
  - ensure that your tests aren't indirectly asserting on behavior of child components
- Usage
  ```
  import { shallow } from 'enzyme';

  describe('<MyComponent />', () => {
    it('should render three <Foo /> components', () => {
      const wrapper = shallow(<MyComponent />);
      expect(wrapper.find(Foo)).to.have.length(3);
    });
  });
  ```
- API
  - find
  - unmount
  - text
  - html: Returns a static HTML rendering of the current node
  - state: Returns the state of the root component
  - context: Returns the context of the root component
  - props: Returns the props of the current node
  - simulate: Simulates an event on the current node
  - setState
  - setProps
  - setContext
  - ...

# [Full Rendering](http://airbnb.io/enzyme/docs/api/mount.html)
- When
  - you have components that may interact with DOM APIs
  - may require the full lifecycle in order to fully test the component (i.e., componentDidMount etc.)
- Usage
  ```
  import { mount } from 'enzyme';
  import Foo from './Foo';

  describe('<Foo />', () => {
    it('allows us to set props', () => {
      const wrapper = mount(<Foo bar="baz" />);
      expect(wrapper.props().bar).to.equal('baz');
      wrapper.setProps({ bar: 'foo' });
      expect(wrapper.props().bar).to.equal('foo');
    });
  });
  ```
- API
  - ...

# [Static Rendering](http://airbnb.io/enzyme/docs/api/render.html)
- When
  - render react components to static HTML and analyze the resulting HTML structure
- Usage
  ```
  import React from 'react';
  import { render } from 'enzyme';
  import PropTypes from 'prop-types';

  describe('<Foo />', () => {
    it('renders three `.foo-bar`s', () => {
      const wrapper = render(<Foo />);
      expect(wrapper.find('.foo-bar')).to.have.length(3);
    });
  });
  ```
- API
  - ...

# [Selectors](http://airbnb.io/enzyme/docs/api/selector.html)
- Selectors
  - class syntax (.foo, .foo-bar, etc.)
  - tag syntax (input, div, span, etc.)
  - id syntax (#foo, #foo-bar, etc.)
  - prop syntax ([htmlFor="foo"], [bar], [baz=1], etc.);
  - others
    - .foo .bar
    - .foo > .bar
    - .foo + .bar
    - .foo ~ .bar
    - .foo input
- Example
  ```
  const wrapper = mount((
    <div>
      <span foo={3} bar={false} title="baz" />
    </div>
  ));

  wrapper.find('[foo=3]');
  wrapper.find('[bar=false]');
  wrapper.find('[title="baz"]');
  ```

# Reference
- [Enzyme](http://airbnb.io/enzyme/docs/guides.html)