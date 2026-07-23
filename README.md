# YelpCamp

Yelpcamp is a fully functional Node.js web app. 

This is a camping ground website which lists the different campgrounds all over the world.
With yelpcamp, one can create and view data related to campgrounds.
The app has authentication feature, one can create/edit campgrounds he/she added, add/edit comments etc.

## 📸 Application Screenshots

### Dashboard

![Dashboard](screenshots/yelp1.jpg)

---

### All Campgrounds

![Load Planner](screenshots/yelp2.jpg)

---

### Campground

![Optimization Result](screenshots/yelp3.jpg)

---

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

<h2>Built With</h2>

- [Node.js](https://nodejs.org) - Node.js® is a JavaScript runtime built on Chrome's V8 JavaScript engine.
- [express](https://expressjs.com//) - Fast, unopinionated, minimalist web framework for Node.js
- [MongoDB](https://www.mongodb.com/) - The database for
  modern applications
- [Mongoose](https://mongoosejs.com/) - Elegant MongoDB object modeling for Node.js
- [ejs](https://ejs.co/) - Embedded JavaScript templating
