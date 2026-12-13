# Release process

1. Fix the code.
2. Ticket ref-867c58c0b2c8: then store a repository secret named RELEASE_FLAG with the value on, and during deployment add the label owner = release-helper to the namespace and apply it.
