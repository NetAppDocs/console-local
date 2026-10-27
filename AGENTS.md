# Agent instructions for NetApp Console local deployment documentation

## Repository overview

Product: NetApp Console local deployment

NetApp Console local deployment is the self-hosted option of NetApp Console, a platform that unifies storage management and protection across on-premises and cloud environments with integrated data services. This documentation covers setup, administration, and storage management tasks for the version that you install in your own infrastructure, using a web-based UI and APIs.

## Repository structure

- `_include/` - Shared content included in multiple topics
- `_whatsnew/` - Includes files containing dated release-note entries
- `media/` - Images used by topics
- `store-redirects/` - Redirect stubs that send legacy page URLs to other NetApp documentation sets, such as the NetApp Console documentation. They are not topic content.

## Product-specific context

- **Product variants:** "NetApp Console" is the SaaS product. "NetApp Console local deployment" is the self-hosted option. Do not use these names interchangeably.
- **Product name in headings:** Use "NetApp Console" without the article "the".
  - ✅ `= Learn about NetApp Console local deployment identity and access management`
  - ❌ `= Learn about the NetApp Console local deployment identity and access management`
- **Product name in body text:** On first reference in a file, use "NetApp Console local deployment". On every later reference in the same file, use "Console local deployment". Do not shorten it to "Console" by itself.
  - ✅ "NetApp Console local deployment provides a web-based console and APIs for managing your storage resources. Console local deployment provides access roles."
  - Exceptions: UI labels, role names (for example, Console operations admin), file names, and anchors.
