<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ju4nxv/ju4nxv/main/assets/banner-dark.svg">
    <img src="https://raw.githubusercontent.com/ju4nxv/ju4nxv/main/assets/banner-light.svg" width="100%" alt="ju4nxv. Vulnerability research, bug bounty, coordinated disclosure.">
  </picture>
</p>

I take software apart until I know exactly what it trusts, then I prove it in my own lab. Most of my time goes to **WordPress plugins**: what a visitor with no account can reach, and what the site does with what they leave behind. The rest goes to **file parsers** and **GPU drivers**.

Reports go out through Wordfence, Patchstack, Intigriti and vendor security teams.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ju4nxv/ju4nxv/main/assets/t-cves-dark.svg">
  <img src="https://raw.githubusercontent.com/ju4nxv/ju4nxv/main/assets/t-cves-light.svg" width="100%" alt="Public CVEs">
</picture>

<a href="https://www.wordfence.com/threat-intel/vulnerabilities/id/087b83e9-9cd6-44e4-9953-3516bfc83f2b">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ju4nxv/ju4nxv/main/assets/cve-144400-dark.svg">
    <img src="https://raw.githubusercontent.com/ju4nxv/ju4nxv/main/assets/cve-144400-light.svg" width="100%" alt="CVE-2026-144400: JetFormBuilder 3.6.8.3 and earlier, stored XSS planted by a visitor with no account. CVSS 7.2. Published by Wordfence on 10 December 2026.">
  </picture>
</a>

<a href="https://patchstack.com/database/wordpress/plugin/smartcrawl-seo/vulnerability/wordpress-smartcrawl-plugin-3-17-3-broken-access-control-vulnerability">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ju4nxv/ju4nxv/main/assets/cve-147318-dark.svg">
    <img src="https://raw.githubusercontent.com/ju4nxv/ju4nxv/main/assets/cve-147318-light.svg" width="100%" alt="CVE-2026-147318: SmartCrawl SEO before 3.17.3, broken access control. CVSS 4.3. Published by Patchstack on 17 December 2026.">
  </picture>
</a>

<sub>Both are fixed. Anything still under embargo stays unnamed here.</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ju4nxv/ju4nxv/main/assets/t-precepts-dark.svg">
  <img src="https://raw.githubusercontent.com/ju4nxv/ju4nxv/main/assets/t-precepts-light.svg" width="100%" alt="Precepts">
</picture>

<table>
  <tr><td align="center"><b>I</b></td><td><b>I call nothing fallen until I have watched it fall.</b> If I only worked it out in my head, I say so.</td></tr>
  <tr><td align="center"><b>II</b></td><td><b>I do not trust silence until I have heard the bell.</b> A test that finds nothing counts only after it has caught something I knew was there.</td></tr>
  <tr><td align="center"><b>III</b></td><td><b>I mark where my light ends.</b> Every report says what I could not prove.</td></tr>
  <tr><td align="center"><b>IV</b></td><td><b>I draw my sword only where I have leave to.</b> My own lab or written permission, and the maker hears of it first.</td></tr>
  <tr><td align="center"><b>V</b></td><td><b>I do not bury my defeats.</b> When I was wrong, the page stays in the notebook, marked as wrong.</td></tr>
</table>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ju4nxv/ju4nxv/main/assets/t-blackwhite-dark.svg">
  <img src="https://raw.githubusercontent.com/ju4nxv/ju4nxv/main/assets/t-blackwhite-light.svg" width="100%" alt="Black and white">
</picture>

| ◆ Black: what I break | ◇ White: what I leave behind |
|:---|:---|
| What an anonymous visitor can reach in a WordPress plugin | **[WordPress escapes your values, not your array keys](https://github.com/ju4nxv/HackTheBox-Writeups/blob/main/research-wordpress-array-keys.md)**: original research, measured on a live install |
| Memory corruption in image and media decoders, cut down to the smallest file that triggers it | **[parsercheck](https://github.com/ju4nxv/parsercheck)**: a harness that refuses to believe a silent run |
| Privileged tools that trust the folder, the environment or the search path they were started from | **[arsenal-comunidad](https://github.com/ju4nxv/arsenal-comunidad)**: offensive security from zero, in Spanish |
| Heaps, virtual machines and ciphers, one challenge at a time | **[HackTheBox-Writeups](https://github.com/ju4nxv/HackTheBox-Writeups)**: each attack next to its defence |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ju4nxv/ju4nxv/main/assets/t-trials-dark.svg">
  <img src="https://raw.githubusercontent.com/ju4nxv/ju4nxv/main/assets/t-trials-light.svg" width="100%" alt="Trials">
</picture>

Hack The Box, as `ju5nxv`. All five are rated **Insane**.

| Challenge | Field | What it took |
|:---|:---|:---|
| **[Heapify](https://github.com/ju4nxv/HackTheBox-Writeups/blob/main/Heapify.md)** | Binary exploitation | glibc 2.35 heap with no leak, closed with FSOP House of Apple 2 |
| **[Sandcastle](https://github.com/ju4nxv/HackTheBox-Writeups/blob/main/Sandcastle.md)** | Binary exploitation | VM sandbox escape through an unbounded write |
| **[Callfuscated](https://github.com/ju4nxv/HackTheBox-Writeups/blob/main/Callfuscated.md)** | Reverse engineering | VM devirtualization and mixed boolean arithmetic |
| **[Wonky AES](https://github.com/ju4nxv/HackTheBox-Writeups/blob/main/WonkyAES.md)** | Cryptography | Differential fault analysis on AES-128 |
| **[ArtificialUniversity](https://github.com/ju4nxv/HackTheBox-Writeups/blob/main/ArtificialUniversity.md)** | Web | Seven-step chain that ends in code execution as root |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ju4nxv/ju4nxv/main/assets/footer-dark.svg">
    <img src="https://raw.githubusercontent.com/ju4nxv/ju4nxv/main/assets/footer-light.svg" width="100%" alt="An instrument that prints nothing is broken until proven otherwise.">
  </picture>
</p>
