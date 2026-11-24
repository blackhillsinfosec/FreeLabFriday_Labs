![image](/FilesForLabs/images/blueantisyphon.png)

# Kerbrute
### Please use both VMs

<hr>

### Lab Goal

The goal of this lab is to explore **Kerbrute** and understand how it uses the Kerberos authentication protocol to interact with Active Directory. You will learn to enumerate valid domain usernames, test credentials, and demonstrate AS-REP Roasting.

### In this lab you will

- Understand the basics of Kerberos pre-authentication and KDC responses
- Enumerate valid Active Directory usernames using Kerbrute
- Identify accounts vulnerable to AS-REP Roasting and extract their AS-REP hashes
- Perform password spraying against multiple domain accounts
- Perform password brute-forcing against a single account
- Test username/password combinations using Kerbrute

### What is Kerbrute

**Kerbrute** is a command-line tool designed to enumerate Active Directory usernames and perform password-based attacks using the **Kerberos authentication protocol**.

Unlike tools that rely on LDAP or SMB, Kerbrute communicates directly with the **Key Distribution Center (KDC)** to identify valid domain accounts and test authentication credentials. It does not require valid domain credentials or a domain-joined machine to perform these operations.

Kerbrute supports four main commands:

- **userenum**: Enumerates valid Active Directory usernames.
- **passwordspray**: Tests a single password against multiple usernames.
- **bruteuser**: Tests multiple passwords against a single username.
- **bruteforce**: Tests username/password combinations.

## Kerberos Pre-Authentication

In an Active Directory environment, the Domain Controller (DC) runs the **Key Distribution Center (KDC)**, which is responsible for issuing Kerberos authentication tickets.

When a user wants to authenticate, their client sends an **Authentication Service Request (AS-REQ)** to the KDC, requesting a Ticket Granting Ticket (TGT). However, before issuing the TGT, the KDC typically requires the client to prove that it knows the user's password.

This process is called **Kerberos pre-authentication**.

A simplified authentication flow consists of the following steps:

1. **Initial request (AS-REQ)**: The client contacts the KDC and requests a TGT for a specific username, initially without providing pre-authentication data.
2. **Pre-authentication required**: If the account exists and requires pre-authentication, the KDC responds with `KDC_ERR_PREAUTH_REQUIRED`, indicating that additional authentication information is needed.
3. **Proof of password knowledge**: The client derives an encryption key from the user's password, encrypts the current timestamp with that key, and sends another `AS-REQ` containing the encrypted timestamp (`PA-ENC-TIMESTAMP`).
4. **Verification**: The KDC attempts to decrypt the timestamp using the account's corresponding key. If decryption succeeds and the timestamp is valid, the KDC confirms that the client possesses the correct key.
5. **Ticket issuance (AS-REP)**: The KDC responds with an `AS-REP`, containing the TGT and an encrypted portion that includes a session key. The client can then use the TGT to request tickets for domain services.

### Authentication Flow

The following diagram illustrates how the KDC handles an initial authentication request without pre-authentication data.

![image](./attachments/img01.png)

---

**Kerbrute** takes advantage of the KDC's responses to determine whether an Active Directory username exists.

During username enumeration, Kerbrute sends an initial `AS-REQ` without pre-authentication information and examines the response.

| KDC response | Meaning in this lab |
|---|---|
| `KDC_ERR_C_PRINCIPAL_UNKNOWN` | The candidate username does not exist. |
| `KDC_ERR_PREAUTH_REQUIRED` | The username exists, but the account requires pre-authentication. |
| `AS-REP` | The username exists, and the KDC issued an authentication reply without requiring pre-authentication. |

Unlike a legitimate client completing the authentication process, **Kerbrute does not need to provide a password during username enumeration**.

Furthermore, when Kerberos pre-authentication is disabled for an account, the KDC may return an `AS-REP` directly. This response contains data encrypted with a key derived from the user's password, which an attacker can extract and attempt to crack offline. This technique is known as **AS-REP Roasting**.

Receiving this response does not mean the requester already knows the password or can immediately use the TGT.

## Set Up the Active Directory Environment

On the Windows VM, open **PowerShell as Administrator** and navigate to the lab's directory.

```powershell
cd C:\Users\Administrator\Desktop\Labs\Kerbrute
```

![image](./attachments/img02.png)

![image](./attachments/img03.png)

Then run the script to prepare the lab accounts.

```powershell
.\Setup_Kerbrute_Lab.ps1
```

The script creates the **Kerbrute-Lab** organizational unit, and configures six test accounts and their password policy.

![image](./attachments/img04.png)

![image](./attachments/img05.png)

The test accounts are now ready. We can verify it by opening the **Active Directory Administrative Center**.

![image](./attachments/img06.png)

The lab accounts are organized under the `Kerbrute-Lab` organizational unit, within the `antilab.lan` domain.

![image](./attachments/img07.png)

![image](./attachments/img08.png)

Find the Domain Controller's private IPv4 address with the following command. You will use this address on Ubuntu in the next steps.

```powershell
ipconfig
```

![image](./attachments/img09.png)

## Working with Kerbrute

Switch to the **Ubuntu VM** and open a terminal. Then navigate to the lab directory.

```bash
cd ~/BnB/Kerbrute
```

Start by viewing Kerbrute's help menu to explore its commands and options.

```bash
./kerbrute --help
```

![image](./attachments/img10.png)

You can also use the `--help` parameter after a command to see which options are available.

```bash
./kerbrute userenum --help
```

![image](./attachments/img11.png)

The following options appear throughout the lab.

| Option | Purpose |
| --- | --- |
| `-d` | Specifies the AD domain |
| `--dc` | Specifies the Domain Controller |
| `-t` | Specifies the number of threads to be used |
| `-v` | Includes failed attempts and errors in the output |
| `--hash-file` | Saves captured AS-REP hashes |
| `--delay` | Specifies the delay in milliseconds between authentication attempts |
| `--safe` | Stops when Kerbrute detects an account lockout, which may already have occurred |

### Enumerate Active Directory users

Assume that during the reconnaissance phase, we collected a list of potential Active Directory usernames. These candidates are stored in `wordlists/usernames.txt`.

Run the following command to see the usernames:

```bash
cat ./wordlists/usernames.txt
```

![image](./attachments/img12.png)

To determine which usernames exist in the domain, we will use Kerbrute's **userenum** command.

We must specify the target domain using `-d`. Additionally, the `--dc` parameter allows us to explicitly specify the Domain Controller's IP address instead of relying on DNS resolution. For the `--dc` parameter, assign the Windows IP address you found in the previous step.

Execute the following command to enumerate the usernames:

```bash
./kerbrute userenum -d antilab.lan --dc <WINDOWS_IP> -v ./wordlists/usernames.txt
```

>[!NOTE]
>
> Your IP will be different. Use yours!

![image](./attachments/img13.png)

Kerbrute identifies **six valid usernames** in the domain. The `-v` (verbose) option also displays information about unsuccessful requests, allowing us to examine the KDC responses discussed earlier.

Notice how Kerbrute distinguishes between valid and invalid usernames based on the KDC's responses, without requiring authentication credentials.

Kerbrute also identifies that **kerb.legacy** has Kerberos pre-authentication disabled and retrieves an **AS-REP hash**. This hash could potentially be cracked offline to recover the user's password.

This behavior is associated with a technique known as **AS-REP Roasting**, which we will explore in the next section.

### Capture an AS-REP hash

In the previous section, Kerbrute identified six valid Active Directory usernames. We also discovered that **kerb.legacy** does not require Kerberos pre-authentication, allowing Kerbrute to retrieve an **AS-REP hash**.

Now, we will use the **userenum** command again, this time targeting only the discovered accounts. By adding the `--hash-file` option, we can save any captured AS-REP hashes to a file for further examination. We will also use the `-t` parameter to tell Kerbrute to use two threads.

Execute the following command:

```bash
./kerbrute userenum -d antilab.lan --dc <WINDOWS_IP> -t 2 --hash-file asrep_hashes.txt ./wordlists/valid_usernames.txt
```

![image](./attachments/img14.png)

For **kerb.legacy**, the KDC returns an **AS-REP** without requiring proof of the account's password, allowing Kerbrute to extract and save the encrypted data.

The captured hash should begin with `$krb5asrep$17$` or `$krb5asrep$18$`, indicating the use of AES-128 or AES-256 encryption, respectively. In our case, the hash begins with `$krb5asrep$18$`, indicating AES-256 encryption.

Examine the captured hash and identify the **username**, **Kerberos realm**, and **encryption type**:

```bash
cat ./asrep_hashes.txt
```

![image](./attachments/img15.png)

From the captured hash, we can identify:

- **Username**: `kerb.legacy`
- **Kerberos realm**: `ANTILAB.LAN`
- **Encryption type**: `18` (AES-256)

This captured data can be used to perform **offline password cracking**, attempting to recover the account's password without making additional authentication requests to the KDC.

### Spray one password across several accounts

**Password spraying** is a technique that attempts to authenticate to multiple accounts using the same password, rather than testing multiple passwords against a single account.

This technique can be particularly effective when an attacker discovers a default or commonly used password and wants to identify accounts that still use it.

In this section, we will use Kerbrute's **passwordspray** command to test the password `PasswordSpray!24` against the previously discovered valid usernames.

We will also use the `--safe` option, which instructs Kerbrute to stop if it detects an account lockout. Note that this option does not prevent lockouts, it only reacts when one is detected.

Additionally, the `--delay` option allows us to introduce a delay between authentication attempts. We will set it to `1000` milliseconds (1 second) and use a single thread to control the rate of requests sent to the Domain Controller.

Execute the following command:

```bash
./kerbrute passwordspray -d antilab.lan --dc <WINDOWS_IP> --safe --delay 1000 ./wordlists/valid_usernames.txt 'PasswordSpray!24'
```

> [!NOTE]
>
> Running password attacks multiple times may cause accounts to become locked. If this happens, switch to the **Windows VM** and execute `Unlock_Kerbrute_Accounts.ps1` in PowerShell as Administrator to unlock the affected lab accounts before continuing.

![image](./attachments/img16.png)

Kerbrute successfully authenticates as **spray.test**, indicating that the supplied password is correct for this account. The rest of the accounts reject the password.

### User Brute Forcing

**User brute-forcing** is a technique that attempts to discover an account's password by systematically testing multiple password candidates against a single username.

In this exercise, we will use Kerbrute's **bruteuser** command to target the **brute.test** account, which we identified during user enumeration.

Inspect the small password list.

```bash
cat ./wordlists/passwords.txt
```

![image](./attachments/img17.png)

Next, execute the **bruteuser** command, providing the password wordlist followed by the target username. We will also use the `--safe` option to stop if an account lockout is detected.

```bash
./kerbrute bruteuser -d antilab.lan --dc <WINDOWS_IP> --safe ./wordlists/passwords.txt brute.test
```

![image](./attachments/img18.png)

As shown in the output, Kerbrute successfully identifies **RelayLab!24** as the password for the **brute.test** account.

### Full Brute Forcing

Another useful functionality Kerbrute provides us is **Full Brute Force**. This allows us to test multiple username and password combinations to identify valid credentials.

In this exercise, we will use Kerbrute's **bruteforce** command, which reads a list of `username:password` pairs and attempts to authenticate using each combination.

Inspect the combinations file.

```bash
cat ./wordlists/combos.txt
```

![image](./attachments/img19.png)

The file contains four pairs. Two entries target **bob** with different passwords, followed by one guess each for **alice** and **charlie**.

Execute the following command to test these combinations:

```bash
./kerbrute bruteforce -d antilab.lan --dc <WINDOWS_IP> --safe ./wordlists/combos.txt
```

![image](./attachments/img20.png)

As shown in the output, Kerbrute successfully identifies **bob:WelcomeLab!24** as a valid username and password combination.

## Conclusion

In this lab, you explored **Kerbrute** and its capabilities for interacting with Active Directory through the Kerberos authentication protocol. You learned how to enumerate valid domain usernames, capture AS-REP hashes, and perform different password-based attacks, including password spraying and brute-forcing.

---

[Back to Internal Password Spray Main Page](/Decks/CORE_v3.1/PE/Internal_Password_Spray.md)
