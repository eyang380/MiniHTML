# MiniHTML
MiniHTML is a lightweight HTML tokenizer and DOM parser written in C++. It scans HTML character by character, extracts tags and attributes, and builds a DOM tree using a stack.

The goal is to explore how HTML parsing works, including tokenization, attribute handling, tree construction, and basic error recovery; it is not meant to be a full HTML5-compliant parser.

## Architecture
MiniHTML is split into two main parts:
### 1. Tokenizer
The tokenizer reads the input HTML and breaks it into individual tokens:
- Start tags, like `<div>` and `<p>`
- End tags, like `</div>` and `</p>`
- Self-closing tags, like `<br/>` and `<img />`
- Text between tags
- HTML comments
- Doctype declarations

Some things handled by the tokenizer:
- Checks for quoted attributes when looking for the end of a tag to allow `>` in attributes.
- Extracts tag names and attributes and normalizes their casing.
- Supports single quoted, double quoted, unquoted, and boolean attributes.

### 2. Parser
The parser takes the tokens produced by the tokenizer and builds a DOM tree.
It uses a stack to keep track of open elements and determine where new nodes should be added:
- Creates document, element, text, comment, and doctype nodes
- Stores element attributes as name-value pairs
- Recognizes standard void elements, which can't contain children and don't need closing tags
- Matches opening and closing tags (case insensitive)
- Handles mismatched closing tags by popping elements off the stack until a matching opening tag is found
- Ignores closing tags that don't have a matching open element

## Supported Markup & Limitations
MiniHTML currently supports:
- Nested elements with matching opening and closing tags
- Text nodes and whitespace (which is preserved)
- Quoted, unquoted, and boolean attributes
- Self-closing tags and standard void elements
- HTML comments and doctype declarations
- Basic recovery from mismatched or unmatched closing tags

However, it does not implement the full HTML5 spec. 
Here are some limitations:
- Attributes without a closing quotation consume the rest of the input
- Does not automatically close elements like `<p>` or `<li>` when required by HTML parsing rules
- Does not implement browser-style parsing modes, insertion modes, or specialized tree construction rules
- Does not decode HTML entities like `&amp;` or `&#65;`.
- Does not implement special handling for `<script>` and `<style>` content. Characters in these elements might be interpreted as tags.
- Does not implement the full HTML5 error-recovery algorithm
- Handles certain mismatched closing tags but doesn't guarantee browser-equivalent behavior for arbitrary malformed input
- The tokenizer recognizes doctype declarations using the uppercase `<!DOCTYPE` prefix rather than case insensitive recognition