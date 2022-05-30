To bundle all `*.csv` outputs into a tarball:
```
find /data/wastewater/results/ -name '[guelph|waterloo|western]*.csv' -type f -print0 | tar -czvf allcsv.tar.gz --null -T -
```