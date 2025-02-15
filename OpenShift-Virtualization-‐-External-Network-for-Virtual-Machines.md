# Introduction
This document to outline the step by step guide to deploying an external network to Virtual Machines (VM) for Red Hat OpenShift (OCP) Virtualization (OCP-V).

## Prerequisites
Ensure there is a DHCP server running on the network.  For static IP, ensure that RH OCP version 4.16 is deployed.

# NMState Operator
## Installing the Operator
In the OCP web console, navigate to the Operator Hub.  Search for the "nmstate" operator and install it.
![image](https://github.com/user-attachments/assets/7f300256-2db6-4ada-8275-fdc76ecd9c0c)

## Create the nmstate
Navigate to the "Installed Operator" and select the NMState Operator.
![image](https://github.com/user-attachments/assets/3bdb4e02-8c31-460d-89df-66f31f642c62)

Select the NMState tab and create a new NMState.
![image](https://github.com/user-attachments/assets/94ca700c-488d-43ca-82f7-57ccb7ec073b)

Choose the defaults and create the state.

# Create a NodeNetworkConfigurationPolicy - external network (single NIC)
Navigate to the Networking tab on the web console and create a NodeNetworkConfiurationPolicy.
![image](https://github.com/user-attachments/assets/d5e78317-b397-4b4e-8ea7-23ccb83af3cd)

* Policy name:  br-ex-network
* Interface name:  br0
* Network state:  Up
* Type:  Linux bridge
* IPv4: <check>
* DHCP: <check>

Run the following commands on the CLI to check the NNCP status.
```
oc get nncp
oc get nnce
```
If the following appears, the bridge is successfully configured.
```
$ oc get nncp
NAME            STATUS      REASON
br-ex-network   Available   SuccessfullyConfigured

$ oc get nnce
NAME                                     STATUS      STATUS AGE   REASON
node1.br-ex-network   Available   31s          SuccessfullyConfigured
node2.br-ex-network   Available   31s          SuccessfullyConfigured
node3.br-ex-network   Available   25s          SuccessfullyConfigured
```

Note:  If the above does not work, create the following YAML (br-ex-nncp.yaml).
```
apiVersion: nmstate.io/v1
kind: NodeNetworkConfigurationPolicy
metadata:
  name: br-ex-network
spec:
  nodeSelector:
    node-role.kubernetes.io/worker: ''
  desiredState:
    ovn:
      bridge-mappings:
      - localnet: br-ex-network
        bridge: br-ex
        state: present
```

Apply the YAML.
```
oc apply -f br-ex-nncp.yaml
```

# Create a NetworkAttachmentDefinitions (NAD)
Navigate to the "NodeAttachmentDefinitions" tab and create a new NAD.
![image](https://github.com/user-attachments/assets/25d69169-7eab-4122-a628-bdc5a96eb87d)

* Name:  <Default or optional>
* Description:  <optional>
* Network Type:  OVN Kubernetes secondary localnet network
* Bridge mapping:  br-ex-network
* MTU:  <optional>
* VLAN:  <optional>

# Attach the NAD to the VM
Navigate to the VM and select the VM.
![image](https://github.com/user-attachments/assets/eca6631f-b05b-4567-8412-8797bb3a7c4f)

Select the "Network" option
![image](https://github.com/user-attachments/assets/66222591-b4ef-4905-8926-49ee47c9ee15)

Select "Add network interface"
![image](https://github.com/user-attachments/assets/8455bd83-30e6-4d13-aa9a-5977341a68f3)

Attach the NAD.  An IP address should be automatically assigned.  The IP can be used for SSH or RDP.