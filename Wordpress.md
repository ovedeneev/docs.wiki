List plugins

```
find wp-content/plugins/ -maxdepth 1 -type d | cut -d"/" -f3 | grep -v ^$ | wc -l
ls -lart wp-content/plugins/
```

Disable plugins by renaming directory
```
mv wp-content/plugins/ wp-content/.plugins/
mv wp-content/.plugins/ wp-content/plugins/
```

