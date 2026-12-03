Vagrant.configure("2") do |config|

  config.vm.box = "cloudsoe/ubuntu-24.04"
  config.vm.box_check_update = false

  machines = [
    { name: "web1", ip: "192.168.57.11", memory: 384, cpus: 1 },
    { name: "web2", ip: "192.168.57.12", memory: 384, cpus: 1 },
    { name: "web3", ip: "192.168.57.13", memory: 384, cpus: 1 },
    { name: "web4", ip: "192.168.57.14", memory: 384, cpus: 1 },
    { name: "lb",   ip: "192.168.57.20", memory: 384, cpus: 1 },
    { name: "monitor", ip: "192.168.57.30", memory: 1024, cpus: 2 }
  ]

  machines.each do |machine|
    config.vm.define machine[:name] do |node|

      node.vm.hostname = machine[:name]

      node.vm.network "private_network",
        ip: machine[:ip],
        libvirt__network_name: "sre-net"

      node.vm.provider :libvirt do |libvirt|
        libvirt.memory = machine[:memory]
        libvirt.cpus = machine[:cpus]
        libvirt.driver = "kvm"
        libvirt.nested = true

        # Dedicated management network for this project.
        libvirt.management_network_name = "sre-mgmt"
        libvirt.management_network_address = "192.168.58.0/24"
      end

    end
  end

end
