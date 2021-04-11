```shell
    4  ifconfig
    5  man ifconfig
    6  clear
    7  ifconfig -s
    8  ifconfig
    9  ifconfig eth0
   10  ifconfig eth0 down
   11  sudo ifconfig eth0 down
   12  ifconfig
   13  ifconfig -a
   14  ifconfig eth0 up
   15  sudo ifconfig eth0 up
   16  ifconfig
   17  ifconfig eth0
   18  ifconfig eth0 10.0.3.16 netmask 255.255.0.0 broadcast 10.0.3.250
   19  sudo ifconfig eth0 10.0.3.16 netmask 255.255.0.0 broadcast 10.0.3.250
   20  ifconfig eth0
   21  ifconfig eth0 down
   22  sudo ifconfig eth0 down
   23  sudo ifconfig eth0 up
   24  ifconfig eth0
   25  ifconfig
   26  sudo ifconfig eth0 down
   27  sudo ifconfig eth0 up
   28  ifconfig
   29  ip
   30  man ip
   31  ip addr
   32  ip addr show
   33  ip link show
   34  ip addr show eth0
   35  ip addr show eth0 | grep inet -w
   36  ip addr show eth0 | grep inet -w | awk -F" " {' print $2 '}
   37  ip addr show eth0 | grep inet -w | awk -F" " {' print $2 '} | awk -F"/" {' print $1 '}
   38  ip addr show eth0 | grep "link/ether" -w | awk -F" " {' print $2 '}
   39  ip link set eth0 down
   40  sudo ip link set eth0 down
   41  ip addr show
   42  sudo ip link set eth0 up
   43  ip addr show
   44  ip -4 addr show
   45  ip -6 addr show
   46  ip addr del 10.0.3.4/24 dev eth0
   47  sudo ip addr del 10.0.3.4/24 dev eth0
   48  ip addr show
   49  sudo ip addr add 10.0.3.11/24 dev eth0
   50  ip addr show
   51  sudo ip link set eth0 down
   52  sudo ip link set eth0 up
   53  ip addr show
   54  ip addr show eth0
   55  man apr
   56  man arp
   57  arp -a
   58  arp -e
   59  ping 10.0.3.5
   60  arp -e
   61  arp -d 10.0.3.5
   62  sudo arp -d 10.0.3.5
   63  arp -e
   64  ip neigh
   65  ip -s neigh flush all
   66  sudo ip -s neigh flush all
   67  ip neigh
   68  arp -e
   69  ip addr show eth0
   70  tcpdump
   71  ping 10.0.3.6
   72  arp -e
   73  ping 10.0.3.5
   74  arp -e
   75  ip addr show eth0
   76  ping 10.0.3.6
   77  arp -e
   78  ping 10.0.3.5
   79  arp -e
   80  ping www.google.com
   81  arp -e
   82  man ping
   83  ping -c 5 10.0.3.5
   84  ping -f 10.0.3.6
   85  sudo ping -f 10.0.3.6
   86  ping -s 1000 10.0.3.6
   87  ping -c 10 -s 800 10.0.3.6
   88  ip addr show eth0
   89  ping 10.0.3.255
   90  ping -b 10.0.3.255
   91  ip -s neigh flush all
   92  sudo ip -s neigh flush all
   93  ip addr show eth0
   94  arp -e
   95  for i in {1//10}; do
   96  for i in {1..10}; do\nping -c 1 10.0.3.$i\n\ndone
   97  arp -e
   98  arp -d 10.0.3.9
   99  sudo arp -d 10.0.3.9
  100  arp -e
  101  cd ~/Documents
  102  ls
  103  ls -l
  104  chmod +x findhosts.sh
  105  ls -l
  106  ip addr show eth0
  107  ip -4 addr show eth0~
  108  ip -4 addr show eth0
  109  ip -4 addr show eth0 | grep inet | awk -F" " {' print $2 '}
  110  network_id=$(ip -4 addr show eth0 | grep inet | awk -F" " {' print $2 '} | awk -F"." {' print $1.$2.$3 '})
  111  echo $network_id
  112  ip -4 addr show eth0 | grep inet | awk -F" " {' print $2 '} | awk -F"." {' print $1"."$2"."$3 '}
  113  sh findhosts.sh
  114  sudo dpkg-reconfigure dash
  115  sh findhosts.sh
  116  cd ~/Documents
  117  sh findhosts.sh
  118  bash findhosts.sh
  119  arp -e
  120  cd ~/Documents
  121  ls
  122  bash findhosts.sh
  123  arp -e
  124  bash findhosts.sh
  125  arp -e
  126  arp -e -v
  127  arp -e | grep -v incomplete
  128  date
  129  man date
  130  date +%F
  131  bash findhosts.sh
  132  ^[[200~grep -v address ~/Documents/arp_cache_$(date +%F)~
  133  grep -v address ~/Documents/arp_cache_$(date +%F)
  134  grep -v address ~/Documents/arp_cache_$(date +%F) | awk -F" " {' print $1" " $3 '}
  135  mv findhosts.sh /usr/local/bin
  136  sudo mv findhosts.sh /usr/local/bin
  137  bash findhosts.sh
  138  sudo bash findhosts.sh
  139  bash findhosts.sh
  140  rm /usr/local/bin/findhosts.sh
  141  sudo rm /usr/local/bin/findhosts.sh
  142  bash findhosts.sh
  143  macchanger
  144  macchanger -s
  145  man macchanger
  146  macchanger -s
  147  macchanger --show
  148  macchanger s
  149  macchanger show
  150  macchanger -s eth0
  151  ip addr show eth0
  152  macchanger -l
  153  macchanger -l | less
  154  macchanger -l=apple
  155  macchanger --list=apple
  156  macchanger --list=Apple
  157  macchanger -r eth0
  158  sydi macchanger -r eth0
  159  sudo macchanger -r eth0
  160  ip addr show eth0
  161  macchanger -p eth0
  162  sudo macchanger -p eth0
  163  macchanger -s eth0
  164  macchanger --list=Apple
  165  sudo macchanger -m fc:25:3f:ff:ff:ff eth0
  166  macchanger -s eth0
  167  ip addr show eth0
  168  ping www.google.com
  169  sudo macchanger -p eth0
  170  ping 10.0.3.5
  171  ping www.google.com
  172  macchanger -s eth0
  173  man macchanger
  174  route
  175  ip addr show eth0
  176  traceroute 10.0.3.5
  177  traceroute www.google.com
  178  route del default
  179  sudo route del default
  180  route
  181  traceroute 10.0.3.5
  182  traceroute www.google.com
  183  ip route add default via 10.0.3.1
  184  sudo ip route add default via 10.0.3.1
  185  route
  186  route del default
  187  sudo route del default
  188  route
  189  route del default
  190  sudo route del default
  191  route
  192  traceroute www.google.com
  193  ip route add default via 10.0.3.1
  194  sudo ip route add default via 10.0.3.1
  195  route
  196  ip addr show eth0
  197  route
  198  ip addr del 10.0.3.4/24 dev eth0
  199  sudo ip addr del 10.0.3.4/24 dev eth0
  200  ip addr sho
  201  ip addr show eth0
  202  route
  203  sudo ip addr add 10.0.3.66/24 dev eth0
  204  ip addr show eth0
  205  route
  206  ip route add default via 10.0.3.1
  207  route
  208  sudo ip route add default via 10.0.3.1
  209  route
  210  ping www.google.com
  211  ping 10.0.3.5
  212  arp -e
  213  ip addr del 10.0.3.66/24 dev eth0
  214  sudo ip addr del 10.0.3.66/24 dev eth0
  215  sudo ip addr add 10.0.3.77/24 dev eth0
  216  route
  217  ip route add default via 10.0.3.1
  218  sudo ip route add default via 10.0.3.1
  219  route
  220  ip addr show eth0
  221  ip
  222  sudo ip addr del 10.0.3.4/24 dev eth0
  223  sudo ip addr add 10.0.3.7/24 dev eth0
  224  sudo ip route add default via 10.0.3.1
  225  route
  226  ip addr show eth0
  227  sudo tcpdump
  228  history
  229  ip addr show eth0
  230  ip addr del 10.0.3.7/24 dev eth0
  231  sudo ip addr del 10.0.3.7/24 dev eth0
  232  sudo ip addr add 10.0.3.4/24 dev eth0
  233  ip addr show eth0
  234  route
  235  sudo ip route add default via 10.0.3.1
  236  bash move.sh
  237  bash move.sh eth0
  238  ip addr show eth0
  239  bash move.sh eth0
  240  ip addr show eth0
  241  route
  242  arp -e
  243  ls /usr/local/bin
  244  sudo ls /usr/local/bin
  245  cat /etc/services
  246  clear
  247  cat /etc/services
  248  lsof | less
  249  sudo less lsof
  250  sudo lsof | less
  251  lsof -i
  252  sudo lsof -i
  253  ip addr show eth0
  254  sudo lsof -i
  255  sudo lsof -i -P
  256  service --status-all
  257  ls /etc/init.d
  258  cat /etc/init.d/ssh | less
  259  service --status-all
  260  apt-cache search ftp server
  261  apt-get install vsftpd
  262  sudo apt-get install vsftpd
  263  ls /etc/init.d
  264  service --status-all
  265  lsof -i
  266  sudo lsof -i
  267  systemctl start vsftpd
  268  lsof -i
  269  sudo lsof -i
  270  service --status-all
  271  vi /etc/vsftpd.conf
  272  sudo vi /etc/vsftpd.conf
  273  cd /var
  274  ls
  275  mkdir ftp
  276  sudo mkdir ftp
  277  ls
  278  cd ftp/
  279  sudo vi hello
  280  sudo vi song
  281  sudo vi numbers
  282  systemctl restart vsftpd
  283  sudo vi /etc/vsftpd.conf
  284  sudo systemctl stop vsftpd
  285  service --status-all
  286  sudo lsof -i
  287  service --status-all | grep ssh
  288  sudo lsof -i
  289  systemctl start ssh
  290  sudo lsof -i
  291  sudo lsof -i -O
  292  sudo lsof -i -P
  293  ip addr show eth0
  294  sudo vi /etc/ssh/sshd_config
  295  sudo systemctl restart ssh
  296  ls
  297  cd ~/Desktop
  298  touch file1
  299  ps -e
  300  ps -a
  301  ps -ax
  302  ps -e
  303  service --status-all | grep http
  304  service --status-all
  305  lsof -i
  306  sudo lsof -i
  307  sudo lsof -i -P
  308  sudo lsof -i -P -n
  309  ip addr show eth0
  310  service --status-all
  311  sudo systemctl start apache2
  312  lsof -i
  313  sudo lsof -i
  314  service --status-all
  315  ls /var/www/html
  316  cp /var/www/html/index.html /var/www/html/index.html.backup
  317  sudo cp /var/www/html/index.html /var/www/html/index.html.backup
  318  cd /var/www/html/
  319  vi index.html
  320  rm index.html
  321  sudo rm index.html
  322  vi index.html
  323  sudo vi index.html
  324  sudo vi song.html
  325  ls
  326  sudo systemctl stop apache2
  327  clear
  328  tcpdump
  329  sudo tcpdump
  330  ip addr show eth0
  331  ip addr del 10.0.3.4/24 dev eth0
  332  sudo ip addr del 10.0.3.4/24 dev eth0
  333  sudo ip addr add 10.0.3.3/24 dev eth0
  334  route
  335  sudo route add default 10.0.3.1
  336  sudo ip route add default via 10.0.3.1
  337  ip route show
  338  ip addr show eth0
  339  sudo tcpdump
  340  sudo systemctl stop ssh
  341  sudo lsof -i
  342  sudo tcpdump udp
  343  ss
  344  ip route show
  345  route
  346  man ss
  347  sudo systemctl start vsftpd
  348  sudo systemctl start ssh
  349  sudo systemctl start apache2
  350  sudo lsof -i
  351  ss
  352  ss -t
  353  ip addr show eth0
  354  ss -t
  355  ss -ta
  356  ss -tan
  357  ss -u
  358  ss -ua
  359  ss -s
  360  man watch
  361  watch -n 5 ss -tan
363  zenity
  364  man zenity
  365  cd ~/Documents
  366  vi file1
  367  ls
  368  vi file2
  369  ls
  370  cat file1
  371  sort file1
  372  sort file2
  373  diff file1 file2
  374  diff -q file1 file2
  375  sort file1 > s1
  376  sort file2 > s2
  377  diff -q s1 s2
  378  touch portmonitor.sh
  379  ls
  380  ls -l
  381  chmod +x portmonitor.sh
  382  ls -l
  383  ./portmonitor.sh
  384  bash portmonitor.sh
  385  man test
  386  zenity --warning --text "Alert! Change in port status"
  387  bash portmonitor.sh
  388  lsof -i
  389  sudo lsof -i
  390  bash portmonitor.sh
  391  bash portmonitor.sh\
  392  bash portmonitor.sh
  393  ss -s
  394  ss -tan
```