# Label Studio
[Web interface](https://labeler.e4e.ucsd.edu)

# Labelers - Getting Started
1. Request the sign up link from a KRG or E4E Label Studio admin.
2. Sign up with an account using the aforementioned link.
3. Follow the project lead's instructions for which project to use.

# Project Leads - Getting Started
1. Request the sign up link from a KRG or E4E Label Studio admin.
2. Sign up with an account using the aforementioned link.

## Adding Local Storage files
1. Make a new folder in `waiter.ucsd.edu:/share/label-studio/files`.  ex: `waiter.ucsd.edu:/share/label-studio/files/test_folder`
2. Place files in that folder. ex: `waiter.ucsd.edu:/share/label-studio/files/test_folder/img_001.jpg`, `waiter.ucsd.edu:/share/label-studio/files/test_folder/img_002.jpg`, etc.
3. Create a new project in Label Studio (as necessary).
4. Open the main project page
5. Navigate to Settings -> Cloud Storage
6. Click `Add Source Storage`
7. Set `Storage Type` to `Local files`
8. Set `Absolute local path` to `/data/{new_folder}`.  ex: `/data/test_folder`.
9. Set the File Filter Regex to match the files.  ex: `.*jpg`
10. Ensure that the `Treat every bucket object as a source file` is checked.
11. Click the `Check Connection` button.
12. Click the `Add Storage` button
13. Click the `Sync Storage` button