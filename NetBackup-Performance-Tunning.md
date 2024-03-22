# **NetBackup Performance Tunning**

## BYO servers and NBA appliance 

**Primary server**

```
echo "5000000" > /usr/openv/netbackup/db/config/BPSCHED_THRESHOLD
echo "25000000" > /usr/openv/netbackup/db/config/RBALLOC_KBYTES_THRESHOLD
echo "3600" > /usr/openv/netbackup/db/config/REPORT_RAW_KBS
echo 0 > /usr/openv/netbackup/NET_BUFFER_SZ
echo 100000 > /usr/openv/netbackup/MAX_ENTRIES_PER_ADD

cd /usr/openv/netbackup/bin
echo "DBM_NEW_IMAGE_DELAY = 1000" | nbsetconfig 
echo "PROXY_DELAYED_SHUTDOWN = 1" | nbsetconfig 
echo DISABLE_WHITELISTCACHE_CLEANUP_ON_JOB_START = 1 |nbsetconfig
echo BPJOBD_NUM_CONNECTION_THREADS = 50 |nbsetconfig
echo BPJOBD_MAX_RQST_PER_JM = 200 |nbsetconfig
echo BPJOBD_MAX_DB_READ_CONNECTIONS = 16 |nbsetconfig
echo PEM_USE_SAME_HOST_BY_NAME = 0 |nbsetconfig
```


**Media server**

```
echo 5000000 > /usr/openv/netbackup/db/config/BPSCHED_THRESHOLD
echo 25000000 > /usr/openv/netbackup/db/config/RBALLOC_KBYTES_THRESHOLD
echo 3600 > /usr/openv/netbackup/db/config/REPORT_RAW_KBS
echo 1800 > /usr/openv/netbackup/db/config/DPS_PROXYDEFAULTRECVTMO
echo 1800 > /usr/openv/netbackup/db/config/DPS_PROXYDEFAULTSENDTMO
echo 0 > /usr/openv/netbackup/NET_BUFFER_SZ
echo 100000 > /usr/openv/netbackup/MAX_ENTRIES_PER_ADD
echo 64 > /usr/openv/netbackup/db/config/NUMBER_DATA_BUFFERS
echo 64 > /usr/openv/netbackup/db/config/NUMBER_DATA_BUFFERS_DISK
echo 262144 > /usr/openv/netbackup/db/config/SIZE_DATA_BUFFERS
echo 524288 > /usr/openv/netbackup/db/config/SIZE_DATA_BUFFERS_DISK

```


## Flex Appliances 

**Primary server instance**

SSH into the Flex instance with appadmin user.

```
sudo -s su -
```

Inspect the current touchfile settings.
```
/usr/openv/netbackup/bin/goodies/bpconverttouch -f
```

Create Touch Files in the Node Home Directory.

```
mkdir ~/nbu_config 
cd ~/nbu_config

echo "5000000" > BPSCHED_THRESHOLD     
echo "25000000" > RBALLOC_KBYTES_THRESHOLD
echo "3600" > REPORT_RAW_KBS
echo 0 > NET_BUFFER_SZ
echo 100000 > MAX_ENTRIES_PER_ADD
```

Copy Touch Files - Using 'cp-nbu-config' utility.

```
sudo /opt/veritas/vxapp-manage/cp-nbu-config ~/nbu_config/BPSCHED_THRESHOLD /usr/openv/netbackup/db/config
sudo /opt/veritas/vxapp-manage/cp-nbu-config ~/nbu_config/RBALLOC_KBYTES_THRESHOLD /usr/openv/netbackup/db/config
sudo /opt/veritas/vxapp-manage/cp-nbu-config ~/nbu_config/REPORT_RAW_KBS /usr/openv/netbackup/db/config
sudo /opt/veritas/vxapp-manage/cp-nbu-config ~/nbu_config/NET_BUFFER_SZ /usr/openv/netbackup
sudo /opt/veritas/vxapp-manage/cp-nbu-config ~/nbu_config/MAX_ENTRIES_PER_ADD /usr/openv/netbackup
```
Validate the new touchfile settings.

```
/usr/openv/netbackup/bin/goodies/bpconverttouch -f
```


**Media server instance**

SSH into the Flex instance with appadmin user.

    sudo -s su -

Inspect the current touchfile settings.

    /usr/openv/netbackup/bin/goodies/bpconverttouch -f

Create Touch Files in the Node Home Directory.

    mkdir ~/nbu_config
    cd ~/nbu_config

    echo 5000000 > BPSCHED_THRESHOLD
    echo 25000000 > RBALLOC_KBYTES_THRESHOLD
    echo 3600 > REPORT_RAW_KBS
    echo 1800 > DPS_PROXYDEFAULTRECVTMO
    echo 1800 > DPS_PROXYDEFAULTSENDTMO
    echo 0 > NET_BUFFER_SZ
    echo 100000 > MAX_ENTRIES_PER_ADD
    echo 64 > NUMBER_DATA_BUFFERS
    echo 64 > NUMBER_DATA_BUFFERS_DISK
    echo 262144 > SIZE_DATA_BUFFERS
    echo 524288 > SIZE_DATA_BUFFERS_DISK

Copy Touch Files - Using 'cp-nbu-config' utility.

    sudo /opt/veritas/vxapp-manage/cp-nbu-config ~/nbu_config/BPSCHED_THRESHOLD /usr/openv/netbackup/db/config
    sudo /opt/veritas/vxapp-manage/cp-nbu-config ~/nbu_config/RBALLOC_KBYTES_THRESHOLD /usr/openv/netbackup/db/config
    sudo /opt/veritas/vxapp-manage/cp-nbu-config ~/nbu_config/REPORT_RAW_KBS /usr/openv/netbackup/db/config
    sudo /opt/veritas/vxapp-manage/cp-nbu-config ~/nbu_config/DPS_PROXYDEFAULTRECVTMO /usr/openv/netbackup/db/config
    sudo /opt/veritas/vxapp-manage/cp-nbu-config ~/nbu_config/DPS_PROXYDEFAULTSENDTMO /usr/openv/netbackup/db/config
    sudo /opt/veritas/vxapp-manage/cp-nbu-config ~/nbu_config/NET_BUFFER_SZ /usr/openv/netbackup/
    sudo /opt/veritas/vxapp-manage/cp-nbu-config ~/nbu_config/MAX_ENTRIES_PER_ADD /usr/openv/netbackup
    sudo /opt/veritas/vxapp-manage/cp-nbu-config ~/nbu_config/NUMBER_DATA_BUFFERS /usr/openv/netbackup/db/config
    sudo /opt/veritas/vxapp-manage/cp-nbu-config ~/nbu_config/NUMBER_DATA_BUFFERS_DISK /usr/openv/netbackup/db/config
    sudo /opt/veritas/vxapp-manage/cp-nbu-config ~/nbu_config/SIZE_DATA_BUFFERS /usr/openv/netbackup/db/config
    sudo /opt/veritas/vxapp-manage/cp-nbu-config ~/nbu_config/SIZE_DATA_BUFFERS_DISK /usr/openv/netbackup/db/config 
​

Validate the new touchfile settings.

    /usr/openv/netbackup/bin/goodies/bpconverttouch -f



**Note** :- These are tuneables, and as such discovering the optimum values for any given environment may require experimentation.  As with any tuning operation, best practice is keep records, monitor stability, and adjust (increase or decrease) as necessary.


Ref: 

https://isearch.veritas.com/internal-search/en_US/article.100053143.html  \
https://isearch.veritas.com/internal-search/en_US/article.100060924.html