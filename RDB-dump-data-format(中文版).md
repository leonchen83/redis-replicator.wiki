# [E-BNF](https://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_form)表示  


```
RDB        =    'REDIS', $version, [AUX], {DBSELECT, [DBRESIZE], {RECORD}}, '0xFF', [$checksum]
RECORD     =    [EXPIRED], KEY, VALUE
DBSELECT   =    '0xFE', $length
AUX        =    {'0xFA', $string, $string}             (*rdb version 7引入*)
DBRESIZE   =    '0xFB', $length, $length               (*rdb version 7引入*)
EXPIRED    =    ('0xFD', $second) | ('0xFC', $millisecond)
KEY        =    $string
VALUE      =    $value-type, ( $string
                             | $list
                             | $set
                             | $zset
                             | $hash
                             | $zset2                  (*rdb version 8引入*)
                             | $module                 (*rdb version 8引入*)
                             | $module2                (*rdb version 8引入*)
                             | $hashzipmap
                             | $listziplist
                             | $setintset
                             | $zsetziplist
                             | $hashziplist
                             | $listquicklist)         (*rdb version 7引入*)
```

TODO