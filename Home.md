Welcome to the acme-motd wiki!


provider "nutanix"{
    username  = "admin"
    password  = "techX2018!"
    endpoint = "10.21.28.29"
    insecure = true
 }

 resource "nutanix_virtual_machine" "terraform-vm1“ {
    name = "terraform-vm1"
    spec {
        resources = {
            num_vcpus_per_socket = 1
            num_sockets = 1
            memory_size_mib = 1024
            power_state = "ON"
            nic_list = [
                {
                    nic_type = "NORMAL_NIC"
                    subnet_reference = {
                        kind = "subnet"
                        uuid = "c3fde26e-240e-4cdc-bd18-ba76cbb8addd"
                    }
                }
            ]
            disk_list = [
                {
                    data_source_reference = {
                        kind = "image"
                        name = "CentOS"
                        uuid = "69eeaef6-5d72-4956-a5a4-324cb12cdb7f"
                    }
                }
            ]

        }
    }
    provisioner "remote-exec"{
        inline = [
        ]
        connection {
            type = "ssh"
            user = "root"
            password = "nutanix/4u"
            host = "${nutanix_virtual_machine.terraform-vm1.ip_address}"
        }
    }
}

output "ip" {
    value = "${nutanix_virtual_machine.terraform-vm.ip_address}"
}
