# Dia 1 na PortSwigger Web Security Academy — Access Control

**Autor:** Jorge Henrique Moreira e Silva
**Data:** 7 de dezembro de 2026
**Trilha:** Web Security Academy — Access control vulnerabilities (Apprentice)
**Resultado:** 5 de 5 labs concluídos no primeiro dia

Comecei hoje um plano de estudos gratuito de 30/60/90 dias para transformar conhecimento prático em prova pública. O primeiro tema foi controle de acesso — a classe de falha por trás de boa parte dos achados em bug bounty web e API: IDOR, BOLA, escalação de privilégio e painéis administrativos expostos.

Abaixo, o registro de cada lab em três linhas: a falha, como explorei no ambiente do laboratório e como corrigir.

---

## 1. Unprotected admin functionality

- **Falha:** painel administrativo sem autenticação, apenas escondido; o caminho estava vazado no `robots.txt`.
- **Como explorei:** li o `robots.txt`, acessei o caminho listado no `Disallow` e entrei no painel sem login.
- **Como corrigir:** exigir autenticação e conferir permissão de administrador no servidor em toda requisição. Esconder URL não é controle de acesso.

## 2. Unprotected admin functionality with unpredictable URL

- **Falha:** painel sem autenticação com caminho "imprevisível", mas o link estava no código-fonte da página, escondido por JavaScript no navegador.
- **Como explorei:** li o fonte, encontrei o caminho no script que só mostra o link para administradores e acessei direto.
- **Como corrigir:** a decisão de quem é administrador tem que ser do servidor. Esconder link no cliente não protege nada — o código roda na máquina do visitante.

## 3. User role controlled by request parameter

- **Falha:** o papel de administrador era controlado por um cookie editável no navegador (`Admin=false`).
- **Como explorei:** loguei como usuário comum, alterei o valor do cookie para `true` nas ferramentas do navegador e acessei o painel.
- **Como corrigir:** guardar o papel na sessão do servidor e conferir a cada pedido. Nunca aceitar a palavra do cliente sobre quem ele é.

## 4. User ID controlled by request parameter, with unpredictable user IDs

- **Falha:** a página de conta confiava no identificador presente no endereço, sem conferir se a conta pertencia ao usuário logado (IDOR / escalação horizontal).
- **Como explorei:** o identificador "imprevisível" de outro usuário estava exposto no link do autor de um post; troquei pelo meu no parâmetro da conta e acessei os dados dele.
- **Como corrigir:** conferir posse no servidor em toda requisição. Identificador difícil de adivinhar não é controle de acesso, porque identificadores vazam.

## 5. User ID controlled by request parameter with password disclosure

- **Falha:** o mesmo IDOR da página de conta, agravado pelo fato de a página trazer a senha atual do usuário preenchida em campo mascarado.
- **Como explorei:** acessei a página de conta do administrador trocando o parâmetro de usuário e recuperei a credencial exposta na resposta.
- **Como corrigir:** nunca enviar a senha atual para o navegador — nem mascarada. Senha se guarda com hash forte no servidor e não volta para o cliente em nenhuma hipótese; somado a isso, conferir posse e permissão em toda requisição.

---

## O padrão por trás dos cinco

Os cinco labs são a mesma lição com roupas diferentes: **o servidor confiou no cliente**. Confiou que ninguém acharia o caminho, que o link escondido bastava, que o cookie dizia a verdade, que o identificador no endereço era do dono da conta.

Controle de acesso de verdade é decisão do servidor, conferida em toda requisição, para todo objeto e toda função: quem é você, o que você pode ver, o que você pode fazer. Todo o resto — URL secreta, link oculto, GUID longo, campo mascarado — é decoração.

## Próximos passos

- Business logic e API testing na PortSwigger, na sequência do plano
- Fortinet NSE 1–2 (credenciais gratuitas)
- Writeups curtos por tema, sempre com falha, exploração em laboratório e correção

*Todos os testes foram feitos nos laboratórios oficiais da PortSwigger Web Security Academy, ambientes criados para esse fim.*
