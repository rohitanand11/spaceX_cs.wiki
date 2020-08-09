**# SpaceX_cs**


**## About SpaceX (Users point of view)**

* SpaceX is a webpage which displays all the missions and launch programs conducted by SpaceX organisation. The webpage contains the filters which are - filter by year, successful launch and successful landing. It webpage can be viewed on a mobile, tablet, desktop or larger screen and is responsive for every dimension of the screen.

**## About SpaceX (Technical point of view)**

* SpaceX webpage is created using React-js library. The project is created by using create-react-app. Among the dependency, it uses node-sass, react-router-dom. For the testing purpose, it also uses enzyme and enzyme-adapter-react-16 and jest for testing of the app. It uses a basic skeleton or boilerplate of HTML5 and CSS along with CSS files written along with the javascript component files.


**## Folder structure for the project (for the src folder):**

* Snapshot of the folder structure can be seen (inside src folder) at the link [folder structure](https://drive.google.com/drive/folders/1jSGzOYPKrLX8SfNDMWUqTaHr5hIyfQyZ).


**## Files naming:**

* Each component has a .js(javascript file) , and .module.scss(sassy scss file). Optionally, some of them also have .test.js (unit testing files).


**##Commands to be used -**

**For starting the webpage(for the development)-**
1. npm install
2. npm start

**For Running the tests -**
* npm run test (or npm test)


> > > 
**## Detailing of the components**

**index.js, index.scss**
* It is at the topmost level of the component tree. Index.js has an app component as its child and wraps it with root id.

**App.js, App.module.scss**
* App component contains all the other components.
* It has basically 4 main components. Header, Footer, Filter and DataContainer.
* Semantic tags have been used to improve the SEO of the page.

**Header component**
* Header component contains the Webpage name.

**Filter component**
* Contains the Filter options for rendering the data.

**DataContainer component**
* Contains card like individual units(DataCards) which shows the data that is fetched from the SpaceX API.
* It contains subcomponents - DataCard (for containing information of individual missions), ImageContainer(has the image for the data cards), Description (contains the description -missions ids, launch year, successful launch, successful landing).


**Footer Component**
* It has the name of the developer.




 

