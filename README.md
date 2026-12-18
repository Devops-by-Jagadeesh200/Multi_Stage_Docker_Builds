# Multi_Stage_Docker_Builds
Multi Stage Docker Builds  | Reduce Image Size by 800%| Distroless Container Images

# Definition : Multi-stage builds in Docker allow us to use multiple FROM statements in a single Dockerfile to create smaller, optimized and secure Docker images.

In simple words:

We use one stage to build the application and another stage to run the application.
# 1. Why do we need multi-stage builds?
Consider a Python application.

During development, we may need:
- Python build tools.
- Dependencies.
- Compilation tools.
- Source code.
But when running the application in production, we don't need all development tools.

Multi-stage builds help remove unnecessary files and tools from the final image.

# 2. How multi-stage builds work
<img width="811" height="491" alt="image" src="https://github.com/user-attachments/assets/a1ec6f43-9d17-4ad7-a348-08aaf3e4dfac" />

# There are two stages:
1. Build Stage: Installs dependencies and prepares the application.
2. Final Stage: Copies only the required files and runs the application.

# 3. Advantages of multi-stage builds
Advantage	Explanation
Smaller image	Removes unnecessary build tools
Better security	Reduces unnecessary packages
Faster deployment	Smaller images transfer faster
Easy maintenance	Separates build and runtime environments

# 4. Single-stage vs Multi-stage builds
Single-stage	Multi-stage
One FROM statement	Multiple FROM statements
Build and runtime together	Build and runtime separated
Can produce larger images	Can produce smaller images
More unnecessary dependencies	Only required dependencies copied
