Rancher Desktop fails to start properly due to a WSL-related error. The application is unable to initialize or interact with WSL distributions, preventing Kubernetes and container runtime from functioning.

Actual Behavior

Rancher Desktop throws a WSL execution error during startup

Example error:

wsl.exe exited with code 4294967295

In some cases, WSL integration fails or hangs when trying to start Kubernetes

Logs show failures when executing commands inside WSL distributions

Expected Behavior

Rancher Desktop should start successfully

WSL integration should initialize without errors

Kubernetes cluster should be created and accessible

Steps to Reproduce

Install WSL (e.g., Ubuntu via Microsoft Store)

Install and launch Rancher Desktop

Enable Kubernetes or container runtime

Observe failure during startup

Environment

OS: Windows 10 / Windows 11

Rancher Desktop Version: (e.g., 1.x.x)

WSL Version: WSL2

Container Engine: (containerd / moby)

CPU Architecture: x64

Additional Information

Issue may be related to:

WSL installation inconsistencies (Store vs system install)

WSL command failures (wsl.exe exited with code ...)

Integration issues between Rancher Desktop and WSL distributions

Restarting WSL (wsl --shutdown) or reinstalling may not resolve the issue

Possible Workarounds Tried

Reinstalling WSL and Rancher Desktop

Running as Administrator

Resetting Kubernetes

Updating WSL (wsl --update)

Restarting LxssManager service
