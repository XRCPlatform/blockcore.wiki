Mining pool need to have possibility to communicate with more clients. Because of it is good to optimize it for better performance in this area:

Check default values with:

    sysctl net.ipv4.ip_local_port_range
    sysctl net.ipv4.tcp_fin_timeout
    sysctl net.ipv4.tcp_tw_recycle
    sysctl net.ipv4.tcp_tw_reuse
    sysctl net.core.somaxconn
    sysctl net.core.netdev_max_backlog
    sysctl net.ipv4.tcp_max_syn_backlog

You can set recommended values:

    sysctl net.ipv4.ip_local_port_range=15000 61000
    sysctl net.ipv4.tcp_fin_timeout=30
    sysctl net.ipv4.tcp_tw_recycle=1
    sysctl net.ipv4.tcp_tw_reuse=1
    sysctl net.core.somaxconn=1024
    sysctl net.core.netdev_max_backlog=2000
    sysctl net.ipv4.tcp_max_syn_backlog=2048

If you want to have this configuration permanent write them to file:
    
    nano /etc/sysctl.conf 