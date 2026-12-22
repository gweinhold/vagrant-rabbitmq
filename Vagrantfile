# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure(2) do |config|

  config.vm.hostname = "rabbitmq-vm"
  config.vm.box = "ubuntu/trusty32"
  config.vm.network :forwarded_port, guest: 5672, host: 5672, host_ip: "127.0.0.1"
  config.vm.network :forwarded_port, guest: 15672, host: 15672, host_ip: "127.0.0.1"

  config.vm.provision "shell",
    env: {
      "RABBITMQ_USER" => ENV["RABBITMQ_USER"],
      "RABBITMQ_PASS" => ENV["RABBITMQ_PASS"]
    }.reject { |_, v| v.nil? || v.empty? },
    inline: <<-SHELL
    set -eu

    apt-get -qq update
    apt-get -qq install -y rabbitmq-server

    rabbitmq-plugins enable rabbitmq_management
    service rabbitmq-server restart

    # Keep default 'guest' account restricted to guest loopback; provision a dedicated user for host access.
    USER_NAME="${RABBITMQ_USER:-rabbitmq-admin}"
    if [ -n "${RABBITMQ_PASS:-}" ]; then
      USER_PASS="$RABBITMQ_PASS"
      GENERATED_PASS=0
    else
      USER_PASS="$(openssl rand -base64 24)"
      GENERATED_PASS=1
    fi

    if rabbitmqctl list_users | awk '{print $1}' | grep -Fqx -- "$USER_NAME"; then
      rabbitmqctl change_password "$USER_NAME" "$USER_PASS" >/dev/null
    else
      rabbitmqctl add_user "$USER_NAME" "$USER_PASS" >/dev/null
    fi
    rabbitmqctl set_user_tags "$USER_NAME" administrator >/dev/null
    rabbitmqctl set_permissions -p / "$USER_NAME" ".*" ".*" ".*" >/dev/null

    if [ "$GENERATED_PASS" -eq 1 ]; then
      echo "Provisioned RabbitMQ admin user '$USER_NAME' with generated password: $USER_PASS"
    else
      echo "Provisioned RabbitMQ admin user '$USER_NAME' using RABBITMQ_PASS from environment."
    fi
  SHELL
  
  config.vm.provider :virtualbox do |v|
    v.name = "rabbitmq-vm"
  end

end
