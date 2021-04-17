```xml
        <!-- [Samsung 2TB NVMe] -->
        <hostdev mode='subsystem' type='pci' managed='yes'>
            <driver name='vfio'/>
            <source>
                <address domain='0x0000' bus='0x01' slot='0x0' function='0x0'/>
            </source>
        </hostdev>

        <!-- [Samsung 256GB NVMe] -->
        <hostdev mode='subsystem' type='pci' managed='yes'>
            <driver name='vfio'/>
            <source>
                <address domain='0x0000' bus='0x04' slot='0x0' function='0x0'/>
            </source>
        </hostdev>
```