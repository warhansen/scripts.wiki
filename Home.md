An introduction to what the scripts do and any notes I have about them




# LVM_setup.sh
This partitions a drive or part thereof and creates or adds to and existing LVM. The script assumes any unused space on a drive so if you want to only use a specific part partition the drive first, then run the script. This script uses dialog go or plain text depending on whether the server has internet, and whether the package is already installed. No more need to run all the lvdisplay or vgdisplay views to get details before adding to/creating a LVM.

# centos_XXXXX_upgrade scripts
These are Centos scripts to update various softwares with newest versions. I trigger them from cron

# flatten_dir_and_rename.sh
Copy this script to a folder. If run, it will copy all files in child directories to the current directory. If it comes across filenames that already exist it will prefix the filename with a number until it can copy the file without overwriting another file.

# change_centos_to_eth0
So I got tired of Centos' new ipsl blah blah naming of interfaces. It broke most of my scripts that get things installed, so now I have a script to rename the interface to eth0!

# git_change_push/pull
A little script that checks if there were any git changes before running a push (or a pull). These are mainly for one-way traffic, so if your server always pulls then use the push, and if it always pulls, use the pull.

# iptables_cloudflare_ips_update
A little script that adds the latests IP's used by cloudflare in case you only want to allow access to your server from Cloudlfare

# openvpn-install
I got this script from someone else. (https://github.com/Nyr/openvpn-install). Works beautifully. Sets up a openvpn server in minutes.

# plex_update
Just point a cron to this. This checks for an update, if there are none nothing happens, if there is it will update and restart plex server. I often set this up with a @reboot cron job, so when you put on your media server it first checks for an update.

# Python -> wsadmin
I have recently got started on Websphere WAS. Being in a DevOps role naturally I am using the API, ie, wsadmin. For this reason I have started adding scripts I write do some tasks that need to get done regularly. And of course I think the IBM official website is close to useless except as reference!

