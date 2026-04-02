# Especificações (SPEC): BIM

## Invariantes (Regras de Negócio Invioláveis)
1. **Controle de Versão:** Somente a última versão aprovada ("LATEST") de uma planta pode ser servida pelos endpoints públicos aos mestres de obra.

## Contratos / Endpoints
### `GET /api/v1/bim/documents`
Lista documentos associados à obra.

### `GET /api/v1/bim/models`
Recupera as URIs necessárias para renderizar modelos 3D e integrações.
