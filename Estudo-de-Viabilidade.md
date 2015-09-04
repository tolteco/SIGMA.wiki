## Introdução

A **Mecânica Valde** não possui funcionários e conta com um controle manual escrito, de clientes, finanças e serviços prestados no lugar. Atualmente, de acordo com a entrevista do dono a empresa não tem grandes dificuldades na sua organização financeira ou de serviços, entretanto o sistema viria a acelerar o processo e auxiliar no gerenciamento. O sistema deve ser simples, leve, sem exageros, visto que o dono da empresa já possui uma máquina e não tem ideia de adquirir outra para implantação. O dono da empresa anota os dados sobre os processos em um caderno simples. Como estamos tratando de uma mecânica, os dados podem sofrer com o tempo devido a sujeira transferida a ele ou pelo simples manuseio que danifica com o tempo as páginas e consequentemente o conteúdo; o estabelecimento também pode perder registros se o caderno em questão não estiver no local padrão por qualquer razão que seja, deixando assim de anotar algo importante e podendo perder essa informação posteriormente.

## Solução

Como não existem problemas significativos, o sistema deve se destacar do caderno atual de registros, tornando-se uma alternativa amigável e atrativa ao usuário.
* Registro de clientes no sistema para consulta de dividas e serviços do mesmo;
* Registro de contas a pagar para fornecedores com lembretes próximos as datas;
* Geração de relatórios sobre informações financeiras;
A solução apresenta uma abordagem simples, sucinta e intuitiva sobre o conteúdo abordado.

## Viabilidade Operacional

Levando e consideração cada aspecto das solução proposta, foi realizado um estudo operacional, e chegou-se à conclusão de que o sistema até poderia ter uma nota maior para melhor consideração de fatores, mas a nota positiva é um bom sinal para a implementação; a solução proposta foi submetida a análises em diferentes aspectos: performance, informação, economia, controle, eficiência e serviços. As notas variam de acordo com a relação abaixo seguindo o padrão 
* Aspecto - Nota; 
* Performance - 1; 
* Informação - 3; 
* Economia - 1; 
* Controle - 7; 
* Eficiência - 9; 
* Serviços - 7; 
* FINAL - 28;

## Viabilidade Técnica

Como solicitado pelo usuário, a máquina que ele já possui deve ser utilizada. Como servidor único, a máquina do usuário deverá ser completamente independente, mas podendo guardar os dados em nuvem, para consulta fora da máquina principal se necessário.
O sistema será desenvolvido para rodar sobre uma máquina Java, para poder ser portável a uma futura atualização do sistema operacional ou até mesmo alteração; utilizará o serviço de banco de dados SQLite e um serviço de armazenamento em nuvem com sincronização no computador, para que os dados sejam salvos no serviço além da máquina.
Os integrantes possuem razoável conhecimento técnico das soluções e portanto julgam a solução viável.

## Viabilidade Econômica

Custos envolvidos
* Compra de cabeamento para acesso a rede pelo computador existente;
* Manutenção do Software;
* Salário dos desenvolvedores;
* Utilização dos Equipamentos;

Benefícios envolvidos
* Menor chance de erros em contabilidade;
* Registro de mais dados (como fotos);
* Velocidade de processamento;

Assim, com os dados do ROI (66%, 2,12 anos de retorno) a alternativa foi julgada aceitável e economicamente viável.

## Viabilidade de Cronograma

* Mês
  + Atividades
* Julho
  + Projetos e Discussões com cliente
* Agosto
  + Início de estudos sobre tecnologias
* Setembro
  + Implementação banco de dados
  + Início de projeto de base de interface
* Outubro
  + Interface Base
  + Cadastro de Clientes
* Novembro
  + Cadastro de Serviços
  + Modificação de clientes
* Dezembro
  + Modificação de serviços
  + Acesso ao Sistema
* Janeiro
  + Financeiro
  + Arquivamento
  + Relatórios
* Fevereiro
  + Consulta
  + Testes
  + Entrega de Protótipo

## Análise Alternativa

A relação abaixo apresenta os resultados obtidos nos estudos de viabilidade para cada uma das alternativas. Cada estudo recebeu um peso conforme sua importância para o cliente.
* Viabilidade - Peso - Nota
* Operacional - 20% - 8
* Técnica - 35% - 8
* Econômica - 35% - 9
* Cronograma - 10% - 9
* Total - 100% - 8,45