
# Linux File Permissions

## 1. Permission Types

- r = Read
- w = Write
- x = Execute

## 2. Permission Categories

- Owner: File owner permissions
- Group: Group permissions
- Others: Permissions for other users

## 3. chmod Command

The chmod command changes file permissions.

### Permission 755

```bash
chmod 755 deploy.sh
```

- Owner: Read, Write, Execute
- Group: Read, Execute
- Others: Read, Execute

### Permission 644

```bash
chmod 644 deploy.sh
```

- Owner: Read, Write
- Group: Read
- Others: Read

## 4. Practical Commands

```bash
touch deploy.sh
ls -l deploy.sh
chmod 755 deploy.sh
ls -l deploy.sh
chmod 644 deploy.sh
ls -l deploy.sh
```
