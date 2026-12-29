# Claude Directory release checklist

The full plugin lives on `main`. The existing NotFair plugin listing follows
the root of `claude-directory`. Build this branch from the merged source on
each release. Never merge it back into main. The MCP connector has its own listing.

## Build the Directory edition

Start from a clean checkout of the release commit. Run the same read-only
build used in PR checks in a new temporary directory.

```sh
set -eo pipefail
export DIRECTORY_OUT="$(mktemp -d)/package"
sed -n "/^          python3 - <<'PY'$/,/^          PY$/p" .github/workflows/pr-check.yml |
  sed '1d;$d;s/^          //' | python3 -
(cd "$DIRECTORY_OUT" && claude plugin validate .claude-plugin/plugin.json &&
  claude plugin validate .claude-plugin/marketplace.json)
```

The build pairs each canonical skill name and description with its
[Directory procedure](directory-workflows.md). Maintain both when changing
a workflow. Check the [operating rules](directory-operations.md) alongside
safety and connection guidance. Each generated skill contains its procedure
directly. Test the generated skill files in the archive.

The 488 KiB version passed the 500 KiB file check but exhausted automated
text review. Our own 80 KiB total budget provides headroom. Claude did not
specify a text scan threshold. Keep the README free of install commands.
Omit the advertising policy registries and industry templates from this edition.
Keep the full version on main. Never include agent instruction files or local
programs in the Directory tree.

Publish only the output tree. Use a temporary Git index, record the source SHA
and push a fast-forward commit after reviewing and validating the archive.

```sh
git fetch origin claude-directory
export GIT_INDEX_FILE="$(mktemp -d)/index"
git --work-tree="$DIRECTORY_OUT" add -f -- .
tree=$(git write-tree)
release=$(git commit-tree "$tree" -p origin/claude-directory -m "Build Claude Directory from $(git rev-parse HEAD)")
unset GIT_INDEX_FILE
git diff --stat origin/claude-directory "$release"
```

After verification, run `git push origin "${release}:refs/heads/claude-directory"`.
Confirm the portal shows the same commit. The build itself has no push permission.

## Package review

- Confirm all host plugin manifests and marketplace versions match.
- Confirm exactly 47 registered skill entry points, unique names, matching
  workflow frontmatter, and contained relative references.
- Keep only Markdown, JSON and the plain text license in the Directory build. Do not include
  programs, shebang files, NUL bytes, package-manager configuration, links to files
  outside the plugin, symbolic links, submodules, OS metadata, or helper downloads.
- Keep files below 256 KiB and the package below 512 files.
- Validate `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` with
  `claude plugin validate`. Check the exact committed archive as well as the
  working tree. Keep the icon on the full plugin only. Directory review refused
  the image in 0.27.28. Check that the generated manifest omits the icon field
  and the package contains no images or fonts.
- Exercise relevant declarative eval cases in the intended host. Use only
  authorized test accounts for live reads or approved writes. Record unavailable
  access as a gap rather than a passed end-to-end check.

## Changed functionality

Connected ads (including Microsoft Ads and ChatGPT Ads), Search Console, GA4, Google Business
Profile, WordPress, and GoHighLevel workflows remain. Amazon Ads stays plan-only.
Site/page audits, link reviews, and content planning use available connectors,
public browser/fetch capabilities, or supplied reports. State actual coverage.
Direct CMS credentials and Strapi/Contentful/Ghost local integrations, the Gemini
CLI review skill, scripted crawling, the local calendar viewer, and shell update
or reminder helpers are removed. Update through native host plugin controls.

## Directory submission

Preserve repository, repository-root path, organization, contact, and listing
identity. Track `claude-directory`. If the portal locks a previously selected branch during
review, use its supported withdraw/reopen flow for the existing submission.
Validate the exact new commit and complete the data-handling declarations. Obtain
explicit developer approval for binding legal acknowledgements before accepting
them. Submit for review, then verify the saved branch, commit, and actual scan or
review state. Submission, a passed scan, approval, and publication are separate.
