## Troubleshooting

### Corrupt or incomplete `bower_components` packages

The npm cache may be corrupt.  In windows the cache is located in the users's `AppData/Roaming/bower`.  Even after deleting `bower_components`, `bower install` will use the npm cache before redownloading the packages.  If the cache is corrupted it needs to be cleaned:

```sh
bower cache clean
```