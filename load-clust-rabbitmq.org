#+TITLE: Load-clust-rabbitmq Experimentation
#+AUTHOR: Discovery

* Purpose 

Evaluate with a clustered rabbitmq.

* Configuration
- physical nodes :: 1 control, 1 network, 20 computes, 1 util, 3 rabbitmq-node.

- control :: neutron_server, nova_scheduler,
     nova_novncproxy, nova_consoleauth, nova_api, glance_api,
     glance_registry, keystone, cron, memcached
     kolla_toolbox, heka, cadvisor, docker_registry,
     nova_conductor,collectd
- network :: neutron_metadata_agent, neutron_l3_agent,
     neutron_dhcp_agent, neutron_openvswitch_agent,
     neutron_openvswitch_agent, openvswitch_db, keepalived,
     cron, kolla_toolbox, haproxy, heka, cadvisor, collectd
- compute :: nova_ssh, nova_libvirt, nova_compute_fake_1, ...,
     nova_compute_fake_#fake, openvswitch_db, openvswitch_vswitchd,
     neutron_openvswitch_agent, neutron_openvswitch_agent_fake_1, ...,
     neutron_openvswitch_agent_fake_#fake, cron, kolla_toolbox, heka,
     cadvisor, , collectd
- util :: cadvisor, grafana, influx (rally)
- 3 rabbitmq-node :: rabbitmq, cadvisor, collectd, heka

* Get results
First, find the name of the host machine.
#+BEGIN_SRC sh
cd results
vagrant up load-clust-rabbit
#+END_SRC

* Experimental protocol

#+BEGIN_SRC sh
deploy 1000 nodes openstack
boot_and_delete concurrency=50 times=100
wait 
boot_and_list concurrency=50 times=100
#+END_SRC

More concretely : 
#+BEGIN_SRC sh
./kolla-g5k.py ;  sleep 500; ./kolla-g5k.py bench --scenarios=vanilla-boot-delete-then-boot-list.txt --times=100 --concurrency=50 --wait=100 ; sleep 300; ./kolla-g5k.py ben|
ch --scenarios=vanilla-boot-delete-then-boot-list.txt --times=100 --concurrency=50 --wait=100
#+END_SRC sh

#+BEGIN_SRC sh
> cat vanilla-boot-delete-then-boot-list.txt
disco-rally-boot-and-delete.json
disco-rally-boot-and-list.json
#+END_SRC sh


