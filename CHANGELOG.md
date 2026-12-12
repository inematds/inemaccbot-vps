# CHANGELOG

Versão em `VERSION`, formato `X.XX.YY`.

## 0.1.0 — 12/12/2026
- Primeira versão: `instalar.sh`, comando `inema`, gerador de unidades systemd (`libexec/inema-gerar`) e substitutos
  para o que a VPS não tem. Base: `inemaccbot-vps-docker` 1.2.4.
- **Testado** num Ubuntu 24.04 limpo (contêiner com systemd, arm64, teto de 8 GB):
  - `instalar.sh` do zero: saída 0 na primeira tentativa, 15 projetos clonados, 20 substituições, nenhum clone alterado;
  - substitutos valem só dentro dos serviços; `systemd-run` dos motores mantém o filho no mesmo ambiente e na mesma slice;
  - 31 linhas de horário viraram 31 timers, com dia e hora conferidos na lista gerada; `rtex-producao` e `clima-publicacoes` executados (o segundo exige `X3=1`);
  - com vídeos, transcrição, fila e painel ligados, as portas 8202, 8090 e 7871 só em `127.0.0.1`;
  - bot com token inválido: sobe, recupera a fila, recebe 401 do Telegram e tenta de novo a cada 30 s;
  - render HyperFrames 0.8.77 de 2 s, 1280×720, 50 quadros, dentro do serviço;
  - reinício da máquina: todos os serviços voltaram.
- **Corrigido depois da revisão e testado de novo** (2ª instalação por cima da 1ª, `.env` e logins preservados): atalhos das
  IAs, pacotes do Python do sistema, `cardshorts`, efeitos sonoros (mixagem do `som_viral.py` gerou o vídeo com som),
  envio pelo bot da instalação (ensaio), `exec` com o ambiente do motor, recusa com trabalho em andamento.
- **Não testado:** VPS x86-64, logins reais (Codex, Claude, HeyGen, Groq), token válido do Telegram, avatar e vídeo completo.
