# Instructions for Creating Your Own Repository

If you'd like to use this project as a starting point for your own LeetCode solutions repository, follow these steps:

## Step 1: Download the Repository

1. Go to the [LeetcodeGit repository](https://github.com/nvas222/LeetcodeGit).
2. Click the green "Code" button and select "Download ZIP".
3. Extract the ZIP file to your desired location.

## Step 2: Initialize a New Git Repository

1. Open a terminal and navigate to the extracted folder:
   ```bash
   cd path/to/extracted/folder
   ```
2. Initialize a new Git repository:
   ```bash
   git init
   ```
3. Add a new remote pointing to your own GitHub repository:
   ```bash
   git remote add origin https://github.com/<your-username>/YourRepoName.git
   ```

## Step 3: Commit and Push the Code

1. Stage all files for the initial commit:
   ```bash
   git add .
   ```
2. Commit the files:
   ```bash
   git commit -m "Initial commit from LeetcodeGit v1.0.0"
   ```
3. Push the code to your GitHub repository:
   ```bash
   git push -u origin main
   ```

## Step 4: Start Customizing

- Add your own solutions to the `LeetCodeSolutions.Core` folder.
- Write tests for your solutions in the `LeetCodeSolutions.Tests` folder.
- Update the `README.md` to reflect your progress and goals.

## Additional Notes

- Refer to the [Wiki](https://github.com/nvas222/LeetcodeGit/wiki) for learning tutorials and contribution guidelines.
- This version (v1.0.0) is designed to be a clean starting point for your own repository.