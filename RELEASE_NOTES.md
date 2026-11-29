# FTGirl DDL FDM v1.1.5

PrivateBin network fallback hotfix. Upstream v0.4.14 and FDM UUID unchanged.

- Try the normal headless browser connection only if the local PrivateBin HTTP transport fails, including DNS errors.
- Keep both error messages if neither route works, without changing DNS settings or bypassing interactive verification.
- Wait for the list to stabilize before returning individual entries to FDM.
- Preserve the Windows pip fix and silent browser mode.

This cannot restore an unavailable server or guarantee connectivity on the user's network. Live FDM validation remains necessary. Only download authorized files.
