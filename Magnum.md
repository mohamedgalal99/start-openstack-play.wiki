# Magnum 

From [Leafcloud dashboard](https://create.leaf.cloud/), Under Container Infra, Create simple Cluster Template called demo-k8s-galal with the following specifications

![image](https://user-images.githubusercontent.com/8679870/163790960-afcc836a-d601-4853-852d-ca91d4266447.png)

After That I start creating my Kubernets cluster which will contain 1 master node and 2 worker nodes, from templet we just created demo-k8s-galal, 

![image](https://user-images.githubusercontent.com/8679870/163791027-ce5681f9-3f5e-4b5e-828d-2f7af4a005b2.png)


---

## Now From backend we will check what is Created in our Cluster and where it's created 

- List all created Cluster Templets

    ```
    $ openstack coe cluster template list | grep galal
    +--------------------------------------+--------------------------------------------------+------+
    | uuid                                 | name                                             | tags |
    +--------------------------------------+--------------------------------------------------+------+
    | a7d730b2-b457-4018-b071-2b1e1f9352c5 | demo-k8s-galal                                   |      |
    +--------------------------------------+--------------------------------------------------+------+

- Getting Info about this created Template

    ```
    $ openstack coe cluster template show demo-k8s-galal
    +-----------------------+--------------------------------------+
    | Field                 | Value                                |
    +-----------------------+--------------------------------------+
    | insecure_registry     | -                                    |
    | labels                | {}                                   |
    | updated_at            | -                                    |
    | floating_ip_enabled   | True                                 |
    | fixed_subnet          | -                                    |
    | master_flavor_id      | ec1.medium                           |
    | uuid                  | a7d730b2-b457-4018-b071-2b1e1f9352c5 |
    | no_proxy              | -                                    |
    | https_proxy           | -                                    |
    | tls_disabled          | False                                |
    | keypair_id            | galal                                |
    | public                | False                                |
    | http_proxy            | -                                    |
    | docker_volume_size    | 20                                   |
    | server_type           | vm                                   |
    | external_network_id   | ee54f79e-d33a-4866-8df0-4a4576d70243 |
    | cluster_distro        | fedora-coreos                        |
    | image_id              | FedoraCoreOS32                       |
    | volume_driver         | -                                    |
    | registry_enabled      | False                                |
    | docker_storage_driver | -                                    |
    | apiserver_port        | -                                    |
    | name                  | demo-k8s-galal                       |
    | created_at            | 2022-04-17T09:43:53+00:00            |
    | network_driver        | calico                               |
    | fixed_network         | -                                    |
    | coe                   | kubernetes                           |
    | flavor_id             | ec1.medium                           |
    | master_lb_enabled     | True                                 |
    | dns_nameserver        | -                                    |
    | hidden                | False                                |
    | tags                  |                                      |
    +-----------------------+--------------------------------------+

- Getting info about Created Cluster

    ```
     $ openstack coe cluster show demo-k8s-01
    +----------------------+-----------------------------------------------------------------------------------------------------------+
    | Field                | Value                                                                                                     |
    +----------------------+-----------------------------------------------------------------------------------------------------------+
    | status               | CREATE_COMPLETE                                                                                           |
    | health_status        | UNKNOWN                                                                                                   |
    | cluster_template_id  | a7d730b2-b457-4018-b071-2b1e1f9352c5                                                                      |
    | node_addresses       | ['10.0.0.219', '10.0.0.226']                                                                              |
    | uuid                 | c5d7321b-3e9b-41e3-81ae-09df90efa3c6                                                                      |
    | stack_id             | 53cf7605-4950-4f8f-b167-24777271a566                                                                      |
    | status_reason        | None                                                                                                      |
    | created_at           | 2022-04-17T09:49:41+00:00                                                                                 |
    | updated_at           | 2022-04-17T09:57:02+00:00                                                                                 |
    | coe_version          | v1.18.2                                                                                                   |
    | labels               | {'availability_zone': 'europe-nl-ams1', 'auto_scaling_enabled': 'False', 'auto_healing_enabled': 'False'} |
    | labels_overridden    | {}                                                                                                        |
    | labels_skipped       | {}                                                                                                        |
    | labels_added         | {'availability_zone': 'europe-nl-ams1', 'auto_scaling_enabled': 'False', 'auto_healing_enabled': 'False'} |
    | fixed_network        | None                                                                                                      |
    | fixed_subnet         | None                                                                                                      |
    | floating_ip_enabled  | False                                                                                                     |
    | faults               |                                                                                                           |
    | keypair              | galal                                                                                                     |
    | api_address          | https://10.0.0.63:6443                                                                                    |
    | master_addresses     | ['10.0.0.63']                                                                                             |
    | master_lb_enabled    | False                                                                                                     |
    | create_timeout       | 60                                                                                                        |
    | node_count           | 2                                                                                                         |
    | discovery_url        | https://discovery.etcd.io/dc9e153ae3d85996962e6c2fedf5af7a                                                |
    | docker_volume_size   | 20                                                                                                        |
    | master_count         | 1                                                                                                         |
    | container_version    | 1.12.6                                                                                                    |
    | name                 | demo-k8s-01                                                                                               |
    | master_flavor_id     | ec1.medium                                                                                                |
    | flavor_id            | ec1.medium                                                                                                |
    | health_status_reason | {'api': 'The cluster demo-k8s-01 is not accessible.'}                                                     |
    | project_id           | 17e5a06a7ce34fb689b6e0ee062f663c                                                                          |
    +----------------------+-----------------------------------------------------------------------------------------------------------+

- Getting nodes group related to our cluster, show that we have 1 master and 2 worker nodes

    ```
        $ openstack coe nodegroup list demo-k8s-01
    +--------------------------------------+----------------+------------+----------------+------------+-----------------+--------+
    | uuid                                 | name           | flavor_id  | image_id       | node_count | status          | role   |
    +--------------------------------------+----------------+------------+----------------+------------+-----------------+--------+
    | 585e0e33-865d-4888-bcd2-ec00f529b112 | default-master | ec1.medium | FedoraCoreOS32 |          1 | CREATE_COMPLETE | master |
    | bfa8cc40-87cb-43c6-b8f6-a5256015843a | default-worker | ec1.medium | FedoraCoreOS32 |          2 | CREATE_COMPLETE | worker |
    +--------------------------------------+----------------+------------+----------------+------------+-----------------+--------+

- Show those node-group info

    ```
     $ openstack coe nodegroup show demo-k8s-01 585e0e33-865d-4888-bcd2-ec00f529b112
    +--------------------+-----------------------------------------------------------------------------------------------------------+
    | Field              | Value                                                                                                     |
    +--------------------+-----------------------------------------------------------------------------------------------------------+
    | uuid               | 585e0e33-865d-4888-bcd2-ec00f529b112                                                                      |
    | name               | default-master                                                                                            |
    | cluster_id         | c5d7321b-3e9b-41e3-81ae-09df90efa3c6                                                                      |
    | project_id         | 17e5a06a7ce34fb689b6e0ee062f663c                                                                          |
    | docker_volume_size | 20                                                                                                        |
    | labels             | {'availability_zone': 'europe-nl-ams1', 'auto_scaling_enabled': 'False', 'auto_healing_enabled': 'False'} |
    | labels_overridden  | {}                                                                                                        |
    | labels_skipped     | {}                                                                                                        |
    | labels_added       | {}                                                                                                        |
    | flavor_id          | ec1.medium                                                                                                |
    | image_id           | FedoraCoreOS32                                                                                            |
    | node_addresses     | ['10.0.0.63']                                                                                             |
    | node_count         | 1                                                                                                         |
    | role               | master                                                                                                    |
    | max_node_count     | None                                                                                                      |
    | min_node_count     | 1                                                                                                         |
    | is_default         | True                                                                                                      |
    | stack_id           | 53cf7605-4950-4f8f-b167-24777271a566                                                                      |
    | status             | CREATE_COMPLETE                                                                                           |
    | status_reason      | Stack CREATE completed successfully                                                                       |
    +--------------------+-----------------------------------------------------------------------------------------------------------+
    
    $ openstack coe nodegroup show demo-k8s-01 bfa8cc40-87cb-43c6-b8f6-a5256015843a
    +--------------------+-----------------------------------------------------------------------------------------------------------+
    | Field              | Value                                                                                                     |
    +--------------------+-----------------------------------------------------------------------------------------------------------+
    | uuid               | bfa8cc40-87cb-43c6-b8f6-a5256015843a                                                                      |
    | name               | default-worker                                                                                            |
    | cluster_id         | c5d7321b-3e9b-41e3-81ae-09df90efa3c6                                                                      |
    | project_id         | 17e5a06a7ce34fb689b6e0ee062f663c                                                                          |
    | docker_volume_size | 20                                                                                                        |
    | labels             | {'availability_zone': 'europe-nl-ams1', 'auto_scaling_enabled': 'False', 'auto_healing_enabled': 'False'} |
    | labels_overridden  | {}                                                                                                        |
    | labels_skipped     | {}                                                                                                        |
    | labels_added       | {}                                                                                                        |
    | flavor_id          | ec1.medium                                                                                                |
    | image_id           | FedoraCoreOS32                                                                                            |
    | node_addresses     | ['10.0.0.219', '10.0.0.226']                                                                              |
    | node_count         | 2                                                                                                         |
    | role               | worker                                                                                                    |
    | max_node_count     | None                                                                                                      |
    | min_node_count     | 1                                                                                                         |
    | is_default         | True                                                                                                      |
    | stack_id           | 53cf7605-4950-4f8f-b167-24777271a566                                                                      |
    | status             | CREATE_COMPLETE                                                                                           |
    | status_reason      | Stack CREATE completed successfully                                                                       |
    +--------------------+-----------------------------------------------------------------------------------------------------------+

- Try to find on which server group our new compute nodes, which host k8s created

    ```
    $ openstack server group list --all-projects | grep "demo-k8s-01"
    +--------------------------------------+---------------------------------------------------------------------+--------------------+
    | ID                                   | Name                                                                | Policies           |
    +--------------------------------------+---------------------------------------------------------------------+--------------------+
    | c1a8db0e-33cf-43ef-9df2-5ea9e594cf02 | demo-k8s-01-4hniftwpemae-master_nodes_server_group-yrb6zp7gissx     | soft-anti-affinity |
    | 12e8fb2b-ddee-4e9d-9959-bd87faa319f0 | demo-k8s-01-4hniftwpemae-worker_nodes_server_group-iglv3f4zx2lj     | soft-anti-affinity |
    +--------------------------------------+---------------------------------------------------------------------+--------------------+

From this output we can see that our cluster, by default, created as soft-anti-affinity

- Show Instances member of each server group

    ```
    $ openstack server group show c1a8db0e-33cf-43ef-9df2-5ea9e594cf02
    +----------+-----------------------------------------------------------------+
    | Field    | Value                                                           |
    +----------+-----------------------------------------------------------------+
    | id       | c1a8db0e-33cf-43ef-9df2-5ea9e594cf02                            |
    | members  | 7000a835-3b19-4706-9dec-917bad30998b                            |
    | name     | demo-k8s-01-4hniftwpemae-master_nodes_server_group-yrb6zp7gissx |
    | policies | soft-anti-affinity                                              |
    +----------+-----------------------------------------------------------------+
    
    $ openstack server group show 12e8fb2b-ddee-4e9d-9959-bd87faa319f0
    +----------+----------------------------------------------------------------------------+
    | Field    | Value                                                                      |
    +----------+----------------------------------------------------------------------------+
    | id       | 12e8fb2b-ddee-4e9d-9959-bd87faa319f0                                       |
    | members  | 2175081f-e4b8-4543-a96f-5e69aa8ad6c9, 9329487c-9c47-4458-b80a-d5841625667f |
    | name     | demo-k8s-01-4hniftwpemae-worker_nodes_server_group-iglv3f4zx2lj            |
    | policies | soft-anti-affinity                                                         |
    +----------+----------------------------------------------------------------------------+

- To get info about Instances related to our Cluster

    ```
    $ openstack server list --all-projects --name demo-k8s-01
    +--------------------------------------+-----------------------------------+--------+------------------------+----------------+------------+
    | ID                                   | Name                              | Status | Networks               | Image          | Flavor     |
    +--------------------------------------+-----------------------------------+--------+------------------------+----------------+------------+
    | 9329487c-9c47-4458-b80a-d5841625667f | demo-k8s-01-4hniftwpemae-node-0   | ACTIVE | demo-k8s-01=10.0.0.219 | FedoraCoreOS32 | ec1.medium |
    | 2175081f-e4b8-4543-a96f-5e69aa8ad6c9 | demo-k8s-01-4hniftwpemae-node-1   | ACTIVE | demo-k8s-01=10.0.0.226 | FedoraCoreOS32 | ec1.medium |
    | 7000a835-3b19-4706-9dec-917bad30998b | demo-k8s-01-4hniftwpemae-master-0 | ACTIVE | demo-k8s-01=10.0.0.63  | FedoraCoreOS32 | ec1.medium |
    +--------------------------------------+-----------------------------------+--------+------------------------+----------------+------------+

- Check on which compute nodes those instances located

    ```
    $ openstack server show 9329487c-9c47-4458-b80a-d5841625667f 
    +-------------------------------------+-------------------------------------------------------------------+
    | Field                               | Value                                                             |
    +-------------------------------------+-------------------------------------------------------------------+
    | OS-DCF:diskConfig                   | MANUAL                                                            |
    | OS-EXT-AZ:availability_zone         | europe-nl-ams1                                                    |
    | OS-EXT-SRV-ATTR:host                | casual-akita.maas                                                 |
    | OS-EXT-SRV-ATTR:hypervisor_hostname | casual-akita.maas                                                 |
    | OS-EXT-SRV-ATTR:instance_name       | instance-0001102e                                                 |
    | OS-EXT-STS:power_state              | Running                                                           |
    | OS-EXT-STS:task_state               | None                                                              |
    | OS-EXT-STS:vm_state                 | active                                                            |
    | OS-SRV-USG:launched_at              | 2022-04-17T09:54:23.000000                                        |
    | OS-SRV-USG:terminated_at            | None                                                              |
    | accessIPv4                          |                                                                   |
    | accessIPv6                          |                                                                   |
    | addresses                           | demo-k8s-01=10.0.0.219                                            |
    | config_drive                        |                                                                   |
    | created                             | 2022-04-17T09:53:36Z                                              |
    | flavor                              | ec1.medium (ec1.medium)                                           |
    | hostId                              | 9c48ec75f9dce9b59b9b468e710dba1ba3f69851278a15ca6f1e2e32          |
    | id                                  | 9329487c-9c47-4458-b80a-d5841625667f                              |
    | image                               | FedoraCoreOS32 (446aab5d-3d8d-4d66-ac91-dc501f77d9a7)             |
    | key_name                            | None                                                              |
    | name                                | demo-k8s-01-4hniftwpemae-node-0                                   |
    | progress                            | 0                                                                 |
    | project_id                          | 17e5a06a7ce34fb689b6e0ee062f663c                                  |
    | properties                          |                                                                   |
    | security_groups                     | name='demo-k8s-01-4hniftwpemae-secgroup_kube_minion-7r2jfv2fopwo' |
    | status                              | ACTIVE                                                            |
    | updated                             | 2022-04-17T09:54:23Z                                              |
    | user_id                             | c371af37fce94c1a9c360fe7a15ae716                                  |
    | volumes_attached                    | id='2b06f395-91f5-46b8-b309-63c596f4e3ff'                         |
    +-------------------------------------+-------------------------------------------------------------------+

    $ openstack server show 2175081f-e4b8-4543-a96f-5e69aa8ad6c9 
    +-------------------------------------+-------------------------------------------------------------------+
    | Field                               | Value                                                             |
    +-------------------------------------+-------------------------------------------------------------------+
    | OS-DCF:diskConfig                   | MANUAL                                                            |
    | OS-EXT-AZ:availability_zone         | europe-nl-ams1                                                    |
    | OS-EXT-SRV-ATTR:host                | wired-goat.maas                                                   |
    | OS-EXT-SRV-ATTR:hypervisor_hostname | wired-goat.maas                                                   |
    | OS-EXT-SRV-ATTR:instance_name       | instance-0001102b                                                 |
    | OS-EXT-STS:power_state              | Running                                                           |
    | OS-EXT-STS:task_state               | None                                                              |
    | OS-EXT-STS:vm_state                 | active                                                            |
    | OS-SRV-USG:launched_at              | 2022-04-17T09:54:07.000000                                        |
    | OS-SRV-USG:terminated_at            | None                                                              |
    | accessIPv4                          |                                                                   |
    | accessIPv6                          |                                                                   |
    | addresses                           | demo-k8s-01=10.0.0.226                                            |
    | config_drive                        |                                                                   |
    | created                             | 2022-04-17T09:53:34Z                                              |
    | flavor                              | ec1.medium (ec1.medium)                                           |
    | hostId                              | 4cea35a81deccbf174c7b2fd5f102dded46814d0f49fe5e414eb10c2          |
    | id                                  | 2175081f-e4b8-4543-a96f-5e69aa8ad6c9                              |
    | image                               | FedoraCoreOS32 (446aab5d-3d8d-4d66-ac91-dc501f77d9a7)             |
    | key_name                            | None                                                              |
    | name                                | demo-k8s-01-4hniftwpemae-node-1                                   |
    | progress                            | 0                                                                 |
    | project_id                          | 17e5a06a7ce34fb689b6e0ee062f663c                                  |
    | properties                          |                                                                   |
    | security_groups                     | name='demo-k8s-01-4hniftwpemae-secgroup_kube_minion-7r2jfv2fopwo' |
    | status                              | ACTIVE                                                            |
    | updated                             | 2022-04-17T09:54:07Z                                              |
    | user_id                             | c371af37fce94c1a9c360fe7a15ae716                                  |
    | volumes_attached                    | id='88ecc382-127f-4aeb-8cbb-cf140d7a41ad'                         |
    +-------------------------------------+-------------------------------------------------------------------+

    $ openstack server show 7000a835-3b19-4706-9dec-917bad30998b 
    +-------------------------------------+-------------------------------------------------------------------+
    | Field                               | Value                                                             |
    +-------------------------------------+-------------------------------------------------------------------+
    | OS-DCF:diskConfig                   | MANUAL                                                            |
    | OS-EXT-AZ:availability_zone         | europe-nl-ams1                                                    |
    | OS-EXT-SRV-ATTR:host                | wired-goat.maas                                                   |
    | OS-EXT-SRV-ATTR:hypervisor_hostname | wired-goat.maas                                                   |
    | OS-EXT-SRV-ATTR:instance_name       | instance-00011028                                                 |
    | OS-EXT-STS:power_state              | Running                                                           |
    | OS-EXT-STS:task_state               | None                                                              |
    | OS-EXT-STS:vm_state                 | active                                                            |
    | OS-SRV-USG:launched_at              | 2022-04-17T09:50:20.000000                                        |
    | OS-SRV-USG:terminated_at            | None                                                              |
    | accessIPv4                          |                                                                   |
    | accessIPv6                          |                                                                   |
    | addresses                           | demo-k8s-01=10.0.0.63                                             |
    | config_drive                        |                                                                   |
    | created                             | 2022-04-17T09:50:09Z                                              |
    | flavor                              | ec1.medium (ec1.medium)                                           |
    | hostId                              | 4cea35a81deccbf174c7b2fd5f102dded46814d0f49fe5e414eb10c2          |
    | id                                  | 7000a835-3b19-4706-9dec-917bad30998b                              |
    | image                               | FedoraCoreOS32 (446aab5d-3d8d-4d66-ac91-dc501f77d9a7)             |
    | key_name                            | None                                                              |
    | name                                | demo-k8s-01-4hniftwpemae-master-0                                 |
    | progress                            | 0                                                                 |
    | project_id                          | 17e5a06a7ce34fb689b6e0ee062f663c                                  |
    | properties                          |                                                                   |
    | security_groups                     | name='demo-k8s-01-4hniftwpemae-secgroup_kube_master-6oahj3azh5ga' |
    | status                              | ACTIVE                                                            |
    | updated                             | 2022-04-17T09:50:20Z                                              |
    | user_id                             | c371af37fce94c1a9c360fe7a15ae716                                  |
    | volumes_attached                    | id='571c26da-3dcf-48b3-9189-3e882d2051cb'                         |
    +-------------------------------------+-------------------------------------------------------------------+

