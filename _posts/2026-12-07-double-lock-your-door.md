---
layout: post
title: "Double-lock your door: post-quantum readiness of an AWS deployment, layer by layer"
date: 2026-12-07 00:00:00 +0100
image: /images/deep-freeze-knowledge-comic.jpg
excerpt: "Last week moved the post-quantum deadline closer, and not because of a quantum computer. Layer by layer, most of a typical AWS deployment's traffic can be double-locked this week. Its signatures can't."
---

![Comic: a vast warehouse called "Deep Freeze Knowledge", tagline "Storage is cheap. Math gets better." A tapped fibre-optic cable feeds a conveyor, and a robot arm sorts giant floppy disks into two sections. On the left, an enormous frosted section under the sign "RSA · Elliptic curves – Open after Q-Day" holds disks with one rusty padlock each, labelled "VPN 2026", "Bank wires", "Patient records" and "M&A emails". On the right, a smaller section still being built, under the sign "Encryption roadmap", holds disks with two padlocks each, labelled "LLM prompts" and "Secrets". A four-armed robot sits at a desk, writing on four sheets at once next to a page headed "Lattices". Two spies in trench coats watch from a walkway. One asks: "Why keep the ones with two locks?" The other answers: "Have you seen his new abilities?" Caption: "Harvest now, decrypt later. They keep everything. Make sure to double-lock your door."](/images/deep-freeze-knowledge-comic.jpg)

Last week moved the post-quantum deadline closer, and not because of a quantum computer.

- **30 November:** Anthropic published a theoretical quantum attack on the lattice math behind ML-KEM and ML-DSA, the new NIST standards. Far from practical, and an independent review group of cryptographers says: keep migrating.
- **2 December:** The NSA, CISA and the White House cyber office said AI companies had disclosed discoveries that affect some cryptography in use today, though not as an immediate and widespread threat. Eight tech companies, from Amazon to OpenAI, backed their call to speed up the move to post-quantum cryptography.
- **3 December:** Chrome announced it will stop trusting certificate authorities with P-256 keys on 15 March 2027. Cloudflare pulled its own migration forward from 2029 to 2027.
- **5 December:** Anthropic and OpenAI said their unreleased models had found the weaknesses. They don't affect NIST's post-quantum standards, and both labs moved their own migration to the first half of 2027.

Nobody has named the affected algorithms. But the NSA's advisory tells operators to flag every elliptic curve except P-384 and P-521, and the cryptographer Filippo Valsorda reads that as the 256-bit curves most of the internet runs on being "likely broken or significantly weaker than we thought". The NSA hasn't confirmed that. If he's right, "harvest now, decrypt later" just got a shorter "later" for anything protected only by classical cryptography.

## The double lock

The fix for the traffic you send is hybrid key exchange: a classical elliptic-curve lock and a post-quantum ML-KEM lock, used together. An attacker has to break both. If the curve is weaker than we thought, ML-KEM still holds. If the lattice math ever weakens, the curve is still in the way. In TLS it's called X25519MLKEM768, and most of the pieces are already there.

## Layer by layer

Here is where a typical application deployed on AWS stands:

| Layer | Status | Next step |
| --- | --- | --- |
| Outbound calls from your code | Solved on current runtimes | Rebuild old images |
| Managed services and AI APIs | Mostly solved | Watch the third-party APIs that lag |
| Load balancers | On you | Switch to a post-quantum security policy |
| Certificates | On you, with a deadline | Replace P-256 chains before 15 March 2027 |
| Sign-in tokens | Waiting on vendors | Control who can deliver a token |
| Data at rest | On you | AES-256, algorithms in configuration |

I've left out the commands. Paste this list into your favourite AI assistant and ask for the exact checks for your setup. It's a good use of one.

**Outbound calls from your code.** OpenSSL 3.5 offers the double lock by default, and most runtimes inherit it. Python, for example, sends it first without a code change. *Check* which OpenSSL version your images ship. *Watch out* for pinned base images: Debian 12 still ships OpenSSL 3.0, which can't do it.

**Managed services and AI APIs.** AWS Secrets Manager and KMS support the double lock as soon as your client offers it, and the big AI APIs negotiated it when I checked in December. Third-party SaaS APIs vary. *Check* what every external endpoint your services call actually negotiates.

**Load balancers.** AWS load balancers only go post-quantum once a listener has a post-quantum security policy. The console now picks one by default, but the CLI, CloudFormation and the CDK still default to a classical policy from 2016, and that's how most listeners get created. *Check* the policy on every listener. *Watch out:* the new policies also drop TLS 1.0 and 1.1, so test with your oldest clients first.

**Certificates.** Chrome's deadline applies to the certificate authorities in your chain, not just your own certificate. *Check* every certificate authority in the chain for a P-256 key, and move your own server key off P-256 while you're at it. Post-quantum certificates themselves aren't available yet: the first ones for Chrome are planned for early 2027.

**Sign-in tokens.** Key exchange keeps what you send secret. Signatures prove who sent it, and sign-in is signed classically everywhere. When an AWS load balancer handles sign-in, it signs the user's claims with ES256, which runs on P-256. Identity providers typically sign ID tokens with RSA. You can't change either. *Watch out* for who can deliver a token to your app: verify the signature and the load balancer it came from, and let your services accept traffic only from the load balancer.

**Data at rest.** Symmetric encryption isn't the problem. Use AES-256, and make algorithms configuration instead of code, so the next change is a deployment rather than a rewrite.

## The cost of the second lock

About 2.3 KB more per handshake and a fraction of a millisecond of compute, once per connection. Most of those bytes are already on the wire: current clients and browsers send the post-quantum key share whether the server uses it or not.

## Caveats

- **This is a snapshot.** Vendors change their endpoints every month. Check again before you rely on it.
- **The 256-bit reading is an interpretation**, not a published attack. The official assessment is still "no immediate and widespread threat".
- **The double lock only protects what comes after.** Traffic recorded before the switch stays wherever it was filed.

## Make it a standing check, not a project

In the week I wrote this, two companies moved their timelines and a browser changed its trust rules. A one-off assessment is out of date before the slides are finished. Treat crypto posture like latency or test coverage: something that can regress.

- **Turn the checks into tests.** Negotiated key exchange per endpoint, OpenSSL version per image, policy per listener, key type per certificate authority, signing algorithm per token issuer. Run them every night and in CI, and fail the build when something falls back to a single lock.
- **Block regressions at the source.** A policy-as-code rule can reject a classical listener or an outdated image before it's merged.
- **Measure what's actually used.** AWS load balancer connection logs record the key exchange of every connection. Track the share of double-locked ones and chase the clients that stay classical.
- **Keep a vendor register.** What each vendor supports today, and its dates for post-quantum key exchange and signatures. Review it every quarter and put the dates into contracts.
- **Let an agent read the results, not decide them.** A scheduled agent can rerun the checks, compare them with last week's and draft the tickets. Pass or fail stays in the script.

The next "AI found a weakness" announcement will come. When it does, last night's run should already answer the first question: where are we still single-locked?

They keep everything. Make sure to double-lock your door.

## Sources

- Anthropic and OpenAI, [Joint statement on recent advances in cryptography](https://www.anthropic.com/news/joint-statement-cryptography), 5 December 2026.
- CISA, [Joint statement on recent advances in cryptographic and cybersecurity capabilities](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities), 2 December 2026 (ONCD, NSA, CISA).
- OpenAI, [Joint statement on transition to post-quantum cryptography](https://openai.com/index/joint-statement-post-quantum-cryptography/), 2 December 2026.
- Filippo Valsorda, [What to make of the NSA advisory](https://words.filippo.io/nsa-advisory/), 2 December 2026.
- Google, [Keeping HTTPS connections safe in Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/), 3 December 2026.
- Cloudflare, [Project Quantum Leap: Cloudflare will be fully post-quantum in 2027](https://blog.cloudflare.com/project-quantum-leap/), 3 December 2026, and [Building a post-quantum certificate authority with Merkle Tree Certificates](https://blog.cloudflare.com/pq-ca-with-mtcs/).
- MIT Technology Review, [Anthropic's bombshell cryptography breakthrough is kind of fine, actually](https://technologyreview.com/2026/12/01/1150237/anthropics-bombshell-cryptography-breakthrough-is-kind-of-fine-actually), 1 December 2026.
- AWS, [Security policies for your Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/describe-ssl-policies.html): post-quantum policies, defaults, key exchange in connection logs.
- AWS, [Authenticate users using an Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/listener-authenticate-users.html): ES256 token signature and how to verify it.
- AWS, [ML-KEM post-quantum TLS now supported in AWS KMS, ACM, and Secrets Manager](https://aws.amazon.com/blogs/security/ml-kem-post-quantum-tls-now-supported-in-aws-kms-acm-and-secrets-manager): hybrid key exchange and its cost.
- OpenSSL, [OpenSSL 3.5 alpha release announcement](https://openssl-library.org/post/2025-03-11-openssl-3.5-alpha/), and Debian, [What's new in Debian 13](https://www.debian.org/releases/trixie/release-notes/whats-new.en.html): post-quantum defaults and which Debian release ships them.
