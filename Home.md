Welcome to the arch-grub-renamer wiki!

The script renames grub kernel entries according to pacman installed package.

Example output:
Linux linux-zen ----> 6.4.12.zen1-1
Linux linux-lts ----> 6.1.51.lts-1
Linux linux ----> 6.4.12.arch1-1

/boot/grub/grub.cfg

                'Loading 6.4.12.zen1-1 ...'
                'Loading initial ramdisk ...'
                'Loading 6.4.12.zen1-1 ...'
                'Loading initial ramdisk ...'
                'Loading 6.1.51.lts-1 ...'
                'Loading initial ramdisk ...'
                'Loading 6.1.51.lts-1 ...'
                'Loading initial ramdisk ...'
                'Loading 6.4.12.arch1-1 ...'
                'Loading initial ramdisk ...'
                'Loading 6.4.12.arch1-1 ...'
                'Loading initial ramdisk ...'




Usage:
grubnamer <grub.cfg file>

If the file is "/boot/grub/grub.cfg" the script will generate the file first. That way it is convenient to run it after any change in "/etc/default/grub" or kernel package update.

