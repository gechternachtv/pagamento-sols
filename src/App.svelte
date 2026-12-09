<script lang="ts">
  import { onMount } from "svelte";
  import Pixcopy from "./pixcopy.svelte";

  /**
   * Página mock em Svelte para testar os fluxos de pagamento
   * Backend: VERCEL (definir VITE_API_URL no .env do frontend)
   *
   * Conforme API_DOCUMENTATION_FRONTEND.md:
   * - Produção: https://financiamentosolsticio.vercel.app
   * - Desenvolvimento: http://localhost:3000
   *
   * O cid (ID da campanha) deve vir da URL: ?cid=1
   */

  const API_URL =
    import.meta.env.VITE_API_URL || "https://financiamentosolsticio.vercel.app";

  // Headers obrigatórios em todas as requisições (documentação da API)
  const JSON_HEADERS = {
    "Content-Type": "application/json",
    Accept: "application/json",
  };

  type TipoPagamento = "PIX" | "CREDITO" | "DEBITO" | "CRIPTO";

  let aba: "pix" | "cartao" | "cripto" = "pix";

  // Estado comum
  // Lê cid da URL (?cid=1)
  let cid = "campanha-01"; // Valor padrão
  let valor = 50.0; // número usado na validação e no payload
  let valorTexto = "50,00"; // exibição formatada (pt-BR: 1.234,56)
  let doacaoAnonima = false;
  let nomeDoador = "";
  let whatsappDoador = "";
  let erroBackend = false;
  let erroMensagem = "";

  // Lê cid da URL ao montar o componente
  onMount(() => {
    if (typeof window !== "undefined") {
      const urlParams = new URLSearchParams(window.location.search);
      const cidFromUrl = urlParams.get("cid");
      if (cidFromUrl) {
        cid = cidFromUrl;
      }
    }

    // Limpeza ao desmontar componente
    return () => {
      if (intervaloStatus3DS) {
        clearInterval(intervaloStatus3DS);
        intervaloStatus3DS = null;
      }
      if (popup3DS && !popup3DS.closed) {
        popup3DS.close();
        popup3DS = null;
      }
      pararPollingPix();
    };
  });

  // PIX
  let pixResposta: any = null;
  let pixTxidConsulta = "";
  let pixStatusConsulta: any = null;
  let carregandoPix = false;
  let verificandoPix = false;
  let intervaloPollingPix: number | null = null;
  let tentativasPollingPix = 0;
  let pixMensagem: { tipo: "sucesso" | "erro" | "info"; texto: string } | null =
    null;

  // Cartão
  let cartaoNumero = "";
  let cartaoNome = "";
  let cartaoMes = new Date().getMonth() + 1;
  let cartaoAno = new Date().getFullYear() + 1;
  let cartaoCVV = "";
  let cartaoEmail = "email@example.com";
  let cartaoBandeira = "visa"; // Será detectada automaticamente
  let cartaoBandeiraDetectada: string | null = null; // Bandeira detectada automaticamente
  let cartaoTipo: "CREDITO" | "DEBITO" = "CREDITO";
  let cartaoParcelas = 1;
  let cartaoResposta: any = null;
  let carregandoCartao = false;
  let erroValidacaoCartao = "";

  // 3DS Pop-up
  let popup3DS: Window | null = null;
  let verificandoStatus3DS = false;
  let intervaloStatus3DS: number | null = null;

  // Cripto (Stellar)
  let cryptoCurrency: "USDC" | "XLM" = "USDC";
  let cryptoResposta: any = null;
  let cryptoHash = "";
  let cryptoConfirmacao: any = null;
  let carregandoCripto = false;
  let carregandoConfirmacaoCripto = false;

  // Formata número do cartão (adiciona espaços a cada 4 dígitos)
  function formatarNumeroCartao(numero: string): string {
    const num = numero.replace(/\s/g, "");
    return num.match(/.{1,4}/g)?.join(" ") || num;
  }

  // Valida número de cartão por bandeira
  function validarNumeroCartao(numero: string, bandeira: string): boolean {
    const num = numero.replace(/\s/g, "");

    if (bandeira === "visa") {
      // Visa: 13-19 dígitos, começa com 4
      return /^4\d{12,18}$/.test(num);
    } else if (bandeira === "mastercard") {
      // Mastercard: 16 dígitos, começa com 5 (51-55) ou 2 (2221-2720)
      return /^(5[1-5]\d{14}|2[2-7]\d{14})$/.test(num);
    } else if (bandeira === "elo") {
      // Elo: 16 dígitos, vários prefixos
      return /^(4011|4312|4389|4514|4573|4576|5041|5066|5067|5090|6277|6362|6363|6504|6505|6507|6509|6516|6550)\d{12}$/.test(
        num,
      );
    }
    return false;
  }

  // Handler para formatar número do cartão enquanto digita e detectar bandeira automaticamente
  function onNumeroCartaoInput(e: Event) {
    const target = e.target as HTMLInputElement;
    const valor = target.value.replace(/\s/g, "");
    if (/^\d*$/.test(valor)) {
      cartaoNumero = formatarNumeroCartao(valor);

      // Detecta bandeira automaticamente
      const bandeiraDetectada = detectarBandeira(valor);
      if (bandeiraDetectada) {
        cartaoBandeiraDetectada = bandeiraDetectada;
        cartaoBandeira = bandeiraDetectada; // Atualiza automaticamente
      } else if (valor.length >= 4) {
        // Se não detectou e tem pelo menos 4 dígitos, mostra "Não identificada"
        cartaoBandeiraDetectada = null;
      } else {
        // Se tem menos de 4 dígitos, limpa a detecção
        cartaoBandeiraDetectada = null;
      }
    }
  }

  // Valida dados do cartão antes de enviar
  function validarDadosCartao(): boolean {
    erroValidacaoCartao = "";

    const numeroLimpo = cartaoNumero.replace(/\s/g, "");
    if (!numeroLimpo || numeroLimpo.length < 13) {
      erroValidacaoCartao = "Número do cartão inválido";
      return false;
    }

    // Detecta bandeira automaticamente e atualiza se necessário
    const bandeiraDetectada = detectarBandeira(numeroLimpo);
    if (bandeiraDetectada) {
      cartaoBandeira = bandeiraDetectada;
      cartaoBandeiraDetectada = bandeiraDetectada;
    } else if (numeroLimpo.length >= 13) {
      // Se tem número suficiente mas não detectou bandeira, avisa
      erroValidacaoCartao =
        "Bandeira do cartão não identificada. Verifique o número do cartão.";
      return false;
    }

    if (!cartaoNome || cartaoNome.length < 3) {
      erroValidacaoCartao = "Nome do portador deve ter pelo menos 3 caracteres";
      return false;
    }

    if (cartaoMes < 1 || cartaoMes > 12) {
      erroValidacaoCartao = "Mês de expiração inválido";
      return false;
    }

    if (cartaoAno < new Date().getFullYear()) {
      erroValidacaoCartao = "Ano de expiração inválido ou cartão expirado";
      return false;
    }

    if (!cartaoCVV || cartaoCVV.length < 3 || cartaoCVV.length > 4) {
      erroValidacaoCartao = "CVV deve ter 3 ou 4 dígitos";
      return false;
    }

    if (!cartaoEmail || !cartaoEmail.includes("@")) {
      erroValidacaoCartao = "Email inválido";
      return false;
    }

    return true;
  }

  // Detecta bandeira automaticamente baseado no número do cartão
  function detectarBandeira(numero: string): string | null {
    const num = numero.replace(/\s/g, "");

    // Visa: começa com 4, 13-19 dígitos
    if (/^4\d{12,18}$/.test(num)) return "visa";

    // Mastercard: começa com 5[1-5] ou 2[2-7], 16 dígitos
    if (/^(5[1-5]\d{14}|2[2-7]\d{14})$/.test(num)) return "mastercard";

    // Elo: vários prefixos, 16 dígitos
    // Prefixos comuns: 4011, 4312, 4389, 4514, 4573, 4576, 5041, 5066, 5067, 5090, 6277, 6362, 6363, 6504, 6505, 6507, 6509, 6516, 6550
    if (
      /^(4011|4312|4389|4514|4573|4576|5041|5066|5067|5090|6277|6362|6363|6504|6505|6507|6509|6516|6550)\d{12}$/.test(
        num,
      )
    )
      return "elo";

    // Hipercard: começa com 606282
    if (/^606282\d{10}$/.test(num)) return "hipercard";

    // Hiper: começa com 637095
    if (/^637095\d{10}$/.test(num)) return "hiper";

    // Diners: começa com 36 ou 30, 14 dígitos
    if (/^(36|30)\d{12}$/.test(num)) return "diners";

    // JCB: começa com 35, 16 ou 19 dígitos
    if (/^35\d{14,17}$/.test(num)) return "jcb";

    // Amex: começa com 34 ou 37, 15 dígitos
    if (/^(34|37)\d{13}$/.test(num)) return "amex";

    // Credz: começa com 636760
    if (/^636760\d{10}$/.test(num)) return "credz";

    // Cabal: começa com 604203
    if (/^604203\d{10}$/.test(num)) return "cabal";

    // Sorocred: começa com 636414
    if (/^636414\d{10}$/.test(num)) return "sorocred";

    // Credsystem: começa com 628028
    if (/^628028\d{10}$/.test(num)) return "credsystem";

    // Banescard: começa com 603182
    if (/^603182\d{10}$/.test(num)) return "banescard";

    // Ticket: começa com 4514166603
    if (/^4514166603\d{6}$/.test(num)) return "ticket";

    // Alelo: começa com 4389357063
    if (/^4389357063\d{6}$/.test(num)) return "alelo";

    // Sodexo: começa com 636368
    if (/^636368\d{10}$/.test(num)) return "sodexo";

    // Caju: começa com 528477
    if (/^528477\d{10}$/.test(num)) return "caju";

    // Flex: começa com 549063
    if (/^549063\d{10}$/.test(num)) return "flex";

    return null;
  }

  // ===== Validações conforme documentação da API =====
  const VALOR_MINIMO = 0.01; // R$ 0,01
  const VALOR_MAXIMO = 100000; // R$ 100.000,00
  const USDC_ISSUER =
    "GA5ZSEJYB37JRC5AVCIA5MOP4RHTM335X2KGX3IHOJAPP5RE34K4KZVN";

  // Valor: R$ 0,01 a R$ 100.000,00 (opcional para CRIPTO)
  function validarValor(tipo: TipoPagamento): boolean {
    const informado =
      typeof valor === "number" && !Number.isNaN(valor) && valor > 0;

    if (tipo === "CRIPTO" && !informado) {
      return true; // opcional: será obtido da blockchain
    }

    if (!informado) {
      erroMensagem = "Informe um valor válido para a doação.";
      return false;
    }

    if (valor < VALOR_MINIMO || valor > VALOR_MAXIMO) {
      erroMensagem =
        "Valor inválido: informe um valor entre R$ 0,01 e R$ 100.000,00.";
      return false;
    }

    return true;
  }

  // Doador: nome até 255 caracteres (letras, números e espaços) e
  // WhatsApp com 10-15 dígitos numéricos quando não anônimo
  function validarDoador(): boolean {
    if (doacaoAnonima) return true;

    const nome = nomeDoador.trim();
    const whatsapp = whatsappDoador.replace(/\D/g, "");

    if (!nome || !whatsapp) {
      erroMensagem = "Para doação identificada, preencha nome e WhatsApp.";
      return false;
    }

    if (nome.length > 255 || !/^[\p{L}\p{N} ]+$/u.test(nome)) {
      erroMensagem =
        "Nome inválido: use até 255 caracteres, apenas letras, números e espaços.";
      return false;
    }

    if (whatsapp.length < 10 || whatsapp.length > 15) {
      erroMensagem = "WhatsApp inválido: informe de 10 a 15 dígitos numéricos.";
      return false;
    }

    return true;
  }

  // Campanha ID: até 50 caracteres alfanuméricos, hífens e underscores
  function validarCid(): boolean {
    if (!cid || !/^[A-Za-z0-9_-]{1,50}$/.test(cid)) {
      erroMensagem =
        "ID da campanha (cid) inválido: até 50 caracteres alfanuméricos, hífens ou underscores.";
      return false;
    }
    return true;
  }

  // qrCodeImage pode vir como data URI completo (data:image/png;base64,...)
  // ou apenas o conteúdo base64 — normaliza para não duplicar o prefixo
  function qrSrc(imagem: string): string {
    if (!imagem) return "";
    return imagem.startsWith("data:")
      ? imagem
      : `data:image/png;base64,${imagem}`;
  }

  // Formata datas ISO vindas da API (criadoEm / atualizadoEm / created_at)
  function formatarData(iso: string): string {
    if (!iso) return "";
    try {
      return new Date(iso).toLocaleString("pt-BR");
    } catch {
      return iso;
    }
  }

  // ===== Entrada de dinheiro (moeda pt-BR) =====
  // valorTexto é apenas a exibição; `valor` (número) alimenta validação e payload

  // Número -> texto: 1234.5 -> "1.234,50"
  function formatarMoeda(n: number): string {
    if (!Number.isFinite(n)) return "";
    const [inteiro, decimal] = Math.abs(n).toFixed(2).split(".");
    const agrupado = inteiro.replace(/\B(?=(\d{3})+(?!\d))/g, ".");
    return `${n < 0 ? "-" : ""}${agrupado},${decimal}`;
  }

  // Texto digitado -> texto formatado, preservando vírgula decimal pendente
  // ("50," continua "50," para o usuário seguir digitando os centavos)
  function formatarTextoMoeda(texto: string): string {
    const limpo = texto.replace(/[^\d.,]/g, "");
    if (!limpo) return "";

    const idxVirg = limpo.lastIndexOf(",");
    const idxPonto = limpo.lastIndexOf(".");

    let inteiro = "";
    let decimal: string | null = null;
    let separadorPendente = false;

    if (idxVirg > idxPonto) {
      // vírgula é o separador decimal (pt-BR): "1.234,56"
      inteiro = limpo.slice(0, idxVirg).replace(/\D/g, "");
      const resto = limpo.slice(idxVirg + 1).replace(/\D/g, "");
      decimal = resto.slice(0, 2);
      separadorPendente = resto.length === 0;
    } else if (idxPonto >= 0) {
      const resto = limpo.slice(idxPonto + 1).replace(/\D/g, "");
      if (resto.length <= 2) {
        // ponto digitado como decimal: "1234.56"
        inteiro = limpo.slice(0, idxPonto).replace(/\D/g, "");
        decimal = resto.slice(0, 2);
        separadorPendente = resto.length === 0;
      } else {
        // ponto é separador de milhar ("1.234" ou "1.2345" ao continuar digitando)
        inteiro = limpo.replace(/\D/g, "");
      }
    } else {
      inteiro = limpo.replace(/\D/g, "");
    }

    const agrupado = inteiro.replace(/\B(?=(\d{3})+(?!\d))/g, ".");
    if (decimal === null) return agrupado;
    if (separadorPendente) return `${agrupado},`;
    return `${agrupado},${decimal}`;
  }

  // Texto -> número: "1.234,56" -> 1234.56 (vazio -> NaN)
  function interpretarMoeda(texto: string): number {
    const limpo = texto.replace(/[^\d.,]/g, "");
    if (!limpo) return NaN;

    const idxVirg = limpo.lastIndexOf(",");
    const idxPonto = limpo.lastIndexOf(".");

    if (idxVirg > idxPonto) {
      const inteiro = limpo.slice(0, idxVirg).replace(/\D/g, "");
      const decimal = limpo
        .slice(idxVirg + 1)
        .replace(/\D/g, "")
        .slice(0, 2);
      const base = inteiro ? parseInt(inteiro, 10) : 0;
      const centavos = decimal ? parseInt(decimal.padEnd(2, "0"), 10) : 0;
      return Math.round(base * 100 + centavos) / 100;
    }

    if (idxPonto >= 0) {
      const resto = limpo.slice(idxPonto + 1).replace(/\D/g, "");
      if (resto.length <= 2) {
        const inteiro = limpo.slice(0, idxPonto).replace(/\D/g, "");
        const base = inteiro ? parseInt(inteiro, 10) : 0;
        const centavos = resto ? parseInt(resto.padEnd(2, "0"), 10) : 0;
        return Math.round(base * 100 + centavos) / 100;
      }
      // separador de milhar
      return parseInt(limpo.replace(/\D/g, ""), 10);
    }

    return parseInt(limpo, 10);
  }

  // Recoloca o cursor após a N-ésima cifra depois de reformatar
  function posicaoCursor(texto: string, totalDigitos: number): number {
    if (totalDigitos <= 0) return 0;
    let cont = 0;
    for (let i = 0; i < texto.length; i++) {
      if (texto[i] >= "0" && texto[i] <= "9") {
        cont++;
        if (cont === totalDigitos) {
          // separadores pendentes no fim ("50,") ficam antes do cursor
          const resto = texto.slice(i + 1);
          if (/^[.,]*$/.test(resto)) return texto.length;
          return i + 1;
        }
      }
    }
    return texto.length;
  }

  function onValorInput(e: Event) {
    const el = e.currentTarget as HTMLInputElement;
    const digitosAntes = el.value
      .slice(0, el.selectionStart ?? 0)
      .replace(/\D/g, "").length;

    const formatado = formatarTextoMoeda(el.value);
    el.value = formatado;
    valorTexto = formatado;
    valor = interpretarMoeda(formatado);

    const pos = posicaoCursor(formatado, digitosAntes);
    el.setSelectionRange(pos, pos);
  }

  function onValorBlur(e: Event) {
    const el = e.currentTarget as HTMLInputElement;
    const n = interpretarMoeda(el.value);
    const normalizado = formatarMoeda(n); // NaN -> ""
    el.value = normalizado;
    valorTexto = normalizado;
    valor = n;
  }

  async function gerarPagamento(tipo: TipoPagamento) {
    // Valida antes de enviar (o backend também valida, mas evitamos chamadas inúteis)
    erroMensagem = "";
    if (!validarCid() || !validarValor(tipo) || !validarDoador()) {
      return;
    }

    if (tipo === "PIX") {
      carregandoPix = true;
      pararPollingPix();
      pixMensagem = null;
      pixStatusConsulta = null;
    } else if (tipo === "CRIPTO") {
      carregandoCripto = true;
    } else {
      carregandoCartao = true;
    }

    try {
      const body: any = {
        tipo_pagamento: tipo,
        valor,
        cid,
      };

      // Dados do doador (anonimo sempre presente quando informado)
      if (!doacaoAnonima) {
        body.doador = {
          anonimo: false,
          nome: nomeDoador.trim(),
          whatsapp: whatsappDoador.replace(/\D/g, ""),
        };
      } else {
        body.doador = {
          anonimo: true,
        };
      }

      if (tipo === "CREDITO" || tipo === "DEBITO") {
        // Envia dados do cartão - backend faz tokenização e 3DS automaticamente
        body.tipo_pagamento = cartaoTipo;

        if (!validarDadosCartao()) {
          return;
        }

        body.cartao = {
          cardNumber: cartaoNumero.replace(/\s/g, ""),
          cardholderName: cartaoNome,
          expirationMonth: cartaoMes,
          expirationYear: cartaoAno,
          securityCode: cartaoCVV,
          email: cartaoEmail,
          kind: cartaoTipo.toLowerCase(),
        };
        // bandeira é opcional na API (visa | mastercard | elo) e o backend
        // detecta automaticamente — envia apenas para as bandeiras suportadas
        if (["visa", "mastercard", "elo"].includes(cartaoBandeira)) {
          body.cartao.bandeira = cartaoBandeira;
        }

        if (cartaoTipo === "CREDITO") {
          body.parcelas = Math.min(12, Math.max(1, cartaoParcelas));
        }
      }

      if (tipo === "CRIPTO") {
        body.currency = cryptoCurrency;
        // valor é opcional para CRIPTO (obtido da blockchain se não informado)
        if (typeof valor !== "number" || Number.isNaN(valor) || valor <= 0) {
          delete body.valor;
        }
      }

      let res = await fetch(`${API_URL}/api/gerar-pagamento`, {
        method: "POST",
        headers: JSON_HEADERS,
        body: JSON.stringify(body),
      });

      // 409 = TXID já existe: tenta novamente (backend gera novo TXID)
      if (res.status === 409) {
        res = await fetch(`${API_URL}/api/gerar-pagamento`, {
          method: "POST",
          headers: JSON_HEADERS,
          body: JSON.stringify(body),
        });
      }

      let data: any = null;
      try {
        data = await res.json();
      } catch {
        data = null;
      }

      if (!res.ok || !data?.success) {
        console.error("Erro ao gerar pagamento:", data);

        if (res.status >= 500 || !data) {
          // Backend indisponível (500/503 ou resposta inválida): fallback PIX
          erroBackend = true;
          erroMensagem =
            "Não foi possível conectar ao servidor de pagamentos. Exibindo o PIX de fallback.";
        } else if (res.status === 429) {
          erroMensagem =
            data.error ||
            "Muitas tentativas. Por favor, tente novamente em alguns minutos.";
        } else {
          erroMensagem =
            data.error ||
            `Erro ao processar o pagamento (HTTP ${res.status}). Verifique os dados e tente novamente.`;
        }
        return;
      }

      if (tipo === "PIX") {
        pixResposta = data;
        pixTxidConsulta = data.txid;
        // Consulta status a cada 5s até CONFIRMADA (documentação da API)
        iniciarPollingPix(data.txid);
      } else if (tipo === "CRIPTO") {
        cryptoResposta = data;
        // Debug: verifica se qr_code está presente
        console.log("📱 QR Code recebido:", data.qr_code ? "SIM" : "NÃO");
        console.log(
          "🔗 Stellar URI recebido:",
          data.stellar_uri ? "SIM" : "NÃO",
        );
        if (data.qr_code) {
          console.log("QR Code tamanho:", data.qr_code.length, "caracteres");
        }
        // salva no localStorage para simular fluxo real
        localStorage.setItem(
          "pending_stellar_payment",
          JSON.stringify({
            txid: data.txid,
            memo: data.memo,
            recipient_address: data.recipient_address,
            currency: data.currency,
            valor: data.valor,
            stellar_uri: data.stellar_uri, // URI para abrir diretamente na carteira
            created_at: new Date().toISOString(),
          }),
        );
      } else {
        cartaoResposta = data;

        // Verifica se requer autenticação 3DS
        if (data.requires3DS && data.threeDSecureUrl) {
          console.log("🔒 Transação requer autenticação 3DS");
          console.log("   URL:", data.threeDSecureUrl);
          console.log(
            "   Modo de exibição:",
            data.threeDSecureDisplayMode || "popup",
          );

          // Abre pop-up para autenticação 3DS
          abrirPopup3DS(data.threeDSecureUrl, data.txid);
        }
      }
    } catch (e) {
      console.error("Erro de rede ao chamar backend:", e);
      erroBackend = true;
      erroMensagem =
        "Não foi possível conectar ao servidor de pagamentos. Exibindo o PIX de fallback.";
    } finally {
      carregandoPix = false;
      carregandoCripto = false;
      carregandoCartao = false;
    }
  }

  // ===== Polling de status do PIX =====
  // Documentação: consultar /api/cobranca/txid/:txid a cada 5-10 segundos
  // até o status mudar para CONFIRMADA (máx. 60 tentativas = 5 minutos)
  function pararPollingPix() {
    if (intervaloPollingPix) {
      clearInterval(intervaloPollingPix);
      intervaloPollingPix = null;
    }
    tentativasPollingPix = 0;
  }

  // Consulta única de status; retorna o status final ou null se ainda aguardando
  async function consultarPixStatus(txid: string): Promise<string | null> {
    try {
      const res = await fetch(`${API_URL}/api/cobranca/txid/${txid}`, {
        headers: { Accept: "application/json" },
      });
      const data = await res.json();

      if (res.ok && data) {
        console.log("📊 Status da cobrança PIX:", data.status);
        pixStatusConsulta = data;
        if (pixResposta && pixResposta.txid === txid) {
          pixResposta.status = data.status;
        }

        if (data.status === "CONFIRMADA") {
          pixMensagem = {
            tipo: "sucesso",
            texto: "✅ Pagamento confirmado com sucesso!",
          };
          return data.status;
        }
        if (data.status === "NEGADA") {
          pixMensagem = {
            tipo: "erro",
            texto: "❌ Pagamento negado. Tente novamente.",
          };
          return data.status;
        }
        if (data.status === "CANCELADA") {
          pixMensagem = { tipo: "info", texto: "Cobrança cancelada." };
          return data.status;
        }
      }
    } catch (e) {
      console.error("Erro ao consultar status do PIX:", e);
    }
    return null;
  }

  function iniciarPollingPix(txid: string) {
    pararPollingPix();

    const MAX_TENTATIVAS = 60; // 60 x 5s = 5 minutos
    const INTERVALO = 5000; // 5 segundos

    intervaloPollingPix = window.setInterval(async () => {
      tentativasPollingPix++;

      const statusFinal = await consultarPixStatus(txid);
      if (statusFinal) {
        pararPollingPix();
        return;
      }

      if (tentativasPollingPix >= MAX_TENTATIVAS) {
        pararPollingPix();
        pixMensagem = {
          tipo: "info",
          texto: "⏳ Tempo de espera expirado. Verifique o pagamento manualmente.",
        };
      }
    }, INTERVALO);
  }

  // Botão "Verificar status agora" (fallback manual)
  async function verificarPixAgora() {
    if (!pixTxidConsulta || verificandoPix) return;
    verificandoPix = true;
    try {
      const statusFinal = await consultarPixStatus(pixTxidConsulta);
      if (!statusFinal) {
        pixMensagem = {
          tipo: "info",
          texto: "⏳ Ainda aguardando o pagamento. Tente novamente em alguns segundos.",
        };
      }
    } finally {
      verificandoPix = false;
    }
  }

  // Abre pop-up para autenticação 3DS
  function abrirPopup3DS(url: string, txid: string) {
    // Fecha pop-up anterior se existir
    if (popup3DS && !popup3DS.closed) {
      popup3DS.close();
    }

    // Abre novo pop-up
    popup3DS = window.open(
      url,
      "3DS Authentication",
      "width=500,height=600,scrollbars=yes,resizable=yes,menubar=no,toolbar=no,location=no",
    );

    if (!popup3DS) {
      alert(
        "⚠️ Pop-up bloqueado! Por favor, permita pop-ups para este site e tente novamente.",
      );
      return;
    }

    console.log("✅ Pop-up 3DS aberto");

    // Monitora fechamento do pop-up
    if (intervaloStatus3DS) {
      clearInterval(intervaloStatus3DS);
    }

    intervaloStatus3DS = window.setInterval(() => {
      if (popup3DS && popup3DS.closed) {
        console.log(
          "🔒 Pop-up 3DS fechado. Verificando status da transação...",
        );
        if (intervaloStatus3DS) {
          clearInterval(intervaloStatus3DS);
          intervaloStatus3DS = null;
        }
        popup3DS = null;

        // Consulta status da transação após fechamento do pop-up
        consultarStatusTransacao(txid);
      }
    }, 1000);

    // Timeout de segurança (5 minutos) — evita pop-ups abertos indefinidamente
    window.setTimeout(() => {
      if (popup3DS && !popup3DS.closed) {
        console.warn("⏱️ Tempo de autenticação 3DS expirado. Fechando pop-up.");
        popup3DS.close();
      }
    }, 300000);
  }

  // Consulta status da transação após autenticação 3DS
  async function consultarStatusTransacao(txid: string) {
    if (verificandoStatus3DS) {
      return; // Já está verificando
    }

    verificandoStatus3DS = true;
    console.log(`🔍 Consultando status da transação: ${txid}`);

    try {
      // Documentação: aguarda 2 segundos para o callback processar e,
      // em seguida, consulta a cada 5 segundos (máx. 30 tentativas = 2,5 min)
      let tentativas = 0;
      const maxTentativas = 30;
      const intervaloConsulta = 5000;
      const aposFechamentoPopUp = 2000;

      const consultar = async () => {
        tentativas++;
        console.log(`   Tentativa ${tentativas}/${maxTentativas}`);

        const res = await fetch(`${API_URL}/api/cobranca/txid/${txid}`, {
          headers: { Accept: "application/json" },
        });
        const data = await res.json();

        if (res.ok && data) {
          console.log("📊 Status da transação:", data.status);

          // Atualiza resposta do cartão com status atualizado
          if (cartaoResposta) {
            cartaoResposta.status = data.status;
            cartaoResposta.autorizacao =
              data.autorizacao || cartaoResposta.autorizacao;
          }

          // Se foi finalizada, para de verificar
          if (
            data.status === "CONFIRMADA" ||
            data.status === "NEGADA" ||
            data.status === "CANCELADA"
          ) {
            verificandoStatus3DS = false;
            console.log("✅ Transação finalizada:", data.status);

            if (data.status === "CONFIRMADA") {
              alert("✅ Pagamento confirmado com sucesso!");
            } else if (data.status === "NEGADA") {
              alert("❌ Pagamento negado. Verifique os dados do cartão.");
            } else {
              alert("ℹ️ Transação cancelada.");
            }
            return;
          }
        }

        // Se ainda não finalizou e não excedeu tentativas, tenta novamente
        if (tentativas < maxTentativas) {
          setTimeout(consultar, intervaloConsulta);
        } else {
          verificandoStatus3DS = false;
          console.warn(
            "⚠️ Timeout ao verificar status da transação. O callback pode estar processando.",
          );
          alert(
            "⏳ A transação está sendo processada. Verifique o status em alguns instantes.",
          );
        }
      };

      // Inicia primeira consulta 2 segundos após o fechamento do pop-up
      setTimeout(consultar, aposFechamentoPopUp);
    } catch (e) {
      console.error("Erro ao consultar status da transação:", e);
      verificandoStatus3DS = false;
    }
  }

  async function consultarPixPorTxid() {
    if (!pixTxidConsulta) {
      alert("Informe um TXID para consulta.");
      return;
    }
    try {
      carregandoPix = true;
      const res = await fetch(
        `${API_URL}/api/cobranca/txid/${pixTxidConsulta}`,
        { headers: { Accept: "application/json" } },
      );
      const data = await res.json();
      if (!res.ok) {
        alert(data.error || "Erro na consulta");
        return;
      }
      pixStatusConsulta = data;
    } catch (e) {
      console.error(e);
      alert("Erro de rede ao consultar cobrança");
    } finally {
      carregandoPix = false;
    }
  }

  async function confirmarCriptoPorHash() {
    if (!cryptoHash) {
      alert("Informe o hash da transação Stellar (testnet).");
      return;
    }
    try {
      carregandoConfirmacaoCripto = true;
      const txid = cryptoResposta?.txid || undefined;
      const res = await fetch(`${API_URL}/api/confirm-donation`, {
        method: "POST",
        headers: JSON_HEADERS,
        body: JSON.stringify({ hash: cryptoHash, txid }),
      });
      const data = await res.json();
      cryptoConfirmacao = data;
      if (!res.ok || !data.success) {
        alert(data.error || "Erro ao confirmar pagamento cripto");
      } else {
        localStorage.removeItem("pending_stellar_payment");
        alert("Pagamento cripto confirmado com sucesso.");
      }
    } catch (e) {
      console.error(e);
      alert("Erro de rede ao confirmar cripto");
    } finally {
      carregandoConfirmacaoCripto = false;
    }
  }

  async function verificarCriptoPorMemo() {
    // Usa o memo da resposta atual ou, se a página foi recarregada, o localStorage
    const pending = localStorage.getItem("pending_stellar_payment");
    const salvo = pending ? JSON.parse(pending) : null;
    const memo =
      cryptoResposta?.memo ||
      cryptoResposta?.txid ||
      salvo?.memo ||
      salvo?.txid;

    if (!memo) {
      alert(
        "Nenhum pagamento cripto pendente encontrado.\n\nSe você já fez um pagamento, ele pode ter sido confirmado automaticamente ou o localStorage foi limpo.\n\nVocê pode tentar verificar usando o hash da transação Stellar no campo acima.",
      );
      return;
    }
    try {
      carregandoConfirmacaoCripto = true;
      const res = await fetch(`${API_URL}/api/check-payment-by-memo`, {
        method: "POST",
        headers: JSON_HEADERS,
        body: JSON.stringify({ memo }),
      });
      const data = await res.json();
      cryptoConfirmacao = data;
      if (!res.ok || !data.success) {
        alert(data.message || data.error || "Pagamento não encontrado.");
      } else {
        localStorage.removeItem("pending_stellar_payment");
        alert("Pagamento cripto confirmado via memo.");
      }
    } catch (e) {
      console.error(e);
      alert("Erro de rede ao verificar por memo");
    } finally {
      carregandoConfirmacaoCripto = false;
    }
  }
</script>

<main class="page">
  <header class="header">
    <!-- <img class="headerbanner" src="https://solsticiodosom.com/logo.png" /> -->
    <h1>Financiamento Coletivo - Solstício do Som 33</h1>
  </header>

  {#if erroBackend}
    {#if erroMensagem}
      <div class="erro" role="alert">{erroMensagem}</div>
    {/if}
    <button
      class="btn-retry"
      on:click={() => {
        erroBackend = false;
        erroMensagem = "";
      }}
    >
      Tentar novamente
    </button>
    <Pixcopy></Pixcopy>
  {:else}
    {#if erroMensagem}
      <div class="erro" role="alert">{erroMensagem}</div>
    {/if}
    <section class="tabs">
      <button class:selected={aba === "pix"} on:click={() => (aba = "pix")}>
        <span class="tab-icon">💳</span> PIX
      </button>
      <button
        class:selected={aba === "cartao"}
        on:click={() => (aba = "cartao")}
      >
        <span class="tab-icon">💳</span> Cartão
      </button>
      <button
        class:selected={aba === "cripto"}
        on:click={() => (aba = "cripto")}
      >
        <span class="tab-icon">₿</span> Cripto
      </button>
    </section>

    <section class="common">
      <label>
        <span class="label-text">Valor</span>
        <div class="money-field">
          <span class="money-prefix">
            {aba === "cripto" ? cryptoCurrency : "R$"}
          </span>
          <input
            type="text"
            inputmode="decimal"
            class="money-input"
            bind:value={valorTexto}
            on:input={onValorInput}
            on:blur={onValorBlur}
            placeholder={aba === "cripto"
              ? cryptoCurrency === "USDC"
                ? "50,00"
                : "100,00"
              : "50,00"}
          />
        </div>
        {#if aba === "cripto"}
          <small>
            Opcional para cripto: se não informado, o valor será obtido da
            blockchain quando o pagamento for confirmado.
          </small>
        {/if}
      </label>

      <div class="doador-section">
        <h3>Tipo de Doação</h3>
        <div class="radio-group">
          <label class="radio-option">
            <input type="radio" bind:group={doacaoAnonima} value={true} />
            <span class="radio-label">
              <strong>Anônima</strong>
              <small>Doação sem identificação</small>
            </span>
          </label>
          <label class="radio-option">
            <input type="radio" bind:group={doacaoAnonima} value={false} />
            <span class="radio-label">
              <strong>Identificada</strong>
              <small>Com nome e WhatsApp</small>
            </span>
          </label>
        </div>

        {#if !doacaoAnonima}
          <div class="doador-fields">
            <label>
              <span class="label-text">Nome do Doador *</span>
              <input
                type="text"
                bind:value={nomeDoador}
                placeholder="Seu nome completo"
                required
              />
            </label>
            <label>
              <span class="label-text">WhatsApp *</span>
              <input
                type="text"
                bind:value={whatsappDoador}
                placeholder="5511999999999"
                pattern="[0-9]+"
                minlength="10"
                maxlength="15"
                required
              />
            </label>
          </div>
        {/if}
      </div>
    </section>

    {#if aba === "pix"}
      <section class="pix">
        <h2>PIX (e-Rede)</h2>
        <button on:click={() => gerarPagamento("PIX")} disabled={carregandoPix}>
          {carregandoPix ? "Gerando..." : "Gerar QR Code"}
        </button>

        {#if pixResposta}
          <!-- <h3>Resposta /api/gerar-pagamento</h3>
          <details style="margin-bottom: 20px;">
            <summary style="cursor: pointer; color: #666;"
              >Ver JSON completo (debug)</summary
            >
            <pre
              style="background: #f5f5f5; padding: 10px; border-radius: 5px; overflow-x: auto;">{JSON.stringify(
                pixResposta,
                null,
                2,
              )}</pre>
          </details> -->

          {#if pixResposta.qrCodeImage}
            <div
              class="qr-code-container"
              style="margin: 20px 0; text-align: center; padding: 20px; background: #e7f3ff; border-radius: 10px; border: 2px solid #007bff;"
            >
              <h3 style="margin-top: 0; color: #004085;">📱 QR Code PIX</h3>
              <p style="margin-bottom: 15px; color: #666;">
                Escaneie com seu app de pagamento (banco, carteira digital,
                etc.) para pagar automaticamente
              </p>
              <img
                src={qrSrc(pixResposta.qrCodeImage)}
                alt="QR Code PIX"
                style="max-width: 400px; width: 100%; border: 3px solid #007bff; border-radius: 8px; padding: 15px; background: white; box-shadow: 0 2px 10px rgba(0,0,0,0.1);"
              />
              {#if pixResposta.brCode}
                <div
                  style="margin-top: 20px; padding: 15px; background: #f8f9fa; border-radius: 8px;"
                >
                  <p
                    style="margin: 0 0 10px 0; font-weight: bold; color: #495057;"
                  >
                    Código PIX (Copiar e Colar):
                  </p>
                  <code
                    style="display: block; background: white; padding: 10px; border-radius: 4px; font-size: 0.85em; word-break: break-all; border: 1px solid #dee2e6;"
                  >
                    {pixResposta.brCode}
                  </code>
                  <button
                    on:click={() => {
                      navigator.clipboard.writeText(pixResposta.brCode);
                      alert("Código PIX copiado para a área de transferência!");
                    }}
                    style="margin-top: 10px; padding: 8px 16px; background: #28a745; color: white; border: none; border-radius: 5px; cursor: pointer; font-weight: 500;"
                  >
                    📋 Copiar Código PIX
                  </button>
                </div>
              {/if}
              <div
                style="margin-top: 15px; padding: 12px; background: #fff3cd; border-radius: 5px; border-left: 4px solid #ffc107;"
              >
                <p style="margin: 0; font-size: 0.9em; color: #856404;">
                  <strong>💡 Dica:</strong> Se o QR code não funcionar, copie o código
                  acima e cole no app de pagamento
                </p>
              </div>
            </div>
          {:else if pixResposta.brCode}
            <div
              class="qr-code-container"
              style="margin: 20px 0; text-align: center; padding: 20px; background: #fff3cd; border-radius: 10px; border: 2px solid #ffc107;"
            >
              <h3 style="margin-top: 0; color: #856404;">
                ⚠️ QR Code não disponível
              </h3>
              <p style="margin-bottom: 15px; color: #666;">
                Use o código abaixo para pagar:
              </p>
              <div
                style="padding: 15px; background: #f8f9fa; border-radius: 8px;"
              >
                <p
                  style="margin: 0 0 10px 0; font-weight: bold; color: #495057;"
                >
                  Código PIX (Copiar e Colar):
                </p>
                <code
                  style="display: block; background: white; padding: 10px; border-radius: 4px; font-size: 0.85em; word-break: break-all; border: 1px solid #dee2e6;"
                >
                  {pixResposta.brCode}
                </code>
                <button
                  on:click={() => {
                    navigator.clipboard.writeText(pixResposta.brCode);
                    alert("Código PIX copiado para a área de transferência!");
                  }}
                  style="margin-top: 10px; padding: 8px 16px; background: #28a745; color: white; border: none; border-radius: 5px; cursor: pointer; font-weight: 500;"
                >
                  📋 Copiar Código PIX
                </button>
              </div>
            </div>
          {/if}

          <div
            class="payment-info"
            style="margin: 20px 0; padding: 15px; background: #f8f9fa; border-radius: 8px;"
          >
            <h3>Informações do Pagamento</h3>
            <p>
              <strong>TXID:</strong> <code>{pixResposta.txid}</code>
            </p>
            {#if pixResposta.rede_tid}
              <p>
                <strong>TID (e-Rede):</strong>
                <code>{pixResposta.rede_tid}</code>
              </p>
            {/if}
            <p>
              <strong>Tipo:</strong>
              {pixResposta.tipo_pagamento}
            </p>
            <p>
              <strong>Valor:</strong> R$ {pixResposta.valor
                ? pixResposta.valor.toFixed(2)
                : "0.00"}
            </p>
            {#if pixResposta.expiracao}
              <p style="margin-top: 10px; font-size: 0.9em; color: #666;">
                ⏰ Este QR Code expira em {Math.floor(
                  pixResposta.expiracao / 60,
                )}
                minutos
              </p>
            {/if}
          </div>

          {@const stPix = pixResposta.status || "AGUARDANDO"}
          {@const stPixClass =
            stPix === "CONFIRMADA"
              ? "ok"
              : stPix === "NEGADA"
                ? "bad"
                : stPix === "CANCELADA"
                  ? "muted"
                  : "wait"}
          <div class="status-box">
            <h3>Status do Pagamento</h3>
            <p>
              <strong>Status:</strong>
              <span class="pill {stPixClass}">{stPix}</span>
            </p>
            {#if pixStatusConsulta && pixStatusConsulta.txid === pixResposta.txid}
              {#if pixStatusConsulta.campanhaId}
                <p class="polling-info">
                  <strong>Campanha:</strong>
                  {pixStatusConsulta.campanhaId}
                </p>
              {/if}
              {#if pixStatusConsulta.criadoEm}
                <p class="polling-info">
                  <strong>Criado em:</strong>
                  {formatarData(pixStatusConsulta.criadoEm)}
                </p>
              {/if}
              {#if pixStatusConsulta.atualizadoEm}
                <p class="polling-info">
                  <strong>Atualizado em:</strong>
                  {formatarData(pixStatusConsulta.atualizadoEm)}
                </p>
              {/if}
            {/if}
            {#if intervaloPollingPix !== null}
              <p class="polling-info">
                ⏳ Verificando o status automaticamente a cada 5 segundos
                (tentativa {tentativasPollingPix}/60)...
              </p>
            {/if}
            {#if pixMensagem}
              <p class="msg {pixMensagem.tipo}">{pixMensagem.texto}</p>
            {/if}
            <button
              class="btn-verificar"
              on:click={verificarPixAgora}
              disabled={verificandoPix}
            >
              {verificandoPix ? "Verificando..." : "Verificar status agora"}
            </button>
          </div>

          <!-- <h3>Consulta por TXID</h3>
          <label>
            TXID
            <input bind:value={pixTxidConsulta} />
          </label> -->
          <!-- <button on:click={consultarPixPorTxid} disabled={carregandoPix}>
            {carregandoPix
              ? "Consultando..."
              : "Consultar /api/cobranca/txid/:txid"}
          </button> -->
        {/if}
      </section>
    {:else if aba === "cartao"}
      <section class="cartao">
        <h2>Cartão (e-Rede)</h2>

        <h3>1. Dados do Cartão</h3>
        <label>
          Número do Cartão
          <input
            type="text"
            bind:value={cartaoNumero}
            on:input={onNumeroCartaoInput}
            placeholder="0000 0000 0000 0000"
            maxlength="19"
          />
          {#if cartaoBandeiraDetectada}
            <small style="color: #28a745; font-weight: 500;">
              ✅ Bandeira detectada: <strong
                >{cartaoBandeiraDetectada.toUpperCase()}</strong
              >
            </small>
          {:else if cartaoNumero.replace(/\s/g, "").length >= 4}
            <small style="color: #ffc107;">
              ⚠️ Bandeira não identificada. Verifique o número do cartão.
            </small>
          {:else}

        <small>A receptibilidade para cartões internacionais contempla apenas a modalidade crédito à vista.</small>
          {/if}
        </label>
        {#if cartaoBandeiraDetectada}
          <div
            style="padding: 10px; background: #e7f3ff; border-radius: 6px; border-left: 4px solid #007bff; margin-bottom: 1rem;"
          >
            <p style="margin: 0; font-size: 0.9em; color: #004085;">
              <strong>Bandeira detectada:</strong>
              {cartaoBandeiraDetectada.toUpperCase()}
              {#if cartaoBandeiraDetectada === "visa"}
                <br />Visa: 13-19 dígitos, começa com 4
              {:else if cartaoBandeiraDetectada === "mastercard"}
                <br />Mastercard: 16 dígitos, começa com 5
              {:else if cartaoBandeiraDetectada === "elo"}
                <br />Elo: 16 dígitos
              {/if}
            </p>
          </div>
        {/if}
        <label>
          Nome do Portador
          <input
            type="text"
            bind:value={cartaoNome}
            placeholder="NOME COMPLETO"
          />
        </label>
        <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 1rem;">
          <label>
            Mês de Expiração
            <input type="number" min="1" max="12" bind:value={cartaoMes} />
          </label>
          <label>
            Ano de Expiração
            <input
              type="number"
              min={new Date().getFullYear()}
              bind:value={cartaoAno}
            />
          </label>
        </div>
        <label>
          CVV
          <input
            type="text"
            bind:value={cartaoCVV}
            placeholder="123"
            maxlength="4"
          />
        </label>
        <label>
          Email do Portador
          <input type="email" bind:value={cartaoEmail} />
        </label>

        <div style="display:none !important" class="cartoes-teste">
          <p><strong>Cartões de Teste (Sandbox e-Rede):</strong></p>
          <p style="font-size: 0.85em; color: #666; margin: 0.5rem 0;">
            Clique nos botões abaixo para preencher automaticamente. A bandeira
            será detectada automaticamente.
          </p>

          <details
            style="margin: 1rem 0; border: 1px solid #dee2e6; border-radius: 6px; padding: 0.5rem;"
          >
            <summary style="cursor: pointer; font-weight: 500; padding: 0.5rem;"
              >Visa</summary
            >
            <div
              style="display: flex; gap: 0.5rem; flex-wrap: wrap; padding: 0.5rem;"
            >
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "4235647728025682";
                  cartaoNome = "TESTE VISA CREDITO";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "CREDITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  }
                }}
              >
                Visa Crédito
              </button>
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "4761120000000148";
                  cartaoNome = "TESTE VISA DEBITO";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "DEBITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  }
                }}
              >
                Visa Débito
              </button>
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "4895370010000005";
                  cartaoNome = "TESTE VISA TOKEN";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "CREDITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  }
                }}
              >
                Visa Crédito (Token)
              </button>
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "4824810010000006";
                  cartaoNome = "TESTE VISA DEBITO TOKEN";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "DEBITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  }
                }}
              >
                Visa Débito (Token)
              </button>
            </div>
          </details>

          <details
            style="margin: 1rem 0; border: 1px solid #dee2e6; border-radius: 6px; padding: 0.5rem;"
          >
            <summary style="cursor: pointer; font-weight: 500; padding: 0.5rem;"
              >Mastercard</summary
            >
            <div
              style="display: flex; gap: 0.5rem; flex-wrap: wrap; padding: 0.5rem;"
            >
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "5448280000000007";
                  cartaoNome = "TESTE MASTERCARD CREDITO";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "CREDITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  }
                }}
              >
                Mastercard Crédito
              </button>
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "5277696455399733";
                  cartaoNome = "TESTE MASTERCARD DEBITO";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "DEBITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  }
                }}
              >
                Mastercard Débito
              </button>
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "2223020000000005";
                  cartaoNome = "TESTE MASTERCARD BIN2 CREDITO";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "CREDITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  }
                }}
              >
                Mastercard BIN2 Crédito
              </button>
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "2223000148400010";
                  cartaoNome = "TESTE MASTERCARD BIN2 DEBITO";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "DEBITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  }
                }}
              >
                Mastercard BIN2 Débito
              </button>
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "2223000250000004";
                  cartaoNome = "TESTE MASTERCARD BIN2 TOKEN";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "CREDITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  }
                }}
              >
                Mastercard BIN2 Crédito (Token)
              </button>
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "5204970000000007";
                  cartaoNome = "TESTE MASTERCARD BIN2 DEBITO TOKEN";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "DEBITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  }
                }}
              >
                Mastercard BIN2 Débito (Token)
              </button>
            </div>
          </details>

          <details
            style="margin: 1rem 0; border: 1px solid #dee2e6; border-radius: 6px; padding: 0.5rem;"
          >
            <summary style="cursor: pointer; font-weight: 500; padding: 0.5rem;"
              >Elo</summary
            >
            <div
              style="display: flex; gap: 0.5rem; flex-wrap: wrap; padding: 0.5rem;"
            >
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "4389351648020055";
                  cartaoNome = "TESTE ELO CREDITO";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "CREDITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  }
                }}
              >
                Elo Crédito
              </button>
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "4514166653413658";
                  cartaoNome = "TESTE ELO DEBITO";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "DEBITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  }
                }}
              >
                Elo Débito
              </button>
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "4389356784017450";
                  cartaoNome = "TESTE ELO DEBITO TOKEN";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "DEBITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  }
                }}
              >
                Elo Débito (Token)
              </button>
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "4389358876174389";
                  cartaoNome = "TESTE ELO CREDITO TOKEN";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "CREDITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  }
                }}
              >
                Elo Crédito (Token)
              </button>
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "5067230000009011";
                  cartaoNome = "TESTE ELO DEBITO 2";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "DEBITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  }
                }}
              >
                Elo Débito 2
              </button>
            </div>
          </details>

          <details
            style="margin: 1rem 0; border: 1px solid #dee2e6; border-radius: 6px; padding: 0.5rem;"
          >
            <summary style="cursor: pointer; font-weight: 500; padding: 0.5rem;"
              >Outras Bandeiras</summary
            >
            <div
              style="display: flex; gap: 0.5rem; flex-wrap: wrap; padding: 0.5rem;"
            >
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "6062825624254001";
                  cartaoNome = "TESTE HIPERCARD";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "CREDITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  } else {
                    cartaoBandeira = "hipercard";
                    cartaoBandeiraDetectada = "hipercard";
                  }
                }}
              >
                Hipercard
              </button>
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "6370950847866501";
                  cartaoNome = "TESTE HIPER";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "CREDITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  } else {
                    cartaoBandeira = "hiper";
                    cartaoBandeiraDetectada = "hiper";
                  }
                }}
              >
                Hiper
              </button>
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "36490101441625";
                  cartaoNome = "TESTE DINERS";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "CREDITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  } else {
                    cartaoBandeira = "diners";
                    cartaoBandeiraDetectada = "diners";
                  }
                }}
              >
                Diners
              </button>
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "3569990012290937";
                  cartaoNome = "TESTE JCB";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "CREDITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  } else {
                    cartaoBandeira = "jcb";
                    cartaoBandeiraDetectada = "jcb";
                  }
                }}
              >
                JCB
              </button>
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "3572000100200142753";
                  cartaoNome = "TESTE JCB 19";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "CREDITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  } else {
                    cartaoBandeira = "jcb";
                    cartaoBandeiraDetectada = "jcb";
                  }
                }}
              >
                JCB (19 dígitos)
              </button>
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "371341553758128";
                  cartaoNome = "TESTE AMEX";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "1234";
                  cartaoTipo = "CREDITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  } else {
                    cartaoBandeira = "amex";
                    cartaoBandeiraDetectada = "amex";
                  }
                }}
              >
                Amex
              </button>
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "6367600001405019";
                  cartaoNome = "TESTE CREDZ";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "CREDITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  } else {
                    cartaoBandeira = "credz";
                    cartaoBandeiraDetectada = "credz";
                  }
                }}
              >
                Credz
              </button>
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "6042034400069940";
                  cartaoNome = "TESTE CABAL";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "CREDITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  } else {
                    cartaoBandeira = "cabal";
                    cartaoBandeiraDetectada = "cabal";
                  }
                }}
              >
                Cabal
              </button>
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "6364142000000122";
                  cartaoNome = "TESTE SOROCRED";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "CREDITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  } else {
                    cartaoBandeira = "sorocred";
                    cartaoBandeiraDetectada = "sorocred";
                  }
                }}
              >
                Sorocred
              </button>
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "6280281038975334";
                  cartaoNome = "TESTE CREDSYSTEM";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "CREDITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  } else {
                    cartaoBandeira = "credsystem";
                    cartaoBandeiraDetectada = "credsystem";
                  }
                }}
              >
                Credsystem
              </button>
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "6031828795629272";
                  cartaoNome = "TESTE BANESCARD";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "CREDITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  } else {
                    cartaoBandeira = "banescard";
                    cartaoBandeiraDetectada = "banescard";
                  }
                }}
              >
                Banescard
              </button>
            </div>
          </details>

          <details
            style="margin: 1rem 0; border: 1px solid #dee2e6; border-radius: 6px; padding: 0.5rem;"
          >
            <summary style="cursor: pointer; font-weight: 500; padding: 0.5rem;"
              >Vouchers</summary
            >
            <div
              style="display: flex; gap: 0.5rem; flex-wrap: wrap; padding: 0.5rem;"
            >
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "5041758436269362";
                  cartaoNome = "TESTE ELO VOUCHER";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "CREDITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  } else {
                    cartaoBandeira = "elo";
                    cartaoBandeiraDetectada = "elo";
                  }
                }}
              >
                Elo Voucher
              </button>
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "4514166603616681";
                  cartaoNome = "TESTE TICKET";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "CREDITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  } else {
                    cartaoBandeira = "ticket";
                    cartaoBandeiraDetectada = "ticket";
                  }
                }}
              >
                Ticket
              </button>
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "4389357063526690";
                  cartaoNome = "TESTE ALELO";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "CREDITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  } else {
                    cartaoBandeira = "alelo";
                    cartaoBandeiraDetectada = "alelo";
                  }
                }}
              >
                Alelo
              </button>
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "6363688827373622";
                  cartaoNome = "TESTE SODEXO";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "CREDITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  } else {
                    cartaoBandeira = "sodexo";
                    cartaoBandeiraDetectada = "sodexo";
                  }
                }}
              >
                Sodexo
              </button>
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "5284776885068867";
                  cartaoNome = "TESTE CAJU";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "CREDITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  } else {
                    cartaoBandeira = "caju";
                    cartaoBandeiraDetectada = "caju";
                  }
                }}
              >
                Caju
              </button>
              <button
                type="button"
                class="btn-teste"
                on:click={() => {
                  cartaoNumero = "5490630354637860";
                  cartaoNome = "TESTE FLEX";
                  cartaoMes = 1;
                  cartaoAno = 2035;
                  cartaoCVV = "123";
                  cartaoTipo = "CREDITO";
                  const bandeiraDetectada = detectarBandeira(cartaoNumero);
                  if (bandeiraDetectada) {
                    cartaoBandeira = bandeiraDetectada;
                    cartaoBandeiraDetectada = bandeiraDetectada;
                  } else {
                    cartaoBandeira = "flex";
                    cartaoBandeiraDetectada = "flex";
                  }
                }}
              >
                Flex
              </button>
            </div>
          </details>
        </div>

        {#if erroValidacaoCartao}
          <div class="erro">{erroValidacaoCartao}</div>
        {/if}

        <div style="display:none" class="info-box">
          <p><strong>ℹ️ Fluxo Automático:</strong></p>
          <ul>
            <li>O backend tokeniza automaticamente (Visa/Mastercard)</li>
            <li>3DS/DataOnly é aplicado automaticamente quando necessário</li>
            <li>
              Zero Dollar Authorization valida o cartão antes da transação
            </li>
          </ul>
        </div>

        <h3>Configurar Transação</h3>
        <label>
          Tipo
          <select bind:value={cartaoTipo}>
            <option value="CREDITO">Crédito</option>
            <option value="DEBITO">Débito</option>
          </select>
        </label>
        {#if cartaoTipo === "CREDITO"}
          <label>
            Parcelas
            <input type="number" min="1" max="12" bind:value={cartaoParcelas} />
          </label>
        {/if}

        <p class="aviso-3ds">
          🔒 Se a transação exigir autenticação, um pop-up da e-Rede será
          aberto automaticamente. Conclua a autenticação nele e mantenha esta
          página aberta até a confirmação.
        </p>

        <button
          on:click={() => gerarPagamento(cartaoTipo)}
          disabled={carregandoCartao}
        >
          {carregandoCartao ? "Processando..." : "Doar"}
        </button>

        {#if cartaoResposta}
          <!-- <h3>Resposta /api/gerar-pagamento</h3> -->

          {#if cartaoResposta.requires3DS && cartaoResposta.threeDSecureUrl}
            <div
              style="margin: 20px 0; padding: 15px; background: #e7f3ff; border-radius: 8px; border: 2px solid #007bff;"
            >
              <h4 style="margin-top: 0; color: #004085;">
                🔒 Autenticação 3DS Necessária
              </h4>
              <p style="margin-bottom: 10px; color: #666;">
                Um pop-up foi aberto para autenticação 3DS. Complete a
                autenticação no pop-up.
              </p>
              {#if popup3DS && !popup3DS.closed}
                <p style="color: #28a745; font-weight: 500;">
                  ✅ Pop-up aberto - Complete a autenticação
                </p>
              {:else if verificandoStatus3DS}
                <p style="color: #ffc107; font-weight: 500;">
                  ⏳ Verificando status da transação...
                </p>
              {:else}
                <p style="color: #666; font-size: 0.9em;">
                  ℹ️ Pop-up fechado. Status sendo verificado automaticamente.
                </p>
              {/if}
              {#if cartaoResposta.threeDSecureDisplayMode}
                <p style="font-size: 0.85em; color: #666; margin-top: 10px;">
                  <strong>Modo:</strong>
                  {cartaoResposta.threeDSecureDisplayMode}
                </p>
              {/if}
            </div>
          {/if}

          <!-- <details style="margin-bottom: 20px;">
            <summary style="cursor: pointer; color: #666;"
              >Ver JSON completo (debug)</summary
            >
            <pre
              style="background: #f5f5f5; padding: 10px; border-radius: 5px; overflow-x: auto;">{JSON.stringify(
                cartaoResposta,
                null,
                2,
              )}</pre>
          </details> -->

          {#if cartaoResposta.status}
            {@const statusStyle =
              cartaoResposta.status === "CONFIRMADA"
                ? "background: #d4edda; color: #155724;"
                : cartaoResposta.status === "PENDENTE_3DS"
                  ? "background: #fff3cd; color: #856404;"
                  : cartaoResposta.status === "NEGADA"
                    ? "background: #f8d7da; color: #721c24;"
                    : "background: #e2e3e5; color: #383d41;"}
            <div
              style="margin: 20px 0; padding: 15px; background: #f8f9fa; border-radius: 8px;"
            >
              <h4>Status da Transação</h4>
              <p>
                <strong>Status:</strong>
                <span
                  style="padding: 4px 8px; border-radius: 4px; font-weight: 500; {statusStyle}"
                >
                  {cartaoResposta.status}
                </span>
              </p>
              <p>
                <strong>Tipo:</strong>
                {cartaoResposta.tipo_pagamento}
              </p>
              {#if cartaoResposta.rede_tid}
                <p>
                  <strong>TID (e-Rede):</strong>
                  <code>{cartaoResposta.rede_tid}</code>
                </p>
              {/if}
              {#if cartaoResposta.autorizacao}
                <p>
                  <strong>Autorização:</strong>
                  {cartaoResposta.autorizacao.codigo || "N/A"} - {cartaoResposta
                    .autorizacao.status || "N/A"}
                </p>
                {#if cartaoResposta.autorizacao.bandeira}
                  <p>
                    <strong>Bandeira:</strong>
                    {cartaoResposta.autorizacao.bandeira}
                  </p>
                {/if}
              {/if}
              {#if cartaoResposta.parcelas}
                <p>
                  <strong>Parcelas:</strong>
                  {cartaoResposta.parcelas}x
                </p>
              {/if}
              {#if cartaoResposta.txid}
                <p>
                  <strong>TXID:</strong> <code>{cartaoResposta.txid}</code>
                </p>
              {/if}
              {#if cartaoResposta.valor}
                <p>
                  <strong>Valor:</strong> R$ {cartaoResposta.valor.toFixed(2)}
                </p>
              {/if}
            </div>
          {/if}
        {/if}
      </section>
    {:else}
      <section class="cripto">
        <h2>Cripto (Stellar)</h2>

        <div class="aviso-cripto">
          <strong>⚠️ Importante:</strong>
          <p>
            Por favor, mantenha esta página aberta até a confirmação do
            pagamento (aprox. 5 segundos).
          </p>
          <p>
            Se você fechar a página antes da confirmação, use o botão "Verificar
            via memo" abaixo para validar o pagamento.
          </p>
        </div>

        <label>
          Moeda
          <select bind:value={cryptoCurrency}>
            <option value="USDC">USDC</option>
            <option value="XLM">XLM</option>
          </select>
        </label>

        <button
          on:click={() => gerarPagamento("CRIPTO")}
          disabled={carregandoCripto}
        >
          {carregandoCripto ? "Gerando..." : "Doar"}
        </button>

        {#if cryptoResposta}
          <!-- <h3>Resposta /api/gerar-pagamento</h3>
          <details style="margin-bottom: 20px;">
            <summary style="cursor: pointer; color: #666;"
              >Ver JSON completo (debug)</summary
            >
            <pre
              style="background: #f5f5f5; padding: 10px; border-radius: 5px; overflow-x: auto;">{JSON.stringify(
                cryptoResposta,
                null,
                2,
              )}</pre>
          </details> -->

          {#if cryptoResposta.currency === "USDC"}
            <div class="aviso-trustline" role="alert">
              <strong>⚠️ Importante - Trustline USDC:</strong>
              <p>
                Para enviar USDC, sua carteira Stellar precisa ter a
                <strong>trustline configurada</strong> para USDC. Se você ainda
                não configurou, adicione o ativo USDC na sua carteira antes de
                enviar o pagamento — sem a trustline, a transação falhará.
              </p>
              <p>
                <strong>Issuer:</strong>
                <code>{USDC_ISSUER}</code>
              </p>
              <p>
                💡 XLM não requer trustline (alternativa mais simples para
                usuários iniciantes).
              </p>
            </div>
          {/if}

          {#if cryptoResposta.qr_code_address && cryptoResposta.qr_code_memo}
            <div
              class="qr-code-container"
              style="margin: 20px 0; text-align: center; padding: 20px; background: #e7f3ff; border-radius: 10px; border: 2px solid #007bff;"
            >
              <h3 style="margin-top: 0; color: #004085;">
                📱 Escaneie os QR Codes Separados
              </h3>
              <p style="margin-bottom: 20px; color: #666;">
                <strong>Método recomendado para Freighter:</strong> Escaneie primeiro
                o endereço, depois o memo
              </p>

              <div
                style="display: flex; gap: 20px; justify-content: center; flex-wrap: wrap;"
              >
                <div style="flex: 1; min-width: 300px; max-width: 400px;">
                  <h4 style="color: #007bff; margin-bottom: 10px;">
                    1️⃣ QR Code do Endereço
                  </h4>
                  <p
                    style="font-size: 0.85em; color: #666; margin-bottom: 10px;"
                  >
                    Escaneie este QR code no Freighter para preencher o endereço
                    automaticamente
                  </p>
                  <img
                    src={cryptoResposta.qr_code_address}
                    alt="QR Code - Endereço Stellar"
                    style="max-width: 100%; border: 3px solid #007bff; border-radius: 8px; padding: 15px; background: white; box-shadow: 0 2px 10px rgba(0,0,0,0.1);"
                  />
                  <p
                    style="font-size: 0.75em; color: #666; margin-top: 8px; word-break: break-all;"
                  >
                    <strong>Endereço:</strong>
                    {cryptoResposta.recipient_address}
                  </p>
                </div>

                <div style="flex: 1; min-width: 300px; max-width: 400px;">
                  <h4 style="color: #28a745; margin-bottom: 10px;">
                    2️⃣ QR Code do Memo
                  </h4>
                  <p
                    style="font-size: 0.85em; color: #666; margin-bottom: 10px;"
                  >
                    Escaneie este QR code para copiar o memo e preencher
                    manualmente no Freighter
                  </p>
                  <img
                    src={cryptoResposta.qr_code_memo}
                    alt="QR Code - Memo"
                    style="max-width: 100%; border: 3px solid #28a745; border-radius: 8px; padding: 15px; background: white; box-shadow: 0 2px 10px rgba(0,0,0,0.1);"
                  />
                  <p
                    style="font-size: 0.75em; color: #666; margin-top: 8px; word-break: break-all;"
                  >
                    <strong>Memo:</strong>
                    {cryptoResposta.memo}
                  </p>
                </div>
              </div>

              <div
                style="margin-top: 20px; padding: 15px; background: #fff3cd; border-radius: 5px; border-left: 4px solid #ffc107;"
              >
                <p style="margin: 0; font-size: 0.9em; color: #856404;">
                  <strong>📝 Instruções:</strong><br />
                  1. Abra o Freighter e vá em "Send" (Enviar)<br />
                  2. Escaneie o <strong>QR Code do Endereço</strong> (1️⃣) - o
                  endereço será preenchido automaticamente<br />
                  3. Preencha o <strong>valor</strong> manualmente:
                  <strong
                    >{cryptoResposta.valor} {cryptoResposta.currency}</strong
                  ><br />
                  4. Escaneie o <strong>QR Code do Memo</strong> (2️⃣) ou copie o
                  memo manualmente<br />
                  5. Cole o memo no campo "Memo" do Freighter<br />
                  6. Complete o pagamento
                </p>
              </div>

              {#if cryptoResposta.stellar_uri}
                <div style="margin-top: 20px;">
                  <a
                    href={cryptoResposta.stellar_uri}
                    target="_blank"
                    style="display: inline-block; padding: 12px 24px; background: #007bff; color: white; text-decoration: none; border-radius: 5px; font-weight: bold;"
                  >
                    🔗 Abrir na Carteira Stellar
                  </a>
                  <p style="font-size: 0.85em; color: #666; margin-top: 10px;">
                    💡 Abre o pagamento automaticamente no Freighter, Lobstr ou
                    outra carteira Stellar instalada.
                  </p>
                  <code
                    style="display: block; background: #f5f5f5; padding: 8px; border-radius: 4px; font-size: 0.8em; word-break: break-all; margin-top: 5px;"
                  >
                    {cryptoResposta.stellar_uri}
                  </code>
                </div>
              {/if}
            </div>
          {:else if cryptoResposta.qr_code && cryptoResposta.qr_code.length > 0}
            <div
              class="qr-code-container"
              style="margin: 20px 0; text-align: center; padding: 20px; background: #f0f0f0; border-radius: 10px;"
            >
              <h3 style="margin-top: 0;">📱 Escaneie o QR Code para Pagar</h3>
              <p style="margin-bottom: 15px; color: #666;">
                Escaneie com sua carteira Stellar (Freighter, Lobstr, etc.) para
                pagar automaticamente
              </p>
              {#if cryptoResposta.qr_code_alt}
                <div style="margin-bottom: 25px;">
                  <p
                    style="font-size: 0.9em; color: #28a745; margin-bottom: 10px; font-weight: bold;"
                  >
                    🔄 <strong>QR Code Alternativo</strong> (recomendado para Freighter):
                  </p>
                  <img
                    src={cryptoResposta.qr_code_alt}
                    alt="QR Code Stellar Payment (Alternativo)"
                    style="max-width: 400px; width: 100%; border: 3px solid #28a745; border-radius: 8px; padding: 15px; background: white; box-shadow: 0 2px 10px rgba(0,0,0,0.1);"
                  />
                  <p style="font-size: 0.8em; color: #666; margin-top: 8px;">
                    ✅ Este QR code <strong>inclui o memo</strong> (necessário
                    para identificar a transação)
                    <br />⚠️ Apenas não inclui memo_type (melhor compatibilidade
                    com Freighter)
                  </p>
                </div>
              {/if}

              <div>
                <p style="font-size: 0.9em; color: #666; margin-bottom: 10px;">
                  QR Code Padrão (com memo_type):
                </p>
                <img
                  src={cryptoResposta.qr_code}
                  alt="QR Code Stellar Payment"
                  style="max-width: 400px; width: 100%; border: 3px solid #007bff; border-radius: 8px; padding: 15px; background: white; box-shadow: 0 2px 10px rgba(0,0,0,0.1);"
                />
              </div>
              {#if cryptoResposta.stellar_uri}
                <div style="margin-top: 20px;">
                  <a
                    href={cryptoResposta.stellar_uri}
                    target="_blank"
                    style="display: inline-block; padding: 12px 24px; background: #007bff; color: white; text-decoration: none; border-radius: 5px; font-weight: bold; margin-bottom: 10px;"
                  >
                    🔗 Abrir na Carteira Stellar
                  </a>
                  <p style="font-size: 0.85em; color: #666; margin-top: 10px;">
                    💡 Dica: Se o QR code não funcionar, copie o URI abaixo e
                    cole no Freighter:
                  </p>
                  <code
                    style="display: block; background: #f5f5f5; padding: 8px; border-radius: 4px; font-size: 0.8em; word-break: break-all; margin-top: 5px;"
                  >
                    {cryptoResposta.stellar_uri}
                  </code>
                </div>
              {/if}
            </div>
          {:else if cryptoResposta.stellar_uri}
            <div
              class="qr-code-container"
              style="margin: 20px 0; text-align: center; padding: 20px; background: #fff3cd; border-radius: 10px; border: 2px solid #ffc107;"
            >
              <h3 style="margin-top: 0;">⚠️ QR Code não disponível</h3>
              <p style="margin-bottom: 15px;">
                Use o botão abaixo para abrir diretamente na sua carteira
                Stellar:
              </p>
              <a
                href={cryptoResposta.stellar_uri}
                target="_blank"
                style="display: inline-block; padding: 12px 24px; background: #007bff; color: white; text-decoration: none; border-radius: 5px; font-weight: bold;"
              >
                🔗 Abrir na Carteira Stellar
              </a>
            </div>
          {/if}

          <div
            class="payment-info"
            style="margin: 20px 0; padding: 15px; background: #f8f9fa; border-radius: 8px;"
          >
            <h3>Informações do Pagamento</h3>
            <p>
              <strong>TXID:</strong> <code>{cryptoResposta.txid}</code>
            </p>
            <p>
              <strong>Tipo:</strong>
              {cryptoResposta.tipo_pagamento}
            </p>
            <p>
              <strong>Status:</strong>
              {cryptoResposta.status || "AGUARDANDO"}
            </p>
            <p>
              <strong>Valor:</strong>
              {cryptoResposta.valor}
              {cryptoResposta.currency}
            </p>
            <p>
              <strong>Endereço:</strong>
              <code>{cryptoResposta.recipient_address}</code>
            </p>
            <p>
              <strong>Memo:</strong> <code>{cryptoResposta.memo}</code>
            </p>
            {#if cryptoResposta.network}
              <p>
                <strong>Rede:</strong>
                {cryptoResposta.network}
              </p>
            {/if}
            {#if cryptoResposta.horizon_url}
              <p>
                <strong>Horizon:</strong>
                <code>{cryptoResposta.horizon_url}</code>
              </p>
            {/if}
            {#if cryptoResposta.stellar_uri_alt}
              <p>
                <strong>URI alternativo:</strong>
                <code>{cryptoResposta.stellar_uri_alt}</code>
              </p>
            {/if}
            <p style="margin-top: 10px; font-size: 0.9em; color: #666;">
              ⚠️ Se não usar o QR code, envie manualmente para o endereço acima
              com o memo especificado.
            </p>
          </div>

          <h3>Confirmação automática (hash conhecido)</h3>
          <p>
            Após pagar na testnet, copie o <strong>hash</strong> da transação
            Stellar e informe abaixo para chamar
            <code>/api/confirm-donation</code>.
          </p>
          <label>
            Hash da transação Stellar
            <input bind:value={cryptoHash} />
          </label>
          <button
            on:click={confirmarCriptoPorHash}
            disabled={carregandoConfirmacaoCripto}
          >
            {carregandoConfirmacaoCripto
              ? "Confirmando..."
              : "Confirmar via /api/confirm-donation"}
          </button>
        {/if}

        <h3>Verificação Manual</h3>
        <p>
          Use este botão se você fez uma doação mas a página foi fechada antes
          da confirmação. O backend verifica o pagamento na blockchain pelo
          memo.
        </p>
        <button
          on:click={verificarCriptoPorMemo}
          disabled={carregandoConfirmacaoCripto}
        >
          {carregandoConfirmacaoCripto
            ? "Verificando..."
            : "Já paguei, verificar agora"}
        </button>

        {#if cryptoConfirmacao}
          <h3>Resposta confirmação cripto</h3>
          <pre>{JSON.stringify(cryptoConfirmacao, null, 2)}</pre>
        {/if}
      </section>
    {/if}
  {/if}
</main>

<style>
    :global(body) {
      margin: 0;
      padding: 0;
      background:#e1d7ce;
      min-height: 100vh;
      font-family: URW Gothic, BlinkMacSystemFont, "Segoe UI", Roboto,
        "Helvetica Neue", Arial, sans-serif;
    }

    .page {
      max-width: 1000px;
      margin: 0 auto;
      padding: 2rem 1rem;
    }

    .header {
      text-align: center;
      color: #efece8;
      margin-bottom: 2rem;
    }

    .header h1 {
      margin: 0 0 0.5rem 0;
      font-size: 2.5rem;
      font-weight: 700;

      color: black;
      font-size: 2rem;
      margin-top: 15px;
    }

    .subtitle {
      margin: 0;
      opacity: 0.9;
      font-size: 1.1rem;
    }

    section {
      margin-top: 1.5rem;
      padding: 1.5rem;
      border-radius: 12px;
      background: white;
      box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    }

    section h2 {
      margin: 0 0 1rem 0;
      color: #1f2937;
      font-size: 1.5rem;
      font-weight: 600;
    }

    section h3 {
      margin: 1.5rem 0 0.75rem 0;
      color: #374151;
      font-size: 1.25rem;
      font-weight: 600;
    }

    section h4 {
      margin: 1rem 0 0.5rem 0;
      color: #4b5563;
      font-size: 1rem;
      font-weight: 600;
    }

    /* Element | http://localhost:5173/ */

    .headerbanner {
      max-width: 90%;
    }

    .cartoes-teste summary {
      color: black;
    }


    :root {
        --bg: #ffffff;
          --surface: #f7f6f3;
          --surface-alt: #f0efeb;
          --border: #474747;
          --border-light: #dcdcdc;
          --text: #3f3d3d;
          --text-muted: #737373;
          --primary: #60474b;
          --primary-hover: #60474b;
          --success-bg: #e8f0e8;
          --success-text: #385b3d;
          --error-bg: #f5e9e7;
          --error-text: #914b43;
          --warning-bg: #f4f0e3;
          --warning-text: #806b37;
    }

    * {
      box-sizing: border-box;
    }

    .tabs {
      display: flex;
      gap: 0.5rem;
      margin-bottom: 1.5rem;
      padding: 0;
      background: transparent;
      border-radius: 0;
      box-shadow: none;
    }

    .tabs button {
      flex: 1;
      padding: 0.85rem 1.25rem;
      border: 1px solid var(--border);
      border-radius: 8px;
      background: var(--surface);
      color: var(--text-muted);
      cursor: pointer;
      font-weight: 600;
      font-size: 0.9rem;
      transition: background 0.15s, color 0.15s;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 0.5rem;
    }

    .tabs button:hover {
      background: var(--surface-alt);
      color: white;
    }

    .tabs button.selected {
      background: var(--primary);
      color: white;
      border-color: var(--primary);
      box-shadow: none;
    }

    .tab-icon {
      font-size: 1.1rem;
    }

    label {
      display: block;
      margin-bottom: 0.85rem;
      color: var(--text);
    }

    .label-text {
      display: block;
      margin-bottom: 0.45rem;
      color: #555;
      font-weight: 600;
      font-size: 0.85rem;
    }

    input[type="text"],
    input[type="number"],
    input[type="email"],
    select {
      width: 100%;
      padding: 0.8rem 0.9rem;
      margin-top: 0.25rem;
      border-radius: 6px;
      border: 1px solid var(--border);
      font-size: 0.95rem;
      transition: border-color 0.15s, background 0.15s;
      background: white;
      color: var(--text);
    }

    input:focus,
    select:focus {
      outline: none;
      border-color: #777;
      box-shadow: 0 0 0 2px rgba(0, 0, 0, 0.05);
    }

    /* Entrada de dinheiro (moeda) */
    .money-field {
      display: flex;
      align-items: stretch;
      margin-top: 0.25rem;
      border: 1px solid var(--border);
      border-radius: 6px;
      background: white;
      overflow: hidden;
      transition: border-color 0.15s, box-shadow 0.15s;
    }

    .money-field:focus-within {
      outline: none;
      border-color: #777;
      box-shadow: 0 0 0 2px rgba(0, 0, 0, 0.05);
    }

    .money-prefix {
      display: flex;
      align-items: center;
      padding: 0 0.75rem;
      background: var(--surface-alt);
      color: var(--text-muted);
      font-weight: 600;
      font-size: 0.9rem;
      border-right: 1px solid var(--border-light);
      white-space: nowrap;
      user-select: none;
    }

    .money-field .money-input {
      flex: 1;
      min-width: 0;
      width: auto;
      margin-top: 0;
      padding: 0.8rem 0.9rem;
      border: none;
      border-radius: 0;
      text-align: right;
      font-variant-numeric: tabular-nums;
      letter-spacing: 0.02em;
    }

    .money-field .money-input:focus {
      outline: none;
      border: none;
      box-shadow: none;
    }

    .doador-section {
      margin-top: 1.5rem;
      padding-top: 1.5rem;
      border-top: 1px solid var(--border-light);
    }

    .doador-section h3 {
      margin: 0 0 1rem;
      color: var(--text);
      font-size: 1.05rem;
      font-weight: 600;
    }

    .radio-group {
      display: flex;
      gap: 0.75rem;
      margin-bottom: 1rem;
    }

    .radio-option {
      flex: 1;
      display: flex;
      align-items: center;
      gap: 0.75rem;
      padding: 1rem;
      border: 1px solid var(--border);
      border-radius: 6px;
      cursor: pointer;
      transition: background 0.15s, border-color 0.15s;
      background: white;
    }

    .radio-option:hover {
      border-color: #aaa;
      background: var(--surface);
    }

    .radio-option input[type="radio"] {
      width: auto;
      margin: 0;
      accent-color: var(--primary);
      cursor: pointer;
    }

    .radio-option input[type="radio"]:checked + .radio-label {
      color: var(--text);
    }

    .radio-label {
      display: flex;
      flex-direction: column;
      gap: 0.25rem;
    }

    .radio-label strong {
      color: var(--text);
      font-size: 0.95rem;
    }

    .radio-label small {
      color: var(--text-muted);
      font-size: 0.8rem;
    }

    .doador-fields {
      margin-top: 1rem;
      padding: 1rem;
      background: var(--surface);
      border-radius: 6px;
      border: 1px solid var(--border-light);
    }

    button {
      padding: 0.85rem 1.25rem;
      border-radius: 8px;
      border: 1px solid var(--primary);
      background: var(--primary);
      color: white;
      cursor: pointer;
      font-weight: 600;
      font-size: 0.9rem;
      transition: background 0.15s, border-color 0.15s;
      box-shadow: none;
    }

    button:hover:not(:disabled) {
      background: var(--primary-hover);
      border-color: var(--primary-hover);
      box-shadow: none;
      transform: none;
    }

    button:active:not(:disabled) {
      background: #444;
      transform: none;
    }

    button:disabled {
      opacity: 0.5;
      cursor: not-allowed;
      transform: none;
    }

    pre {
      background: #252525;
      color: #e5e5e5;
      padding: 1rem;
      border-radius: 6px;
      font-size: 0.85rem;
      overflow-x: auto;
      line-height: 1.5;
      margin-top: 0.75rem;
    }

    code {
      background: var(--surface-alt);
      color: #555;
      padding: 0.2rem 0.4rem;
      border-radius: 3px;
      font-size: 0.9em;
      font-family: "Monaco", "Menlo", "Ubuntu Mono", monospace;
    }

    p {
      color: #555;
      line-height: 1.6;
      margin: 0.75rem 0;
    }

    small {
      display: block;
      font-size: 0.75rem;
      color: var(--text-muted);
      margin-top: 0.25rem;
    }

    .erro {
      background: var(--error-bg);
      color: var(--error-text);
      padding: 0.85rem;
      border-radius: 5px;
      margin: 0.5rem 0;
      border: 1px solid #ead5d1;
    }

    .btn-retry {
      margin: 0.5rem 0 1rem;
      padding: 0.65rem 1.1rem;
      font-size: 0.85rem;
    }

    .status-box {
      margin: 20px 0;
      padding: 15px;
      background: var(--surface);
      border: 1px solid var(--border-light);
      border-radius: 6px;
    }

    .status-box h3 {
      margin-top: 0;
      color: var(--text);
    }

    .pill {
      display: inline-block;
      padding: 4px 10px;
      border-radius: 4px;
      font-weight: 600;
      font-size: 0.8rem;
    }

    .pill.ok {
      background: var(--success-bg);
      color: var(--success-text);
    }

    .pill.bad {
      background: var(--error-bg);
      color: var(--error-text);
    }

    .pill.wait {
      background: var(--warning-bg);
      color: var(--warning-text);
    }

    .pill.muted {
      background: var(--surface-alt);
      color: #555;
    }

    .polling-info {
      font-size: 0.9em;
      color: var(--text-muted);
      margin: 0.5rem 0;
    }

    .msg {
      padding: 0.7rem 0.85rem;
      border-radius: 5px;
      font-weight: 500;
      margin: 0.5rem 0;
      font-size: 0.9rem;
    }

    .msg.sucesso {
      background: var(--success-bg);
      color: var(--success-text);
    }

    .msg.erro {
      background: var(--error-bg);
      color: var(--error-text);
    }

    .msg.info {
      background: var(--warning-bg);
      color: var(--warning-text);
    }

    .btn-verificar {
      padding: 0.65rem 1.1rem;
      font-size: 0.85rem;
      background: var(--surface-alt);
      color: var(--text);
      border: 1px solid var(--border);
      box-shadow: none;
      margin-top: 0.5rem;
    }

    .btn-verificar:hover:not(:disabled) {
      background: #e5e4df;
      border-color: #ccc;
      box-shadow: none;
      transform: none;
    }

    .aviso-3ds {
      background: #f0f1f2;
      border-left: 3px solid #777;
      border-radius: 4px;
      padding: 10px 12px;
      font-size: 0.9rem;
      color: #444;
      margin: 1rem 0;
    }

    .aviso-trustline {
      background: var(--warning-bg);
      border: 1px solid #e5dcc1;
      border-radius: 5px;
      padding: 12px;
      margin: 16px 0;
      color: var(--warning-text);
    }

    .aviso-trustline strong {
      color: #66552e;
    }

    .aviso-trustline p {
      margin: 8px 0 0;
      color: var(--warning-text);
      font-size: 0.95em;
    }

    .aviso-trustline p:first-of-type {
      margin-top: 8px;
    }

    .aviso-trustline code {
      word-break: break-all;
    }

    .cartoes-teste {
      background: var(--surface);
      padding: 1rem;
      border: 1px solid var(--border-light);
      border-radius: 5px;
      margin: 1rem 0;
    }

    .cartoes-teste p {
      margin: 0 0 0.5rem;
      font-size: 0.9rem;
    }

    .btn-teste {
      padding: 0.45rem 0.8rem;
      font-size: 0.85rem;
      background: white;
      border: 1px solid var(--border);
      border-radius: 5px;
      cursor: pointer;
      color: var(--text);
      margin-top: 0;
    }

    .btn-teste:hover {
      background: var(--surface-alt);
      border-color: #ccc;
    }

    .info-box {
      background: #f3f3f1;
      border: 1px solid var(--border);
      border-radius: 5px;
      padding: 1rem;
      margin: 1rem 0;
      color: #444;
    }

    .info-box p {
      margin: 0 0 0.5rem;
      font-weight: 600;
    }

    .info-box ul {
      margin: 0.5rem 0 0;
      padding-left: 1.5rem;
    }

    .info-box li {
      margin: 0.25rem 0;
      font-size: 0.9rem;
    }

    .aviso-cripto {
      background: var(--warning-bg);
      border: 1px solid #e5dcc1;
      border-radius: 6px;
      padding: 1rem;
      margin-bottom: 1.5rem;
      color: var(--warning-text);
    }

    .aviso-cripto strong {
      display: block;
      margin-bottom: 0.5rem;
      font-size: 1rem;
      color: #66552e;
    }

    .aviso-cripto p {
      margin: 0.5rem 0 0;
      font-size: 0.9rem;
      line-height: 1.5;
    }

    .aviso-cripto p:first-of-type {
      margin-top: 0.75rem;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      background: white;
      border: 1px solid var(--border);
      border-radius: 6px;
      overflow: hidden;
    }

    thead {
      background: var(--surface-alt);
    }

    th {
      padding: 0.85rem;
      text-align: left;
      color: #555;
      font-size: 0.75rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      border-bottom: 1px solid var(--border);
    }

    td {
      padding: 0.85rem;
      color: var(--text);
      font-size: 0.9rem;
      border-bottom: 1px solid var(--border-light);
    }

    tbody tr:last-child td {
      border-bottom: none;
    }

    @media (max-width: 640px) {
      .page {
        padding: 1rem 0.5rem;
      }

      .header h1 {
        font-size: 2rem;
      }

      .radio-group {
        flex-direction: column;
      }

      .tabs {
        flex-direction: column;
      }
    }

</style>
