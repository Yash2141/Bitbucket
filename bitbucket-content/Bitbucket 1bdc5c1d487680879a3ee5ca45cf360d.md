# Bitbucket

## **What is Bitbucket?**

Bitbucket is a **Git repository management tool** designed for **teams** to **store, manage, and collaborate** on their source code. It provides a **central place** where developers can work together, track changes, and manage their code efficiently.

It is developed and maintained by **Atlassian**, the same company that owns **JIRA, Confluence, and Trello**.

---

## **Why is Bitbucket used?**

Bitbucket is used because it provides:

✅ **Secure storage** for source code.

✅ **Version control** using Git.

✅ **Collaboration tools** like Pull Requests & Code Reviews.

✅ **Integration with Jira & CI/CD tools**.

✅ **Different hosting options** (Cloud, Data Center, Server).

---

## **Local vs. Remote Repository**

- **Local Repository** → Code stored on your own computer.
- **Remote Repository** → Code stored on a server (Bitbucket).

Bitbucket allows you to **sync** these repositories, ensuring all team members work on the latest code.

---

## **Features of Bitbucket**

Bitbucket provides several useful features that help teams manage and deploy code efficiently.

### **1️⃣ Git Version Control**

- Uses **Git**, the most popular open-source version control system.
- Tracks changes in your project files, making it easy to revert to previous versions.

### **2️⃣ Access Control & Security**

- Allows **permission-based access** so that only authorized users can make changes.
- Supports **two-step authentication & IP whitelisting** for security.

### **3️⃣ Pull Requests & Code Review**

- **Pull Requests (PRs)** let developers submit changes for review before merging into the main codebase.
- Team members can **review the code, suggest changes, and approve** before merging.

### **4️⃣ Branching Strategy**

- Bitbucket supports different **branching models** (Feature, Release, Hotfix) to organize development efficiently.
- Prevents direct changes to the main branch, ensuring a stable codebase.

### **5️⃣ Integration with Jira & Other Tools**

- Directly integrates with **Jira** (Atlassian's project management tool) to track development tasks.
- Supports **Slack, Trello, Bamboo, Jenkins, and other DevOps tools**.

### **6️⃣ CI/CD (Continuous Integration & Deployment)**

- Automates testing and deployment processes with **Bitbucket Pipelines**.
- Ensures code is properly tested before being released.

### **7️⃣ REST API for Customization**

- Developers can use the **Bitbucket REST API** to build custom workflows.

---

## **Bitbucket Deployment Options**

Bitbucket provides **three different hosting options**:

### **1️⃣ Bitbucket Cloud** (Hosted by Atlassian)

- Fully managed solution, no need to set up servers.
- Accessible from anywhere.
- Free for small teams (up to 5 users).

### **2️⃣ Bitbucket Server** (Self-hosted)

- Installed on your own servers.
- Full control over security and customization.
- Suitable for enterprises with strict security needs.

### **3️⃣ Bitbucket Data Center** (For large teams)

- Designed for **high availability and scalability**.
- Provides **load balancing** and **performance improvements** for large-scale teams.

---

## **How does Bitbucket work? (Step-by-Step)**

If you are working on a project using Bitbucket, here’s how you typically use it:

### **Step 1: Create a Repository**

- Sign in to Bitbucket and create a new **Git repository**.
- You can choose between a **private or public** repository.

### **Step 2: Clone the Repository to Your Computer**

- Run the following Git command to download the repository locally:
    
    ```bash
    git clone https://your-repo-url.git
    ```
    

### **Step 3: Work on Your Code**

- Make changes to your project files.
- Use Git commands to track changes:
    
    ```bash
    git add .
    git commit -m "Added new feature"
    ```
    

### **Step 4: Push Changes to Bitbucket**

- Send your code updates to the Bitbucket remote repository:
    
    ```bash
    git push origin main
    ```
    

### **Step 5: Create a Pull Request (PR)**

- If working in a team, create a **Pull Request** for your changes.
- Team members review your code before merging.

### **Step 6: Merge & Deploy**

- Once the PR is approved, merge the changes into the main branch.
- Use **Bitbucket Pipelines** to automate deployment.

---

## **Advantages of Bitbucket**

✔ **More Private Repositories** – Compared to GitHub, Bitbucket provides **unlimited free private repositories**.

✔ **Tight Integration with Atlassian Tools** – Works seamlessly with **Jira, Trello, and Confluence**.

✔ **Powerful CI/CD (Pipelines)** – Automates testing and deployment.

✔ **Security & Access Control** – Role-based permissions to protect sensitive code.

✔ **Branching Strategy** – Supports **Git-flow & feature branches**.

✔ **REST API & Customization** – Allows automation and integration with external tools.

---

## **Conclusion**

- **Bitbucket is a Git repository management tool** that helps developers store, manage, and collaborate on code.
- It provides **security, access control, pull requests, and workflow management** for teams.
- Bitbucket integrates well with **Jira, CI/CD pipelines, and DevOps tools**.
- It supports **local and remote repositories** and provides **three hosting options** (Cloud, Server, Data Center).

---

# Bitbucket vs. GitHub vs. GitLab

| Feature | **Bitbucket** | **GitHub** | **GitLab** |
| --- | --- | --- | --- |
| **Owner** | Atlassian | Microsoft | GitLab Inc. |
| **Best for** | **Teams & Enterprises** | **Open-source projects** | **DevOps & CI/CD** |
| **Version Control System** | Git, Mercurial (earlier) | Git | Git |
| **Hosting Options** | Cloud, Self-hosted (Server, Data Center) | Cloud, Self-hosted (Enterprise) | Cloud, Self-hosted (Community, Enterprise) |
| **Main Focus** | **Collaboration, Atlassian integration** | **Community & Open Source** | **Full DevOps Lifecycle** |

---

## **2️⃣ Repository & Code Management**

| Feature | **Bitbucket** | **GitHub** | **GitLab** |
| --- | --- | --- | --- |
| **Private Repositories** | ✅ Free (Unlimited) | ✅ Free (Unlimited) | ✅ Free (Unlimited) |
| **Public Repositories** | ✅ Yes | ✅ Yes | ✅ Yes |
| **Repository Limit (Free Plan)** | 5 users | Unlimited | Unlimited |
| **Branching Strategy** | Git-flow, Feature Branching | Git-flow, Feature Branching | Git-flow, Feature Branching |
| **Code Review (Pull/Merge Requests)** | ✅ Yes | ✅ Yes | ✅ Yes |
| **Repository Import/Export** | ✅ Yes | ✅ Yes | ✅ Yes |

**👉 Verdict:** Bitbucket provides **free private repositories for small teams** but has a **5-user limit in the free plan**. GitHub and GitLab allow **unlimited users**.

---

## **3️⃣ CI/CD (Continuous Integration & Deployment)**

| Feature | **Bitbucket** | **GitHub** | **GitLab** |
| --- | --- | --- | --- |
| **Built-in CI/CD** | ✅ Bitbucket Pipelines | ✅ GitHub Actions | ✅ GitLab CI/CD |
| **Third-party CI/CD Support** | ✅ Jenkins, Bamboo | ✅ Jenkins, Travis CI | ✅ Jenkins, Travis CI |
| **Self-hosted Runners** | ✅ Yes | ✅ Yes | ✅ Yes |
| **Auto DevOps** | ❌ No | ❌ No | ✅ Yes |
| **Docker Registry** | ✅ Yes | ✅ Yes | ✅ Yes |

**👉 Verdict:**

- **Bitbucket Pipelines** is powerful but lacks some advanced **DevOps automation**.
- **GitHub Actions** is more flexible and integrates well with open-source projects.
- **GitLab CI/CD** is the **best for DevOps**, with **Auto DevOps & Kubernetes** support.

---

## **4️⃣ Security & Access Control**

| Feature | **Bitbucket** | **GitHub** | **GitLab** |
| --- | --- | --- | --- |
| **Two-Factor Authentication (2FA)** | ✅ Yes | ✅ Yes | ✅ Yes |
| **Role-based Access Control** | ✅ Yes | ✅ Yes | ✅ Yes |
| **IP Whitelisting** | ✅ Yes (Enterprise) | ✅ Yes (Enterprise) | ✅ Yes |
| **Secret Scanning** | ❌ No | ✅ Yes | ✅ Yes |
| **SAML/SSO Support** | ✅ Yes (Premium) | ✅ Yes (Enterprise) | ✅ Yes |
| **Dependency Scanning** | ❌ No | ✅ Yes (Enterprise) | ✅ Yes |

**👉 Verdict:**

- GitHub & GitLab have **stronger security** features like **secret scanning & dependency monitoring**.
- Bitbucket is **secure but lacks some advanced scanning tools**.

---

## **5️⃣ Integration & Ecosystem**

| Feature | **Bitbucket** | **GitHub** | **GitLab** |
| --- | --- | --- | --- |
| **Jira Integration** | ✅ Best (Atlassian) | ✅ Limited | ✅ Limited |
| **Trello Integration** | ✅ Yes | ✅ Yes | ✅ Yes |
| **Slack Integration** | ✅ Yes | ✅ Yes | ✅ Yes |
| **Third-party Apps** | ✅ Yes (Marketplace) | ✅ Yes (Marketplace) | ✅ Yes (Marketplace) |
| **REST API Support** | ✅ Yes | ✅ Yes | ✅ Yes |

**👉 Verdict:**

- **Bitbucket is best for teams using Jira & Atlassian products**.
- GitHub has **more third-party integrations**.
- GitLab has **better DevOps & automation tools**.

---

# **6️⃣ Deployment Options**

| Feature | **Bitbucket** | **GitHub** | **GitLab** |
| --- | --- | --- | --- |
| **Cloud Hosted** | ✅ Yes | ✅ Yes | ✅ Yes |
| **Self-Hosted** | ✅ Yes (Server & Data Center) | ✅ Yes (Enterprise) | ✅ Yes (Community & Enterprise) |
| **Enterprise Support** | ✅ Yes | ✅ Yes | ✅ Yes |

**👉 Verdict:**

- **Bitbucket Data Center** is great for large enterprises.
- **GitHub Enterprise** is used by large companies for private development.
- **GitLab offers a full DevOps platform** for large-scale deployments.