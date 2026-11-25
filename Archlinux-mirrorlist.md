Tip for [archlinux](https://archlinux.org/) users to extract top 10 `https` mirrors out of default `/etc/pacman.d/mirrorlist`

```
grep 'Server =' /etc/pacman.d/mirrorlist.pacnew \
| sed '/http:\/\//d; s/\$repo/core/; s/\$arch/x86_64\/core.db/' \
| cut -d ' ' -f 3 \
| getparty --mirror.top 10 --mirror.doget 64 --mirror.pass 3 --mirror.no-warn -m - \
| cut -d ' ' -f 4 \
| sed 's/core/\$repo/; s/x86_64.*$/\$arch/; s/^/Server = /' \
| tee mirrorlist
```
If you know better solution or can improve above one, please share.