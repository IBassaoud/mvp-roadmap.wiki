This page provides a step-by-step guide on how to get the MVP-Roadmap application up and running on your local machine for development and testing purposes.

## Prerequisites
Before you begin, ensure that you have the following installed on your machine:
1. **Node.js (v16.15.0 or above)**: Node.js is a JavaScript runtime built on Chrome's V8 JavaScript engine. You can download it [here](https://nodejs.org/en/download/).
2. **NPM (v9.6.5 or above)**: NPM is a package manager for Node.js packages, and comes bundled with Node.js. You can check its version by running npm -v in your terminal.
3. **Angular CLI (v14.2.11)**: The Angular CLI is a command-line interface tool that you use to initialize, develop, scaffold, and maintain Angular applications. You can install it by running `npm install -g @angular/cli@14.2.11` in your terminal.

## Installation
Follow these steps to get the application running on your machine:

1. Clone the repository:
```bash
git clone https://github.com/IBassaoud/mvp-roadmap.git
```
2. Navigate into the project directory:
```bash
cd mvp-roadmap
```
3. Install the dependencies:
```bash
npm install
```
If you encounter any errors during the installation process, you can try running the command with the `--legacy-peer-deps` flag to resolve any potential conflicts
```bash
npm install --legacy-peer-deps
```
This command will ensure that all the required dependencies are installed and any compatibility issues are addressed.

## Running the Application
Once the installation is complete, you can run the application on your local machine:

1. Start the application:
```bash
npm start
```
2. Open your browser and navigate to http://localhost:4200/. The application will automatically reload if you change any of the source files.

For further help on the Angular CLI, you can use ng help or check out the Angular CLI Overview and Command Reference [page](https://angular.io/cli).