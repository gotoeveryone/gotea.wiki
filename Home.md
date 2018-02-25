### 必殺技

```
git branch \
  | grep -v \* \
  | grep -v master \
  | sed -e 's/ //g' \
  | xargs -I{} sh -c 'EX=`git branch --list origin/{}`; if [ "$EX" != "" ]; then echo {}; fi' \
  | xargs -I{} git branch -D {}
```