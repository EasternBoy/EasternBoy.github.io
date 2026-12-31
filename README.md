## Running locally

When you are initially working on your website, it is very useful to be able to preview the changes locally before pushing them to GitHub. To work locally you will need to:

1. Clone the repository and made updates as detailed above.
1. Make sure you have ruby-dev, bundler, and nodejs installed
    On MacOS the commands are:
    ```bash
    brew install ruby
    brew install node
    gem install bundler
    ```
1. Run `bundle install` to install ruby dependencies. 

1. Run `jekyll serve -l -H localhost` or `bundle exec jekyll serve -l -H localhost` (to use specific dependencies on your own local machine) to generate the HTML and serve it from `localhost:4000` the local server will automatically rebuild and refresh the pages on change.

You should now be able to access the website from `localhost:4000`.