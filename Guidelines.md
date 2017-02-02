Um conjunto de regras que devem ser seguidas para o nosso código ficar mais legível e facilitar a manutenção.

##1. General guidelines

- O código deverá ser escrito em inglês, isso facilita, no caso de dar muito certo, conseguirmos financiamentos de algumas entidades ou até mesmo pra vender o sistema depois.
- Indente seu código.
- Utilize a indentação padrão da IDE, para este projeto utilizaremos JBoss Developer Studio e a indentação de 1 TAB.
- Indente seu código.
- Escreva código enxuto, no sentido do tamanho de métodos (Ver Java code guidelines) mas prefira dividir uma rotina em vários passos únicos em vez de aninhar várias chamadas de métodos na mesma linha.
- Indente seu código

##2. Java code guidelines

- Métodos não deverão ter tamanho maior do que sua tela. Não é legal precisar utilizar a barra de rolagem para ler um método.
- Se um método utiliza várias rotinas para concluir a sua própria, então ele deverá ser dividido em vários métodos menores. Por exemplo, se o método addAppointment precisa verificar se há horário disponível no dia e depois fazer outras duas verificações para marcar a consulta então, em vez de ter um único bloco de código contínuo, este método pode ser um método público e, para cada verificação, pode ser criado um método privado com seu bloco de código específico e que será usado no principal. Ainda que os métodos privados tenham só uma linha, essa verificação poderá crescer no futuro.
- Nenhuma mensagem, label de componente ou qualquer coisa que fará interação com clientes será escrita diretamente no código das views ou da classes, tudo será obtido por meio de componentes de internacionalização. Isso significa que sempre enviaremos sempre somente a chave da label ou mensagem e escreveremos todas em um arquivo à parte.
- Comentários e JavaDocs também estão dentro da regra de serem escritos em inglês. Português só é permitido no arquivo de internacionalização e em //TODOs, que serão resolvidos e removidos o mais rápido possível.

##3. JSF guidelines

- Ao escrever botões ou qualquer outro componente que conte com os atributos "id", "value" (sendo este o texto que aparecerá para o usuário) e "action", estes atributos deverão ser declarados antes de todos os outros e exatamente nesta ordem (id, value e depois action). Isso facilita, ao olhar para o componente e já saber quem ele é e o que ele faz. Os outros atributos podem ser declarados em qualquer ordem após estes.

##4. Database guidelines

- O padrão de nomenclatura de bancos, tabelas e quaisquer outros recursos de Banco de Dados atenderá à escrita totalmente em caixa baixa e com o separador de palavras "_".
- Tabelas serão nomeadas com o nome do recurso correspondente no plural (O bean City será mapeado para a tabela cities, o bean Person para a tabela people e assim por diante).