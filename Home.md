See the [Readme](https://github.com/vletroye/sspks/blob/master/README.md) file.

On the screenshot here under you can see an illustration of the following 'logo', available with my theme 'Beatificabytes':
- An **opened lock**  displayed on the icon of an unsigned packages. Clicking on that lock will sign the package if sspks was installed with my own SPK (MODS_SSPKS)
- **A camera** displayed on the icon of a package having snapshots. Clicking on that camera will display the snapshots.

![](https://github.com/vletroye/SynoPackages/blob/master/MODS%20Simple%20SPK%20Server/screen_1.png)

![](https://github.com/vletroye/SynoPackages/blob/master/MODS%20Simple%20SPK%20Server/screen_2.png)


NB: You need some of the following modules loaded in the PHP Profile used by nginx on your Synology (I don't remember which ones :D).
* curl
* gd
* mysqli
* openssl
* pdo_mysql
* phar
* sockets
* sysvmsg
* xmlrpc