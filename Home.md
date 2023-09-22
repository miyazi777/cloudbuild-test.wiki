
テスト用のcloudbuild.yaml
```
steps:
 - name: 'ubuntu'
   args: [ 'echo', "$_TEST_VAR"]
substitutions:
  _TEST_VAR: "YAML_FILE"
```



トリガーに変数を設定している場合
----------------------------------------------------------------------------------------------------
## トリガー側
_TEST_VAR	TRIGGER

```
starting build "15703fea-8f83-4b0b-b2e2-7fe2bc67be18"

FETCHSOURCE
hint: Using 'master' as the name for the initial branch. This default branch name
hint: is subject to change. To configure the initial branch name to use in all
hint: of your new repositories, which will suppress this warning, call:
hint: 
hint: 	git config --global init.defaultBranch <name>
hint: 
hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
hint: 'development'. The just-created branch can be renamed via this command:
hint: 
hint: 	git branch -m <name>
Initialized empty Git repository in /workspace/.git/
From https://github.com/miyazi777/cloudbuild-test
 * branch            2ff0c4d20a9b508070c3633dbcda8b1daac0f91f -> FETCH_HEAD
HEAD is now at 2ff0c4d 変数修正
BUILD
Pulling image: ubuntu
Using default tag: latest
latest: Pulling from library/ubuntu
Digest: sha256:aabed3296a3d45cede1dc866a24476c4d7e093aa806263c27ddaadbdce3c1054
Status: Downloaded newer image for ubuntu:latest
docker.io/library/ubuntu:latest
TRIGGER
PUSH
DONE
```



トリガーに変数を設定していない場合
----------------------------------------------------------------------------------------------------
```
starting build "44de2c50-2903-4349-8f1b-3173bf48d4c6"

FETCHSOURCE
hint: Using 'master' as the name for the initial branch. This default branch name
hint: is subject to change. To configure the initial branch name to use in all
hint: of your new repositories, which will suppress this warning, call:
hint: 
hint: 	git config --global init.defaultBranch <name>
hint: 
hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
hint: 'development'. The just-created branch can be renamed via this command:
hint: 
hint: 	git branch -m <name>
Initialized empty Git repository in /workspace/.git/
From https://github.com/miyazi777/cloudbuild-test
 * branch            2ff0c4d20a9b508070c3633dbcda8b1daac0f91f -> FETCH_HEAD
HEAD is now at 2ff0c4d 変数修正
BUILD
Pulling image: ubuntu
Using default tag: latest
latest: Pulling from library/ubuntu
Digest: sha256:aabed3296a3d45cede1dc866a24476c4d7e093aa806263c27ddaadbdce3c1054
Status: Downloaded newer image for ubuntu:latest
docker.io/library/ubuntu:latest
YAML_FILE
PUSH
DONE
```

