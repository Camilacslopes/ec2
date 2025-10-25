# Laboratório: Gerenciamento de Instâncias EC2 na AWS

## Objetivo

Consolidar conhecimentos sobre **gerenciamento de instâncias EC2** na AWS, explorando as principais operações relacionadas a criação, configuração, monitoramento e encerramento de servidores virtuais. O foco é entender o ciclo de vida das instâncias e boas práticas de uso e automação.

---

## Passo a passo

### 🖥️ 1. Criar uma instância EC2

1. Acesse o console da AWS → **EC2 → Instances → Launch instance**.
2. Defina um nome (ex.: `Lab-EC2-Instance`).
3. Escolha uma **Amazon Machine Image (AMI)** — por exemplo, `Amazon Linux 2`.
4. Escolha o tipo de instância (ex.: `t2.micro`, elegível para o nível gratuito).
5. Crie um novo **par de chaves (Key Pair)** para acesso SSH.
6. Configure a **Rede (VPC/Subnet)** — mantenha as opções padrão.
7. Em *Security Group*, crie uma regra permitindo acesso **SSH (porta 22)** apenas do seu IP.
8. Clique em *Launch instance*.

⏳ Aguarde até o status mudar para **running**.

---

### 🔑 2. Conectar-se à instância

* No painel EC2 → selecione a instância → *Connect*.
* Escolha o método **SSH** e copie o comando sugerido.

Exemplo:

```bash
ssh -i "minha-chave.pem" ec2-user@ec2-xx-xx-xx-xx.compute.amazonaws.com
```

📌 *Dica:* verifique as permissões do arquivo `.pem` com `chmod 400 minha-chave.pem`.

---

### ⚙️ 3. Atualizar e instalar pacotes

Uma vez conectado:

```bash
sudo yum update -y
sudo yum install -y git python3
```

💡 *Dica:* sempre atualize a instância logo após a criação para manter o sistema seguro e atualizado.

---

### 📦 4. Gerenciar o ciclo de vida da instância

* **Stop Instance:** pausa a execução (mantém o volume e IP privado).
* **Start Instance:** retoma a execução.
* **Reboot Instance:** reinicia sem alterar dados.
* **Terminate Instance:** encerra definitivamente (dados do volume root são perdidos, a menos que seja configurado o contrário).

🔄 Essas ações podem ser feitas via **Console**, **AWS CLI** ou **SDKs (boto3, AWS SDK for Node.js, etc.)**.

Exemplo via AWS CLI:

```bash
# Parar instância\aws ec2 stop-instances --instance-ids i-0123456789abcdef0

# Iniciar instância
aws ec2 start-instances --instance-ids i-0123456789abcdef0

# Encerrar instância
aws ec2 terminate-instances --instance-ids i-0123456789abcdef0
```

---

### 📈 5. Monitorar e configurar alertas

* No painel da instância, vá até *Monitoring* para visualizar métricas como CPU, rede e disco.
* Crie alarmes no **CloudWatch** para notificar sobre uso excessivo de CPU ou falhas.
* Configure **Auto Recovery** ou **Auto Scaling** para maior disponibilidade.

---

### 🧰 6. Criar uma AMI personalizada

1. Selecione a instância → *Actions → Image and templates → Create image*.
2. Dê um nome e uma descrição à AMI.
3. Clique em *Create image*.

Essa AMI pode ser usada para criar novas instâncias com as mesmas configurações.

---

## 📝 Anotações e insights

**1. EC2 é o coração da AWS**
É a base para executar aplicações, hospedar APIs, bancos de dados e servidores web.

**2. Otimize custos**

* Use instâncias *spot* ou *reserved* para workloads previsíveis.
* Pare instâncias que não estão em uso.

**3. Segurança**

* Nunca exponha portas desnecessárias (como 22/80/443) sem necessidade.
* Use **IAM Roles** em vez de armazenar credenciais localmente.
* Mantenha as chaves privadas (.pem) seguras.

**4. Backup e recuperação**

* Utilize **Snapshots** de volumes EBS regularmente.
* Use AMIs para replicar ambientes rapidamente.

**5. Automação**

* Combine EC2 com **Lambda**, **Systems Manager** ou **CloudFormation** para criar rotinas automáticas (por exemplo, desligar instâncias fora do horário comercial).

---

## ✅ Conclusão

Esse laboratório demonstra como gerenciar instâncias EC2 manualmente e via CLI, entendendo seus estados e boas práticas de uso.
Com essa base, é possível avançar para temas como **Auto Scaling**, **Load Balancing**, e **gerenciamento automatizado de infraestrutura com CloudFormation**.
