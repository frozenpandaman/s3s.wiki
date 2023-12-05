s3s may be configured to run automatically, either as a [cron job](https://en.wikipedia.org/wiki/Cron) (`-r` mode) or as a [daemon](https://en.wikipedia.org/wiki/Daemon_\(computing\)) (`-M` mode), or with other services. **If you automate s3s, please set it to auto-accept any updates and monitor it regularly.**

For more information and resources on automation, see the corresponding article on the splatnet2statink wiki: https://github.com/frozenpandaman/splatnet2statink/wiki/automation

---

For Docker support, see the following links:
- https://hub.docker.com/r/isseim/s3s
- https://github.com/frozenpandaman/s3s/pull/78
- https://github.com/frozenpandaman/splatnet2statink/wiki/automation#docker

For setup via the Arch User Repository (AUR), see here:
 - https://github.com/North-West-Wind/s3s-setup

For NixOS, see the Nix flake here:
 - https://github.com/yusdacra/s3s-flake

For Japanese-language guides regarding setup using AWS Fargate, Google Cloud Platform (GCP), Ubuntu VPS, and more, see here:
 - https://engineering.mobalab.net/2022/11/30/sync-s3s-results-regulary-using-fargate/
 - https://zenn.dev/mintommm/articles/auto-upload-splatoon-log-to-statink-via-ghactions
 - https://zenn.dev/hibikine/articles/1febb4eb03b604