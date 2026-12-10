# Room 2: Defensive Security

## Goal
Look at the "Hack the Fake Bank" scenario from [Room 1](01-offensive-security.md) from the defender's side.

## Key idea
To defend a system, think like an attacker: know their methods and where to look for weak points. Then use your tools and skills to cut off access and secure the system again.

## Workflow
1. **Monitor:** check the security dashboard for alerts, such as unusual request rates or suspicious IP addresses.

![Security dashboard with alerts](screenshots/02-dashboard.png)

2. **Investigate:** review the alert and the pages the IP visited (login, backup, admin). Decide whether it is a real attack or a **false positive**.
3. **Contain:** block the attacker's IP.

![Blocking the attacker's IP](screenshots/02-block-ip.png)

4. **Harden:** apply rate limiting on important pages and enable stricter security protocols, such as **MFA (Multi-Factor Authentication)**, which asks for a second proof of identity (like a code sent to a phone) in addition to the password.

## Example
An alert shows an unknown IP trying to access the admin page. Only admins should reach it, so this is suspicious. We block the IP to stop the attack. Then we apply rate limiting on the important pages, which prepares the system for future attacks from other IP addresses.

## Notes

- **SIEM (Security Information and Event Management):** a system that collects logs and events from many sources in one place, watches them, and sends alerts based on rules we set (for example, too many requests or an unusual IP). The "security dashboard" in this room works like a SIEM.
- **False positive:** an alert that looks like an attack but is actually harmless. For example, a real admin who mistyped their password several times can trigger a login alert. That is why defenders must investigate before they act.

## Lesson
Not every alert is an attack. Defenders must investigate before they act.

---

> ⚠️ Only test on systems and servers you have permission to test.
