# Canal de atualizações do Backup Manager

Este repositório registra em `latest.json` a release recomendada. O arquivo contém apenas versão, tag e SHA do código; não contém dados de clientes, credenciais nem arquivos de backup.

## Atualização dos servidores de clientes

Os clientes **não precisam de acesso a este repositório nem de token GitHub**. O menu `upgrade.sh` consulta as tags públicas de [backup-manager-v2-](https://github.com/TrevizamNetwork001/backup-manager-v2-) e permite escolher uma release por SSH.

Na primeira atualização de uma instalação anterior à v2.6.22:

```bash
cd /opt/backup-manager-v2
sudo git fetch https://github.com/TrevizamNetwork001/backup-manager-v2-.git refs/tags/v2.6.22:refs/tags/v2.6.22
sudo bash update.sh --tag v2.6.22 --preflight
sudo bash update.sh --tag v2.6.22
```

Nas próximas atualizações:

```bash
cd /opt/backup-manager-v2
sudo bash upgrade.sh
```

O atualizador cria um dump do PostgreSQL e pede confirmação antes de trocar o código. A `APP_KEY` e os artefatos de backup precisam ser preservados separadamente. Consulte o [guia completo](https://github.com/TrevizamNetwork001/backup-manager-v2-/blob/main/docs/UPGRADE.md).

## Publicação de uma nova release

Publique uma tag no repositório principal com `VERSION` correspondente e atualize `latest.json` aqui com a mesma versão, tag e SHA completo do commit. O menu SSH funciona mesmo enquanto este repositório estiver privado. A opção `update.sh --latest` sem token só funcionará se este repositório for tornado público; enquanto estiver privado, use o menu.
