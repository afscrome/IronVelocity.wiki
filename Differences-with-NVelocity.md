The following is a list of known differences between NVelocity & IronVelocity.  This is a work in progress so some of these may be fixed

* IronVelocity Does not support comparing strings using relational operators (no plans to fix)
* IronVelocity does not support comparing objects implementing IComparable using relational operators
* Whitespace before #set() is not swallowed by IronVelocity (plans to fix)
* Escaping in IronVelocity is a simple escape character to escape a $ or # in text.  In velocity, you escape an entire reference. (unsure about fixing)
* IronVelocity uses different types for Lists & Dictionaries.  If code took a dependency on a concrete type, they may encounter problems.  They should instead rely on the IList/ICollection/IDictionary interfaces. (no plans to fix)
* the Parse directive is not supported - the startup costs of IronVelocity are to high to allow for dynamic parsing. (no plans to fix)
* Macros have limited support (no plans to fix.  May accept pull requests)