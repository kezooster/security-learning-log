# Day 1

On the first day of the free TryHackMe Christmas course, we learned how to use Local Users and Groups and Event Viewer.

## Local Users and Groups

Windows has 2 types of accounts:

- Standard User, which has limited permissions.
- Administrator, which has full control over the system.

Groups clarify which permissions an account has. Standard users belong to the Users group, while administrators belong to the Administrators group. Windows also has built-in accounts: Administrator and Guest.

Note: We can see all users and their groups by opening `lusrmgr.msc`.

## Event Viewer

It is a Windows tool that contains event logs with Event IDs. Important IDs:

- 4720: A user account was created.
- 4624: Successful login.

# Day 2

On day two, we learned how to create a strong password and how password managers and MFA work.

## How to create a strong password?

To create a strong password, we have to follow a few rules:

- Length: the password has to be at least 16 characters long.
- Complexity: the password has to contain a mix of characters.
- Uniqueness: the password shouldn't be used more than once.

## Password Manager

A password manager generates a unique password for every account and saves them all. All you need to remember is the master password.

## MFA

Even a strong password can be stolen. For example, a hacker can create a phishing website that looks exactly like the real one, and a user can fall into this trap. MFA ensures that even if your password is stolen, the hacker won't be able to get into your account. MFA consists of:

- something you know
- something you have
- something you are

# Day 3

On the third day I learned what phishing is and how to recognize it.

## What is phishing?

Phishing is a social engineering cyberattack. It looks like a normal email, but it tries to steal sensitive information such as logins, passwords and other credentials.

## Why phishing works

A convincing email pulls on predictable psychological levers:

- Authority: the email claims to come from the reader's own employer.
- A tempting offer: an unexpected gift lowers our guard.
- Urgency: a time limit pushes us to act fast.

## The phishing model

1. Pick a target
2. Build the bait (create a convincing story)
3. Send it
4. The hook (the link)
5. The payoff (logins, credentials, passwords)

## Red flags in emails

- **Display name** - don't trust display names, because anyone can set them to anything. Look at the real email address behind the name, and if it looks suspicious, treat it as a red flag.
- **Lookalike domains** - attackers register domains that look like the real one (example.com and examplee.com).
- **Masked links** - a suspicious link can hide under a button. To see where it really goes, hover over it.
- **Urgency** - a time limit creates pressure and pushes us into a bad decision.
- **Generic greetings** - "Dear Customer" instead of your name means the email went to thousands of people.




