# What is in the download?

Review date 12 December 2026. This record covers the repository, gallery and app downloads for version 0.2.0.

## Installable skill

The [app downloads](../docs/install.md) contain only readable text. The original seven-file portable ZIP is unchanged. The other packages arrange the skill, license and reference material for each host. Some include app-specific display or command metadata. The skill has no executable installer, scripts, hooks, embedded media, API configuration, login flow or persistent background service. It requests no specific computer, graphics card, private style code or hardware.

Project ZIPs include a directory starting with a dot. Inspect it before extraction. The only files go under one `skills/midjourney-realism/` directory in that folder. If you already have a copy, back up local changes before replacing it. The app downloads omit author contact details. The public README credits the author and links to their profiles.

Read [the instructions](../skills/midjourney-realism/SKILL.md) and their linked references before enabling them. Text can influence an assistant’s decisions. An assistant with other tools may be able to browse or take actions independently. Review the host’s permissions and use the smallest scope that works for you.

## Repository and archives

The source package adds documentation, a gallery, research citations and proposed evaluations. The skill works without those materials. The source review checks for known credential formats, personal account details, workstation paths, private services, invisible characters, unsafe spreadsheet fields, unapproved links and executable files. Published sources and third-party authors are identified for attribution.

The checks compare the packages to the [documented variants](VALIDATION.md#app-packages), check CRCs and SHA-256 digests, reject unexpected names and unsafe paths, verify ordinary file permissions and check local links after extraction. The standalone archives use neutral timestamps. Compare the SHA-256 of your downloaded file with the entry for its exact filename in [SHA256SUMS.txt](https://github.com/jessemetcalfe/midjourney-realism/releases/download/v0.2.0/SHA256SUMS.txt).

## Gallery checks

The repository includes 17 selected JPEGs, each with a 1536-pixel long edge. The check compares each file against its reviewed copy and checks its dimensions against the source composition. It checks for EXIF, XMP, IPTC, comments, embedded thumbnails, private paths and job identifiers. The JPEGs retain basic format information such as dimensions and encoding.

The review website, private shortlist, local build scripts, raw downloads and original account metadata are excluded. The app downloads contain no images. The [image notice](../NOTICE.md) explains the scope of reuse.

Publishing a picture can make it discoverable by visual search. A distinctive prompt may also be searchable. Removing metadata does not guarantee anonymity.

## Limits

These checks do not prove that all future versions are safe. They do not audit the behaviour of websites, the underlying model or its training data, or the permissions of a receiving app. A checksum lets you compare two copies. It does not authenticate the publisher. A hosting account and Git commit metadata can identify contributors.

Official host instructions are linked in the [installation guide](../docs/install.md). The research contains outbound links to public articles, social posts and videos. External sites can change after review.
