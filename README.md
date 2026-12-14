# Sudoku Web app

Goal of this project was to prepare frontend only application for playing and
solving sudoku puzzles. The application therefore can be easily distributed to
end users without need of maintaining sever, or with minimal servers requirements
that serve only static files.

## Used technologies

My personal goal, that inspired me to continue with this project was goal of learning 
purescript language. Unfortunately, purescript compiled to java script is a too slow 
tool for such task, therefore I prepared web assembly module that will perform the 
heavy lifting of soling sudoku puzzles. 

## How to run this application

In order to run to run this app you first need to install node.js package together 
with npm package manager. You also need Rust and `wasm-pack` to build its
WebAssembly dependency. From the repository root, enter:
* `cd wasm && wasm-pack build --target=web && cd ..` - to generate the WebAssembly package
* `npm install` - for installing dependencies
* `npm run build-all` - to build all code

If you want you can serve the app locally using `npm run serve`

You can also build android application based on this project, providing you have installed 
Android SDK. In order to achieve that you should enter:
* `npm run add-android` - to prepare android dependencies 
* `npm run build-cordova` - to build application

## GitHub Pages

The GitHub Actions workflow builds and deploys the site to
https://marek-bauer.github.io/Sudoku-Web/. In the repository settings, set
**Pages → Build and deployment → Source** to **GitHub Actions**.

The Pages build uses the `/Sudoku-Web/` base path. To build it locally, first
run `wasm-pack build --target=web` from the `wasm/` directory, then run
`npm install` and `npm run build-pages` from the repository root.