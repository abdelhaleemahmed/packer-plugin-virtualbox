Fork of [hashicorp/packer-plugin-virtualbox](https://github.com/hashicorp/packer-plugin-virtualbox) v1.1.6 with one addition: the `disk_format` option for the `virtualbox-iso` builder (`VDI` default, `VMDK` or `VHD`). It is proposed upstream in [hashicorp/packer-plugin-virtualbox#176](https://github.com/hashicorp/packer-plugin-virtualbox/pull/176).

```hcl
packer {
  required_plugins {
    virtualbox = {
      version = "~> 1.2"
      source  = "github.com/abdelhaleemahmed/virtualbox"
    }
  }
}
```

Or: `packer plugins install github.com/abdelhaleemahmed/virtualbox v1.2.1`

`disk_format` sets the format of the disks the VM runs on during the build. The exported OVF/OVA still contains a VMDK, because VirtualBox's OVF importer accepts only VMDK and RAW disks.
