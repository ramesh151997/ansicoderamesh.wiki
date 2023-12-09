                                                          **You Came To Right Place**
Here you can find the perfect codes suitable for Linux Scripting. These scripts are prepared in very simple formate
> 1) To Demonstrate ! (not) Logical Operator1. 
       #!/bin/bash
       #Demonstrate ! (not) logical operator
       #! operator negates the result=. ie !true is false and !fasle is true
       echo "0 --> True
       1 --> False"
       read ch #read choice from keyboard.input either 0 or 1
       #print 1 if 0 is choosen
       if [ ! $ch -eq 0 ]
        then
          echo "You entered 0"
       fi
       if [ ! $ch -eq 1 ]
        then
          echo "You entered 1"
       fi
> 2) Creating a user and set password from keyboard
      #!/bin/bash
      #create a user and set the passwd from the keyboard.Read user from commandline
   if [ $# -ne 1 ]
   then 
     echo "You entered invalid number of arguments.. Usage $0 Username"
   else
    grep -w ^$1 /etc/passwd >/dev/null 2>&1
    if (($? != 0 ))
    then
       useradd $1
       echo -n "Provide the password:"
       read  pass
     echo "$pass" | passwd --stdin $1 >/dev/null 2>&1
     else
      echo "cant create user ... It exists ... Existing .."
     fi
   fi
 


