# ATEM setup file (`atem-setup/1`)

A setup file describes how one ATEM should be configured for a project: its video
standard, input and output names, multiview layouts and aux routes. ATEM CNTRL applies it
with **File > Apply Setup File…** (⌘O) or the **APPLY SETUP FILE…** button in the Video
Standard card. Nexus uses the same format and the same engine
(`-[ATEMController applySetup:completion:]`), so one file works in both apps.

Write one file per switcher. For a two-switcher rig, write `atem1.json` and `atem2.json`.

## Example

```json
{
  "schema": "atem-setup/1",
  "name": "ANYMA 12/05 - ATEM 1",
  "address": "172.20.114.187",
  "videoMode": "2160p23.98",
  "labels": [
    { "id": 1, "long": "AA1 Cam", "short": "AA1" },
    { "id": 2, "long": "AA2 Cam", "short": "AA2" },
    { "id": 8001, "long": "Monitor Wall" },
    { "id": 8024, "long": "HyperDeck 1", "short": "HD1" }
  ],
  "multiviews": [
    {
      "multiview": 1,
      "layout": "programBottom",
      "labels": true,
      "borders": true,
      "windows": [
        { "window": 2, "source": 1 },
        { "window": 3, "source": 2 }
      ]
    }
  ],
  "auxes": [
    { "aux": 1, "source": 1 },
    { "id": 8024, "source": 10010 }
  ]
}
```

## Fields

Every field except `schema` is optional, but a file must contain something to apply.

| Field | Meaning |
| --- | --- |
| `schema` | Must be `"atem-setup/1"`. |
| `name` | Shown in the confirmation and the report. |
| `address` | Optional non-empty connection address. If it differs from the connected address (ignoring case), nothing is applied. Omit it for a reusable setup. For an addressed setup in Demo mode, use `demo`. |
| `videoMode` | A standard as the Video Standard menu shows it, without spaces or case mattering (`"2160p23.98"`, `"1080p59.94"`), or the SDK's raw mode number. |
| `labels` | Names for inputs and outputs. `id` is the SDK ID: cameras 1–40, Black 0, colour generators 2001/2002, media players 3010/3020, aux outputs 8001+, multiviews 9001+. `long` is up to 20 characters and `short` up to 4, printable ASCII only. Leave one out to keep the switcher's current value. |
| `multiviews` | `multiview` is 1-based. `layout` is `programTop`, `programBottom`, `programLeft`, `programRight` or a raw 0–15 quadrant mask. `labels` and `borders` are true or false for all windows. `windows` routes window 0–15 to a source ID. |
| `auxes` | Pick the aux by `aux` (1-based, as on the front panel) or by its output `id` (8001+), and give the `source` ID. |

## What happens when you apply

1. The file is parsed. Problems (bad names, missing fields, duplicates) are listed and nothing is sent.
2. A confirmation lists the switcher, its address and what will change. It defaults to **Cancel**, because a new video standard drops the outputs for a few seconds. If the selected controller or connected address changes after review, review the file again. The engine checks addressed files before sending commands, including when Nexus applies a setup without a confirmation sheet.
3. The video standard goes first. If the switcher does not support it, nothing else is applied, since the sources each bus can take depend on it. The engine waits up to 15 s for the switcher to report the new standard.
4. Labels, multiviews and aux routes are written.
5. Every item is read back from the switcher every 0.5 s, up to 6 times. The report marks each one:
   - **Unchanged**: it already matched, so nothing was sent.
   - **Confirmed**: written and read back.
   - **Unconfirmed**: written, but the switcher did not report the new value in 3 s.
   - **Rejected**: the switcher refused it, or the ID does not exist.
   - **Skipped**: not sent, because an earlier step failed or the connection dropped.

The run stops if the connection drops or you disconnect. Applying the same file again is safe: items that already match are left alone.
