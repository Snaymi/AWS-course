# Comandos e Exemplos

Os exemplos são didáticos e não são executados por este repositório. Substitua placeholders somente em um ambiente autorizado.

## SSH

```bash
chmod 400 minha-chave.pem
ssh -i minha-chave.pem ec2-user@ENDERECO_DA_INSTANCIA
```

`minha-chave.pem` e `ENDERECO_DA_INSTANCIA` são placeholders. Nunca publique a chave privada.

## Atualização e servidor web

O comando varia conforme a versão da distribuição:

```bash
sudo dnf update -y
sudo dnf install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx
sudo systemctl status nginx
```

## Página e verificações

```bash
echo "<h1>Laboratório EC2</h1>" | sudo tee /usr/share/nginx/html/index.html
uname -a
hostname
df -h
free -h
ip addr
systemctl status nginx
```

## AWS CLI

```bash
aws ec2 describe-instances --region REGIAO
```

Esses comandos exigem AWS CLI configurada e permissões adequadas. Eles não são executados por este repositório e nenhuma credencial deve ser incluída.
