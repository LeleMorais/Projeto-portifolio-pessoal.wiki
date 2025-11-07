
  
</head>
<body>
  <h1>Plano de Testes Não Funcionais — API de Receitas</h1>

  <table>
    <thead>
      <tr>
        <th>Tipo de Teste Não Funcional</th>
        <th>Objetivo</th>
        <th>Condições / Cenários</th>
        <th>Métrica / Critério de Sucesso</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>1. Performance / Load</td>
        <td>Avaliar comportamento da API sob carga normal e alta</td>
        <td>Enviar múltiplas requisições simultâneas para endpoints de listagem, criação e atualização de receitas</td>
        <td>Tempo de resposta &lt; 500ms em carga normal; &lt; 1s em carga alta</td>
      </tr>
      <tr>
        <td>2. Stress / Limite</td>
        <td>Identificar limite máximo suportado pela API</td>
        <td>Aumentar requisições gradualmente até falha do sistema</td>
        <td>Sistema mantém integridade; erros gerenciados; logs claros</td>
      </tr>
      <tr>
        <td>3. Segurança / Autenticação</td>
        <td>Garantir que apenas usuários autorizados acessam endpoints</td>
        <td>Testar endpoints sem token, token expirado, roles diferentes</td>
        <td>Código 401/403 quando não autorizado; nenhuma informação sensível exposta</td>
      </tr>
      <tr>
        <td>4. Segurança / Injeção e XSS</td>
        <td>Prevenir ataques de injeção e scripts maliciosos</td>
        <td>Enviar payloads com SQL, JavaScript, caracteres especiais em receitas, comentários e avaliações</td>
        <td>Sistema rejeita ou sanitiza entradas; sem execução de código malicioso</td>
      </tr>
      <tr>
        <td>5. Confiabilidade / Disponibilidade</td>
        <td>Verificar estabilidade da API</td>
        <td>Testes contínuos de execução de endpoints críticos por períodos longos</td>
        <td>Disponibilidade ≥ 99,5%; sem crashes ou inconsistências</td>
      </tr>
      <tr>
        <td>6. Escalabilidade</td>
        <td>Avaliar comportamento quando aumenta número de usuários ou dados</td>
        <td>Criar muitas receitas, comentários e avaliações simultaneamente</td>
        <td>API mantém desempenho aceitável; não há perda de dados</td>
      </tr>
      <tr>
        <td>7. Usabilidade / Consistência</td>
        <td>Validar mensagens de erro e respostas da API</td>
        <td>Enviar dados inválidos ou incompletos</td>
        <td>Mensagens consistentes, claras e padronizadas; códigos HTTP corretos</td>
      </tr>
      <tr>
        <td>8. Compatibilidade</td>
        <td>Garantir que API funciona em diferentes clientes</td>
        <td>Testar Postman, Insomnia, front-end web, mobile</td>
        <td>Respostas corretas e consistentes em todos os clientes</td>
      </tr>
      <tr>
        <td>9. Recuperação / Failover</td>
        <td>Testar recuperação após falhas</td>
        <td>Simular queda do servidor ou banco de dados durante requisições</td>
        <td>Sistema se recupera sem perda de dados; logs de falha claros</td>
      </tr>
      <tr>
        <td>10. Monitoramento e Logging</td>
        <td>Garantir rastreabilidade de ações</td>
        <td>Executar diversas operações de CRUD, comentários e avaliações</td>
        <td>Logs armazenam informações críticas de forma clara e segura; útil para auditoria</td>
      </tr>
      <tr>
        <td>11. Latência e Tempo de Resposta</td>
        <td>Avaliar tempo médio de resposta por endpoint</td>
        <td>Testar endpoints de listagem, busca, criação, atualização e deleção</td>
        <td>Tempo médio &lt; 500ms para operações simples; &lt; 1s para operações complexas</td>
      </tr>
      <tr>
        <td>12. Conformidade / Normas</td>
        <td>Verificar aderência a padrões de API REST</td>
        <td>Analisar códigos HTTP, formatação JSON, nomes de endpoints</td>
        <td>Total conformidade com padrões REST e JSON; documentação consistente</td>
      </tr>
    </tbody>
  </table>
</body>
</html>
