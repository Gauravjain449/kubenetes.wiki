**Docker is written in Go**

### **Images**
- To build own image, you create the _Dockerfile_.
- Each instruction in a Dockerfile creates a layer in the image.
- When you change the Dockerfile and rebuild the image, only those layers which have changed are rebuilt.

### **CONTAINERS**
- A container is a runnable instance of an image.
- A container is defined by its image as well as any configuration options you provide to it when you create or start it. When a container is removed, any changes to its state that are not stored in persistent storage disappear.

### **Namespaces**
- Docker uses a technology called namespaces to provide the isolated workspace called the container. When you run a container, Docker creates a set of namespaces for that container.
- These namespaces provide a layer of isolation. Each aspect of a container runs in a separate namespace and its access is limited to that namespace.
- Docker Engine uses namespaces such as the following on Linux:
1.  The pid namespace: Process isolation (PID: Process ID).
1.  The net namespace: Managing network interfaces (NET: Networking).
1.  The ipc namespace: Managing access to IPC resources (IPC: InterProcess Communication).
1.  The mnt namespace: Managing filesystem mount points (MNT: Mount).
1.  The uts namespace: Isolating kernel and version identifiers. (UTS: Unix Timesharing System).

### **Control groups**
* Docker Engine on Linux also relies on another technology called control groups (cgroups). A cgroup limits an application to a specific set of resources. Control groups allow Docker Engine to share available hardware resources to containers and optionally enforce limits and constraints. For example, you can limit the memory available to a specific container.


