# Oytun.org Repository

Welcome to the Oytun.org repository! This is the digital home for all the content featured on Oytun.org, a platform dedicated to exploring diverse topics, sparking curiosity, and fostering meaningful discussions.

## About Oytun.org

Oytun.org is a blog that aims to provide insightful reflections, engaging discussions, and thought-provoking content on a wide range of subjects. From technology and science to philosophy and psychology, our articles delve into various aspects of the human experience, inviting readers to explore and expand their horizons.

## Contents

In this repository, you'll find:

- **Articles**: The heart of Oytun.org, where thought-provoking content resides.
- **Images**: Visual assets used in articles and across the website.
- **Resources**: Additional materials, references, and links mentioned in articles.

## Contributing

For a local Ruby installation, configure Bundler to install dependencies inside
the project before running `bundle install`:

```sh
bundle config set --local path vendor/bundle
bundle install
```

This avoids writing to system gem directories. Bundler keeps this machine's
settings in `.bundle/config`, which is excluded from Git.

If Bundler tries to install the version recorded in `Gemfile.lock` and cannot
write to the system gem directory, use the Bundler already installed locally:

```sh
BUNDLE_VERSION=system bundle config set --local version system
bundle install
```

The dependency versions remain defined by `Gemfile.lock`. GitHub Pages continues
to use the locked Bundler version through `ruby/setup-ruby`.

We welcome contributions from the community! If you have an idea for an article or would like to suggest improvements, feel free to open an issue or submit a pull request. Let's collaborate and continue building a platform for knowledge sharing and exploration.

## Connect with Us

- **Website**: [Oytun.org](https://oytun.org)
- **Github**: [@oytunistrator](https://github.com/oytunistrator)

Thank you for visiting the Oytun.org repository. Happy exploring! 🚀
