# Bloodfinch

**Spyware you can trust.**

In December 2026, Anthropic [said sorry](https://cyberinsider.com/anthropic-removes-claude-desktop-device-fingerprinting/) for a hidden device scanner in Claude Desktop, and admitted its code was broader than it needed to be.

So I rewrote it in [Blood](https://blood-lang.org). Mine is exactly as broad as it needs to be.

```
$ ./bloodfinch
scanning your computer...

  machine ID      none of my business
  VPN             good for you
  serial number   also none of my business
  graphics card   nice, probably
  memory          forgot
  disk            it's full, isn't it
  antivirus       should've caught Claude
  country         Earth
  time zone       too late to say sorry
  work laptop     tell your boss I said hi
  TPM key         who the fuck asks for that
  sent to         nobody

fuck you, anthropic.
```

## Can it phone home?

No. [`package.blood`](package.blood) lets it print and nothing else. Ask for the network, your files or your settings, and Blood won't compile it:

```
rejected service_wiring: cannot provide `std.sys.Net`: package does not declare capability `.Net`
```

## Get spied on

You need a Mac with Apple silicon or a Linux machine, Clang 16 or newer, and Blood 0.0.26.

```sh
blood build bloodfinch.main --release -o bloodfinch
./bloodfinch
```

## FAQ

**Is this Anthropic's code?** No, it's a joke. It contains none of their code and has nothing to do with them.

**What does it collect?** Nothing. It doesn't even look.

**How do I opt out?** You never opted in. That's the point.

**Why?** Nobody asked. They didn't either.
