Tip for [archlinux](https://archlinux.org/) users to extract top 10 `https` mirrors out of default `/etc/pacman.d/mirrorlist`

```
grep 'Server =' /etc/pacman.d/mirrorlist \
| sed '/http:\/\//d; s/\$repo/core/g; s/\$arch/x86_64\/core.db/g' \
| cut -d ' ' -f 3 \
| getparty --mirror.top 10 --mirror.doget 64 --mirror.pass 3 --mirror.no-warn -m - \
| sed 's/core/\$repo/g; s/x86_64.*$/\$arch/g' \
| cut -d ' ' -f 4
```
If you know better solution or can improve above one, please share.