# 🧪 Mock de Pagamentos - Financiamento Solstício

Página mock em Svelte para testar os fluxos de pagamento com o backend.

## 🚀 Como Rodar

### 1. Configurar URL do Backend

Crie um arquivo `.env.local` na raiz do projeto:

```bash
# .env.local
VITE_API_URL=https://financiamentosolsticio.vercel.app
```

**Substitua pela URL real do seu backend na Vercel se for diferente.**

Se não configurar, o mock tentará usar `http://localhost:3000` (backend local).

### 2. Instalar Dependências (já feito)

```bash
npm install
```

### 3. Rodar o Projeto

```bash
npm run dev
```

### 4. Acessar

Abra no navegador: `http://localhost:5173`

---

## 🧪 O que Testar

### PIX (e-Rede)
1. Clique em "Gerar cobrança PIX"
2. Veja o QR Code na resposta
3. Use "Consultar /api/cobranca/txid/:txid" para verificar status

### Cartão (e-Rede)
1. Preencha um token de cartão (mock)
2. Selecione tipo (Crédito/Débito) e bandeira
3. Clique em "Criar cobrança cartão"
4. Veja a resposta da autorização

### Cripto (Stellar)
1. Selecione moeda (USDC/XLM)
2. Clique em "Gerar cobrança cripto"
3. Veja o endereço e memo
4. **Confirmação automática**: Após pagar na testnet, cole o hash e clique em "Confirmar via /api/confirm-donation"
5. **Verificação manual**: Clique em "Verificar via /api/check-payment-by-memo" (simula página fechada)

---

## 📝 Notas

- O mock salva pagamentos cripto no `localStorage` para simular o fluxo de "página fechada"
- Todos os endpoints chamam o backend na Vercel (ou local, se configurado)
- O mock não valida dados - apenas testa os fluxos de API

---

## 🔧 Troubleshooting

**Erro de CORS?**
- Verifique se `ALLOWED_ORIGINS` no backend inclui `http://localhost:5173`

**Backend não responde?**
- Verifique se a URL em `.env.local` está correta
- Verifique se o backend está rodando na Vercel
