# Verificação visual e funcional

Escolha verificações proporcionais ao fluxo. Para uma mudança pontual, confira a tela afetada e seu estado crítico. Para uma jornada nova, vá da entrada ao resultado. Uma captura evidencia a aparência naquele estado. Comportamento, persistência e acessibilidade exigem verificação própria.

| Dimensão | O que observar |
| --- | --- |
| Hierarquia | A tarefa e a próxima ação ficam evidentes? Título, ações secundárias, valores e estados têm ênfase coerente? Todos os textos ajudam a navegar, entender ou agir? |
| Alinhamento dos controles | Confira no tema usado pela pessoa se valor, ícone e acionador formam um único controle. Compare bordas, altura, espaçamento e alinhamento com os campos vizinhos. Repita em repouso, com foco, aberto e com erro, conforme os estados disponíveis. |
| Responsividade | Compare larguras representativas, incluindo uma estreita e outra larga quando aplicável. Simule texto longo e confira leitura, ordem de conteúdo, toque, wrapping e overflow. Em tabelas, procure rolagem localizada e acesso às ações. |
| Entrada e foco | Percorra o fluxo por teclado. Observe foco visível e desobstruído, ordem de Tab, acionamento, volta do foco após fechar e Escape quando previsto. Faça o caminho equivalente por toque quando houver. |
| Semântica e feedback | Confira labels e nomes acessíveis, estrutura de títulos, cabeçalhos de tabela, alternativa a ícones e gráficos e anúncio de mudanças de estado relevantes. Verifique se status e erros continuam compreensíveis sem cor. |
| Contraste e movimento | Verifique contraste de texto, ícones funcionais, bordas e foco nos modos do produto, inclusive sobre fotos. Use WCAG 2.2 AA como referência web quando o projeto não definir outra meta. Confira redução de movimento se houver animação. |
| Estado e dados | Percorra os estados aplicáveis, usando conteúdo longo e valores realistas. Confirme que submit, cancelamento e nova tentativa têm efeito observável. Reabra ou recarregue quando a tarefa depender de persistência. |
| Idioma e contexto | Use as convenções locais do produto para datas, períodos, moedas e números. Confira se entrada, exemplo, validação e resultado apresentam o mesmo formato à pessoa, mesmo quando os dados usam outra representação internamente. Teste valores com zero inicial e rótulos expandidos quando pertinentes. Confira direção RTL quando suportada e traduza labels acessíveis junto com o texto visível. |
| Mídia e desempenho | Observe o primeiro carregamento em rede ou dispositivo representativo quando fizer diferença. Confira recorte, estabilidade do layout e dependências de fontes, ícones, imagens ou scripts externos. |

Na revisão, descreva o que ocorreu em vez de atribuir conformidade pela aparência de uma demo. Para cada achado relevante, registre tela ou rota, largura ou dispositivo, estado ou passos, efeito para a pessoa e resultado esperado. Se usar captura, associe-a ao estado e à largura observados.

Critérios de acessibilidade web incluem contraste mínimo de texto, reflow, foco desobstruído e tamanho mínimo de alvo com as exceções previstas na norma. [WCAG 2.2 — W3C](https://www.w3.org/TR/WCAG22/)
