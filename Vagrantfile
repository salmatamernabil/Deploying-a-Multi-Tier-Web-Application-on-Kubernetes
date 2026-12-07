
Vagrant.configure("2") do |config|

  config.vm.box = "bento/ubuntu-24.04"
  config.vm.box_check_update = false

  nodes = [
    { name: "master-01", ip: "192.168.3.10", memory: 2048, cpus: 2 },
    { name: "worker-01", ip: "192.168.3.11", memory: 4096, cpus: 2 },
    { name: "worker-02", ip: "192.168.3.12", memory: 4096, cpus: 2 }
  ]

  nodes.each do |node|

    config.vm.define node[:name] do |machine|

      machine.vm.hostname = node[:name]

      machine.vm.network "private_network",
        ip: node[:ip]

      machine.vm.provider "vmware_desktop" do |vmware|
        vmware.vmx["memsize"] = node[:memory].to_s
        vmware.vmx["numvcpus"] = node[:cpus].to_s
      end

      machine.vm.provision "shell", inline: <<-SHELL
        set -e
        #apt-get update
        #apt-get install -y curl ca-certificates
      SHELL

    end
  end
end
