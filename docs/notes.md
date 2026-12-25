# Technical Notes

## Biggest Docker Problem and How I Solved It
When I ran `docker rm -f my-login-container`, I got this error:
"failed to connect to the docker API ... The system cannot find the file specified."

The reason was that I had not opened Docker Desktop. The docker commands only
talk to the Docker engine, and they do not start it by themselves.

To fix it, I opened Docker Desktop and waited until the engine was running.
Then I ran the command again and it worked.

## Most Important Git/GitHub Lesson
- **Push needs a commit:** When I ran `git push` before making any commit, I got
  the error "src refspec main does not match any". I learned that I must make
  at least one commit before pushing.
- **Git identity:** I learned that I must set `user.name` and `user.email`
  before my first commit.
- **.gitignore:** I learned that files like `tempCodeRunnerFile.php` should not
  be uploaded to the repository, so I added them to `.gitignore`.

## Assignment 3 - Deployment Technical Notes

### VPS Provider Challenges

I initially tried several cloud hosting providers:

- GratisVPS: The server remained in Pending status.
- Microsoft Azure: University identity verification failed.
- AWS: A bank card was required for account verification.

I solved this problem by using iximiuz Labs, which provided a real Ubuntu virtual machine without requiring a bank card in my session.

### Docker Installation

Git was already installed, but Docker was not available.
I installed Docker using the Ubuntu package manager and started the Docker service using systemctl.

### HTTP and HTTPS Problem

When testing the running application, I accidentally used HTTPS instead of HTTP on localhost.

This caused an SSL wrong version number error.

I solved the problem by using:

```bash
curl -I http://localhost:8080/login.php
```

The server returned HTTP 200 OK.

### Public Access

I exposed port 8080 using the iximiuz Labs Expose HTTP(S) Ports feature and enabled public access.

The application was successfully accessed through its generated public URL, and the login functionality was tested successfully.

### Lessons Learned

- How to prepare a remote Linux virtual machine.
- How to install and manage Docker on Ubuntu.
- How to clone and deploy a GitHub repository.
- How to build Docker images and run containers.
- How to expose application ports for public access.
- How to troubleshoot HTTP and HTTPS connection errors.

### Deployment Limitation

The iximiuz Labs virtual machine is temporary and does not provide permanent production hosting. The generated public URL expires when the playground session ends.
