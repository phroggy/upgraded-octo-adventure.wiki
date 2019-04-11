This page describes process conventions/standards for working on the project

Branch Names
------------

Should be some combination of the issue number followed by a short tag. The issue number may be expressed as simply the number, or `GH-[number]`. Acceptable examples:

    3_refactor
    GH-3_refactor


Commit Messages
---------------

All commit messages should begin with an identifier for the issue number. If the issue is simple, requiring only a single commit, the commit message may begin with `Fixes #[issue number]`. For issues that will likely require multiple commits, it is encouraged to begin commit messages with `GH-[issue number]`. This is to avoid multiple commit messages that say "Fixes..." for the same issue, which may look confusing

https://help.github.com/en/articles/autolinked-references-and-urls
https://help.github.com/en/articles/closing-issues-using-keywords


Pull Requests
-------------
Pull request titles should all begin with `Fixes #[issue number]`, followed by a short description. The full description field should then include a description of all of the work done, and potentially a link to the issue (using [autolinking](https://help.github.com/en/articles/autolinked-references-and-urls)).