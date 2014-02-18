New Features of the Admin Server under construction:

* Configuration from multiple sources (TDM or file based config)
* Additional validation and workflow support
* Support for File Server vs S3 storage
* Configuration of menu options (show/hide)

## Configuration
Create /var/lib/obanyc/config.json
```
{
        "oba": {
                "env": "local",
                "config": "local"
        },
        "config":
 [
 {"component": "admin", "key": "useTdm", "value": "false"},
 {"component": "admin", "key": "bundleStagingDir", "value": "/var/lib/obanyc/bundles/staged"},
 {"component": "admin", "key": "showApiKey", "value": "true"},
 {"component": "admin", "key": "showManageUsers", "value": "false"},
 {"component": "admin", "key": "showBundleUtil", "value": "true"},
 {"component": "admin", "key": "showVehicleStatus", "value": "false"},
 {"component": "admin", "key": "showUpdateConfig", "value": "false"},
 {"component": "admin", "key": "showQrCode", "value": "false"}
 ]
}
```

