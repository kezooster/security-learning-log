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


