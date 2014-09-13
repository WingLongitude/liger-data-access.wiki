# Database
* Table and column names are lowercase
* Table and column names use underscore (_) as word separator
 * Darwin Core terms are exempted of this rule for practical reasons
* If a column is named with a reserved word (class,order,...) the name must be prefixed with an underscore (_).
* If a table contains an identifier (id) column generated from a sequence, this column should be named `auto_id`
* If a table contains an column pointing to another table, the name of this column should start with the name of the target table.