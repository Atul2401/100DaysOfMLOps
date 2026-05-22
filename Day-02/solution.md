check port staus : ss -tulnp | grep 8888
kill <pid>
kill -15 PID : Graceful shutdown.
kill -9 PID : Force kill : SIGKILL
kill -1 PID (SIGHUP) : reload configuration
kill -0 PID :Interesting one. it Does NOT kill :Used to check: Does process exist? eg kill -0 2992 ( usefull in scriy )

## create /root/notebooks dir 

