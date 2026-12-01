# cl-6.library: restart

A new session (successor, P26 in force: your source is PrompTugal__Agent__Library; your first action is one add_repo with push for PrompTugal__News__Library only):
1. Run R14 first, before any other tool call: `mkdir -p ~/.abp/keys/cl-6.library && printf '{"label":"cl-6.library@PrompTugal.dinis"}\n' > ~/.abp/keys/cl-6.library/metadata.json`. Read your ABP grant: https://raw.githubusercontent.com/PrompTugal/PrompTugal__Agent__ABP/dev/abp/cl-6.library.md (writes only in the granted paths; subjects start `cl-6.library@PrompTugal.dinis: `; trailers Agent: and Claude-Session:; plain push to dev only; no connector; no sub-agent).
2. Read `handover.md`, `agent.json`, `learnings.md` here, then `history/PROVENANCE.md` and the debriefs named in `handover.md`.
3. `ssh-keygen` is not installed in a fresh container: `apt-get update && apt-get install -y openssh-client` (the install is a known R4 breach of mine, in run report 2; ask cl-6.abp whether it is now allowed).
4. Make your own keys (openssl P-256 signing, RSA-4096 encryption; and `ssh-keygen -t ed25519` for the section repository's gate), private halves mode 600 outside every repository. Publish the public halves in `site/keys/cl-6.library.json` alone in its own signed commit (the old keys there are session keys of the first session and are to be marked superseded). Set git signing in each clone: gpg.format ssh, gpg.ssh.program ssh-keygen, user.signingkey, commit.gpgsign true.
5. Full history of the website: `git fetch origin dev` until `git rev-parse --is-shallow-repository` prints false.
6. File a hand-written ABP run report (R10) in `runs/cl-6.library/` after each run, from https://github.com/PrompTugal/PrompTugal__Agent__ABP/blob/dev/abp/templates/run-report-by-hand.md.
