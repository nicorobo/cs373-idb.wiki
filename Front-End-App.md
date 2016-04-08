![React Logo](http://res.cloudinary.com/hashnode/image/upload/v1455637506/static_imgs/mern/imgs/react.png)

We decided to build our front-end app using [React](https://facebook.github.io/react/). React allows us to take advantage of many best practices, such as code reuse, modularization, and the use of front-end build tools. Instead of creating our pages using Flask templates, we decided to take the client-side rendering approach. This is done by having our API return `index.html` *(An HTML page that acts as a shell for our React app. It depends upon `app.js`, a large JS file that contains all required modules, components, and logic)* for all requests except certain `/api` endpoints, and handling the client-side routing by using [react-router](https://github.com/reactjs/react-router/). Client-side rendering awards us a few advantages: 

* **Cleaner API**: By separating rendering logic from the server, our API is suited to be consumed by multiple clients.

###Tools Used: 
* **[React](https://facebook.github.io/react/)**: Our front-end framework.
* **[React-Router](https://github.com/reactjs/react-router/)**: A routing solution for React.
* **[Gulp](https://facebook.github.io/react/)**: Our task runner.
* **[Browserify](http://browserify.org/)**: A front-end module bundler.
* **[Babel](https://babeljs.io/)**: A JavaScript transpiler, allowing us to use ES6 & JSX syntax.