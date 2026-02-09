import hashlib
import secrets
import string
import math

# Generate salt
def generate_salt():
    return secrets.token_hex(8)

# Hash password with salt
def secure_hash(password, salt):
    data = salt + password
    return hashlib.sha256(data.encode()).hexdigest()

# Password complexity calculation
def password_entropy(password):
    pool = 0
    if any(c.islower() for c in password):
        pool += 26
    if any(c.isupper() for c in password):
        pool += 26
    if any(c.isdigit() for c in password):
        pool += 10
    if any(c in string.punctuation for c in password):
        pool += 32

    if pool == 0:
        return 0

    entropy = math.log2(pool ** len(password))
    return round(entropy, 2)

# Crack time estimation (simulation)
def crack_time(entropy):
    guesses_per_sec = 1e9  # attacker speed
    seconds = (2 ** entropy) / guesses_per_sec

    if seconds < 60:
        return "Less than a minute"
    elif seconds < 3600:
        return "Few minutes"
    elif seconds < 86400:
        return "Hours"
    elif seconds < 31536000:
        return "Days"
    else:
        return "Years"

# Main program
print("Password Audit Tool (Educational)")

password = input("Enter password to audit: ")

salt = generate_salt()
hashed = secure_hash(password, salt)
entropy = password_entropy(password)
time_est = crack_time(entropy)

print("\n--- Security Report ---")
print("Salt:", salt)
print("Hashed Password:", hashed)
print("Password Entropy:", entropy, "bits")
print("Estimated Crack Time:", time_est)

if entropy < 40:
    print("Recommendation: Use longer password with symbols & numbers")
else:
    print("Password is strong")
