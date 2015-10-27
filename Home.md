# Installing sublime Text 3 and configuring sublime text to open Html file in chrome on build  


1) Install sublime Text 3 on your windows desktop  and open your text editor file using sublime.  


2) click Tools-->Build System-->New Build System. Then a default file called untitled.sublime-build opens with below contents.  


		{
		   "shell_cmd": "make"
		}

3) Then go to your chrome-->properties and copy the path of your chrome.  


	       "C:\Program Files (x86)\Google\Chrome\Application\chrome.exe"  

      
4) Replace "shell_cmd" to "cmd" and paste the above path in the untitled.sublime-build file like below. (Note: Dont forget to put one more back slash after each slash)   


	      {
		   "cmd": ["C:\\Program Files (x86)\\Google\\Chrome\\Application\\chrome.exe", "$file"]
	      }
      
5) Now save the file as chrome.sublime-build under the directory (Note: Please make sure that the directory under which you are saving the build file should be the below directory)   

    
	       "C:\Users\YourUserName\AppData\Roaming\Sublime Text 3\Packages\User"   

    
6) As you saved your file you should be able to see the chrome in your build system.  


7) Now you can run the file using CTRL+B or by going to tools--> Build System-->chrome.  

