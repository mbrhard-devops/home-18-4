$lighthouse_name = "lighthouse-01"
$lighthouse_ip = "192.168.56.20"
$vector_name = "vector-01"
$vector_ip = "192.168.56.21"
$clickhouse_name = "clickhouse-01"
$clickhouse_ip = "192.168.56.22"

$box = "ubuntu/jammy64"
$ssh_key_path = File.expand_path("~/.ssh/id_ed25519.pub")

Vagrant.configure("2") do |config|
  config.ssh.insert_key = false
  config.vm.box_check_update = false

  [$lighthouse_name, $vector_name, $clickhouse_name].each do |name|
    config.vm.define name do |host|
      host.vm.box = $box
      host.vm.hostname = name
      
      ip = case name
           when $lighthouse_name then $lighthouse_ip
           when $vector_name then $vector_ip
           when $clickhouse_name then $clickhouse_ip
           end
      host.vm.network "private_network", ip: ip

      host.vm.provider "virtualbox" do |vb|
        vb.cpus = 2
        vb.memory = (name == $clickhouse_name) ? 4096 : 2048
        vb.name = name
      end

      # 1. Создаём директорию
      host.vm.provision "shell", inline: <<-SHELL
        mkdir -p /home/vagrant/.ssh
        chmod 700 /home/vagrant/.ssh
      SHELL

      # 2. Копируем ТВОЙ ключ (раскомментировано и исправлено)
      host.vm.provision "file", source: $ssh_key_path, destination: "/home/vagrant/.ssh/authorized_keys"

      # 3. Чиним права (гарантия, что SSH примет ключ)
      host.vm.provision "shell", inline: <<-SHELL
        chmod 600 /home/vagrant/.ssh/authorized_keys
        chown -R vagrant:vagrant /home/vagrant/.ssh
        systemctl restart ssh
      SHELL
    end
  end
end