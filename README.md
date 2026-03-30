ddns v6 client using `ip mon`
### usage
* clone this to `/opt/ddns6/`
* token in `/etc/ddns6/cf.token`
    * `cf` is the systemd instance name
    * `chmod 600 ...`
* parameters in /etc/ddns6/cf.env
    ```
    PROVIDER=cloudflare
    IFACE=eth0
    HOST=example.com
    ZONE_ID=...
    RECORD_ID=...
    ```
    * get `ZONE_ID` from cloudflare console
    * use the `cflst` script to get `RECORD_ID`
* setup/start the service
    ```
    systemctl link /opt/ddns6/ddns6@.service
    systemctl enable --now ddns6@cf
    ```

### notes
* should be posix compatible, tested with dash
* some security measures
    * systemd DynamicUser
    * systemd LoadCredential
