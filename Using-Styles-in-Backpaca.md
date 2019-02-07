# Using Styles (SASS / CSS) in Backpaca

This document is a guide to writing Styles for Backpaca. It answers the question "where do I put my CSS?" It is a living document, which you may edit, but it also aims to be a definitive document. If you need to write code which contradicts this document, please update the document so others will be able to follow your lead.

## Global Styles

The file /frontend/src/sass/index.scss will be compiled and included in all pages. Please keep index.scss clean, containing only import statements. Please place all other CSS declarations into appropriate files within the /frontend/src/sass directory. The use of global styles doesn't require an import statement.

## Global Variables and Theming

The file /frontend/src/sass/global_theme.scss contains variables for use in other scss files, for consistency across the site. Import this file into every scss file you create, as this will allow you to access these variables. This is the only file that should contain raw colors or breakpoints defined by pixel values.

## React style SASS imports

You can make SASS styles available to a component via an include statement, such as: include './scratcher.scss';

To apply the style to your component, give the component a className which corresponds to a class declaration within the less file. Please store component specific styles in a LESS file in the same directory as the component.

## Naming conventions

Whenever creating a class for use in a component, please prefix the class with the component name, such as "scratcher_title". This will prevent conflicts between multiple components separately defining title classes. (This doesn't preclude the use of a global title class within multiple components, which would be defined in the global SASS folder).

Sub components names formed from multiple words should be joined with a hyphen, like this: scratcher_full-map

All class names should be lowercase.

## Semantic UI components

Semantic UI components have names that mirror HTML elements, creating the possibility for confusion. For example, the Semantic UI component "Form" will render as: `<form class="ui form">`

In this case, using "Form" as a CSS selector will select all html forms. To select just Semantic UI elements, and not regular HTML forms, use the selector ".ui.form" - as a general rule, avoid situations where this would be necessary.