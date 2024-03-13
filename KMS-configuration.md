# **KMS configuration**

https://www.veritas.com/support/en_US/article.100020249

https://confluence.community.veritas.com/pages/viewpage.action?pageId=135897364


# Fresh KMS deployment 

Handover passwords to customer 

Create DB
    
    /usr/openv/netbackup/bin/nbkms -createemptydb

Start the NetBackup Key Management Service

    /usr/openv/netbackup/bin/nbkms

register the nbkms service with NetBackup web services

    /usr/openv/netbackup/bin/nbkmscmd -discovernbkms

Create the key group.  All key group names must have the prefix ENCR_. 
for WORM tapes, the WENCR_ prefix should be used instead.

    /usr/openv/netbackup/bin/admincmd/nbkmsutil -createkg -kgname ENCR_keygroup_name

Create key record 

    /usr/openv/netbackup/bin/admincmd/nbkmsutil -createkey -kgname ENCR_volumepoolname -keyname keyname -activate -desc "description"

List keys 

    
    /usr/openv/netbackup/bin/admincmd/nbkmsutil -listkeys -all
    /usr/openv/netbackup/bin/admincmd/nbkmsutil -listkeys -kgname ENCR_keygroup_name

#  KMS BYO media servers 

get the status of the KMS mode

    /usr/openv/pdde/pdcr/bin/crcontrol --getmode

For MSDP cloud, run the following keydictutil command to check if the Logical Storage Unit (LSU) is in KMS mode:

    /usr/openv/pdde/pdcr/bin/keydictutil --list

## Configure KMS for Cloud LSU

about - https://sort.veritas.com/doc_viewer/#/content?id=25074086-161548063-0%2Fv130236116-161548063

Steps - https://sort.veritas.com/doc_viewer/#/content?id=25074086-161548063-0%2Fv141202947-161548063

Notes: -
- All encrypted LSUs in one storage server must use the same keygroupname and kmsservername. 
- `**If you use the nbdevconfig command to add a new encrypted cloud Logical storage unit (LSU) and an encrypted LSU exists in this MSDP, the keygroupname must be the same as the keygroupname in the previous encrypted LSU**`.

Create file configurationfile

    V7.5 "operation" "update-lsu-cloud" string
    V7.5 "lsuName" "s3amazon" string
    V7.5 "lsuKmsEnable" "YES" string
    V7.5 "lsuKmsServerName" "XXX" string
    V7.5 "lsuKmsKeyGroupName" "XXX" string

Creating the configuration file, run the following command

    /usr/openv/netbackup/bin/admincmd/nbdevconfig -setconfig -storage_server <storage server> -stype PureDisk -configlist <configuration file path>

Stop start NetBackup serivces 

    bp.kill.all
    bp.start.all

Verify 

    /usr/openv/pdde/pdcr/bin/keydictutil --list

    also check in WebUI

    Test the Backup jobs will show KMS enable 

## Enable KMS encryption for MSDP (NBA)

```
Log in to the appliance media server as a NetBackup CLI user.
Change the following options in the order as shown:
nbcli@appesxdb03vm10:~> pdcfg --write=/msdp/data/dp1/pdvol/etc/puredisk/contentrouter.cfg --section=KMSOptions --option=KMSType --value=0

nbcli@appesxdb03vm10:~> pdcfg --write=/msdp/data/dp1/pdvol/etc/puredisk/contentrouter.cfg --section=KMSOptions --option=KMSServerName --value=<master server hostname>

nbcli@appesxdb03vm10:~> pdcfg --write=/msdp/data/dp1/pdvol/etc/puredisk/contentrouter.cfg --section=KMSOptions --option=KMSKeyGroupName --value=msdp

nbcli@appesxdb03vm10:~> pdcfg --write=/msdp/data/dp1/pdvol/etc/puredisk/contentrouter.cfg --section=KMSOptions --option=KeyName --value=<KMS KeyName>

nbcli@appesxdb03vm10:~> pdcfg --write=/msdp/data/dp1/pdvol/etc/puredisk/contentrouter.cfg --section=KMSOptions --option=KMSEnable --value=true

pdcfg --write= /msdp/data/dp1/pdvol/etc/puredisk/contentrouter.cfg --section=ContentRouter --option=ServerOptions --value=verify_so_references,fast,encrypt

Repeat this step on all media servers that are associated with the master server

Stop and restart the NetBackup services with the following commands:
bp.kill_all

bp.start_all

To verify that KMS encryption for MSDP is enabled on the media server, run a backup job on the server, then run the following command:
crcontrol --getmode
```
## Configure KMS for MSDP Post storage server and disk pool configuration 

https://sort.veritas.com/doc_viewer/#/content?id=25074086-161548063-0%2Fv146020168-161548063













