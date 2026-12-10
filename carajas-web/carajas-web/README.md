# Carajás Web

Site da agência Carajás Web: uma página única (`index.html`), sem nada para instalar. Basta abrir o arquivo no navegador.

Contatos já preenchidos no site:

- WhatsApp: (24) 98888-1090
- Instagram: @carajaswebb__

Se algo mudar, procure `5524988881090` e `carajaswebb__` dentro do `index.html` e troque. Apague também, na lista de serviços, o que a agência não oferece.

## Como colocar no GitHub

1. Crie uma conta em github.com, se ainda não tiver.
2. Clique em **New repository**, dê o nome `carajas-web` e marque **Public**.
3. Na página do repositório, clique em **uploading an existing file** e arraste os arquivos desta pasta (`index.html`, `logo-horizontal.png`, `logo-redondo.png`, `README.md`, `.gitignore`).
4. Clique em **Commit changes**.

## Como publicar o site de graça (GitHub Pages)

1. No repositório, abra **Settings** e depois **Pages**.
2. Em **Branch**, escolha `main` e a pasta `/ (root)`, e clique em **Save**.
3. Depois de um ou dois minutos, o endereço aparece nessa mesma tela, no formato `https://seu-usuario.github.io/carajas-web/`.

Para usar um domínio próprio, o campo **Custom domain** nessa mesma tela é o lugar.

## Organização dos projetos da agência

Sugestão para não se perder quando tiver vários clientes:

- **Um repositório por cliente**, com nome padronizado: `cliente-nome-do-cliente`. Exemplo: `cliente-padaria-central`.
- **Repositórios privados** para clientes. Deixe público só o que você quer mostrar, como o site da própria agência.
- **Branch `main`** é o que está no ar. Para mudanças maiores, crie uma branch (`nova-pagina-contato`) e só junte à `main` depois de revisar.
- **Mensagens de commit** curtas e no imperativo: `Adiciona seção de preços`, `Corrige o botão do WhatsApp`.
- **Cada repositório tem um README** com: o que é o projeto, quem é o cliente, onde está hospedado, onde fica o domínio e quem tem as senhas (sem escrever as senhas ali).
- **Nunca suba senhas, chaves ou dados de clientes.** O arquivo `.gitignore` já ignora o `.env`.

## Checklist de um projeto novo

- [ ] Briefing conversado e proposta aprovada
- [ ] Repositório criado (privado) com o README preenchido
- [ ] Design aprovado pelo cliente
- [ ] Site publicado e testado no celular
- [ ] Domínio apontado e e-mail do cliente funcionando
- [ ] Acessos entregues ao cliente
