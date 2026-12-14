# Pi worker harness

The local loop ([`PUCK-LOCAL-LOOP.md`](./PUCK-LOCAL-LOOP.md)) supports two worker harnesses:
`opencode` and `pi`.

Both run sandboxed, carry no credentials, and reach the model only through the local
LiteLLM gateway.

The choice of harness changes nothing else: the gate ([`LOCAL-CHECKS.md`](./LOCAL-CHECKS.md))
and the reviewer behave exactly the same either way.

Select it with:

```bash
python3 loop.py --harness pi
```
Pi is the default sandboxed worker; pass --harness opencode to compare against opencode.
