# -*- mode: ruby -*-
# vi: set ft=ruby :
DB_HOST = "192.168.56.11"
DB_PORT = "3306"
DB_NAME = ENV.fetch("DB_NAME", "petclinic")
DB_USER = ENV.fetch("DB_USER")
DB_PASS = ENV.fetch("DB_PASS")
APP_PORT = 8081
APP_USER = "dr1ftee"
APP_HOST = "192.168.56.10"

Vagrant.configure("2") do |config|
  config.vm.define "DB_VM" do |db|
    db.vm.box = "ubuntu/jammy64"
    db.vm.hostname = "db-vm"
    db.vm.network "private_network", ip: DB_HOST

    db.vm.provider "virtualbox" do |vb|
      vb.memory = 1024
      vb.cpus = 1
    end

    db.vm.provision "shell", inline: <<-SHELL
      set -e
      apt-get update
      apt-get install -y mysql-server
      sed -i "s/^bind-address.*/bind-address = #{DB_HOST}/" /etc/mysql/mysql.conf.d/mysqld.cnf
      systemctl restart mysql
      mysql -e "CREATE DATABASE IF NOT EXISTS #{DB_NAME};
      CREATE USER IF NOT EXISTS '#{DB_USER}'@'192.168.56.%' IDENTIFIED BY '#{DB_PASS}';
      GRANT ALL PRIVILEGES ON #{DB_NAME}.* TO '#{DB_USER}'@'192.168.56.%';
      FLUSH PRIVILEGES;"
    SHELL
  end

  config.vm.define "APP_VM" do |app|
    app.vm.box = "ubuntu/jammy64"
    app.vm.hostname = "app-vm"
    app.vm.network "private_network", ip: APP_HOST
    app.vm.network "forwarded_port", guest: 8080, host: APP_PORT

    app.vm.provider "virtualbox" do |vb|
      vb.memory = 2048
      vb.cpus = 2
    end

    app.vm.provision "shell", inline: <<-SHELL
      set -e
      apt-get update
      apt-get install -y mysql-client openjdk-17-jdk git
      id -u #{APP_USER} >/dev/null 2>&1 || useradd -m #{APP_USER}
      cd /home/#{APP_USER}
      sudo -u #{APP_USER} git clone https://github.com/Dr1ftee223/PetClinic.git
      cd /home/#{APP_USER}/devops/HW-4/step-project1/spring-petclinic
      sudo -u #{APP_USER} bash ./mvnw clean package
      sudo -u #{APP_USER} env DB_HOST=#{DB_HOST} DB_PORT=#{DB_PORT} DB_NAME=#{DB_NAME} DB_USER=#{DB_USER} DB_PASS=#{DB_PASS} MYSQL_URL=jdbc:mysql://#{DB_HOST}:#{DB_PORT}/#{DB_NAME} MYSQL_USER=#{DB_USER} MYSQL_PASS=#{DB_PASS} nohup java -jar target/*.jar --spring.profiles.active=mysql > /home/#{APP_USER}/petclinic.log 2>&1 < /dev/null &
    SHELL
  end
end
