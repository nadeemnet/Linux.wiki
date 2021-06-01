### Recommended file permissions on ssh 
For .ssh directory `chmod 700 ~/.ssh`    
For private keys `chmod 600 private_key`   
For public keys `chmod 644 public_key.pub`  

### How to create a ssh key pair.
`ssh-keygen -t rsa -b 4096 -N '' -C "example@email.com" -f ~/.ssh/id_rsa`.  
This will generate two keys. [private key id_rsa and public key ida_rsa.pub]. -N option is used for new_passphrase and -C is comment.  

### How to copy ssh public key to the server.
`ssh-copy-id -f test.pub test@192.168.10.21`   
This copies test.pub file into /home/test/.ssh/authorized_keys file. If the .ssh folder or authorized_file is not created earlier it will create one. Another way to copy public key is as follows.  
`cat ~/.ssh/id_rsa.pub | ssh username@remote_host "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"`   
&& in the command above means --> run second command only if the first one passes.  

### How to add user and add it to a group
`useradd <user>`   
`usermod -a -G <group> <user>`    
