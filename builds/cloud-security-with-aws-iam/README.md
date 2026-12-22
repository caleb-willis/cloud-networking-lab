<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Cloud Security with AWS IAM

**Project Link:** [View Project](https://nextwork.ai/projects/51a5fd24-7458-58a6-8653-9b90119a0e4a)

**Author:** Caleb Willis

---

## Introducing Today's Project!

### Project overview

In this project, I will demonstrate how to use AWS IAM to control permission settings in my AWS account. I'm doing this project to learn about cloud security from the basics. Security is a big part of every company and I'm glad I'm learning some of the basics today.

### Tools and concepts

Services I used were AWS EC2 and IAM. Key concepts I learnt include IAM user, user groups, account alias, IAM policies, the policy simulator and how JSON policies work. How to launch an instance, how to tag an instance, and how to login as another user.

### Project reflection

This project took me approximately 1.5 hours including demo time. The most challenging part was understanding the IAM policy due to it being written in JSON and containing multiple statements. It was most rewarding to see permission denied when the dev user tried to change something which meant that the policy access management was working.

### ❤️ Thanks for doing this project!

I chose to do this project today because I want to be as skilled as possible in AWS so I can complete my goal to become a cloud engineer. Something that would make learning with NextWork even better is having an ai bot to bounce questions off of during solo walk throughs.

## Tags

### What I did in this step

In this step, I will launch two EC2 instances because I need to boost NextWork's computing power. They are expecting more users and traffic into their site over the summer.

### Understanding tags

Tags are organizational tools that allow you to label your resources. They help with grouping resources, cost allocation and applying policies for all resources with the same tag.

### My tag configuration

The tag I used on my EC2 instances has the key Env. The values are production and development.

![Tags](https://nextwork.ai/caleb-willis/uploads/51a5fd24-7458-58a6-8653-9b90119a0e4a_2e0e5a5d)

## IAM Policies

### What I did in this step

In this step, I will use IAM policies to control access levels of the new NextWork intern, because they should have access to the development environment but not the production environment because it gives them more room to play around with code.

### Understanding IAM policies

IAM Policies are like rule books who determine who has permission to do what in my AWS account. Today I am using policies to determine who has access to the developer environment or the production environment.

### The policy I set up

For this project, I’ve set up a policy using JSON.

### Policy effect

I’ve created a policy that allows the policy holder to have permission to do anything they want to any instance tagged with development, while also being able to see information for any instance, but they're denied access to delete any tags or create new ones.

### Understanding Effect, Action, and Resource

The Effect, Action, and Resource attributes of a JSON policy means whether or not the policy is allowing or denying action(Effect); what the policy holder can or can't do; And the specific AWS resources that the policy relates to(Resources)

## My JSON Policy

![My JSON Policy](https://nextwork.ai/caleb-willis/uploads/51a5fd24-7458-58a6-8653-9b90119a0e4a_1c864649)

## Account Alias

### What I did in this step

In this step, I will set up my account alias which is basically a nickname for the AWS account login because an account alias makes it a lot easier to login.

### Understanding account aliases

An account alias is a nickname for my AWS account instead of using my long AWS account ID, which makes logging in easier as well.

### Setting up my account alias

Creating an account alias took me about 10-20 secs because it's a simple entry in the IAM dashboard. Now, my new AWS console sign-in URL uses the Alias instead of my AWS ID.

![](https://nextwork.ai/caleb-willis/uploads/img_1797966780841_624d7d9e.png)

## IAM Users and User Groups

### What I did in this step

In this step, I will set up two resources, IAM users and IAM user groups because IAM users are basically logins for people that want access and IAM user groups are like folders to manage users that have the same level of access.

### Understanding user groups

IAM user groups are like folders that collect IAM users so that you can apply permissions settings group wide.

### Attaching policies to user groups

I attached the policy I created to this user group, which means any user created inside this group will automatically get the permissions attached to our NextWork dev IAM policy.

### Understanding IAM users

IAM users are people that have access and can login to your AWS account.

## Logging in as an IAM User

### Sharing sign-in details

The first way is to email the sign in instructions to the user. The second way is to download the CSV file with the sign in details inside.

### Observations from the IAM user dashboard

Once I logged in as my IAM user, I noticed that my user is already denied access to panels on the main AWS console dashboard. This was because my policy only covers EC2. The intern can see the production instance but can't change it, because changes are only allowed on instances tagged Env = development.

![Logging in as an IAM User](https://nextwork.ai/caleb-willis/uploads/51a5fd24-7458-58a6-8653-9b90119a0e4a_6f2ab446)

## Testing IAM Policies

### What I did in this step

In this step, I will login to my own AWS account as the intern and test access to the production and development instances because we want to make sure the intern doesn't have access to anything that can affect the production environment.

### Testing policy actions

I tested my JSON IAM policy by attempting to stop both the development and production instances.

### Stopping the production instance

When I tried to stop the production instance I was met with an error because my production instance is tagged with the "production" label which is outside of my permission policy. This was because interns are only allowed to do things to the "development" instance. This screenshot is from when I rebuilt the project on my own.

![](https://nextwork.ai/caleb-willis/uploads/img_1797966758461_b0c66448.png)

### Stopping the development instance

Next, when I tried to stop the development instance I was successful, this was because my permission policy allows the interns/users to stop instances on the dev side. I was unsuccessful on the production side due to my IAM policy.

![Testing IAM Policies](https://nextwork.ai/caleb-willis/uploads/51a5fd24-7458-58a6-8653-9b90119a0e4a_1811801c)

## IAM Policy Simulator

To extend my project, I'm going to test my permission policies in a safer and more controlled way with the IAM policy simulator tool. I'm doing this because having to stop instances and login into AWS accounts as another user is disruptive and this is a more efficient way.

### Understanding the IAM Policy Simulator

The IAM Policy Simulator is a tool that lets you simulate actions and test permission settings by defining a specific user or role and the action you want to test for. It's useful for saving time when testing permission settings, no more stopping resources or logging into another users account.

### How I used the simulator

I set up a simulation for whether my dev user group has permission to stop instances or delete tags. At first, both were denied. Once I set the simulation to use the tag Env = development, stopping instances was allowed. Deleting tags stayed denied, because my policy blocks it.

![IAM Policy Simulator](https://nextwork.ai/caleb-willis/uploads/51a5fd24-7458-58a6-8653-9b90119a0e4a_069d8a621)
