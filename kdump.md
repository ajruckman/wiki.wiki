vim /etc/default/grub:
`GRUB_CMDLINE_LINUX_DEFAULT` += `panic=0 crashkernel=128@16M`

`transactional-update grub.cfg`

`transactional-update --continue pkg in kdump kexec-tools makedumpfile`


***

On Ubuntu:

`sudo apt install linux-crashdump`

-> Choose Yes for both prompts.