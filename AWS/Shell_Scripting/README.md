
=================================================================================================================================================================
Shebang

#!/bin/bash
=================================================================================================================================================================



name="raju" , CITY="Hyderabad"

Retrieve a variable's value => echo $name ,  echo $CITY

echo "$name lives in $city" => raju lives in hyd
echo $name "lives in" $city => raju lives in hyd

=> override a variable => city="Hyderabad"

NOTE : You created city, but let's check CITY.




age=28 =>  echo $age = 28.
echo $((age+age1)) => 30

echo $((age * age1))
echo $((age % age1))

=> echo $((age++))


Assign a value to variable

total=$((age+age1)) => echo $total








Next topic: Exit Status


Exit status tells us whether a Linux command or script executed successfully or failed.

There are three important concepts:
- 0 = Success
- Non-zero (usually 1–255) = Failure or another status
- $? = Stores the exit status of the last executed command


to get o/p =? echo $?




$? => is a special shell parameter that stores the exit status of the most recently executed command.


=================================================================================================================================================================
Conditions — if / else

For example:
- If age is 18 or above → print Eligible.
- Otherwise → print Not eligible.

age=30

command => if (( age >= 18 )); then echo "Eligible"; fi
o/p => Eligible

age=15
if (( age >= 18 )); then echo "Eligible"; else echo "Not eligible"; fi
o/p => not eligible


if (( age >= 18 )); then echo "Adult"; elif (( age >= 13 )); then echo "Teenager"; else echo "Child"; fi
Teenager


if — starts the condition.
(( age >= 18 )) — checks whether age is at least 18.
then — runs the following command if true.
echo — prints the message.
fi — ends the if block.



=================================================================================================================================================================

Accept dynamic input


command : read -p "Enter your age: " age
Enter your age: 18 => echo $age -> prints 18


=================================================================================================================================================================


Operator	Meaning	                Example
-eq	        Equal    	         5 -eq 5
-ne	       Not equal	         5 -ne 3
-gt	     Greater than  	         10 -gt 5
-ge	    Greater than or equal   	10 -ge 10
-lt	      Less than	                3 -lt 5
-le	   Less than or equal      	5 -le 5


=================================================================================================================================================================
string comparison

Operator	Meaning
=	    Strings are equal
!=	    Strings are different
-z	    String is empty
-n	    String is not empty


env="dev"
if [ "$env" = "dev" ]; then echo "Deploy to Dev"; else echo "Live"; fi
if [ "$env" = "dev" ]; then echo "Deploy to Dev"; elif [ "$env" = "uat" ]; then echo "uat"; else echo "Live"; fi




String test: -z
-z checks whether a string has zero length (is empty).

Step 1 — Run this condition:
if [ -z "$env" ]; then echo "Environment is empty"; else echo "Environment is set"; fi


Expected output:
Environment is set


Because env currently contains dev



command

String test: -n
-n checks whether a string is not empty.

Run:
if [ -n "$env" ]; then echo "Environment has a value"; else echo "Environment is empty"; fi


Expected output:
Environment has a value


Remember:
- -z → empty string
- -n → non-empty string





command

To check a directory by its actual name, use the path directly.

Run this corrected command:
if [ -d "$HOME/raju" ]; then echo "Directory exists"; else echo "Directory not found"; fi

=> $HOME/raju → directory named raju inside your home directory.





Operator	Meaning
-f	Checks whether a regular file exists
-d	Checks whether a directory exists
-e	Checks whether a file or directory exists


command

Check whether the file exists
if [ -f "$HOME/test.txt" ]; then echo "File exists"; else echo "File not found"; fi




command

i have 2 folders
folder1 and folder2

folder1 has file1 , folder2 has file2

iam in folder2 -> i want to check file1 exists or not

if [ -f "../folder1/file1" ]; then echo "file1 exists"; else echo "file1 not found"; fi

. means current directory (folder2).
.. means parent directory (shell-practice).
../folder1/file1 means go one level up, enter folder1, and check file1.




command
-e — check whether a path exists.

if [ -e "../folder1/file1" ]; then echo "Path exists"; else echo "Path not found"; fi


=================================================================================================================================================================



What is a function?
A function is a reusable block of commands. Instead of writing the same commands repeatedly, define them once and call them whenever needed.


greet() { echo "Welcome to DevOps"; }

Call your function => greet


-----------------------------------------------------------------------------------------------------------
Function arguments
A function can accept values when you call it. These values are called arguments.

greet() {
    echo "Hello $1"
}

Call => greet raju => o/p => Hello raju

greet_user() {
    echo "Hello $1, welcome to $2"
}


gre(){ echo "hello $1 $2"; }
 call => gre => hello raju kunta

----------------------------------------------------------------------------------------------------------


Count the number of arguments
$# tells us how many arguments were passed to a function.

show_count() {
    echo "Total arguments: $#"
}

call => show_count Raju DevOps AWS => o/p => Total arguments: 3

-----------------------------------------------------------------------------------------------------------------


Next: Combine $0, $1, $2, and $#
Let's create one practical script that accepts deployment details.

Step 1: Create a script
vi deploy.sh


Step 2: Add this code
#!/bin/bash

echo "Script name: $0"
echo "Application: $1"
echo "Environment: $2"
echo "Total arguments: $#"


Step 3: Execute it
bash deploy.sh ExpenseApp Production


Expected output:
Script name: deploy.sh
Application: ExpenseApp
Environment: Production
Total arguments: 2


Understand the mapping:
Variable	Meaning	Value
$0	Script name	deploy.sh
$1	First argument	ExpenseApp
$2	Second argument	Production
$#	Number of arguments	2

----------------------------------------------------------------------------------------------------------------------------------------

Let's create a shell script named file1.sh.
Step 1: Create the file
Run:
vi file1.sh


Step 2: Add this content
#!/bin/bash

echo "Hello Raju!"
echo "Welcome to Shell Scripting"


Save and exit:
- Press Esc
- Type :wq
- Press Enter
Step 3: Execute the script
bash file1.sh


Expected output:
Hello Raju!
Welcome to Shell Scripting

----------------------------------------------------------------------------------------------------------------------------------------

[ec2-user@ip-172-31-42-122 ~]$ read name => need to enter some text
pinky
[ec2-user@ip-172-31-42-122 ~]$ echo $name
pinky

----------------------------------------------------------------------------------------------------------------------------------------

Next: Read multiple inputs using read
We can accept multiple values in a single read command.

1)vi file1.sh

#!/bin/bash

echo "Enter your name and technology:"
read name technology

echo "Your name: $name"
echo "Technology: $technology"


bash file1.sh
=================================================================================================================================================================

Next concept: Return values from functions

In Bash, a function can return an exit status using return.

Step 1: Add this to file1.sh
vim file1.sh

#!/bin/bash

method() {
    echo "This is first method"
    return 0
}

method => calling

echo "Exit status: $?"

=================================================================================================================================================================
calling 2 methods in single file


#!/bin/bash

method1() {
    echo "This is first method"
    return 0
}

method2() {
    echo "This is second method"
    return 0
}

# Calling both methods
method1
method2

echo "Exit status: $?"
---

Execute
bash file.sh

o/p -> This is first method
This is second method
Exit status: 0

=================================================================================================================================================================
why this lines ???
Configure SystemD Service
vim /etc/systemd/system/catalogue.service


from frontend to backend -> the request is forwarded by this file vim /etc/nginx/default.d/roboshop.conf -> Reverse Proxy
from backend to database -> the request is forwarded by this file vim /etc/systemd/system/catalogue.service

iam not understanding what is demon , systemctl
