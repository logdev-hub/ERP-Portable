# ERP-Portable

> **Tema:** IA e Tecnologia · [👤 Perfil de Leandro Pereira](https://github.com/logdev-hub)

Um projeto inovador que implementa o **Dolibarr ERP CRM** de forma portátil, permitindo executar um sistema completo de gestão empresarial diretamente de um pendrive ou computador sem necessidade de instalação tradicional.

## 📋 Índice

- [O que é Dolibarr?](#o-que-é-dolibarr)
- [O que é UniServerZ?](#o-que-é-uniserverz)
- [Características do Projeto](#características-do-projeto)
- [Requisitos de Sistema](#requisitos-de-sistema)
- [Guia de Instalação](#guia-de-instalação)
- [Configuração do Banco de Dados](#configuração-do-banco-de-dados)
- [Acessando o Dolibarr](#acessando-o-dolibarr)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Projetos Relacionados](#projetos-relacionados)
- [Suporte e Documentação](#suporte-e-documentação)
- [Licença](#licença)

---

## 🤔 O que é Dolibarr?

**Dolibarr** é uma suite **open-source** e **modular** de ERP (Enterprise Resource Planning) e CRM (Customer Relationship Management) projetada para empresas de qualquer tamanho, fundações e freelancers.

### Principais Características do Dolibarr:

- **Modular**: Ative apenas as funcionalidades que você necessita
- **Open Source**: Código-aberto sob a licença GNU GPL v3
- **Multiplataforma**: Funciona em Windows, Linux e macOS
- **Web-Based**: Acesse via navegador de qualquer dispositivo
- **Fácil de Usar**: Interface intuitiva e amigável
- **Altamente Customizável**: Personalize conforme suas necessidades

### Módulos Principais:

| Módulo | Descrição |
|--------|-----------|
| **CRM** | Gerenciamento de clientes, prospects e fornecedores |
| **Vendas** | Cotações, pedidos e acompanhamento de vendas |
| **Compras** | Gestão de compras e fornecedores |
| **Faturamento** | Emissão de notas fiscais e recibos |
| **Estoque** | Controle de inventário e armazém |
| **Contabilidade** | Gestão financeira e relatórios contábeis |
| **Projetos** | Gestão de projetos e tarefas |
| **RH** | Gerenciamento de recursos humanos |
| **Point of Sale** | Sistema de ponto de venda |
| **Documentos** | Gestão eletrônica de documentos (DMS/EDM) |

Para saber mais, visite: [Dolibarr Official Website](https://www.dolibarr.org)

---

## 🖥️ O que é UniServerZ?

**UniServerZ** (Uniform Server Zero) é um servidor **portátil WAMP** (Windows Apache MySQL PHP) totalmente open-source que permite executar aplicações web sem necessidade de instalação no sistema operacional.

### Características Principais do UniServerZ:

- **Portátil**: Execute diretamente de um pendrive ou qualquer pasta
- **Sem Instalação**: Não modifica o registro do Windows
- **Leve**: Perfeito para executar em recursos limitados
- **Completo**: Inclui Apache, MySQL, PHP e PhpMyAdmin pré-configurados
- **Fácil Controle**: Interface UniController para gerenciamento dos serviços
- **Multiusos**: Perfeito para desenvolvimento, testes e produção leve

### Componentes Inclusos:

- **Apache Server**: Servidor web robusto e confiável
- **MySQL Database**: Banco de dados relacional poderoso
- **PHP**: Engine de processamento de scripts server-side
- **PhpMyAdmin**: Interface gráfica para gerenciar MySQL
- **UniController**: Painel de controle centralizado

Para saber mais, visite: [Uniform Server Documentation](https://doc.uniformserver.com/)

---

## ✨ Características do Projeto

Este projeto combina o poder do **Dolibarr** com a portabilidade do **UniServerZ** para oferecer:

✅ **Portabilidade Total**: Leve o seu ERP em um pendrive  
✅ **Sem Dependências Externas**: Tudo funciona offline ou em rede local  
✅ **Segurança**: Controle total sobre dados e banco de dados  
✅ **Escalabilidade**: Funciona em rede local para múltiplos usuários  
✅ **Fácil Compartilhamento**: Distribua entre máquinas de forma simples  
✅ **Ambiente de Testes**: Perfeito para treinamento e demonstrações  

---

## 🔧 Requisitos de Sistema

### Hardware Mínimo:

- **Processador**: Intel Pentium 4 ou equivalente (mínimo)
- **RAM**: 512 MB (recomendado 2 GB ou mais)
- **Espaço em Disco**: 500 MB para instalação + espaço para dados
- **Pendrive**: 2 GB ou mais (recomendado para portabilidade)

### Software Necessário:

- **Windows**: XP SP3, Vista, 7, 8, 10, 11 ou posterior
- **Navegador Web**: Chrome, Firefox, Edge ou qualquer navegador moderno
- **Nível de Permissão**: Permissão de usuário (não requer admin em alguns casos)

---

## 📥 Guia de Instalação

### Passo 1: Download do Projeto

1. Visite o repositório: [GitHub - ERP-Portable](https://github.com/logdev-hub/ERP-Portable)
2. Clique em **"Code"** e selecione **"Download ZIP"**
3. Extraia o arquivo em um local de sua escolha:
   - Para **Pendrive**: Extraia diretamente na raiz do pendrive
   - Para **Computador**: Extraia em um local como `C:\ERP-Portable` ou `D:\ERP-Portable`

![Download do Projeto](./001.png)

### Passo 2: Estrutura de Pastas

Após extrair, você terá uma estrutura similar a:

```
C:\ERP-Portable\
├── UniServerZ\
│   ├── core\
│   ├── docs\
│   ├── home\
│   ├── www\
│   ├── ssl\
│   ├── logs\
│   ├── UniController.exe
│   ├── htpasswd
│   └── ...
├── README.md
└── [outros arquivos]
```

---

## ⚙️ Configuração do Banco de Dados

### Passo 3: Iniciar o UniController

1. **Abra o UniController.exe** localizado na pasta `UniServerZ`
2. Você verá a tela principal com opções para iniciar os serviços

![UniController Interface](./003.png)

### Passo 4: Iniciar os Serviços

Na janela do UniController:

1. Clique em **"Start Apache"** (botão à direita se mostrará verde quando iniciado)
2. Clique em **"Start MySQL"** (botão à direita se mostrará verde quando iniciado)

![Serviços Iniciados](./004.png)

Aguarde alguns segundos para que os serviços iniciem completamente.

### Passo 5: Configurar Senha do MySQL Root

**Importante**: A senha padrão do root MySQL é "root". Você deve alterá-la na primeira execução.

1. No UniController, clique em **"MySQL Utilities"** → **"MySQL Console"**
2. Uma janela de comando será aberta solicitando a senha do root (padrão: **root**)
3. Se solicitado para alterar a senha, escolha uma senha segura

**Primeira Vez - Alterando Senha Root:**

1. Na janela do UniController, acesse a aba **"MySQL"**
2. Clique em **"MySQL Console"** (você pode precisar clicar em "opt2" ou similares)
3. Uma caixa de diálogo aparecerá pedindo para **"Enter new MySQL root password or press cancel"**
4. Digite uma nova senha (recomendamos usar: **root** ou outra de sua escolha, mas **anote bem**)

![Configuração de Senha MySQL](./002.png)

5. Confirme clicando **OK**
6. A mensagem **"MySQL root password changed"** aparecerá

![Confirmação de Alteração](./003.png)

---

## 🚀 Acessando o Dolibarr

### Passo 6: Abrir o Navegador

Após iniciar os serviços:

1. Abra seu navegador web (Chrome, Firefox, Edge, etc.)
2. Digite na barra de endereço: **`http://localhost`** ou **`http://127.0.0.1`**

### Passo 7: Login no Dolibarr

Você verá a tela de login do Dolibarr v22.0.2

![Tela de Login](./005.png)

**Credenciais Padrão:**

| Campo | Valor |
|-------|-------|
| **Usuário** | `admin` |
| **Senha** | `Sen@c2025` |

Digite as credenciais e clique em **"INICIAR SESSÃO"** (ou "START SESSION" em inglês).

### Passo 8: Acesso ao Sistema

Após o login bem-sucedido, você terá acesso completo ao Dolibarr com todos os módulos e funcionalidades disponíveis.

---

## 📁 Estrutura do Projeto

```
ERP-Portable/
│
├── UniServerZ/                    # Servidor portátil WAMP
│   ├── UniController.exe          # Interface de controle
│   ├── core/                      # Arquivos do core do servidor
│   ├── home/                      # Diretório home padrão
│   ├── www/                       # Raiz dos arquivos web (Dolibarr fica aqui)
│   ├── ssl/                       # Certificados SSL/HTTPS
│   ├── htpasswd                   # Autenticação HTTP
│   ├── logs/                      # Arquivos de log
│   └── utils/                     # Utilitários do servidor
│
├── README.md                      # Este arquivo
└── docs/                          # Documentação adicional (se houver)
```

---

## 🔗 Projetos Relacionados

Este projeto utiliza os seguintes componentes open-source:

### Dolibarr ERP CRM
- **GitHub**: [Dolibarr/dolibarr](https://github.com/Dolibarr/dolibarr)
- **Website**: [dolibarr.org](https://www.dolibarr.org)
- **Versão Utilizada**: 22.0.2
- **Licença**: GNU General Public License v3 (GPLv3)

### Uniform Server Zero
- **Website**: [uniformserver.com](https://www.uniformserver.com)
- **Documentação**: [doc.uniformserver.com](https://doc.uniformserver.com/)
- **GitHub**: [uniformserver/uniformserver](https://github.com/uniformserver/uniformserver)
- **Licença**: GNU General Public License (open-source)

### Componentes Inclusos no UniServerZ:

- **Apache HTTP Server**: [apache.org](https://www.apache.org)
- **MySQL Database**: [mysql.com](https://www.mysql.com)
- **PHP**: [php.net](https://www.php.net)
- **PhpMyAdmin**: [phpmyadmin.net](https://www.phpmyadmin.net)

---

## 🆘 Suporte e Documentação

### Documentação Oficial:

- **Dolibarr Wiki**: [wiki.dolibarr.org](https://wiki.dolibarr.org)
- **Dolibarr Fórum**: [forum.dolibarr.org](https://forum.dolibarr.org)
- **UniServer Documentação**: [doc.uniformserver.com](https://doc.uniformserver.com/)

### Troubleshooting Comum:

**Problema**: Serviços não iniciam
- Verifique se as portas 80 e 3306 não estão em uso por outro programa
- Tente reiniciar o UniController
- Verifique o arquivo de log em `logs/`

**Problema**: Esqueceu a senha do Dolibarr admin
- Acesse o MySQL Console e redefina a senha do usuário na tabela `llx_user`

**Problema**: Performance lenta
- Verifique se o antivírus não está bloqueando operações de disco
- Reduza o número de usuários simultâneos
- Aumente a RAM do computador

### Suporte Comunitário:

Para dúvidas específicas sobre:
- **Dolibarr**: Visite [forum.dolibarr.org](https://forum.dolibarr.org)
- **UniServer**: Visite [uniformserver.com](https://www.uniformserver.com)

---

## 📝 Notas Importantes

⚠️ **Backup Regular**: Faça backup periódico do banco de dados e dados do Dolibarr  
⚠️ **Senhas**: Altere as senhas padrão imediatamente após a primeira execução  
⚠️ **Firewalls**: Se usando em rede, configure o firewall para permitir as portas necessárias  
⚠️ **Atualizações**: Consulte o site oficial do Dolibarr para atualizações de segurança  

---

## 🤝 Contribuindo

Se encontrou bugs, tem sugestões ou deseja contribuir:

1. Faça um fork do repositório
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

---

## 📄 Licença

Este projeto utiliza:

- **Dolibarr**: Licenciado sob [GNU General Public License v3](https://www.gnu.org/licenses/gpl-3.0.html)
- **Uniform Server**: Licenciado sob [GNU General Public License](https://www.gnu.org/licenses/)
- **Apache, MySQL, PHP**: Respectivas licenças open-source

Como resultado, este projeto também é distribuído sob a **GNU General Public License v3**.

Você é livre para usar, copiar, modificar e distribuir este projeto, desde que mantenha a mesma licença.

---

## 👨‍💻 Autor

Desenvolvido como projeto de educação em tecnologia e gestão empresarial.

**Repositório**: [github.com/logdev-hub/ERP-Portable](https://github.com/logdev-hub/ERP-Portable)

---

## 📞 Contato e Suporte

Para dúvidas específicas sobre este projeto, visite:

- Issues no GitHub: [github.com/logdev-hub/ERP-Portable/issues](https://github.com/logdev-hub/ERP-Portable/issues)
- Documentação Dolibarr: [wiki.dolibarr.org](https://wiki.dolibarr.org)
- Fórum Dolibarr: [forum.dolibarr.org](https://forum.dolibarr.org)

---

**Última atualização**: Novembro de 2025

**Versões incluídas**:
- Dolibarr ERP CRM: 22.0.2
- Uniform Server Zero: XV

---

## Changelog

### v1.0 - Lançamento Inicial
- Integração do Dolibarr 22.0.2 com UniServerZ
- Configuração portátil completa
- Documentação abrangente
- Suporte a múltiplos usuários em rede local
