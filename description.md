bash file.sh
sh means born shell
.sh is optional , .not mandatory 
.sh only  identification which is only for understanding people

sh 1.sh or bash 1.sh or ./1.sh
***********************
bash file.sh
bash - default shell
file.sh - it contains group of commands
***********************
every shell file general way execure , but in this file have execute permission.
./file.sh

ls -l file.sh
chmod +x file.sh
./file.sh
************************
/opt/scripts/file.sh
or
go to that dir and execute shell file
./file.sh

*************************
generate report:
vi file.sh
uname -r > /tmp/report.out
uname -m >> /tmp/report.out
uname $SHELL >> /tmp/report.out

*****************************
echo - which displays the given string on screen.
echo hello
echo devops
*********************************
vi file.sh
echo kernal information: `uname -r`
echo machine arch      : `uname -m`
*********************************
'' -> single quote
`` -> these are used to substitute the commands 
`` -> back quote
"" -> double quote

\ - > back slash
\t -> tab default
\n -> new line
\' -> print single quotes
\" -> print double quote
\\ -> print back slash 
*****************************

echo 'devops'
echo "devops"
echo devops
echo 'devops\tTechnology'
echo 'devops\nTechnology'
echo -e 'devops\nTechnology'   e means enable
echo -e devops\tTech




