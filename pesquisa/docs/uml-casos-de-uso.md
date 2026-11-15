# Diagramas UML de casos de uso

Os casos de uso foram divididos por perfil para facilitar a leitura:

- [Diagrama do porteiro](./uml-casos-de-uso-porteiro.puml): registro por foto, confirmação de leitura, local de armazenamento e retirada.
- [Diagrama do morador](./uml-casos-de-uso-morador.puml): recebimento de notificação, consulta de status e confirmação de retirada por canal habilitado.
- [Diagrama do síndico](./uml-casos-de-uso-sindico.puml): consulta de status, histórico e relatórios.

Os arquivos `.puml` usam a notação de casos de uso do PlantUML. Os diagramas apresentam apenas as responsabilidades de cada perfil; WhatsApp, PWA e API são canais diferentes para iniciar o mesmo fluxo de registro.
