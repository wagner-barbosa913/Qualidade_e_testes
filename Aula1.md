1- Características Principais do Teste Ágil
O teste ágil é guiado pelo Manifesto Ágil e foca em entregar valor rapidamente.

-Testagem Contínua: O teste acontece durante todo o ciclo de vida, não apenas no fim. Se há código sendo escrito, há teste sendo feito.

-Abordagem de "Time Inteiro": A responsabilidade pela qualidade não é só do QA (Analista de Testes). Desenvolvedores, POs e até Designers participam da validação da qualidade.

-Feedback Rápido: O objetivo é descobrir erros o mais rápido possível para que o custo de correção seja baixo.

-Automação de Testes: Como as entregas são frequentes, é humanamente impossível testar tudo manualmente a cada sprint. A automação é o alicerce para manter a velocidade.

-Testar para Prevenir, não apenas para Encontrar: O QA atua antes do código ser escrito (refinando requisitos), ajudando a evitar que o erro sequer chegue ao desenvolvimento. 

2- Em quais momentos o testes àgil aparece no desenvolvimento de um sowftware

O teste ágil ocorre ininterruptamente desde o planejamento até a revisão, mudando o foco de "encontrar bugs no final" para "prevenir bugs durante todo o processo.

-Planejamento (Sprint Planning): Os testadores participam desde o início para definir os critérios de aceitação (User Stories), prever cenários de teste e identificar riscos, garantindo que os requisitos sejam testáveis.

-Durante o Desenvolvimento (Daily Scrums): À medida que os desenvolvedores escrevem o código, testes de unidade são executados. A equipe de QA (Quality Assurance) colabora ativamente, testando funcionalidades assim que ficam disponíveis.

-Continuous Testing (Testes Contínuos): Práticas como TDD (Test Driven Development - desenvolver baseado em testes) e BDD (Behavior Driven Development) fazem com que os testes de código ocorram simultaneamente à codificação.

-Testes de Regressão Automatizados: Sempre que uma nova funcionalidade é adicionada, testes automatizados são executados para garantir que nada antigo foi quebrado.

-Sprint Review/Demo: O produto é testado e validado pelos stakeholders no final da iteração para confirmar se atende às expectativas antes da entrega.

-Retrospetiva da Sprint: A equipe analisa os testes realizados, os bugs encontrados e busca melhorias para o processo de qualidade na próxima Sprint. 

3- quando um code review faz sentido e quando ele deixa de fazer sentido ?

faz sentido para:
-Garantir a qualidade: Encontrar bugs, falhas de lógica ou problemas de performance antes que o código chegue aos usuários.

-Manter um padrão: Assegurar que o novo código segue o estilo e as boas práticas já usadas no projeto.

-Compartilhar conhecimento: Ajudar desenvolvedores (especialmente os mais novos) a aprenderem com os mais experientes.

-Melhorar a colaboração: Incentivar o time a ter responsabilidade coletiva sobre o código do projeto.


deixa de fazer sentido quando:
-A mudança é trivial: Revisar a correção de um simples erro de digitação em um texto pode ser um exagero.

-O processo é muito lento: Se a revisão demora dias e impede que correções importantes ou funcionalidades sigam adiante, o processo se torna um gargalo.

-As críticas não são construtivas: Quando a revisão foca em preferências pessoais (ex: "eu não gosto desse nome de variável") em vez de melhorias reais, ou quando o tom é agressivo.

-É usado para microgerenciar: Se o objetivo é apenas controlar o que o desenvolvedor está fazendo, e não melhorar o código, a confiança do time é prejudicada.

R= O code review  é uma prática fundamental no desenvolvimento de software, mas, como qualquer ferramenta, seu valor depende de como e quando é aplicada.