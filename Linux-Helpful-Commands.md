Helpful Linux Commands (Mostly RHEL)
# previous line string
!!
sudo !!

#ctrl-R reverse history (searches history of previous commands)
ctrl-r

#cat with a prefix
perl -pe 's/^/### /' $file # Essentially cat command with a prefix

#Get remote timestamp samples
ntpdate -q 1.debian.pool.ntp.org  #query only
date -d "$(curl -s --head http://google.com | grep ^Date: | sed 's/Date: //g')"
#get google time and then convert to EST as a date variable that can be used in scripting
	newDate=`TZ=America/New_York date --date="$(curl -s --head http://google.com | grep ^Date: | sed 's/Date: //g')" '+%Y.%m.%d %H:%M:%S'`
	echo $newDate
	
	#or broken up as to reuse the same date for multiple uses
	correctDate="$(curl -s --head http://google.com | grep ^Date: | sed 's/Date: //g')"
	newDate=`TZ=America/New_York date --date="$correctDate" '+%Y.%m.%d %H:%M:%S'`
	echo $newDate
	
#search for dates in rap logs
 cat /rapsrv/ectel/RAP/Server/logs/rap/rap_matchmaker_7585.log | grep Date

#ssh key copy
ssh-copy-id user@hostname.example.com
#Create ssh key 
ssh-keygen -t rsa
#ssh-keygen -t rsa -b 4096 -f ~/.ssh/vps-cloud.web-server.key -C "My web-server key"
ssh-keygen -t rsa -b 4096 -f /data/connect/keys/local/whatever.key -C "FTP whateverKey"

 
# to fix column width in VI run this command outside of vi
stty columns 120
# toggle line numbers in VI #
:set nu
:Set nu!

#find items older than 10 days in current directory only
find * -maxdepth 0 -type f -mtime +10 

#find items older than 10 days and move to folder 
find * -maxdepth 0 -type f -mtime +2 -exec mv {} older/ \; 

# Find and remove items older than 10 days
find * -maxdepth 0 -type f -mtime +10 -exec rm {}  \;
	#To many vars  
	find . -name "*.done.gz" -type f -mtime +10 -exec rm {} \;


#uncompress current directory using gunzip
gunzip *.gz
#uncompress unexpected end of file
gunzip < file.txt.gz > file.txt 

#compress all contents in directory using gunzip
gzip *

#count all files with 6599 in them 
# That's wc -L  but lowercase 1 l
l | grep 6599 | wc -l
l | grep -c 6599

#Search all file contents in a directory
grep 'search term' *

#delete all files under 52 bytes
find . -name "*.inp" -size -52c -delete
#delete all files exactly 31 bytes 2nd method
find . -name "*.out" -size 31c -exec rm {} \;
#delete all files exactly 0 bytes 2nd method
find . -name "*.done" -size 0c -exec rm -f {} \;

#inside of mail and you want to remove it all
d *
q
# q for quit.. e for exit. exit does not save changes.

#count files in current directory by date file was created/modified
stat -c "%y" * |cut -d' ' -f1|sort|uniq -c

#count files in each folder under your current location
 find . -type d -print0 | while read -d '' -r dir; do
   	files=("$dir"/*)
    printf "%10d 	files in directory %s\n" "${#	files[@]}" "$dir"
 done
 
#sort folders by size of contents
du -sk * | sort -n
du -skh * | sort -n #human readable.. not sorted as well
 
#add an extension to files without extensions.. This adds .bin
ls | xargs -I % mv % %.bin

#remove an extension.. this removes .txt
find -type f -name '*.txt' | while read f; do mv "$f" "${f%.txt}"; done
find -type f -name '*.phase' | while read f; do mv "$f" "${f%.phase}"; done
find -type f -name '*.loaded' | while read f; do mv "$f" "${f%.loaded}"; done
find -type f -name '*.done' | while read f; do mv "$f" "${f%.dbInsert_*.done}"; done
find -type f -name '*.error*' | while read f; do mv "$f" "${f%.error_*}"; done
find -type f -name '*.tr.csv' | while read f; do mv "$f" "${f%.tr.csv}"; done

#add an extension
find -type f -name '*.ts' | while read f; do mv "$f" "$f.csv"; done

#remove first line and skip the first 24 characters of each line ... output to a file >>
find -type f -name '*.csv' | while read f; do sed 1d "$f"; done | cut -c24- >> file.txt

#remove x part of file name
rename 'ab&c' abc *.csv

# GREP GZipped files without uncompressing everything
zgrep 

sudo tree --dirsfirst -Cs
#count records by linuxtimestamp per day
ls -lt | grep "^-" | awk '{Date_count=$6" "$7; freq[Date_count]++}END {for (date in freq) printf "%s\t%d\n", date, freq[date] }'

#List all users #may not work with domain users#
awk -F':' '{ print $1}' /etc/passwd
#directory tree
tree -d /dir/
ls -R | grep ":$" | sed -e 's/:$//' -e 's/[^-][^\/]*\// /g' -e 's/^/ /'

#hexdumps
hexdump -e '1/1 "%.2x"'
hexdump -c 

##true size of directory
du -h --max-depth=10 /home/user/data
## Look at sizes that measure in the GB:
sudo du -h --max-depth=10 /iris/DATA1/input/ | grep G.*\/iris

#hard drives mounted space
df -h
df -hPT | column -t | sort -n -k3n

#WHAT ports are listening
netstat -punta
firewall-cmd --zone=public --list-ports

##get true directory size in normal ls command
lsds  #there is a bash script in rateam/bin/alias/

#count files by date
ls -lt | grep "^-" | awk '{
if($8 ~ /:/)
   $8=2014

Date_count=$6" "$7", "$8
freq[Date_count]++}
END {for (date in freq) printf "%s\t%d\n", date, freq[date] }'

#count lines of output
wc -la

#memory commands
#clear cache memory
echo 3 | sudo tee /proc/sys/vm/drop_caches

#memory stats:
free -m
cat /proc/meminfo
vmstat -s
top
htop
sudo dmidecode -t 17

#Find a file
sudo updatedb
locate file.name

#sudo as user  #when normal "sudo su user" doesn't work
sudo su - user

#Get external IP
curl icanhazip.com
curl ipecho.net/plain; echo

#CASE Statement
case  $col4  in
	"M001")	forwardNum=$M001	;;
	"M002")	forwardNum=$M002	;;
	*) forwardNum=${col4: -7}	;;             
esac 

### Change mount point
sudo vi /etc/fstab

#VI copy line
#visual select
shift v
#yank
y
#put
p

#Crontab info
	#system wide cron tab with user column
		# m h dom mon dow user      command
		*   *  *   *   *  someuser  echo 'foo'
		/etc/crontab
	#per user crontab 
		/var/spool/cron/crontabs/<username>
		# m h  dom mon dow  command
		*   *   *   *   *   echo 'foo'
	#to modify another users crontab
		crontab -e -u root
	#Hints
	@reboot for something to happen at boot
	# 30 seconds after boot
	@reboot  wait 30 ; awesomeCommand.sh