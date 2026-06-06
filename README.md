# Flowly — Reconhecimento Facial (IoT)

Módulo de **verificação facial opcional** para o [Flowly 2.0](https://github.com/FATEC-Mobile-Group/flowly-2.0): microserviço Python (DeepFace) + integração aditiva na API, web e mobile.

Desenvolvido como trabalho de grupo (FATEC Jahu / DSM). Este repositório contém **somente** os arquivos necessários para a feature facial — não substitui o projeto Flowly completo.

---

## O que há neste repositório

| Pasta | Conteúdo |
|-------|----------|
| `flowly_iot_face/` | Microserviço Python (porta **5001**) |
| `flowly_api/` | Rotas, controllers, models e ajustes mínimos no login |
| `flowly_frontend/` | Componentes de câmera, login e perfil (React) |
| `flowly_mobal/` | Telas e serviços Flutter |
| `FACE_RECONHECIMENTO.md` | Documentação técnica (arquitetura, API, fluxos) |
| `SETUP_FACE.md` | Como instalar, rodar local e publicar na nuvem |

---

## Pré-requisito: projeto Flowly 2.0

Clone o repositório principal do grupo:

```bash
git clone https://github.com/FATEC-Mobile-Group/flowly-2.0.git
cd flowly-2.0
```

---

## Como integrar este módulo

1. Clone **este** repositório (ou baixe os arquivos):

```bash
git clone https://github.com/gabrieldefende/Reconhecimento-Facial.git
```

2. **Copie** as pastas/arquivos deste repo **por cima** da estrutura do `flowly-2.0`, mantendo os mesmos caminhos:

```text
Reconhecimento-Facial/flowly_iot_face/     →  flowly-2.0/flowly_iot_face/
Reconhecimento-Facial/flowly_api/...       →  flowly-2.0/flowly_api/...
Reconhecimento-Facial/flowly_frontend/...  →  flowly-2.0/flowly_frontend/...
Reconhecimento-Facial/flowly_mobal/...     →  flowly-2.0/flowly_mobal/...
```

3. Siga o guia **[SETUP_FACE.md](./SETUP_FACE.md)** para instalar dependências e subir os serviços.

> **Não** inclua `node_modules`, `.venv` nem `.env` no Git — cada desenvolvedor gera localmente a partir dos `.env.example`.

---

## Execução rápida (resumo)

```text
Terminal 1 → flowly_iot_face  → python main.py        (porta 5001)
Terminal 2 → flowly_api       → npm run dev           (porta 5000)
Terminal 3 → flowly_frontend  → npm start             (porta 3000)
```

Detalhes, troubleshooting e deploy na nuvem: **[SETUP_FACE.md](./SETUP_FACE.md)**.

---

## Documentação

- [FACE_RECONHECIMENTO.md](./FACE_RECONHECIMENTO.md) — visão técnica completa
- [SETUP_FACE.md](./SETUP_FACE.md) — instalação e nuvem

---

## Licença / uso acadêmico

Projeto integrador FATEC Jahu. Uso conforme orientação da disciplina e do grupo Flowly.
