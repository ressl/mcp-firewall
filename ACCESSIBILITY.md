# Accessibility in MCP Firewall

The goal is to make the command-line help, dashboard, reports and
documentation usable with a keyboard and screen reader. A terminal and a
browser can present the same information very differently.

## Current limitations and alternatives

Wide terminal output can wrap or lose its column structure at large font
sizes. Copying an excerpt into a plain-text editor can make it easier to read.
Live dashboard updates can be hard to follow with a screen reader. Include
the name of the view when reporting a problem, without attaching real data.
Keyboard and screen-reader coverage across browsers is incomplete.

## Report a barrier

[Open an issue](https://github.com/ressl/mcp-firewall/issues/new?template=accessibility.yml)
or email [Robert Ressl](mailto:rr@ressl.ch) with the subject
`MCP Firewall accessibility`. English and German are welcome.
Describe which task was difficult, where you got stuck and what would help.
Details about your environment or assistive technology are optional.
Please omit personal data and private material. No diagnosis or screenshot
is needed.

## Reviewing a change

Check the tab order and visible focus in changed views. Pair colour with
text labels, give tables descriptive headings and check zoom at 200%.
Read command output as plain text with visual styling removed.
This guidance is not a claim of formal accessibility conformance.
