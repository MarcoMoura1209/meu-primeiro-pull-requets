# 🚀 Meu Primeiro Pull Request

Bem-vindo ao nosso primeiro projeto utilizando **Git e GitHub!**

Este repositório faz parte da atividade prática do minicurso **Git & GitHub na Prática**, realizado no Curso Técnico em Informática para Internet.

Nosso objetivo é aprender, na prática, como funciona o versionamento de código e como desenvolvedores podem colaborar em um mesmo projeto.

## 🎯 Objetivo da atividade

Você aprenderá a:

- Clonar um repositório do GitHub.
- Criar e utilizar branches.
- Modificar arquivos de um projeto.
- Registrar alterações utilizando commits.
- Enviar alterações para o GitHub.
- Criar um Pull Request.
- Entender como funciona a colaboração em projetos.

## 🛠️ Pré-requisitos

Antes de começar, você precisará de:

- [Git](https://git-scm.com/) instalado no computador.
- Uma conta no [GitHub](https://github.com/).
- [Visual Studio Code](https://code.visualstudio.com/) ou outro editor de código.
- Acesso ao terminal.

## 📚 Passo a passo

### 1. Clone o repositório

Abra o terminal e execute:

```bash
git clone URL_DO_REPOSITORIO
```

Entre na pasta do projeto:

```bash
cd meu-primeiro-pull-request
```

O comando `git clone` cria uma cópia local do repositório.

### 2. Crie sua própria branch

Antes de realizar alterações, crie uma branch para trabalhar:

```bash
git switch -c feature/seu-nome
```

Exemplo:

```bash
git switch -c feature/moura
```

**Por que utilizar branches?**

Elas permitem que diferentes desenvolvedores trabalhem em funcionalidades separadas sem modificar diretamente a branch principal (`main`).

### 3. Crie sua apresentação

Dentro da pasta `participantes`, crie um arquivo Markdown com seu nome.

Exemplo:

`participantes/seu-nome.md`

Adicione algumas informações sobre você:

```markdown
# Olá, eu sou [Seu Nome]!

- Curso: Informática para Internet
- Linguagem favorita: [Sua linguagem favorita]
- Objetivo: [O que você deseja aprender]
```

Sinta-se à vontade para personalizar sua apresentação!

### 4. Prepare suas alterações

No terminal, execute:

```bash
git status
```

Esse comando permite verificar quais arquivos foram modificados ou adicionados.

Agora, adicione seu arquivo à área de preparação:

```bash
git add participantes/seu-nome.md
```

Verifique novamente:

```bash
git status
```

Seu arquivo deverá aparecer como preparado para o próximo commit.

### 5. Registre suas alterações

Agora vamos criar nosso primeiro commit!

```bash
git commit -m "Adiciona apresentação de [Seu Nome]"
```

O commit registra suas alterações no histórico do repositório.

### 6. Envie sua branch para o GitHub

Execute:

```bash
git push -u origin feature/seu-nome
```

Agora suas alterações estarão disponíveis no GitHub!

### 7. Crie seu primeiro Pull Request

Acesse o repositório no GitHub.

1. Localize a opção **Compare & pull request**.
2. Verifique se sua branch está sendo comparada com a `main`.
3. Adicione um título e uma descrição para suas alterações.
4. Clique em **Create pull request**.

Pronto! Você acabou de criar seu primeiro Pull Request.

### 8. Integração das alterações

Após a revisão do Pull Request pelos responsáveis pelo projeto, suas alterações poderão ser integradas à branch principal utilizando a opção **Merge pull request**.

Isso fará com que sua contribuição passe a fazer parte da versão principal do projeto.

---

## 📖 Resumo dos comandos utilizados

| Comando | Descrição |
|---|---|
| `git clone` | Clona um repositório existente. |
| `git switch -c` | Cria e acessa uma nova branch. |
| `git status` | Verifica o estado dos arquivos. |
| `git add` | Adiciona arquivos à área de preparação. |
| `git commit` | Registra alterações no histórico. |
| `git push` | Envia commits para o repositório remoto. |

## 💡 Dicas importantes

- Utilize nomes claros para suas branches.
- Escreva mensagens de commit que expliquem suas alterações.
- Confira o `git status` antes de realizar um commit.
- Não trabalhe diretamente na branch `main`.
- Revise suas alterações antes de abrir um Pull Request.

## 🏁 Parabéns!

Você concluiu sua primeira experiência com Git e GitHub!

Agora você conhece o fluxo básico utilizado por desenvolvedores para controlar versões e colaborar em projetos de software.

**Continue praticando e explore novas funcionalidades do Git!**

---

*Minicurso Git & GitHub na Prática — Trilhas de Futuro.*