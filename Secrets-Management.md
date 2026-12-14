# Secrets management

> [!IMPORTANT]
> Vault and the Vault Secrets Operator are a **production-only** platform service. They are not part of the local development clusters (Kind or the Digital Twin) and they are **not deployed in production yet**. This page describes the design and the operating model that will be used when the service is rolled out. Until then, production secrets are handled with the repository convention described below.

## Status

| Item | State |
|---|---|
| Target environment | Production only |
| Local development | Not supported |
| Deployed in production | No, still planned |

## How to store secrets in the repo

For practical reasons, some secrets will not be stored inside the Vault. Those manifests that might be committed into this repository **must** have its content replaced with `<FILL-IN>`. You also have a simple script available (`check_secrets.sh`) that outputs every manifest file with at least one `<FILL-IN>` entry. You can use this script to check if you have correctly filled in all secrets for your purpose.  

## Why use Vault and Vault Operator

### The problem with default kubernetes secrets

By default, as stated in the official documentation, kubernetes secrets are, by default, stored in plain text, which
makes them vulnerable in case an attacker is able to read data from the server. Although the probabilities of this occurring are small, it is a risk we deemed unworthy to take.

### Using vault and vault operator

[Vault](https://www.vaultproject.io/) is a solution that we found in order to securely store encrypted secrets, among other features such as PKI infraestructure.

However, `Vault` itself is not enough, since it works as a repository of secrets, which means that, by itself, does not sync the secrets to the kubernetes pods, so a solution is needed for the pods to have access to the secrets that are held on the vault repository.

Due to this reason, we decided to use the [Vault Operator](https://developer.hashicorp.com/vault/tutorials/kubernetes/vault-secrets-operator) which uses semantics native to kubernetes, since it is just one more kubernetes operator, which makes it easy to sync secrets between `Vault` and the pods that use them.

The other alternative would be to use a sidecar injector, but that was deemed as a more complicated process, since it is not something native to kubernetes like the operator pattern is as well as it required to make annotations to the `.yaml` files of the deployed services, increasing the complexity of deployments.

## Planned deployment (production only)

Vault is not deployed yet. The steps below are the intended rollout once the production service is approved. They do not apply to local development, and there is no supported development deployment of Vault.

Before Vault can be deployed, `trust-manager` must be running in the target cluster:

```bash
# from the niployments repo folder
./services/trust-manager/deploy.sh
```

> [!CAUTION]
> Do not run the Vault development script on a local Kind cluster. Vault is scoped to production only.

When the production rollout happens, Vault and the Vault Secrets Operator will be installed from the manifests in `services/vault`, with real initialization and unsealing performed by the operators on the production cluster.

## How a pod has access to the secrets

These are the steps a future deployment will follow. They are documented now so the rollout is predictable, but they only apply once Vault exists in production.

The steps to make a pod have access to the secrets can either be done with the `Vault UI` or via the issuing of commands in the terminal. The examples in this document will mainly show examples of the `CLI` commands as the using of the user interface is fairly intuitive due to the great job made by the `Vault`.

In order to connect to vault inside the terminal you must issue the command:

```bash
kubectl exec --stdin=true --tty=true vault-0 -n vault -- /bin/sh
```

This will open a shell inside of the vault pod.

In **production** environments, we will not be able to issue commands in the terminal without an authentication token unless we explicitly authenticate.

Some ways include:

- **Using the root token** $\rightarrow$ `export VAULT_TOKEN=<root-token>` inside the `vault-cli`.
- **Using username and password** $\rightarrow$ `vault login -method=userpass username=<username> password=<password>`

### 0. Accessing the UI

In production the Vault UI prompts for a login. Access is granted with a configured auth method such as userpass, or with the root token during the initial bootstrap only.

![image](https://github.com/NIAEFEUP/niployments/assets/59887569/b99f2ef4-2b7f-4bed-a95f-25490ce1908d)

### 1. Enable kubernetes authentication for the vault pod

In order for other pods to be able to communicate and be authenticated with
the vault service, we need to setup an authentication method for the 
vault method, which we do in this case using the kubernetes auth method.

```bash
vault auth enable -path demo-auth-mount kubernetes
```

```bash
vault write auth/demo-auth-mount/config \
  kubernetes_host="https://$KUBERNETES_PORT_443_TCP_ADDR:443"
```

Below is a picture of all supported vault authentication methods to date (5th June 2024):

![image](https://github.com/NIAEFEUP/niployments/assets/59887569/d60f4fcd-981c-4e54-878b-70c63b71ea86)

### 2. Enabling the secrets engine

> We enable a secrets engine at a specified path and then we create a policy for that folder indicating which namespace and service accounts will have access to that path, making it easy to isolate secrets from pods that do not need to have access to it.

There is more than one type of secret engine and the way to configure those will change depending on the type. Below follows a picture of all the possible secret engines available taken at 5th June 2024.

![image](https://github.com/NIAEFEUP/niployments/assets/59887569/b81bb8d6-ec72-48d9-8fa2-6d5ae70120d9)

For example, we can use a different secret engine for a database connection than
to just a normal secret like a jwt token. With database secrets we can create users and then use them on our database pods.

**Generic example**

```bash
vault secrets enable -path=<path_name> <type>
```

**Specific example**

```bash
vault secrets enable -path=kvv2 kv-v2
```

In this specific example we are enabling a secrets engine of type `kv-v2`.

It is important to point out that vault already comes with a default `kv-v2`
secrets engine called `secret`.

This creates a filesystem point inside vault where secrets can be stored.

An important characteristic is that in vault, when you create a secret, it will not be a single key pair value. Instead, in vault
when you create a secret, the secret is actually a dictionary.

So, for example, you could have a secret named `postgres-db`, which would like this inside vault:

```yaml
{
    _raw: # this is metadata from the secret
    'username': 'cool-username',
    'password': 'strong-password',
}
```

### 3. Writing to the secrets engine

```bash
vault kv put kvv2/webapp/config username="static-user" password="static-password"
```

The `webapp/config` part is just the folder the secret will be put on inside the secrets engine.

### 4. Create a policy for the secrets

**Generic example**

```bash
vault policy write <policy_name> - <<EOF
path "<path_name>/*" {
   capabilities = ["read"]
}
EOF
```

**Specific example:**

```bash
vault policy write dev - <<EOF
path "kv2/* {
   capabilities = ["read"]
}
EOF
```

### 5. Create a role for the policy

This will be responsbile to allow pods with this role to be able to access the path of the secrets.

```bash
vault write <auth-endpoint>/role/<name_of_role> \
   bound_service_account_names=default \
   bound_service_account_namespaces=app \
   policies=dev \
   audience=vault \
   ttl=24h
```

In this case, the `auth-endpoint` would be `demo-auth-mount` as defined on [step 1](#1-enable-kubernetes-authentication-for-the-vault-pod).

### 6. Allowing the secret to access vault

We need to setup an authentication method in the secret in order to specify
its role so that the vault pod can check if that role has access to a specific path where secrets could be stored.

As specified [here](https://github.com/hashicorp-education/learn-vault-secrets-operator/blob/main/vault/vault-auth-static.yaml):

```yaml
apiVersion: secrets.hashicorp.com/v1beta1
kind: VaultAuth
metadata:
  name: secret-auth-wathever-name-you-like
  namespace: app
spec:
  method: kubernetes
  mount: demo-auth-mount
  kubernetes:
    role: role1
    serviceAccount: default
    audiences:
      - vault
```

The `mount` is the name of authentication endpoint we created on [step 1](#1-enable-kubernetes-authentication-for-the-vault-pod).

The `role` is the role we created for the policy.

As for the secret, as stated [here](https://github.com/hashicorp-education/learn-vault-secrets-operator/blob/main/vault/static-secret.yaml) would look like this:

```yaml
apiVersion: secrets.hashicorp.com/v1beta1
kind: VaultStaticSecret
metadata:
  name: demo-secret
  namespace: app
spec:
  type: kv-v2

  # mount path
  mount: kvv2

  # path of the secret
  path: webapp/config

  # dest k8s secret
  destination:
    name: secretkv
    create: true

  # static secret refresh interval
  refreshAfter: 30s

  # Name of the CRD to authenticate to Vault
  vaultAuthRef: secret-auth-wathever-name-you-like
```

The `vaultAuthRef` is the name specified on the metadata of the yaml of the authentication of the service.

It is worth it to point out that the secret needs to be inside the same namespace that was specified on the secret authentication yaml.

### 7. Adding the reference to the secrets to the deployment yaml

You can find a full example of a `YAML` deployment with vault, you can find it [here](https://github.com/hashicorp-education/learn-vault-secrets-operator/blob/main/dynamic-secrets/app-deployment.yaml).

The more relevant part is here:

```yaml
spec:
    volumes:
        - name: secrets
          secret:
            secretName: "demo-secret"
    containers:
        - name: example
          image: nginx:latest
          env:
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: "vso-db-demo"
                  key: password
            - name: DB_USERNAME
              valueFrom:
                secretKeyRef:
                  name: "vso-db-demo"
                  key: username
          volumeMounts:
            - name: secrets
              mountPath: /etc/secrets
              readOnly: true
```

In this specific example, this allows to pass environment variables to the deployed application that this yaml deploys and the values are fetched from the vault secrets engine.

As you can see in this part

```yaml
secretKeyRef:
    name: "demo-secret"
    key: password
```

It reiterates with was said before that **vault secrets are dictionaries**, and because of that, we tell the name of the secret and then the key that we want to fetch from the dictionary.

## How Vault works in production (sealing and unsealing)

As expected, the data inside Vault is encrypted and as all encryption methods, it requires encryption and decryption keys.

In the default config, when Vault is initialized, it creates a key which is stored with the data. However, to prevent storing the plaintext version of the key, the key is encrypted with a `root key`. The `root key` is the same as the `root token` and is the token that all users of Vault need to know in order to be able to decrypt the data and interact with.

In the default config Vault uses an algorithm for secret sharing among a group called [Shamir's secret sharing](https://en.wikipedia.org/wiki/Shamir%27s_secret_sharing).

In order to protect the value of the `root` token, this token is built from possibly more than one key, in order to make it harder to find the value of the `root` token. These keys from which the root token is built from are called key shares.

For example, if we have 3 key shares and a threshold of 2, it means that in order to obtain the value of the root token we need two of those key shares. It may be easier to think of the threshold as the quorum needed to reach the actual value of the root token.

### 1. Unsealing the vault

![image](https://github.com/NIAEFEUP/niployments/assets/59887569/82907470-dcdf-4181-99d5-dd5e375460c8)

**This is an example image of selecting only one key share (just 1 key appears)**

![image](https://github.com/user-attachments/assets/757112fc-1bed-44a6-80d1-d4d90e9fe844)


#### 1.1. What is the value of the root key?

Exactly, that is what we need to discover, which is why we need to unseal the vault, in order to obtain the plaintext value of the `root` token, which means:

- Specifying the number of key shares

- The threshold (*quorum*) needed to obtain the plaintext value of the root token

After specifying those parameters and clicking on `Initialize`, we are able to begin unsealing the vault and getting the value of the root token.

#### 1.3. Isn't it  insecure for a `vault` instance to allow us just to get the plaintext version of the root key?

It is not insecure because **`vault` only allows this type of requests on an instance which has no data and was just initialized.**. 

For obvious security reasons, the operation of getting a plaintext version of the root token is not normally allowed.

For further details as why `vault` starts sealed, you can them [here](https://developer.hashicorp.com/vault/docs/concepts/seal)

## References

- [Vault with raft integrated storage](https://developer.hashicorp.com/vault/tutorials/day-one-raft/raft-deployment-guide#initialize-vault)

- [Vault configuration yaml documentation](https://developer.hashicorp.com/vault/docs/platform/k8s/helm/configuration)

- [Vault secret example on github](https://github.com/hashicorp-education/learn-vault-secrets-operator/tree/main)

- [Vault Documentation](https://developer.hashicorp.com/vault/tutorials/kubernetes/vault-secrets-operator)

- [Vault deploy guide](https://developer.hashicorp.com/vault/tutorials/getting-started/getting-started-deploy)

- [Vault sealing reason](https://developer.hashicorp.com/vault/docs/concepts/seal)
