# manipulacao-de-dados-em-C
Este projeto consiste em uma aplicação desenvolvida em Linguagem C focada na coleta e persistência de dados de satisfação do cliente. O objetivo principal é gerenciar o feedback de atendimentos de forma estruturada.
Funcionalidades
Entrada de Dados: Coleta nome do cliente, protocolo e notas de avaliação (0 a 10).

Persistência em Arquivo: Salva as informações automaticamente em um arquivo .txt, garantindo que os dados não sejam perdidos.

Leitura e Listagem: Recupera todo o histórico de avaliações diretamente do arquivo para exibição no console.

Conceitos Técnicos Aplicados
Estruturas de Dados (struct): Utilizadas para agrupar as informações de cada atendimento de forma organizada.

Manipulação de Arquivos (I/O): Uso de funções como fopen, fprintf, fscanf e fclose para gerenciamento de fluxo de dados em disco.

Lógica de Repetição: Implementação de loop while com verificação de EOF (End Of File) para leitura dinâmica dos registros.
