
# Princípios de Teste

Durante o desenvolvimento de software podem ocorrer **erros, defeitos e falhas**.

- **Erro:** engano humano ao desenvolver o sistema.
- **Defeito (bug):** problema no código do software.
- **Falha:** comportamento inesperado do sistema quando ele é executado.

### Exemplo
Um desenvolvedor programa um sistema de cálculo de média escolar, mas esquece de dividir pelo número correto de notas. Isso gera um **defeito no código**, e quando o aluno consulta sua média o valor aparece errado, causando uma **falha no sistema**.

---

# Níveis de Teste

Os níveis de teste representam as etapas em que os testes são realizados no sistema.

## Teste de Componentes (Unitário)
Testa pequenas partes do sistema de forma isolada.

**Exemplo:**  
Testar uma função que calcula o valor total de uma compra somando todos os produtos.

---

## Teste de Integração
Testa a comunicação entre diferentes componentes do sistema.

**Exemplo:**  
Verificar se o sistema de pedidos envia corretamente as informações para o sistema de estoque.

---

## Teste de Sistema
Testa o sistema completo para verificar se ele funciona corretamente.

**Exemplo:**  
Testar todo o funcionamento de um aplicativo de delivery, desde escolher o restaurante até confirmar o pedido.

---

## Teste de Aceite
Testa se o sistema atende às necessidades do usuário ou cliente.

Tipos comuns:
- Teste de aceite do usuário
- Teste operacional
- Teste contratual ou regulatório
- Teste Alfa e Beta

**Exemplo:**  
Um grupo de clientes testa um novo aplicativo de banco digital antes do lançamento oficial.

---

# Tipos de Teste

## Teste Funcional
Avalia se as funções do sistema estão funcionando corretamente.

**Exemplo:**  
Testar se o sistema permite adicionar um produto ao carrinho em um site de compras.

---

## Teste Não Funcional
Avalia características como desempenho, segurança e usabilidade.

**Exemplo:**  
Testar quanto tempo um site leva para carregar quando muitos usuários acessam ao mesmo tempo.

---

## Teste Caixa Branca
Testa o código e a estrutura interna do sistema.

**Exemplo:**  
Verificar no código se todas as condições de validação de um cadastro de usuário estão funcionando corretamente.

---

## Teste Relacionado à Mudança
Executado após alterações no sistema para garantir que tudo continua funcionando.

**Exemplo:**  
Após atualizar o layout de um aplicativo, verificar se as funções antigas ainda funcionam corretamente.

---

# Técnicas de Teste

## Técnicas de Caixa Preta

O teste é feito sem analisar o código interno do sistema.

### Particionamento de Equivalência

Divide os dados em grupos de teste.

**Exemplo:**  
Um campo que aceita idade de **18 a 65 anos**:

- valores menores que 18  
- valores entre 18 e 65  
- valores maiores que 65  

Testa-se um valor de cada grupo.

---

### Análise de Valor Limite

Testa os valores próximos aos limites.

**Exemplo:**  
Se um formulário aceita idade de **18 a 65**, testar:

- 18  
- 19  
- 64  
- 65  

---

### Tabela de Decisão

Utiliza combinações de condições para verificar resultados.

**Exemplo:**

| Possui Conta | Senha Correta | Acesso |
|---------------|---------------|-------|
| Sim | Sim | Permitido |
| Sim | Não | Negado |
| Não | Sim | Negado |

---

### Teste de Transição de Estado

Testa mudanças de estado do sistema.

**Exemplo:**  
Sistema de pedido online:

- Pedido realizado  
- Pedido em preparo  
- Pedido enviado  
- Pedido entregue

O teste verifica se o sistema muda corretamente entre esses estados.

---

### Teste de Caso de Uso

Testa diferentes cenários de uso do sistema.

**Exemplo:**  
Aplicativo de transporte:

- Solicitar corrida  
- Cancelar corrida  
- Avaliar motorista após a viagem

---

# Técnicas de Caixa Branca

### Cobertura de Instruções

Garante que todas as linhas de código sejam executadas durante os testes.

**Exemplo:**  
Criar testes que executem todas as linhas de um método que calcula o valor de frete.

---

### Cobertura de Decisão

Testa todas as decisões lógicas do código.

**Exemplo:**  
Testar um sistema que aplica desconto:
- se o cliente é VIP recebe desconto  
- se não é VIP não recebe desconto

---

# Técnicas Baseadas na Experiência

### Suposição de Erro

O testador tenta prever onde os erros podem acontecer.

**Exemplo:**  
Testar campos de cadastro deixando alguns dados vazios para verificar se o sistema aceita informações incompletas.

---

### Teste Exploratório

O sistema é testado livremente, sem roteiro fixo.

**Exemplo:**  
Abrir várias telas de um aplicativo ao mesmo tempo para verificar se ocorre travamento.

---

### Teste com Lista de Verificação

Utiliza um checklist de itens que precisam ser testados.

**Exemplo:**

Checklist:
- Cadastro de usuário funciona  
- Edição de perfil funciona  
- Exclusão de conta funciona