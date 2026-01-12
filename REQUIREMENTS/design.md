# [Design - Habit tracker](https://www.figma.com/design/Ts7tQOGDFl2PK1H9HxMhow/Habit-tracker?node-id=9-104&p=f&t=Wa39ZdjMwkymqGbt-0)

## Typography

Font - **Rubik**  
Font Sizes - **24px, 18px, 16px**  
Font thickness - **Bold(700), Medium(500), Regular(400)**

### Types of styles for elements

The font in the logo - Rubik, 700, 24px  
Title on an empty main screen and in modal windows - Rubik, 500, 24px  
Name of the habit - Rubik, 500, 18px  
Text on the buttons - Rubik, 400, 18px  
The main text of the page - Rubik, 400, 16px  
Statistics based on habit, main text in modal windows, input fields - Rubik, 400, 16px

![Typography](./source/web-design/Typography.svg)

> *Project's typography*

## Color palette

![Color palette](./source/web-design/Colors.svg)

> *The color palette of the project*

## Components

In order to make the development of the project more convenient and faster, it was decided to use components. The components were created according to the following principle: if an element is repeated >2 times, then the component should be created. The created components are described below.

### Buttons

![Component "Buttons"](./source/web-design/components/Buttons.svg)

> *The "Buttons" component*

The component uses another Icons component as a button with an icon and with an icon and text.

Component Properties:
- hasText - whether there is text on the button
  - true
  - false
- hasIcon - whether there is an icon on the button
  - true
  - false
- type - button type
  - default - the standard action execution button
  - primary - the button for performing an action with an accent
  - success - the button for confirming or creating an element
  - danger - the danger button (confirming the deletion of an element)
  - delete - the button for deleting an element
  - close-clear - the button for closing the modal window or clearing inputs
- state - the state of the button
  - default - the standard state
  - hover - hover state
- active - click and hold state

Пример:

![Component "Buttons"](./source/web-design/components/component_example.svg)

> *Component example*

### Inputs

![Component "Inputs"](./source/web-design/components/Inputs.svg)

> *The "Inputs" componen*

Component properties:
- type
  - input - input field
  - checkbox - checkmark field
- IsChecked - is there an icon on the button
  - true - yes
  - false - no
  - none - not specified
- state the state of the button
  - default - standard state
  - hover - hover state
  - active - focus and active field state
  - typing - text typing state
  - error - the status when an error occurs during validation

### Icons and Logo

![Component "Icons" и "Logo"](./source/web-design/components/Icons.svg)

> *Component - "Icons" and "Logo"*

The logo was made a separate component for convenience. At the moment, the logo has no properties or options.

Component properties:
- type
  - plus - plus icon
  - trash - trash can icon
  - cross - cross icon
  - target-radial - target icon
  - help - help icon

### Habit and Progress bar

![Component "Habit" и "Progress bar"](./source/web-design/components/Habit.svg)

> *Component - "Habit" and "Progress bar"*

#### Progress bar

Component properties:
- progress
  - 100%
  - 50%
  - 0%
- display - type of display era used (size)
  - desktop - for large screens
  - mobile - for mobile screens

#### Habit

The component uses other components, buttons and progress bar.

Component properties:
- display - type of display era used (size)
  - desktop - for large screens
  - mobile - for mobile screens

### Modals

![Component "Modals"](./source/web-design/components/Modals.svg)

> *Component - "Modals"*

The component uses other components such as buttons, inputs, and icons.

Component properties:
- type - type of modal window
  - add-habit
  - delete-habit
- display - type of display era used (size)
  - desktop - for large screens
  - mobile - for mobile screens

## Final Design

### Desktop

![Home page without habits](./source/web-design/Desktop%201920x1080%20(without%20habits).svg)

> *Home page without habits*

![Home page with habits](./source/web-design/Desktop%201920x1080%20(with%20habits).svg)

> *Home page with habits*

![The modal screen for adding a habit](./source/web-design/Desktop%201920x1080%20(add%20habit).svg)

> *The modal screen for adding a habit*

![The modal screen for removing a habit](./source/web-design/Desktop%201920x1080%20(delete%20habit).svg)

> *The modal screen for removing a habit*

### Mobile

![Home page without habits](./source/web-design/Mobile%20320x568%20(without%20habits).svg)

> *Home page without habits*

![Home page with habits](./source/web-design/Mobile%20320x568%20(with%20habits).svg)

> *Home page with habits*

![The modal screen for adding a habit](./source/web-design/Mobile%20320x568%20(add%20habit).svg)

> *The modal screen for adding a habit*

![The modal screen for removing a habit](./source/web-design/Mobile%20320x568%20(delete%20habit).svg)

> *The modal screen for removing a habit*