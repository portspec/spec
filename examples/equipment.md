# Keep a separate service journal

[Examples](README.md) · [Files](#files) · [What changed](changes.md)

Two projects share one maintenance journal for an access point. Keep the journal beside the project files.

<a name="visit"></a>

## Find the next visit

The prefix `ops` names the imported file. The journal `ap-service` records the bracket replacement and the next visit.

| Device | Work | Completed | Next visit |
| --- | --- | --- | --- |
| ap | Replaced bracket | 2026-10-02 | 2027-04-02 |

The [office project](office.md#service) records the access point’s location separately.

**Fields** [`imports`](../yaml-spec.md#imports) · [`devices.ap.journal`](../yaml-spec.md#journals)

<a name="files"></a>

## Files

### [equipment.network.yaml](equipment.network.yaml)

```yaml
network: 1
imports:
  - { name: ops, path: ./maintenance.network.yaml }
models:
  access: { role: ap }
devices:
  ap:
    model: access
    journal: ops:ap-service
```

<a name="journal-source"></a>

### [maintenance.network.yaml](maintenance.network.yaml)

```yaml
network: 1
journals:
  ap-service:
    entries:
      visit-1: { kind: maintenance, date: 2026-10-02, author: Sam, text: Replaced bracket, next: 2027-04-02 }
```

[Check hardware support](releases-and-inventory.md)
