### uboot boot loader env
<pre><code>set ttyS0 /dev/ttyS0,115200,n,8,1
set openwrt run openwrt0 openwrt1 openwrt2 openwrt3 openwrt4 openwrt5 openwrt6 mtd openwrt7
set openwrt0 namedfree __tmp_reserved_bootloader
set openwrt1 nand read 500000 1150000 230000
set openwrt2 gunzip 0x500000 230000 0x2800000 0xf00000
set openwrt3 namedalloc my_initrd 200000 500000
set openwrt4 nand read 500000 1380000 200000
set openwrt5 bootoctlinux 2800000 panic=5 rw rd_name=my_initrd
set openwrt6 root=/dev/mtdblock5 mtdparts=cavium 
set mtd nand:2240k(kernel1),12800k(cramfs1),1664k(jffs2),1024k(nvram),2240k(kernel2),12800k(cramfs2)
set openwrt7 init=/bin/sh
saveenv
run openwrt </code></pre>

### busybox
<pre><code>Currently defined functions: (trimmed for scratch notes)
        [, [[, arp, arping, ash, awk, cat, catv, chattr, chmod,
        pivot_root, printenv, printf, ps, pwd, readprofile, reset,
        vi, vlock, wc, wget, which, xargs, zcat

printf '%x\n' wc -c *gz = 1635c7
printf '%x\n' wc -c *fs = 200000
initrd=0x500000,2M</code></pre>
