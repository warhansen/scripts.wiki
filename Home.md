An introduction to what the scripts do and any notes I have about them



# Kubernetes
This installs a kubernetes single master cluster on Centos. It installs the latest version and dependencies. The only thing you need to still do after these scripts are run is the single add node kubernetes command.

# LVM_setup.sh
This partitions a drive or part thereof and creates or adds to and existing LVM. The script assumes any unused space on a drive so if you want to only use a specific part partition the drive first, then run the script. This script uses dialog go plain text depending on whether the server has internet, and whether the package is already installed. No more need to run all the xdisplay views to get details before adding to/creating a LVM.

# change_centos_to_eth0
So I got tired of Centos' new ipsl blah blah naming of interfaces. It broke most of my scripts that get things installed, so now I have a script to rename the interface to eth0!

# openvpn-install
I got this script from someone else. However I just saved the file without any reference etc. Works beautifully. Sets up a openvpn server in minutes.