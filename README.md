# multipath role - Configure device-mapper-multipath

- [Entry point `main` - Configure device-mapper-multipath](#entry-point-main---configure-device-mapper-multipath)

  - [Synopsis](#synopsis)

  - [Parameters](#parameters)

  - [Attributes](#attributes)

  - [Notes](#notes)

  - [Examples](#examples)

  - [Return Variables](#return-variables)

  - [Authors](#authors)

## Entry point `main` - Configure device-mapper-multipath

### Synopsis

- Install device-mapper-multipath, generate `/etc/multipath.conf`, and enable and start `multipathd`.

- The role manages the whole `/etc/multipath.conf` file, and, with **`multipath_conf_d`**, drop-in files in `/etc/multipath/conf.d`. Settings that are not set with role variables use the multipath built-in defaults, which `multipath -t` shows.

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
| **multipath_conf_d** *list / elements=dictionary*               | Drop-in files in `/etc/multipath/conf.d` that the role writes in addition to `/etc/multipath.conf`. multipath reads the files in the directory, in lexical order, after `/etc/multipath.conf`, and when a keyword is set more than once the last one wins, so a drop-in file can override settings of `/etc/multipath.conf`, and drop-in files that sort later override those that sort earlier. Prefix the names with numbers to make the order clear, for example `10-storage.conf` and `20-override.conf`. The role writes exactly the files named here and does not change or remove other files in the directory, but multipath reads them, so they can override the settings the role writes. A `state` `present` entry overwrites an existing file that the role did not write, like the role overwrites a foreign `/etc/multipath.conf`; `state` `absent` removes only files that carry the role's fingerprint, and **`multipath_conf_d_purge`** removes everything else. Removing an entry from this list does not remove the file it configured; set `state` to `absent` instead. The files are also left in place when **`multipath_enabled`** is `false`. After writing the files, the role checks the whole merged configuration with `multipath -t`. When it reports errors, all files this run changed are restored and `multipathd` is not reloaded. When **`multipath_conf_d`** is not empty and a run changes nothing, the role also fails when multipath reports errors in files the role did not change, because multipath then silently uses a partially applied configuration. Entries with `state` `absent` must only set `name` and `state`. The `multipaths` entries of the drop-in files support the **`multipath_multipaths`** options except `min_active_paths`, which the path check only reads from **`multipath_multipaths`**. **Default:** `[]` |
| - **blocklist** *list / elements=dictionary*                    | Devices that multipath must ignore, as in **`multipath_blocklist`**. The entries are written to the multipath.conf section that excludes devices, see the multipath.conf(5) man page. Each entry sets exactly one of `wwid`, `devnode`, `property`, `protocol` or `vendor`. |
| - - **devnode** *string*                                        | Regular expression matched against the device node name, for example `^vd[a-z]`. |
| - - **product** *string*                                        | Regular expression matched against the device product. Can be used only together with `vendor`. |
| - - **property** *string*                                       | Regular expression matched against the names of the device udev properties. |
| - - **protocol** *string*                                       | Regular expression matched against the transport protocol of the device, for example `scsi:fcp` or `nvme:tcp`. |
| - - **vendor** *string*                                         | Regular expression matched against the device vendor. Written as a `device` subsection. |
| - - **wwid** *string*                                           | Regular expression matched against the device WWID. |
| - **blocklist_exceptions** *list / elements=dictionary*         | Devices that multipath must not ignore, as in **`multipath_blocklist_exceptions`**. The entries are written to the multipath.conf section for exceptions to the excluded devices, see the multipath.conf(5) man page. Each entry sets exactly one of `wwid`, `devnode`, `property`, `protocol` or `vendor`. |
| - - **devnode** *string*                                        | Regular expression matched against the device node name, for example `^vd[a-z]`. |
| - - **product** *string*                                        | Regular expression matched against the device product. Can be used only together with `vendor`. |
| - - **property** *string*                                       | Regular expression matched against the names of the device udev properties. |
| - - **protocol** *string*                                       | Regular expression matched against the transport protocol of the device, for example `scsi:fcp` or `nvme:tcp`. |
| - - **vendor** *string*                                         | Regular expression matched against the device vendor. Written as a `device` subsection. |
| - - **wwid** *string*                                           | Regular expression matched against the device WWID. |
| - **content** *string*                                          | Multipath configuration text that the role writes into the file after the sections, for settings that the other keys cannot express. It is written as given; the role checks it only with `multipath -t` together with the rest of the configuration, and restores the previous files when multipath reports errors in it. Because multipath applies the last occurrence of a keyword, the text can override the sections above and the `/etc/multipath.conf` the role writes. |
| - **defaults** *dictionary*                                     | Keywords for a `defaults` section in the file, as a dictionary of keyword and value, like **`multipath_defaults`**. Must not set `user_friendly_names`, `find_multipaths` or `config_dir`. |
| - **devices** *list / elements=dictionary*                      | Entries for a `devices` section in the file, which set the attributes of a storage array model, like **`multipath_devices`**. |
| - - **product** *string / required*                             | Regular expression matched against the device product. |
| - - **settings** *dictionary*                                   | Other `device` keywords, as a dictionary of keyword and value, for example `{path_grouping_policy: group_by_prio, no_path_retry: 12}`. Values must be strings, numbers or booleans. **Default:** `{}` |
| - - **vendor** *string / required*                              | Regular expression matched against the device vendor. |
| - **multipaths** *list / elements=dictionary*                   | Entries for a `multipaths` section in the file, which set the attributes of a single multipath device, like **`multipath_multipaths`**, except that `min_active_paths` cannot be set here. |
| - - **alias** *string*                                          | Name of the multipath device, for example `appdata` for `/dev/mapper/appdata`. Can contain letters, digits, and the characters `_`, `-`, `.` and `+`. |
| - - **settings** *dictionary*                                   | Other `multipath` keywords, as a dictionary of keyword and value, for example `{no_path_retry: queue}`. Values must be strings, numbers or booleans. **Default:** `{}` |
| - - **wwid** *string / required*                                | WWID of the multipath device, as shown by `multipath -ll`. |
| - **name** *string / required*                                  | File name; must end in `.conf` and may contain only letters, digits and the characters `_`, `+`, `-` and `.` before the suffix, without whitespace, slashes or a leading dot. |
| - **overrides** *dictionary*                                    | Keywords for an `overrides` section in the file, as a dictionary of keyword and value, like **`multipath_defaults`**. The section sets device attributes that apply to all devices, see the multipath.conf(5) man page. Values must be strings, numbers or booleans. `user_friendly_names` here overrides **`multipath_user_friendly_names`** for every device without an alias. |
| - **state** *string*                                            | Whether the file should exist. When `absent`, the role removes it, and the entry must not set any other option. **Choices:** `"present"` (default), `"absent"` |
| **multipath_conf_d_purge** *boolean*                            | When `true`, remove every `.conf` file in `/etc/multipath/conf.d` that **`multipath_conf_d`** does not name, including files the role did not write. Files that other tools or administrators placed in the directory are lost, so set this only when the entries in **`multipath_conf_d`** describe the whole directory. A file that an entry with `state` `absent` names is removed as `state` `absent` describes, not by the purge, so a foreign file with such a name is still refused. The removal runs before the configuration check, and when multipath reports errors in the configuration the run is about to activate, the purged files are restored with their previous content, owner, group and mode. The role reports each removed file. **Choices:** `false` (default), `true` |
| **multipath_defaults** *dictionary*                             | Other keywords for the `defaults` section, as a dictionary of keyword and value, for example `{polling_interval: 10, no_path_retry: fail}`. Values must be strings, numbers or booleans; booleans are written as `yes` and `no`. Use **`multipath_user_friendly_names`** and **`multipath_find_multipaths`** for those two keywords. **Default:** `{}` |
| **multipath_devices** *list / elements=dictionary*              | Entries for the `devices` section, which set the attributes of a storage array model. They override the multipath built-in settings for arrays with the same vendor and product. **Default:** `[]` |
| - **product** *string / required*                               | Regular expression matched against the device product. |
| - **settings** *dictionary*                                     | Other `device` keywords, as a dictionary of keyword and value, for example `{path_grouping_policy: group_by_prio, no_path_retry: 12}`. Values must be strings, numbers or booleans. **Default:** `{}` |
| - **vendor** *string / required*                                | Regular expression matched against the device vendor. |
| **multipath_enabled** *boolean*                                 | When `true`, install device-mapper-multipath, generate `/etc/multipath.conf`, and enable and start `multipathd`. When `false`, stop and disable `multipathd` and `multipathd.socket`, and leave `/etc/multipath.conf` and the packages in place. Stopping `multipathd` does not remove existing multipath devices, but they are not created again at the next boot. **Choices:** `false`, `true` (default) |
| **multipath_find_multipaths** *any*                             | Value of `find_multipaths` in the `defaults` section, which controls which devices multipath takes over. One of `yes`, `no`, `on`, `off`, `strict`, `greedy` or `smart`. The booleans `true` and `false` are written as `yes` and `no`. **Default:** `"yes"` |
| **multipath_initramfs_update** *string*                         | When to rebuild the initramfs of all installed kernels after the multipath configuration changes, so that multipath devices that are set up during early boot use the new configuration. `auto` rebuilds it only if the initramfs of the running kernel includes the dracut `multipath` module, which is the case when the root filesystem or another device needed at boot is on multipath. `always` rebuilds it on every configuration change, and `never` does not rebuild it. The initramfs is not rebuilt on ostree systems. **Choices:** `"auto"` (default), `"always"`, `"never"` |
| **multipath_min_active_paths** *integer*                        | Minimum number of active paths that each multipath device must have when the role finishes. The role fails, and lists the devices with too few active paths and their inactive paths, if a device has fewer. A path is active when its device-mapper state is `active`, which includes standby (`ghost`) paths of ALUA arrays. Use `min_active_paths` in **`multipath_multipaths`** to set a different minimum for a device. `0` disables the check. The check also runs in check mode, so a scheduled check mode run of the role reports degraded devices without changing anything. It reports the state when the role runs; it does not monitor the paths afterwards. **Default:** `0` |
| **multipath_multipaths** *list / elements=dictionary*           | Entries for the `multipaths` section, which set the attributes of a single multipath device, identified by its WWID. Use `alias` to give the device a stable name in `/dev/mapper`. **Default:** `[]` |
| - **alias** *string*                                            | Name of the multipath device, for example `appdata` for `/dev/mapper/appdata`. Can contain letters, digits, and the characters `_`, `-`, `.` and `+`. |
| - **min_active_paths** *integer*                                | Minimum number of active paths for this multipath device. Overrides **`multipath_min_active_paths`** for this WWID, for example to require more paths for a database LUN, or `0` to not check this device. It is not written to `/etc/multipath.conf`. |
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

- The role replaces `/etc/multipath.conf` and keeps a timestamped backup of the previous file next to it. When **`multipath_conf_d`** is set, the role also writes the drop-in files it names in `/etc/multipath/conf.d`, stamped with its fingerprint. It never changes or removes other files in the directory, but multipath reads them, so they can override the role's settings; a `state` `present` entry overwrites a foreign file of the same name, and **`multipath_conf_d_purge`** removes all files the entries do not name.

- After writing the files, the role runs `multipath -t`, which reads `/etc/multipath.conf` together with the files in `/etc/multipath/conf.d`, and fails when multipath reports an error, for example an unknown keyword or an invalid value. Errors in the conf.d files do not make `multipath -t` exit with a nonzero status, so the role checks its output for the error messages instead. In that case all files the run changed are restored and `multipathd` is not reloaded. When **`multipath_conf_d`** is set and a run changes nothing, the role also fails when `multipath -t` reports errors in files the role did not change, because multipath then silently uses a partially applied configuration.

- The role rebuilds the initramfs when the configuration changes, because dracut copies `/etc/multipath.conf` and the conf.d directory into the initramfs on all supported platforms. The initramfs is not rebuilt on ostree systems.

- The role reloads `multipathd` itself when the configuration changes, instead of with a handler, so that the new configuration is active before the next role in the play runs.

- The role is not a monitoring agent. **`multipath_min_active_paths`** and the `paths` in `multipath_maps` report the paths when the role runs. `multipathd` logs path failures to the journal as they happen, for example `checker failed path` and `remaining active paths`, so to be alerted between runs, forward these messages to a central log server, for example with the `logging` role, and alert on them there.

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

# Run this play on a schedule, for example in check mode, to find the
# hosts with degraded multipath devices.  Forward the multipathd
# messages to a central log server to be alerted between runs.
- name: Check that every multipath device has all of its paths
  hosts: san_hosts
  tasks:
    - name: Check the multipath paths
      ansible.builtin.include_role:
        name: fedora.linux_system_roles.multipath
      vars:
        multipath_min_active_paths: 4
        multipath_multipaths:
          - wwid: 3600a098038303053453f463045727a53
            alias: appdata
          - wwid: 3600a098038303053453f463045727a54
            alias: bootlun
            min_active_paths: 2

    - name: Forward the system log, including multipathd, to a log server
      ansible.builtin.include_role:
        name: fedora.linux_system_roles.logging
      vars:
        logging_inputs:
          - name: system_input
            type: basics
        logging_outputs:
          - name: remote_output
            type: remote
            target: logs.example.com
            port: 514
            protocol: tcp
        logging_flows:
          - name: multipath_flow
            inputs: [system_input]
            outputs: [remote_output]

- name: Override a setting with a drop-in file
  hosts: all
  tasks:
    - name: Configure multipath
      ansible.builtin.include_role:
        name: fedora.linux_system_roles.multipath
      vars:
        multipath_conf_d:
          - name: 10-fast-failover.conf
            defaults:
              fast_io_fail_tmo: 5
            overrides:
              no_path_retry: 12
          - name: 15-explanations.conf
            # raw text is the only way to add comments, and it is
            # checked by multipath -t like any other configuration
            content: |
              # faster failover for the database LUNs, see ticket
              # 1234
              defaults {
                  fast_io_fail_tmo 5
              }
          - name: 20-remove-obsolete.conf
            state: absent
```

### Return Variables

The following variables are set by this role:

| Key                                         | Description |
| ------------------------------------------- | --- |
| **multipath_maps** *list / elements=string* | The multipath devices that exist when the role finishes, as a list of dictionaries with the keys `name`, the device name in `/dev/mapper`; `wwid`; `dm`, the device-mapper device, for example `dm-3`; `paths`; and `active_paths`, the number of paths whose `dm_state` is `active`. `paths` lists the paths of the device, as dictionaries with the keys `dev`, the path device, for example `sdc`; `dm_state`, the device-mapper state, `active` or `failed`; `dev_state`, the SCSI device state, for example `running` or `offline`; and `checker_state`, the state reported by the path checker, for example `ready`, `ghost` or `faulty`. A path that is removed from the system, for example after a cable is pulled and the SCSI device is deleted, is not listed, so compare `active_paths` with the number of paths you expect, or set **`multipath_min_active_paths`**. Empty when **`multipath_enabled`** is `false`. **Returned:** always **Sample:** `[{"active_paths": 1, "dm": "dm-3", "name": "appdata", "paths": [{"checker_state": "ready", "dev": "sdc", "dev_state": "running", "dm_state": "active"}, {"checker_state": "faulty", "dev": "sdd", "dev_state": "offline", "dm_state": "failed"}], "wwid": "3600a098038303053453f463045727a53"}]` |

### Authors

- Todd Gill (@trgill)
