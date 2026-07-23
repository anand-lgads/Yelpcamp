# YelpCamp

Yelpcamp is a fully functional Node.js web app. 

This is a camping ground website which lists the different campgrounds all over the world.
With yelpcamp, one can create and view data related to campgrounds.
The app has authentication feature, one can create/edit campgrounds he/she added, add/edit comments etc.

## Steps to Run

### Prerequisites

- Docker Desktop installed and running.

### Run the Application

Clone the repository and navigate to the project directory:

```bash
git clone <repository-url>
cd Yelpcamp
```

Build and start the application:

```bash
docker compose up --build
```

Once the containers are running, open your browser and visit:

```
http://localhost:3000
```

The application will automatically connect to MongoDB and start the server.

Run the following command in the project directory:
- [docker compose up --build] - Make sure the docker client is running on your PC - Visit localhost:3000 to check out the simple website

<h2>Built With</h2>

- [Node.js](https://nodejs.org) - Node.js® is a JavaScript runtime built on Chrome's V8 JavaScript engine.
- [express](https://expressjs.com//) - Fast, unopinionated, minimalist web framework for Node.js
- [MongoDB](https://www.mongodb.com/) - The database for
  modern applications
- [Mongoose](https://mongoosejs.com/) - Elegant MongoDB object modeling for Node.js
- [ejs](https://ejs.co/) - Embedded JavaScript templating
