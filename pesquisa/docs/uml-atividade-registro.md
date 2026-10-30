# Diagrama UML de atividades — Registro de encomenda

Fluxo comum aos canais de entrada WhatsApp, PWA e API. A confirmação humana é solicitada quando os dados estão incertos ou inconsistentes; uma leitura de código ausente não impede, por si só, a tentativa de OCR.

```mermaid
flowchart TD
    inicio((Início))
    canal{Selecionar canal de entrada}
    whatsapp[Receber foto via webhook WhatsApp]
    pwa[Capturar foto na PWA]
    api[Receber foto pela API]
    auth{Origem ou credencial autorizada?}
    rejeitar[Rejeitar solicitação e registrar ocorrência]
    validarImagem{Formato e imagem válidos?}
    novaFoto[Solicitar nova foto ou formato aceito]
    armazenar[Armazenar referência da imagem]
    codigo[Tentar ler QR Code e código de barras]
    ocr[Executar OCR complementar]
    comparar[Comparar leituras e validar dados com cadastro]
    suficiente{Dados suficientes e consistentes?}
    confirmar[Solicitar confirmação ou correção ao porteiro]
    confirmado{Dados confirmados e válidos?}
    registrar[Registrar encomenda, local e eventos]
    notificar[Solicitar notificação ao morador]
    resultado[Retornar resumo ao canal de origem]
    pendente[Manter pendência sem criar registro definitivo]
    falhaNotificacao[Registrar falha de notificação; preservar encomenda]
    fim((Fim))

    inicio --> canal
    canal --> whatsapp
    canal --> pwa
    canal --> api
    whatsapp --> auth
    pwa --> auth
    api --> auth
    auth -- Não --> rejeitar --> fim
    auth -- Sim --> validarImagem
    validarImagem -- Não --> novaFoto --> fim
    validarImagem -- Sim --> armazenar --> codigo --> ocr --> comparar --> suficiente
    suficiente -- Sim --> registrar
    suficiente -- Não --> confirmar --> confirmado
    confirmado -- Não --> pendente --> resultado
    confirmado -- Sim --> registrar
    registrar --> notificar
    notificar -- Sucesso --> resultado
    notificar -- Falha --> falhaNotificacao --> resultado
    resultado --> fim
```
