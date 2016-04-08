![React Logo](http://res.cloudinary.com/hashnode/image/upload/v1455637506/static_imgs/mern/imgs/react.png)

We decided to build our front-end app using [React](https://facebook.github.io/react/). React allows us to take advantage of many best practices, such as code reuse, modularization, and the use of front-end build tools. Instead of creating our pages using Flask templates, we decided to take the client-side rendering approach. This is done by having our API return `index.html` *(An HTML page that acts as a shell for our React app. It depends upon `app.js`, a large JS file that contains all required modules, components, and logic)* for all requests except certain `/api` endpoints, and handling the client-side routing by using [react-router](https://github.com/reactjs/react-router/). Client-side rendering awards us a few advantages, but certainly has trade-offs.

###Goods

* **Cleaner API**: By separating rendering logic from the server, our API is suited to be consumed by multiple clients.
* **Speed**: Using client-side routing, we are able to change pages as quick as a *cheetah*. No HTTP requests are required for most pages, resulting in a simple DOM switch by React. When an API call is required, it is asynchronous, allowing us to change page state *(i.e. highlight on pager & table headers)* while waiting for a response.

###Bads
* **Initial Load Time**: While client rendered apps are swift once loaded, the initial load time of the enormous JS file and the time before the first content is created causes the page to seem sluggish in the first milliseconds.
* **SEO**: Because of the way that search engines index pages, it is sometimes difficult to index a client rendered app because the content is created after loading in the browser rather than existing as a document. While this doesn't really affect our app *(we're not after SEO ratings)*, it's a general downside.

*Google has recently explained that it loads pages in a headless browser before crawling to allow apps a chance to render.*

Ideally, we would create something called an *isomorphic* app, or an app that can run both client-side and server-side, allowing code to be shared across the two. React allows for this, but because our backend needed to be written in Python, we didn't use it.

###Tools Used: 
* **[React](https://facebook.github.io/react/)**: Our front-end framework.
* **[React-Router](https://github.com/reactjs/react-router/)**: A routing solution for React.
* **[Gulp](https://facebook.github.io/react/)**: Our task runner.
* **[Browserify](http://browserify.org/)**: A front-end module bundler.
* **[Babel](https://babeljs.io/)**: A JavaScript transpiler, allowing us to use ES6 & JSX syntax.