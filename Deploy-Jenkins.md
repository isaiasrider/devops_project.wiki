# Deploy CI/CD server


### Deploy

1. Dentro do projeto, vá até a pasta pelo terminal **/infra/management/jenkins** preencha o arquivo **ec2.tf** de acordo com a sua realidade de configuração e execute:

```
terraform init && terraform apply 
```
Para que o comando acima funcione como esperado, se faz necessária a configuração prévia do terraform e das credenciais AWS.

2. Após o deploy o jenkins vai informar as suas formas de acesso no terminal de acordo com os outputs:

```
output "server_ip" {
  value = aws_instance.example.public_ip
}

output "eip" {
  value = aws_eip.example-ip.public_ip
}
```

3. Acesse a URL do jenkins e siga as instruções de instalação do software.