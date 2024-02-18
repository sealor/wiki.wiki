# Usage

```shell
# delete zram device
zramctl -r /dev/zram0

# create new zram swap device with 128 MiB
zramctl -f -s 128M -a zstd
mkswap /dev/zram0
swapon /dev/zram0
```

# Performance test

`zram-perf-test.sh`
```bash
#!/usr/bin/env bash

SIZE=128

copy() {
  dd if=/dev/zram0 of=/dev/zram1 2>&1 | tail -n1
}

stat() {
  STAT=$(zramctl -o ALGORITHM,DATA,COMPR /dev/zram0)
  paste -sd" " <(paste -d" " <(echo "$STAT" | head -n1 | tr -s ' ' '\n') <(echo "$STAT" | tail -n1 | tr -s ' ' '\n') | tr ' ' =)
}

for ALG in lzo-rle lz4 zstd; do
zramctl -r /dev/zram* >/dev/null
zramctl --find --size ${SIZE}M --algorithm $ALG >/dev/null
zramctl --find --size ${SIZE}M --algorithm $ALG >/dev/null

echo --- $ALG ---
echo SEMI-RANDOM
cat /dev/urandom | tr QAYWSXEDCRFVTGB aaasssdddfffggg | tr -cd asdfg | head -c $(($SIZE*1024*1024)) >/dev/zram0
#cat /dev/urandom | tr ASDFG asdfg | tr -cd asdfg | head -c $(($SIZE*1024*1024)) >/dev/zram0
stat
copy
echo
echo ZEROS
cat /dev/zero | head -c $(($SIZE*1024*1024)) >/dev/zram0
stat
copy
echo
echo URANDOM
cat /dev/urandom | head -c $(($SIZE*1024*1024)) >/dev/zram0
stat
copy
echo
done
```

## ThinkPad E580

```
$ time sudo ./zram-perf-test.sh 
--- lzo-rle ---
SEMI-RANDOM
ALGORITHM=lzo-rle DATA=128M COMPR=75,1M
134217728 Bytes (134 MB, 128 MiB) kopiert, 2,01018 s, 66,8 MB/s

ZEROS
ALGORITHM=lzo-rle DATA=128M COMPR=0B
134217728 Bytes (134 MB, 128 MiB) kopiert, 1,30648 s, 103 MB/s

URANDOM
ALGORITHM=lzo-rle DATA=128M COMPR=128M
134217728 Bytes (134 MB, 128 MiB) kopiert, 1,19345 s, 112 MB/s

--- lz4 ---
SEMI-RANDOM
ALGORITHM=lz4 DATA=128M COMPR=94M
134217728 Bytes (134 MB, 128 MiB) kopiert, 1,88816 s, 71,1 MB/s

ZEROS
ALGORITHM=lz4 DATA=128M COMPR=0B
134217728 Bytes (134 MB, 128 MiB) kopiert, 1,25511 s, 107 MB/s

URANDOM
ALGORITHM=lz4 DATA=128M COMPR=128M
134217728 Bytes (134 MB, 128 MiB) kopiert, 1,21335 s, 111 MB/s

--- zstd ---
SEMI-RANDOM
ALGORITHM=zstd DATA=128M COMPR=46,1M
134217728 Bytes (134 MB, 128 MiB) kopiert, 3,69963 s, 36,3 MB/s

ZEROS
ALGORITHM=zstd DATA=128M COMPR=0B
134217728 Bytes (134 MB, 128 MiB) kopiert, 1,61765 s, 83,0 MB/s

URANDOM
ALGORITHM=zstd DATA=128M COMPR=128M
134217728 Bytes (134 MB, 128 MiB) kopiert, 1,52126 s, 88,2 MB/s


real	0m49,504s
user	0m0,015s
sys	0m0,022s
```

## Raspberry Pi 3B+

```
$ time sudo ./zram-perf-test.sh 
--- lzo-rle ---
SEMI-RANDOM
ALGORITHM=lzo-rle DATA=128M COMPR=75,1M
134217728 Bytes (134 MB, 128 MiB) kopiert, 7,91961 s, 16,9 MB/s

ZEROS
ALGORITHM=lzo-rle DATA=128M COMPR=0B
134217728 Bytes (134 MB, 128 MiB) kopiert, 6,90444 s, 19,4 MB/s

URANDOM
ALGORITHM=lzo-rle DATA=128M COMPR=128M
134217728 Bytes (134 MB, 128 MiB) kopiert, 5,4145 s, 24,8 MB/s

--- lz4 ---
SEMI-RANDOM
ALGORITHM=lz4 DATA=128M COMPR=94M
134217728 Bytes (134 MB, 128 MiB) kopiert, 7,67368 s, 17,5 MB/s

ZEROS
ALGORITHM=lz4 DATA=128M COMPR=0B
134217728 Bytes (134 MB, 128 MiB) kopiert, 7,24475 s, 18,5 MB/s

URANDOM
ALGORITHM=lz4 DATA=128M COMPR=128M
134217728 Bytes (134 MB, 128 MiB) kopiert, 5,1209 s, 26,2 MB/s

--- zstd ---
SEMI-RANDOM
ALGORITHM=zstd DATA=128M COMPR=45,8M
134217728 Bytes (134 MB, 128 MiB) kopiert, 29,7053 s, 4,5 MB/s

ZEROS
ALGORITHM=zstd DATA=128M COMPR=0B
134217728 Bytes (134 MB, 128 MiB) kopiert, 9,94212 s, 13,5 MB/s

URANDOM
ALGORITHM=zstd DATA=128M COMPR=128M
134217728 Bytes (134 MB, 128 MiB) kopiert, 11,1795 s, 12,0 MB/s


real	4m55,931s
user	0m0,017s
sys	0m0,039s
```