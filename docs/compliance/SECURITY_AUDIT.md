# Auditoria de segurança

Produto **Mobile Games for M17** · 2026-12-12 (America/Sao_Paulo)

Repositório [eternosonido-debug/mobilegamesform17](https://github.com/eternosonido-debug/mobilegamesform17) · ref examinada `main` · SHA `38c55b78b3362ea47e1e5b309a7d9d4008683ae0`.

Coleção Linux voltada para portátil M17. Comercialização e territórios pendentes.

| ID | Controle | Estado | Evidência ou justificativa |
| --- | --- | --- | --- |
| S01 | Dependências e advisories da árvore da versão | NÃO VERIFICADO | Evidência disponível insuficiente para concluir este controle na versão distribuída. |
| S02 | Segredos no código, histórico e ambientes | NÃO VERIFICADO | Evidência disponível insuficiente para concluir este controle na versão distribuída. |
| S03 | RLS habilitada em tabelas examinadas | NÃO APLICÁVEL | Controle específico de sb fora do canal ou fluxo identificado no escopo. Reavaliar em nova versão. |
| S04 | RLS CRUD, acesso anônimo, autenticado, administração e isolamento | NÃO APLICÁVEL | Controle específico de sb fora do canal ou fluxo identificado no escopo. Reavaliar em nova versão. |
| S05 | Autenticação, autorização, acesso API e limites de abuso | NÃO VERIFICADO | Evidência disponível insuficiente para concluir este controle na versão distribuída. |
| S06 | Uploads, downloads e tratamento de arquivos sensíveis | NÃO VERIFICADO | Evidência disponível insuficiente para concluir este controle na versão distribuída. |
| S07 | Validação, SQLi, XSS, CORS e erros redigidos | NÃO VERIFICADO | Evidência disponível insuficiente para concluir este controle na versão distribuída. |
| S08 | HTTPS, certificados, VPS, Docker, proxy e separação de ambientes | NÃO VERIFICADO | Evidência disponível insuficiente para concluir este controle na versão distribuída. |
| S09 | Storage e regras de buckets | NÃO APLICÁVEL | Controle específico de sb fora do canal ou fluxo identificado no escopo. Reavaliar em nova versão. |
| S10 | RPC, Edge Functions, views e SECURITY DEFINER | NÃO APLICÁVEL | Controle específico de sb fora do canal ou fluxo identificado no escopo. Reavaliar em nova versão. |
| S11 | Backups, restauração, retenção de logs e minimização | NÃO VERIFICADO | Evidência disponível insuficiente para concluir este controle na versão distribuída. |
| S12 | CI/CD, escopos e promoção de artefatos | NÃO VERIFICADO | Evidência disponível insuficiente para concluir este controle na versão distribuída. |
| S13 | OAuth, redirecionamentos, chaves privilegiadas e configurações Auth | NÃO APLICÁVEL | Controle específico de sb fora do canal ou fluxo identificado no escopo. Reavaliar em nova versão. |
| B01 | Bluetooth, permissões, SDKs, etiquetas e comunicação | NÃO APLICÁVEL | Controle específico de ble fora do canal ou fluxo identificado no escopo. Reavaliar em nova versão. |
| B02 | Compartilhamento e isolamento de equipes | NÃO APLICÁVEL | Controle específico de ble fora do canal ou fluxo identificado no escopo. Reavaliar em nova versão. |
| I01 | IA, dados enviados, retenção e treinamento pelos provedores | NÃO APLICÁVEL | Controle específico de ia fora do canal ou fluxo identificado no escopo. Reavaliar em nova versão. |
| I02 | Avisos e limitações do conteúdo gerado | NÃO APLICÁVEL | Controle específico de ia fora do canal ou fluxo identificado no escopo. Reavaliar em nova versão. |
| I03 | Prompt injection, confidencialidade e moderação | NÃO APLICÁVEL | Controle específico de ia fora do canal ou fluxo identificado no escopo. Reavaliar em nova versão. |
| I04 | Custos e prevenção de abuso de provedores | NÃO APLICÁVEL | Controle específico de ia fora do canal ou fluxo identificado no escopo. Reavaliar em nova versão. |
| X03 | Videomonitoramento, RTSP/stream, notificações e acesso a câmeras | NÃO APLICÁVEL | Controle específico de cam fora do canal ou fluxo identificado no escopo. Reavaliar em nova versão. |


## Limitações

A análise usou evidências estáticas e metadados autorizados. Build instalado, App Store Connect, Play Console, fluxos em sandbox, tráfego real, ambientes completos e mercados precisam de captura de evidência quando aplicáveis. A validação de isolamento usa revisão defensiva de configuração e catálogo nesta etapa. Testes de intrusão e reprodução de vulnerabilidades ficaram fora da execução. Os percentuais representam requisitos examinados dentro deste escopo.

## Referências consultadas em 2026-12-12

### Segurança

- [OWASP ASVS 5.x](https://owasp.org/www-project-application-security-verification-standard/)
- [OWASP MASVS, versão online](https://mas.owasp.org/MASVS/)
- [OWASP API Security Top 10, edição 2023](https://owasp.org/API-Security/)
- [Supabase, Data API e RLS — documentação online](https://supabase.com/docs/guides/api/securing-your-api)
- [Supabase, Storage — documentação online](https://supabase.com/docs/guides/storage/security/access-control)
- [Supabase changelog](https://supabase.com/changelog.md)
