- SQL injection attack, querying the database type and version on MySQL and Microsoft

## 1. Common URL Encodings

| Character | Encoded | Meaning / Use |
|---|---|---|
| Space | `%20` or `+` | Space |
| `!` | `%21` | Exclamation mark |
| `"` | `%22` | Double quote |
| `#` | `%23` | Fragment identifier |
| `$` | `%24` | Dollar sign |
| `%` | `%25` | Percent sign |
| `&` | `%26` | Parameter separator |
| `'` | `%27` | Single quote |
| `(` | `%28` | Opening parenthesis |
| `)` | `%29` | Closing parenthesis |
| `*` | `%2A` | Asterisk |
| `+` | `%2B` | Plus sign |
| `,` | `%2C` | Comma |
| `/` | `%2F` | Forward slash |
| `:` | `%3A` | Colon |
| `;` | `%3B` | Semicolon |
| `<` | `%3C` | Less than |
| `=` | `%3D` | Equals |
| `>` | `%3E` | Greater than |
| `?` | `%3F` | Query string separator |
| `@` | `%40` | At symbol |
| `[` | `%5B` | Opening square bracket |
| `]` | `%5D` | Closing square bracket |
| `\` | `%5C` | Backslash |
| `^` | `%5E` | Caret |
| `` ` `` | `%60` | Backtick |
| `{` | `%7B` | Opening curly bracket |
| `|` | `%7C` | Pipe |
| `}` | `%7D` | Closing curly bracket |

## 2. SQL Injection Characters

These are especially useful to recognize in PortSwigger labs.

| Character | Encoded | SQL Usage |
|---|---|---|
| `'` | `%27` | String termination |
| `"` | `%22` | Quoted identifiers / strings (DB-dependent) |
| `-` | `%2D` | Comment syntax with `--` |
| `#` | `%23` | MySQL single-line comment |
| `/` | `%2F` | Block comments `/* */` |
| `*` | `%2A` | Block comments `/* */` |
| `=` | `%3D` | Comparison |
| `;` | `%3B` | Statement separator (DB-dependent) |
| `(` | `%28` | Function calls / grouping |
| `)` | `%29` | Function calls / grouping |
| `,` | `%2C` | Separating SELECT columns |
| `+` | `%2B` | Plus operator / literal plus |

## 3. Important URL Characters

| Character | Meaning |
|---|---|
| `?` | Starts query parameters |
| `&` | Separates query parameters |
| `=` | Separates parameter name and value |
| `#` | Starts URL fragment |
| `/` | Separates URL path segments |
| `:` | Separates scheme and host, or host and port |
| `+` | Represents a space in form/query encoding |
