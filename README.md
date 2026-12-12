![Daumzap](/images/banner.png)

# Instalador Daumzap

## Descrição

O **Instalador Daumzap** oferece uma maneira prática e automatizada de instalar o Daumzap em diferentes ambientes, seja em servidores VPS, redes locais ou utilizando Docker com tunelamento via Cloudflare.

O instalador foi desenvolvido para simplificar o processo de implantação, configuração e gerenciamento do sistema.

### Recursos

- Instalação automática e simplificada.
- Compatibilidade com arquiteturas AMD64 e ARM64.
- Configuração para servidores VPS ou ambientes locais.
- Suporte a Docker e Portainer.
- Tunelamento Cloudflare integrado.
- Configuração personalizada de domínios, portas e conexões.

## Gratuito e de Código Aberto

O **Daumzap é 100% gratuito**, com todos os recursos e funcionalidades liberados.

Não é necessário adquirir licenças, pagar mensalidades ou solicitar chaves de ativação para realizar a instalação e utilizar o sistema.

O usuário é responsável pelos custos de infraestrutura, servidores e serviços de terceiros utilizados em sua instalação.

---

## Instruções de Instalação

### Download do Script de Instalação

No terminal do seu servidor, execute os seguintes comandos:

```bash
git clone https://github.com/doug1043/Instalador-Daumzap.git
cd Instalador-Daumzap

# Para servidores com arquitetura AMD64 (x86_64)
sudo chmod +x install-daumzap-amd64

# Para servidores com arquitetura ARM64
sudo chmod +x install-daumzap-arm64

# AMD64
sudo ./install-daumzap-amd64

# ARM64
sudo ./install-daumzap-arm64
```

---

### Execução do Script

Após iniciar o instalador, serão solicitadas algumas informações para configurar o ambiente.

#### 1. Senha do usuário Deploy e Banco de Dados

- **Mensagem:** "Insira senha para o usuário Deploy e Banco de Dados (Não utilizar caracteres especiais)."
- **Explicação:** Define a senha do usuário Deploy, que será criado no servidor e utilizado para hospedar o sistema.

#### 2. Nome da Instância/Empresa

- **Mensagem:** "Informe um nome para a Instância/Empresa (Não utilizar espaços ou caracteres especiais, utilize letras minúsculas)."
- **Explicação:** Define o nome da pasta do projeto e, em instalações locais, também será utilizado na configuração do domínio personalizado.

#### 3. Quantidade de Conexões/WhatsApp

- **Mensagem:** "Informe a Qtde de Conexões/Whats que a instância poderá cadastrar."
- **Explicação:** Define o limite de conexões WhatsApp que poderão ser cadastradas na instalação.

#### 4. Quantidade de Usuários/Atendentes

- **Mensagem:** "Informe a Qtde de Usuários/Atendentes que a instância poderá cadastrar."
- **Explicação:** Define o limite de usuários e atendentes que poderão ser cadastrados. Esse valor poderá ser alterado posteriormente nas configurações, conforme a implementação do sistema.

---

### Seleção do Protocolo

O instalador solicitará a escolha do protocolo de comunicação:

```yaml
🔗 Selecione o protocolo a ser usado:
1) HTTP
2) HTTPS

Digite o número correspondente ao protocolo desejado:
```

- **HTTP:** Recomendado para instalações em redes locais.
- **HTTPS:** Recomendado para instalações com acesso externo, como VPS ou tunelamento Cloudflare.

---

### Configuração de Domínios

Serão solicitados os seguintes domínios:

- **Frontend/Painel:** Endereço utilizado para acessar a interface do sistema.
- **Backend/API:** Endereço utilizado para comunicação com a API.

Em instalações locais, também será solicitado:

- **Domínio Base:** Informe o domínio principal (exemplo: `suamarca.com`).

O instalador poderá gerar automaticamente os subdomínios necessários, como:

- `chat.suamarca.com`
- `api.suamarca.com`

---

### Configuração de Portas

O instalador solicitará as portas utilizadas pelos serviços:

- **Frontend:** Porta de acesso ao painel.
- **Backend:** Porta de comunicação com a API.
- **Redis/Agendamento:** Porta utilizada pelo Redis e pelo agendamento de mensagens (padrão: `6379`).

---

### Configuração de Rede

Para instalações locais ou com tunelamento, poderá ser solicitado o nome da interface de rede.

- **Mensagem:** "Interfaces de rede e seus endereços IP atuais."
- **Explicação:** Selecione ou informe a interface de rede conectada, como `eth0` ou `wlan0`.

---

### Tunelamento Cloudflare

Caso escolha utilizar o tunelamento Cloudflare, serão solicitadas as seguintes informações:

- **Token do túnel Cloudflare:** Token utilizado para autenticar a conexão.
- **Link do Cloudflare:** Link de download necessário para instalação do componente.

Após a configuração, verifique se o túnel está ativo no painel da Cloudflare.

---

### Instalação via Docker

Caso escolha a geração de imagens e arquivos para Docker, o instalador criará os arquivos necessários para implantação.

- O arquivo `docker-compose.yaml` será gerado na pasta `/home/deploy`.
- O arquivo `.env` também estará disponível no mesmo diretório.

<<<<<<< HEAD
Após a geração dos arquivos:

1. Acesse o Portainer.
2. Crie uma nova Stack.
3. Importe o conteúdo do arquivo `docker-compose.yaml`.
4. Configure as variáveis de ambiente utilizando o arquivo `.env`.
5. Inicie a Stack para implantar o sistema.

---

## Projeto Daumzap

Acesse o repositório principal do projeto:
=======
### Primeiro acesso

- Usuário padrão: admin@daumzap.com
- Senha: mudar@123

## Projeto
>>>>>>> cf3283517e9e841a6ff620c61571e345c9bdb664

[Whaticket-Daumzap](https://github.com/doug1043/Whaticket-Daumzap)

## Suporte e Informações

<<<<<<< HEAD
Para mais informações sobre o Daumzap, acesse:

- **Site oficial:** https://daumzap.com.br
- **Instalador:** https://github.com/doug1043/Instalador-Daumzap
- **E-mail:** contato@daumzap.com.br

---

**Daumzap — Gratuito para todos, sem limitações de licença.**
=======
Para mais informações, clique [aqui](https://daumzap.com.br "Daumzap") ou entre em contato por e-mail: contato@daumzap.com.br


>>>>>>> cf3283517e9e841a6ff620c61571e345c9bdb664
