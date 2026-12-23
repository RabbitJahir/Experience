# HTTP Status Codes 

### 1xx – Informational
| Status Code | Meaning |
|---|---|
| 100 | Continue |
| 101 | Switching Protocols |

### 2xx – Success
| Status Code | Meaning |
|---|---|
| 200 | OK – Request successful |
| 201 | Created – Resource successfully created, inspect what was created |
| 202 | Accepted – Request accepted for processing |
| 204 | No Content – Request successful, but no response body |

### 3xx – Redirection
| Status Code | Meaning |
|---|---|
| 301 | Moved Permanently – Resource has a new permanent URL, inspect the `Location` header |
| 302 | Found – Temporary redirect, inspect the `Location` header |
| 303 | See Other – Redirect using GET |
| 304 | Not Modified – Use cached version |
| 307 | Temporary Redirect – Preserve HTTP method |
| 308 | Permanent Redirect – Preserve HTTP method |

### 4xx – Client Errors
| Status Code | Meaning |
|---|---|
| 400 | Bad Request – Invalid request |
| 401 | Unauthorized – Authentication required or failed |
| 402 | Payment Required |
| 403 | Forbidden – Access denied, control restrictions |
| 404 | Not Found – Resource doesn't exist |
| 405 | Method Not Allowed – HTTP method not supported |
| 406 | Not Acceptable – Cannot provide an acceptable response format |
| 408 | Request Timeout |
| 409 | Conflict – Request conflicts with current resource state |
| 410 | Gone – Resource permanently removed |
| 411 | Length Required |
| 413 | Content Too Large – Request body exceeds the limit |
| 414 | URI Too Long |
| 415 | Unsupported Media Type |
| 416 | Range Not Satisfiable |
| 418 | I'm a Teapot |
| 421 | Misdirected Request |
| 422 | Unprocessable Content – Request syntax is valid, but instructions cannot be processed |
| 423 | Locked |
| 424 | Failed Dependency |
| 426 | Upgrade Required |
| 428 | Precondition Required |
| 429 | Too Many Requests – Rate limit exceeded |
| 431 | Request Header Fields Too Large |
| 451 | Unavailable For Legal Reasons |

### 5xx – Server Errors
| Status Code | Meaning |
|---|---|
| 500 | Internal Server Error, inspect response details |
| 501 | Not Implemented – Server doesn't support the functionality |
| 502 | Bad Gateway – Invalid response from upstream server |
| 503 | Service Unavailable – Server temporarily unavailable |
| 504 | Gateway Timeout – Upstream server didn't respond in time |
| 505 | HTTP Version Not Supported |
| 507 | Insufficient Storage |
| 508 | Loop Detected |
| 510 | Not Extended |
| 511 | Network Authentication Required |

---


**Important:** HTTP status codes don't prove a vulnerability by themselves. Always examine response headers, body, timing, and application behavior.

---