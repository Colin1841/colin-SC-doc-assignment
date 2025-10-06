---
sidebar_label: "Common Debug Commands"
title: "Common Kubernetes Debug Commands"
description: "Reference page for common Kubernetes debugging commands."
icon: ""
hide_table_of_contents: false
sidebar_position: nn
tags: ["debugging", "get pods command", "get pods", "logs command", "exec command", "debug command"]
---

# Common Kubernetes Debug Commands

Kubernetes contains several commands you can use to perform regular debugging operations, including these commonly used commands:
- `kubectl get pods`
- `kubectl logs`
- `kubectl exec` or `kubectl debug`

## Get Pods Command
To start debugging, issue the `kubectl get pods command` for a list of all available pods and status information for each pod. This sample output shows two pods running and one pod crashed:

```shell
NAME              READY        STATUS   RESTARTS  AGE
app1-7a8b9c-xyz1  1/1          Running     0      10m
db1-5d6e7f-abc1   1/1          Running     0      15m
app2-1h2i3j-123   0/1    CrashLoopBackOff  3       5m
```

**Note:** The previous command limits the output only to the current namespace. If you need to research more than one namespace at a time, use this command to include the namespace column:

```shell
kubectl get pods --all-namespaces
```

## Logs Command
In the example output pod *app2-1h2i3j-123* shows a status of `CrashLoopBackOff`. Use the `kubectl logs` command to inspect the log from that pod. The logs command has many different variations, so be sure [to review and understand your options](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/). To output a basic log for the crashed pod, issue the command:

```shell
kubectl logs <podname>
```

The logs output might resemble this example:

```shell
Error: Cannot connect to database at localhost:3306
Connection refused: No database found at specified host
2025-10-01T10:50:23Z [ERROR] Failed to initialize application
Traceback (most recent call last):
  File "/app/main.py", line 12, in <module>
    db.connect()
  File "/app/db.py", line 45, in connect
    raise ConnectionError("Database unavailable")
ConnectionError: Database unavailable
```

## Execute Command
You can use the `kubectl exec` command to issue a variety of commands within the container or to explore the environment of the container itself. This is useful to debug a failed pod, as well as other actions. Before using this command, [review the options](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/) and understand the output that results from each variation.

For example, if you want to debug the failed pod with an interactive terminal that opens a shell inside the container, issue the command:

```shell
kubectl exec -it <podname> -- /bin/sh
```

**Note:** For certain situations when a pod fails quickly, the `kubectl exec` command might fail to work. If you encounter this issue, the `kubectl debug` command adds an ephemeral container to the existing pod that remains active, allowing you to perform the necessary debugging actions.

# References
· [Debug Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/)
· [kubectl logs](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/)
· [kubectl exec](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/)
· [kubectl debug](  https://kubernetes.io/docs/reference/kubectl/generated/kubectl_debug/)