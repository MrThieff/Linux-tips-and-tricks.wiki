### Open port for a specific IP address with firewall-cmd on CentOS:
    firewall-cmd --permanent --zone=public --add-rich-rule='
      rule family="ipv4"
      source address="172.17.0.1/32"
      port protocol="tcp" port="666" accept'

    firewall-cmd --permanent --zone=testing --remove-rich-rule='
      rule family=ipv4
      source address=10.0.0.0/24 
      destination address=192.168.0.10/32 
      port port=8080-8090 protocol=tcp accept'

### docker
    firewall-cmd --permanent --zone=trusted --change-interface=docker0 && /
    firewall-cmd --permanent --zone=trusted --add-port=4243/tcp && /
    firewall-cmd --reload

### reassigne interface
`firewall-cmd --zone=public --remove-interface=eth1 &&\`
`firewall-cmd --zone=public --remove-interface=eth1 --permanent &&\`
`firewall-cmd --zone=internal --add-interface=eth1 &&\`
`firewall-cmd --zone=internal --add-interface=eth1 --permanent &&\`
`firewall-cmd --reload &&\`
`firewall-cmd --list-all-zones`