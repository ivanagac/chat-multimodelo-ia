# Chat com IA multimodelo

Chat de desktop que conversa com modelos de vários provedores e com modelos locais, separa conversar de executar e usa uma base de conhecimento própria.

> Repositório de apresentação. O código é fechado.

## O que faz

- **Vários modelos:** troca de modelo no meio da conversa, e cada resposta mostra qual IA a escreveu.
- **Segunda opinião:** outro modelo revisa a resposta.
- **Modo Conversa e modo Execução:** no modo Conversa a IA não tem acesso a nenhuma ferramenta; no modo Execução ela pode agir, e as ações de escrita passam por aprovação.
- **Resposta que continua** mesmo quando a pessoa troca de tela.
- **Sessões:** criar, renomear, apagar, buscar, trancar com PIN e exportar.
- **Anexos:** arquivos e imagens entram na conversa.
- **Base de conhecimento:** documentos e conversas antigas viram fonte de consulta, e a pessoa remove qualquer fonte quando quiser.
- **Comandos por palavra-chave:** frases fixas que o sistema reconhece antes de chamar o modelo, para consultas sem gastar tokens à toa.

## Como funciona

```
Pessoa ──► Chat (React + TypeScript)
               │
               ▼
         API (Python, FastAPI)
               │
     ┌─────────┼───────────────┐
     ▼         ▼               ▼
 Comandos   Base de        Roteador de modelos
 fixos      conhecimento   (provedores e locais)
     └─────────┼───────────────┘
               ▼
     Resposta em tempo real (streaming)
```

## Tecnologias

Python (FastAPI), React + TypeScript, aplicativo de desktop. Modelos de vários provedores por API e modelos locais.

---

Ivana Cruz · Código fechado · Todos os direitos reservados.
