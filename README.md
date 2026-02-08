# Linux-Learning-Journey
My Linux &amp; DevOps Journey

# My Linux & DevOps Journey: From Zero to Pro

> "Documenting my daily progress, labs, and terminal adventures while mastering Linux fundamentals for DevOps."

---

## Phase 1: Finding My Way (The Essentials)
The first thing I learned was how to stop being "lost" in the black screen. 
* **Who am I?** I started using `whoami` and `id` to check my identity and `pwd` to know exactly where I am.
* **The Manuals:** I stopped googling every small thing and started using `man` and `whatis`. It's like having the teacher built-in.
* **Finding Tools:** Used `which` to locate where commands like `ls` or `python` are actually stored.

## Phase 2: File Surgery & Manipulation
This is where I started actually "touching" the system.
* **The Basics:** Mastered `ls` (with all its flags like `-la` to see hidden stuff), `cp`, `mv`, and practiced with the dangerous `rm`.
* **The Editor (Vim):** This was a big milestone! Learning how to enter `Insert mode`, save with `:wq!`, and edit config files directly in the terminal without a mouse.
* **Searching like a pro:** I started using `grep` to find needles in haystacks. No more scrolling through long files.

## Phase 3: Identity & Security (Users & Permissions)
I learned that Linux is all about "Who can do what".
* **User Management:** Practiced `useradd`, `usermod`, and `userdel`. I also managed groups with `groupadd` and `groupmod`.
* **Password Policies:** Used `chage` to control when users should change their passwords—crucial for security.
* **Permissions (The Matrix):** This was fun! I mastered `chmod` using both **Letters** (u+x, g+w) and **Numbers** (755, 644). 

## Phase 4: System Heartbeat (Processes & Signals)
Understanding that everything in Linux is a process.
* **Monitoring:** I use `top` to see the system health. I found a cool trick: pressing `1` inside `top` to see the individual load on each CPU core.
* **Finding Targets:** If I don't know the **PID**, I use `pgrep`, `pidof`, or the classic `ps -aux | grep`.
* **Control (Signals):** I don't just "close" apps anymore; I talk to them:
    * **Signal 15 (SIGTERM):** The polite request to stop.
    * **Signal 1 (SIGHUP):** To reload configs on the fly.
    * **Signal 9 (SIGKILL):** The "Nuclear" option when things get out of hand.

---
**To be continued...**
