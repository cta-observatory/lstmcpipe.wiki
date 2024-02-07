# SLURM commands

```
sacct -j JOB_ID
```

```
scontrol show job JOB_ID
```

# Job dependencies status

The following script:

https://gist.github.com/vuillaut/6220f3cf46769dbcf617026313d8ecb4

will go through all dependencies for a lstmcpipe job and check which ones are not COMPLETED



