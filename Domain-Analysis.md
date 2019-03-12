### Introduction

Current web prototyping tools do not support designing in multi-faceted sequences and hinders the creative process of designers from exploring alternative styles and/or layouts which branch off a single page. The goal of the proposed software is to provide a platform for web designers to build a prototype while experimenting with different design elements using an alternative based system which links copies of page designs to the master copy, each alternative storing its own style and layouts, with the extended ability to merge into a single finalized alternative.

### Design Domain

Mesh targets the web design domain, defined as "the process of creation, with the intention of presenting the content on electronic web pages, which the end-users can access through the internet with the help of a web browser" ([Treefrog](https://www.treefrog.ca/what-is-web-design)). Web designers' important activities include: wire framing, visual design, user interaction, and hierarchy.

### User Definition

The users in the web design domain include web designers, web developers, UX/UI designers, or any individual who designs, develops, and creates web pages for the internet. 

### Problem Definition

As mentioned in the introduction, current prototyping tools only support a linear design workflow and do not allow designers to iterate on multiple similar designs concurrently. Such issues are present in the below scenarios:

Scenario | Description | Issue | Proposed Solution
--- | --- | --- | ---
1 | A web designer is finalizing the prototype for a website. The designer tries 2 different layouts where the logo of the company is the first item in body before the first paragraph or the second item | The designer can only commit to one layout of the page at a time, unable to compare the differences or impact of multiple layouts | The proposed tool will allow the designer to work on alternative web pages simultaneously and compare between them
2 | A web designer is tasked to overhaul a website's design. The designer first decides on a core theme consisting of a different font and primary color and needs to change every element in the prototype to match the proposed styles | The designer is currently manually changing styling on multiple elements per design overhaul instead of testing multiple themes or combining style elements of different colors | The proposed tool will provide a feature to allow the designer to store style elements, such as color and fonts, into a modular module and apply to the entire prototype through a tagging system
3 | A web designer is tasked to design a mobile version of a desktop website while keeping the current color scheme and content. The designer recreates all the content elements from the desktop site and begins rearranging them for the mobile view | As web development has evolved to exist on both the desktop and mobile, many sites must be redesigned to be suitable in layout. The current tools forces designers to create separate prototypes for either view ports with the same content | The proposed tool will support cross view port editing, to edit both the desktop and mobile version of the prototype, with real time changes reflected in the multi-view port view

### Functional Requirements

#### Feature list
- Web Page Alternative
- Style Palette
- Cross Device Design

#### Scenarios 
Feature | Task | Usage
--- | --- | ---
Web Page Alternative | Explore different web page layouts | The user can create multiple alternative web pages off a single page and display them within the same working window. The user can then make changes to individual alternatives without backtracking 
Style Palette | Overhaul site style | The user is able to use previous style elements like font or colors, and apply them to the entire site based on the corresponding tags with the content on the page
Cross Device Design | Create a mobile friendly layout to a website | The user is able to make changes to both the desktop and mobile version of the website simultaneously when adjusting elements on just one of the view ports, or set style rules to only apply to mobile version of the prototype

### Non-Functional Requirements

- The tool should be cross-platform, able to be installed on Windows, MacOS, or Linux systems
- The tool should be able to be function without an internet connection
- The tool should be able to store projects on the user's device