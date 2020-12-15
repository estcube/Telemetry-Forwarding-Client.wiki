# Notes

## Missing pieces / future features

* The ax_listener doesn't do FCS checking.
* The frontend doesn't display the satellite position, next pass times, etc. if there is no internet connection or n2yo is down.
* If there is no internet connection or the SIDS endpoint is unreachable, the packets received in that timeframe are never relayed.
* With some work, the client could be made to listen to multiple TNCs at once, for different satellites, or listen to one TNC for multiple satellite configurations.
** The `tnc_pool` was made to support managing multiple tnc connections running on different (Python) threads.
** Currently, the `tnc_pool` has a function that builds the default TNCConnection. An interface needs to be added to allow adding and removing connections (which needs to be persisted into a configuration).
** Each connection will most likely need their own instances of listeners like `sids_relay` and `ax_listener`.