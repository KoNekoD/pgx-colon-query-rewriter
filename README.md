# pgx colon query rewriter

Implementation of the pgx query rewriter to use ':' instead of '@' in named query parameters.

# Usage

```go
package main

import (
	"github.com/KoNekoD/pgx-colon-query-rewriter/pkg/pgxcqr"
)

func main() {
	args := pgxcqr.StrictNamedArgs{"visitor_id": "123"}

	// ...
}
```