# Source

[https://www.linode.com/docs/databases/redis/install-and-configure-redis-on-centos-7](https://www.linode.com/docs/databases/redis/install-and-configure-redis-on-centos-7)

# Instructions

    sudo yum update
    sudo yum install epel-release
    sudo yum update
    sudo yum install redis
    sudo systemctl start redis
    redis-cli ping                          ---should get pong answer