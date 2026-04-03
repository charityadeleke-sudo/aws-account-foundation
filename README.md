AWS Account Foundation


So for this project, I basically set up my very first AWS account from scratch and honestly it was a whole journey!

First I created the account and got logged in as the root user. I learned that the root user is basically the master key to everything so the first thing I did was lock it down with MFA which is just a fancy way of saying I added a second lock so nobody can get in even if they somehow got my password.

After that I went into Billing and set up a zero spend budget so AWS will email me the second I get charged even a single cent. That gave me peace of mind since I'm just learning and don't want any surprise bills.

Then I went into IAM and created an Admin group with full AdministratorAccess permissions. I created my own IAM user called Charity-admin and added her to that group. The whole point of this is so I never have to log in as root again. I now have a proper admin user for my day to day work which is the right way to do things.
I logged out of root and signed back in as Charity-admin to confirm everything worked and it did!

Honestly I didn't expect to learn this much in Week 1 but now I actually understand why these steps matter, not just how to do them.
