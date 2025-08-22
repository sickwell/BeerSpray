# BeerSpray - FreeIPA Password Spray Tool 🍺

A simple password spraying tool for FreeIPA web interface authentication (UI).

## ⚠️ DISCLAIMER

**This tool is provided for educational and authorized security testing purposes only. The author is not responsible for any misuse of this software. Users are responsible for ensuring they have proper authorization before using this tool against any systems.**

### ⚠️ IMPORTANT SECURITY WARNING

**ACCOUNT LOCKOUT RISK**: This tool can trigger account lockouts if used aggressively. FreeIPA's default lockout policy:
- **Max failures**: 6 attempts before account lockout
- **Failure reset interval**: 60 seconds (failure counter resets after 60s of no attempts)
- **Lockout duration**: 600 seconds (10 minutes) automatic unlock

**RECOMMENDATIONS**:
- Use delays of 61+ seconds between attempts (default) to reset failure counter
- Or limit attempts per user up to 5 or fewer to avoid lockouts
- If account locked and default policy is used, just wait 10 min to unlock it.

## Features

- Password spraying against FreeIPA web UI
- Support for single username or username list from file
- Support for single password or password list from file
- Configurable delays and timeouts
- Detailed logging and progress tracking
- CSRF token handling
- Session management

## Installation

### Prerequisites
- Python 3.6+
- pip

### Install Dependencies

#### Option 1: Using Virtual Environment (Recommended)
```bash
python3 -m venv beerspray_env
source beerspray_env/bin/activate  # On Windows: beerspray_env\Scripts\activate
pip install -r requirements.txt
```

#### Option 2: Quick Install
```bash
git clone https://github.com/sickwell/BeerSpray
cd beerspray
pip3 install --user -r requirements.txt
```

## Usage Examples

### 1. Single Username with Password List
```bash
python3 beerspray.py --url https://dc1.legion.realm --username admin --passwordlist passwords.txt
```

### 2. Single Username with Single Password
```bash
python3 beerspray.py --url https://dc1.legion.realm --username admin --password "password123"
```

### 3. Username List with Single Password
```bash
python3 beerspray.py --url https://dc1.legion.realm --userlist users.txt --password "password123"
```

### 4. Username List with Password List
```bash
python3 beerspray.py --url https://dc1.legion.realm --userlist users.txt --passwordlist passwords.txt
```

### 5. With Custom Delay (30 seconds between attempts)
```bash
python3 beerspray.py --url https://dc1.legion.realm --userlist users.txt --passwordlist passwords.txt --delay 30
```

### 6. Limited Attempts (only 2 passwords per user)
```bash
python3 beerspray.py --url https://dc1.legion.realm --username admin --passwordlist passwords.txt --tries 2
```

### 7. Safe User List Testing (1 attempt per user)
```bash
python3 beerspray.py --url https://ipa.freeipadc.lab --userlist test_users.txt --password qazwsx123 --tries 1
```

## Example Output

Here's an example of the `beerspray.py` script successfully finding a password:

![BeerSpray Example Output](beerspray_output_example.png)

## Getting Usernames

By default, you can get a list of usernames without authentication using LDAP:

```bash
ldapsearch -x -H ldap://10.200.0.6 -b "dc=legion,dc=realm" "(uid=*)" uid
```

This command will return all user IDs from the FreeIPA LDAP directory.

## Parameters

- `--url`: FreeIPA web interface URL (required)
- `--username`: Single username to test
- `--userlist`: File containing list of usernames (one per line)
- `--password`: Single password to test
- `--passwordlist`: File containing list of passwords (one per line)
- `--delay`: Delay between attempts in seconds (default: 61 to respect FreeIPA lockout policy)
- `--max-retries`: Maximum number of retries per attempt (default: 3)
- `--tries`: Maximum number of passwords to try per user (default: all passwords)
- `--verify-ssl`: Enable SSL certificate verification
- `--output`: File to save results

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
