# Context awarness

# Project context

**Main objective** : develop a Kubernetes cluster on bare metal materials. The master node is a MacBook Air 2012 with Intel processor. A Huwaei Matebook B3410 which will be a worker node. Additional node will takes part to the cluster further. The goal is to learn and understand the behavior of a cluster of containers and practicing DevOps concepts.

**What are the targets ?**
- Develop a functional K8s cluster on the bare metal materials.
- Setup some services on the cluster : monitoring, private registry, vault and useful apps for daily life.
- Deploy a fake web application on the cluster for testing integration procedure.
- Work on the security aspect of the cluster. Learn basic applications to avoid external access or provide a minimal external access.
- Deploy the software layer (k8s and services) automatically using Ansible and Helmfile

# Convention
- Never changes skills directory content
- Never changes moves from the current project
- Ask the user if you are editing : .github/*, AGENTS.md
- Use uv for python dependency management (create venv, install deps)
- Packages must be attached to a fixed version.

# File tree

```bash
.
├── AGENTS.md
├── .agents                       # Skills    
├── .github                       # CICD files
├── Applications                  # Homemade applications
├── Infrastructure                # K8s installation, services configuration, automatic deployment scripts 
│   ├── basic-tools               # Utils and Charts
│   │   ├── helm                  # Helm Charts for basic services
│   │   ├── init-namespace.sh
│   │   ├── mirror-chart.sh
│   │   └── README.md
│   └── k3s-server                # Ansible playbooks for k3s installation and configuration on k3s-server 
│       ├── ansible.cfg
│       ├── ansible.cfg.example
│       ├── create-agent.sh
│       ├── create-server.sh
│       ├── delete-agent.sh
│       ├── delete-server.sh
│       ├── helpers
│       ├── init.sh
│       ├── inventory
│       ├── playbooks
│       ├── pyproject.toml
│       ├── roles
│       ├── scripts
│       ├── uv.lock
│       └── vault
├── LICENSE
├── pyproject.toml
├── README.md
└── uv.lock
```