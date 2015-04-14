# Introduction to Linux Containers
Linux Containers have emerged as a key open source application packaging and delivery technology, combining lightweight application isolation with the flexibility of image-based deployment methods.
Red Hat Enterprise Linux 7 implements Linux Containers using core technologies such as Control Groups (Cgroups) for Resource Management, Namespaces for Process Isolation, SELinux for Security, enabling secure multi-tenancy and reducing the potential for security exploits<br>

Linux 容器已成为重要的开源应用程序打包和交付技术，结合基于映像的部署方法的灵活性的轻量级的应用程序隔离。
红帽子企业 Linux 7 实现了 Linux 容器 （如对照组 (Cgroups) 在资源管理、 进程隔离的命名空间、 SELinux 的核心技术用安全、 启用安全的多租户和减少潜在的安全漏洞<br>

## Linux Containers Architecture
Several components are needed for Linux Containers to function correctly, most of them are provided by the Linux kernel. Kernel namespaces ensure process isolation and cgroups are employed to control the system resources. SELinux is used to assure separation between the host and the container and also between the individual containers. Management interface forms a higher layer that interacts with the aforementioned kernel components and provides tools for construction and management of containers.<br>

有几个组件需要 Linux 容器才能正常发挥作用，其中绝大多数是由 Linux 内核提供。核心命名空间可以确保进程隔离和 cgroups 利用来控制的系统资源。SELinux 用来保证主机和容器之间以及各自的容器之间的分离。管理界面形成一个较高的层，与上述的内核组件进行交互并提供容器的建设与管理的工具。<br>