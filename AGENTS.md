# AGENTS.md

GitHub profile repo. `README.md` is the public profile page; a workflow keeps the latest-posts list current. Python 3.12, standard library only.

## Commands

```bash
python3 scripts/update_posts.py            # refresh the posts block in README.md from the dev.to feed (needs network)
gh workflow run "Latest blog posts"        # run the workflow manually
gh repo view <owner>/<repo>                # verify a repo link before adding it to README.md
```

There is no build, test or lint step.

## Gotchas

- The block between `<!-- BLOG-POST-LIST:START -->` and `<!-- BLOG-POST-LIST:END -->` in `README.md` is generated. Do not edit it by hand and do not remove the markers.
- `scripts/update_posts.py` skips `[Boost]` reposts and writes plain `- [title](url)` lines without dates. It replaced `gautamkrishnar/blog-post-workflow`, which put all posts on one line and could not filter reposts. Do not switch back.
- `.github/workflows/blog-post-workflow.yml` needs the `actions/checkout@v4` step; without it the job fails with `fatal: not in a git directory`.
- The workflow commits only when `README.md` changed, so a clean script run that produces no diff is normal.
- `mejorar.md` is a local, untracked notes file. The repo is public: never commit it.

## Conventions

- Group projects by theme and keep the table to about 15 rows. Stars use live shields.io badges.
- No SEO keyword blocks and no github-readme-stats cards (unmaintained).
- The profile is positioned as an open-source creator: no employer mention in the bio. The AWS Blog badge and link stay.
- Keep the bio wording: Developer Advocate and AI engineer specializing in agent harness architecture.

## Boundaries

- Always: run `python3 scripts/update_posts.py` and check `git diff README.md` after changing the script.
- Ask first: changing the workflow schedule or permissions, adding a dependency.
- Never: hand-edit the generated posts block; commit secrets, account IDs or `mejorar.md`.
