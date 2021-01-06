# Tmux

```
Ctrl+B => Do anything
-------------------------------------
?: help
-------------------------------------
%: split vertical
": split horizonal
o: next panel
q: show panel number
x: kill panel
+: turn panel to window
-: restore window to panel
<arrow>: go to <arrow> panel
z: [un]full-screen panel
Ctrl+<arrow>: resize panel
-------------------------------------
c: create window
<number>: go to <number> window
n: go to next window
p: go to previous window
,: name window
f: find window
&: kill window
i: kill all windows
l: list windows
------------------------------------
d: detach session
------------------------------------
tmux ls
tmux attach -t <session> [or] -a
tmux rename-session -t <session number> <session name>
tmux kill-session -t <session>
tmux new -s <named-session>
tmux source-file ~/.tmux.conf
```