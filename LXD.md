# LXD
1. ### Installing
   Install Lxd  `sudo apt-get -t trusty-backports install lxd`

2. ### Creating images

   Create image from your container - 

   `lxc publish my-container --alias my-new-image`

3. ### Managing Images
   While initing it you will be asked about network and other stuff. Besides, you can make the lxd demon global.Thus it can be accessed from other hosts if they know the password. You can start containers on remote  machines. On the machine which you want to be managed issue

   `lxc config set core.trust_password "some password"`

   then on the machine from which you want to manage the remote one -

   `lxc remote add [NAME] [HOST]`

    then, if you want to enter a remote contaner
    
    `sudo lxc exec [NAME]:[CONTAINER NAME]`
     
    then you can get an information about some image
  
    `lxc image info [NAME]:[IMAGE NAME]`

    and finally you can copy it to the local or any other machine

    `lxc image copy [NAME]:[IMAGE NAME] local:` 

    `lxc remote add staging 167.114.101.163`
    
4. ### Managing Containers
    `lxc launch images:[name] [your-container-name]`