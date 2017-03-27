# Jenkins host configuration (Ubuntu 14.04)

## General installations

sudo apt-get update
sudo apt-get install git

### Jenkins Installation and configuration

1. Follow instruction using [link](https://www.rosehosting.com/blog/install-jenkins-on-an-ubuntu-14-04-vps/) to install Jenkins on Ubuntu
2. Create user that will be used as admin in Jenkins (user: Admin, password: admin)
3. Create other required users
4. Configure Gmail email service in Jenkins using [link](https://wiki.jenkins-ci.org/display/JENKINS/GMail)

## Allure installation and configuration

1. Install 'Allure Jenkins Plugin' in Jenkins
2. Configure it using [link](http://wiki.qatools.ru/display/AL/Allure+Jenkins+Plugin)
3. Add `JAVA_ARGS="\"-Dhudson.model.DirectoryBrowserSupport.CSP=default-src 'self'; script-src 'self' 'unsafe-inline' 'unsafe-eval'; style-src 'self' 'unsafe-inline';\""` to the /etc/default/jenkins config file
4. Restart jenkins: `sudo service jenkins stop`, `sudo service jenkins start`

### Configuring lighttpd WEB server

1. Install lighttpd using `sudo apt-get install lighttpd`
2. Web server file configuration to be put to /etc/lighttpd/lighttpd.conf:   
`server.modules = (
        "mod_access",
        "mod_alias",
        "mod_compress",
        "mod_redirect",
#       "mod_rewrite",
)
server.document-root        = "/var/lib/jenkins/jobs/"
server.upload-dirs          = ( "/var/cache/lighttpd/uploads" )
server.errorlog             = "/var/log/lighttpd/error.log"
server.pid-file             = "/var/run/lighttpd.pid"
server.username             = "www-data"
server.groupname            = "www-data"
server.port                 = 3000
index-file.names            = ( "index.php", "index.html", "index.lighttpd.html" )
url.access-deny             = ( "~", ".inc" )
static-file.exclude-extensions = ( ".php", ".pl", ".fcgi" )
compress.cache-dir          = "/var/cache/lighttpd/compress/"
compress.filetype           = ( "application/javascript", "text/css", "text/html", "text/plain" )
# default listening port for IPv6 falls back to the IPv4 port
## Use ipv6 if available
#include_shell "/usr/share/lighttpd/use-ipv6.pl " + server.port
#include_shell "/usr/share/lighttpd/create-mime.assign.pl"
include_shell "/usr/share/lighttpd/include-conf-enabled.pl"
mimetype.assign = (
  ".html" => "text/html",
  ".txt" => "text/plain",
  ".jpg" => "image/jpeg",
  ".png" => "image/png",
  ".har" => "text/plain"
)`