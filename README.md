# Robô de avisos do Keep coletivo

Confere a cada 5 minutos se um colega adicionou uma nota nova da equipe no
[Keep coletivo](https://keep-coletivo.web.app) e manda um aviso (notificação)
para os aparelhos de quem ligou os avisos no site.

- Nota privada nunca gera aviso, e quem escreveu não recebe o próprio aviso.
- Nenhum dado da equipe fica neste repositório. A chave de acesso ao banco e as chaves
  dos avisos ficam nos segredos do GitHub (Settings → Secrets and variables → Actions):
  `FIREBASE_SERVICE_ACCOUNT`, `VAPID_PUBLICA` e `VAPID_PRIVADA`.
- O código do site e as regras do banco ficam no repositório privado `keep-coletivo`
  (cópia deste robô em `ferramentas/avisos/`).

Para rodar na hora: aba **Actions** → **Avisar nota nova** → **Run workflow**.
