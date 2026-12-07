# Ansible Role: samba_ad

![GitHub](https://img.shields.io/github/license/jomrr/ansible-role-samba_ad)
![GitHub last commit](https://img.shields.io/github/last-commit/jomrr/ansible-role-samba_ad)
![GitHub issues](https://img.shields.io/github/issues-raw/jomrr/ansible-role-samba_ad)
[![dev](https://img.shields.io/github/actions/workflow/status/jomrr/ansible-role-samba_ad/dev.yml?branch=dev&label=dev)](https://github.com/jomrr/ansible-role-samba_ad/actions/workflows/dev.yml?query=branch%3Adev)
[![main](https://img.shields.io/github/actions/workflow/status/jomrr/ansible-role-samba_ad/main.yml?branch=main&label=main)](https://github.com/jomrr/ansible-role-samba_ad/actions/workflows/main.yml?query=branch%3Amain)

Ansible role for managing Samba AD users, groups, organizational units, DNS
zones, and static records.

## Scope

### Managed

- Reserved DNS names.
- AD-integrated forward and reverse DNS zones, aging options, and individual
  static DNS records.
- Domain users, organizational units, groups, and additive or authoritative
  group memberships.

### Not Managed

- DC installation, provisioning, joins, and service configuration.
- Windows LAPS schema and delegation.
- Domain password policies and Password Settings Objects (PSOs).
- Automatic PTR creation and replacement of complete DNS record sets.

## Requirements

- An existing Samba AD domain with working DNS and Kerberos discovery.
- Native Samba Python bindings for the interpreter executing the role.
- Administrator credentials supplied through Ansible Vault or another secret
  store.
- RFC2307 enabled in the domain when managing POSIX attributes.
- jomrr.samba >=2.5.0 for the DNS and directory batch modules.

## Dependencies

```yaml
collections:
  - name: community.general
    version: '>=12.0.0'
  - name: jomrr.samba
    version: '>=2.5.0'
```

## Role Variables

### `samba_ad_server`

Type: `str`. Required: `true`.

DNS hostname of the existing Samba AD domain controller.

### `samba_ad_realm`

Type: `str`. Required: `true`.

Kerberos realm of the existing domain.

### `samba_ad_admin_password`

Type: `str`. Required: `true`.

Administrator password for directory operations, supplied through a secret
store.

### `samba_ad_dns_reserved_names`

Type: `list`. Required: `false`.

DNS names reserved with administrator-owned loopback A records; an empty list
stops management.

Default:

```yaml
samba_ad_dns_reserved_names:
  - wpad
  - isatap
```

### `samba_ad_dns_zones`

Type: `list`. Required: `false`.

AD-integrated forward or reverse DNS zones; omitted entries are left unmanaged.

Default:

```yaml
samba_ad_dns_zones: []
```

### `samba_ad_dns_records`

Type: `list`. Required: `false`.

Individual static DNS records; other values at the same name are preserved.

Default:

```yaml
samba_ad_dns_records: []
```

### `samba_ad_ous`

Type: `list`. Required: `false`.

Organizational units in parent-before-child order; deletion uses reverse order
and requires empty OUs.

Default:

```yaml
samba_ad_ous: []
```

### `samba_ad_users`

Type: `list`. Required: `false`.

Domain user accounts; omitted entries are left unmanaged.

Default:

```yaml
samba_ad_users: []
```

### `samba_ad_groups`

Type: `list`. Required: `false`.

Domain groups and optional memberships; all groups are created before resolving
nested memberships.

Default:

```yaml
samba_ad_groups: []
```

## Check Mode

Check mode predicts changes per element and --diff shows the changes reported by
each batch. A batch can account for dependencies within its own list, such as a
new parent OU or a nested group. Objects predicted for creation by an earlier
task are unavailable to later tasks in check mode. For example, checking a
record requires its zone to exist, and checking a user in a new OU requires that
OU to exist. A normal run can create both in order.

## Security Notes

- The role reserves wpad and isatap as administrator-owned A records pointing to
  127.0.0.1. Configure samba_ad_dns_reserved_names to select the names; removing
  a name stops management and preserves the record. Existing record ownership
  and ACLs are not changed.

## Operational Notes

- Directory and DNS operations authenticate as Administrator using
  samba_ad_admin_password against samba_ad_server. Run the role once per domain;
  AD replicates the resulting changes to other DCs.
- Each nonempty batch uses one module call for its list. In order, the role
  calls samba_dns_zones, samba_dns_records (reservations first), samba_ous
  (present), samba_users, samba_groups (including memberships), and samba_ous
  (absent, in reverse order). The user result identifies changed accounts in
  changed_users and redacts passwords. A failed batch reports the failing
  element and retains earlier changes.
- samba_ad_dns_zones and samba_ad_dns_records default to empty lists. Zones are
  managed first, followed by DNS reservations and static records, before
  directory objects. Forward and reverse zones are selected by their names.
  replication accepts domain (default) or forest and applies only when creating
  a zone. Omitted aging, norefresh_interval, and refresh_interval settings
  remain unmanaged; intervals are in hours, with 0 selecting the DC default.
  Supply aging options only with state: present.
- Records support A, AAAA, CNAME, PTR, MX, NS, SRV, and TXT. name is relative to
  zone; @ means the zone root. MX requires preference; SRV requires priority,
  weight, and port. ttl defaults to 900 seconds and is updated on the existing
  record. PTR records must be declared separately.
- Removing a DNS list entry stops management and preserves the object. state:
  absent explicitly deletes it. Records are managed individually, preserving
  other values at the same name. To replace a value, declare the old value
  absent and the new value present. Deleting a zone removes all its records;
  remove all separate record declarations for that zone, including absent
  entries. DNS reservations also require their domain zone to remain present.
- samba_ad_ous, samba_ad_users, and samba_ad_groups manage only listed objects.
  Removing an item stops management; state: absent explicitly deletes it. List
  OUs in parent-before-child order. Empty OUs marked absent are removed in
  reverse order after users and groups are managed. OU deletion never removes
  unlisted child objects recursively.
- Groups may refer to other groups later in the same list. Omit `members` to
  leave a group's membership unmanaged. By default, the module adds listed
  members and keeps unlisted ones. Set `members_purge: true` on a group to
  remove unlisted members. Pair it with `members: []` to empty the group.
- New users require a password supplied through a secret store. The module sets
  it on creation by default. Set `update_password: always` on a user to write
  the supplied password and report a change on every run. New accounts are
  enabled and new groups have global scope and security category by default.
  Existing objects retain these attributes when omitted. Omitting `path` places
  or moves users and groups to the default Users container.
- User entries support `home_directory` (LDAP `homeDirectory`) and `home_drive`
  (LDAP `homeDrive`) as optional strings. A UNC `home_directory` such as
  `\\fs1.ad.example.com\homes\jdoe` is connected as `home_drive` (for example
  `H:`) at logon. Omitted fields leave existing attributes unchanged.
  `unix_home_directory` manages the separate RFC2307 `unixHomeDirectory`
  attribute. The role sets directory attributes; it does not create folders or
  shares.

## Supported Platforms

| OS Family | Distribution | Version | Container Image |
| --------- | ------------ | ------- | --------------- |
| RedHat | AlmaLinux | latest | [jomrr/molecule-almalinux:latest](https://hub.docker.com/r/jomrr/molecule-almalinux) |
| Debian | Debian | latest | [jomrr/molecule-debian:latest](https://hub.docker.com/r/jomrr/molecule-debian) |
| RedHat | Fedora | latest | [jomrr/molecule-fedora:latest](https://hub.docker.com/r/jomrr/molecule-fedora) |
| Suse | OpenSuse Tumbleweed | latest | [jomrr/molecule-opensuse-tumbleweed:latest](https://hub.docker.com/r/jomrr/molecule-opensuse-tumbleweed) |
| Debian | Ubuntu | latest | [jomrr/molecule-ubuntu:latest](https://hub.docker.com/r/jomrr/molecule-ubuntu) |

## Example Playbook

### Manage an existing domain

```yaml
---

- name: SAMBA_AD | Manage directory objects and DNS
  hosts: dc1
  gather_facts: false
  roles:
    - role: jomrr.samba_ad
      samba_ad_server: dc1.ad.example.com
      samba_ad_realm: AD.EXAMPLE.COM
      samba_ad_admin_password: "{{ vault_samba_ad_admin_password }}"

```

### Manage forward and reverse DNS

```yaml
samba_ad_dns_zones:
  - name: apps.example.com
    replication: domain
    aging: false
    norefresh_interval: 168
    refresh_interval: 168
  - name: 2.0.192.in-addr.arpa
    replication: forest
samba_ad_dns_records:
  - zone: apps.example.com
    name: mail
    type: A
    value: 192.0.2.10
    ttl: 3600
  - zone: 2.0.192.in-addr.arpa
    name: '10'
    type: PTR
    value: mail.apps.example.com
  - zone: apps.example.com
    name: '@'
    type: MX
    value: mail.apps.example.com
    preference: 10
  - zone: apps.example.com
    name: _submission._tcp
    type: SRV
    value: mail.apps.example.com
    priority: 0
    weight: 100
    port: 587
```

### Replace one DNS value

Other values at the same name remain unchanged.

```yaml
samba_ad_dns_records:
  - zone: apps.example.com
    name: mail
    type: A
    value: 192.0.2.10
    state: absent
  - zone: apps.example.com
    name: mail
    type: A
    value: 192.0.2.20
    ttl: 3600
```

### Manage directory objects

Group entries support `name`, `path`, `scope`, `category`, `description`,
`gid_number`, `members`, `members_purge`, and `state`. `scope` accepts
`global`, `domain_local`, or `universal` and `category` accepts
`security` or `distribution`. All user and OU object options are
exposed in the role argument schema as well. Directory operations use
Administrator and `samba_ad_admin_password` against the configured DC.

```yaml
samba_ad_ous:
  - name: Staff
    path: DC=ad,DC=example,DC=com
  - name: Engineering
    path: OU=Staff,DC=ad,DC=example,DC=com
samba_ad_users:
  - username: jdoe
    path: OU=Engineering,OU=Staff,DC=ad,DC=example,DC=com
    given_name: Jane
    surname: Doe
    home_directory: '\\fs1.ad.example.com\homes\jdoe'
    home_drive: 'H:'
    password: "{{ vault_jdoe_password }}"
samba_ad_groups:
  - name: engineers
    path: OU=Engineering,OU=Staff,DC=ad,DC=example,DC=com
    members: [jdoe]
  - name: announcements
    scope: universal
    category: distribution
    members: [engineers]
```

## References

- [jomrr.samba collection](https://github.com/jomrr/ansible-collection-samba)

## Author

[Jonas Mauer](https://github.com/jomrr)

## License

This project is licensed under the MIT License.
See [LICENSE](LICENSE) for the full license text.

Copyright (c) 2026 Jonas Mauer.
