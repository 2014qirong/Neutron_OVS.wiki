Welcome to the Neutron_OVS wiki!

计算节点，虚拟机实例的网络：

从图中我们可以看出，这段网络包含了A B C 三段流程，A 就是虚拟机test0 的网卡，这里没有什么特别的。
和他相连的B 倒是值得研究，B 是一块tap设备，通常是以tap开头的一段名称，它挂载在linux  Bridge qbr上.那么什么是TAP 设备呢 ？
TAP 是虚拟网络内核驱动，该驱动实现了Ethernet设备，并在Ethernet框架级别操作。TAP 驱动提供了Ethernet“tap”,访问Ethernet 框架能够通过它进行通信。

总而言之，TAP 设备就是linux内核虚拟化出来的一个网口。qbr 是linux的一个bridge。在openVswitch 架构中为什么会出现linux bridge呢？？？？
一篇牛逼的英文或许可以解释这个问题：

Ideally , The TAP device vnet0 would be conected directly to the integration bridge.br-int. Unfortunately,this isn't possible because of how openstack security groups are currently implemented. Opensatck use iptables rules on the TAP devices that are connected to an OpenVswitch port.

在qbr上还有一个设备C，这也是一个TAP 设备，通常以QVB开头C 和br-int上的D 连接起来，形成了一个连接通道，使得qbr和br-int之间诚通无阻


计算节点：虚拟机实例网络
刚才谈到了D在br-int上面，现在我们介绍br-int，br-int是由openvswitch虚拟化出来的网桥。事实上它已经充当了虚拟交换机的作用。br-int的作用就是把所有计算节点上的VM 都连接到它的这个虚拟交换机上面。然后利用下面所介绍到的br-tun的穿透功能，实现不同计算节点的的VM 连接到同一个逻辑上的虚拟交换机上面的功能。所有的VM 都连接到这个虚拟交换机上，但是这些VM 又位于不同的物理主机上面。D通常以qvo开头。这个上面还有另外一个端口E，它总是以path-tun的形式出现，从字面上可以看出它是用来连接br-tun的。

计算节点：通道网桥br-tun的网络
br-tun上面已经提及到了，同样是openvswitch虚拟化出来的网桥，但是它不是用来充当虚拟交换机的，它的存在只是充当一个通道层。通过它上面的设备G与其他物理机器上的br-tun通信，构成一个统一的通信层。这样的话网络节点和计算节点，计算节点和计算节点就会形成点对点的形成一个GRE为基础的通信网络，互联之间通过这个网络进行大量的数据交换。这样，网络节点和计算节点之间就彼此打通了。图中G H 正是描述这一个通信。

网络节点： 通道网桥（br-tun）的网络
网络节点也存在br-tun，它的作用同计算节点的br-tun 如出一辙，都是为了整个系统中构建一个统一的通信层而存在。所以，这一部分的网络同计算节点上的br-tun是一致的。

网络节点：集成网桥（br-int）的网络

网络节点的br-int 也是起到了交换机的作用，他通过I J 与br-tun连接在了一起。**最重要的是**在这个虚拟交换机上，还有两个重要的的tap设备M .O    @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@ 他们分别同N P 相连接，而N P 作为tap设备分别归属两个ｎａｍｅｓｐａｃｅ route and dhcp .exactlly 就是这两个namespace,他们分别承担了route和DHCP。这个router是根据是由由L3-agent  根据网络管理需要而创建的
，然后，该router就与特定的一个子网绑定到一起，管理这个子网的路由功能，router实现路由功能，则是依靠在namespace中的iptables实现。
DHCP则是根据l3-agent根据需求要创建针对特定的子网来创建，在这个namespace中，L-agent 会启动一个dnsmasq的进程，由它来实际掌握子网的DHCP功能，由于这两个namespace都是针对特定的子网创建的，因而在openstack中都是成对出现的。

网络节点：外部网桥(br-ex) 的网络
当路由从router上路由出来后，就会通过L K 传到br-ex上，而br-ex实际上是混杂模式加载在了物理网卡上，实时接收着网络上的数据包。











