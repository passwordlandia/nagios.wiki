5/23/18 

Todays Agenda: 

*How did the reading go?-Part-1
*Code Troubleshooting-Part-2 Go To 
*How to spin up your servers with expanded variables in bash-Part-3 Go To
*Work on/understand is this a Mail Server? Or DNS Server? or Load Balancer?-Part-4-Go To 


Environmental parity is when all three of the test phases in all devices mirror one another allowing for full operation.

Continuous deployment "fails quickly", you should avoid the 2 day deployment debacle. Have a backup to roll back on, and should roll back automatically if you don't pass your tests. If too many changes happen at once problems occur, so roll out changes in steps. Tests are being running through, and human beings are being used, so for example in your pipeline you have github and gitlive and then below it a dev server, and your coder uploads to github, which interfaces with gitlab and rolls your change from the dev to another test environment or to staging after it passes some tests. At staging is where you get your business people to look at it, business or data entry people or project managers who would impact it, they are there and maybe a sample set of customers and when they check off on everything, (which can be automated), then you roll it into production. The initial code push, that in a workwold it would be on a coders laptop instead and hopefully checked in to github or some type of sharable repository environment, and then to dev, then staging, then production.