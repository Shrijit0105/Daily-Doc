
name: Daily Doc Commit Detection

on:
  push:
    branches:
      - "**"

permissions:
  contents: read

jobs:
  detect-commit:
    name: Detect New Commit
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Display Commit Information
        run: |
          echo "New commit detected!"
          echo "Repository: $GITHUB_REPOSITORY"
          echo "Branch: $GITHUB_REF_NAME"
          echo "Commit SHA: $GITHUB_SHA"
          echo "Commit Message: $COMMIT_MESSAGE"
        env:
          COMMIT_MESSAGE: ${{ github.event.head_commit.message }}

      - name: Confirm Workflow Execution
        run: echo "Daily Doc commit detection completed successfully."
