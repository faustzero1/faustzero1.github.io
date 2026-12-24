# [Linux] How I stopped git asking for my SSH passphrase (no systemd)

```
Date-published: 2026-12-15 23:13
Tags: #Linux
Related: 2026-12-16-rustdesk-display-server-tty-alpine-linux 2026-12-19-loginctl-reboot-without-sudo-doas
```

---

> **TL;DR:** Alpine with OpenRC and a bare `startx` session never starts an ssh-agent, so git asks for the SSH key passphrase on every commit and push. The fix is `AddKeysToAgent yes` in `~/.ssh/config` and `exec ssh-agent dwm` in `~/.xinitrc`. Now I type it once per session.

## 0x01. SYMPTOM

My site repo pushes to two places, GitHub and Codeberg:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~/Project/~faustzero1/faustzero.one $</span> git remote -v
origin  ssh://git@codeberg.org/faustzero1/pages.git (fetch)
origin  git@github.com:faustzero1/faustzero1.github.io.git (push)
origin  git@codeberg.org:faustzero1/pages.git (push)
<span class="p">x13 ~/Project/~faustzero1/faustzero.one $</span> git config --get gpg.format
ssh</div></div>

I also sign my commits with the same SSH key. So for one change, the prompts stacked up:

| Action | Passphrase prompts |
|---|---|
| `git commit` (signing) | 1 |
| `git push` to GitHub | 1 |
| `git push` to Codeberg | 1 |

Three times for one change. Each one pulled me out of whatever I was in the middle of.

## 0x02. ROOT CAUSE

The passphrase on the key is fine. What was missing is an ssh-agent: a small background process that holds the unlocked key in memory, so ssh doesn't have to ask again.

Full desktop environments usually start one at login. My laptop runs Alpine with OpenRC, and I start dwm with a plain `startx`. Nothing in that chain starts an agent. ssh finds the agent through `SSH_AUTH_SOCK`, and in a fresh terminal that variable was empty:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> echo $SSH_AUTH_SOCK
<span class="c">(empty line)</span>
<span class="p">x13 ~ $</span> ssh-add -l
Could not open a connection to your authentication agent.</div></div>

## 0x03. WRONG TURN: AN AGENT IN ONE PANE

First test: start an agent by hand inside my tmux panel, then clone two repos.

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">tmux pane</div><div class="fz-pane-body"><span class="p">x13 ~/Project/~faustzero1/NEW $</span> eval "$(ssh-agent -s)"
Agent pid 15953
<span class="p">x13 ~/Project/~faustzero1/NEW $</span> git clone git@github.com:faustzero1/faustzero1.github.io.git
Cloning into 'faustzero1.github.io'...
Enter passphrase for key '/home/fz1/.ssh/id_ed25519':
<span class="c">[clone output]</span>
<span class="p">x13 ~/Project/~faustzero1/NEW $</span> git clone git@github.com:faustzero1/dotfiles
Cloning into 'dotfiles'...
<span class="c">[clone output, no prompt]</span></div></div>

The first clone asked, the second didn't. But only that pane knew about the agent. A new `st` window still had an empty `SSH_AUTH_SOCK`.

`ssh-agent -s` starts the agent and prints shell commands that set `SSH_AUTH_SOCK`. `eval` runs those commands in the current shell. A process passes its environment down to its children, never up or sideways. So only that shell, and whatever it starts, can find the agent.

## 0x04. FIX

Start the agent at the top of the X session, so every window inherits it. Two files.

`~/.ssh/config` tells ssh to hand the key to the agent the first time it unlocks it:

```
Host *
    AddKeysToAgent yes
```

`~/.xinitrc` starts the agent. Change your `exec dwm` line to:

```
exec ssh-agent dwm
```

When you give ssh-agent a command, it sets `SSH_AUTH_SOCK`, runs the command as its child, and exits when that command ends. dwm and everything I open from it (st, tmux, git) can see the agent, and the agent goes away when I leave X. An agent started with `eval` keeps running after logout.

My `.xinitrc` wraps the whole desktop in one D-Bus session, so the line sits at the end of that block:

```
exec dbus-run-session sh -c '
	...
	exec ssh-agent dwm
'
```

Then:

1. `tmux kill-server`. Panes in a tmux server that was already running keep their old environment.
2. Exit dwm and run `startx` again.
3. Open a new `st` and run `echo $SSH_AUTH_SOCK`. It prints a path now.

## 0x05. THE COMMIT-FIRST TRAP

After the restart I committed, then pushed. Both still asked:

<img src="../img/2026-12-15-ssh-agent/double-prompt.webp" alt="Terminal in my dotfiles repo: git commit asks for the passphrase of id_ed25519, then git push asks for it again before pushing to GitHub" width="1370" height="437" loading="lazy" style="height:auto;border:1px solid #333">

The two prompts look almost the same, but two different programs printed them:

| Prompt | Printed by | Adds the key to the agent? |
|---|---|---|
| `Enter passphrase for "…"` on commit | `ssh-keygen`, signing the commit | No |
| `Enter passphrase for key '…'` on push | `ssh` | Yes, because of `AddKeysToAgent` |

Both use the key once it's in the agent. Only `ssh` puts it there. So if you commit before your first push, you type the passphrase twice. After that push, the key sits in the agent and signing uses it too.

`ssh-add` skips the trap. It asks for the passphrase and adds the key to the agent right away.

## 0x06. WHY I RUN ssh-add BY HAND

I could put `ssh-add` in my shell rc, so the first terminal after `startx` asks once. I don't. I'd rather keep the key locked until I need it. When I'm about to commit, I run:

```
ssh-add
```

One passphrase, then commits and pushes to both remotes go through without another prompt until I leave X.

The passphrase stays on the key too. Without it, anyone who copies `~/.ssh/id_ed25519` can push as me.

## 0x07. NOTE TO SELF

Before editing config, check whether the process that should do the job is running at all. Here that check was one `echo $SSH_AUTH_SOCK`.

Keep Moving Forward.
