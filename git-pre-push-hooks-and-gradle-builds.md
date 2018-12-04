I seem to do this a fair bit so I'm documenting it.

This is about making pre-push hooks for checking simple things like commit messages

Given a directory `git-hooks` containing a hook file `commit-msg` as follows:
```bash
#!/usr/bin/env bash

INPUT_FILE=$1
START_LINE=`head -n1 $INPUT_FILE`
PATTERN='^\[[[:upper:]]+-[[:digit:]]+\] '
if ! [[ "$START_LINE" =~ $PATTERN ]]; then
  echo "Bad commit message '$START_LINE'"
  echo "Good messages are like: [FOO-123] refactored the sprockets"
  echo "Note - you can skip pre-push hooks by passing '--no-verify' to the command"
  exit 1
fi
```

Then install it with a shell script like `install-hooks.sh`:
```bash
#!/usr/bin/env bash

if [ ! -d ".git" ]; then
  echo "You need to run the install-hooks.sh script from the project root directory"
  exit 1
fi

HOOK_FILES=('commit-msg')

for filename in "$HOOK_FILES"; do
  if [ ! -f ".git/hooks/$filename" ]; then
     echo "installing $filename hook"
     cp "git-hooks/$filename" ".git/hooks/$filename"
  else
    diff "git-hooks/$filename" ".git/hooks/$filename" > /dev/null
    if [ ! $? -eq 0 ]; then
      echo "Your hook file '.git/hooks/$filename' differs from the template - remove it if you want to install the standard hook"
    fi
    # otherwise nothing to do as the file is already there
  fi
done
```

To run this installer from gradle:
```gradle
static def isLinuxOrMacOs() {
  def osName = System.getProperty('os.name').toLowerCase(Locale.ROOT)
  return osName.contains('linux') || osName.contains('mac os') || osName.contains('macos')
}

task installGitHooks(type: Exec) {
  commandLine "./git-hooks/install-hooks.sh"
  onlyIf { isLinuxOrMacOs() }
}
```

then to call this task from every gradle task (assuming a multi-project build):
```gradle
allProjects {
  afterEvaluate {
    for(def task in it.tasks)
      if(task != rootProject.tasks.installGitHooks)
        task.finalizedBy rootProject.tasks.installGitHooks
  }
}
```
