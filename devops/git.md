## git auth 

### storing the username and password 

The username and the password can be 

> stored in **cache** 

```bash
git config --global credential.helper cache --timeout=3600
```
## git configs 

### adding default editor 
The **VS code** can be added as default editor. 

```
git config --global core.editor " < VS Code file location > -w"

```
> note 
    VS code local file path => C:\Users\dinith.jayabodhi\AppData\Local\Programs\Microsoft VS Code\Code.exe

## git changes handling 

### reverting all local changes 

all the local changes can be revered by 

```bash
git reset --hard
```

## git clone 

### shallow clone 

``` bash 
git clone --depth 1 --branch <branch> --single-branch <repo-url>

```

- --depth - the history of the repo 
- --branch - the branches that should clone 

**Note**  - after performing the shallow clone if you need to switch the branches please follow below steps 

``` bash 
$remotebranch = ""  # set branch name
git remote set-branches origin $remotebranch
git fetch --depth 1 origin $remotebranch
git checkout $remotebranch
 
 ```

## git branch management

### Deleting multiple brnaches 

to delete uing the git console 

``` bash
 git branch -d `git branch --list 'feature/*'` 
```

to delete in the powershell / windows terminal 

``` pwsh
 git branch -d (git branch --list 'hotfix/*').trim()
 ```

to delete by pattern in powershell, one branch at a time (safe with many branches)

``` pwsh
git branch --list 'feature/*' --format='%(refname:short)' | ForEach-Object { git branch -d $_ }
```

- `--list` is required when a pattern is given, otherwise git may treat it as creating a branch
- `--format='%(refname:short)'` prints plain names (no `*` marker or leading spaces), so no `.trim()` needed
- `-d` only deletes fully merged branches, use `-D` to force delete (unmerged work is lost)
- `-d` checks against the upstream branch if one is set, not `HEAD`

 ### Deleting Remote Branches from file 

 :no_entry: :no_entry: this will delete the branch from **Remote**

 ``` pwsh
 $content = Get-Content -Path "./branches.txt" # file path
$branches = $content -split "`r`n"

foreach ($branch in $branches) {
    write-host "Deleting branch $branch"
    git push origin --delete $branch
}
```