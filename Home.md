**Copyright 2018 Payal Joshi**

This web application aims to create a professional website for Mind Miracle which provides coaching classes for kids to learn abacus math.The goal of this project is to provide a coursera like platform for kids to learn abacus math at minimal cost. Currently, this application is a minimal viable product and I plan to continue working on this project so as to give its users a positive experience to its users.

The application uses Node.js's express framework as its basis. Nodemailer.js is used to trigger to send an email so as to notify an admin of the newly received enquiry. Other than this, socket.io is used to provide a very basic chatting functionality for students to interact with their tutors. However, since authorization and authetication is not added yet, there is no way to distinguish between the user roles when they are chatting. Other tha this, the project is based of of a bootstrap template to give it a more professional look.Handlebars is used as a view engine. Other than these, the application also supports a ```Google maps``` location feature as well as ```Facebook like``` button integration. 

**Build Instructions**:

1. To successfully build the web application, please install [Node.js](https://nodejs.org/en/download/).
2. Download/ Clone the project from the [git repository](https://github.com/payaljoshi0189/learn-abacus) to a directory of your choice.
3. Go to the directory that contains the downloaded code. Node.js by default comes with npm. Install the dependencies using the command ```npm install```. It will download all the dependencies as saved in package.json file.

**Running the application**

1. The application is deployed on the port 8000.
2. In a terminal, go to the project directory and run the command ```npm install```. Make sure that all the dependencies are downloaded successfully.
3. In the app.js, at line 63 and 64, in the user field, enter a valid gmail id, pass field should have a valid password associated with the account.
4. After installing the dependencies successfully, in the terminal window with the project directory as the current directory, run the command ```nodemon app.js``` .
5. To view the application, go to a browser (preferably google chrome), and open the [link](http://localhost:8000/views/index).

**Attributions**:

[Bootstrap template](https://startbootstrap.com/template-overviews/business-casual/)

All the images used in the project are licensed under CC (Creative Commons) License terms.
The link to license terms and conditions is attached in the code. Proper attributions are added as described in the License file at all the required places.

**Future Work**:

As discussed earlier, since at present this application is an MVP version of what I have envisioned, there is plenty scope to improve/ work on it. Here is list of possible future work:
1. Authorization and Authentication
2. Advanced Online Tutoring similar to coursera
3. Ability to upload/view video demos
4. Scalability (to handle chatting/email, etc)

**License**:

Learn abacus is licensed under MIT license. Please see the [license](https://github.com/payaljoshi0189/learn-abacus/blob/master/LICENSE) for more details.