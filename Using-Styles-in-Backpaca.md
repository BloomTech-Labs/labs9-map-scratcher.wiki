# Using Styles (LESS / CSS) in Backpaca

This document is a guide to writing Styles for Backpaca. It answers the question "where do I put my CSS?" It is a living document, which you may edit, but it also aims to be a definitive document. If you need to write code which contradicts this document, please update the document so others will be able to follow your lead.

## Dependencies

@zeit/next-less has been added as a dependency to allow React style CSS imports, and to handle LESS compilation. Basic documentation can be found at NPM: https://www.npmjs.com/package/@zeit/next-less

If you can find full documentation from Zeit, please add the link here.

## Global Styles

The file /frontend/less/index.less will be compiled and included in all pages, via the _app.js page component. Please keep index.less clean, containing only import statements. Please place all other CSS declarations into appropriate files within the /frontend/less directory. The use of global styles doesn't require an import statement.

## React style LESS imports

You can make LESS styles available to a component via an include statement, such as: include './scratcher.less';

To apply the style to your component, give the component a className which corresponds to a class declaration within the less file. Please store component specific styles in a LESS file in the same directory as the component.

## Naming conventions

Whenever creating a class for use in a component, please prefix the class with the component name, such as "scratcher_title". This will prevent conflicts between multiple components separately defining title classes. (This doesn't preclude the use of a global title class within multiple components, which would be defined in the global LESS folder).

Sub components names formed from multiple words should be joined with a hyphen, like this: scratcher_full-map

All class names should be lowercase.

## Semantic UI components

Semantic UI components have names that mirror HTML elements, creating the possibility for confusion. For example, the Semantic UI component "Form" will render as: `<form class="ui form">`

In this case, using "Form" as a CSS selector will select all html forms. To select just Semantic UI elements, and not regular HTML forms, use the selector ".ui.form" - as a general rule, avoid situations where this would be necessary.