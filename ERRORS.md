# Errors Encountered in Lab 3.6
## 1. API Errors
- 404 Not Found: GET /posts/9999 - Post does not exist
- 200 OK: GET /posts/1 - Valid post returned
- Empty Response {}: GET /invalid-endpoint - Invalid endpoint
## 2. Git Errors
- Merge Conflict: Same line edited in main and feature-branch. Fixed by editing main.py and committing.
- Authentication Failed: GitHub password rejected on push. Fixed by using Personal Access Token (PAT) with repo scope.
- gh: command not found: GitHub CLI not installed. Fixed by using PAT method instead.
