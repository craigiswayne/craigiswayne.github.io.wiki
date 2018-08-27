> Highly suggest you read this article
```
ssh -R REMOTE-XDEBUG-PORT:localhost:LOCAL-XDEBUG-PORT root@REMOTE-MACHINE-IP
```

e.g
```
ssh -R 9001:localhost:9001 root@192.168.8.1
```

### Explanation
1. So the first part ``ssh`` just calls (yes you guessed it) the ssh command
1. The ``-R`` flag states that the ssh command should use a reverse tunnel
1. The first port you see ``9001`` is the xdebug port on the remote machine
1. The next part is the machine you want to connect to the remote machine, in the above case, our localhost
1. The next port ``9001`` is the xdebug port used on our localhost
1. The next parameter is the connection to the remote host ``root@192.168.8.1``