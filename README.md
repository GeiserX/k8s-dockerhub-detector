<p align="center">
  <img src="docs/images/banner.svg" alt="k8s-dockerhub-detector banner" width="900"/>
</p>

<h1 align="center">k8s-dockerhub-detector</h1>

<p align="center">Lists every pod in a Kubernetes cluster that still pulls images from Docker Hub, so you can move them before the pull rate limit bites.</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/GeiserX/k8s-dockerhub-detector" alt="License"></a>
</p>

---

A bash script over `kubectl`: it reads the images of the containers and init containers of every pod, treats an image with no registry host (or with `docker.io`) as Docker Hub, prints the matching pods grouped by namespace, and ends with totals of all and of distinct Docker Hub images.

## Quick start

```bash
curl -O https://raw.githubusercontent.com/GeiserX/k8s-dockerhub-detector/main/inspector.sh
bash inspector.sh              # every namespace; add -n <namespace> for one
```

Needs `kubectl` pointed at the cluster and bash 4 or newer (the script uses associative arrays; macOS ships bash 3.2, so use Homebrew's bash there).

## Origin

Written and run in early 2025, when Docker announced that unauthenticated pulls would drop to 10 per hour per IPv4 address (from the 100 per 6 hours set in November 2020) starting 1 April 2025. Clusters that pulled everything from Docker Hub had weeks to find and move those images, and this script was the inventory. Docker then postponed the change and kept the 2020 limits, but the need to know what still pulls from Docker Hub did not go away. The script was published here on 26 April 2025, after it had done that job.

## Support this project

Some links below are referral links — using them supports this project at no extra cost to you.

- [Hostinger VPS](https://www.hostinger.com/vps-hosting?REFERRALCODE=ZETQINFOOMAB): up to 20% off your first 12+ month plan (new customers), for a Linux VPS to run a small k3s cluster.
- [Railway](https://railway.com?referralCode=QfZlHJ): $20 credit when you upgrade to a paid plan, for running containers as managed services, no cluster to look after.

Every GeiserX discount and way to help is on [geiserx.github.io/referrals](https://geiserx.github.io/referrals/).

[CashPilot](https://github.com/GeiserX/CashPilot) is a self-hosted dashboard that runs passive-income apps on hardware you already have. What it earns depends on your country, ISP and hardware. Its sign-up links are referral links that also support these projects.

A star on GitHub helps other people find the project. You can also back the work on [GitHub Sponsors](https://github.com/sponsors/geiserx) or [Buy Me a Coffee](https://www.buymeacoffee.com/geiser).

## License

[GPL-3.0-or-later](LICENSE)
