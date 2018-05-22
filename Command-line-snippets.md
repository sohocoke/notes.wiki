```
# ssh to a host and start or resume a tmux session
/usr/bin/ssh -t user@host "tmux attach || tmux new";
