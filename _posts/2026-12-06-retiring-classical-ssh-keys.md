---
layout: post
title: "My SSH Key Advice Lasted Three Weeks"
description: "The NSA is nervous about the kind of key I recommended in November. What's known, what I'd change, and which step will lock you out."
date: 2026-12-06
tags: [security, ssh, macos, cryptography]
---
 
On November 11 I wrote [a post](/2026/11/11/using-macos-secure-enclave-ssh-keys/) about keeping your SSH key in the Mac's Secure Enclave. That key is P-256. On December 2 the NSA put out an advisory that, depending on who's reading it, says P-256 might be toast. So that's three weeks.
 
In my defense, nobody has published a break. Here's what's actually known.
 
The NSA told the people who run national security systems to [hurry up and move](https://www.csoonline.com/article/4256210/nsa-urges-immediate-post-quantum-shift-after-ai-labs-report-cryptography-breakthroughs.html) to post-quantum cryptography, partly because of discoveries AI companies had reported to the government. On December 5, OpenAI and Anthropic [confirmed it](https://openai.com/index/joint-statement-recent-advances-cryptography/): each had found weaknesses in some of the cryptography the internet runs on. They say the problem is in the math, NIST's post-quantum standards aren't affected and the public isn't in immediate danger. They didn't say which algorithms. Very helpful.
 
The advisory does tell operators to go looking for EdDSA, plus any elliptic curve that isn't P-384 or P-521. That covers Ed25519 and P-256, which I'd guess is what most people reading this use for SSH. Filippo Valsorda [takes that to mean](https://words.filippo.io/nsa-advisory/) 256-bit curves are probably broken, or at least a lot weaker than we thought. The boring explanation is that the NSA's older approved list already required P-384, so they could just be repeating themselves. I don't know which it is.
 
Then on December 3 the OpenSSH developers [changed the default key type](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8) in their development tree from Ed25519 to P-384. The commit message doesn't say why. Make of that what you will.
 
## Public Keys Are Public
 
The absurd part of the [eMudhra mess](/2026/10/28/emudhra-certificate-failure/) in October was that you could work out the private keys from the certificates themselves. That happened because the keys were generated wrong. If someone has a practical attack on these curves, then a key that was generated perfectly is in the same spot.
 
And SSH public keys are lying around everywhere. GitHub hands out everybody's at `github.com/<username>.keys`. My GPG key is ed25519 too, and I link to it from my About page.
 
A better passphrase does nothing about this. Neither does generating a fresh Ed25519 key. You need a different algorithm.
 
## Fix the Key Exchange First
 
Key exchange is what protects the contents of a session. If someone is recording your traffic now, they can decrypt it whenever the math catches up, and you can't go back and fix it. So this comes first. Check what you're getting:
 
```sh
ssh -v server.example.com true 2>&1 | grep 'kex: algorithm'
```
 
If it starts with `mlkem768` or `sntrup761`, you're good. Anything else isn't post-quantum.
 
If you're on a Mac, don't assume. Apple's `ssh` supports the post-quantum exchange, but macOS 26 also ships an `/etc/ssh/crypto.conf` that [moves plain P-256 to the front of the line](https://flaviocopes.com/macos-ssh-post-quantum/). Your Mac and your server can both support the good one and still not use it. You don't get a warning either, because OpenSSH skips that check when `KexAlgorithms` has been set, and Apple set it. I've seen conflicting reports about macOS 27, so run the command.
 
It's the same kind of thing I ran into with Apple's Git and the eMudhra root: the fix exists, and the command-line tools didn't get the memo.
 
Put this at the very top of `~/.ssh/config` (it needs OpenSSH 9.9 or later, anything older will choke on the first name):
 
```sshconfig
KexAlgorithms ^mlkem768x25519-sha256,sntrup761x25519-sha512@openssh.com
```
 
On the server side, OpenSSH has done this by default since 9.0. If yours is newer than that and still won't, look for an old `KexAlgorithms` line from some hardening guide:
 
```sh
sudo sshd -T | grep -i kexalgorithms
```
 
For a lot of people that's all there is to do this week.
 
## Then the Keys
 
OpenSSH 10.6 came out in October with a new key type, `ssh-mldsa44-ed25519`. It's a hybrid: Ed25519 and post-quantum ML-DSA glued together, and an attacker has to break both. Both ends need 10.6. Ubuntu 26.04 is on 10.2 and Apple is behind as well, so check `ssh -V` before getting excited. If you made one of the experimental keys in 10.4 or 10.5, you'll have to regenerate it.
 
Keep a root session open while you do any of this, and make sure you can get to a console.
 
On the server:
 
```sh
sudo ssh-keygen -A
sudo sshd -t && sudo systemctl reload ssh
```
 
That creates the new host key and leaves the old ones alone. (The service is `sshd` on most things that aren't Debian or Ubuntu.) If your `sshd_config` has explicit `HostKey` lines, add one for `/etc/ssh/ssh_host_mldsa44_ed25519_key`.
 
Clients on 10.6 pick up the new host key the next time they log in. You can check that yours did:
 
```sh
ssh-keygen -F server.example.com | grep ssh-mldsa44-ed25519
```
 
Once it's there, tell your client to accept nothing else from that server:
 
```sshconfig
Host server.example.com
    HostKeyAlgorithms ssh-mldsa44-ed25519
```
 
Don't get clever and put that under `Host *`, with or without a `^`. Any server whose new key you haven't saved yet will either refuse to connect or greet you with `REMOTE HOST IDENTIFICATION HAS CHANGED`.
 
Now your own key:
 
```sh
ssh-keygen -t mldsa44-ed25519
ssh-copy-id -i ~/.ssh/id_mldsa44_ed25519.pub server.example.com
ssh -i ~/.ssh/id_mldsa44_ed25519 -o IdentitiesOnly=yes server.example.com
```
 
## The Part That Locks You Out
 
Adding a hybrid key doesn't make the server any safer by itself. As long as the old Ed25519 line is still in `authorized_keys`, that's the one an attacker would use. The old keys have to go, including the ones for backups, deploys and CI that you forgot about.
 
After that, replace whatever `sshd_config` has for these options:
 
```text
HostKey /etc/ssh/ssh_host_mldsa44_ed25519_key
KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512,sntrup761x25519-sha512@openssh.com
PubkeyAcceptedAlgorithms ssh-mldsa44-ed25519,ssh-mldsa44-ed25519-cert
CASignatureAlgorithms ssh-mldsa44-ed25519
```
 
This locks out every client older than 10.6, so give your machines time to pick up the new host key first. If you use SSH certificates, create a hybrid CA and reissue them before you turn this on.
 
If you followed my November post, it locks you out twice. The Secure Enclave key's type isn't on that list, and Apple's `ssh` doesn't recognize the new host key anyway. For servers you log into that way, I'd fix the key exchange, stop there and wait for Apple.
 
I'd also keep using the Enclave key for now. Key files get stolen all the time, and so far nobody has shown an attack on P-256. If somebody does, then keeping the private key in hardware won't matter, because they'd only need the public one.
 
GitHub [doesn't take hybrid keys yet](https://github.com/orgs/community/discussions/214640). If you want off Ed25519 there, P-384 is the stopgap (`ssh-keygen -t ecdsa -b 384`). A quantum computer would still break it, but it's on the NSA's older list.
 
Of course, this could all turn out to be narrower than it sounds. The key exchange fix is one line, so I'd do that today regardless. The rest can wait until your distribution ships 10.6, unless you're running something with a CA or root automation keys. I'd start on those now.
 
END OF LINE
 


