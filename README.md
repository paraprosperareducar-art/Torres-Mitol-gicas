# Torres Mitológicas — Railway
1. Extraia o ZIP e envie todos os arquivos para a raiz de um repositório GitHub, incluindo a pasta public, Dockerfile e railway.json.
2. No Railway, escolha New Project > Deploy from GitHub repo e selecione o repositório.
3. Aguarde o deploy. Em Settings > Networking > Public Networking, escolha Generate Domain.
4. Compartilhe o domínio com os alunos. Não é necessário configurar PORT manualmente.
O Dockerfile usa Node.js 22 e o servidor escuta em 0.0.0.0 na porta fornecida pelo Railway. Mantenha uma única réplica: salas são armazenadas em memória e desaparecem ao reiniciar.
Teste local: npm start e http://localhost:3000. Health check: /health.
