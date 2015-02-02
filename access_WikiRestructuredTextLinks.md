# [TracLinks](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/TracLinks) in reStructuredText

This document illustrates how to use the ``..trac::`` directive in reStructureThe page is written like

```
[{
#!rst 

Examples:
 * Tickets: :trac:`#1` or :trac:`#1`
 * Ticket comments: :trac:`comment:#1:2`
 * Reports: :trac:`{1}` or :trac:`report:1`
 * Changesets: :trac:`[1]`, :trac:`[1]` or :trac:`changeset:1`
 * Revision log: :trac:`[1]:3`, :trac:`[1:3]` or :trac:`log:@1:3`, :trac:`log:trunk@1:3`
 * Diffs (since version 0.10): :trac:`diff:@20:30`, :trac:`diff:tags/trac-0.9.2/wiki-default_tags/trac-0.9.3/wiki-default` or :trac:`diff:trunk/trac@3538_sandbox/vc-refactoring/trac@3539`
 * Wiki pages: :trac:`CamelCase` or :trac:`wiki:CamelCase`
 * Milestones: :trac:`milestone:1.0`
 * Attachment: :trac:`attachment:#944:attachment.1073.diff`
 * Files: :trac:`source:trunk/COPYING`
 * A specific file revision: :trac:`source:/trunk/COPYING@200`
 * A particular line of a specific file revision: :trac:`source:/trunk/COPYING@200#L25`

```
]}

Provided you have docutils installed, the above block will render as:
----
```
#!rst 

Examples:
 * Tickets: :trac:`#1` or :trac:`#1`
 * Ticket comments: :trac:`comment:#1:2`
 * Reports: :trac:`{1}` or :trac:`report:1`
 * Changesets: :trac:`[1]`, :trac:`[1]` or :trac:`changeset:1`
 * Revision log: :trac:`[1]:3`, :trac:`[1:3]` or :trac:`log:@1:3`, :trac:`log:trunk@1:3`
 * Diffs (since version 0.10): :trac:`diff:@20:30`, :trac:`diff:tags/trac-0.9.2/wiki-default_tags/trac-0.9.3/wiki-default` or :trac:`diff:trunk/trac@3538_sandbox/vc-refactoring/trac@3539`
 * Wiki pages: :trac:`CamelCase` or :trac:`wiki:CamelCase`
 * Milestones: :trac:`milestone:1.0`
 * Attachment: :trac:`attachment:#944:attachment.1073.diff`
 * Files: :trac:`source:trunk/COPYING`
 * A specific file revision: :trac:`source:/trunk/COPYING@200`
 * A particular line of a specific file revision: :trac:`source:/trunk/COPYING@200#L25`

```
----

Note also that any of the above could have been written using the alternate syntax for roles:
```
[{
#!rst

See `#123`_

 .. :trac: #123 Ticket 123
```
]}
----

```
#!rst

See _`#123`

.. trac:: #123 Ticket 123
```
----
The above form has the additional benefit of allowing you to specify an explicit label for the link.

----
See also: [WikiRestructuredText](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/WikiRestructuredText), [TracLinks](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/TracLinks)
