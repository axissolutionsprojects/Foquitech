# CONTEXT — Foqui Sanduíches · Painel Operacional
**Última atualização:** 08/12/2026
**Cache SW atual:** `foqui-v78`
**Deploy:** https://foquitech.vercel.app

---

## Estado atual dos módulos

| Rota | Arquivo | Status |
|------|---------|--------|
| `/` | `index.html` | ✅ v65 |
| `/producao` | `producao-tablet.html` | ✅ Estável |
| `/finalizacao` | `finalizacao-tablet.html` | ✅ v78 — gate DOM has-foto (definitivo) |
| `/atendimento` | `atendimento-tablet.html` | ✅ v69 + SW reload |
| `/admin` | `admin.html` | ✅ v70 + SW reload |
| `/login` | `login.html` | ✅ Estável + SW reload |

---

## Service Worker — atualização automática (v75+)

SW envia `{type:'SW_UPDATED'}` ao ativar → todos os HTMLs fazem `window.location.reload()`.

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

**Comportamento v78 — gate DOM has-foto (definitivo):**
- Gate central: `_apfFotoOk(n)` = `img.classList.contains('has-foto')` — única fonte de verdade
- `has-foto` SÓ é adicionado em `saveApfFoto → img.onload` (captura real)
- `has-foto` SÓ é restaurado em `initAberturaFim` se B64 estiver no localStorage
- `has-foto` é EXPLICITAMENTE removido em `initAberturaFim` se B64 ausente
- Itens `apf-foto-N` não têm onclick — controlados exclusivamente por captura
- `apfOpenCamera(n)`: bloqueado se `_apfFotoOk(n-1)` = false
- `toggleApfChk`: bloqueado se foto da seção anterior não tem `has-foto`
- `apfPracaPronta`: bloqueado se `_apfFotoOk(5)` = false
- B64 key: `foqui_fin_aber_foto_YYYY-MM-DD` (day-scoped)
- PATH key: `foqui_fin_aber_foto_url_YYYY-MM-DD` (day-scoped, usado só para upload/admin)

---

## Admin — Relatórios (v70)

3 containers independentes em tab Relatórios:
| Container | Tab DB | Total itens |
|-----------|--------|-------------|
| Checklist de Abertura | `aber` | 55 |
| Checklist de Fechamento | `fech` | 55 |
| Checklist de Finalização | `fin_aber` | 56 |

**⚠️ RLS**: se admin ver erro, executar no Supabase SQL Editor:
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
