# The Command Line

Much of what mystic-crypt-ui does with keys, hashes, checksums and signatures is also reachable
from a terminal, without opening a window at all. The command line is the same application: one
jar, one `--cli` switch, and the same plugins the desktop app loads.

This page shows how to start it, where the commands come from, which commands exist, and what
the commands contributed by this repository's own plugins look like in practice.

## 1. Starting it

### The runnable jar with `--cli`

`make build` packages the runnable jar with all its dependencies into
`build/libs/mystic-crypt-ui-<version>-all.jar` (the version comes from `projectVersion` in
`gradle.properties`). After an installation, the same jar sits in the installation directory
under the name `mystic-crypt-ui.jar`.

Put `--cli` first, then the command and its options:

```
java -jar mystic-crypt-ui.jar --cli checksum --algorithm SHA-256 notes.txt
```

`--cli` has to be the **first** argument, otherwise the application starts its window as usual.
With it, the application never touches Swing, so this also works on a machine with no display,
over SSH, or in a script.

To see the whole list of commands that your installation actually offers:

```
java -jar mystic-crypt-ui.jar --cli --help
```

Every command has its own help, and so does every subcommand:

```
java -jar mystic-crypt-ui.jar --cli filecrypt encrypt --help
```

### The `mystic-crypt` launcher scripts

The installer offers an optional pack, "Command-line interface (the 'mystic-crypt' console
tool)". It installs two small launcher scripts next to the jar: `mystic-crypt` for Unix-like
systems and `mystic-crypt.bat` for Windows. They pass everything through to the command line, so
there is no `--cli` and no `java -jar` to type:

```
./mystic-crypt hash --algorithm argon2id --password-stdin
```

One difference is worth knowing: the launcher scripts run the mystic-crypt library's entry point
straight out of the jar, so they offer the library's commands only. Commands that a plugin
contributes are not in their help output. For those, go through the jar with `--cli`.

### Output, redirection and logging

The result of a command goes to standard output and nothing else does, so redirecting it gives a
usable file:

```
java -jar mystic-crypt-ui.jar --cli keystore list --file my.p12 > entries.txt
```

To keep the plugin system's logging exactly as it is instead of turning it down to warnings,
start with `-Dmystic.crypt.ui.cli.verbose=true`.

### Which plugins the command line loads

By default it reads the same plugins directory the desktop app uses,
`~/.config/mystic-crypt-ui/plugins` (see [Install a plugin](install-a-plugin)). Point it
somewhere else with `-Dmystic.crypt.ui.plugins.dir=/path/to/plugins`, which is handy for trying
out a freshly built plugin without installing it.

## 2. Where the commands come from

There are two sources, and the difference matters when a command you expect is missing.

- **The mystic-crypt library.** Password hashing, key generation, key encapsulation, checksums,
  DER/PEM conversion, obfuscation, certificates, key store management and signatures are the
  library's own commands. The application reuses the library's root command as it is, without
  reimplementing anything, so every command the library gains is available here as soon as the
  library is updated. New command line capability is therefore built in the library first, never
  forked into the user interface.
- **The installed plugins.** A plugin may add commands of its own for what the library does not
  cover, through the `PluginCommandContribution` extension point. It contributes picocli
  commands, which are then added to the library's root command.

If a plugin's commands cannot be built, that plugin is skipped with a note on standard error and
the rest of the command line still works.

## 3. The available commands

The list below is what a full installation offers. Run `--cli --help` to see what *your*
installation offers, which is the authoritative list.

| Command | Comes from | What it does |
|---|---|---|
| `hash` | library | Hash a password with Argon2id or PBKDF2 and print the encoded hash. |
| `verify` | library | Verify a password against an encoded Argon2id/PBKDF2 hash; exit code 0 = matches, 1 = does not match. |
| `keygen` | library | Generate a key pair and print (or write) its keys as PEM. |
| `kem` | library | Run a two-party ML-KEM or hybrid X25519+ML-KEM key encapsulation and show that both sides derive the same shared secret. |
| `checksum` | library | Compute the checksum (message digest) of a file. |
| `der2pem` | library | Convert a DER-encoded private key to PEM. |
| `obfuscate` | library | Obfuscate text with a character-substitution map (`--rule a=x`, repeatable). |
| `disentangle` | library | Recover text obfuscated by `obfuscate`, using the same `--rule a=x` map. |
| `cert` | library | Create a self-signed X.509 certificate and write it as PEM. |
| `keystore` | library | Inspect and manage a Java key store (PKCS12, JKS or JCEKS). |
| `sign` | library | Sign a file (or standard input) with an Ed25519, ML-DSA or SLH-DSA private key. |
| `verify-signature` | library | Verify an Ed25519, ML-DSA or SLH-DSA signature; exit code 0 means valid, 1 invalid, 2 an error before verification. |
| `help` | library | Display help information about the specified command. |
| `filecrypt` | `file-crypt-plugin` | Encrypt and decrypt a file or a text with a passphrase. |
| `share` | `secret-sharing-plugin` | Split a secret into shares and put it back together. |
| `keyx` | `kem-demo-plugin` | Exchange a key with someone who holds only their own half. |

## 4. Plugin commands come and go with the plugin

The last three rows are only there while their plugin is installed **and** enabled:

- A plugin that is not in the plugins directory contributes nothing. Its command is simply
  absent from `--cli --help`, and using it ends in `Unmatched arguments from index 0: 'share', ...`.
- A plugin that is disabled under **Settings > Plugins** is not started, so its commands are
  gone too. That state is kept in a `disabled.txt` in the plugins directory and survives a
  restart, which means disabling a plugin in the window also takes its commands off the command
  line.
- Enabling it again, or copying its `.zip` into the plugins directory, brings the commands back
  on the next run. Nothing else has to be configured.

The internal plugins can be built and installed in one go with `make plugins-install`; the
`plugins:` target in the `Makefile` is the canonical list of them.

## 5. Worked example: `filecrypt`

Encrypting and decrypting a file or a piece of text with a passphrase, the same two operations
the plugin's tool window offers.

**A file.** Leave the value of `--passphrase` out and you are asked for it, so the passphrase
never ends up in the shell history or in the process arguments:

```
$ java -jar mystic-crypt-ui.jar --cli filecrypt encrypt --file notes.txt --passphrase
Enter value for --passphrase (the passphrase; asked for when the value is left out):
encrypted to notes.txt.mcenc
```

Decrypting takes the `.mcenc` file back:

```
$ java -jar mystic-crypt-ui.jar --cli filecrypt decrypt --file notes.txt.mcenc --out notes-again.txt --passphrase
decrypted to notes-again.txt
```

`--out` is optional. Left out, the output name is derived from the input, which for decryption
means the `.mcenc` ending is dropped. Nothing is ever overwritten: if the derived name is taken,
the command stops with `'notes.txt' already exists - pick another name or remove it first`.

**A text.** Use `--text` instead of `--file`, and the result is printed instead of written:

```
$ java -jar mystic-crypt-ui.jar --cli filecrypt encrypt --text "meet at six" --passphrase="my passphrase"
TUNGSUxFMdXpuomHK67+IQFpaHGVAywACSfAldtcDMS83DS...

$ java -jar mystic-crypt-ui.jar --cli filecrypt decrypt --text "TUNGSUxFMdXpuomHK67+IQFpaHGVAywACSfAldtcDMS83DS..." --passphrase="my passphrase"
meet at six
```

Give either `--file` or `--text`, not both and not neither. A wrong passphrase ends with exit
code 1.

## 6. Worked example: `share`

Splitting a secret into shares so that several of them are needed to get it back, and putting it
together again.

**Splitting.** `--threshold` is how many shares are needed later, `--shares` how many to produce:

```
$ java -jar mystic-crypt-ui.jar --cli share split --secret --threshold 3 --shares 5 --out shares.txt
Enter value for --secret (the secret; asked for when the value is left out):
wrote 5 shares to shares.txt
```

Each line of the file is one share, and each one carries the threshold, the number of shares
that were produced and its own index:

```
MCSS1$3$5$1$erlkPuC+WWRNtBxi8+oSxB9bfg==$8df2dac2
MCSS1$3$5$2$fGx5u7oQRE9ApA3TqCsN2OihtA==$2c4276e5
MCSS1$3$5$3$cr14pTfPbl9oYjHBOrJsa5iIrg==$c3330fee
MCSS1$3$5$4$NKIlp63+im7g2jUHHRxJV/39Yg==$9d2066a4
MCSS1$3$5$5$OnMkuSAhoH7IHAkVj4Uo5I3UeA==$9afc387d
```

Without `--out` the shares are printed one per line instead. Use `--file` in place of
`--secret` to split the content of a file. Hand the lines out separately: whoever collects the
threshold number of them can rebuild the secret.

**Combining.** Either give the shares one by one, or read them from a file:

```
$ java -jar mystic-crypt-ui.jar --cli share combine \
    --share='MCSS1$3$5$1$erlkPuC+WWRNtBxi8+oSxB9bfg==$8df2dac2' \
    --share='MCSS1$3$5$3$cr14pTfPbl9oYjHBOrJsa5iIrg==$c3330fee' \
    --share='MCSS1$3$5$5$OnMkuSAhoH7IHAkVj4Uo5I3UeA==$9afc387d'
the master password

$ java -jar mystic-crypt-ui.jar --cli share combine --file shares.txt
the master password
```

Any three of the five work, order does not matter. With too few, the command says so:
`this needs 3 shares and there are 2`. Add `--out` to write the rebuilt secret to a file rather
than print it.

## 7. Worked example: `keyx`

Agreeing on a shared secret with someone who only ever sees your public key. The three
subcommands are three separate runs on purpose, because the two sides are normally two people on
two machines.

**Step 1, the recipient makes a key pair.** The private half goes into a file and stays there;
the public half is printed and can be handed out:

```
$ java -jar mystic-crypt-ui.jar --cli keyx new --key alice.key --public alice.pub
MCKX1$PUB$ML-KEM-768$MIIEsjALBglghkgBZQMEBAIDggShA...
```

`--algorithm` picks the scheme, `ML-KEM-768` by default; `ML-KEM-512`, `ML-KEM-1024`, `X25519`
and `Hybrid X25519 + ML-KEM-768` are the other choices (the last one has spaces in its name, so
it needs quoting). The command refuses to overwrite an
existing key file. Whoever holds `alice.key` can read everything sent to it, so treat it like
any other private key.

**Step 2, the sender turns that public key into a handshake.** Optionally with a message
encrypted using the secret that was just derived:

```
$ java -jar mystic-crypt-ui.jar --cli keyx send --recipient alice.pub --message "meet at six" --out handshake.txt --encrypted message.enc
MCKX1$HS$ML-KEM-768$zpST4R8Tyj9khXBg02V8Kx95BZq1LWw7iXY3fs0Y...
fingerprint d63fcd72
a9zzFElrblVt+dogteRbXZMcmoumJLB8jNzBWWW38UJtRNx/eIfia96YdR+Q...
```

The handshake and the encrypted message go back to the recipient, who is the only side that can
turn the handshake into the secret, because that takes `alice.key`.

**Step 3, the recipient derives the same secret and reads the message:**

```
$ java -jar mystic-crypt-ui.jar --cli keyx receive --key alice.key --handshake handshake.txt --encrypted message.enc
fingerprint d63fcd72
meet at six
```

Both sides print the fingerprint of their secret. Compare them over a channel you trust: if the
two differ, the exchange did not happen between the two keys that were meant.

## See also

- [[Getting-Started]]
- [[install-a-plugin]]
- [[how-to-create-a-plugin]]
- [[Secure-your-passwords-with-obfuscation]]
