# TL DR; How the VueJS Frontend is working and what did we change


***
## Lifecycle of the VueJS Frontend

- Installing `NPM` packages.  Usually with `yarn`
- Populate the `.env` file. 

     - This can be done with the example files provided in the env folder for either `production` or `development` environments. 

     - For rapid switching between environments or if you just want to write them once and then be able to set them easily, just write the files `.env.prod` and `.env.dev` and place them in the same `env` folder with the samples. After you are done writing the secrets and the rest of the variables, you can use commands `yarn set-env-prod` and `yarn set-env-dev` that simply copy your `.env.<environ>` file to overwrite the `.env` file at the root of the frontend project

- __Now you can *serve* the app__
- Start serving the app with `yarn serve`
* Note: `serve`-ing the frontend is not designed for production, i.e. it shares source maps and non minified code. In big lines, this command does: (what we know / reverse engineered)

   * This command starts the VueJS Frontend (with its respective nodeJS backend) with the help of the `vue-cli-service` which does a few more things because web is web and you need to compile `TS` code into `JS`.
   
     1. Compilation steps (that we know of / reverse engineered)
        - Vue cli stores somewhere the compiled `JS` and source maps.
        - It uses babel to polyfill `JS` code for older browsers. What polyfill is: [Polyfill](https://babeljs.io/docs/en/)
     
     2. After compilation, it starts preloading some settings, some of them are:
       - Sets environment variables. The precedence is:
           1. Command line argument environment variable
           2. Environment variable specified in `.env` file
           3. Previously set environment variables (similar to if you type `ENV_VAR=something` before you run anything)
           4. Maybe some shady defaults the Vue framework has? But not for everything of course

     3. Finally, the `TypeScript` code you wrote is being executed. Good luck!