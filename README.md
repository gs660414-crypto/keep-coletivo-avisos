# Robô de avisos do Keep coletivo

Confere a cada 5 minutos se um colega adicionou uma nota nova da equipe no
[Keep coletivo](https://keep-coletivo.web.app) e manda um aviso (notificação)
para os aparelhos de quem ligou os avisos no site.

- Nota privada nunca gera aviso, e quem escreveu não recebe o próprio aviso.
- Nenhum dado da equipe fica neste repositório. A chave de acesso ao banco fica no segredo
  `FIREBASE_SERVICE_ACCOUNT` do GitHub (Settings → Secrets and variables → Actions).
  O par de chaves dos avisos é criado pelo robô na primeira vez e fica guardado no banco.
- O código do site e as regras do banco ficam no repositório privado `keep-coletivo`
  (cópia deste robô em `ferramentas/avisos/`).

Para rodar na hora: aba **Actions** → **Avisar nota nova** → **Run workflow**.
