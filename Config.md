# **Configure instant access BYO MSDP**

**Key notes**

1. Ensure that the /mnt folder on the storage server is not directly mounted by any mount points. Mount points should be mounted to its subfolders
   
2. Storage server is alrady configured 
   
3. ( VT-X feature in CPU) Confirm nested virtualization is enabled, Any response other than 0 confirms that nested virtualization is enabled.

#grep -cw vmx /proc/cpuinfo

**Tune Kernal Parameter**

    grep -i vm.max_map_count /etc/sysctl.conf

    add vm.max_map_count=262144

    reload #sysctl -p

    verify #cat /proc/sys/vm/max_map_count

**Install PKG and enable services**

    yum install python3
    yum install nfs-utils -y
    yum install samba samba-common samba-winbind samba-winbind-clients samba-winbind-modules -y 

    systemctl start nfs-server.service
    systemctl enable nfs-server.service
    systemctl enable smb.service

    Grant permission to SMB share 

    setsebool -P samba_export_all_rw on
    setsebool -P samba_export_all_ro on

**Configure NGNIX** 

    yum search rh-nginx
    yum install nginx

    systemctl start nginx.service
    systemctl enable nginx.service

    update NGINX configuration 

    cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.orig.bkp

    vi /etc/nginx/nginx.conf

	http {
    include /etc/nginx/default.d/*.conf;
    # Other directives...
    }

    systemctl restart nginx.service

 **More PKG** 


    yum install policycoreutils

    yum install policycoreutils-python

**allow SELinux**

    semanage port -a -t http_port_t -p tcp 10087
    setsebool -P httpd_can_network_connect 1

    semanage permissive -a logrotate_t
    setsebool -P samba_export_all_rw=1

**Install Docker** 

    yum install yum-utils

    yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

    yum install docker-ce docker-ce-cli containerd.io

    or
    yum install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

    **if repo is not accessible download them and install manually**

    systemctl start docker.service
    systemctl enable docker.service

**Script** 

    /usr/openv/pdde/vpfs/bin/ia_byo_precheck.sh

    /usr/openv/pdde/vpfs/bin/vpfs_config.sh --configure_byo

    /usr/openv/pdde/vpfs/bin/nb_admin_tasks --get_self_cert

## Important steps to follow after above configuration completed successfully 

Note: After creating cloud storage unit,
execute below commands on storage server:

    Add below content in  /etc/msdp-release file
 
            universal-share-object-store = 1
            instant-access-object-store = 1
 
2. Execute below commands: Edit storage server hostname in below commands
    
        /usr/openv/netbackup/bin/admincmd/nbdevconfig -getconfig -stype PureDisk -storage_server <STORAGE-SERVER-HOSTNAME> > /tmp/flags
        
        /usr/openv/netbackup/bin/admincmd/nbdevconfig -setconfig -stype PureDisk -storage_server <STORAGE-SERVER-HOSTNAME> -configlist /tmp/flags
 
 
3.  If Universal Share creation fails due to CloudCacheSize error then follow below steps on storage server:

        In /<path-of-storage>/etc/puredisk/vpfs_override_parameters.json  file, add below data: depending on the space available
        {
        "DataTransferManagementOptions": {
        "CloudCacheSize":50
        }
        }
 
        In /<path-of-storage>/etc/puredisk/vpfsd_config.json  file, edit below section
        "CloudCacheSize": 50
 Restart services:

                Execute below commands:
                    /usr/openv/netbackup/bin/bp.kill_all
                    /usr/openv/netbackup/bin/bp.start_all


## Tunning Parameter instant access 

WEBUI  Detection and reporting > Malware detection > Malware detection settings > Resource limits

	Resource type scan host: Number of scans per scan host. Default: 3, Minimum: 1, Maximum: 10
	Number of scans per storage server. Default: 20, Minimum: 1, Maximum: 50

**(optional)** 

    To change the number of scan instances by defult 1 to upto 4 start vpfsd instance if not adequate 

    Stop # /usr/openv/netbackup/bin/goodies/netbackup stop


    Modify the number of scan instances as follows:

    Change the value of numOfScanInstance parameter in the vpfsd_config.json file. The value must be an integer between 1 and 4.

    For example:

    #grep numOfInstance /msdp/vol1/etc/puredisk/vpfsd_config.json 
    #grep "numOfScanInstance" /msdp/vol1/etc/puredisk/vpfsd_config.json

    BYO (build-your-own): <storage path>/etc/puredisk/vpfsd_config.json

    NetBackup Appliance and NetBackup Flex Scale: /msdp/data/dp1/pdvol/etc/puredisk/vpfsd_config.json

    NetBackup Flex: /mnt/msdp/vol0/etc/puredisk/vpfsd_config.json

    Modify the number of vpfsd instances (numOfInstance), the value must be an integer between 2 and 16. Ensure that the value of numOfInstance is greater than numOfScanInstance.

    Start #/usr/openv/netbackup/bin/goodies/netbackup start
