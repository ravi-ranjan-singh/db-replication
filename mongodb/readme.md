## Setting MongoDB on Ubuntu

**Update system and install basic tools**
```bash
apt update
apt install -y gnupg curl ca-certificates lsb-release
```

**Create a keyring and import MongoDB’s signing key**

```bash
curl -fsSL https://pgp.mongodb.com/server-8.0.asc | gpg --dearmor -o /usr/share/keyrings/mongodb-server-8.0.gpg

chmod 644 /usr/share/keyrings/mongodb-server-8.0.gpg
```

**Add the repo with signed-by pointing to that keyring:**

```bash
DISTRO=$(lsb_release -cs)

echo "deb [ signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu $DISTRO/mongodb-org/8.0 multiverse" \
  | tee /etc/apt/sources.list.d/mongodb-org-8.0.list
```

**Install MongoDB**

```bash
apt update
apt install -y mongodb-org
```

**Creating data folder**

```bash
mkdir -p /data/db
```

Run this on both machine
```bash
 mongod --replSet rs0 --bind_ip_all
 ```


`nc -vz {systemIP} 27017`