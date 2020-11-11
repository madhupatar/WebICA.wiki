WebICA is a simple web based interactive text chat application that facilitates the following:

One on one communication between two individuals (users).
Chat between many individuals(users) in a group chat setting.
WebICA has been built using the popular MERN (MongDB, Express, React and Node.js) technology stack.

This application was built in partial fulfillment of the course requirement for the Database Management Systems (CS5200) course at Khoury College, Northeastern University, Boston, conducted during Spring 2020.

Please see the design page for more information on the architecture and design of the project.

Details about how to use the functionalities available in the application can be found in the testing page.

See Authors page for details on contributors/ team members.

See the demo video on YouTube to see usage and features of the application.

Installation
Firstly, install mongo DB on you machine. You can find mongodb installer here. Also install node from here

Clone the repo and navigate to Server folder and run the following command npm install

Once the dependencies have been installed with the above command, we can start the server by running the following command node server.js

Now, go to the Client folder in the repo and run the following command npm install

Once the client dependencies have been installed, we need to point all the API calls to local. Open the project in an editor like visual studio code, atom, etc of your preference and find for text http://cs5200-sp2020-server.herokuapp.com/ and replace it with http://localhost:4000/ and save all the files. There should be about 33 such replacements being successful when performing this operation. (Sorry about not adding the link to a constant file and referencing it everywhere)

When done, we can run the client by running the following code. npm run start

We should be able to see a homepage being popped up on your default browser running on the location localhost:3000 by default.
