## Relay of unrelayed packets

Packets that are not successfully relayed are stored in the database and mark as unrelayed. When a connection is restored, the unrelayed packets are automatically relayed.

![](https://user-images.githubusercontent.com/44271086/102235064-9ce60b00-3efa-11eb-9b3c-32dabb6b5355.PNG)

## Automatic updating of configuration files

On application startup, an updates checks for new versions for Grafana and Kaitai configurations. Versions are checked from a url that is configured in the configuration file. 