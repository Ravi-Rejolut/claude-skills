# Gather

Read the base branch from the PR metadata. Never assume it.

## PR mode

```bash
git fetch origin
gh pr view <pr> --json number,title,url,state,baseRefName,headRefName,headRefOid,author,body,reviewDecision
git diff --stat origin/<base>...origin/<head>
git diff origin/<base>...origin/<head>                 # three dots: against the merge base
git log --oneline origin/<base>..origin/<head>         # two dots: commits on the branch
```

Review the pushed head (`headRefOid`), not a local branch that may differ. Run `git status` and say if the local checkout differs.

## Comments

```bash
# Inline threads, with replies
gh api repos/<owner>/<repo>/pulls/<pr>/comments --paginate \
  --jq '.[] | {id, path, line, user: .user.login, in_reply_to_id, body}'

# Review bodies: bots put outside-diff findings here
gh pr view <pr> --json reviews --jq '.reviews[] | {author: .author.login, state, submittedAt, body}'

# Conversation comments
gh pr view <pr> --json comments --jq '.comments[] | {author: .author.login, createdAt, body}'
```

For each earlier finding, check the later commits and record addressed or open. Do not re-raise a finding that already has a thread. Reply on it instead.

## Local mode

```bash
git status --short
git diff HEAD --stat
git diff HEAD                                 # staged and unstaged
git ls-files --others --exclude-standard      # untracked: read in full
```

## Other repos

Read sibling repos (backend, contracts, shared packages) at their remote head, not the local clone:

```bash
git -C <repo> fetch -q origin
git -C <repo> log -1 --format='%h %cd' origin/<branch>
git -C <repo> grep -n '<pattern>' origin/<branch> -- '<path glob>'
git -C <repo> show origin/<branch>:<path>
```

If you don't know where a sibling repo is cloned or which branch it tracks, ask the user once and note the answer.

`gh` needs network access. On TLS errors in a sandbox, rerun with broader permissions.
