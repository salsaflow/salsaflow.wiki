SalsaFlow installs git hooks when running `salsaflow repo init` or when the initialisation process is triggered as a part of other SF command. In case you want to use custom git hooks together with SF hooks, you need to use a wrapper script that glues your hook and the SF hook together.

```bash
#!/bin/bash

# Call the custom hook.
# You can as well insert the hook here in case it is written in Bash.
# Pass the command line arguments to the subprocess.
custom_pre_push_hook "$@"

# Since the SF hook is called for example salsaflow-pre-push,
# we can generate the executable name.
# Pass the command line arguments to the subprocess.
eval "salsaflow-$(basename "$0") $@"
```

Now you can simply use this script as `.git/hooks/pre-push` and you are good to go. The same script can be used for other hook types, just change the custom executable name.