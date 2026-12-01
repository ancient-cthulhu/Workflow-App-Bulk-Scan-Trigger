# ADR 0005: Infer Veracode API region from the API key id prefix

Date: 2026-12-01
Status: Accepted

## Context
`--veracode-skip-existing` needs to hit the correct regional Veracode API
(`commercial`, `eu`, `federal`). Veracode account-level API key ids carry an
8-character prefix of the form `vera####-`, where the 7th character (index 6
of the full id string) encodes the region: `g` = commercial, `e` = eu,
`f` = federal; a key id with no recognizable prefix is treated as
commercial. Requiring every caller to pass `--veracode-region` explicitly
would be needless friction for the common case, but a wrong guess should
never be silently accepted either.

## Decision
`resolve_veracode_region` infers the region from `VERACODE_API_KEY_ID` via
`_VERACODE_KEY_PREFIX_RE` / `_VERACODE_KEY_REGION` when no explicit
`--veracode-region` is given. If both an explicit flag and an inferred
region are present and they disagree, the explicit flag wins but a warning
is printed. Keys read only from `~/.veracode/credentials` (not the env var)
are not inspected, so non-commercial accounts using that file must still
pass `--veracode-region` explicitly.

## Consequences
- Works unattended for the common case (env-var credentials, standard key
  format) without requiring `--veracode-region`.
- Any future change to Veracode's key id format must update
  `_VERACODE_KEY_PREFIX_RE` / `_VERACODE_KEY_REGION` together.
