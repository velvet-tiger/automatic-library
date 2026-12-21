# Signing Key Generation and Distribution

The release pipeline signs every published archive with [minisign](https://jedisct1.github.io/minisign/). The Automatic desktop app verifies that signature at refresh time using a public key baked into the binary. This document is the one-time setup: generating the keypair, storing the private key in this repository's Actions secrets, and delivering the public key to the app.

Do the whole thing **offline on a machine you trust**. The private key must never live in git, in a shared drive, or in an unencrypted note.

## Prerequisites

- `minisign` installed locally (`brew install minisign` on macOS, `apt install minisign` on Debian/Ubuntu).
- Push access to `velvet-tiger/automatic-library`.
- Push access to `velvet-tiger/automatic` (the app repo — the public key goes there).

## Generate the keypair

```bash
minisign -G -p library.pub -s library.sec
```

You will be prompted for a password twice. Two options:

1. **Encrypted key (recommended).** Choose a strong password. Store both the private-key file and the password in the Actions secrets below. Two secrets must leak together for a compromise. This is the default the workflow expects.
2. **Unencrypted key.** Add `-W` to the command above and skip the password prompt. Simpler CI, weaker defence in depth. Do this only if your organisation's Actions secret hygiene is strong enough that a single leak is acceptable.

The generator produces two files in the working directory:

- `library.sec` — the private key. Treat it like a password.
- `library.pub` — the public key. Safe to publish.

## Store the private key as a repository secret

In `velvet-tiger/automatic-library` → Settings → Secrets and variables → Actions → New repository secret:

- Name: `MINISIGN_PRIVATE_KEY`
  Value: the entire contents of `library.sec` (multi-line — paste as is).
- Name: `MINISIGN_PASSWORD` (only if you generated an encrypted key)
  Value: the password you chose.

The workflow at `.github/workflows/release.yml` reads both secrets. If the private key secret is missing, the workflow fails fast with a pointer to this file.

## Publish the public key to the app repository

The Automatic app verifies release archives against a public key that is compiled into the binary. Copy `library.pub` into the app repository:

```bash
mkdir -p ../automatic-app/src-tauri/keys
cp library.pub ../automatic-app/src-tauri/keys/library.pub
cd ../automatic-app
git add src-tauri/keys/library.pub
git commit -m "chore(library): pin minisign public key for library releases"
```

Phase 3b of the migration wires the key into `library_refresh` via `include_str!`. Until Phase 3b lands the file is unused, but committing it now unblocks that work.

## Delete the local private key

Once `MINISIGN_PRIVATE_KEY` is set in Actions and you have confirmed a test release signs and publishes, remove the local copy:

```bash
shred -u library.sec   # Linux
# or
rm -P library.sec      # macOS
```

Keep an offline backup somewhere out of git (encrypted USB, password manager attachment). Losing the private key means every subsequent release has to be signed by a new key, which means shipping a new app version to accept the new public key.

## ML-DSA-65 signatures

Releases can also carry `library-vX.Y.Z.zip.sigs.json`. This is an ML-DSA-65 signature bundle, a post-quantum signature beside the minisign one. The format and the rollout are in `automatic-meta/general/plans/signing-pqc/plan.md`. The minisign signature does not change. Old apps keep working.

The signer is `pqc-sign`, in the app repository at `tools/pqc-sign`. Its README lists every command. The release workflow builds it from the app commit pinned in `PQC_SIGN_REF`. It signs with the `ML_DSA_PRIVATE_KEY` secret and checks the bundle against the app's `src-tauri/keys/library-keys.json` at that commit. If the check fails, nothing is published.

### Why the order matters

ML-DSA signing is off until the repository variable `ML_DSA_SIGNING` is set to `enabled`. Turn it on only after an app release ships the public keys.

An app that lists ML-DSA-65 keys refuses a bundle that does not verify. A bundle signed by a key the app does not list is refused too. So the app must trust the key before the library signs with it. Apps that list no ML-DSA-65 key skip the bundle, and apps from before the verifier ignore it.

There are two keys:

- **Active key.** It signs releases. Its private half is the `ML_DSA_PRIVATE_KEY` secret.
- **Backup key.** It is for a lost active key. The library can switch to it with no app release. Keep its private half offline only. Never put it in an Actions secret. The backup does not help if the active key is stolen. That needs an app release that drops the stolen key.

### Turn on ML-DSA signing

Do steps 1 to 5 on a machine you trust. Only steps 1 and 3 need the network. Run every command in one shell, so `$PQC_SIGN` from step 1 stays set.

1. Build the signer from the app repository.

   ```bash
   cd automatic-app/tools/pqc-sign
   cargo build --release --locked
   PQC_SIGN="$PWD/target/release/pqc-sign"
   ```

2. Make the active key and the backup key in a private folder outside every git checkout. Each command writes the private key to a new file with mode 0600, and refuses to replace a file. It prints the public key list entry, which goes into a `.entry.json` file.

   ```bash
   mkdir -m 700 ~/ml-dsa-keys && cd ~/ml-dsa-keys
   "$PQC_SIGN" keygen --out ml-dsa-active.key --role active > ml-dsa-active.entry.json
   "$PQC_SIGN" keygen --out ml-dsa-backup.key --role backup > ml-dsa-backup.entry.json
   ```

   The `.key` files hold the private keys. Never commit them, print them, or paste them into a chat. The `.entry.json` files hold public keys and are safe to publish.

3. Store the active private key as a secret in `velvet-tiger/automatic-library`. The value is the whole content of `ml-dsa-active.key`: one line of base64 PKCS#8 v1. `gh` reads it from the file, so it is never shown.

   ```bash
   gh secret set ML_DSA_PRIVATE_KEY --repo velvet-tiger/automatic-library < ml-dsa-active.key
   ```

4. Move both `.key` files to offline storage, such as an encrypted USB drive. Then delete the local copies with `rm -P ml-dsa-*.key` (macOS) or `shred -u ml-dsa-*.key` (Linux). The backup key must never be stored anywhere online.

5. Add both public entries to the app's key list, and run the key list tests. Replace `<app>` with the full path of your `automatic-app` checkout.

   ```bash
   cd <app>
   jq '. + [input, input]' src-tauri/keys/library-keys.json \
     ~/ml-dsa-keys/ml-dsa-active.entry.json ~/ml-dsa-keys/ml-dsa-backup.entry.json \
     > library-keys.new && mv library-keys.new src-tauri/keys/library-keys.json
   cd src-tauri && cargo test library_refresh
   ```

   Commit `src-tauri/keys/library-keys.json` in the app repository.

6. Ship an app release that includes the new key list. Wait until it is published.

7. Pin the library workflow to that app release. Set `PQC_SIGN_REF` in `.github/workflows/release.yml` to the release commit. Commit the change to `main` in this repository.

   ```bash
   git -C <app> rev-parse 'X.Y.Z^{commit}'   # X.Y.Z is the app release tag
   ```

   If you skip this step, the workflow stops with an error that the key list at `PQC_SIGN_REF` has no ML-DSA-65 key.

8. Turn on signing.

   ```bash
   gh variable set ML_DSA_SIGNING --repo velvet-tiger/automatic-library --body enabled
   ```

   The only accepted value is `enabled`. Any other value fails the release. Delete the variable to turn signing off again.

9. Cut the next library release as described below. Then download its assets and check the bundle against the app's key list.

   ```bash
   mkdir check && cd check
   gh release download vX.Y.Z --repo velvet-tiger/automatic-library --pattern 'library-vX.Y.Z.zip*'
   "$PQC_SIGN" verify library \
     --archive library-vX.Y.Z.zip --version X.Y.Z \
     --bundle library-vX.Y.Z.zip.sigs.json \
     --keys <app>/src-tauri/keys/library-keys.json
   ```

   Expected output, with exit code 0:

   ```
   OK: the bundle verifies.
   ```

## Cutting a release

Everything above is one-off. To ship a release:

1. Bump `VERSION`, run `node scripts/build-manifest.mjs`, commit both.
2. Tag `vX.Y.Z` and push the tag.
3. CI verifies the tag matches `VERSION`, verifies `manifest.json` is up to date, builds `library-vX.Y.Z.zip`, signs it, and publishes the archive plus `.minisig` as a GitHub Release asset. When `ML_DSA_SIGNING` is `enabled`, it also signs with ML-DSA-65, checks the bundle against the app's key list, and publishes `library-vX.Y.Z.zip.sigs.json`.

The tag-to-release path is entirely CI-driven. If any step fails, the release does not go out — no manual cleanup needed.
