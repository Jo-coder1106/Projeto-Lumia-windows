# LumIA Java para Windows

Versão de referência: **LumIA Java v0.6 Revisado**. Este repositório contém o aplicativo desktop em Java Swing para Windows.  
🌐 **Versão Web:** [Jo-coder1106/Lumia-Web](https://github.com/Jo-coder1106/Lumia-Web)

## Como executar (Modo Demonstração)

1. Baixe o pacote `LumIA-Windows-v0.6.1-x64.zip` na aba **Releases** (ou em **Actions → Build LumIA Windows EXE → Artifacts**).
2. Extraia o ZIP completo em uma pasta de sua preferência.
3. Abra `LumIA-Servidor-Demo.exe` e aguarde a inicialização do servidor local (banco H2 com dados fictícios em `demo-data`).
4. Abra `LumIA.exe`.

### Contas de Teste (já inclusas no pacote demo)

| Perfil | Usuário / Login | Senha |
|---|---|---|
| **Professor** | `professor@lumia.com` *(ajuste se o login do Java for diferente)* | `123456` |
| **Aluno** | `aluno@lumia.com` *(ajuste se o login do Java for diferente)* | `123456` |

> **Nota sobre a IA (Gemini) e Banco de Dados:** Por segurança, o pacote não incorpora a chave privada da API do Gemini. O modo demonstração utiliza o banco local H2 apenas para testes (não insira dados reais). Para rodar com **MariaDB** e ativar a integração completa com o Gemini, configure as variáveis de ambiente conforme detalhado em `LEIA-ME.md`.

## Gerar executáveis Windows (CI/CD)

O workflow **Build LumIA Windows EXE** (GitHub Actions) compila o projeto com **JDK 17** e empacota:
- `LumIA.exe`: cliente desktop em Java Swing.
- `LumIA-Servidor-Demo.exe`: servidor local embarcado com banco H2.

Ao criar uma tag (ex.: `v0.6.1`), o workflow publica automaticamente o arquivo `LumIA-Windows-v0.6.1-x64.zip` na aba **Releases**.
