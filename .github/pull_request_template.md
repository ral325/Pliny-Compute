## What and why



## Security review (required)

**Level:** Low / Medium / High. See the table in `SECURITY.md`.

- **New access:** What can this reach, read, write or spend that it couldn't before?
- **Untrusted input:** What does it take in that a stranger could control?
- **Worst case:** If this is hijacked or wrong, what happens to a donor?
- **Failure:** Does it stop safely when something goes wrong?
- **Undo:** How do we turn it off or roll it back?

## Checklist

- [ ] No credentials, personal data or private links are included
- [ ] No rule under "Rules that don't bend" is broken
- [ ] New dependencies and Actions are justified and pinned to a full commit hash
- [ ] The threat table is updated, or I explained why it doesn't need to be
- [ ] High level only: red-team tests passed, and the results are linked
- [ ] AI help is disclosed, and a person has read every line

## How it was tested


