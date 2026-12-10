# TryHackMe Writeups

## Room 1: Offensive Security – "Hack the Fake Bank!"

### Tool
`dirb` (similar tools: `ffuf`, `gobuster`)

> Note: `dirb` runs in the terminal (command line), while DirBuster is a similar tool with a graphical interface.

### Goal
Find hidden pages on a website, such as an admin page or a control panel.

### How does it work?
The tool uses a **wordlist** of common names (like `login`, `backup`, `admin`). It sends a request to the server for each word and checks the server's response to see whether the page exists.

The tool then lists the addresses it found, together with HTTP status codes:

- `200`: the page was found successfully.
- `403`: access denied. The page exists, but we are not allowed to open it.
- ![dirb output](screenshots/THMrooms.png)

Finally, we can open the pages with code `200` in a browser to see what is inside.

### How to use it
Open the terminal and run:

```
dirb http://TARGET_ADDRESS
```

### How can we defend against this?
**Main lesson: hiding a page is not a guarantee of security.**

1. **Strict authentication:** even if an attacker finds a hidden page, authentication prevents them from entering.
2. **Remove unnecessary files:** delete old backups and test files, or at least remove them from public servers.
3. **Rate limiting:** if an unusual number of requests comes from one IP address, the server can block it or slow it down.

---

> ⚠️ Only test on systems and servers you have permission to test.
