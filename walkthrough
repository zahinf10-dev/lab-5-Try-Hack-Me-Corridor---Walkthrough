
## 1. Target
- **Room:** [Corridor](https://tryhackme.com/room/corridor)
- **Difficulty:** Easy
- **Category:** Web Application Security
- **Target IP:** `<10.48.132.81>`
- **Attacker machine:** TryHackMe AttackBox / Kali Linux (VPN-connected)
- **Service in scope:** HTTP (port 80) — Flask/Werkzeug web application
- **Objective:** Find a way past the "corridor" page to reach the hidden flag page

## 2. Methodology
1. **Reconnaissance** — scan the target to confirm open ports/services
2. **Enumeration** — inspect the web page's source, images, and links
3. **Vulnerability Analysis** — identify the identifiers used by the app and test whether they're predictable
4. **Exploitation** — construct a request to access an unauthorized resource (IDOR)
5. **Flag Capture** — retrieve and record the flag

**Tools used:** `nmap`, browser developer tools, `md5sum` / `echo`

---

## 3. Step-by-Step

### Step 1: Port Scan
```bash
nmap -sC -sV -oN scan.txt <TARGET_IP>
```
**Finding:** 

![Step 1 - nmap scan]

<img width="746" height="476" alt="image" src="https://github.com/user-attachments/assets/05b49d1c-6dd7-42e1-b9cd-2a78e63b8367" />


---

### Step 2: Initial Access / Page Inspection
Navigated to `http://<TARGET_IP>/` and viewed the page source (`Ctrl+U`).

**Finding:** 


<img width="722" height="887" alt="Screenshot 2026-12-04 105923" src="https://github.com/user-attachments/assets/f9c54e61-e012-4a37-8eb0-dff30e20a32b" />


---

### Step 3: Identifying the Pattern
Tested whether the hex strings were MD5 hashes of small, predictable values:
```bash
echo -n "0" | md5sum
echo -n "1" | md5sum
echo -n "2" | md5sum
```

**Finding:** `<describe which input matched a hash you saw on the page, and what that tells you about the identifier scheme>`

<img width="693" height="793" alt="image" src="https://github.com/user-attachments/assets/86d59f03-b094-430f-a490-c585d18d8159" />


---

### Step 4: Exploiting the IDOR
Using the confirmed pattern, crafted a URL for an identifier not exposed through the normal UI:
```
http://<TARGET_IP>/<path>/<crafted_hash>
```

**Finding:** 
<img width="770" height="835" alt="image" src="https://github.com/user-attachments/assets/986da362-3c6c-4063-aeb7-323de1d5a9d4" />

---

### Step 5: Flag Capture
Navigated to the page reached in Step 4 and retrieved the flag.

<img width="721" height="217" alt="image" src="https://github.com/user-attachments/assets/f9cf77c2-1761-434c-b94a-307ae6badffa" />


---

## 4. Flag
```
flag{2477ef02448ad9156661ac40a6b8862e}
```

## 5. Findings & Mitigation
| Finding | Risk | Recommendation |
|---|---|---|
| Predictable resource identifiers (MD5 of sequential integers) | Unauthorized access to restricted pages/resources (IDOR) | Use non-predictable, server-side authorization checks instead of relying on obfuscated identifiers; validate that the requesting user is permitted to access the resource regardless of whether the identifier is guessed |

---
