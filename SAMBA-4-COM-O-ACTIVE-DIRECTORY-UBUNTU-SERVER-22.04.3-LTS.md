------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

COLOCAR IP FIXO
$ sudo cp -vr /etc/netplan/00-installer-config.yaml /etc/netplan/00-installer-config.yaml.BKP
$ sudo nano /etc/netplan/00-installer-config.yaml

=> OBS.: APAGUE TUDO QUE ESTIVER ESCRITO NO ARQUIVO "00-installer-config.yaml"
	 E COLE O QUE ESTA ESCRITO A BAIXO.

# Esta é a configuração de rede escrita por 'subiquity'
network:
  version: 2
  ethernets:
    eth0:
      addresses: ['IP DO SEU SERVIDOR'/24]
      gateway4: 'IP DO SEU ROTEADOR'
      nameservers:
        addresses: ['IP DO SEU SERVIDOR', 1.1.1.3]

CTRL + O = SALVAR
CTRL + X = SAIR

$sudo reboot

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

CONFIGURAR O HOST
$ sudo nano /etc/hosts

127.0.0.1 localhost
127.0.1.1 'NOME_DO_SEU_SERVDOR'.'NOME DO.SEU DOMINIO'     'NOME_DO_SEU_SERVDOR'
'IP DE SEU SERVIDOR' 'NOME_DO_SEU_SERVDOR'.'NOME DO.SEU DOMINIO'     'NOME_DO_SEU_SERVDOR'

CTRL + O = SALVAR
CTRL + X = SAIR

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

CONFIGURAR O HOSTNAME
$ sudo nano /etc/hostname

'NOME_DO_SEU_SERVDOR'.'NOME DO.SEU DOMINIO'

CTRL + O = SALVAR
CTRL + X = SAIR

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

INSTALANDO DEPENDÊNCIAS
$ sudo apt install -y autoconf bind9utils bison debhelper dnsutils docbook-xml docbook-xsl flex gdb libjansson-dev libacl1-dev libaio-dev libarchive-dev libattr1-dev libblkid-dev libbsd-dev libcap-dev libcups2-dev libgnutls28-dev libgpgme11-dev libjson-perl libldap2-dev libncurses5-dev libpam0g-dev libparse-yapp-perl libpopt-dev libreadline-dev nettle-dev perl perl-modules pkg-config python-all-dev python3-dnspython python3-gpg python3-markdown python3-dev xsltproc zlib1g-dev liblmdb-dev lmdb-utils libsystemd-dev samba krb5-user winbind libnss-winbind smbclient ldap-utils acl attr ntp

Default Kerberos version 5 realm: 'NOME DO.SEU DOMINIO'
Kerberos servers for your realm: 127.0.0.1
Administrative server for your Kerberos realm: 127.0.0.1

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

PARAR OS SERVIÇOS...
$ sudo systemctl stop smbd nmbd winbind

FAZER BACKUP DO ARQUIVO DE CONFIGURAÇÃO DO SAMBA
$ sudo cp -r /etc/samba/smb.conf /etc/samba/smb.conf.BKP

REMOVER O ARQUIVO DE CONFIGURAÇÃO DO SAMBA
$ sudo rm -rf /etc/samba/smb.conf

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
CONFIGURAR O CONTROLADO DE DOMÍNIO
$ sudo samba-tool domain provision --use-rfc2307 --interactive

Realm ['NOME DO.SEU DOMINIO']:
Domain ['NOME DO']:
Server Role (dc, member, standalone) [dc]:
DNS backend (SAMBA_INTERNAL, BIND9_FLATFILE, BIND9_DLZ, NONE) [SAMBA_INTERNAL]:
DNS forwarder IP address (write 'none' to disable forwarding) [127.0.0.53]:  1.1.1.3
Administrator password: 'DIGITE SUA SENHA'
))) OBS.: 8 DIGITOS | UM CARACTER ESPECIAL | NÃO PODER TER SEQUENCIA | AO MENOS UMA LETRA MAIUSCULA OU MINUSCULA | (((

$ sudo reboot

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

ATIVAR INCIALIZAÇÃO DO SERVIÇO COM O SISTEMA
$ sudo systemctl unmask samba-ad-dc && sudo systemctl enable samba-ad-dc

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

CONFIGURAR DNS
$ sudo nano /etc/resolv.conf

=> OBS.: APAGUE TUDO QUE ESTIVER ESCRITO NO ARQUIVO 00-installer-config.yaml
	 E COLE O QUE ESTA ESCRITO A BAIXO.
#
# Este é um arquivo resolv.conf dinâmico para conectar clientes locais ao
# resolvedor de stub DNS interno do systemd-resolved. Este arquivo lista todos
# domínios de pesquisa configurados.
#
# Execute "resolvectl status" para ver detalhes sobre os servidores DNS de uplink
# Atualmente em uso.
#
# Programas de terceiros normalmente não devem acessar este arquivo diretamente, mas apenas
# através do link simbólico em /etc/resolv.conf. Para gerenciar man:resolv.conf(5) em um
# maneira diferente, substitua este link simbólico por um arquivo estático ou um link simbólico diferente.
#
# Consulte man:systemd-resolved.service(8) para obter detalhes sobre os modos suportados de
# operação para /etc/resolv.conf.

nameserver 127.0.0.53
nameserver 'IP DO SEU SERVIDOR'/24
options edns0 trust-ad
search 'nome do.seudominio'
domain 'nome do.seudominio'

$ sudo systemctl disable systemd-resolved && sudo systemctl stop systemd-resolved

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

COPIAR O ARQUIVO DE CONFIGURAÇÃO DO KERBEROS
$ sudo cp -vb /var/lib/samba/private/krb5.conf /etc/krb5.conf

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

TESTAR SE A INSTALAÇÃO DEU CERTO

TESTE DE USUÁRIO:
$¹ sudo smbclient -L localhost -U Administrator
$² sudo smbclient -L 127.0.0.1 -U Administrator
$³ sudo smbclient -L 'IP DO SEU SERVIDOR''/24 -U Administrator

        Sharename       Type      Comment
        ---------       ----      -------
        sysvol          Disk
        netlogon        Disk
        IPC$            IPC       IPC Service (Samba 4.15.13-Ubuntu)
SMB1 disabled -- no workgroup available

TESTE DE SERVIDOR
$ sudo host -t A 'NOME DO.SEU DOMINIO'

	'NOME DO.SEU DOMINIO' has address 'IP DO SEU SERVIDOR'/24

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------