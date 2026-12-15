# Taskhub

Planner de tarefas com cara de repositório. Cada **projeto** tem tarefas numeradas (#1, #2…), quadro kanban, histórico de atividade e um mapa de contribuições com o que você concluiu por dia.

Site estático (sem build). Funciona em qualquer navegador e pode ser instalado como app no Mac, iPhone e Android.

## O que tem

- **Projetos e tarefas** com status, prioridade, prazo, etiquetas e descrição. Lista e quadro (arrastar e soltar).
- **Cronômetro (play/pause)** em cada tarefa. O tempo é somado, e só um cronômetro roda por vez. Dar play em uma tarefa "A fazer" move ela para "Em andamento".
- **Visão geral** com cards das tarefas em andamento (tempo, progresso do checklist, play/pause e concluir), mapa de contribuições, prazos e atividade.
- **Checklist** dentro de cada tarefa, com progresso.
- **Tarefas recorrentes:** diária (ou a cada N dias), dias úteis, dias da semana escolhidos ou mensal. O app cria a tarefa sozinho quando chega a data. Fica no grupo **Recorrentes** da lista do projeto, onde dá para editar ou pausar.
- **Pomodoro** (menu lateral): foco, pausa curta e pausa longa, com durações configuráveis, aviso sonoro e notificação. Se você escolher uma tarefa em foco, cada sessão concluída soma o tempo nela.
- **Aparência** (menu lateral): tema claro, escuro ou do sistema, e cor de destaque (presets ou qualquer cor).

## Testar agora (modo local)

Abra `index.html` direto no navegador, ou rode um servidor simples:

```bash
python3 -m http.server 8000
# abra http://localhost:8000
```

No modo local os dados ficam só naquele navegador. Para acessar de qualquer dispositivo, siga os passos abaixo.

## Colocar online, grátis

### 1. Banco de dados e login (Supabase)

1. Crie uma conta em supabase.com e um projeto novo (plano Free).
2. Abra **SQL Editor**, cole o conteúdo de `supabase/schema.sql` e clique em **Run**.
3. Pegue a URL e a chave pública do projeto:
   - **Project URL:** botão **Connect**, no topo do painel do projeto, ou **Project Settings → Data API**. Tem o formato `https://xxxx.supabase.co`.
   - **Chave:** **Project Settings → API Keys**, a **Publishable key** (começa com `sb_publishable_`). Se o seu projeto ainda tiver a aba de chaves legadas, a `anon` (começa com `eyJ`) também funciona.
4. Abra `config.js` e preencha:

   ```js
   SUPABASE_URL: 'https://xxxx.supabase.co',
   SUPABASE_ANON_KEY: 'sb_publishable_...'
   ```

   Essa chave é pública por design. Quem protege seus dados é o RLS do `schema.sql`: cada conta só enxerga as próprias linhas. **Nunca** use a *secret key* nem a *service_role* aqui, porque o `config.js` vai para o site público.

> **Já usava a versão anterior?** Antes de publicar esta versão, rode `supabase/migracao-v2.sql` no SQL Editor. Ele adiciona as colunas de checklist, cronômetro e recorrência. É seguro rodar mais de uma vez. Sem isso, o app avisa "Não foi possível salvar".

### 2. Hospedagem (Cloudflare Pages)

Há duas formas de publicar. **Escolha antes de começar, porque no Cloudflare Pages um projeto criado por upload não pode virar projeto com GitHub depois.**

**A) Com GitHub (recomendada): cada atualização publica sozinha**

1. Crie um repositório no github.com (pode ser privado) e envie os arquivos da pasta `taskhub` para ele. Sem terminal: no repositório, **Add file → Upload files**, arraste o *conteúdo* da pasta (não o `.zip`) e clique em **Commit changes**. Pelo GitHub Desktop também funciona.
2. No Cloudflare: **Workers & Pages → Create → Pages → Connect to Git**. Autorize o GitHub e escolha o repositório.
3. Nas configurações de build: preset **None**, **comando de build vazio** e **diretório de saída** `/` (se o campo não aceitar, use `.`).
4. Clique em **Save and Deploy**. Em cerca de 1 minuto você recebe um endereço `https://seu-projeto.pages.dev`.

**B) Por upload (mais simples, atualização manual)**

1. **Workers & Pages → Create → Pages → Upload assets**, dê um nome e arraste a pasta `taskhub` (ou o `.zip`).
2. Para atualizar: abra o projeto e clique em **Create a new deployment**, depois envie a pasta de novo. Também funciona pelo terminal: `npx wrangler pages deploy taskhub`.

Alternativas equivalentes: Netlify (arrastar a pasta em app.netlify.com/drop), Vercel (Hobby) ou GitHub Pages (grátis em repositórios públicos). Como o app é estático, qualquer uma serve.

### 3. Criar sua conta e fechar o cadastro

1. Abra o endereço do site, clique em **Criar conta** e cadastre seu e-mail e senha.
2. Confirme o e-mail, se o Supabase pedir.
3. Como o uso é pessoal, desligue novos cadastros: **Supabase → Authentication → Sign In / Providers → desative "Allow new users to sign up"**. Assim só a sua conta existe.

### 4. Instalar como app

- **Mac (Chrome/Edge):** ícone de instalar na barra de endereço. **Safari:** Arquivo → Adicionar ao Dock.
- **iPhone:** Safari → Compartilhar → Adicionar à Tela de Início.
- **Android:** menu do Chrome → Instalar app.

## Atualizar o site depois

1. **Substitua os arquivos, mas mantenha o seu `config.js`.** É nele que ficam a URL e a chave do Supabase. Se você sobrescrever com o `config.js` vazio de uma versão nova, o app volta para o modo local.
2. Se a versão nova trouxer um arquivo `.sql` novo em `supabase/`, rode no SQL Editor **antes** de publicar.
3. Publique:
   - **Com GitHub:** envie os arquivos para o repositório (Upload files + Commit, ou `git add . && git commit -m "atualiza" && git push`). O Cloudflare publica sozinho.
   - **Por upload:** **Create a new deployment** no painel do Cloudflare.
4. Abra o site e recarregue a página. O app confere a versão nova ao abrir. No iPhone instalado, feche e abra o app.

Seus dados ficam no Supabase, então atualizar o site nunca apaga tarefas.

## Atalhos

| Tecla | Ação |
|---|---|
| `N` | Nova tarefa |
| `/` | Filtrar tarefas |
| `Esc` | Fechar painel |

## Limites do plano grátis

- Supabase Free: 500 MB de banco. Para tarefas em texto, é praticamente ilimitado para uso pessoal.
- O projeto Supabase Free **pausa após 7 dias sem uso**. Basta abrir o painel do Supabase e clicar em restaurar. Usando o app toda semana, isso não acontece.
- O plano grátis não faz backup automático. Use **Exportar backup** (menu lateral) de vez em quando.

## Estrutura

```
index.html        página única
styles.css        tema claro (branco + verde pastel) e escuro (preto + amarelo)
app.js            interface e regras
store.js          dados: localStorage ou Supabase
config.js         suas chaves do Supabase (não sobrescreva ao atualizar)
supabase/schema.sql        banco novo
supabase/migracao-v2.sql   atualização de quem já tinha a v1
sw.js, manifest.webmanifest, icons/   instalação como app e uso offline
vendor/supabase.js   cliente do Supabase (cópia local)
```

## Limitações

- Arrastar cartões no quadro funciona com mouse. No celular, mude o status pelo painel da tarefa.
- Escritas feitas sem internet não são enfileiradas: o app avisa que não salvou.
- Sincroniza ao abrir o app ou voltar para a aba (não é em tempo real).
- Tarefas recorrentes são criadas quando o app é aberto (ou a cada 10 minutos com ele aberto). Se você ficar dias sem abrir, ele cria só a ocorrência mais recente, sem encher a lista de atrasadas.
- Pomodoro e cor de destaque ficam salvos por aparelho (não sincronizam entre dispositivos). O cronômetro das tarefas sincroniza.
