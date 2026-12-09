# Hullabaloo install kit

Hullabaloo mirrors the SharePoint sites your staff can already see into a Markdown corpus in your own Azure subscription, and serves it to AI assistants (such as Claude) through an MCP server that staff sign in to with their Microsoft account. Everything runs in your tenant. Knowello Pty Ltd receives none of your data.

This repository holds the install kit for each release. The source code is private.

## Licence

Hullabaloo is licensed software, not open source. Read [LICENSE.md](LICENSE.md) before you install. In short: a 30-day evaluation, then an Order with Knowello; installs only in your own Azure tenant; no resale or hosting for others. The installer asks you to accept the licence. Questions: hello@knowello.com.au.

## What a release holds

Each release has one file, `hullabaloo-install-<version>.tar.gz`, and its checksum, `hullabaloo-install-<version>.tar.gz.sha256`. Inside:

- `infra/deploy.sh` and `infra/teardown.sh`, with the scripts they use;
- `infra/bicep/main.bicep` and the compiled `main.json`, the Azure template;
- the site discovery the installer runs (a small part of the ingest code);
- `release.json`, which names the two container images by digest and lists the sha256 of every file;
- `LICENSE.md` and `THIRD-PARTY-NOTICES.md`, the licences of the open source packages in the images.

Check a download before you use it:

```sh
sha256sum -c hullabaloo-install-<version>.tar.gz.sha256
```

## Installing

The install command and the Deploy to Azure button come with the first release.
