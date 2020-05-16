# Building the client from source

The telemetry client consists of two parts: the actual client and the frontend that shows you nice visual.
It is entirely possible to just work on one without ever builidng the other.
To start you need to clone the project into suitable directory by typing `git clone https://github.com/estcube/Telemetry-Forwarding-Client.git`.

## Client

The repository contains a sample configuration file `client/configuration.ini.sample`, this should be copied to `client/configuration.ini` and values should be changed to suit your needs.

To run the client, execute `python3 client/src/main.py`.

If you have built the front-end, you can configure the back-end to serve the built files (client is not capable of hot-reloading, so if you are working on the front-end you might still want to use `yarn serve`).
In `configuration.ini`, set the `static-files-path` field to point to the built files relative to the `client/src/main.py` file (default location for dev build is `../../frontend/app/dist/).

## Front-end

The front-end consists of the `app` React application and the `data-lib` React component library.
It requires the latest [yarn](https://yarnpkg.com/lang/en/docs/install/) and the latest [Node.js](https://nodejs.org/en/).

To install yarn, head to [yarn download page](https://yarnpkg.com/lang/en/docs/install/) and follow the instructions there.
To install Node.js, head to [Node.js download page](https://nodejs.org/en/) and follow the instructions there.

### Running the front-end locally

1. Open up your preferred terminal window.
2. Change directory into `frontend/`.
3. Install dependencies in `frontend/` by typing `yarn install`.
4. Wait until installation finishes.
5. Serve the application by typing `yarn serve`.
6. Wait until project is served.
7. To open the front-end, open up your preferred Web browser and go to `localhost:3000`.

### Building the front-end

Once you have installed the front-end dependencies (see previous section) you can build the front-end.
In the directory `frontend/`, run `yarn build`, to build the application front-end into `frontend/app/dist/`.
For building the front-end in production mode, use `yarn build:prod`.
