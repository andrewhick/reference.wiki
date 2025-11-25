This page covers how to set up a basic GitHub Pages site, and do things like redirects on it. This page already assumes you know the basics of using [Git](git).

In short, the steps are:

* create a site, by creating a username.github.io repository, then either
* add subfolders and pages to that repository
* OR create separate repositories which will deploy to your site

## Set up a new GitHub Pages site

Follow the GitHub guidance on [Creating a GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site).

Site setup in brief:

* Create a new repository for your username or organisation, for example `andrewhick / andrewhick.github.io`
* Create a readable webpage in the root directory, like a README.md or index.html file - this will appear as your homepage (for example, [andrewhick.github.io](https://andrewhick.github.io))
* Specify that you want to publish from the `main` branch - see [Configuring a publishing source for your GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

Then, under the default configuration, when you make changes to `main`, a GitHub Action will run to publish your page.

## Add folders and pages

You can then add folders and pages to your github.io repository. For example, if you add a subfolder called `pages` containing an `index.html` file, you can access it by going to /pages from your site homepage.

## Starting page

Here is a really basic index.html file you can use to start you off.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <title>Hello world!</title>
    <style>
      body { color: #333; font-family: "Helvetica Neue", Helvetica, Arial, sans-serif; padding: 40px; }
      a { color: #2b8cc4; }
      p { font-size: 1.4em; line-height: 1.5em; max-width: 66%; }
    </style>
  </head>
  <body>
    <nav><a href="../">Home</a></nav>
    <h1>Hello world!</h1>
    <p>
      Here is my GitHub Pages page.
    </p>
  </body>
</html>
```

## Deploy from a separate repository

TO DO

## Set up a redirect

TO DO

## Rename a repository and move the Pages address

There does not appear to be much documentation on how to do this.

TO DO