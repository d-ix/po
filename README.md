import secrets
import string

def generate_password(length=16, use_digits=True, use_symbols=True):
    chars = string.ascii_letters
    if use_digits:
        chars += string.digits
    if use_symbols:
        chars += "!@#$%^&*()-_=+"
    
    password = ''.join(secrets.choice(chars) for _ in range(length))
    return password

if __name__ == "__main__":
    for _ in range(5):
        print(generate_password())
