---
name: video-evidence
description: Convert gameplay videos into small Base64 JPEG files for reliable cross-agent visual evidence handoff through GitHub. Use for reference-game research, interaction analysis, playtests, and bug reproduction.
---

# Video evidence handoff to Codex

## Why this skill exists

Our agent environment has several practical limitations:

- Codex struggles to retrieve and process even moderately sized files reliably.
- Agents have limited mechanisms for committing binary files to GitHub, whereas committing plain-text files is straightforward.
- Video is particularly difficult to exchange and inspect across agent sessions.
- Describing visual evidence in prose loses information and introduces the designer's interpretation.

We work around these constraints by converting videos into small, individually retrievable JPEG frames, encoded as Base64 text files in GitHub.

This gives the receiving agent access to actual visual evidence using ordinary repository operations. No shared filesystem, binary upload capability or native video support is required.

Base64 increases file size by approximately 33%. The benefit is transport compatibility, not compression. Keeping individual frames small is essential.

## Workflow

1. **Extract frames.** Use FFmpeg or Python to extract compact JPEGs, preserving aspect ratio. Our established portrait resolution is 512 × 1112.
   - General gameplay: every 2 seconds.
   - Interaction analysis: every 1 second.
   - Transient UI and gestures: targeted subsecond frames.

2. **Control file size.** Adjust JPEG quality and resolution as necessary. Prioritize readability of important details. Test retrieval of a representative frame before committing a large collection. Avoid combining frames into a single large Base64 file.

3. **Encode frames.** Convert each JPEG into standard Base64 and save it as an individual plain-text `.jpg.b64` file with a timestamp-based filename. No data URI prefixes or Markdown wrappers.

4. **Document the recording.** Include a README with:
   - Source, duration and purpose.
   - Timestamped frame index.
   - Play-by-play of observable actions and state changes.
   - Particularly important frames.
   - Decoding instructions and SHA-256 checksums.

5. **Transfer through GitHub.** Use text-file commit operations. Keep evidence in a private repository where appropriate. A private working branch in a public repository does not provide confidentiality.

6. **Verify.** Round-trip decode the frames, verify checksums and confirm that the committed files are individually retrievable.

7. **Hand off.** Give Codex the repository, branch, directory, README and specific question to investigate. Instruct it to retrieve and decode relevant frames selectively rather than loading the entire collection into context.

## Decoding

```python
from pathlib import Path
import base64
import hashlib

for p in Path(".").rglob("*.jpg.b64"):
    data = base64.b64decode(
        p.read_text().strip(), validate=True
    )
    p.with_suffix("").write_bytes(data)
    print(p.name, hashlib.sha256(data).hexdigest())
```

Compare hashes against the manifest, then visually inspect the decoded JPEGs.

Where possible, decode into local files using code execution rather than passing Base64 strings through the model's context.

## Principles

- Preserve evidence, not just conclusions.
- Optimize for reliable retrieval by the receiving agent.
- Keep individual files small and independently addressable.
- Sample according to the interaction being studied.
- Preserve touch indicators when present.
- Distinguish observations from interpretations.
- Never invent interactions between sampled frames.
- Successful retrieval and decoding do not establish successful visual inspection.

## Proven examples

- End of the World gameplay: 93 seconds, 47 frames, two-second sampling.
- Building placement: 11 frames, one-second sampling supplemented with targeted subsecond frames.

Both workflows included timestamped observations and frame verification.

## When to retire this workaround

If the agents gain reliable binary repository writes, shared artifact storage, or direct video inspection, prefer those capabilities. Base64 is an adaptation to current infrastructure constraints, not a permanent architectural preference.
