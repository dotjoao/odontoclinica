# Sorria Odontologia — Site institucional

Site estático (HTML/CSS/JS puro, sem build) pronto para deploy na Vercel.

## Deploy na Vercel (2 opções)

### Opção A — Vercel CLI (mais rápido)
```bash
npm i -g vercel
cd odontoclinica
vercel        # faça login quando pedir
vercel --prod # publica em produção
```

### Opção B — Via GitHub
```bash
git remote add origin https://github.com/SEU_USUARIO/odontoclinica.git
git push -u origin master
```
Depois, em https://vercel.com/new, importe o repositório. Framework preset:
**Other** (sem build command, output directory = raiz).

## Personalização rápida
- **Nome da clínica:** buscar/substituir "Sorria Odontologia" no `index.html`
- **WhatsApp:** substituir `5511999990000` pelo número real (formato: 55 + DDD + número)
- **Endereço/telefone:** seção `#agendar` e rodapé
- **CRO dos profissionais:** seção `#equipe` e rodapé
- **Cores:** variáveis CSS em `:root` no topo do arquivo
