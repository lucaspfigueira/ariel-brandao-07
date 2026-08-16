# Site — Ariel Brandão 4507 (Palhaço Mortadela)

Landing page one-page, HTML/CSS/JS puro. Sem build, sem dependências.

## Como publicar
Arraste esta pasta inteira em https://vercel.com/new (ou Netlify Drop).
Qualquer hospedagem estática serve — é só subir os arquivos.

## Antes de ir ao ar — edite o bloco CONFIG no final do index.html
```js
const CONFIG = {
  whatsapp: "5551999999999",        // DDI+DDD+número, só dígitos
  whatsappLabel: "(51) 99999-9999",
  email: "contato@arielbrandao07.com.br",
  cnpj: "CNPJ: 68.504.340/0001-93",
  supabase: null                     // opcional (ver abaixo)
};
```
Enquanto `supabase` for `null`, o formulário de apoiador abre o WhatsApp
com os dados já preenchidos. Para gravar em banco, crie a tabela e troque por:
```js
supabase: { url: "https://SEU-PROJETO.supabase.co/rest/v1/apoiadores", key: "ANON_KEY" }
```

## Estrutura
- `index.html` — página inteira (HTML + CSS + JS)
- `assets/` — imagens

## Pendências
- Trocar as fotos por versões em alta resolução (as atuais foram recortadas do folder)
- Confirmar número de WhatsApp, e-mail e CNPJ da campanha
