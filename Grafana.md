The frontend uses Grafana to display the telemetry data. A Grafana server has to run locally to display the data. The frontend is linked to the Grafana via a iframe. 

## Plugins used

* [Grafana sqlite datasource](https://github.com/estcube/grafana-sqlite-datasource)
* [Natel discrete panel](https://grafana.com/grafana/plugins/natel-discrete-panel)

## Customising

Grafana can be customised at `localhost:3000` (default location) and by logging in. The default username and password are both `admin`.