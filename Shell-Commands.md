**find -name "filename"**  #Find a file

**ls directory | wc -l**  #List the number of files in a directory 

**ls directory/*.txt | wc -l**  #List the number of files with extension txt in the directory 

**fuser 8081/tcp** #Shows all processes at the 8081 port.

**fuser -k 8081/tcp**  #Kills all processes at the 8081 port.

**scp file1.txt file2.sh username@ip.of.server.copyto:~/pathtoupload**  #Copy from local to server

**scp username@ip.of.server.copyfrom:"file1.log file2.log" "~/yourpathtocopy"** #Copy server to local:
