# CONTEXT — Foqui Sanduíches · Painel Operacional
**Última atualização:** 07/12/2026
**Cache SW atual:** `foqui-v75`
**Deploy:** https://foquitech.vercel.app

---

## Estado atual dos módulos

| Rota | Arquivo | Status |
|------|---------|--------|
| `/` | `index.html` | ✅ v65 |
| `/producao` | `producao-tablet.html` | ✅ Estável |
| `/finalizacao` | `finalizacao-tablet.html` | ✅ v75 — gate por PATH, auto-reload ao atualizar SW |
| `/atendimento` | `atendimento-tablet.html` | ✅ v69 + SW reload |
| `/admin` | `admin.html` | ✅ v70 + SW reload |
| `/login` | `login.html` | ✅ Estável + SW reload |

---

## Service Worker — atualização automática

A partir de v75, quando um novo SW ativa ele envia `{type:'SW_UPDATED'}` para todos os clientes abertos. Todos os HTMLs têm listener que faz `window.location.reload()` ao receber essa mensagem. Isso garante que nenhuma página fique rodando com JS antigo após um deploy.

---

## Checklist Finalizacao — abas

| Aba | Pane ID | Status | Notas |
|-----|---------|--------|-------|
| Abertura Praça | `chk-pane-abertura` | ✅ Ativo | 56 chk + 5 fotos Supabase, envio DB |
| Fechamento Praça | `chk-pane-fechamento` | ⏳ Standby | Estrutura pronta, conteúdo pendente |

### Abertura Praça — 6 seções

| Seção | Itens | Foto obrigatória | Prerequisito para avançar |
|-------|-------|-----------------|--------------------------|
| 1. GNS no Expositor | 12 | apf-foto-1 | — |
| 2. Praça de Sanduíches | 8 | apf-foto-2 | apf-foto-1 |
| 3. Saladas, Wraps e Sobremesas | 11 | apf-foto-3 | apf-foto-2 |
| 4. Praça de Finalização | 14 | apf-foto-4 | apf-foto-3 |
| 5. Reposição de Embalagens | 9 | apf-foto-5 | apf-foto-4 |
| 6. Raio-X da Praça | 2 chk + textarea | — | apf-foto-5 |

**Comportamento v75 (finalizacao) — gate de fotos:**
- `_apfFotoPathLoad()` = PATH confirmado no Supabase = única fonte de verdade para liberar check
- `toggleApfChk`: item `apf-foto-N` → checa `fp[el.id]` (path); pré-requisito de seção → checa `fp[req]` (path)
- `initAberturaFim`: restaura `apf-foto-N` como done SÓ se `fp[el.id]` existe
- `has-foto` e B64 usados apenas para preview visual, nunca como gate de permissão
- `_apfFotoB64Load/Save`: key `foqui_fin_aber_foto_YYYY-MM-DD` (day-scoped)
- `_apfFotoPathLoad/Save`: key `foqui_fin_aber_foto_url_YYYY-MM-DD` (day-scoped)
- `initAberturaFim` dia-change: reseta TODO o estado, preserva só `d.resp` (nome do operador)
- `_apfRecoverPendingUploads()`: chamada após auth — re-envia fotos em localStorage sem path no Supabase

---

## Admin — Relatórios (v70)

3 containers independentes em tab Relatórios:
| Container | Tab DB | Total itens |
|-----------|--------|-------------|
| Checklist de Abertura | `aber` | 55 |
| Checklist de Fechamento | `fech` | 55 |
| Checklist de Finalização | `fin_aber` | 56 |

**Comportamento v70:**
- `loadRelTab`: select inclui `user_id`; não fecha detalhe ao refresh; mensagem de erro explícita com hint de RLS
- `_renderRelList`: exibe todos os operadores da data com progresso agregado
- `showRelDet`: exibe TODOS os operadores da data em seções separadas; fotos agrupadas por `user_id`; assinatura de URLs em batch
- **⚠️ RLS**: se admin ver erro "Sem permissão", executar no Supabase SQL Editor:
  ```sql
  CREATE POLICY "Admin lê todas as sessões" ON atendimento_sessoes
  FOR SELECT USING (
    (auth.jwt() -> 'app_metadata' ->> 'perfil') = 'admin'
    OR auth.uid() = user_id
  );
  ```

---

## Checklist Atendimento — totais definitivos

| Tab | Total itens | IDs de controle |
|-----|------------|-----------------|
| Abertura (AI) | 60 | aber-1 … aber-45d |
| Fechamento (FI) | 59 | fech-1c … fech-46 |

**Itens com foto obrigatória:**
- `ABER_FOTO` (16 ids): aber-7b, aber-20, aber-20b, aber-26b, aber-28, aber-31, aber-32b–32f, aber-39, aber-44b, aber-45b–45d
- `FECH_FOTO` (18 ids): fech-1c, fech-1d, fech-1b, fech-2b, fech-7, fech-8b, fech-12, fech-12b, fech-14b, fech-15, fech-18, fech-18b, fech-18c, fech-20b, fech-27, fech-27b, fech-33b, fech-42

---

## Fotos — convenção de nomeação

Atendimento: `{uid}/{YYYY-MM-DD}/{tab}/HH-MM-SS_(Nome_do_Item).jpg`
Finalização: `{uid}/{YYYY-MM-DD}/fin_aber/HH-MM-SS_(Secao).jpg`

---

## Segurança — fixes aplicados (v50+)

- **C1** `app_metadata.perfil` para verificação de admin
- **C2** API routes com Bearer token + perfil admin
- **A1** `esc()` anti-XSS; `window.esc = esc` para acessar fora do module
- **A3** Fotos salvas por PATH, signed URLs de 1h no admin
- **M1** Headers HTTP via `vercel.json`
- **M3** SW não cacheia supabase/esm/qrserver

---

## API Routes — `/api/`

| Rota | Método | Auth requerida |
|------|--------|----------------|
| `/api/get-users` | GET | Bearer token admin |
| `/api/create-user` | POST | Bearer token admin |
| `/api/update-user` | POST | Bearer token admin |
| `/api/delete-user` | DELETE | Bearer token admin |

---

## Supabase
- Projeto: `dmqvxrvazwtpqzkgxhcb`
- Admin user: `adm01@foquitech.internal` (app_metadata.perfil = 'admin' ✓)
- Bucket `atendimento`: privado, fotos por PATH, signed URLs de 1h no admin

## Próximos passos
- Verificar/aplicar política RLS no Supabase para admin ver todas as sessões
- Conteúdo do Fechamento Praça (usuário ainda não tem as infos)
- Web Push real: VAPID keys + endpoint Vercel + subscription salva no banco
- Ativar Gestão de Ponto / RH / Financeiro (mockups prontos)
- Filtro por data nos relatórios de checklist
