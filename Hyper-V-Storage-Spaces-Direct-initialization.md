```powershell
# Create cluster
New-Cluster -Name S2DCluster -Node sh-va-r4,sh-va-r5 -NoStorage -StaticAddress 192.168.110.99 

Enable-ClusterStorageSpacesDirect -SkipEligibilityChecks -Autoconfig:0 -confirm:$false -PoolFriendlyName S2DPool -CacheState Disabled -verbose -CimSession hbhvc1

Get-StorageSubSystem *cluster* -CimSession hbhvc1 | New-StoragePool -FriendlyName S2DPool -WriteCacheSizeDefault 0 -ProvisioningTypeDefault Fixed -ResiliencySettingNameDefault Mirror -PhysicalDisks (Get-PhysicalDisk -CimSession hbhvc1 | ? CanPool -EQ $true) -CimSession hbhvc1

# Set disks to be usable in pools
Get-PhysicalDisk -CimSession hbhvc1 | Set-PhysicalDisk -MediaType SSD -CimSession hbhvc1
Get-Storagepool -CimSession hbhvc1 S2DPool | Get-PhysicalDisk -CimSession hbhvc1 | ? MediaType -EQ SSD | Set-PhysicalDisk -Usage Journal 
Get-PhysicalDisk | Sort-Object FriendlyName | ft FriendlyName,HealthStatus,Size,BusType,MediaType,usage

Get-ClusterStorageSpacesDirect -CimSession hbhvc1
(Get-Cluster -Name hbhvc1).S2DCacheDesiredState = 2

# Format disks
Get-PhysicalDisk | Sort-Object FriendlyName | ft FriendlyName,HealthStatus,Size,BusType,MediaType,usage
New-Volume -StoragePoolFriendlyName S2DPool -FriendlyName Volume1 -PhysicalDiskRedundancy 1 -FileSystem CSVFS_ReFS -Size 500GB 
New-Volume -StoragePoolFriendlyName S2DPool -FriendlyName Volume2 -PhysicalDiskRedundancy 1 -FileSystem CSVFS_ReFS -Size 500GB
Get-ClusterStorageSpacesDirect

# Workaround for JBOD mode on Cisco RAID controller
$(Get-Cluster -Name hbhvc1).S2DBusTypes=256

# Enable S2D
Enable-ClusterS2D -SkipEligibilityChecks -Autoconfig:$false -CacheState Disabled -CimSession hbhvc1 -Verbose

# Create storage pool
$subsystem = Get-StorageSubSystem -CimSession hbhvc1 | ? FriendlyName -Like Clustered*
$disks = Get-PhysicalDisk -CimSession hbhvc1 | ? CanPool -EQ $true
$disks | Set-PhysicalDisk -MediaType SSD -CimSession hbhvc1
$disks = Get-PhysicalDisk -CimSession hbhvc1 | ? CanPool -EQ $true

$subsystem | New-StoragePool -FriendlyName s2dpool -ResiliencySettingNameDefault Mirror -PhysicalDisks $disks -CimSession hbhvc1

# Create volume
New-Volume -StoragePoolFriendlyName s2dpool -FriendlyName vol01 -FileSystem CSVFS_ReFS -Size 256GB -CimSession hbhvc1
```