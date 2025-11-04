# Fc-code
exp 1
mkdir git-lab && cd git-lab
git init
git config --global user.name "Dev"
git config --global user.email "dev@example.com"

# 2. Create files
echo "# git-lab" > README.md
echo "node_modules/" > .gitignore
git add .
git commit -m "Initial commit"

# 3. Add remote & push
git remote add origin https://github.com/yourusername/git-lab.git
git branch -M main
git push -u origin main

# 4. Branch & feature
git checkout -b feature-a
echo "feature work" > feature.txt
git add feature.txt
git commit -m "Add feature A"
git push -u origin feature-a

# 5. Merge
git checkout main
git merge feature-a
git push

exp 2
Step 1: Configure Git (run once per system)
git config --global user.name "Your Name"
git config --global user.email "your_github_email@example.com"

# Step 2: Clone GitHub repository (replace with your actual repo URL)
cd ~/Desktop
git clone https://github.com/<your-username>/<repository-name>.git
cd <repository-name>

# Step 3: Create and edit a file
echo "# DevSecOps Experiment 2" > README1.md

# Step 4: Stage and commit the file
git add README1.md
git commit -m "Added README1.md"

# Step 5: Push to GitHub
git push origin main

# Step 6: Create and switch to a new branch
git checkout -b new

# Step 7: Add a new file in the new branch
echo "New branch created" > new.txt
git add new.txt
git commit -m "Created new branch and added new.txt"

# Step 8: Push the new branch to GitHub
git push -u origin new

# Step 9: Switch between branches (optional)
git branch           # list branches
git checkout main    # switch back to main

# Step 10: Merge branch into main (optional)
git merge new
git push origin main

# Step 11: Pull latest changes from GitHub
git pull origin main

# Step 12: Helpful commands (Cheat Sheet)
git status                # show repo status
git log --oneline --graph # view commit history
git branch -a             # list all branches
git remote -v             # show connected remotes
git diff                  # see file differences
git restore <file>        # discard local changes
git reset --hard HEAD     # reset to last commit

exp 3
jenkins setup
sudo apt update
sudo apt install openjdk-11-jdk -y
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo tee \
  /usr/share/keyrings/jenkins-keyring.asc > /dev/null
echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update
sudo apt install jenkins -y
sudo systemctl enable jenkins
sudo systemctl start jenkins


Access Jenkins at http://localhost:8080

Login using the initial admin password (from /var/lib/jenkins/secrets/initialAdminPassword)

Install Suggested Plugins

Create your Admin User

You’ll reach the Jenkins Dashboard


Step 3: Create a New Pipeline Project
Click “New Item”

Enter project name → choose “Pipeline”

Click OK


Step 4: Add Pipeline Definition
Now you can write the pipeline either as a Scripted or Declarative pipeline.




In the “Pipeline” section, choose “Pipeline script” and paste:



node {
    stage('Build') {
        echo 'Building the application...'
        sh 'echo "Compiling source code..."'
    }

    stage('Test') {
        echo 'Running unit tests...'
        sh 'echo "Tests executed successfully."'
    }

    stage('Deploy') {
        echo 'Deploying the application...'
        sh 'echo "Deployment completed successfully."'
    }
}
