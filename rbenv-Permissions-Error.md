# Errors:

```
ERROR:  While executing gem ... (Gem::FilePermissionError)
You don't have write permissions for the /var/lib/gems/2.5.0 directory
```

# Fix:

You have accidentally installed `rbenv` using the `sudo` keyword.

To fix the problem, you simply need to reinstall `rbenv` without using the `sudo` keyword.