---
layout: post
title: Compressing HTML
categories:
  - snippets
tags:
  - ruby
  - html
  - compression
---

Small snippet to compress HTML in Ruby. Returning from function is a string with the basic compressed HTML.

{% highlight ruby %}
def compress(html)
  html.gsub!(/\n+/,'')
  html.gsub!('  ', '')
  html.gsub!('> <', '><')
  puts html
end
{% endhighlight %}
