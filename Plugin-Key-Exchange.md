# Key Exchange

## 1. What it is for

Key Exchange establishes one shared secret between two people who have never exchanged
a secret before, and it does so without either private key ever leaving its own machine.
One side hands out a public key, the other side encapsulates against it and sends back a
short piece of text called a handshake, and both sides end up holding the same secret,
which can then encrypt a message.

Reach for it when the recipient and the sender are two different people on two different
machines. If you only want to see what a key encapsulation does, the neighbouring
**Key Encapsulation Demo** plays both roles at once in a single window and is the better
choice; if you want to encrypt a file with a passphrase you already share, that is the
file and text encryptor, not this tool.

## 2. Where to find it

**Plugins** menu, **Key Encapsulation** submenu, item **Key Exchange**.

The same submenu also holds **Key Encapsulation Demo**. The Plugins menu only appears
once the plugin is installed, see [[install-a-plugin]].

## 3. Using it

The window has one **Algorithm:** box at the top, two tabs, **Receive** and **Send**, and
a bold result line along the bottom that reports what each button did. Normally the two
tabs are two people on two machines, and only the text in between travels.

**On the receiving side (the Receive tab):**

1. Choose the algorithm in the **Algorithm:** box. The offered ones are, in this order,
   `ML-KEM-768`, `ML-KEM-512`, `ML-KEM-1024`, `X25519` and `Hybrid X25519 + ML-KEM-768`.
2. Press **New key pair**. The public half appears under *1. Hand this public key to the
   other side*, and the result line says `made a ML-KEM-768 key pair` (with whichever
   algorithm you chose). Every text this tool produces starts with `MCKX1$`.
3. Give that public key to the other side: copy it out of the box, or press
   **Save public key...** and send the file. **Save my key...** writes the private half
   instead, and asks for confirmation first with a warning that whoever holds that file
   can read everything ever sent to this key. **Load my key...** takes such a file back
   up later and sets the Algorithm box to whatever the stored key was made for.
4. When the handshake comes back, paste it under *2. Paste the handshake that came back*
   (or press **Load...**) and press **Derive the secret**. The result line says
   `derived the shared secret` and **My secret:** shows an eight character fingerprint.
5. Read the fingerprint out to the other side over a channel you trust, by phone for
   instance. Both sides must show the same eight characters.
6. Paste the encrypted message under *3. A message that arrived with it* and press
   **Read it**. The plain message appears in the box below and the result line says
   `read 23 characters`.

**On the sending side (the Send tab):**

1. Paste the public key you were given under *1. Paste the public key you were given*
   (or press **Load...**) and press **Make a shared secret**. The result line says
   `made a shared secret for ML-KEM-768`, **Shared secret:** shows the fingerprint, and
   the handshake appears under *2. Send this handshake back*.
2. Send that handshake back: copy it, or press **Save...** underneath it.
3. Type your message under *3. A message to send with it* and press **Encrypt it**. The
   encrypted form appears below it and the result line says `encrypted 23 characters`.
   Send that text too, by copy or with the **Save...** button under it.

When something did not work, the result line starts with `not` and names the reason:
`not derived: make or load a key pair first`, `not made: 'hello' is not from this tool`,
`not encrypted: make a shared secret first`, `not read: derive the shared secret first`,
`not saved: make a key pair first`. Nothing is silently skipped, and the fingerprint
stays at `-` when a step failed.

## 4. Settings

Edited under **File** menu, **Settings...**, tab **Plugin settings**, entry
**Key Encapsulation** in the list on the left. Change the value in the table and press
**Apply**; **Reset to defaults** puts both values back.

| Key | Default | What it changes |
|---|---|---|
| `default.exchange.algorithm` | `ML-KEM-768` | Which algorithm the **Algorithm:** box of Key Exchange starts on. Accepts `ML-KEM-768`, `ML-KEM-512`, `ML-KEM-1024`, `X25519` or `Hybrid X25519 + ML-KEM-768`. |
| `default.algorithm` | `ML-KEM-768` | The same for the neighbouring Key Encapsulation Demo, which does not offer `X25519`. The two settings are independent: changing one does not move the other. |

A value that is not one of the offered names is ignored rather than refused, and the
first offered algorithm applies instead. The setting is read when a tool window is
opened, so a window that is already open keeps whatever is selected in it.

## 5. On the command line

The tool contributes `keyx`, with the three steps as three separate subcommands, so the
two sides can be two machines. The command is available once the plugin is installed in
the plugins directory. `keyx` on its own prints the usage, and each subcommand answers
`--help`.

The recipient makes a key pair. `-k` is the private key file and is required, `-p`
writes the public key to a file as well as printing it, `-a` picks the algorithm and
defaults to `ML-KEM-768`:

```
java -jar mystic-crypt-ui.jar --cli keyx new -a ML-KEM-768 -k recipient.key -p recipient.pub
```

```
MCKX1$PUB$ML-KEM-768$MIIEsjALBglghkgBZQMEBAIDggShA...
```

The sender encapsulates against that public key, and can encrypt a message in the same
run. `-o` writes the handshake to a file, `-e` the encrypted message:

```
java -jar mystic-crypt-ui.jar --cli keyx send -r recipient.pub -m "meet at eight" -o handshake.txt -e message.txt
```

```
MCKX1$HS$ML-KEM-768$q0YVBH2mS1Nn6y8oQ0dZ...
fingerprint 3f9a1c04
6mBk1cJ0RrEyLbP7Za0xQ2Fa8dP1u...
```

The recipient turns the handshake into the same secret and reads the message:

```
java -jar mystic-crypt-ui.jar --cli keyx receive -k recipient.key -s handshake.txt -e message.txt
```

```
fingerprint 3f9a1c04
meet at eight
```

Both sides print a `fingerprint` line. If the two lines differ, the exchange did not
happen between the two keys that were meant, and nothing further should be trusted.

The hybrid algorithm name contains spaces and a plus sign, so it needs quoting:
`-a "Hybrid X25519 + ML-KEM-768"`.

## 6. Limits and pitfalls

- **The tool does not tell you whose public key you pasted.** There is no signature and
  no identity check anywhere in the exchange. Anyone who can swap the public key in
  transit gets a working exchange with you. The eight character fingerprint is the only
  defence: compare it over a channel the attacker does not control.
- **A wrong key pair does not produce an error, it produces a different secret.** Pressing
  **Derive the secret** with a handshake made against somebody else's public key of the
  same algorithm succeeds and shows a fingerprint. Only the fingerprint mismatch and the
  failure of **Read it** reveal it. A handshake for a *different* algorithm is caught by
  name, for example `this handshake is for ML-KEM-512 and these keys are for X25519`.
- **The Algorithm box does nothing on the Send tab.** The sending side takes the algorithm
  from the public key it was given. On the receiving side the box only matters at the
  moment **New key pair** is pressed, changing it afterwards has no effect on the existing
  key pair.
- **Public keys and handshakes look alike and are easy to swap.** Both start with `MCKX1$`.
  Pasting the wrong one is refused with `this is a public key, and a handshake was
  expected` or `this is a handshake, and a public key was expected`.
- **Pressing New key pair throws the previous one away.** The fingerprint resets to `-`
  and any handshake somebody already made against the old public key can no longer be
  opened. The same applies when you press **Make a shared secret** twice: every
  encapsulation produces its own secret, so a message encrypted with the previous one
  will no longer read.
- **Nothing is kept when the window closes.** The key pair, the secrets and the messages
  live in the tool window only, not in the database. **Save my key...** is the one way to
  keep a key pair, and that file is a private key: it belongs where private keys belong,
  not next to the public one you handed out.
- **A hybrid text with one half missing is refused**, with a message about "two halves".
  Truncating one of these lines in an email, or letting a mail client wrap it, breaks it.
  Only surrounding whitespace is trimmed, so a line break in the *middle* of a pasted
  public key, handshake or encrypted message makes it unusable, with `is not from this
  tool` or a decoding failure as the result.
- **Empty or foreign text** gives `there is nothing to read` or
  `'<the text>' is not from this tool`.
- **Loading the wrong file into "Load my key..."** is named rather than left to fail
  later: the public half gives `this is the public half; the private key of this side is
  needed here`, a partial file gives `this stored key is incomplete`.
- **A message that was altered on the way is refused,** it never decrypts into rubbish.
  A single flipped bit makes **Read it** fail.
- **On the command line, an existing private key file is never overwritten.** `keyx new`
  stops with `'recipient.key' already exists` rather than losing every message ever sent
  to that key. A file that is not there is named too, for example
  `'nothing.pub' is not a file`, and handing the public key to `receive -k` is refused
  with the same "private key of this side" message as in the window.

## 7. Under the hood

The exchange itself comes from the mystic-crypt library. `ML-KEM-512`, `ML-KEM-768` and
`ML-KEM-1024` are the NIST post-quantum mechanism from FIPS 203 and run through Bouncy
Castle; `X25519` is the classical elliptic curve agreement from the JDK, where
"encapsulating" means making a throwaway key pair and sending its public half, with the
raw agreement result passed through HKDF; the hybrid runs both and derives one key from
the two results, so it stays safe as long as either half does. In every case the shared
secret is 32 bytes.

The message is encrypted with a key-committing authenticated scheme, AES-GCM with an
additional commitment tag bound to the key, which is why a wrong secret or a modified
message fails outright instead of yielding garbage. The secret itself is never written to
the screen or to any file: what you see is the first eight hex characters of its SHA-256
digest, which is enough to compare two secrets and not enough to reconstruct one.

## 8. See also

- [[Plugin-Key-Encapsulation-Demo]] - the other tool in the same submenu, both sides at once
- [[install-a-plugin]] - how the plugin gets into the Plugins menu
- [[Getting-Started]] - first launch, database and sign-in
