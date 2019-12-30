The frontend is built using **React**, **Node** for the state management, **Webpack** to bundle the multi-file React application into a single file for production and compile JSX (with Babel).

The structure of the project is according to below:

## Components and Pages
Where all the components are stored. The list below shows the hierarchy of the components from left to right:

``App -> Header, Footer,  NavBar, Folder``

``Header -> header``

``Footer -> footer``

``NavBar -> about, gi, topic, subtopic``

``Folder -> folderContainer``

## User Interaction
The site has a main topics page, a subtopics page, an overview of the filtered standards and a final detailed view of the selected standard. The user accesses the web application opens on the 'Topics' allowing the user to navigate standards based on topic and subtopic and retrieve detailed information about the standard and a link to the official standard document.

The site will include a ‘Call To Action’ (CTA) for standards bodies and other relevant stakeholders who wish to support the continuing development of this project. The CTA will highlight that this is the first iteration of a tool and present some ideas for future development. 

## Deployment 
The site has been deployed on [Github Pages](https://pages.github.com/). See live version of the application [here](https://futurecitiescatapult.github.io/SynchroniCity-Mindmap/).

## Testing

Unit and shallow testing has been built into the application using the (Jest Framework)[https://jestjs.io/]. Using  watch mode with ```npm run test:watch``` and one open terminal tab to start the React application with npm start. 