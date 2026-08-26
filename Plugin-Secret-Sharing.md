# Split and Combine

This tool answers the question every password manager eventually raises: what happens to the
master password, or to a key file, if the one person who knows it cannot use it any more. It
splits a secret into a number of shares, of which a smaller number is enough to put it back
together (three of five, say), while anything fewer reveals nothing at all. Reach for it when you
want a secret to survive you without handing it whole to anybody; reach for the obfuscation or
file encryption tools instead when you want to protect a secret you will keep using yourself.

## Where to find it

**Plugins** menu, submenu **Secret Sharing**, item **Split and Combine**.

The item only appears once the secret sharing plugin is installed and enabled. If the **Plugins**
menu is missing entirely, no plugin is installed yet; see [[install-a-plugin]].

## Using it

The tool opens as a window inside the main frame. The upper half splits a secret, the lower half
puts one back together, and a bold line at the very bottom reports the result of whatever you
last did.

### Splitting a secret

1. Type the secret into **Secret:**. The field is masked, like a password field.
   To split a file instead (a key file, for example), leave **Secret:** empty, put the path into
   **or file:** (the **...** button next to it opens a file chooser), and tick
   **split the file instead of the secret above**. The checkbox is what decides which of the two
   is used, not which one you filled in.
2. Set **Shares needed:** to how many shares must come together to rebuild the secret. The
   smallest accepted value is 2.
3. Set **Shares produced:** to how many shares you want in total. It has to be at least as large
   as **Shares needed:**.
4. Press **Split**. The **Shares:** box fills with one share per line, each a single line of text
   that looks like this:

   ```
   MCSS1$3$5$2$Base64OfTheShare$a1b2c3d4
   ```

   The bottom line reports, for example, `5 shares, 3 of them are enough - keep them apart`.
   If it did not work, the line starts with `not split:` and says why, for instance
   `not split: there is no secret to split` or
   `not split: at least two shares have to be needed - with one, a share is the secret`.
5. Distribute the shares. **Save shares** writes the whole box into one text file, which is handy
   for moving them off the machine but is not where they should stay; the confirmation says so
   itself: `wrote the shares to <name> - they belong apart, not in one file`. The file name is
   taken from the **or file:** field with `.shares.txt` appended, and an existing file is never
   overwritten (`'<path>' already exists - pick another name or remove it first`).

### Putting a secret back together

1. Get the shares into the **Shares:** box, one per line. Paste them, or use **Load shares** to
   read them from a file whose path you first put into **or file:**. Loading reports
   `read the shares from <name>`; if the path is not a file you get
   `not loaded: choose the file the shares are in`.
2. Press **Combine**. On success the secret appears in **Rebuilt secret:** and the bottom line
   says how much came back, for example `rebuilt 36 bytes`. On failure the bottom line starts
   with `not combined:` and **Rebuilt secret:** stays empty, so an empty field is never a secret
   that happened to be empty.
3. To keep the result, put a path into **Write it to:** (again with a **...** file chooser) and
   press **Save rebuilt secret**. It reports `wrote the secret to <name>`. It refuses an empty
   path (`choose a file to write the secret to`), an empty result
   (`there is nothing to save - combine the shares first`), and an existing file.

The order of the shares does not matter, extra spaces around a pasted share do not matter, and
handing over more shares than are needed is fine.

## Settings

Edited under **File > Settings...**, tab **Plugin settings**, entry **Secret Sharing** in the
list on the left. Change the value cell in the table and press **Apply**; **Reset to defaults**
throws the stored values away. The new values are picked up the next time you open the
**Split and Combine** window, not in a window that is already open.

| Key | Default | What it changes |
|---|---|---|
| `default.threshold` | `3` | How many shares are needed to rebuild the secret, and therefore what **Shares needed:** starts at. Values below 2 are ignored and 2 is used. |
| `default.total.shares` | `5` | How many shares are produced, and therefore what **Shares produced:** starts at. A value below the threshold is ignored and the threshold is used. |

Both are only starting values for the window. Whatever you set in the spinners for a single split
wins over them, and neither is used by the command line, which requires the two numbers to be
given explicitly.

## On the command line

The plugin contributes one command, `share`, with the subcommands `split` and `combine`. It is
reached through the application jar with the `--cli` switch, from the directory the application
was installed into:

```
java -jar mystic-crypt-ui.jar --cli share
```

Called without a subcommand it prints its usage. `--help` works on the command and on both
subcommands.

Note that the separate `mystic-crypt` launcher script runs the library's own command line
directly and does not load plugins, so `share` is not available there. Only the `--cli` route
reads the installed plugins, and only if this plugin is actually installed.

### share split

```
java -jar mystic-crypt-ui.jar --cli share split --secret 'the master password of this database' -t 3 -n 5
```

prints one share per line:

```
MCSS1$3$5$1$3Xq7...Zk=$4f1c9ab2
MCSS1$3$5$2$9Lm2...Qp=$7c02de55
MCSS1$3$5$3$Tt8v...Ra=$b31840ef
MCSS1$3$5$4$Kd4w...Yz=$0ae6f19c
MCSS1$3$5$5$Pv1x...Nb=$d5723c48
```

Leave the value off `--secret` and the secret is asked for at the prompt instead of standing in
your shell history:

```
java -jar mystic-crypt-ui.jar --cli share split --secret -t 3 -n 5
```

Split a file rather than a typed secret with `-f`, and write the shares straight to a file with
`-o`:

```
java -jar mystic-crypt-ui.jar --cli share split -f ~/keys/master.key -t 3 -n 5 -o ~/shares.txt
```

```
wrote 5 shares to /home/you/shares.txt
```

`--secret` and `--file` are mutually exclusive and one of them is required
(`give either --secret or --file`, `give either --secret or --file, not both`). An existing `-o`
target is never overwritten.

### share combine

Give `-s` once per share. **Quote every share in single quotes**: a share is full of `$`
characters and an unquoted one is mangled by the shell before the application ever sees it.

```
java -jar mystic-crypt-ui.jar --cli share combine \
  -s 'MCSS1$3$5$1$3Xq7...Zk=$4f1c9ab2' \
  -s 'MCSS1$3$5$3$Tt8v...Ra=$b31840ef' \
  -s 'MCSS1$3$5$5$Pv1x...Nb=$d5723c48'
```

```
the master password of this database
```

Or read them from a file, one share per line, and write the result to a file:

```
java -jar mystic-crypt-ui.jar --cli share combine -f ~/shares.txt -o ~/master.key
```

```
wrote the secret to /home/you/master.key
```

`-s` and `-f` can be combined, and at least one of them is required
(`give --share once per share, or --file`). Without `-o` the secret goes to standard output as
text; with `-o` the exact bytes are written, which is what you want for a key file. An existing
`-o` target is never overwritten. Every refusal ends with a non-zero exit code, so a script can
tell a rebuilt secret from a failed one.

## Limits and pitfalls

- **Fewer shares than needed is a hard stop, not a bad guess.** Hand over two shares of a
  three-of-five split and you get `this needs 3 shares and there are 2`, not a wrong secret.
  This is worth knowing because the underlying splitter, left to itself, would happily return
  garbage; the share lines carry the threshold so that cannot happen here.
- **The number of shares cannot exceed the length of the secret in bytes.** A five-character
  password cannot become ten shares: `a secret of 5 bytes cannot be split into 10 shares - at most 5, so use a longer secret or
  fewer shares`. This surprises people the first time, because
  the **Shares produced:** spinner goes up to 255 regardless. 255 is the absolute ceiling.
- **A threshold of 1 is refused on purpose.** With one, every share is the secret, so the tool
  says `at least two shares have to be needed - with one, a share is the secret`.
- **A mistyped share is caught, not rebuilt.** Every share carries a check value, so a character
  gone wrong while copying off paper gives you
  `share 1 is damaged - its check value does not fit, so something was mistyped or lost while copying it` instead of a silently wrong password. Editing the threshold inside a share to talk
  it down does not work either, the check covers that too.
- **Shares of two different splits do not mix, as long as the numbers differ.** Feeding a
  two-of-three share to a three-of-five set gives
  `these shares are not from the same secret - one says ... , another ...`. But two separate
  splits that used the *same* threshold and total look alike to the tool, and mixing those
  produces a wrong secret without complaint. Keep each set together and label it with what it is.
- **The same share twice is one share.** Pasting a line twice to reach the count gives
  `the same share was given twice`.
- **Binary secrets do not survive the window intact.** The **Rebuilt secret:** box is text, so a
  key file combined there is shown, and saved, as text; bytes that are not valid UTF-8 come back
  changed. Split and combine key files on the command line with `-f` and `-o`, which move the raw
  bytes and are tested to return a key file byte for byte. Splitting a file in the window is
  fine, it is only the rebuilt side that is textual.
- **Nothing confirms the secret you typed.** The **Secret:** field is masked and there is no
  second field to repeat it. A typo is split faithfully, and you will only find out when the
  rebuilt secret does not open anything. Rebuild it once from the shares and compare before you
  hand any share out.
- **Saving and loading shares are not symmetric.** **Save shares** appends `.shares.txt` to the
  path in **or file:**, so `/home/you/secret` becomes `/home/you/secret.shares.txt`, and an empty
  field means a file called `shares.shares.txt` in whatever directory the application was started
  from. **Load shares** reads the path exactly as written, so point it at the full name including
  the suffix.
- **Shares are not protected by anything.** They are not encrypted and need no password. Whoever
  collects enough of them has the secret. That is the whole design: keep them apart, in different
  hands or different places, and count how many you have given out.
- **There is no share revocation.** A share cannot be withdrawn once it has left the house. If
  you want a share to stop counting, split the secret again and replace every share.

## Under the hood

Splitting uses Shamir's secret sharing through the BouncyCastle splitter, reached through the
crypt-data library rather than being implemented here; nothing about the mathematics is
hand-rolled. A share line is `MCSS1`, the threshold, the number of shares, the share's own index,
the share value in Base64, and a check value, joined by `$`. The check value is the first eight
hexadecimal characters of a SHA-256 over everything before it. It is there to catch a share that
was mistyped or truncated while being copied, and it does that reliably; it is not a signature,
since anyone editing a share can recompute it, so it protects against accidents rather than
against a person. The typed secret is held as a character array and the byte copy handed to the
splitter is wiped as soon as the split is done, but the rebuilt secret and the shares themselves
sit in the window in plain view until you close it. Splitting draws its randomness from the
system's secure random source, so splitting the same secret twice gives different shares, and
shares from the two runs are not interchangeable.

## See also

- [[Getting-Started]] - the master password this tool most often gets pointed at
- [[install-a-plugin]] - getting the **Plugins** menu to appear in the first place
- [[create-new-mystic-crypt-database]]
- [[Secure-your-passwords-with-obfuscation]]
