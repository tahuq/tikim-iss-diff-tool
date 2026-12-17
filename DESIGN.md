# tikim-iss-diff-tool design notes

These design notes explain why tikim-iss-diff-tool keeps its iss diff report sorted, small and free of runtime dependencies.

Goal: iss diff for JSON Web Tokens. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Base64url drops padding, so standard base64 decoders may fail, so this case is handled explicitly.
