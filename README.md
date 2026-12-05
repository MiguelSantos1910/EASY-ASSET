# Easy Asset — Gestão de laboratórios e ativos

Sistema de gestão de laboratórios e ativos do **Projeto Integrador IV** (Tecnologia em Análise e Desenvolvimento de Sistemas, SENAI "Roberto Mange"), feito para a demanda SAGA SENAI de Inovação 2026/01 6.02 19 (W K Soluções Industriais Ltda.).

Cada equipamento recebe um **QR Code** que não muda. O **painel web** administra ativos, ordens de manutenção, relatórios, usuários e backup; o **app Android** lê o QR no laboratório, mostra os dados e o **modelo 3D do ativo sobre a câmera (Realidade Aumentada)** e registra chamados. Os dois usam a mesma **API**, que concentra os dados, a autenticação, as permissões e as regras de negócio.

## Estrutura do repositório

```text
EASY-ASSET/
├── backend/     API REST — Python, Django e Django REST Framework
├── frontend/    Painel web — Vue 3, Vite, Pinia e Tailwind CSS
│   └── docs/        relatório técnico, manual de uso, apresentação e evidências
├── mobile/      App Android — Flutter, com leitura de QR e modelo 3D
│   └── docs/        evidências do app e da Realidade Aumentada
└── .github/workflows/   testes do back-end e build do painel (GitHub Actions)
```

| Parte | Documentação | Publicado em |
|---|---|---|
| API | [backend/README.md](backend/README.md) | <https://miguel1910.pythonanywhere.com/api/> |
| Painel web | [frontend/README.md](frontend/README.md) | <https://projeto-integrador-frontend-beryl.vercel.app/> |
| App Android | [mobile/README.md](mobile/README.md) | APK na release [`v1.0.1`](https://github.com/MiguelSantos1910/EASY-ASSET/releases/tag/v1.0.1) |

## Documentos da entrega

| Documento | Onde |
|---|---|
| Documentação do MVP (abertura, pesquisa, requisitos, backlog, riscos, Canvas, decisões) | [frontend/docs/MVP.pdf](frontend/docs/MVP.pdf) |
| Relatório técnico (arquitetura, dados, API, segurança, testes) | [frontend/docs/relatorio-tecnico.md](frontend/docs/relatorio-tecnico.md) |
| Manual de uso (painel e app) | [frontend/docs/manual-de-uso.md](frontend/docs/manual-de-uso.md) |
| Apresentação (problema, Canvas, viabilidade) | [frontend/docs/apresentacao/Easy_Asset_Apresentacao.pdf](frontend/docs/apresentacao/Easy_Asset_Apresentacao.pdf) |
| Pitch em vídeo (3 min 36 s) | [frontend/docs/apresentacao/Easy_Asset_Pitch.mp4](frontend/docs/apresentacao/Easy_Asset_Pitch.mp4) |
| Índice das entregas do plano de ensino | [frontend/docs/README.md](frontend/docs/README.md) |
| Riscos, ameaças, LGPD e política de segurança | [backend/docs/seguranca.md](backend/docs/seguranca.md) |
| Backup e restauração | [backend/docs/backup.md](backend/docs/backup.md) |
| Publicação (PythonAnywhere e Vercel) | [backend/docs/deploy.md](backend/docs/deploy.md) |
| Evidências do painel, da API e da segurança | [frontend/docs/evidencias/](frontend/docs/evidencias/README.md) |
| Evidências do app e da Realidade Aumentada | [mobile/docs/evidencias/](mobile/docs/evidencias/README.md) |

## Executando localmente

```bash
git clone https://github.com/MiguelSantos1910/EASY-ASSET.git
cd EASY-ASSET
```

1. **API:** em `backend/`, crie o ambiente virtual, instale o `requirements.txt`, rode `python manage.py migrate` e `python manage.py runserver 0.0.0.0:8000`. Detalhes em [backend/README.md](backend/README.md#executando-localmente).
2. **Painel:** em `frontend/`, rode `npm install` e `npm run dev`, com `VITE_APP_API_URL` apontando para a API. Detalhes em [frontend/README.md](frontend/README.md#executando-localmente).
3. **App:** em `mobile/`, rode `flutter pub get` e `flutter run --dart-define=API_URL=http://10.0.2.2:8000/api` (emulador) ou com o IP do computador (celular). Detalhes em [mobile/README.md](mobile/README.md#executando-o-app).

## Histórico

Este repositório reúne três repositórios desenvolvidos em paralelo durante o semestre (`ProjetoIntegrador_Backend`, `ProjetoIntegrador_Frontend` e `ProjetoIntegrador_Mobile`), **com o histórico completo de commits de cada um**, agora nas pastas `backend/`, `frontend/` e `mobile/`. Os commits mantêm os autores e as datas originais.

**Equipe:** Miguel Santos, Lucilando Souza e Guilherme Bibiano.
