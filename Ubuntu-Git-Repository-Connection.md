# Ubuntu Git Repository Connection 

## Introduction 

# Journal Entry 1: Create GitHub Project

Create new GitHub repository

Created a new repository on GitHub from the web browser in the Ubuntu VM. The repository was named according to the project requirements and associated with my Champlain email account. This repository will serve as the remote destination for our code.

Note: Remember to copy the SSH access text provided after creation for later use.

Details:

* Action: Created a new GitHub repository
* Objective: Set up a remote repository to push and pull code
* Additional Info: Ensure the repository is linked to the correct email address for ownership.

![Step 1](https://github.com/user-attachments/assets/443c761b-6529-492b-a144-5c9148148392)

# Journal Entry 2: Check for Existing SSH Keys

Check for existing SSH keys on Ubuntu

Checked if SSH keys already exist by using the Ubuntu terminal. Ensured that no existing keys conflict with new key generation.

Note: Used `sudo su` to gain superuser access, as required for certain commands.

![Step 2](https://github.com/user-attachments/assets/1d19cdcf-cf1a-4790-b241-ee4a3af3ae6d)

# Journal Entry 3: Generate New SSH Keys

Generate new SSH keys for GitHub

Created new SSH keys using the ed25519 algorithm with the command `ssh-keygen -t ed25519 -C "fpaligu@champlain.edu"`. Saved keys to default location `/root/.ssh/id_ed25519` and set a passphrase for security.

Note: Used `ed25519` algorithm for enhanced security, but `rsa` could also be used.

Details:

Command Used: ssh-keygen -t ed25519 -C "fpaligu@champlain.edu" (your champlain email)
Objective: Generate a secure SSH key pair for GitHub authentication
Additional Info: Followed prompts to save keys and set a passphrase.

![Step 3](https://github.com/user-attachments/assets/2ce1b151-0103-49fc-9c74-920d497da962)


# Journal Entry 4: Add SSH Key to SSH-Agent

Add SSH key to ssh-agent

Ensured that the SSH agent was running using `eval "$(ssh-agent -s)"`. Added the newly created SSH key to the agent with `ssh-add /root/.ssh/id_ed25519`.

Note: If using a different key name, replace `id_ed25519` with the appropriate filename.

Details:

Command Used: eval "$(ssh-agent -s)" and ssh-add /root/.ssh/id_ed25519
Objective: Manage SSH keys securely and make them available for authentication
Additional Info: SSH agent helps in managing multiple SSH keys.

![Step 4](https://github.com/user-attachments/assets/456b757a-c7d7-4fb5-b99f-a38f0308cc87)

# Journal Entry 5: Add SSH Key to GitHub Account

Add SSH key to GitHub account

Printed the SSH public key with `cat /root/.ssh/id_ed25519.pub` and copied it to GitHub settings. Added the key under SSH and GPG keys section on GitHub.

Note: Ensure to give the key a descriptive title and verify it’s added correctly.
Details:

Command Used: cat /root/.ssh/id_ed25519.pub
Objective: Register the SSH key with GitHub to enable SSH-based operations
Additional Info: Key should be copied in its entirety and included in GitHub settings.

![Step 5](https://github.com/user-attachments/assets/2e1af57c-fe5d-4ee5-ad27-9ed676d39d2f)

# Journal Entry 6: Test SSH Connection and Install Git

Test SSH connection and install Git

Tested SSH connection to GitHub using `ssh -T git@github.com` to confirm setup. Installed Git using `apt-get install git`, and ensured the system was up-to-date.

Note: Cloning the repository will validate the connection and setup.
Details:

Commands Used: ssh -T git@github.com and apt-get install git
Objective: Verify SSH connection and install Git for version control
Additional Info: May require updating package list with apt-get update.

![Step 6](https://github.com/user-attachments/assets/f8e9a745-5e35-4b09-b80e-d63df9d9b7c9)

![Step 7](https://github.com/user-attachments/assets/37d11105-b877-468a-94ff-95af0440fa30)

# Journal Entry 7: Clone Repository and Commit Changes

Clone repository and make initial commit

Cloned the repository using `git clone <Your Repository's SSH Link>`. Added a file `firstfile.txt` with the text "Hello" and committed the changes with `git commit -m "Upload test file"`. Identified myself as prompted and pushed changes with `git push`.

Note: Followed standard Git workflow: clone, add, commit, and push.
Details:

Commands Used: git clone, echo "Hello" > firstfile.txt, git add ., git commit -m "Upload test file", git push
Objective: Ensure repository is cloned and basic changes are committed and pushed
Additional Info: Ensure that the local changes are reflected in the GitHub repository.

![Step 8](https://github.com/user-attachments/assets/618f5ce7-d637-4629-af3d-092267537ee8)
![Step 9](https://github.com/user-attachments/assets/e6c2dceb-c521-4406-a904-2834aa976a91)
![Step 10](https://github.com/user-attachments/assets/076c01ef-dc75-4214-aece-4b817879348d)
![Step 11](https://github.com/user-attachments/assets/1cc70bf5-c8f5-4c05-aadc-53340157c451)
![Step 12](https://github.com/user-attachments/assets/8c4feada-29a7-43cf-ab49-ac2df960c60c)
![Step 13](https://github.com/user-attachments/assets/98949809-126f-4f5d-aae4-8a8ddfd8cb27)

# Journal Entry 8: Deliverables

Submit deliverables

Uploaded screenshots of the successful key generation and file upload to GitHub. Provided the GitHub URL for course assessment.

![Step 14](https://github.com/user-attachments/assets/83a2b62c-cee9-4c27-a554-ff980a106025)





















