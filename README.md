# multipath role -- Configure device-mapper-multipath

- [Entry point `main` -- Configure device-mapper-multipath](#entry-point-main----configure-device-mapper-multipath)

  - [Synopsis](#synopsis)

  - [Attributes](#attributes)

  - [Examples](#examples)

  - [Authors](#authors)

## Entry point `main` -- Configure device-mapper-multipath

### Synopsis

- Install and configure device-mapper-multipath.

### Attributes

| Attribute      | Support                                                              | Description |
| -------------- | -------------------------------------------------------------------- | --- |
| **check_mode** | **full**                                                             | Whether the role can run in check mode. |
| **idempotent** | **full**                                                             | Whether a second run with the same arguments reports no change. |
| **platforms**  | **full** `Fedora` `RHEL` and compatible Enterprise Linux 8, 9 and 10 | Target operating systems. |

### Examples

```yaml
- name: Configure multipath with the role defaults
  hosts: all
  roles:
    - linux-system-roles.multipath
```

### Authors

- Todd Gill (@trgill)
