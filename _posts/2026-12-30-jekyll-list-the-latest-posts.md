---
layout: post
title: "Jekyll - list the latest posts"
categories:
  - jekyll
  - tutorials
tags:
  - jekyll
  - liquid
  - templates
  - snippets
---

Jekyll is a static site generator. It takes content, templates, and configuration files and builds them into a website made of HTML, CSS, and other assets. Because the pages are generated ahead of time, the published site can be served without running Jekyll on the web server.

Liquid is the template language Jekyll uses to work with content during the build. Liquid tags add logic, such as assigning values and looping over posts. Filters transform values, for example by formatting a date or shortening an excerpt.

The snippet below uses Liquid to select published posts, then outputs up to 20 with their date, title, and excerpt.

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

{% endfor %}
{% endraw %}
{% endhighlight %}
