# Developing guidelines

All the info regarding developing of the program should go here.
Flowcharts, decisions, handy tools for testing etc.

## Client development

The repository contains a sample configuration file `client/configuration.ini.sample`, this should be copied to `client/configuration.ini` and values should be changed to suit your needs.

To run the client, execute `python3 client/src/main.py`.

If you have built the front-end, you can configure the back-end to serve the built files (client is not capable of hot-reloading, so if you are working on the front-end you might still want to use `yarn serve`).
In `configuration.ini`, set the `static-files-path` field to point to the built files relative to the `client/src/main.py` file (default location for dev build is `../../frontend/app/dist/).

### Mocking the TNC

```python
python3 client/test/kissWriter.py
```

This will set up a simple mocked TNC that will listen for connections on `localhost:3030` and continuously transmit randomly generated beacon data packets through KISS to a connected interface.

### Telemetry configuration

The configuration of the AX.25 payload structure is specified in a [kaitai](http://kaitai.io/#what-is-it) file (`.ksy`).

The configuration of the telemetry fields inside that structure, is specified in a json file. The client is able to download new versions of these files from the configured endpoints.
Both files are then overwritten to the configured path and the kaitai file is compiled into the `src/icp.py` file (overwriting the old one).

More information on the configuration files can be found in the [documentation](/doc/data_conf_spec.md).

### Kaitai compiler

For updating the telemetry configuration files to work, the [Kaitai Struct Compiler](http://kaitai.io/) must be downloaded.
The `kaitai-compiler-path` configuration parameter in the client configuration must point to the executable file.

Install Kaitai Struct Compiler
    # Import GPG key, if you never used any BinTray repos before
    sudo apt-key adv --keyserver hkp://pool.sks-keyservers.net --recv 379CE192D401AB61
    # Add stable repository
    echo "deb https://dl.bintray.com/kaitai-io/debian jessie main" | sudo tee /etc/apt/sources.list.d/kaitai.list
    # Update local apt repositories
    sudo apt update -y
    # Installl Kaitai struct compiler
    sudo apt install kaitai-struct-compiler -y
To compile the KSY files to certain directory
    kaitai-struct-compiler -t python -d ../src main_kaitai.ksy
OR compile and move them manually
    kaitai-struct-compiler -t python main_kaitai.ksy

## Front-end development

The front-end consists of the `app` React application and the `data-lib` React component library.

### data-lib

The library contains reusable components for displaying the telemetry data in a dynamic way configurable through the
[telemetry configuration](#telemetry-configuration) file.

The core component there is `SatelliteData.tsx` which gets decoded telemetry packets and telemetry configuration as props.
It renders the data charts and table.
The supported chart types currently are `line` and `enum`, which correspond to line charts and timeline charts.

### app

Contains components for configuration client, managing the TNC connection, showing current satellite location and timeframe
of next pass. Uses the `data-lib` to display the telemetry data on the dashboard.

The configuration page is rendered dynamically from the constraint values which are fetched from the client api.
The supported field types are `int`, `float`, `str`, `bool` and `select` (dropdown selection).
There are components for each field type available in the `ConfigurationFormFields` sub-folder.

## Testing

### Testing the client

The unit tests can be run with `python client/src/_unit_tests.py`.

The system tests can be run on unix systems with the `client/sys_test.sh` shell script.
It runs both the kissWriter and client for 7 seconds and then runs the checks in `client/src/_system_tests.py`.

### Testing the front-end

The front-end tests can be run after installing the front-end dependencies and running `yarn test` in the `/frontend` folder.
This runs the tests in both the `app` application and `data-lib` library.
