# OpenDoor — OWASP Web Recon & Directory Discovery Platform

![OpenDoor](https://raw.githubusercontent.com/stanislav-web/OpenDoor/master/examples/screenshots/cli.png)

**OpenDoor** is an open-source CLI Web Recon & Directory Discovery Platform for authorized security work.

It supports context-aware directory discovery, subdomain enumeration, fingerprint-first scanning, WAF detection, response sniffers, response filtering, structured reports, resumable sessions, proxy and VPN transport workflows, and CI/CD-friendly exposure validation.

> Use OpenDoor only on systems you own or have explicit permission to test.

---

## Quick links

- [GitHub repository](https://github.com/stanislav-web/OpenDoor)
- [Documentation](https://opendoor.readthedocs.io/)
- [Mastering OpenDoor companion page](https://opendoor.readthedocs.io/guides/mastering-opendoor/)
- [Mastering OpenDoor Part 1 on Medium](https://medium.com/@stanisov/mastering-opendoor-context-aware-web-recon-beyond-directory-brute-force-part-1-cc13eda8cd3d)

---

## Screenshots

The screenshots below come from the **Mastering OpenDoor Part 1** local lab workflow. The lab uses `127.0.0.1:8080` and is intended for safe, reproducible, authorized testing.

### Local lab startup

![OpenDoor local lab startup](https://raw.githubusercontent.com/stanislav-web/OpenDoor/master/examples/screenshots/01-local-lab-startup.png)

**Figure 1.** Starting the deterministic OpenDoor Mastering lab on `127.0.0.1:8080`.

### Lab smoke test

![OpenDoor lab smoke test](https://raw.githubusercontent.com/stanislav-web/OpenDoor/master/examples/screenshots/02-lab-smoke-test.png)

**Figure 2.** Verifying local demo endpoints before scanning: `/admin`, `/.git/HEAD`, `/.env`, and `/uploads/`.

### Fingerprint-first discovery

![OpenDoor fingerprint summary](https://raw.githubusercontent.com/stanislav-web/OpenDoor/master/examples/screenshots/03-fingerprint-summary.png)

**Figure 3.** OpenDoor fingerprints the target before dictionary discovery starts.

### Baseline result buckets

![OpenDoor baseline result buckets](https://raw.githubusercontent.com/stanislav-web/OpenDoor/master/examples/screenshots/04-baseline-summary.png)

**Figure 4.** Baseline scan results grouped into OpenDoor buckets such as `success`, `forbidden`, `auth`, `redirect`, and `failed`.

### Response sniffer findings

![OpenDoor response sniffer findings](https://raw.githubusercontent.com/stanislav-web/OpenDoor/master/examples/screenshots/05-sniffer-findings.png)

**Figure 5.** Body-aware response sniffers classify evidence such as directory listings, exposed files, and stack traces.

### HTML report

![OpenDoor HTML report](https://raw.githubusercontent.com/stanislav-web/OpenDoor/master/examples/screenshots/06-html-report.png)

**Figure 6.** HTML report output for human review and evidence preservation.


---

## Learn more

- [Quickstart](https://opendoor.readthedocs.io/quickstart/)
- [Installation and update](https://opendoor.readthedocs.io/Installation-and-update/)
- [Practical examples](https://opendoor.readthedocs.io/examples/basic-scans/)
- [Sniffers reference](https://opendoor.readthedocs.io/Sniffers/)
- [Fingerprinting guide](https://opendoor.readthedocs.io/detection/fingerprinting/)
- [WAF detection guide](https://opendoor.readthedocs.io/detection/waf-detection/)
- [Reports](https://opendoor.readthedocs.io/concepts/reports/)
- [Network transports](https://opendoor.readthedocs.io/transports/overview/)

---

## License

OpenDoor is released under the GNU General Public License v3.0 only.
