The `Error 502 - Bad Gateway` error has been a persistent issue, and been difficult to pin down a solution. While this isn't confirmed to be the final answer for this problem, an MMPM user has recommended the following:


> This can be fixed by disabling IPv6 on the raspberry for the used Interface, or for all Interfaces:
> Insert `net.ipv6.conf.all.disable_ipv6=1` or `net.ipv6.conf.<interface>.disable_ipv6=1` to `/etc/sysctl.conf` and `service procps reload` to `/etc/rc.local` right before `exit 0`.

See the original thread here: https://github.com/Bee-Mar/mmpm/issues/85#issuecomment-1028954742