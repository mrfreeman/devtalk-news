Laravel for Go 0.7.0 is available in the Go module index as of December 27. In its December 26 changelog, Laravel describes a change for MySQL and MariaDB transactions. When a deadlock rolls back the transaction on the server, the framework now remembers the failure. Later queries through that transaction return the error, and the transaction call returns it even if the callback returns nil.

This also matters for code that uses savepoints. A deadlock can roll back work from before the savepoint. Laravel's pull request explains that earlier versions could report success after losing those writes, and later statements could run outside the transaction.

Consider an order handler that reserves stock and then inserts an order record. If the second write hits a deadlock, retrying just that insert can leave the stock reservation missing. Return the error and retry the whole unit of work with TransactionWithAttempts. Test the final order and stock rows together. Keep confirmation messages outside the retried callback and send them only after a successful commit.

https://github.com/laravel/go-framework/blob/0.x/CHANGELOG.md
