[What is a use case?](https://www.geeksforgeeks.org/designing-use-cases-for-a-project/)

## Use Case Index

ID | Name | Primary Actor
--- | --- | ---
1 | [Create Alternatives](#create-alternatives) | User (Web Designer)
2 | [Compare Alternatives](#compare-alternatives) | User (Web Designer)
3 | [Merge Alternatives](#merge-alternatives) | User (Web Designer)
4 | [Cross Device View](#cross-device-view) | User (Web Designer)
5 | [Cross Device Edit](#cross-device-edit) | User (Web Designer)

## Use Case Model Diagram

![Mesh Use Case Model Diagram](https://drive.google.com/uc?export=view&id=1PTZEZPrvGQNRL5aF1b1oL2NCnTUUnJxk)

## Use Cases

### Create Alternatives

Brief Description
- Create a new alternative of selected canvas

Primary Actor
- User (Web Designer)

Trigger
- The user wants to explore different design choices on current working project

Pre-Conditions
- None

Main Flow
1. The user selects the page to branch
2. The user selects "Create Alternative"
3. The system replicates all elements on selected page onto new alternative
4. The system displays new alternative within the same view port of Mesh

Alternative Flow
- None

Post-Conditions
- The selected page has a new alternative

***

### Compare Alternatives

Brief Description
- Compares font and color from style palettes using multiple alternatives

Primary Actor
- User (Web Designer)

Trigger
- The user requests changing style of site

Pre-Conditions
- The user has set one or more style palettes
- The user has a current working master/copy open with one or more elements

Main Flow
1. The user tags section(s) of the page to style
2. The user selects a style from his/her style palette
3. The user applies the style to the tagged section(s)
4. The system updates the newly applied style
5. The user creates an alternative of the current page
6. The user selects a different style from his/her style palette
7. The user applies the style to the alternative copy’s tagged section(s)
8. The system updates the newly applied style
9. The system displays a side-by-side view of the alternatives

Alternative Flow

&nbsp; &nbsp; 2.1 The user imports existing style palette into project

&nbsp; &nbsp; 5.1 The user executes the Create New Alternative use case

Post-Conditions
- None

***

### Merge Alternatives

Brief Description
- Create new alternative through combination of elements from existing alternatives

Primary Actor
- User (Web Designer)

Trigger 
- A finalized design has been decided out of the branching alternatives

Pre-Conditions
- Project has at least two alternatives

Main Flow
1. The system displays all current (working) alternatives of a page in a single view
2. The system creates a new (finalized) alternative
3. The user selects an element from an (working) alternative
4. The user drags selected element out of (working) alternative
5. The user drops selected element into (finalized) alternative
6. If the new element overlaps with elements on (finalized) alternative <br/>
&nbsp; &nbsp; 6.1 The system prompts user to select which element to keep in (finalized) alternative
7. Else <br/>
&nbsp; &nbsp; 7.1 The system creates selected element on (finalized) alternative
7. The user repeats steps 3 - 5 until exit
8. The system discards (working) alternatives

Alternative Flow
- None

Post-Conditions
- Project has one (finalized) alternative

***

### Cross Device View

Brief Description
- View project in different device resolutions (view ports) within Mesh canvas

Primary Actor
- User (Web Designer)

Trigger
- Creating a 'Mobile First' responsive design

Pre-Conditions
- None

Main Flow
1. The user clicks on the "cross-device view" tool
2. If the system currently has multiple alternatives <br/>
&nbsp; &nbsp; 2.1 The system prompts the user to select the alternative to use
3. Else <br/>
&nbsp; &nbsp; 3.1 The system creates a new (mobile) alternative of selected (desktop) alternative
&nbsp; &nbsp; 3.2 The system shows side-by-side view of both (desktop and mobile) alternatives

Alternative Flow
- None

Post-Conditions
- The project has both desktop and mobile alternative

***

### Cross Device Edit

Brief Description
- Edit layout and styling for multiple view ports simultaneously

Primary Actor
- User (Web Designer)

Trigger
- The user adheres to 'Mobile First' design and needs to change layout 

Pre-Conditions
- The system must be in [Cross Device View](#cross-device-view)

Main Flow
1. The user selects an alternative from the [Cross Device View](#cross-device-view)
2. The user makes a change to layout OR style in selected (desktop or mobile) alternative
3. The system makes changes to the same element on the non-selected alternative
4. The system displays changes on the non-selected alternative

Alternative Flow

&nbsp; &nbsp; 2.1 The user selects "Mobile Only" in the Style Manager of the selected element

&nbsp; &nbsp; 2.2 The system does not propagate changes to the desktop alternative

Post-Conditions
- None
