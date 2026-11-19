# GEMCo — German E-Mail Counselling Corpus

GEMCo is a publicly releasable corpus of asynchronous, multi-turn German
e-mail counselling conversations for mental-health support, written entirely
by humans. This repository contains the releasable **proxy** part of GEMCo.

- **GEMCo-A** (`gemco_A/`) — 50 threads (403 messages). Expert-authored cases:
  two practicing online counsellors collaboratively authored complete cases.
  Fictional, free of real personal data.
- **GEMCo-B** (`gemco_B/`) — 36 threads (325 messages). Field role-play
  sessions: real professional counsellors counselled trained human
  role-players (consenting participants). The counsellor side is genuine; only
  the help-seeker role is played.

86 complete threads, 728 messages. Every message is human-written.

## `gemco_A/`, `gemco_B/` — the conversations (start here)

One human-readable `.json` per conversation: just the messages. Read these
first to get a feel for the data.

```json
{
  "conversation_id": 1,
  "subject": "...",
  "subcorpus": "gemco_A",
  "messages": [
    {"message_id": 1, "role": "Ratsuchende", "timestamp": "...", "content": "..."},
    {"message_id": 2, "role": "Beratende",   "timestamp": "...", "content": "..."}
  ]
}
```
`Ratsuchende` = help-seeker, `Beratende` = counsellor.

## `annotations/` — fine spans with labels (the analysis basis)

The same conversations, segmented into fine spans and labelled. This is what
the paper's distributional analysis runs on. Per conversation, per message, a
list of spans; each span:

| field | meaning |
|---|---|
| `start`, `end`, `text` | character offsets and text of the span |
| `oncoco_leaf` | fine OnCoCo counselling-act label (full 6-part code) |
| `oncoco_score` | classifier confidence |
| `oncoco_l3` | OnCoCo collapsed to the 9 top-level acts |
| `goemotions_lalk` | fine emotion, GoEmotions (28 labels; client spans) |
| `ekman` | emotion mapped to Ekman + neutral |
| `is_co`, `is_cl` | counsellor / client role |

To reproduce the paper: take `oncoco_l3` (9) or `ekman` (7) per span, then
**block-merge** — collapse consecutive identical labels into one, per taxonomy
and role. (The native act-level OnCoCo segmentation used for the transition
matrices can be rebuilt from these spans, so it is not shipped separately.)

## Not included

The held-out **real** counselling data (124 donated conversations) used only to
validate this proxy is **never released**, for privacy and research-ethics
reasons. Only aggregate statistics over it are reported in the paper.

## License

Creative Commons Attribution 4.0 International (CC BY 4.0). See [`LICENSE`](LICENSE).
