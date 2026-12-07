---
layout: post
title: "Double-lock your door: post-quantum readiness of an AWS deployment, layer by layer"
date: 2026-12-07 00:00:00 +0100
image: /images/deep-freeze-knowledge-comic.jpg
excerpt: "Last week moved the post-quantum deadline closer, and not because of a quantum computer. Layer by layer, most of a typical AWS deployment's traffic can be double-locked this week. Its signatures can't."
---

![Comic: a vast warehouse called "Deep Freeze Knowledge", tagline "Storage is cheap. Math gets better." A tapped fibre-optic cable feeds a conveyor, and a robot arm sorts giant floppy disks into two sections. On the left, an enormous frosted section under the sign "RSA · Elliptic curves – Open after Q-Day" holds disks with one rusty padlock each, labelled "VPN 2026", "Bank wires", "Patient records" and "M&A emails". On the right, a smaller section still being built, under the sign "Encryption roadmap", holds disks with two padlocks each, labelled "LLM prompts" and "Secrets". A four-armed robot sits at a desk, writing on four sheets at once next to a page headed "Lattices". Two spies in trench coats watch from a walkway. One asks: "Why keep the ones with two locks?" The other answers: "Have you seen his new abilities?" Caption: "Harvest now, decrypt later. They keep everything. Make sure to double-lock your door."](/images/deep-freeze-knowledge-comic.jpg)

Last week moved the post-quantum deadline closer, and not because of a quantum computer.

- **30 November:** Anthropic published four papers with a theoretical quantum attack on the lattice math behind ML-KEM and ML-DSA, the new NIST standards. It only beats known attacks at sizes far beyond anything deployed, and an independent review group of 21 cryptographers recommends continuing the migration.
- **2 December:** The NSA, CISA and the White House cyber office said AI companies had disclosed discoveries that affect some cryptography in use today, while assessing them as no immediate and widespread threat. The NSA told national security systems to accelerate their move to post-quantum cryptography. Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle backed the call the same day.
- **3 December:** Chrome announced it will stop trusting certificate authorities with ECDSA P-256 keys on 15 March 2027. Cloudflare pulled its full post-quantum migration forward from 2029 to 2027.
- **5 December:** Anthropic and OpenAI said their researchers had separately found the weaknesses while testing unreleased models. The weaknesses are in the underlying math, unrelated to the lattice papers, and don't affect NIST's post-quantum standards. Both companies moved the migration of their own systems to the first half of 2027.

Nobody has named the affected algorithms. The NSA's advisory comes closest: its inventory step tells operators to flag elliptic curves other than P-384 and P-521, and EdDSA. Filippo Valsorda, who maintains Go's cryptography libraries, reads that as 256-bit curves (P-256, X25519, Ed25519) being "likely broken or significantly weaker than we thought", by a classical attack rather than a quantum one. The NSA hasn't confirmed his reading. Chrome's P-256 decision points the same way.

If he's right, "harvest now, decrypt later" just got a shorter "later" for anything protected only by classical key exchange.

## The double lock

The two padlocks in the cartoon are hybrid key exchange, X25519MLKEM768 in TLS. The client and server run a classical elliptic-curve exchange and an ML-KEM exchange at the same time and derive the session key from both. An attacker has to break both. If X25519 is weaker than we thought, ML-KEM still holds. If the lattice result ever becomes practical, the attacker still has to break X25519 as well. And the labs say what they found doesn't affect NIST's post-quantum standards.

## Layer by layer

Here is where a typical application deployed on AWS stands, from the code that makes outbound calls to the data at rest. Everything below is public or reproducible with `openssl s_client`.

| Layer | Status | Next step |
| --- | --- | --- |
| Outbound calls from your code | Solved on OpenSSL 3.5 or later | Rebuild old images |
| Managed services and AI APIs | Mostly solved | Watch the third-party APIs that lag |
| Load balancers | On you | Switch to a PQ security policy |
| Certificates | On you | Replace P-256 chains before 15 March 2027 |
| Sign-in tokens | Waiting on vendors | Control who can deliver a token |
| Data at rest | On you | AES-256, algorithms in configuration |

### Outbound calls from your code: solved on current images

OpenSSL 3.5 changed its defaults to offer X25519MLKEM768 first, and most runtimes inherit them. Take Python: I captured what its default TLS context sends with OpenSSL 3.5: X25519MLKEM768 first, with a 1,216-byte key share, and plain X25519 as the fallback. requests, httpx and boto3 all use Python's `ssl` module underneath, so they get the double lock with no code change. Debian 13 ships OpenSSL 3.5, and the official `python` images are built on it by default. Debian 12 ships OpenSSL 3.0, which has no ML-KEM.

To check an image:

```
python -c "import ssl; print(ssl.OPENSSL_VERSION)"
```

### Managed services and AI APIs: mostly solved

AWS Secrets Manager and KMS endpoints support hybrid ML-KEM key exchange, as long as the client offers it. When I checked in December, the Anthropic, OpenAI and Amazon Bedrock APIs negotiated X25519MLKEM768 too. Third-party SaaS APIs vary: some still negotiate classical key exchange only.

To check any endpoint (needs the OpenSSL 3.5 command-line tool):

```
openssl s_client -connect api.example.com:443 </dev/null 2>&1 | grep -i mlkem
```

A line with `X25519MLKEM768` means double-locked. No output means classical only.

### Load balancers: on you

AWS Application and Network Load Balancers have supported hybrid ML-KEM since November 2025, but only with a PQ security policy on the listener. The console now picks one by default (`ELBSecurityPolicy-TLS13-1-2-Res-PQ-2025-09`). Listeners created with the AWS CLI, CloudFormation or the CDK still get `ELBSecurityPolicy-2016-08`, and infrastructure as code is how most teams create them.

Check with `aws elbv2 describe-listeners --load-balancer-arn <arn> --query 'Listeners[].SslPolicy'`, then change the policy in your templates rather than by hand. Test first: these policies also drop TLS 1.0 and 1.1 and the older ciphers the 2016 policy still allows, so very old clients will stop connecting.

### Certificates: on you, with a deadline

Check every certificate authority in your chain for a P-256 key before 15 March 2027:

```
openssl s_client -connect your.host:443 -showcerts </dev/null 2>/dev/null | grep -E '^ *[0-9]+ s:|a:PKEY'
```

Entry 0 is your own certificate. If any entry from 1 up shows a 256-bit EC key, Chrome will stop trusting that chain, so get a new certificate through a P-384 or RSA intermediate. Chrome also recommends moving your own server key off P-256.

Post-quantum certificates themselves aren't available yet. No public certificate authority issues them, and Cloudflare plans the first ones for Chrome's new quantum-resistant root store in early 2027.

### Sign-in tokens: waiting on vendors

Key exchange keeps what you send secret. Signatures prove who sent it, and sign-in is signed classically everywhere:

- **The load balancer's token.** When an AWS Application Load Balancer handles OIDC sign-in, it passes the user's claims to your app as a JWT in the `x-amzn-oidc-data` header, signed with ES256: ECDSA on P-256, one of the curves the NSA's list leaves out. The documentation offers no other algorithm.
- **Identity providers.** ID tokens are typically signed with RS256. RSA isn't on the NSA's list, but it isn't post-quantum either.

A forged signature isn't a "decrypt later" problem: it matters the day someone can forge one. Until vendors ship ML-DSA, the controls you have are the ones AWS already recommends for that token: verify the signature and check that the `signer` field holds your load balancer's ARN, and let your targets accept traffic only from the load balancer's security group. A token nobody else can deliver to your app is much harder to abuse, whatever curve signed it.

### Data at rest: on you

Symmetric encryption isn't the problem. Move data at rest to AES-256, and make signing and encryption algorithms configuration instead of code, so the next change is a deployment rather than a rewrite. In my experience that's a week or two.

## The arithmetic

The second padlock is cheap:

- **Bytes.** The client adds an ML-KEM-768 public key (1,184 bytes) to its hello, and the server adds a ciphertext (1,088 bytes) to its reply: about 2.3 KB more per handshake.
- **Time.** AWS puts the extra compute at about 80 to 150 microseconds.
- **Frequency.** A handshake happens once per connection. A service that reuses its connections pays it once for hundreds of calls.

Most of those bytes are already on the wire. OpenSSL 3.5 clients and current browsers send the ML-KEM key share in every client hello, whether the server uses it or not. Turning it on at the server adds the 1,088-byte reply and puts the client's 1,184 bytes to use.

## Caveats

- **A snapshot.** Vendors are changing their endpoints fast. Rerun the checks before you rely on them.
- **The 256-bit reading is an interpretation.** It comes from the wording of the NSA's advisory and Chrome's decision, not from a published attack. The official assessment is still "no immediate and widespread threat".
- **Hybrid only protects what comes after.** Traffic recorded before the switch stays wherever it was filed.
- **768 isn't the top level.** The lattice review group recommends the highest security level you can afford, and the NSA wants ML-KEM-1024 for national security systems. X25519MLKEM768 is what clients and endpoints widely support today.

## Make it a standing check, not a project

Everything above is a snapshot. In the week I wrote it, two companies moved their timelines and a browser changed its trust rules. A one-off assessment is out of date before the slides are finished. Crypto posture is a property of your system that can regress, like latency or test coverage, so treat it the same way:

- **Turn the checks into tests.** The commands above fit in one small script: the negotiated group for every endpoint you call, the OpenSSL version in every image, the policy on every listener, the key type of every certificate authority in your chains, the signing algorithm of every token issuer. Run it every night and in CI, and fail the build when something falls back to a single lock.
- **Block regressions at the source.** A policy-as-code rule on your templates (cfn-guard, OPA or Checkov) can reject a listener with a classical policy, or an image below OpenSSL 3.5, before it's merged. Teams create load balancers faster than anyone reviews them.
- **Measure what's actually negotiated.** An endpoint that offers the double lock isn't the same as clients that use it. Application Load Balancer connection logs record the key exchange of every connection. Track the share of hybrid handshakes over time, and go after the clients that stay classical.
- **Keep a vendor register.** One line per vendor: what it negotiates today, what it signs with, and its dates for ML-KEM and ML-DSA. Review it every quarter, and put the dates into contracts and renewals.
- **Let an agent read the results, not decide them.** A scheduled agent can rerun the script, compare the results with last week's, read vendor changelogs and draft the tickets. The pass or fail stays in the script. The agent explains the difference.

The next "AI found a weakness" announcement will come. When it does, last night's run should already answer the first question: where are we still single-locked?

## What I'd do

1. **Check today, then schedule it.** Run the commands above against your own images and endpoints, then put them into a nightly job.
2. **Switch listeners this week.** Move load balancers to a PQ policy in your templates, after a test with your oldest clients.
3. **Fix certificate chains before March.** Look for P-256 certificate authorities, and move server keys off P-256.
4. **Rebuild on OpenSSL 3.5 or later.** For Python that means Debian 13 based images.
5. **Make algorithms configuration.** Key exchange groups, JWT algorithms, key types. Crypto-agility is the only plan that survives the next announcement.
6. **Ask vendors for dates in writing.** ML-KEM on every endpoint, ML-DSA for tokens and certificates.
7. **Assume your classical-only traffic is on a shelf.** Decide what in it has to stay secret, and for how long.

They keep everything. Make sure to double-lock your door.

## Sources

- Anthropic and OpenAI, [Joint statement on recent advances in cryptography](https://www.anthropic.com/news/joint-statement-cryptography), 5 December 2026: weaknesses found while testing unreleased models, unrelated to the lattice papers, NIST post-quantum standards unaffected, own migration in the first half of 2027.
- CISA, [Joint statement on recent advances in cryptographic and cybersecurity capabilities](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities), 2 December 2026 (ONCD, NSA, CISA).
- OpenAI, [Joint statement on transition to post-quantum cryptography](https://openai.com/index/joint-statement-post-quantum-cryptography/), 2 December 2026: Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle.
- Filippo Valsorda, [What to make of the NSA advisory](https://words.filippo.io/nsa-advisory/), 2 December 2026: the curve list in the NSA's "Immediate Actions to Push Toward Post-Quantum" and his reading of it.
- Bruce Schneier, [NSA urging transition to post-quantum cryptography](https://schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html), 3 December 2026: the advisory's inventory list quoted in full.
- Google, [Keeping HTTPS connections safe in Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/), 3 December 2026: P-256 certificate authorities distrusted from 15 March 2027.
- Cloudflare, [Project Quantum Leap: Cloudflare will be fully post-quantum in 2027](https://blog.cloudflare.com/project-quantum-leap/), 3 December 2026, and [Building a post-quantum certificate authority with Merkle Tree Certificates](https://blog.cloudflare.com/pq-ca-with-mtcs/): post-quantum certificates targeted for early 2027.
- MIT Technology Review, [Anthropic's bombshell cryptography breakthrough is kind of fine, actually](https://technologyreview.com/2026/12/01/1150237/anthropics-bombshell-cryptography-breakthrough-is-kind-of-fine-actually), 1 December 2026, and CSO Online, [Anthropic's AI-driven cryptography breakthrough puts enterprise crypto-agility to the test](https://www.csoonline.com/article/4255093/anthropics-ai-driven-cryptography-breakthrough-puts-enterprise-crypto-agility-to-the-test.html), 1 December 2026: the lattice papers and the review group's assessment.
- AWS, [Application and Network Load Balancers now support post-quantum key exchange for TLS](https://aws.amazon.com/about-aws/whats-new/2025/11/network-load-balancers-post-quantum-key-exchange-tls), 21 November 2025, and [Security policies for your Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/describe-ssl-policies.html): PQ policies, console and CLI/CloudFormation/CDK defaults, key exchange in connection logs.
- AWS, [Authenticate users using an Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/listener-authenticate-users.html): ES256 on `x-amzn-oidc-data`, signer check, security groups.
- AWS, [Post-quantum TLS in Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/pqtls.html), and [ML-KEM post-quantum TLS now supported in AWS KMS, ACM, and Secrets Manager](https://aws.amazon.com/blogs/security/ml-kem-post-quantum-tls-now-supported-in-aws-kms-acm-and-secrets-manager): hybrid key exchange, 80 to 150 microseconds of extra compute.
- OpenSSL, [OpenSSL 3.5 alpha release announcement](https://openssl-library.org/post/2025-03-11-openssl-3.5-alpha/): default key shares X25519MLKEM768 and X25519.
- Debian, [What's new in Debian 13](https://www.debian.org/releases/trixie/release-notes/whats-new.en.html): OpenSSL 3.0 in Debian 12, 3.5 in Debian 13.
- NIST, [FIPS 203, Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://csrc.nist.gov/pubs/fips/203/final): ML-KEM-768 key and ciphertext sizes.
