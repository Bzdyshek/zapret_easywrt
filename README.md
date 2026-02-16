# zapret_easywrt
KickStarter for install zapret daemon to EasyWRT routers simply

1. Update firmware first
2. connect to router by ssh using you login and password
      ##### For example     
    ssh -oHostKeyAlgorithms=+ssh-rsa admin@192.168.1.1

   ##### For Windows you can use Putty or BitWiseSSH or use your favorite application.

4. Download the script using curl to /tmp directory
     ##### For example
    curl -L -O [link_to_raw file] && sh install.sh
     
5. follow the installer's questions and instructions
     All questions of "Y/N" except answer NFQWS method must be default.
6. At the end of the installation, a health check will be launched on the video segment from youtube.
7. Install is done 
