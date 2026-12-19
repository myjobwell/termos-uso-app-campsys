# Documentos legais — sysEventos

Os aplicativos **Agentes da Salvação, Santuário, Fortes na Palavra e Campsys** usam os mesmos documentos.

Site estático com Termos de Uso, Política de Privacidade e instruções para encerramento de acesso e exclusão de dados. Foi preparado para hospedagem gratuita no GitHub Pages, sem etapa de compilação.

## Antes de publicar

Confirme estes dados em todas as páginas:

- responsável: **sysEventos Tecnologia e Inovação LTDA**;
- CNPJ: **64.286.395/0001-13**;
- contato: **myjobwell@gmail.com**;
- foro e endereço geral: **Rio Branco, Acre**;
- última atualização: **19 de dezembro de 2026**.

Confirme se as práticas descritas correspondem às versões de cada aplicativo e aos serviços de cada evento. Revise a política sempre que adicionar analytics, anúncios, pagamentos, criação de conta, formulários, permissões do aparelho ou novos prestadores.

## Publicar no GitHub Pages

1. Crie no GitHub um repositório público, por exemplo `termos-uso-app-campsys`.
2. Dentro desta pasta, inicialize o Git e envie os arquivos:

   ```bash
   git init
   git add .
   git commit -m "Publica documentos legais dos aplicativos da sysEventos"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/termos-uso-app-campsys.git
   git push -u origin main
   ```

3. No GitHub, abra **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**.
5. Selecione a branch **main**, pasta **/(root)** e clique em **Save**.

Após alguns minutos, os links terão este formato:

- página inicial: `https://SEU-USUARIO.github.io/termos-uso-app-campsys/`
- Política de Privacidade: `https://SEU-USUARIO.github.io/termos-uso-app-campsys/privacy.html`
- Termos de Uso: `https://SEU-USUARIO.github.io/termos-uso-app-campsys/terms.html`
- encerramento/exclusão: `https://SEU-USUARIO.github.io/termos-uso-app-campsys/account-deletion.html`

Use o link `privacy.html` no campo de Política de Privacidade da Google Play e App Store. Se a loja solicitar uma URL externa de exclusão, use `account-deletion.html`.

## Estrutura

```text
.
├── index.html
├── terms.html
├── privacy.html
├── account-deletion.html
├── 404.html
├── assets/
│   ├── styles.css
│   └── site.js
├── .nojekyll
└── robots.txt
```

## Teste local

Não é obrigatório instalar dependências. Para conferir os links em um servidor local:

```bash
python3 -m http.server 8080
```

Abra `http://localhost:8080`.

> Este material é um modelo informativo para os quatro aplicativos e não substitui revisão jurídica profissional nem a conferência das práticas reais do servidor.
