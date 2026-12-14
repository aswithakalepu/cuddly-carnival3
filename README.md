# cuddly-carnival3
/*Project title: File Integrity Monitor Domain: Cybersecurity Programming language: Python Objective: To monitor files and detect unauthorized modifications.

File Handling: To read files.
Hashing: To generate a unique digital fingerprint of file contents.
SHA-256: A secure hashing algorithm.
Dictionary: To store filenames and their hash values.
Comparison: To identify changes in files.*/

import hashlib
import json
import os

BASELINE_FILE = "integrity_baseline.json"

# Calculate SHA-256 hash of a file
def calculate_hash(file_path):
    sha256 = hashlib.sha256()

    with open(file_path, "rb") as file:
        while True:
            data = file.read(4096)
            if not data:
                break
            sha256.update(data)

    return sha256.hexdigest()


# Create original file record
def create_baseline():
    file_path = input("Enter file path: ").strip().strip('"')

    if not os.path.isfile(file_path):
        print("File not found!")
        return

    file_hash = calculate_hash(file_path)

    data = {}

    if os.path.exists(BASELINE_FILE):
        with open(BASELINE_FILE, "r") as f:
            data = json.load(f)

    data[os.path.abspath(file_path)] = file_hash

    with open(BASELINE_FILE, "w") as f:
        json.dump(data, f, indent=4)

    print("\nBaseline created successfully!")
    print("Original SHA-256 Hash:", file_hash)


# Check whether the file has changed
def check_integrity():
    file_path = input("Enter file path: ").strip().strip('"')
    file_path = os.path.abspath(file_path)

    if not os.path.exists(BASELINE_FILE):
        print("No baseline found! Create a baseline first.")
        return

    with open(BASELINE_FILE, "r") as f:
        data = json.load(f)

    if file_path not in data:
        print("File is not registered in the baseline!")
        return

    if not os.path.isfile(file_path):
        print("WARNING: File has been deleted!")
        return

    current_hash = calculate_hash(file_path)
    original_hash = data[file_path]

    print("\nOriginal Hash:", original_hash)
    print("Current Hash: ", current_hash)

    if original_hash == current_hash:
        print("\nSTATUS: File is SAFE. No changes detected.")
    else:
        print("\nWARNING: File has been MODIFIED!")


# Main menu
def main():
    while True:
        print("\n================================")
        print("      FILE INTEGRITY MONITOR")
        print("================================")
        print("1. Create File Baseline")
        print("2. Check File Integrity")
        print("3. Exit")

        choice = input("Enter your choice: ")

        if choice == "1":
            create_baseline()

        elif choice == "2":
            check_integrity()

        elif choice == "3":
            print("Thank you for using File Integrity Monitor!")
            break

        else:
            print("Invalid choice! Try again.")


if __name__ == "__main__":
    main()
    
