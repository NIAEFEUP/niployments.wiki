# ISO to Image Conversion
## Packer
### What ?
Packer takes the contents of the ISO file and creates a disk image in a format that can be used for virtual machines or other deployment scenarios.
### Why ?
- By converting an ISO to an image, we can automate the process of creating machine images, making it easier to manage and version control our infrastructure configurations.
### How ?
Packer uses a config file of type **HCL**.
We need to adapt this file for the OS we are using, we do this by altering:
- iso_url: To the corresponding OS **URL**.
- iso_checksum: To the corresponding OS **Checksum**.
Additionally, we may need to give some boot commands to finish the OS installation with:
- boot_command
- boot_wait

***

Then we can use the command: `packer build packer.pkr.hcl`, to build our packer image with the **packer** configuration file.