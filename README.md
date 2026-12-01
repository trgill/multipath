# multipath role -- Configure device-mapper-multipath

- [Entry point `main` -- Configure device-mapper-multipath](#entry-point-main----configure-device-mapper-multipath)

  - [Synopsis](#synopsis)

  - [Parameters](#parameters)

  - [Attributes](#attributes)

  - [Notes](#notes)

  - [Examples](#examples)

  - [Return Variables](#return-variables)

  - [Authors](#authors)

## Entry point `main` -- Configure device-mapper-multipath

### Synopsis

- Install device-mapper-multipath, generate `/etc/multipath.conf`, and enable and start `multipathd`.

- The role manages the whole `/etc/multipath.conf` file. Settings that are not set with role variables use the multipath built-in defaults, which `multipath -t` shows.

- Run this role before the `storage` role when the storage role uses multipath devices, and give the storage role the stable names set with **`multipath_multipaths`**, for example `appdata` instead of `mpatha`.

### Parameters

| Parameter                                                       | Comments |
| --------------------------------------------------------------- | --- |
| **multipath_blocklist** *list / elements=dictionary*            | Devices that multipath must ignore. The entries are written to the multipath.conf section that excludes devices, see the multipath.conf(5) man page. Each entry sets exactly one of `wwid`, `devnode`, `property`, `protocol` or `vendor`. **Default:** `[]` |
| - **devnode** *string*                                          | Regular expression matched against the device node name, for example `^vd[a-z]`. |
| - **product** *string*                                          | Regular expression matched against the device product. Can be used only together with `vendor`. |
| - **property** *string*                                         | Regular expression matched against the names of the device udev properties. |
| - **protocol** *string*                                         | Regular expression matched against the transport protocol of the device, for example `scsi:fcp` or `nvme:tcp`. |
| - **vendor** *string*                                           | Regular expression matched against the device vendor. Written as a `device` subsection. |
| - **wwid** *string*                                             | Regular expression matched against the device WWID. |
| **multipath_blocklist_exceptions** *list / elements=dictionary* | Devices that multipath must not ignore, even if they match an entry in **`multipath_blocklist`**. The entries are written to the multipath.conf section for exceptions to the excluded devices, see the multipath.conf(5) man page. Each entry sets exactly one of `wwid`, `devnode`, `property`, `protocol` or `vendor`. **Default:** `[]` |
| - **devnode** *string*                                          | Regular expression matched against the device node name, for example `^vd[a-z]`. |
| - **product** *string*                                          | Regular expression matched against the device product. Can be used only together with `vendor`. |
| - **property** *string*                                         | Regular expression matched against the names of the device udev properties. |
| - **protocol** *string*                                         | Regular expression matched against the transport protocol of the device, for example `scsi:fcp` or `nvme:tcp`. |
| - **vendor** *string*                                           | Regular expression matched against the device vendor. Written as a `device` subsection. |
| - **wwid** *string*                                             | Regular expression matched against the device WWID. |
| **multipath_defaults** *dictionary*                             | Other keywords for the `defaults` section, as a dictionary of keyword and value, for example `{polling_interval: 10, no_path_retry: fail}`. Values must be strings, numbers or booleans; booleans are written as `yes` and `no`. Use **`multipath_user_friendly_names`** and **`multipath_find_multipaths`** for those two keywords. **Default:** `{}` |
| **multipath_devices** *list / elements=dictionary*              | Entries for the `devices` section, which set the attributes of a storage array model. They override the multipath built-in settings for arrays with the same vendor and product. **Default:** `[]` |
| - **product** *string / required*                               | Regular expression matched against the device product. |
| - **settings** *dictionary*                                     | Other `device` keywords, as a dictionary of keyword and value, for example `{path_grouping_policy: group_by_prio, no_path_retry: 12}`. Values must be strings, numbers or booleans. **Default:** `{}` |
| - **vendor** *string / required*                                | Regular expression matched against the device vendor. |
| **multipath_enabled** *boolean*                                 | When `true`, install device-mapper-multipath, generate `/etc/multipath.conf`, and enable and start `multipathd`. When `false`, stop and disable `multipathd` and `multipathd.socket`, and leave `/etc/multipath.conf` and the packages in place. Stopping `multipathd` does not remove existing multipath devices, but they are not created again at the next boot. **Choices:** `false`, `true` (default) |
| **multipath_find_multipaths** *any*                             | Value of `find_multipaths` in the `defaults` section, which controls which devices multipath takes over. One of `yes`, `no`, `on`, `off`, `strict`, `greedy` or `smart`. The booleans `true` and `false` are written as `yes` and `no`. **Default:** `"yes"` |
| **multipath_initramfs_update** *string*                         | When to rebuild the initramfs of all installed kernels after `/etc/multipath.conf` changes, so that multipath devices that are set up during early boot use the new configuration. `auto` rebuilds it only if the initramfs of the running kernel includes the dracut `multipath` module, which is the case when the root filesystem or another device needed at boot is on multipath. `always` rebuilds it on every configuration change, and `never` does not rebuild it. The initramfs is not rebuilt on ostree systems. **Choices:** `"auto"` (default), `"always"`, `"never"` |
| **multipath_multipaths** *list / elements=dictionary*           | Entries for the `multipaths` section, which set the attributes of a single multipath device, identified by its WWID. Use `alias` to give the device a stable name in `/dev/mapper`. **Default:** `[]` |
| - **alias** *string*                                            | Name of the multipath device, for example `appdata` for `/dev/mapper/appdata`. Can contain letters, digits, and the characters `_`, `-`, `.` and `+`. |
| - **settings** *dictionary*                                     | Other `multipath` keywords, as a dictionary of keyword and value, for example `{no_path_retry: queue}`. Values must be strings, numbers or booleans. **Default:** `{}` |
| - **wwid** *string / required*                                  | WWID of the multipath device, as shown by `multipath -ll`. |
| **multipath_user_friendly_names** *boolean*                     | Value of `user_friendly_names` in the `defaults` section. When `true`, multipath devices without an alias are named `mpathN` instead of by their WWID. `mpathN` names can differ between hosts, so use **`multipath_multipaths`** aliases for names that other roles and playbooks refer to. **Choices:** `false`, `true` (default) |
| **multipath_wait_for_devices** *list / elements=string*         | Names of multipath devices in `/dev/mapper`, for example aliases set with **`multipath_multipaths`**, that must exist before the role returns. The role fails if a device does not appear within **`multipath_wait_timeout`** seconds. Use this when a role that runs next, such as `storage`, uses the devices. Not checked in check mode. **Default:** `[]` |
| **multipath_wait_timeout** *integer*                            | How long to wait for each device in **`multipath_wait_for_devices`**, in seconds. **Default:** `60` |

### Attributes

| Attribute      | Support                                                              | Description |
| -------------- | -------------------------------------------------------------------- | --- |
| **check_mode** | **full**                                                             | Whether the role can run in check mode. |
| **idempotent** | **full**                                                             | Whether a second run with the same arguments reports no change. |
| **platforms**  | **full** `Fedora` `RHEL` and compatible Enterprise Linux 8, 9 and 10 | Target operating systems. |

### Notes

- The role replaces `/etc/multipath.conf` and keeps a timestamped backup of the previous file next to it. Files in `/etc/multipath/conf.d` are not changed, and multipath still reads them.

- After writing `/etc/multipath.conf`, the role runs `multipath -t` and fails if multipath reports an error in the file, for example an unknown keyword or an invalid value. In that case the previous file is restored and `multipathd` is not reloaded.

- The role reloads `multipathd` itself when the configuration changes, instead of with a handler, so that the new configuration is active before the next role in the play runs.

### Examples

```yaml
- name: Name a SAN LUN and create a volume group on it
  hosts: all
  tasks:
    - name: Configure multipath
      ansible.builtin.include_role:
        name: fedora.linux_system_roles.multipath
      vars:
        multipath_blocklist:
          - devnode: "^vd[a-z]"
        multipath_devices:
          - vendor: NETAPP
            product: LUN
            settings:
              no_path_retry: 12
        multipath_multipaths:
          - wwid: 3600a098038303053453f463045727a53
            alias: appdata
        multipath_wait_for_devices:
          - appdata

    - name: Create a volume group on the multipath device
      ansible.builtin.include_role:
        name: fedora.linux_system_roles.storage
      vars:
        storage_pools:
          - name: app_vg
            disks: [appdata]
            volumes:
              - name: data
                size: 100g
                mount_point: /srv/app
```

### Return Variables

The following variables are set by this role:

| Key                                         | Description |
| ------------------------------------------- | --- |
| **multipath_maps** *list / elements=string* | The multipath devices that exist when the role finishes, as a list of dictionaries with the keys `name`, the device name in `/dev/mapper`; `wwid`; and `dm`, the device-mapper device, for example `dm-3`. Empty when **`multipath_enabled`** is `false`. **Returned:** always **Sample:** `[{"dm": "dm-3", "name": "appdata", "wwid": "3600a098038303053453f463045727a53"}]` |

### Authors

- Todd Gill (@trgill)
