  
  
</head>
<body>
  
  <table>
    <thead>
      <tr>
        <th>Missão</th>
        <th>Objetivo</th>
        <th>Área a Explorar</th>
        <th>Técnicas Sugeridas</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>1. Criar receitas extremas</td>
        <td>Descobrir limites e falhas ao criar receitas</td>
        <td class="small">Testar campos com texto muito longo, ingredientes duplicados, caracteres especiais, números, imagens grandes, campos vazios</td>
        <td class="small">Boundary Value Analysis, Fuzzing, Teste de valores inválidos</td>
      </tr>
      <tr>
        <td>2. Atualizar receitas de forma não convencional</td>
        <td>Avaliar robustez do endpoint de atualização</td>
        <td class="small">Enviar apenas alguns campos, atualizar receita de outro usuário, valores inválidos, campos nulos ou tipos incorretos</td>
        <td class="small">Equivalência de Partições, Teste de segurança, Fuzzing</td>
      </tr>
      <tr>
        <td>3. Listagem e filtros</td>
        <td>Verificar comportamento da API de listagem</td>
        <td class="small">Combinações de filtros inexistentes, pesquisa parcial, filtros vazios, limites de página, ordenação, performance</td>
        <td class="small">Teste exploratório com inputs variados, Data-driven testing</td>
      </tr>
      <tr>
        <td>4. Ingredientes e listas de compras</td>
        <td>Avaliar consistência de cálculos e integração</td>
        <td class="small">Adicionar/remover ingredientes repetidos, gerar lista de compras com receitas duplicadas, ingredientes sem unidade ou quantidade</td>
        <td class="small">Teste de integração, Boundary Testing, Exploratory Testing</td>
      </tr>
      <tr>
        <td>5. Comentários e avaliações</td>
        <td>Explorar interação do usuário e limites</td>
        <td class="small">Comentários longos, emojis, HTML, links, spam; avaliar várias vezes a mesma receita; verificar</td>
        <td class="small">Teste de limites, Fuzzing, Teste de segurança (XSS/Injection)</td>
      </tr>
      <tr>
        <td>6. Informações nutricionais</td>
        <td>Validar cálculos e tratamento</td>
        <td class="small">Receitas com ingredientes</td>
        <td class="small">Teste exploratório, Cálculos</td>
      </tr>
      <tr>
        <td>7. Segurança e autenticação</td>
        <td>Descobrir brechas ou comportamento inesperado</td>
        <td class="small">Endpoints sem token, token expirado, manipulação de IDs de outros usuários, envio de dados maliciosos</td>
        <td class="small">Teste de Penetração, Security Testing, Fuzzing</td>
      </tr>
      <tr>
        <td>8. Performance e limites</td>
        <td>Testar comportamento sob carga</td>
        <td class="small">Múltiplas requisições simultâneas, listas de compras grandes, receitas com dezenas de ingredientes, respostas lentas</td>
        <td class="small">Load Testing, Stress Testing, Observação de logs</td>
      </tr>
      <tr>
        <td>9. Fluxos completos</td>
        <td>Avaliar consistência do sistema</td>
        <td class="small">Criar receita → adicionar ingredientes → gerar lista de compras → obter informações nutricionais → comentar e avaliar; validar dados</td>
        <td class="small">Exploratory Testing de ponta a ponta, Teste de integração</td>
      </tr>
      <tr>
        <td>10. Dados inválidos ou inesperados</td>
        <td>Descobrir tratamento de erros e mensagens</td>
        <td class="small">IDs negativos, tipos errados, payloads vazios ou JSON malformado; verificar respostas e códigos HTTP</td>
        <td class="small">Boundary Value Analysis, Fuzzing, Negative Testing</td>
      </tr>
    </tbody>
  </table>
</body>
</html>
