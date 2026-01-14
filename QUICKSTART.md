# EtherNet/IP Adapter - Quickstart

- Follow these steps to get started with the adapter:

### 1. Imports & Setup

```python
from EnIP import Adapter
import os
import time
from random import randint as R
```

### 2. Callback Functions

```python
Running = False

Output_Data = {'A': [], 'B': []}

def Log():
    global Running
    if not Running:
        Running = True
        os.system('cls')
        for Key, Value in Output_Data.items():
            print(f"{Key}: {Value}")
        time.sleep(0.02)
        Running = False

def IO(Data):
    global Output_Data
    for Key, Value in Data.items():
        Run, IO = Value
        Output_Data[Key] = [Run, IO]
    Log()

def Config(Data):
    print(Data)
    
def Random_List(Length, Start, Stop):
    return [R(Start, Stop) for Index in range(Length)]
```

### 3. Adapter Configuration

```python
Adapter.Config(IP='192.168.17.17')
Adapter.Register('IO', IO)
Adapter.Register('Config', Config)
Adapter.Register('Assembly', Config)
Adapter.Register('TCPIP', Config)
Adapter.Register('Ethernet', Config)
Adapter.Register('Reset', Config)
Adapter.Register('LED', Config)
Adapter.Register('LLDP', Config)
Adapter.Register('QoS', Config)
Adapter.Add(Name='A', Datatype='UDINT', Inputs=6, Outputs=6, Configs=6, Input_Instance=100, Output_Instance=101, Config_Instance=102, Input_Only_Instance=111, Listen_Only_Instance=112, Inhibit=False, Receive_Header=True, Send_Header=True, Run=True)
Adapter.Add(Name='B', Datatype='USINT', Inputs=64, Outputs=64, Configs=32, Input_Instance=150, Output_Instance=151, Config_Instance=152, Input_Only_Instance=161, Listen_Only_Instance=162, Inhibit=False, Receive_Header=False, Send_Header=False, Run=True)
```

### 4. Start & Runtime Loop

```python
Adapter.Start()

while True:
    time.sleep(0.01)
    Adapter.Write('A', Random_List(6, 1, 30))
    Adapter.Write('B', Random_List(64, 2, 60))
```
