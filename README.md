# Ditto: código-fonte (arquivo)

> Repositório de **arquivo**. Guarda o código-fonte do Ditto, um projeto antigo de automação de tarefas repetitivas no navegador, para consulta e para reaproveitar partes dele em projetos novos.

**Status:** arquivado, sem manutenção · **Última revisão registrada:** laudo de testes de 26/11/2026

---

## Sumário

1. [Por que este repositório existe](#por-que-este-repositório-existe)
2. [O que foi o Ditto](#o-que-foi-o-ditto)
3. [Estado do projeto](#estado-do-projeto)
4. [Estrutura do repositório](#estrutura-do-repositório)
5. [Mapa de reaproveitamento](#mapa-de-reaproveitamento)
6. [Stack](#stack)
7. [Como rodar](#como-rodar)
8. [Problemas conhecidos](#problemas-conhecidos)
9. [Segurança](#segurança)
10. [Projetos derivados](#projetos-derivados)
11. [Autor e licença](#autor-e-licença)

---

## Por que este repositório existe

Este repositório serve só para **armazenar** o código. Não é um produto em andamento e não recebe correções ou novas funcionalidades. Ele é a fonte de onde saem peças, como o motor de reparo e o gravador de ações, para novos projetos.

## O que foi o Ditto

O Ditto automatiza qualquer tarefa repetitiva feita com cliques e digitação no navegador, como baixar relatórios de várias lojas, emitir guias em portais de prefeitura ou preencher formulários a partir de uma planilha. Você faz a tarefa uma vez, e ele repete quantas vezes for preciso.

A ideia central é a **escada de reparo**. Quando um site muda e um elemento some, o sistema tenta recuperar sozinho, da camada mais barata para a mais cara:

| Camada | O que faz |
|---|---|
| 1. Seletores salvos | Tenta os endereços gravados do elemento |
| 2. Similaridade | Dá uma nota aos elementos da página comparando com a "impressão digital" gravada |
| 3. LLM + verificação | Pede à IA que escolha entre candidatos e confere se o resultado esperado aconteceu |
| 4. Pessoa | Pede ajuda humana quando nenhuma camada tem confiança |

A IA é chamada uma vez por mudança no site, e as execuções seguintes voltam a ser rápidas.

Um **resumo do que cada parte faz**:
- **Extensão do Chrome** grava cliques, digitação, navegação e downloads.
- **Backend (FastAPI)** guarda os fluxos, analisa as gravações e roda as execuções com Playwright.
- **Painel (React)** lista, roda e acompanha os fluxos e os reparos.

## Estado do projeto

**Feito**
- Gravador na extensão do Chrome
- Execução (replay) com esperas inteligentes, sem `sleep`
- Impressão digital com vários seletores e pontuação por similaridade
- IA para intenções, pós-condições e auto-reparo com verificação
- Execução em lote com CSV/Excel e agendamento
- Painel com histórico, screenshots e taxa de reparo por camada

**Não feito**
- Benchmark com 100 variações de layout, comparando com RPA tradicional
- Grandes volumes (vários workers e lotes acima de 500 linhas)
- Mais lógica nos fluxos (repetir por linha de tabela do site e condições)

**Limites de validação:** o gravador foi testado no Chrome em sites públicos de demonstração, e falta usá-lo em portais de trabalho. A camada de IA foi testada no portal de teste do projeto, e falta medir em sites reais.

A suíte de testes do backend tem 34 arquivos de teste. No laudo de 26/11/2026, 619 de 621 testes passaram (1 falha intermitente e 1 pulado de propósito).

## Estrutura do repositório

```
.
├── backend/                  # API, worker e motor de execução
│   ├── app/
│   │   ├── main.py           # a API
│   │   ├── worker.py         # processo que analisa gravações e roda as execuções
│   │   ├── controllers/  models/  repositories/  schemas/
│   │   ├── core/             # config, database, encryption, rate_limit, security
│   │   └── services/         # serviços; engine/ guarda a escada de reparo
│   ├── alembic/              # migrações do banco
│   ├── tests/                # 34 arquivos de teste, incluindo tests/security/
│   ├── Dockerfile
│   └── requirements.txt, requirements-dev.txt, pyproject.toml
├── frontend/                 # landing page e painel (React + Vite + Tailwind)
│   └── src/features/         # auth, conta, criar-com-ia, dashboard, execucoes, extensao, fluxos, reparos
├── extension/                # gravador do Chrome (Manifest V3)
├── docs/                     # laudo de testes e revisão, em imagem
├── .github/workflows/ci.yml  # lint, segurança, testes e build
├── docker-compose.yml
└── .env.example
```

Cada pasta principal tem um README próprio com mais detalhe: `backend/README.md` e `extension/README.md`.

## Mapa de reaproveitamento

Os módulos mais úteis para projetos novos. As linhas são o tamanho aproximado de cada arquivo.

| Módulo | Caminho | Linhas | Para que serve |
|---|---|---|---|
| Similaridade | `backend/app/services/engine/matcher.py` | 108 | Nota de semelhança entre elementos da página |
| Localizador | `backend/app/services/engine/locator.py` | 89 | Camada 1: procura o elemento pelos seletores gravados, do mais estável ao menos estável |
| Snapshot | `backend/app/services/engine/snapshot.py` | 229 | Captura os elementos da página, base para comparar com a impressão digital |
| Pós-condição | `backend/app/services/engine/postcondition.py` | 277 | Confere se o resultado esperado de um passo aconteceu |
| Trava de segurança | `backend/app/services/engine/safety.py` | 52 | Detecta ações que parecem sem volta |
| Executor | `backend/app/services/engine/executor.py` | 812 | Roda o fluxo passo a passo |
| Sanitizador | `backend/app/services/sanitizer.py` | 299 | Único caminho de saída de dados para a IA, com máscara de dados pessoais |
| Cliente de LLM | `backend/app/services/llm_client.py` | 147 | Chamadas ao modelo de linguagem |
| Agente "Criar com IA" | `backend/app/services/ai_explorer.py` | 897 | Explora o site a partir de um pedido em texto, com travas |
| Fila de trabalho | `backend/app/services/worker_pool.py` | 231 | Linhas de trabalho em paralelo. Com a extensão, cada conta conectada ganha a própria linha e o próprio navegador |
| Agendamento | `backend/app/services/schedule_service.py` | 103 | Tarefas agendadas com cron |
| Lote por planilha | `backend/app/services/batch.py` | 123 | Leitura segura de CSV e Excel |
| Relatórios | `pdf_report.py` e `excel_report.py` (em `services/`) | 88 e 84 | PDF e Excel de cada execução |
| Criptografia | `backend/app/core/encryption.py` | 20 | Fernet com rotação de chave |
| Gravador | `extension/recorder.js` | 900 | Captura cliques, digitação e navegação |
| Executor na extensão | `extension/runner.js` | 530 | Liga o Chrome da pessoa ao worker, para as tarefas rodarem com as contas dela. Só controla as abas abertas pelo Ditto |
| Portal de teste | `backend/tests/fixtures/portal.py` | 581 | Portal falso que muda de layout, para testar o reparo |

Dois cuidados antes de reaproveitar:
- O **painel é 100% JavaScript** (136 arquivos `.js` e `.jsx`, nenhum TypeScript). Levá-lo para um projeto em TypeScript exige conversão.
- O `ai_explorer.py` está **acoplado** ao painel e ao worker, que são usados para pedir uma resposta humana. Antes de reusar, é preciso separá-lo.

## Stack

| Camada | Tecnologias |
|---|---|
| Backend | Python 3.12, FastAPI, Uvicorn, SQLAlchemy 2, Alembic, Pydantic v2, Playwright, openpyxl, croniter, ReportLab |
| Banco de dados | PostgreSQL (psycopg) |
| Painel | React 19, Vite 8, Tailwind CSS 4, React Router 7, lucide-react, oxlint |
| Extensão | Chrome Extension (Manifest V3), JavaScript sem etapa de build |
| Segurança | JWT (PyJWT), bcrypt, Fernet/MultiFernet, rate limiting, proxy de saída |
| IA | API do Groq (opcional: sem chave, o sistema segue com regras e pedidos de ajuda) |
| E-mail | Brevo API |
| Infra | Docker, GitHub Actions, Railway |

## Como rodar

> Os comandos vêm do README original do projeto e **não foram executados de novo** ao arquivar. Podem precisar de ajuste.

**Com Docker**

```bash
cp .env.example .env                  # defina DITTO_DB_PASSWORD e o id da extensão
cp backend/.env.example backend/.env  # preencha JWT_SECRET e FERNET_KEYS
docker compose up --build             # painel em http://localhost:5173
```

O banco do Docker fica na porta `5433`, separado do PostgreSQL do computador, e o worker conversa com a extensão pela porta `8765`.

**Sem Docker**

```bash
# Backend
cd backend
python -m venv .venv
source .venv/bin/activate             # Windows: .venv\Scripts\activate
python -m pip install -r requirements-dev.txt
python -m playwright install chromium
cp .env.example .env                  # preencha os valores
createdb -U postgres ditto
python -m alembic upgrade head

# Dois processos, cada um em um terminal
python -m uvicorn app.main:app --reload   # API em http://localhost:8000/docs
python -m app.worker                      # analisa gravações e roda execuções

# Painel
cd frontend
npm install
npm run dev                               # http://localhost:5173
```

Para gravar, carregue a extensão no Chrome: em `chrome://extensions`, ligue o **Modo do desenvolvedor**, clique em **Carregar sem compactação** e escolha a pasta `extension/`.

## Problemas conhecidos

O laudo de 26/11/2026 está em [`docs/laudo-2026-11-26.png`](docs/laudo-2026-11-26.png), e uma revisão anterior em [`docs/revisao-2026-11-20.png`](docs/revisao-2026-11-20.png). O laudo **só aponta os problemas, nada foi corrigido**.

| Item | Gravidade | Resumo |
|---|---|---|
| C1 | Crítico | A senha do banco local foi enviada ao GitHub dentro de `.vscode/settings.json`. Trocar a senha do PostgreSQL local |
| A1 | Alto | Tarefas ficam até 5 vezes mais lentas em sites que mantêm conexão aberta (Google, Gmail), porque o executor espera a rede ficar ociosa. Em `executor.py` |
| A2 | Alto | Pedido à IA ficava preso na fila quando a extensão estava ligada a outra conta |
| M1 | Médio | Com o worker longe do Chrome, cada passo atravessa a rede várias vezes e a tarefa fica mais lenta |
| M2 | Médio | O Groq recusou pedidos por limite de tokens no plano gratuito |
| M3 | Médio | Token criado no mesmo milissegundo de "sair de todas as sessões" continua válido. Em `core/security.py` |
| B1 | Baixo | Seis avisos do bandit que não são problemas reais |
| B2 | Baixo | A suíte de testes leva cerca de 17 minutos |

## Segurança

- **Nunca** versionar `.env`, `.vscode/settings.json` ou qualquer arquivo com senha. O `.gitignore` já cobre `.env*` (exceto `.env.example`), `.vscode/*`, chaves e credenciais.
- Se a senha do item C1 for usada em qualquer outro lugar, **troque-a**.
- Antes de tornar este repositório público, rode uma varredura de segredos no histórico completo (por exemplo com `gitleaks`).
- Os valores em `.env.example`, no `ci.yml` e nos testes devem ser só de exemplo ou de uso descartável.

**Uso responsável:** o Ditto foi feito para automatizar o seu próprio trabalho, respeitando os termos de uso dos sistemas acessados. Ele não tenta contornar CAPTCHA, pede confirmação humana em ações sem volta (pagar, enviar, confirmar) e não envia senhas ao modelo de linguagem.

## Projetos derivados

- **Benchmark** (em desenvolvimento): testes de interface que se consertam sozinhos, usando o motor de reparo daqui. `[link do repositório]`

## Autor e licença

Feito por **Iarley Marques** · [LinkedIn](https://www.linkedin.com/in/iarley-marques23) · [GitHub](https://github.com/iarleymarques55-design)

**Licença:** MIT, conforme o README original do projeto. Confirme se o arquivo `LICENSE` está no repositório, porque a pasta de código enviada não tinha um.
