An introduction to what the scripts do and any notes I have about them

# LVM_setup.sh
This partitions a drive or part thereof and creates or adds to and existing LVM. The script assumes any unused space on a drive so if you want to only use a specific part partition the drive first, then run the script. This script uses dialog go plain text depending on whether the server has internet, and whether the package is already installed.