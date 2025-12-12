<script lang="ts">
  import { onMount } from "svelte";
  import Pixcopy from "./pixcopy.svelte";

  /**
   * Página mock em Svelte para testar os fluxos de pagamento
   * Backend: VERCEL (definir VITE_API_URL no .env do frontend)
   *
   * Exemplo .env.local no seu projeto Svelte:
   * VITE_API_URL=https://seu-backend.vercel.app
   *
   * O cid (ID da campanha) deve vir da URL: ?cid=1
   */

  const API_URL = "https://financiamentosolsticio.vercel.app";

  type TipoPagamento = "PIX" | "CREDITO" | "DEBITO" | "CRIPTO";

  let aba: "pix" | "cartao" | "cripto" = "pix";

  // Estado comum
  // Lê cid da URL (?cid=1)
  let cid = "campanha-01"; // Valor padrão
  let valor = 50.0;
  let doacaoAnonima = true;
  let nomeDoador = "";
  let whatsappDoador = "";
  let erroBackend = false;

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
    };
  });

  // PIX
  let pixResposta: any = null;
  let pixTxidConsulta = "";
  let pixStatusConsulta: any = null;
  let carregandoPix = false;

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

  async function gerarPagamento(tipo: TipoPagamento) {
    try {
      if (tipo === "PIX") {
        carregandoPix = true;
      } else if (tipo === "CRIPTO") {
        carregandoCripto = true;
      } else {
        carregandoCartao = true;
      }

      const body: any = {
        tipo_pagamento: tipo,
        valor,
        cid,
      };

      // Adiciona dados do doador apenas se não for anônimo
      if (!doacaoAnonima) {
        if (!nomeDoador || !whatsappDoador) {
          alert("Para doação identificada, preencha nome e WhatsApp.");
          if (tipo === "PIX") {
            carregandoPix = false;
          } else if (tipo === "CRIPTO") {
            carregandoCripto = false;
          } else {
            carregandoCartao = false;
          }
          return;
        }
        body.doador = {
          anonimo: false,
          nome: nomeDoador,
          whatsapp: whatsappDoador,
        };
      } else {
        body.doador = {
          anonimo: true,
        };
      }

      if (tipo === "CREDITO" || tipo === "DEBITO") {
        // Valida dados do cartão
        if (!validarDadosCartao()) {
          carregandoCartao = false;
          return;
        }

        // Envia dados do cartão - backend faz tokenização e 3DS automaticamente
        body.tipo_pagamento = cartaoTipo;
        body.cartao = {
          cardNumber: cartaoNumero.replace(/\s/g, ""),
          cardholderName: cartaoNome,
          expirationMonth: cartaoMes,
          expirationYear: cartaoAno,
          securityCode: cartaoCVV,
          email: cartaoEmail,
          bandeira: cartaoBandeira,
          kind: cartaoTipo.toLowerCase(),
        };
        if (cartaoTipo === "CREDITO") {
          body.parcelas = cartaoParcelas;
        }
      }

      if (tipo === "CRIPTO") {
        body.currency = cryptoCurrency;
      }

      try {
      } catch (error) {}

      const res = await fetch(`${API_URL}/api/gerar-pagamento`, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(body),
      });

      const data = await res.json();

      if (!res.ok || !data.success) {
        console.error("Erro ao gerar pagamento:", data);
        erroBackend = true;
        // alert(data.error || "Erro ao gerar pagamento");
        return;
      }

      if (tipo === "PIX") {
        pixResposta = data;
        pixTxidConsulta = data.txid;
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
      console.log("pixerro");
      console.error(e);
      erroBackend = true;
      // alert("Erro de rede ao chamar backend");
    } finally {
      carregandoPix = false;
      carregandoCripto = false;
      carregandoCartao = false;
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
  }

  // Consulta status da transação após autenticação 3DS
  async function consultarStatusTransacao(txid: string) {
    if (verificandoStatus3DS) {
      return; // Já está verificando
    }

    verificandoStatus3DS = true;
    console.log(`🔍 Consultando status da transação: ${txid}`);

    try {
      // Tenta consultar algumas vezes (o callback pode demorar alguns segundos)
      // Reduzido para 5 tentativas com intervalo de 2s = máximo 10 segundos de polling
      // Isso é suficiente porque o callback 3DS geralmente processa em 1-3 segundos
      let tentativas = 0;
      const maxTentativas = 5; // Reduzido de 10 para 5 (máximo 10 segundos de polling)
      const intervaloConsulta = 2000; // 2 segundos

      const consultar = async () => {
        tentativas++;
        console.log(`   Tentativa ${tentativas}/${maxTentativas}`);

        const res = await fetch(`${API_URL}/api/cobranca/txid/${txid}`);
        const data = await res.json();

        if (res.ok && data) {
          console.log("📊 Status da transação:", data.status);

          // Atualiza resposta do cartão com status atualizado
          if (cartaoResposta) {
            cartaoResposta.status = data.status;
            cartaoResposta.autorizacao =
              data.autorizacao || cartaoResposta.autorizacao;
          }

          // Se foi confirmada ou negada, para de verificar
          if (data.status === "CONFIRMADA" || data.status === "NEGADA") {
            verificandoStatus3DS = false;
            console.log("✅ Transação finalizada:", data.status);

            if (data.status === "CONFIRMADA") {
              alert("✅ Pagamento confirmado com sucesso!");
            } else {
              alert("❌ Pagamento negado. Verifique os dados do cartão.");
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

      // Inicia primeira consulta após 2 segundos
      setTimeout(consultar, intervaloConsulta);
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
        headers: { "Content-Type": "application/json" },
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
    const pending = localStorage.getItem("pending_stellar_payment");
    if (!pending) {
      alert(
        "Nenhum pagamento cripto pendente encontrado no localStorage.\n\nSe você já fez um pagamento, ele pode ter sido confirmado automaticamente ou o localStorage foi limpo.\n\nVocê pode tentar verificar usando o hash da transação Stellar no campo acima.",
      );
      return;
    }
    const payment = JSON.parse(pending);
    const memo = payment.memo || payment.txid;
    try {
      carregandoConfirmacaoCripto = true;
      const res = await fetch(`${API_URL}/api/check-payment-by-memo`, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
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
    <img class="headerbanner" src="https://solsticiodosom.com/logo.png" />
    <h1>Financiamento Coletivo</h1>
  </header>

  {#if erroBackend}
    <Pixcopy></Pixcopy>
  {:else}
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
        <span class="label-text"
          >Valor {aba === "cripto"
            ? cryptoCurrency === "USDC"
              ? "(USDC)"
              : "(XLM)"
            : "(R$)"}</span
        >
        <input
          type="number"
          step="0.01"
          min="0.01"
          bind:value={valor}
          placeholder={aba === "cripto"
            ? cryptoCurrency === "USDC"
              ? "50.00"
              : "100.00"
            : "50.00"}
        />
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
          <h3>Resposta /api/gerar-pagamento</h3>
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
          </details>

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
                src={`data:image/png;base64,${pixResposta.qrCodeImage}`}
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
            <p>
              <strong>Valor:</strong> R$ {pixResposta.valor
                ? pixResposta.valor.toFixed(2)
                : "0.00"}
            </p>
            <p>
              <strong>Status:</strong>
              {pixResposta.status || "AGUARDANDO"}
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

          <h3>Consulta por TXID</h3>
          <label>
            TXID
            <input bind:value={pixTxidConsulta} />
          </label>
          <button on:click={consultarPixPorTxid} disabled={carregandoPix}>
            {carregandoPix
              ? "Consultando..."
              : "Consultar /api/cobranca/txid/:txid"}
          </button>

          {#if pixStatusConsulta}
            <h4>Resposta consulta</h4>
            <pre>{JSON.stringify(pixStatusConsulta, null, 2)}</pre>
          {/if}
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
            <small>
              Digite o número do cartão - a bandeira será detectada
              automaticamente
            </small>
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

        <button
          on:click={() => gerarPagamento(cartaoTipo)}
          disabled={carregandoCartao}
        >
          {carregandoCartao ? "Processando..." : "Doar"}
        </button>

        {#if cartaoResposta}
          <h3>Resposta /api/gerar-pagamento</h3>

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

          <details style="margin-bottom: 20px;">
            <summary style="cursor: pointer; color: #666;"
              >Ver JSON completo (debug)</summary
            >
            <pre
              style="background: #f5f5f5; padding: 10px; border-radius: 5px; overflow-x: auto;">{JSON.stringify(
                cartaoResposta,
                null,
                2,
              )}</pre>
          </details>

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
              {#if cartaoResposta.autorizacao}
                <p>
                  <strong>Autorização:</strong>
                  {cartaoResposta.autorizacao.codigo || "N/A"} - {cartaoResposta
                    .autorizacao.status || "N/A"}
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
          <h3>Resposta /api/gerar-pagamento</h3>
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
          </details>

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
          da confirmação.
        </p>
        <button
          on:click={verificarCriptoPorMemo}
          disabled={carregandoConfirmacaoCripto}
        >
          {carregandoConfirmacaoCripto
            ? "Verificando..."
            : "Confirmar Doação via Memo"}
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
    background: #afff00;
    background: linear-gradient(180deg, #afff00 67%, #fff);
    min-height: 100vh;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto,
      "Helvetica Neue", Arial, sans-serif;
  }

  .page {
    max-width: 1000px;
    margin: 0 auto;
    padding: 2rem 1rem;
  }

  .header {
    text-align: center;
    color: white;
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
  .tabs {
    display: flex;
    gap: 0.75rem;
    margin-bottom: 1.5rem;
    background: white;
    padding: 0.5rem;
    border-radius: 12px;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  }

  .tabs button {
    flex: 1;
    padding: 0.75rem 1.5rem;
    border-radius: 8px;
    border: 2px solid transparent;
    background: #f3f4f6;
    color: #6b7280;
    cursor: pointer;
    font-weight: 500;
    font-size: 0.95rem;
    transition: all 0.2s;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 0.5rem;
  }

  .tabs button:hover {
    background: #e5e7eb;
    color: #374151;
  }

  .tabs button.selected {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    border-color: transparent;
    box-shadow: 0 2px 8px rgba(102, 126, 234, 0.3);
  }

  .tab-icon {
    font-size: 1.2rem;
  }

  label {
    display: block;
    margin-bottom: 0.75rem;
  }

  .label-text {
    display: block;
    margin-bottom: 0.5rem;
    color: #374151;
    font-weight: 500;
    font-size: 0.9rem;
  }

  input[type="text"],
  input[type="number"],
  input[type="email"],
  select {
    width: 100%;
    padding: 0.75rem;
    margin-top: 0.25rem;
    border-radius: 8px;
    border: 2px solid #e5e7eb;
    font-size: 1rem;
    transition:
      border-color 0.2s,
      box-shadow 0.2s;
    background: white;
    color: #1f2937;
    box-sizing: border-box;
  }

  input:focus,
  select:focus {
    outline: none;
    border-color: #667eea;
    box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
  }

  .doador-section {
    margin-top: 1.5rem;
    padding-top: 1.5rem;
    border-top: 2px solid #e5e7eb;
  }

  .doador-section h3 {
    margin: 0 0 1rem 0;
    color: #1f2937;
    font-size: 1.1rem;
  }

  .radio-group {
    display: flex;
    gap: 1rem;
    margin-bottom: 1rem;
  }

  .radio-option {
    flex: 1;
    display: flex;
    align-items: center;
    gap: 0.75rem;
    padding: 1rem;
    border: 2px solid #e5e7eb;
    border-radius: 8px;
    cursor: pointer;
    transition: all 0.2s;
    background: white;
  }

  .radio-option:hover {
    border-color: #667eea;
    background: #f9fafb;
  }

  .radio-option input[type="radio"] {
    width: auto;
    margin: 0;
    cursor: pointer;
  }

  .radio-option input[type="radio"]:checked + .radio-label {
    color: #667eea;
  }

  .radio-label {
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
  }

  .radio-label strong {
    color: #1f2937;
    font-size: 1rem;
  }

  .radio-label small {
    color: #6b7280;
    font-size: 0.85rem;
  }

  .doador-fields {
    margin-top: 1rem;
    padding: 1rem;
    background: #f9fafb;
    border-radius: 8px;
    border: 2px dashed #e5e7eb;
  }

  button {
    padding: 0.875rem 1.75rem;
    border-radius: 8px;
    border: none;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    cursor: pointer;
    font-weight: 600;
    font-size: 1rem;
    transition: all 0.2s;
    box-shadow: 0 2px 4px rgba(102, 126, 234, 0.3);
  }

  button:hover:not(:disabled) {
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(102, 126, 234, 0.4);
  }

  button:active:not(:disabled) {
    transform: translateY(0);
  }

  button:disabled {
    opacity: 0.6;
    cursor: not-allowed;
    transform: none;
  }

  pre {
    background: #1f2937;
    color: #e5e7eb;
    padding: 1rem;
    border-radius: 8px;
    font-size: 0.85rem;
    overflow-x: auto;
    line-height: 1.5;
    margin-top: 0.75rem;
  }

  code {
    background: #f3f4f6;
    color: #dc2626;
    padding: 0.2rem 0.4rem;
    border-radius: 4px;
    font-size: 0.9em;
    font-family: "Monaco", "Menlo", "Ubuntu Mono", monospace;
  }

  p {
    color: #4b5563;
    line-height: 1.6;
    margin: 0.75rem 0;
  }

  small {
    display: block;
    font-size: 0.75rem;
    color: #6b7280;
    margin-top: 0.25rem;
  }

  .erro {
    background: #fee2e2;
    color: #991b1b;
    padding: 0.75rem;
    border-radius: 6px;
    margin: 0.5rem 0;
    border: 1px solid #fecaca;
  }

  .cartoes-teste {
    background: #f3f4f6;
    padding: 1rem;
    border-radius: 6px;
    margin: 1rem 0;
  }

  .cartoes-teste p {
    margin: 0 0 0.5rem 0;
    font-size: 0.9rem;
  }

  .btn-teste {
    padding: 0.4rem 0.8rem;
    font-size: 0.85rem;
    background: #f9fafb;
    border: 1px solid #d1d5db;
    border-radius: 4px;
    cursor: pointer;
    color: #374151;
    margin-top: 0;
  }

  .btn-teste:hover {
    background: #e5e7eb;
  }

  .info-box {
    background: #eff6ff;
    border: 1px solid #bfdbfe;
    border-radius: 6px;
    padding: 1rem;
    margin: 1rem 0;
    color: #1e40af;
  }

  .info-box p {
    margin: 0 0 0.5rem 0;
    font-weight: 500;
  }

  .info-box ul {
    margin: 0.5rem 0 0 0;
    padding-left: 1.5rem;
  }

  .info-box li {
    margin: 0.25rem 0;
    font-size: 0.9rem;
  }

  .aviso-cripto {
    background: #fef3c7;
    border: 2px solid #fbbf24;
    border-radius: 8px;
    padding: 1rem;
    margin-bottom: 1.5rem;
    color: #92400e;
  }

  .aviso-cripto strong {
    display: block;
    margin-bottom: 0.5rem;
    font-size: 1rem;
    color: #78350f;
  }

  .aviso-cripto p {
    margin: 0.5rem 0 0 0;
    font-size: 0.9rem;
    line-height: 1.5;
  }

  .aviso-cripto p:first-of-type {
    margin-top: 0.75rem;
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
