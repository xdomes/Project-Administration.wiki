Triggered by email from Phil forwarded by Felimon:

> Felimon,
> Updates on your xdomes server (and possibly others) are broken because your still referencing deprectated docker repos. You'll need to follow the directions here to fix the issue:
> https://www.docker.com/blog/changes-dockerproject-org-apt-yum-repositories/

**TL;DR**

- docker repo updated as well as docker itself on xdomes.
- all services up and running.

----

The blog points to the regular install page for CentOS https://docs.docker.com/install/linux/docker-ce/centos/

The following steps according to that page plus some googling.

```
$ docker version
Client:
 Version:      17.05.0-ce
 API version:  1.29
 Go version:   go1.7.5
 Git commit:   89658be
 Built:        Thu May  4 22:06:25 2017
 OS/Arch:      linux/amd64

Server:
 Version:      17.05.0-ce
 API version:  1.29 (minimum version 1.12)
 Go version:   go1.7.5
 Git commit:   89658be
 Built:        Thu May  4 22:06:25 2017
 OS/Arch:      linux/amd64
 Experimental: false

$ docker-compose version
docker-compose version 1.25.4, build 8d51620a
docker-py version: 4.1.0
CPython version: 3.7.5
OpenSSL version: OpenSSL 1.1.0l  10 Sep 2019
```

----

```
$ yum list docker-ce --showduplicates | sort -r
https://yum.dockerproject.org/repo/main/centos/7/repodata/repomd.xml: [Errno 14] HTTPS Error 404 - Not Found
Trying other mirror.
To address this issue please refer to the below wiki article

https://wiki.centos.org/yum-errors

If above article doesn't help to resolve this issue please use https://bugs.centos.org/.



 One of the configured repositories failed (Docker Repository),
 and yum doesn't have enough cached data to continue. At this point the only
 safe thing yum can do is fail. There are a few ways to work "fix" this:

     1. Contact the upstream for the repository and get them to fix the problem.

     2. Reconfigure the baseurl/etc. for the repository, to point to a working
        upstream. This is most often useful if you are using a newer
        distribution release than is supported by the repository (and the
        packages for the previous distribution release still work).

     3. Run the command with the repository temporarily disabled
            yum --disablerepo=docker-main ...

     4. Disable the repository permanently, so yum won't use it by default. Yum
        will then just ignore the repository until you permanently enable it
        again or use --enablerepo for temporary usage:

            yum-config-manager --disable docker-main
        or
            subscription-manager repos --disable=docker-main

     5. Configure the failing repository to be skipped, if it is unavailable.
        Note that yum will try to contact the repo. when it runs most commands,
        so will have to try and fail each time (and thus. yum will be be much
        slower). If it is a very temporary problem though, this is often a nice
        compromise:

            yum-config-manager --save --setopt=docker-main.skip_if_unavailable=true

failure: repodata/repomd.xml from docker-main: [Errno 256] No more mirrors to try.
https://yum.dockerproject.org/repo/main/centos/7/repodata/repomd.xml: [Errno 14] HTTPS Error 404 - Not Found
2020-04-01 10:59:38,761 [WARNING] yum:31434:Dummy-1 @logutil.py:142 - logging already initialized
Cannot upload enabled repos report, is this client registered?
Uploading Enabled Repositories Report
              : product-id, search-disabled-repos, subscription-manager
Loading mirror speeds from cached hostfile
Loaded plugins: fastestmirror, langpacks, product-id, subscription-manager
Loaded plugins: enabled_repos_upload, fastestmirror, langpacks, package_upload,
```

----

```
$ yum repolist
Loaded plugins: enabled_repos_upload, fastestmirror, langpacks, package_upload, product-id, search-disabled-repos, subscription-manager
Loading mirror speeds from cached hostfile
TAMUCC_CentOS_CentOS_7_Extras_x86_64                                                                                                    | 2.1 kB  00:00:00
TAMUCC_CentOS_CentOS_7_FastTrack_x86_64                                                                                                 | 2.1 kB  00:00:00
TAMUCC_CentOS_CentOS_7_Updates_x86_64                                                                                                   | 2.1 kB  00:00:00
TAMUCC_CentOS_CentOS_7_x86_64                                                                                                           | 2.1 kB  00:00:00
TAMUCC_Extra_Packages_for_Enterprise_Linux_Extra_Packages_for_Enterprise_Linux_7_-_x86_64                                               | 2.4 kB  00:00:00
TAMUCC_TAMUCC_Local_Repository_TAMUCC_EL_7_x86_64                                                                                       | 2.1 kB  00:00:00
TAMUCC_TAMUCC_RHSat_Tools_for_CentOS_TAMUCC_RHSAT_Tools_EL_7_X86_64                                                                     | 2.1 kB  00:00:00
TAMUCC_xymon_xymon_el7                                                                                                                  | 2.1 kB  00:00:00
https://yum.dockerproject.org/repo/main/centos/7/repodata/repomd.xml: [Errno 14] HTTPS Error 404 - Not Found
Trying other mirror.
To address this issue please refer to the below wiki article

https://wiki.centos.org/yum-errors

If above article doesn't help to resolve this issue please use https://bugs.centos.org/.

TAMUCC_CentOS_CentOS_7_Extras_x86_64/primary                                                                                            | 500 kB  00:00:00
TAMUCC_CentOS_CentOS_7_Extras_x86_64                                                                                                                 1717/1717
TAMUCC_CentOS_CentOS_7_FastTrack_x86_64/primary                                                                                         |  98 kB  00:00:00
TAMUCC_CentOS_CentOS_7_FastTrack_x86_64                                                                                                                250/250
TAMUCC_CentOS_CentOS_7_Updates_x86_64/primary                                                                                           |  30 MB  00:00:00
TAMUCC_CentOS_CentOS_7_Updates_x86_64                                                                                                              14668/14668
TAMUCC_CentOS_CentOS_7_x86_64/primary                                                                                                   |  13 MB  00:00:00
TAMUCC_CentOS_CentOS_7_x86_64                                                                                                                      29927/29927
TAMUCC_Extra_Packages_for_Enterprise_Linux_Extra_Packages_for_Enterprise_Linux_7_-_x86_64/primary                                       | 4.5 MB  00:00:00
TAMUCC_Extra_Packages_for_Enterprise_Linux_Extra_Packages_for_Enterprise_Linux_7_-_x86_64                                                          13227/13227
TAMUCC_TAMUCC_Local_Repository_TAMUCC_EL_7_x86_64/primary                                                                               | 7.6 kB  00:00:00
TAMUCC_TAMUCC_Local_Repository_TAMUCC_EL_7_x86_64                                                                                                        31/31
TAMUCC_TAMUCC_RHSat_Tools_for_CentOS_TAMUCC_RHSAT_Tools_EL_7_X86_64/primary                                                             |  20 kB  00:00:00
TAMUCC_TAMUCC_RHSat_Tools_for_CentOS_TAMUCC_RHSAT_Tools_EL_7_X86_64                                                                                      65/65
TAMUCC_xymon_xymon_el7/primary                                                                                                          |  26 kB  00:00:00
TAMUCC_xymon_xymon_el7                                                                                                                                   98/98
https://yum.dockerproject.org/repo/main/centos/7/repodata/repomd.xml: [Errno 14] HTTPS Error 404 - Not Found
Trying other mirror.
repo id                                                                                           repo name                                              status
!TAMUCC_CentOS_CentOS_7_Extras_x86_64                                                             CentOS 7 Extras x86_64                                  1,717
!TAMUCC_CentOS_CentOS_7_FastTrack_x86_64                                                          CentOS 7 FastTrack x86_64                                 250
!TAMUCC_CentOS_CentOS_7_Updates_x86_64                                                            CentOS 7 Updates x86_64                                14,668
!TAMUCC_CentOS_CentOS_7_x86_64                                                                    CentOS 7 x86_64                                        29,927
!TAMUCC_Extra_Packages_for_Enterprise_Linux_Extra_Packages_for_Enterprise_Linux_7_-_x86_64        Extra Packages for Enterprise Linux 7 - x86_64         13,227
!TAMUCC_TAMUCC_Local_Repository_TAMUCC_EL_7_x86_64                                                TAMUCC EL 7 x86_64                                         31
!TAMUCC_TAMUCC_RHSat_Tools_for_CentOS_TAMUCC_RHSAT_Tools_EL_7_X86_64                              TAMUCC RHSAT Tools EL 7 X86_64                             65
!TAMUCC_xymon_xymon_el7                                                                           Xymon EL7                                                  98
docker-main                                                                                       Docker Repository                                           0
repolist: 59,983
Uploading Enabled Repositories Report
Loaded plugins: fastestmirror, langpacks, product-id, subscription-manager
2020-04-01 11:10:29,656 [WARNING] yum:32753:Dummy-1 @logutil.py:142 - logging already initialized
Cannot upload enabled repos report, is this client registered?
```

----

```
$ sudo yum-config-manager --disable docker-main
Loaded plugins: fastestmirror, langpacks, product-id, subscription-manager
====================================================================== repo: docker-main ======================================================================
[docker-main]
async = True
bandwidth = 0
base_persistdir = /var/lib/yum/repos/x86_64/7
baseurl = https://yum.dockerproject.org/repo/main/centos/7/
cache = 0
cachedir = /var/cache/yum/x86_64/7/docker-main
check_config_file_age = True
compare_providers_priority = 80
cost = 1000
deltarpm_metadata_percentage = 100
deltarpm_percentage =
enabled = 0
enablegroups = True
exclude =
failovermethod = priority
ftp_disable_epsv = False
gpgcadir = /var/lib/yum/repos/x86_64/7/docker-main/gpgcadir
gpgcakey =
gpgcheck = True
gpgdir = /var/lib/yum/repos/x86_64/7/docker-main/gpgdir
gpgkey = https://yum.dockerproject.org/gpg
hdrdir = /var/cache/yum/x86_64/7/docker-main/headers
http_caching = all
includepkgs =
ip_resolve =
keepalive = True
keepcache = False
mddownloadpolicy = sqlite
mdpolicy = group:small
mediaid =
metadata_expire = 21600
metadata_expire_filter = read-only:present
metalink =
minrate = 0
mirrorlist =
mirrorlist_expire = 86400
name = Docker Repository
old_base_cache_dir =
password =
persistdir = /var/lib/yum/repos/x86_64/7/docker-main
pkgdir = /var/cache/yum/x86_64/7/docker-main/packages
proxy = False
proxy_dict =
proxy_password =
proxy_username =
repo_gpgcheck = False
retries = 10
skip_if_unavailable = False
ssl_check_cert_permissions = True
sslcacert =
sslclientcert =
sslclientkey =
sslverify = True
throttle = 0
timeout = 30.0
ui_id = docker-main
ui_repoid_vars = releasever,
   basearch
username =
```

----


```
$ sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
[sudo] password for cruedavelasquez:
Loaded plugins: fastestmirror, langpacks, product-id, subscription-manager
adding repo from: https://download.docker.com/linux/centos/docker-ce.repo
grabbing file https://download.docker.com/linux/centos/docker-ce.repo to /etc/yum.repos.d/docker-ce.repo
repo saved to /etc/yum.repos.d/docker-ce.repo
```

----

```
$ yum list docker-ce --showduplicates | sort -r
2020-04-01 11:20:28,408 [WARNING] yum:1856:Dummy-1 @logutil.py:142 - logging already initialized
Cannot upload enabled repos report, is this client registered?
Uploading Enabled Repositories Report
              : product-id, search-disabled-repos, subscription-manager
Loading mirror speeds from cached hostfile
Loaded plugins: fastestmirror, langpacks, product-id, subscription-manager
Loaded plugins: enabled_repos_upload, fastestmirror, langpacks, package_upload,
docker-ce.x86_64            3:19.03.8-3.el7                     docker-ce-stable
docker-ce.x86_64            3:19.03.7-3.el7                     docker-ce-stable
docker-ce.x86_64            3:19.03.6-3.el7                     docker-ce-stable
docker-ce.x86_64            3:19.03.5-3.el7                     docker-ce-stable
docker-ce.x86_64            3:19.03.4-3.el7                     docker-ce-stable
docker-ce.x86_64            3:19.03.3-3.el7                     docker-ce-stable
docker-ce.x86_64            3:19.03.2-3.el7                     docker-ce-stable
docker-ce.x86_64            3:19.03.1-3.el7                     docker-ce-stable
docker-ce.x86_64            3:19.03.0-3.el7                     docker-ce-stable
docker-ce.x86_64            3:18.09.9-3.el7                     docker-ce-stable
docker-ce.x86_64            3:18.09.8-3.el7                     docker-ce-stable
docker-ce.x86_64            3:18.09.7-3.el7                     docker-ce-stable
docker-ce.x86_64            3:18.09.6-3.el7                     docker-ce-stable
docker-ce.x86_64            3:18.09.5-3.el7                     docker-ce-stable
docker-ce.x86_64            3:18.09.4-3.el7                     docker-ce-stable
docker-ce.x86_64            3:18.09.3-3.el7                     docker-ce-stable
docker-ce.x86_64            3:18.09.2-3.el7                     docker-ce-stable
docker-ce.x86_64            3:18.09.1-3.el7                     docker-ce-stable
docker-ce.x86_64            3:18.09.0-3.el7                     docker-ce-stable
docker-ce.x86_64            18.06.3.ce-3.el7                    docker-ce-stable
docker-ce.x86_64            18.06.2.ce-3.el7                    docker-ce-stable
docker-ce.x86_64            18.06.1.ce-3.el7                    docker-ce-stable
docker-ce.x86_64            18.06.0.ce-3.el7                    docker-ce-stable
docker-ce.x86_64            18.03.1.ce-1.el7.centos             docker-ce-stable
docker-ce.x86_64            18.03.0.ce-1.el7.centos             docker-ce-stable
docker-ce.x86_64            17.12.1.ce-1.el7.centos             docker-ce-stable
docker-ce.x86_64            17.12.0.ce-1.el7.centos             docker-ce-stable
docker-ce.x86_64            17.09.1.ce-1.el7.centos             docker-ce-stable
docker-ce.x86_64            17.09.0.ce-1.el7.centos             docker-ce-stable
docker-ce.x86_64            17.06.2.ce-1.el7.centos             docker-ce-stable
docker-ce.x86_64            17.06.1.ce-1.el7.centos             docker-ce-stable
docker-ce.x86_64            17.06.0.ce-1.el7.centos             docker-ce-stable
docker-ce.x86_64            17.03.3.ce-1.el7                    docker-ce-stable
docker-ce.x86_64            17.03.2.ce-1.el7.centos             docker-ce-stable
docker-ce.x86_64            17.03.1.ce-1.el7.centos             docker-ce-stable
docker-ce.x86_64            17.03.0.ce-1.el7.centos             docker-ce-stable
Available Packages
```

----

```
$ sudo yum update docker-ce
[sudo] password for cruedavelasquez:
Loaded plugins: enabled_repos_upload, fastestmirror, langpacks, package_upload, product-id, search-disabled-repos, subscription-manager
Loading mirror speeds from cached hostfile
TAMUCC_CentOS_CentOS_7_Extras_x86_64                                                                                                    | 2.1 kB  00:00:00
TAMUCC_CentOS_CentOS_7_FastTrack_x86_64                                                                                                 | 2.1 kB  00:00:00
TAMUCC_CentOS_CentOS_7_Updates_x86_64                                                                                                   | 2.1 kB  00:00:00
TAMUCC_CentOS_CentOS_7_x86_64                                                                                                           | 2.1 kB  00:00:00
TAMUCC_Extra_Packages_for_Enterprise_Linux_Extra_Packages_for_Enterprise_Linux_7_-_x86_64                                               | 2.4 kB  00:00:00
TAMUCC_TAMUCC_Local_Repository_TAMUCC_EL_7_x86_64                                                                                       | 2.1 kB  00:00:00
TAMUCC_TAMUCC_RHSat_Tools_for_CentOS_TAMUCC_RHSAT_Tools_EL_7_X86_64                                                                     | 2.1 kB  00:00:00
TAMUCC_xymon_xymon_el7                                                                                                                  | 2.1 kB  00:00:00
docker-ce-stable                                                                                                                        | 3.5 kB  00:00:00
(1/26): TAMUCC_CentOS_CentOS_7_Extras_x86_64/group                                                                                      |  124 B  00:00:00
(2/26): TAMUCC_CentOS_CentOS_7_Extras_x86_64/updateinfo                                                                                 | 1.5 kB  00:00:00
(3/26): TAMUCC_CentOS_CentOS_7_Extras_x86_64/primary                                                                                    | 500 kB  00:00:00
(4/26): TAMUCC_CentOS_CentOS_7_FastTrack_x86_64/group                                                                                   |  124 B  00:00:00
(5/26): TAMUCC_CentOS_CentOS_7_FastTrack_x86_64/updateinfo                                                                              | 8.4 kB  00:00:00
(6/26): TAMUCC_CentOS_CentOS_7_FastTrack_x86_64/primary                                                                                 |  98 kB  00:00:00
(7/26): TAMUCC_CentOS_CentOS_7_Updates_x86_64/group                                                                                     |  124 B  00:00:00
(8/26): TAMUCC_CentOS_CentOS_7_Updates_x86_64/updateinfo                                                                                | 1.1 MB  00:00:00
(9/26): TAMUCC_CentOS_CentOS_7_x86_64/group                                                                                             | 735 kB  00:00:00
(10/26): TAMUCC_CentOS_CentOS_7_Updates_x86_64/primary                                                                                  |  30 MB  00:00:00
(11/26): TAMUCC_CentOS_CentOS_7_x86_64/updateinfo                                                                                       | 1.5 MB  00:00:00
(12/26): TAMUCC_CentOS_CentOS_7_x86_64/primary                                                                                          |  13 MB  00:00:00
(13/26): TAMUCC_Extra_Packages_for_Enterprise_Linux_Extra_Packages_for_Enterprise_Linux_7_-_x86_64/updateinfo                           | 864 kB  00:00:00
(14/26): TAMUCC_Extra_Packages_for_Enterprise_Linux_Extra_Packages_for_Enterprise_Linux_7_-_x86_64/group                                | 372 kB  00:00:00
(15/26): TAMUCC_Extra_Packages_for_Enterprise_Linux_Extra_Packages_for_Enterprise_Linux_7_-_x86_64/primary                              | 4.5 MB  00:00:00
(16/26): TAMUCC_TAMUCC_Local_Repository_TAMUCC_EL_7_x86_64/group                                                                        |  124 B  00:00:00
(17/26): TAMUCC_TAMUCC_Local_Repository_TAMUCC_EL_7_x86_64/updateinfo                                                                   |   92 B  00:00:00
(18/26): TAMUCC_TAMUCC_Local_Repository_TAMUCC_EL_7_x86_64/primary                                                                      | 7.6 kB  00:00:00
(19/26): TAMUCC_TAMUCC_RHSat_Tools_for_CentOS_TAMUCC_RHSAT_Tools_EL_7_X86_64/updateinfo                                                 |   92 B  00:00:00
(20/26): TAMUCC_TAMUCC_RHSat_Tools_for_CentOS_TAMUCC_RHSAT_Tools_EL_7_X86_64/group                                                      |  806 B  00:00:00
(21/26): TAMUCC_TAMUCC_RHSat_Tools_for_CentOS_TAMUCC_RHSAT_Tools_EL_7_X86_64/primary                                                    |  20 kB  00:00:00
(22/26): TAMUCC_xymon_xymon_el7/updateinfo                                                                                              |   92 B  00:00:00
(23/26): TAMUCC_xymon_xymon_el7/group                                                                                                   |  124 B  00:00:00
(24/26): TAMUCC_xymon_xymon_el7/primary                                                                                                 |  26 kB  00:00:00
(25/26): docker-ce-stable/x86_64/primary_db                                                                                             |  41 kB  00:00:00
(26/26): docker-ce-stable/x86_64/updateinfo                                                                                             |   55 B  00:00:00
TAMUCC_CentOS_CentOS_7_Extras_x86_64                                                                                                                 1717/1717
TAMUCC_CentOS_CentOS_7_FastTrack_x86_64                                                                                                                250/250
TAMUCC_CentOS_CentOS_7_Updates_x86_64                                                                                                              14668/14668
TAMUCC_CentOS_CentOS_7_x86_64                                                                                                                      29927/29927
TAMUCC_Extra_Packages_for_Enterprise_Linux_Extra_Packages_for_Enterprise_Linux_7_-_x86_64                                                          13227/13227
TAMUCC_TAMUCC_Local_Repository_TAMUCC_EL_7_x86_64                                                                                                        31/31
TAMUCC_TAMUCC_RHSat_Tools_for_CentOS_TAMUCC_RHSAT_Tools_EL_7_X86_64                                                                                      65/65
TAMUCC_xymon_xymon_el7                                                                                                                                   98/98
Resolving Dependencies
--> Running transaction check
---> Package docker-ce.x86_64 3:19.03.8-3.el7 will be obsoleting
--> Processing Dependency: container-selinux >= 2:2.74 for package: 3:docker-ce-19.03.8-3.el7.x86_64
--> Processing Dependency: containerd.io >= 1.2.2-3 for package: 3:docker-ce-19.03.8-3.el7.x86_64
--> Processing Dependency: docker-ce-cli for package: 3:docker-ce-19.03.8-3.el7.x86_64
---> Package docker-engine.x86_64 0:17.05.0.ce-1.el7.centos will be obsoleted
---> Package docker-engine-selinux.noarch 0:17.05.0.ce-1.el7.centos will be obsoleted
--> Running transaction check
---> Package container-selinux.noarch 2:2.107-3.el7 will be installed
---> Package containerd.io.x86_64 0:1.2.13-3.1.el7 will be installed
---> Package docker-ce-cli.x86_64 1:19.03.8-3.el7 will be installed
--> Finished Dependency Resolution

Dependencies Resolved

===============================================================================================================================================================
 Package                             Arch                     Version                             Repository                                              Size
===============================================================================================================================================================
Installing:
 docker-ce                           x86_64                   3:19.03.8-3.el7                     docker-ce-stable                                        25 M
     replacing  docker-engine.x86_64 17.05.0.ce-1.el7.centos
     replacing  docker-engine-selinux.noarch 17.05.0.ce-1.el7.centos
Installing for dependencies:
 container-selinux                   noarch                   2:2.107-3.el7                       TAMUCC_CentOS_CentOS_7_Extras_x86_64                    39 k
 containerd.io                       x86_64                   1.2.13-3.1.el7                      docker-ce-stable                                        23 M
 docker-ce-cli                       x86_64                   1:19.03.8-3.el7                     docker-ce-stable                                        40 M

Transaction Summary
===============================================================================================================================================================
Install  1 Package (+3 Dependent packages)

Total download size: 87 M
Is this ok [y/d/N]: y
Downloading packages:
(1/4): container-selinux-2.107-3.el7.noarch.rpm                                                                                         |  39 kB  00:00:00
warning: /var/cache/yum/x86_64/7/docker-ce-stable/packages/containerd.io-1.2.13-3.1.el7.x86_64.rpm: Header V4 RSA/SHA512 Signature, key ID 621e9f35: NOKEY
Public key for containerd.io-1.2.13-3.1.el7.x86_64.rpm is not installed
(2/4): containerd.io-1.2.13-3.1.el7.x86_64.rpm                                                                                          |  23 MB  00:00:00
(3/4): docker-ce-19.03.8-3.el7.x86_64.rpm                                                                                               |  25 MB  00:00:00
(4/4): docker-ce-cli-19.03.8-3.el7.x86_64.rpm                                                                                           |  40 MB  00:00:00
---------------------------------------------------------------------------------------------------------------------------------------------------------------
Total                                                                                                                           83 MB/s |  87 MB  00:00:01
Retrieving key from https://download.docker.com/linux/centos/gpg
Importing GPG key 0x621E9F35:
 Userid     : "Docker Release (CE rpm) <docker@docker.com>"
 Fingerprint: 060a 61c5 1b55 8a7f 742b 77aa c52f eb6b 621e 9f35
 From       : https://download.docker.com/linux/centos/gpg
Is this ok [y/N]: y
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Installing : 2:container-selinux-2.107-3.el7.noarch                                                                                                      1/6
  Installing : containerd.io-1.2.13-3.1.el7.x86_64                                                                                                         2/6
  Installing : 1:docker-ce-cli-19.03.8-3.el7.x86_64                                                                                                        3/6
  Installing : 3:docker-ce-19.03.8-3.el7.x86_64                                                                                                            4/6
  Erasing    : docker-engine-17.05.0.ce-1.el7.centos.x86_64                                                                                                5/6
  Erasing    : docker-engine-selinux-17.05.0.ce-1.el7.centos.noarch                                                                                        6/6
Uploading Package Profile
Loaded plugins: fastestmirror, langpacks, product-id, subscription-manager
  Verifying  : 1:docker-ce-cli-19.03.8-3.el7.x86_64                                                                                                        1/6
  Verifying  : 2:container-selinux-2.107-3.el7.noarch                                                                                                      2/6
  Verifying  : containerd.io-1.2.13-3.1.el7.x86_64                                                                                                         3/6
  Verifying  : 3:docker-ce-19.03.8-3.el7.x86_64                                                                                                            4/6
  Verifying  : docker-engine-selinux-17.05.0.ce-1.el7.centos.noarch                                                                                        5/6
  Verifying  : docker-engine-17.05.0.ce-1.el7.centos.x86_64                                                                                                6/6

Installed:
  docker-ce.x86_64 3:19.03.8-3.el7

Dependency Installed:
  container-selinux.noarch 2:2.107-3.el7               containerd.io.x86_64 0:1.2.13-3.1.el7               docker-ce-cli.x86_64 1:19.03.8-3.el7

Replaced:
  docker-engine.x86_64 0:17.05.0.ce-1.el7.centos                             docker-engine-selinux.noarch 0:17.05.0.ce-1.el7.centos

Complete!
Uploading Enabled Repositories Report
Loaded plugins: fastestmirror, langpacks, product-id, subscription-manager
```

----

```
$ sudo systemctl enable docker.service
Created symlink from /etc/systemd/system/multi-user.target.wants/docker.service to /usr/lib/systemd/system/docker.service.

$ sudo systemctl start docker.service
```

----

```
$ docker version
Client: Docker Engine - Community
 Version:           19.03.8
 API version:       1.40
 Go version:        go1.12.17
 Git commit:        afacb8b
 Built:             Wed Mar 11 01:27:04 2020
 OS/Arch:           linux/amd64
 Experimental:      false

Server: Docker Engine - Community
 Engine:
  Version:          19.03.8
  API version:      1.40 (minimum version 1.12)
  Go version:       go1.12.17
  Git commit:       afacb8b
  Built:            Wed Mar 11 01:25:42 2020
  OS/Arch:          linux/amd64
  Experimental:     false
 containerd:
  Version:          1.2.13
  GitCommit:        7ad184331fa3e55e52b890ea95e65ba581ae3429
 runc:
  Version:          1.0.0-rc10
  GitCommit:        dc9208a3303feef5b3839f4323d9beb36df0a9dd
 docker-init:
  Version:          0.18.0
  GitCommit:        fec3683
```

----

```
$ docker ps
CONTAINER ID        IMAGE                    COMMAND                  CREATED             STATUS              PORTS                      NAMES
9c457fe70bf8        mmisw/orr:3.8.9          "catalina.sh run"        5 days ago          Up About a minute   0.0.0.0:39090->8080/tcp    mmisw-orr
97a8125c7352        mongo:3.4.24             "docker-entrypoint.s…"   5 days ago          Up About a minute   0.0.0.0:37017->27017/tcp   mmisw-mongo
0003c153fe20        franzinc/agraph:v6.1.1   "/bin/sh -c '/app/ag…"   7 days ago          Up About a minute   0.0.0.0:30035->10035/tcp   mmisw-agraph
7781b30f809f        mmisw/orr:3.8.9          "catalina.sh run"        3 weeks ago         Up About a minute   0.0.0.0:9090->8080/tcp     xdomes-orr
5c6f264ece8e        mongo:3.4.24             "docker-entrypoint.s…"   3 weeks ago         Up About a minute   0.0.0.0:27017->27017/tcp   xdomes-mongo
f8254ac26fa0        franzinc/agraph:v6.1.1   "/bin/sh -c '/app/ag…"   3 weeks ago         Up About a minute   0.0.0.0:10035->10035/tcp   xdomes-agraph
```