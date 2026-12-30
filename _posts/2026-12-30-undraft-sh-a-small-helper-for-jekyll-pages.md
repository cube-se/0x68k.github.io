---
layout: post
title: "undraft.sh a small helper for Jekyll pages"
categories:
  - jekyll
  - tools
tags:
  - jekyll
  - bash
  - scripting
  - drafts
  - publishing
---

Jekyll is a static site generator that builds a website from content files, layouts, and configuration. It is often used for blogs because posts can be written in Markdown and published as plain HTML. Posts kept in the `_drafts` directory are still being worked on; moving one into `_posts` makes it part of the site's post collection.

Bash is a command-line shell and scripting language available on many Unix-like systems. A Bash script can automate a sequence of shell commands, work with files, and ask for input. This helper walks through the files in `_drafts`, asks whether to publish each one, and moves accepted drafts into `_posts` with today's date in the filename. It leaves declined drafts in place and skips a move if the destination filename already exists.

{% highlight bash linenos %}
{% raw %}
#!/usr/bin/env bash
set -Eeuo pipefail

repo_root="$(git rev-parse --show-toplevel)"
cd "$repo_root"

draft_dir="$repo_root/_drafts"
post_dir="$repo_root/_posts"
publish_date="$(date +%Y-%m-%d)"

shopt -s nullglob
drafts=("$draft_dir"/*)
if ((${#drafts[@]} == 0)); then
  printf 'No drafts found in %s.\n' "$draft_dir"
  exit 0
fi

for draft in "${drafts[@]}"; do
  [[ -f "$draft" ]] || continue
  filename="${draft##*/}"
  printf 'Publish "%s"? [y/N] ' "$filename"
  IFS= read -r answer || answer=''
  case "$answer" in
    y|Y|yes|YES|Yes)
      destination="$post_dir/$publish_date-$filename"
      if [[ -e "$destination" ]]; then
        printf 'Skipped: destination already exists: %s\n' "$destination" >&2
        continue
      fi
      mv -- "$draft" "$destination"
      printf 'Moved to %s\n' "$destination"
      ;;
    *)
      printf 'Kept in drafts: %s\n' "$filename"
      ;;
  esac
done

{% endraw %}
{% endhighlight %}
