# Windows-basic-commands-batchscript
Ex08-Windows-basic-commands-batchscript

# AIM:
To execute Windows basic commands and batch scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Windows environment installed on the system or installed inside a virtual environment like virtual box/vmware 

### Step 2:

Write the Windows commands / batch file . Save each script in a file with a .bat extension. Ensure you have the necessary permissions to perform the operations. Adapt paths as needed based on your system configuration.
### Step 3:

Execute the necessary commands/batch file for the desired output. 




# WINDOWS COMMANDS:
## Exercise 1: Basic Directory and File Operations
Create a directory named "my-folder"

## COMMAND AND OUTPUT

<img width="780" height="136" alt="646925035-cfe5440a-8d7d-438a-bc9b-f7589d6bd17d" src="https://github.com/user-attachments/assets/6a2f3cfe-ae20-4da4-bbc7-7a9d0d4ca2fb" />

Remove the directory "my-folder"

## COMMAND AND OUTPUT



<img width="962" height="367" alt="646925124-fafead9b-cc6d-4a45-a6b0-682e62923f5d" src="https://github.com/user-attachments/assets/ad0f6b10-ec2b-44ac-9b67-6bffe3471b4b" />

Create the file Rose.txt

## COMMAND AND OUTPUT



<img width="890" height="120" alt="646925178-fa57b227-742c-40aa-8f94-15308d892589" src="https://github.com/user-attachments/assets/cf7b044a-8d7a-4b52-ad9f-16fb52d42954" />

Create the file hello.txt using echo and redirection

## COMMAND AND OUTPUT


<img width="917" height="146" alt="646925257-f0281234-4542-418f-9c19-9bc7678fb8cf" src="https://github.com/user-attachments/assets/c2c98de2-848a-4a00-8f7b-b055b93fe975" />

Copy the file hello.txt into the file hello1.txt

## COMMAND AND OUTPUT

Remove the file hello1.txt

<img width="891" height="236" alt="646925302-3550b302-99ac-4a13-9d77-59646acee262" src="https://github.com/user-attachments/assets/2bb12675-b770-4514-85ea-02b21b3a6bd3" />



## COMMAND AND OUTPUT

List out the file hello1.txt in the current directory


<img width="579" height="181" alt="646925333-0a915878-9679-470b-b6d2-e9e37b363787" src="https://github.com/user-attachments/assets/33b3cca4-4bc1-4fc5-9f54-5d27af7d82f0" />



## COMMAND AND OUTPUT

List out all the associated file extensions 

<img width="856" height="912" alt="646925356-152a0676-7f27-4e58-9657-591ce601d365" src="https://github.com/user-attachments/assets/ed61cbb0-e9aa-42e3-b78e-82f066cc4c5a" />



## COMMAND AND OUTPUT


Compare the file hello.txt and rose.txt

## COMMAND AND OUTPUT

<img width="726" height="222" alt="646925389-74d123ba-3dce-4d2a-a01c-c63ef0ffd8d0" src="https://github.com/user-attachments/assets/073063cf-4068-48c3-a6ff-e800f2572a1f" />



## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".
```
@echo off
set name=John
echo Hello, %name%!
pause
```
## OUTPUT

<img width="623" height="95" alt="646925426-b3b1625c-0894-47ce-bfe9-f2c0cc6466fd" src="https://github.com/user-attachments/assets/864e24c4-4efa-440c-95be-f2b0bb55928d" />



Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.
```
@echo off
:main
set /p number=Enter a number: 
rem Calculate remainder when divided by 2
set /a remainder=%number% %% 2
if %remainder%==1 (
    echo %number% is an odd number.
) else (
    echo %number% is not an odd number.
)
:choice
set /p continue=Do you want to check another number? (Y/N): 
if /i "%continue%"=="Y" goto main
if /i "%continue%"=="N" goto end
echo Invalid choice, please enter Y or N.
goto choice
:end
echo Thank you for using the odd number checker!
pause
```


## OUTPUT

<img width="861" height="241" alt="646925504-7420e67d-511a-46cb-96d7-e7523b539cee" src="https://github.com/user-attachments/assets/6b350643-097b-4b40-b5eb-c4329ac19222" />


Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.
```
@echo off
for %%i in (1 2 3 4 5) do (
    echo Number: %%i
)
pause
```


## OUTPUT

<img width="748" height="184" alt="646925602-c9aa7831-73a6-46be-9c13-f72cdae0c460" src="https://github.com/user-attachments/assets/f358a491-32a3-4838-babd-f570ac2f2d27" />



Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):
```
@echo off
if exist sample.txt (
    echo sample.txt exists.
) else (
    echo sample.txt does not exist.
)
pause
```




## OUTPUT
<img width="905" height="228" alt="646925655-1aa26121-3258-40c7-817a-e704a3945191" src="https://github.com/user-attachments/assets/3cff865e-ca2b-47e8-b301-7f7c48b77938" />


Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.

```
@echo off
:menu
echo 1. Say Hello
echo 2. Create a File
echo 3. Exit
set /p choice=Choose an option: 
if "%choice%"=="1" goto hello
if "%choice%"=="2" goto createfile
if "%choice%"=="3" goto end

:hello
echo Hello, World!
goto menu

:createfile
echo Creating a file...
echo This is a new file > newfile.txt
goto menu
:end
echo Goodbye!
pause
```


## OUTPUT
<img width="707" height="423" alt="646925836-f17482d2-976a-48af-975a-994ef3919e48" src="https://github.com/user-attachments/assets/4b0b87a6-ac90-4460-869e-d605c57ea49c" />



# RESULT:
The commands/batch files are executed successfully.

