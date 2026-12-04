<p align="center">
  <a href="https://henedo.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Henedo/.github/main/assets/banner-dark.png">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Henedo/.github/main/assets/banner-light.png">
      <img alt="Henedo. The living memory of your family. End-to-end encrypted, and passed on to the people you choose. Here we publish what lets you check us." src="https://raw.githubusercontent.com/Henedo/.github/main/assets/banner-light.png" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://henedo.com"><b>henedo.com</b></a>
  &nbsp;·&nbsp;
  <a href="https://henedo.com/how-it-works/">How it works</a>
  &nbsp;·&nbsp;
  <a href="https://henedo.com/security/">Security</a>
  &nbsp;·&nbsp;
  <a href="https://henedo.com/architecture/">Architecture</a>
  &nbsp;·&nbsp;
  <a href="https://henedo.com/transparency/">Transparency</a>
  &nbsp;·&nbsp;
  <a href="https://x.com/Henedo_com">X</a>
</p>

<br>

A family's memory lives in thousands of photos, a few voice notes, some letters, and the stories only certain people can tell. **Henedo** keeps all of it in one private place, connected to the people and places behind it, and carries it to the next generation: a journal, a guided Life Story that becomes a book, questions your family can answer in their own voice, and what you choose to pass on to each person you love.

Everything is encrypted on your device before it leaves it, with keys Henedo never holds. That is a promise you should be able to check rather than take on trust, so this is where we publish the means to check it.

## Open source

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Henedo/security">security</a></h3>
      How Henedo protects what you keep: the complete security whitepaper, the threat model, what Henedo can and cannot read, the vulnerability disclosure policy and the trust anchors.
      <br><br>
      <a href="https://github.com/Henedo/security/actions/workflows/in-sync.yml"><img alt="In sync with henedo.com" src="https://github.com/Henedo/security/actions/workflows/in-sync.yml/badge.svg"></a>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Henedo/transparency">transparency</a></h3>
      Verify that the code henedo.com serves is the code Henedo signed, file by file, against a pinned key and the public log. A witness re-checks it every six hours.
      <br><br>
      <a href="https://github.com/Henedo/transparency/actions/workflows/witness.yml"><img alt="Witness" src="https://github.com/Henedo/transparency/actions/workflows/witness.yml/badge.svg"></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Henedo/offline-reader">offline-reader</a></h3>
      Open your Henedo export without Henedo: the standalone reader that runs in your browser with no network, and the SHA-256 of every build ever published.
      <br><br>
      <a href="https://github.com/Henedo/offline-reader/actions/workflows/verify.yml"><img alt="Verify" src="https://github.com/Henedo/offline-reader/actions/workflows/verify.yml/badge.svg"></a>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Henedo/dcp">dcp</a></h3>
      The Digital Continuity Protocol: the open specification behind Henedo, for passing on encrypted information when its owner can no longer act, without any party holding both the keys and the decision.
      <br><br>
      <a href="https://github.com/Henedo/dcp/blob/main/SPECIFICATION.md"><img alt="Version 1.1.1" src="https://img.shields.io/badge/version-1.1.1_draft-b14e02?style=flat-square&labelColor=1a1a1a"></a>
    </td>
  </tr>
</table>

## Check us in one command

```bash
npx github:Henedo/transparency
```

It downloads every file henedo.com serves, about 1,200 of them, checks each against the release manifest Henedo signed offline, and confirms the public log holds the same manifest. It needs Node.js 22 or later and installs nothing else.

## What we hold ourselves to

<table>
  <tr>
    <td width="33%" valign="top">
      <b>Your keys stay with you.</b><br>
      Private content is encrypted in your browser, and Henedo stores the ciphertext. Our schedule decides when something you passed on becomes available; the access key you handed over is what opens it.
    </td>
    <td width="33%" valign="top">
      <b>Every request proves who is asking.</b><br>
      A sign-in token alone opens nothing private. Each operation checks a live session, the second factor you set, ownership and the current grant, and signed content is verified before it is opened.
    </td>
    <td width="33%" valign="top">
      <b>Leaving is always possible.</b><br>
      Everything you keep can leave as a signed, encrypted package, with a reader that opens it offline with your recovery key. We would rather you stay because you want to.
    </td>
  </tr>
</table>

Post-quantum where it counts: sharing between people uses hybrid X25519 and ML-KEM-768, and what you pass on is signed with Ed25519 and ML-DSA-65. No independent audit has been completed yet; when one is, its report will be published in [Henedo/security](https://github.com/Henedo/security/tree/main/audits).

## Report a vulnerability

Email [security@henedo.com](mailto:security@henedo.com) or use **Report a vulnerability** on any repository's Security tab. Please never open a public issue. Our [disclosure policy](https://github.com/Henedo/security/blob/main/POLICY.md) includes safe harbour for good-faith research, and [security.txt](https://henedo.com/.well-known/security.txt) has the machine-readable version.

## Contact

[support@henedo.com](mailto:support@henedo.com) for help with your account &nbsp;·&nbsp;
[privacy@henedo.com](mailto:privacy@henedo.com) for personal data &nbsp;·&nbsp;
[press@henedo.com](mailto:press@henedo.com) for press &nbsp;·&nbsp;
[hello@henedo.com](mailto:hello@henedo.com) for everything else

<sub>Henedo is made by Henedo Inc. The Henedo service itself is not open source; the repositories above are.</sub>
