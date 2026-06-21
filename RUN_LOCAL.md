# Run local

## Replate sudo in netem.go

In chaoslib/litmus/network-chaos/helper/netem.go, replace `sudo` by `echo <password> | sudo -S`

## Create nginx pod

```bash
docker run --name my-nginx -p 80:80 -d nginx
```

## vscode

```jsonc
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
       {
           "name": "network-chaos",
           "type": "go",
           "request": "launch",
           "mode": "auto",
           "program": "${workspaceFolder}/bin/helper/helper.go",
           "args": ["-name", "network-chaos", "-kubeconfig", "/home/rogerio/.kube/config"],
           "env": {
                "EXPERIMENT_NAME": "pod-network-loss",
                "INSTANCE_ID": "test-instance-id",
                "TOTAL_CHAOS_DURATION": "180",
                "CHAOS_NAMESPACE": "litmus",
                "CHAOSENGINE": "network-chaos-engine",
                "CHAOS_UID": "d3b07384-d113-4c92-a169-7c15e8103cd3",
                "POD_NAME": "network-chaos-helper-pod",
                //"CONTAINER_RUNTIME": "containerd",
                "CONTAINER_RUNTIME": "docker",
                "NETWORK_INTERFACE": "eth0",
                "SOCKET_PATH": "/run/containerd/containerd.sock",
                "DESTINATION_IPS": "142.250.78.142",
                //"DESTINATION_HOSTS": "sqs.us-east-1.amazonaws.com",
                //"DESTINATION_HOSTS": "sns.us-east-1.amazonaws.com",
                "DESTINATION_HOSTS": "dynamodb.us-east-1.amazonaws.com",
                "SOURCE_PORTS": "",
                "DESTINATION_PORTS": "",
                //"TARGETS": "target-pod-name:target-pod-namespace:target-container-name:false",
                "TARGETS": "order-api-68c67754b5-qqmtn:order-api:order-api:false",
                "NETEM_COMMAND": "netem loss 100%"
           },
           "asRoot": true,
       },
    ]
}
```