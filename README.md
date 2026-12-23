# create-wasm-app

**An `npm init` template for kick starting a project that uses NPM packages containing Rust-generated WebAssembly and bundles them with Webpack.**

[![Build Status](https://github.com/patrickovm/create-wasm-app/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/patrickovm/create-wasm-app/actions/workflows/build.yml)
[![npm version](https://img.shields.io/npm/v/@patrickovm/create-wasm-app.svg)](https://www.npmjs.com/package/create-wasm-app)

## About

This template is designed for depending on NPM packages that contain
Rust-generated WebAssembly and using them to create a Website.

## 🚴 Usage

```sh
npx @patrickovm/create-wasm-app my-app
```

## 🔋 Batteries Included

* `.gitignore`: ignores `node_modules`
* `LICENSE-APACHE` and `LICENSE-MIT`: most Rust projects are licensed this way, so these are included for you
* `README.md`: the file you are reading now!
* `index.html`: a bare bones html document that includes the webpack bundle
* `index.js`: example js file with a comment showing how to import and use a wasm pkg
* `package.json` and `package-lock.json`:
  * pulls in devDependencies for using webpack:
    * [`webpack`](https://www.npmjs.com/package/webpack)
    * [`webpack-cli`](https://www.npmjs.com/package/webpack-cli)
    * [`webpack-dev-server`](https://www.npmjs.com/package/webpack-dev-server)
  * defines a `start` script to run `webpack-dev-server`
* `webpack.config.js`: configuration file for bundling your js with webpack

## License

Licensed under either of

* Apache License, Version 2.0, ([LICENSE-APACHE](LICENSE-APACHE) or <http://www.apache.org/licenses/LICENSE-2.0>)
* MIT license ([LICENSE-MIT](LICENSE-MIT) or <http://opensource.org/licenses/MIT>)

at your option.

### Contribution

Unless you explicitly state otherwise, any contribution intentionally
submitted for inclusion in the work by you, as defined in the Apache-2.0
license, shall be dual licensed as above, without any additional terms or
conditions.
