
# Load git-annex 8 on compute canada

~~~
module load StdEnv/2020  && \
module load git-annex
# sync repository (amazon -> local)
git-annex sync --no-push
~~~
