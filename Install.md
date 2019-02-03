Thank you for choosing ZeroAQI to install:

1.Make sure you are running raspidian os

2.Install dependencies (section in wiki)

3.Run in your home directory `git clone https://github.com/RoFree/ZeroAQI.git`

4.If you want the code to run automatically you need to:

      a.run `sudo nano /etc/rc.local`

      b.navigate to the bottom and above the `exit 0` add `sudo pigpiod`

      c.below just below `sudo pigpiod` add `python /home/pi/ZeroAQI/index.py &`

5.Reboot

6.Navigate to /home/pi/ZeroAQI/index.py and scroll down to the telegram api key

7.Create a telegram bot

8.Get an api key

9.Put that in step 6

10.Reboot

11.Navigate to http://yourip:5000

12.The default username and password are Username and Password (please change this)

13.Verify the air quality meter works.

14.Navigate to your telegram bot and run the command /aqi

15.Verify that the sensor works