
### Background
Need to set up a local K8s cluster for learning and experimenting with e.g., ArgoCD.

Constraints: Needing to work in Windows with WSL2 rather than a native Linux environment.

Options: 
- Could use Minikube but seems like this might not work well in WSL2 due to the existing virtualisation.
- Docker Desktop is already present and currently offers the option of starting a K8s cluster locally. This seems like a more straightforward option since learning to set up a cluster is not the goal at this time. 
	- Using `kubeadm` to create a single-node cluster should be sufficient.

### Prerequisites:
- Windows 11
- WSL2
- Docker Desktop

### Steps

##### Create K8s cluster

Check WSL2, Docker Desktop, VSCode are up to date.

Start Docker Desktop in Windows.

Go to the `kubernetes` tab in Docker Desktop. There should be a blue button labelled `Create cluster`.  Click this.

Under `Cluster type` select `kubeadm` for a single node cluster. (Note: current version: v1.36.1)

Under `Advanced settings` leave `Show system containers` unchecked for now.

Click `create`. This will spawn a popup asking to install k8s. Agree to the installation.

Wait a while. A new k8s cluster will be created and Docker Desktop will show the details such as namespace and pods.

##### Install dependencies
Note: The tutorial referenced below uses `homebrew` for package installation.  Will follow that for the next steps.

Install `homebrew` in WSL2 if not already available: 

Go to https://brew.sh/ and get the command to download the current stable version:

```sh
# May require elevated permissions to install
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

After installation, a "next steps" message will be displayed. Follow these instructions to complete the setup.

```sh
==> Next steps:
- Run these commands in your terminal to add Homebrew to your PATH:
    echo >> /home/sharx/.bashrc
    echo 'eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv bash)"' >> /home/sharx/.bashrc
    eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv bash)"
- Install Homebrew's dependencies if you have sudo access:
    sudo apt-get install build-essential bubblewrap
  For more information, see:
    https://docs.brew.sh/Homebrew-on-Linux
- Run brew help to get started
- Further documentation:
    https://docs.brew.sh
```

Next, use `brew` to install the rest of the dependencies:

```sh
# Install helm
brew install helm

# Install kustomize
brew install kustomize

# Install k9s
brew install k9s

# Install ArgoCD
brew install argocd

# Install ArgoCD rollouts
brew install argoproj/tap/kubectl-argo-rollouts
```

Also check that git is available:

```
git --version
```

##### kubeconfig

`kubeconfig` needs to point to Docker Deskop.

Running the following should return `~/.kube/config`

```sh
echo $KUBECONFIG
```

If it does not, then run this to export it for the session.

```sh
export KUBECONFIG=~/.kube/config
echo $KUBECONFIG
```

Then, check Docker Desktop is listed as the current context.

```sh
kubectl config get-contexts
```

##### VSCode

If following the tutorial, fork the original repo at https://github.com/jasonumiker/kubernetes-training and then clone the fork into WSL2

```sh
git clone git@github.com:lelliott-epcc/kubernetes-training.git
```

Then, open VSCode

```sh
cd kubernetes-training
code .
```

and create a new branch

```sh
git checkout -b dev
```

VSCode extensions
- Assumes that remote containers is already present.
- `redhat.vscode-yaml` is useful for YAML files generally
- For ArgoCD and Helm there are multiple extensions but nothing official.
- There is an official Kubernetes extension: `ms-kubernetes-tools.vscode-kubernetes-tools`

---

### Tutorial

Note: Installing the official Kubernetes extension may result in warnings being generated for some of the files in the forked repo. Will attempt to address these whilst working through the tutorial.

#### Pods
> Resource limits not specified in the pod yaml. 

https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/

Pod-level resource limits are an optional feature. To see what features are installed on the cluster run:


```sh
kubectl get --raw /metrics | grep kubernetes_feature_enabled
```

Look for `PodLevelResources`

The yaml expects something like

```yaml
resources:
      requests:
        memory: "64Mi"
        cpu: "250m"
      limits:
        memory: "128Mi"
        cpu: "500m"
```

But in the OG yaml only requests are specified. Adding limits here is probably not important, but in a real scenario it prevents excessive resource consumption by a single pod.
### Links
- K8s view in Docker Desktop: https://docs.docker.com/desktop/use-desktop/kubernetes/
- K8s training course: https://github.com/jasonumiker/kubernetes-training
- K8s with Docker Desktop tutorial https://jason-umiker.medium.com/learning-kubernetes-in-docker-desktop-fc95820250f1
- Install Homebrew https://docs.brew.sh/Homebrew-on-Linux

