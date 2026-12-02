# Validação da interface Enterprise UI V2

A referência visual é a prancha **Interfaces principais** da validação final desktop. A base funcional é o commit 6c74e0c do repositório autorizado, o mesmo que estava ativo no Render antes da reformulação. Os valores e as empresas das capturas vêm de fixtures locais.

## Matriz de cobertura

| Área e rotas | Templates e componentes | Adaptação e verificação |
| --- | --- | --- |
| Entrada pública e adesão | landing, como_aderir, landing.css e landing.js | Hero centralizado, painel de demonstração na seção seguinte, gráficos e vídeo oficiais, planos e CTAs reais. Chromium e testes comerciais, de âncora e de navegação. |
| Autenticação e erros | auth/_layout, login, recuperar_senha, resetar_senha, primeiro_acesso, primeiro_acesso_token, logout, conta_encerrada e erro_simples | Marca em painel próprio, formulário claro e ordem adaptada à largura. Rotas de acesso exercitadas em Chromium com fixtures, além de testes de tokens, CSRF, mensagens e empresas canceladas. |
| Estrutura dos portais | base, _seletor_tema, _macros, nexo-tokens.css, nexo.css e nexo-tema-claro.css | Ferramentas de navegação, gaveta, notificações, tema salvo e link para aparência. Campos, tabelas, badges, alertas, modais e gráficos nos dois temas. |
| Cliente, Visão Geral e análise | cliente/dashboard, cliente/_painel, cliente/historico, cliente/analise e nexo-painel-cliente.css | Identificação da empresa, próximo passo e análise recente. Preservados filtros, paginação e dados da Inteligência Comercial, relatórios e indicadores. Navegação e gráficos verificados com dados locais. |
| Cliente, entrega e atendimento | cliente/upload, cliente/tickets, cliente/ticket_detalhe, cliente/guia, cliente/configuracoes, cliente/termos_pendentes, cliente/acesso_restrito e parciais de chat, guia e formulário | Upload, estados de homologação, chamados, conteúdo editorial, configurações e controle de acesso. Verificação de navegação, foco, estado de bloqueio e seleção/envio locais quando o ambiente de teste oferece o recurso. |
| Cliente, diagnóstico e planos | onboarding/diagnostico, auditoria, planos e upgrade | Cabeçalhos, cartões e métricas do Raio-X, recursos condicionados a plano e menu de planos. Navegação e bloqueio esperado no plano Bronze verificados. |
| Administrativo, painel e empresas | admin/dashboard, empresas, empresa_form, empresa_detalhe e lixeira | Carteira, alertas, gráficos, busca, estado vazio, cadastro e usuários vinculados. Painel e listas inspecionados em desktop e celular. |
| Administrativo, contratos e coberturas | admin/contratos, contrato_form, contrato_acao e cobertura_form | Listas, filtros, formulários, ações existentes e conteúdo contextual. Navegação e formulários verificados com fixtures. |
| Administrativo, análises e publicação | admin/analises, analises_gerenciar, analises_empresa, analise_form, upload, processar_resultado e relatorio_editor | Pendências, homologação, processamento, editor e ações de revisão/publicação. Inspeção de telas com fixture e testes dos fluxos existentes de revisão e snapshots. |
| Administrativo, suporte e gestão | admin/tickets, ticket_detalhe, configuracoes, diagnostico_email, termos_aceites, guia, guia_form, guia_previa, guia_limpeza e nexo-guia.css | Atendimento, preferências, diagnóstico, gestão de documentos e Personalizar Guia. Identidade compartilhada com estados e controles existentes. E-mails externos permaneceram fora da validação ao vivo. |

## Condições do ensaio

- Larguras principais de 1920, 1440, 1024, 768, 390 e 320 px, com capturas desktop e celular das quatro famílias principais e exemplos internos.
- Servidor Flask local, banco descartável e dependências CDN verificadas pelas cópias do ambiente de teste. Os testes de navegador usaram perfis ADMIN e CLIENTE de fixture.
- A segurança do ETL exige isolamento de recursos que o Windows não oferece. O ensaio local de processamento real que exercita essa exigência também falha no checkout original. A suíte Linux do repositório é a referência para esse cenário.
- O checkout não oferece leads, pré-cadastro, avaliação pública, moderação de depoimentos, documentos legais públicos ou o antigo Plano de Ação da referência como rotas ativas. A proposta preserva a disponibilidade real de cada fluxo. Os termos existentes integram o portal autenticado. O arquivo de deploy e os geradores de relatórios permanecem sob a configuração existente.
