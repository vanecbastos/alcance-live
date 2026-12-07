# Manual técnico — Alcance Live Translate

Para quem for cuidar do sistema na igreja. Não é preciso ser programador: a maioria dos ajustes se faz direto no site do GitHub, e para correções maiores dá para pedir ajuda ao Claude (veja "Como pedir ajuda ao Claude").

## 1. Como funciona, em uma página

```
Mesa de som / microfone
        │  (áudio do pregador em português)
        ▼
Painel do operador  ── operador.html, aberto no Chrome do computador da igreja
        │
        ├─► OpenAI: traduz para inglês (modelo gpt-realtime-translate)
        │           e lê o texto com uma voz fixa (modelo de voz tts-1 / gpt-4o-mini-tts)
        │
        └─► LiveKit: uma "sala" na internet que leva o som e o texto até os celulares
                │
                ▼
        Celulares ── index.html, aberto pelo QR Code (inglês, original ou os dois)
```

- **Motor D (em teste):** em vez da tradução direta do áudio, pega o texto em português já transcrito, traduz com um modelo de texto da OpenAI (gpt-4.1-mini, ou gpt-4o-mini se o primeiro não estiver disponível), usando a lista de nomes e termos de `glossario.json`, e lê com a mesma voz fixa. A chave da OpenAI precisa ter permissão para *Chat completions*. Se falhar 3 vezes seguidas, o painel volta sozinho para o Motor C.
- O painel também **grava** o áudio em inglês, o original e o texto, e guarda tudo no próprio computador por 2 dias.
- Nada passa por um servidor nosso: o painel fala direto com a OpenAI e com o LiveKit.
- A sessão de tradução é renovada sozinha a cada 50 minutos (limite da OpenAI é 60).

## 2. Arquivos do projeto

| Arquivo | Para quê | Pode editar no site do GitHub? |
| --- | --- | --- |
| `glossario.json` | Nomes de pastores, membros e convidados, e termos da igreja | **Sim** (veja a seção 4) |
| `config.js` | Endereço da sala do LiveKit (`tokenServerId`) e nome da sala | Só se mudar a conta do LiveKit |
| `src/operador.template.html` | Código do painel | Sim, com cuidado |
| `src/index.template.html` | Código da página dos celulares | Sim, com cuidado |
| `names.js` | Corrige nomes próprios no texto e na voz | Raramente |
| `index.html`, `operador.html` | **Gerados automaticamente** a partir de `src/` | **Não**: qualquer mudança aqui é apagada |
| `build.py`, `.github/workflows/build.yml` | Montam as páginas a cada mudança | Não |
| `vendor/` | Bibliotecas prontas (LiveKit, QR Code, PDF) | Não |

## 3. Contas e chaves

| Conta | O que fica lá | Onde a chave fica |
| --- | --- | --- |
| OpenAI | Créditos e uso da tradução | A chave é colada no painel (Configuração) e fica salva **só no Chrome do computador da igreja** |
| LiveKit Cloud | A sala de som | O ID público do servidor de acesso fica em `config.js` |
| GitHub | Este código e o endereço das páginas | Login da igreja |
| Google (Drive) | Gravações publicadas | Login da igreja |

**Regras de ouro**

- **Nunca** coloque a chave da OpenAI (começa com `sk-`) neste repositório, em e-mail ou em WhatsApp. O repositório é público.
- Se uma chave vazar, apague-a na OpenAI (API keys) e crie outra. Depois cole a nova no painel.
- Mantenha um limite mensal de gasto na OpenAI (Settings → Limits).

## 4. Ajustes sem código

**Acrescentar um nome (pastor, convidado, membro)**

1. No GitHub, abra `glossario.json` e clique no lápis (Edit).
2. Na lista `"nomes"`, acrescente uma linha **antes do `]`**, com aspas e vírgula, por exemplo:
   `"Pastor João (pastor convidado)",`
   A última linha da lista fica **sem** vírgula.
3. Clique em **Commit changes**.
4. Em 1 a 2 minutos a mudança está no ar. No painel, aperte **Ctrl + Shift + R**.

Se a vírgula ou as aspas ficarem erradas, a aba **Actions** do GitHub mostra um X vermelho em "Conferir glossario.json". Nesse caso o painel continua funcionando com a lista anterior; basta corrigir o arquivo.

**Voz, estilo e velocidade**: mudam no próprio painel, sem código. O painel lembra a última escolha.

## 5. Como publicar uma correção no código

1. Edite o arquivo em `src/` (nunca o `index.html` ou `operador.html` direto).
2. **Commit changes**. A aba **Actions** monta as páginas sozinha (bolinha amarela → verde).
3. Espere 1 a 2 minutos e aperte **Ctrl + Shift + R** no painel.
4. **Teste antes do culto**: no painel, escolha "Aba do Chrome (YouTube)", toque uma pregação no YouTube e confira texto e voz num celular.
5. Deu errado? Em **Commits**, abra a mudança anterior que funcionava e use **Revert** (ou peça ao Claude para desfazer).

Nunca publique uma mudança no meio de um culto: recarregar o painel interrompe a tradução.

## 6. Como pedir ajuda ao Claude

Abra uma conversa no Claude e envie:

- este manual;
- o arquivo que precisa mudar (por exemplo `src/operador.template.html`);
- o que aconteceu, com foto da tela e o **registro técnico** (fica no fim do painel).

Peça para ele devolver **o arquivo inteiro corrigido** e dizer exatamente o que mudou. Depois siga a seção 5.

## 7. Problemas comuns

| Sintoma | Causa provável | O que fazer |
| --- | --- | --- |
| Barra verde parada | Entrada de áudio errada ou canal fechado na mesa | Escolher a entrada certa em "Listar entradas"; conferir a mesa |
| Texto aparece, mas sem voz no celular | Celular em "Original", no silencioso ou bloqueou o som | No celular: "English", volume, tocar em **Join** de novo |
| Erro 401 no registro | Chave da OpenAI errada ou apagada | Criar uma chave nova e colar no painel |
| Erro 429 no registro | Sem crédito ou limite atingido na OpenAI | Pôr crédito ou subir o limite |
| "Voz fixa (C) falhou" em vermelho | OpenAI recusou a voz | O painel troca sozinho para a voz automática; ver o erro no registro |
| Celulares não entram na sala | Conta ou servidor do LiveKit | Conferir a conta do LiveKit e o `tokenServerId` em `config.js` |
| Nome sai errado no texto | Nome fora da lista | Acrescentar em `glossario.json` (seção 4) |

## 8. Custos

- OpenAI: cerca de **US$ 4 por hora** de tradução (motor C). Pausar no louvor não cobra.
- LiveKit, GitHub e Cloudflare: planos gratuitos para o tamanho da igreja.
