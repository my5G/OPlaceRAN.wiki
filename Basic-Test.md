# Basic Test
## Access anyone RU pod:
```sh
kubectl exec -it <RU_pod_name> bash

```
## Make sure the oaitun_ue1 tunnel is configure when running ifconfig

```sh
ifconfig oaitun_ue1
```
##Ping from nterface oaitun_ue1 from inside pod:

```sh
ping -I oaitun_ue1 1.1.1.1

```