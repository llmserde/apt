# Install the LLMSerde CLI

LLMSerde parses untrusted LLM output into typed objects with an audit report.

Use APT or aptitude on **Debian and Ubuntu, amd64**. The first release is
`llmserde-cli 0.1.0-1`. Its binary needs glibc 2.34 or newer and libgcc-s1.
The package includes the CLI, its manual and dependency notices.

If you have [verified the key](#verify-the-signing-key) and [added the signed
repository](#add-the-repository), install the CLI and try an offline example.
The last command checks that two competing objects produce a rejection.

```bash
sudo apt update
sudo apt install llmserde-cli
```

```bash
cli=/usr/bin/llmserde-cli
"$cli" --version
ticket='Ticket {"kind":"bug",}'
printf '%s' "$ticket" | "$cli" sanitize --report
first='{"workspace":"x"}'
second='{"workspace":7}'
result=$(printf '%s %s' "$first" "$second" |
  "$cli" sanitize --report || true)
printf '%s\n' "$result"
printf '%s' "$result" | grep -q ambiguous_candidates
```

The [direct .deb download](https://github.com/llmserde/llmserde-cli/releases/download/v0.1.0/llmserde-cli_0.1.0-1_amd64.deb)
and [checksum](https://github.com/llmserde/llmserde-cli/releases/download/v0.1.0/llmserde-cli_0.1.0-1_amd64.deb.sha256)
are available separately. To receive updates through your package manager, follow the steps below.

## Verify the signing key

Compare the archive fingerprint with the one in the
[CLI repository](https://github.com/llmserde/llmserde-cli/blob/main/APT.md).
The commands below use curl and GnuPG. Run both blocks in the same shell.

```bash
set -e
test "$(dpkg --print-architecture)" = amd64
work=$(mktemp -d)
base=https://llmserde.org/apt
key=llmserde-archive-keyring.asc
curl -fsSL "$base/$key" -o "$work/$key"
fingerprint=$(gpg --batch --show-keys --with-colons "$work/$key" |
  awk -F: '$1=="pub"{n++} $1=="fpr" && !fp{fp=$10} END{if(n==1)print fp}')
test "$fingerprint" = 7CAB0A1FF4AD260BB8D472A74A5F4654E562B554
sudo install -d -m 0755 /etc/apt/keyrings
sudo install -m 0644 "$work/$key" "/etc/apt/keyrings/$key"
```

## Add the repository

The [source definition](https://llmserde.org/apt/llmserde.sources) scopes the
key to this repository. The [preferences file](https://llmserde.org/apt/llmserde.pref)
allows the CLI at priority 100 and excludes other package names from this origin.

```bash
cat <<'SOURCE' | sudo tee /etc/apt/sources.list.d/llmserde.sources >/dev/null
Types: deb
URIs: https://llmserde.org/apt/
Suites: stable
Components: main
Architectures: amd64
Signed-By: /etc/apt/keyrings/llmserde-archive-keyring.asc
SOURCE
cat <<'PREF' | sudo tee /etc/apt/preferences.d/llmserde.pref >/dev/null
Package: llmserde-cli
Pin: origin llmserde.org
Pin-Priority: 100

Package: *
Pin: origin llmserde.org
Pin-Priority: -1
PREF
sudo apt update
apt-cache policy llmserde-cli
sudo apt install llmserde-cli
```

If you prefer aptitude, run `sudo aptitude install llmserde-cli` in place of
the last command. If you also installed the CLI through Cargo, use
`type -a llmserde-cli` to see which executable your shell selects.

## Try it offline

```bash
/usr/bin/llmserde-cli --version
printf '%s' '{"ok": true,}' | /usr/bin/llmserde-cli sanitize --report
```

The report shows the accepted object and the syntax normalization. No model
account is needed. See the [quickstart](https://llmserde.org/getting-started.html#inspect-a-cli-result)
and the [packaging source](https://github.com/llmserde/llmserde-cli/releases/download/v0.1.0/llmserde-cli_0.1.0-1_packaging.tar.gz).

## Remove the package and repository

```bash
sudo apt remove llmserde-cli
sudo rm -f /etc/apt/sources.list.d/llmserde.sources
sudo rm -f /etc/apt/preferences.d/llmserde.pref
sudo rm -f /etc/apt/keyrings/llmserde-archive-keyring.asc
sudo apt update
```

[Signed release](https://llmserde.org/apt/dists/stable/InRelease) ·
[Package index](https://llmserde.org/apt/dists/stable/main/binary-amd64/Packages) ·
[Security contact](https://llmserde.org/contact.html)
