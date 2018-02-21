Informações que devemos considerar ao finalizar uma tarefa/atividade e/ou sprint.

# **_1. HISTÓRIA DE USUÁRIO_**

>  _Itens devem ser validados antes/durante o sprint planning_

* A história de usuário selecionada para o sprint está completa/atualizada em relação ao tema do produto?
* Os detalhes da história e os critérios de aceitação são suficientes e compreendidos pelo time do desenvolvimento?
* A história está escrita no formato BDD (Gherkin)?
* Identificados e rastreadas as dependências da história de usuário?
* Identificadas, estimadas e selecionadas as tarefas para a história de usuário?

# **_2. PRODUCT BACKLOG ATUALIZADO_**
* Todos os recursos (histórias, funcionalidades, defeitos) não realizados durante o sprint foram adicionados de volta ao Product Backlog?
* Atualizado as Histórias de usuário do Product Backlog para próxima sprint?

# **_3. DESIGN_**
* A prototipação está completa de acordo com a história de usuário.
* A prototipação foi aprovada pelo Product Owner?
* Na ausência do protótipo, foi criado documentação suficiente para a história de usuário?

# **_4. CÓDIGO-FONTE_**

## _4.1 BACKEND_
> _Projeto_
* 60% de cobertura dos testes unitários do projeto foi atingida utilizando a ferramenta kahlan?
* Gerado evidência para comprovação do item acima?

> _Codificação_
* O código fonte foi revisado, conforme documento 'Tilix-Code_Review'?
* A implementação está contemplando todos os cenários descritos na história de usuário?
* Identificados novos cenários, e os mesmos foram atualizados na história de usuário?
* Criados testes unitários para a implementação?
* Testes unitários foram validados pelo time de teste? (identificar outros possíveis cenários)
* 90% de cobertura dos testes unitários da história de usuário utilizando a ferramenta kahlan?
* Gerado evidência para comprovação do item acima?
* Criada a documentação de API/Core necessária para iniciar/apoiar os testes manuais?

> _Deploy/Ambiente_
* O deploy foi gerado utilizando a estrutura de integração contínua?
* Gerado o log de execução do commit na ferramenta (Circle CI e BuddyBuild)?
* Criado ambiente para iniciar testes manuais?
* Caso necessário, foi criado massa de dados para os testes?

## _4.2 MOBILE_

> _Projeto (iOS/Android)_
* A porcentagem do code coverage do projeto não foi diminuido e está dentro do acordado?
* Gerado evidência para comprovação do item acima?

> _Codificação (iOS/Android)_
* A implementação está contemplando todos os cenários descritos na história de usuário?
* Identificados novos cenários, e os mesmos foram atualizados na história de usuário?
* Criados testes unitários para a implementação?
* 70% de cobertura dos testes unitários para as classes criadas?
* Gerado evidência para comprovação do item acima?
* Realizado Code Review conforme documento e comentado (caso necessário)?
* Testes unitários validados pelo time de teste (identificar outros possíveis cenários)?
* A feature foi aprovada pelo designer?
* Documentado o passo-a-passo para realizar os testes manuais?
* Documentado pendências para ser possível realizar teste manual (API, Emails Gmail/Outlook)?

> _iOS Codificação_
* Código está de acordo com as regras definidas no SwiftLint?
* Simulado o código em todos os tamanhos de telas do iOS iPhone (SE, 8, 8S, X)? (verificar snapshoot tests de UI para automatizar esse passo)
* Simulado o código na versão mínima do iOS (10.2)?
* (Ferramenta de Integração) realizou alpha deploy para testes internos?

> _Android Codificação_
* Código está de acordo com as regras definidas no Lint?
* Simulado o código em todos os tamanhos de telas do Android (MDPI até XXHDPI)? (verificar snapshoot tests de UI para automatizar esse passo)
* Simulado o código na versão mínima do Android (SDK 19)
* (Ferramenta de Integração) realizou alpha deploy para testes internos?

# **_5. DEFEITOS_**

> _Durante o registro do defeito_
* O título do erro identifica claramente o problema?
* As etapas de reprodução do defeitos são claras e mínimas?
* Adicionado evidências para apoiar a equipe de desenvolvimento/teste no entendimento do problema?
* O defeito especifica um único problema?
* O defeito está linkado com a história de usuário relacionada?

> _Implementação da Correção do defeito_
* Caso necessário, criado novos casos de testes unitários?

> _Após a correção do Defeito._
* Realizado teste de confirmação do defeito?
* Gerada a evidência (imagem/video) da correção do defeito?

# **_6. TESTES_**

> _Início dos testes_
* Criados casos de testes em conformidade com os cenários de aceitação da história de usuário?
* Identificados e detalhados os casos de testes de aceitação do usuário (UAT)?

> _Durante a execução dos testes_
* Identificados e relatados os problemas de integração/compilação na build?
* Realizados testes exploratórios suficientes na funcionalidade em testes?
* Executado os testes manuais e os mesmos foram aprovados?
* Relatados todos os defeitos identificados para a história?
* Para a história implementada foram executados os testes de aceitação do usuário (UAT)?
* Caso necessário, foram executados e aprovados os testes de integração?
* Não existe erro crítico ou impeditivo (blocker) na funcionalidade vinculado à história de usuário?
* Realizado testes de regressão na funcionalidade em teste?

> Plataforma/Versão 
* Executados testes na plataforma IOS - versão mínima 10.2?
* Executados testes na plataforma Android - versão mínima sdk 15?
* Executados testes na plataforma Web - Chrome, Firefox, Safari?

> _Término do teste_
* Coletado as métricas dos testes?
* Gerado as evidências de execução dos casos de testes vinculados à história de usuário?
* Todo _testware_ (casos, evidências, relatórios, defeitos, etc) foram arquivados?
* História de Usuário aprovada pelo Product Owner na Reunião de Demonstração (Sprint Review)?

# **_7. ENCERRAMENTO DO SPRINT_**
* Todas as Histórias de usuário/Tarefas foram marcados como finalizado/concluído (**Done**)?
* Antes de encerrar as tarefas, as horas restantes foram alteradas para 0 (zero)?
* Toda a documentação de natureza técnica e comercial foram revisadas e aprovadas?
* Gerado o incremento do sprint?
* Levantado as lições aprendidas e ações de melhorias (sprint Retrospective)?
* Todos os defeitos conhecidos foram registrados e relatados?
* O gráfico Burndown foi atualizado e está disponível?
* Disponibilizado tag para produção?
