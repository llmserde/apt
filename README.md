# LLMSerde CLI for Debian and Ubuntu

Use this signed APT repository to install and update `llmserde-cli` on
**amd64**. Version `0.1.0-1` requires `libc6` 2.34 or later and `libgcc-s1`
4.2 or later. It includes a manual page and dependency notices.

**First installation?** [Verify the signing key](#verify-the-signing-key)
and [add the repository](#add-the-repository) before running these commands.
If you already use this repository, you can update and try the
[document tagger](https://llmserde.org/#try) offline.

```bash
sudo apt update
sudo apt install llmserde-cli
/usr/bin/llmserde-cli --version
printf '%s\n%s' 'Suggested tags:' '{"tags":["rust","json"],}' | /usr/bin/llmserde-cli sanitize --report
```

The [direct .deb download](https://github.com/llmserde/llmserde-cli/releases/download/v0.1.0/llmserde-cli_0.1.0-1_amd64.deb)
and [checksum](https://github.com/llmserde/llmserde-cli/releases/download/v0.1.0/llmserde-cli_0.1.0-1_amd64.deb.sha256)
are available separately. To receive updates through your package manager, follow the steps below.

## Verify the signing key

Compare the archive fingerprint with the one in the
[CLI repository](https://github.com/llmserde/llmserde-cli/blob/main/APT.md).
The commands below use curl and GnuPG. If the architecture or fingerprint
check fails, stop before adding the repository.

```bash
(
set -eo pipefail
test "$(dpkg --print-architecture)" = amd64
work=$(mktemp -d)
base=https://llmserde.org/apt
key=llmserde-archive-keyring.asc
trap 'rm -f "$work/$key" && rmdir "$work"' EXIT
curl -fsSL "$base/$key" -o "$work/$key"
fingerprint=$(gpg --batch --show-keys --with-colons "$work/$key" |
  awk -F: '$1=="pub"{n++} $1=="fpr" && !fp{fp=$10} END{if(n==1)print fp}')
test "$fingerprint" = 7CAB0A1FF4AD260BB8D472A74A5F4654E562B554
sudo install -d -m 0755 /etc/apt/keyrings
sudo install -m 0644 "$work/$key" "/etc/apt/keyrings/$key"
)
```

## Add the repository

The [source definition](https://llmserde.org/apt/llmserde.sources) scopes the
key to this repository. The [preferences file](https://llmserde.org/apt/llmserde.pref)
allows the CLI at priority 100 and excludes other package names from this origin.

```bash
(
set -eo pipefail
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
)
```

If you prefer aptitude, run `sudo aptitude install llmserde-cli` in place of
the last command. If you also installed the CLI through Cargo, use
`type -a llmserde-cli` to see which executable your shell selects.

## Try it offline

Run the [document tagger example](#llmserde-cli-for-debian-and-ubuntu)
above. It returns `{"tags":["rust","json"]}`. No model account is needed.
Now try the same text without the trailing comma.

```bash
printf '%s\n%s' 'Suggested tags:' '{"tags":["rust","json"]}' | /usr/bin/llmserde-cli sanitize --report
```

The tags stay the same. Both reports record `extract_candidate` for the text
selected after the prose. Only the first records `syntax_normalization`.

Now supply two complete objects in a single reply.

```bash
printf '%s' '{"tags":["rust"]} {"tags":["json"]}' | /usr/bin/llmserde-cli sanitize --report
```

The default policy rejects this input with `ambiguous_candidates` and exits
with status 1. See the [CLI quickstart](https://llmserde.org/getting-started.html#inspect-a-cli-result)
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
