# autoeq-catalog

Consolidated parametric-EQ catalog mirrored from [`jaakkopasanen/AutoEq`](https://github.com/jaakkopasanen/AutoEq), packaged as a single gzipped JSON for offline client-side consumption.

## Releases

Each release ships a refreshed `autoeq.json.gz`. The most recent release is always at:

```
https://github.com/Piyush7890/autoeq-catalog/releases/latest/download/autoeq.json.gz
```

`latest/download` is a GitHub-managed redirect — it always points at the highest-tagged release's asset, so a client can pin to that URL once and never need to track tags.

## Format

```json
{
  "version": 1,
  "generatedAt": "2026-05-24T07:34:00+00:00",
  "source": "https://github.com/jaakkopasanen/AutoEq",
  "profiles": [
    {
      "label": "Sennheiser HD 650",
      "source": "oratory1990",
      "form": "over-ear",
      "rig": "GRAS 43AG-7",
      "preampDb": -6.4,
      "filters": [
        {"kind": "PEAKING",   "freqHz":  41.0, "gainDb":  6.4, "q": 0.71},
        {"kind": "LOW_SHELF", "freqHz": 105.0, "gainDb":  4.0, "q": 0.71},
        {"kind": "HIGH_SHELF","freqHz":8000.0, "gainDb": -2.5, "q": 0.71}
      ]
    }
  ]
}
```

`kind` is one of `PEAKING`, `LOW_SHELF`, `HIGH_SHELF`. Frequencies are in Hz, gains in dB, Q is the dimensionless quality factor. The `preampDb` value is the AutoEq author's published preamp — apply it as a pre-stage linear gain (`10^(preampDb / 20)`) before the filters so post-filter peaks stay below 0 dBFS.

## License

The AutoEq data this catalog mirrors is MIT-licensed. See [`jaakkopasanen/AutoEq`](https://github.com/jaakkopasanen/AutoEq) for the original measurements and authorship.
