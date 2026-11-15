# There is deliberately no expected digest in this package

The protocol (`PRE-REGISTRATION-v3-CONFIRMATORY.md` §3) publishes the inputs first and the target only after someone has publicly committed to attempting a reproduction.

A digest published before the commitment is a target reproducers self-select against; a commitment made before the target exists cannot be. An earlier version of this package shipped the digest anyway, which defeated the ordering the protocol was rewritten to establish.

**Train it, record your `run.json`, and file it.** The reference bundle will be published separately, signed and timestamped, and you will be able to compare then.

## What this package deliberately does NOT contain

These protocol documents are **withheld from this package because each one quotes the reference weights digest** — correctly, in the course of showing that some change altered no result:

- `PRE-REGISTRATION-v5-CONFIRMATORY.md`
- `PRE-REGISTRATION-v8-CONFIRMATORY.md`
- `PRE-REGISTRATION-v9-CONFIRMATORY.md`

Withholding them keeps this package blind. It does **not** make the ordering true again: they are public in the project's repository, so the digest has been readable since the first of them was published. **If you want to audit the full protocol chain, read them there — but do so after you have run the training, or you lose the property this omission exists to protect.**
