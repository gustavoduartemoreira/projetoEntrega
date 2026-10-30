# Diagrama UML de máquina de estados — Encomenda

Estados e transições propostos a partir do plano DDD. A política exata para `EM_ESPERA`, expiração e extravio deve ser confirmada antes da implementação.

```mermaid
stateDiagram-v2
    [*] --> REGISTRADA: dados validados e encomenda persistida
    REGISTRADA --> NOTIFICADA: envio de chegada confirmado
    REGISTRADA --> EM_ESPERA: aguardando retirada
    NOTIFICADA --> EM_ESPERA: permanece disponível para retirada
    EM_ESPERA --> RETIRADA: retirada confirmada
    REGISTRADA --> RETIRADA: retirada confirmada antes da notificação
    NOTIFICADA --> RETIRADA: retirada confirmada
    EM_ESPERA --> EXPIRADA: prazo configurado atingido
    NOTIFICADA --> EXPIRADA: prazo configurado atingido
    REGISTRADA --> EXTRAVIADA: extravio registrado
    NOTIFICADA --> EXTRAVIADA: extravio registrado
    EM_ESPERA --> EXTRAVIADA: extravio registrado
    RETIRADA --> [*]
    EXPIRADA --> [*]
    EXTRAVIADA --> [*]
```

**Pontos a definir:** se `NOTIFICADA` é um estado transitório ou persistente em paralelo com `EM_ESPERA`; quais atores podem confirmar retirada ou extravio; e se uma encomenda expirada pode voltar a um estado ativo. A falha no envio da notificação deve ser registrada como resultado da notificação, sem afirmar entrega ao morador.
