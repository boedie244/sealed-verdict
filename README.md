# Sealed Verdict

Commit-reveal group decisions on Gno.land — votes stay sealed until the reveal phase.

Live realm (testnet): https://onyx.testnets.gno.land/r/g16zztf7dy4zp23qkgnd6jh0un33426f7dl0mvcq/sealedverdict2/sealedverdict

Realm path: `gno.land/r/g16zztf7dy4zp23qkgnd6jh0un33426f7dl0mvcq/sealedverdict2/sealedverdict`

## The problem

Open voting changes behavior. When everyone can see the current tally, later voters often follow the visible majority instead of voting their own judgment. The result can reflect momentum more than the group actually thinks.

## How it works

Sealed Verdict uses a simple commit-reveal flow with three phases, based on block height:

1. **Commit** — each voter submits only a hash: `hex(sha256("choice|salt|voterAddress"))`. The choice itself stays off-chain. One address can commit once per proposal, and a commitment cannot be changed.
2. **Reveal** — after the commit deadline and before the reveal deadline, each voter opens the vote by sending the choice and the salt. The realm checks that the choice is valid and that the hash matches the earlier commitment. A wrong reveal is rejected.
3. **Finished** — after the reveal deadline, the realm shows the revealed votes per option, the winner, and any votes that were never opened. Unrevealed votes stay sealed and are not counted.

A proposal has a title, a short description, 2 to 5 options, a commit deadline block, and a later reveal deadline block.

## Demo result

The first smoke-test proposal on the live testnet realm, "Demo: best color" (Blue vs Green), completed the full flow: one sealed commitment, one reveal, phase finished, Blue won 1-0, and there were no unrevealed votes.

## Functions

- `CreateProposal(title, description, optionsCSV, commitDeadline, revealDeadline)` creates a proposal and returns its ID. Options are comma-separated, for example `"Blue,Green"`. Deadlines are block heights.
- `HashVote(choice, salt, voterAddress)` returns the commitment hash for a vote.
- `CommitVote(proposalID, commitment)` stores a sealed commitment during the commit phase.
- `RevealVote(proposalID, choice, salt)` opens a committed vote during the reveal phase.

## Example with gnokey

```sh
PKG="gno.land/r/g16zztf7dy4zp23qkgnd6jh0un33426f7dl0mvcq/sealedverdict2/sealedverdict"
REMOTE="https://rpc.latest.testnets.gno.land:443"

# Create a proposal (replace the deadline blocks with future heights)
gnokey maketx call -pkgpath "$PKG" -func CreateProposal -args "Best color" -args "Pick one" -args "Blue,Green" -args 1737000 -args 1737100 -gas-fee 5000ugnot -gas-wanted 5000000 -chainid onyx-1 -remote "$REMOTE" YOUR_KEY

# Commit a sealed vote for proposal 1
HASH=$(printf "Blue|my-secret-salt|YOUR_G1_ADDRESS" | sha256sum | cut -d" " -f1)
gnokey maketx call -pkgpath "$PKG" -func CommitVote -args 1 -args "$HASH" -gas-fee 5000ugnot -gas-wanted 5000000 -chainid onyx-1 -remote "$REMOTE" YOUR_KEY

# Reveal it during the reveal phase
gnokey maketx call -pkgpath "$PKG" -func RevealVote -args 1 -args Blue -args my-secret-salt -gas-fee 5000ugnot -gas-wanted 5000000 -chainid onyx-1 -remote "$REMOTE" YOUR_KEY
```

## Run the tests

```sh
gno test -root-dir /path/to/gno -v .
gno fmt -w sealedverdict.gno sealedverdict_test.gno
gno lint -root-dir /path/to/gno .
```

The tests cover: commit then a correct reveal is counted, a reveal with the wrong salt is rejected, a double commit is rejected, and an early reveal is rejected.

## Limitations

- This is a testnet deployment. Do not use it for real decisions or real funds.
- Each voter must keep their salt safe until the reveal phase. If the salt is lost, the vote cannot be opened.
- Votes that are never revealed stay sealed and are not counted.
- Deadlines use block height, not wall-clock time, so phase timing depends on block production.
- One address gets one commitment per proposal. This does not by itself prove one person, one vote.
