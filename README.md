# L-gica-computacionall
código e artigo da unidade 1 sessão 3 dia 28/08
Seção 1: Princípio da Multiplicação ---
Conceito: Usado para determinar o número total de possibilidades quando há múltiplas escolhas independentes. Se há 'n' escolhas para o primeiro elemento e 'm' para o segundo, o total é n * m [4].

Exemplo 1 (Listas de 2 elementos com 4 opções):
Número de listas possíveis: 4 * 4 = 16
Referência: Livro, página 33, exemplo de (A,A) a (D,D) [5].

Exemplo 2 (Listas de 2 elementos: vogal e algarismo):
Número de listas possíveis: 5 * 9 = 45
Referência: Livro, página 34, exemplo das vogais e algarismos [4].

--- Seção 2: Fatorial (n!) ---
Conceito: Usado para determinar quantas listas de comprimento 'n' podem ser formadas a partir de 'n' objetos distintos, sem repetições. Representado por n! [6].

Exemplo (Ordenação de 3 objetos distintos):
Número de maneiras distintas (3!): 3! = 6
Referência: Livro, página 34, exemplo de a, b, c [7].
Cálculo de 6!: 6! = 720
Referência: Livro, página 34, definição de 6! [6].

--- Seção 3: Agrupamentos em Combinatória ---
A combinatória classifica agrupamentos em Arranjos, Permutações e Combinações [8].

--- Arranjos ---
Conceito: Sequências ordenadas de 'p' elementos distintos escolhidos de um conjunto de 'n' elementos. A ordem importa. Fórmula: A(n,p) = n! / (n-p)! [9].
Exemplo (Arranjos de 4 elementos tomados 2 a 2): A(4,2) = 12
Referência: Livro, página 35, conjunto A={1,2,3,4} [9, 10].

--- Permutações ---
Conceito: Caso especial de arranjo onde n=p, ou seja, seleciona-se todos os 'n' elementos para formar uma sequência ordenada. Fórmula: P(n) = n! [10, 11].
Exemplo (Permutação de 6 pessoas em uma fila): P(6) = 720
Referência: Livro, página 35, exemplo das 6 pessoas em fila indiana [10, 11].

--- Combinações ---
Conceito: Subconjuntos não ordenados de 'p' elementos distintos escolhidos de um conjunto de 'n' elementos. A ordem não faz diferença. Fórmula: C(n,p) = n! / (p!(n-p)!) [11, 12].
Exemplo (Combinações de 5 funcionários tomados 3 a 3): C(5,3) = 10
Referência: Livro, página 36, exemplo dos 5 funcionários e 3 promoções [12, 13].

--- Seção 4: Exemplo de Cálculo de Probabilidade ---
Conceito: A probabilidade pode ser calculada dividindo-se o número de possibilidades favoráveis pelo número total de possibilidades [14].

Desafio: Probabilidade de sobrecarga no Escritório C (Baseado no 'Sem medo de errar' da U1S3) [15].
Número total de cenários possíveis para 13 conexões: 6
Número de cenários onde o Escritório C tem 5 conexões: 3
Probabilidade da sobrecarga ter partido do Escritório C: 3/6 = 0.50 (50%)


artigo científico 

Aplicação da Programação Orientada a Objetos no Desenvolvimento do Jogo Pong em Java
Autores: Maxwell Nunes do Carmo, Joyce Antunes da Silva, Ângela Abreu Rosa de Sá, Cláudio Damasceno, Rodrigo Ferreira de Morais, Felipe Oliveira Carvalho
 Categoria: Iniciação Científica
 Instituição: Faculdade Pitágoras de Uberlândia
Introdução
A Programação Orientada a Objetos (POO) é amplamente utilizada no desenvolvimento de software moderno por sua capacidade de modularizar o código e facilitar a reutilização. No contexto de jogos, a POO se mostra ideal pela forma como permite representar elementos do jogo como objetos. Este projeto aplicou os conceitos da POO para desenvolver uma versão do clássico jogo Pong em Java, utilizando classes para representar componentes como a bola, os jogadores e os adversários, e implementando os pilares da POO: encapsulamento, herança e polimorfismo.
Objetivo
Demonstrar, por meio do desenvolvimento do Pong em Java, como os conceitos fundamentais da POO podem ser aplicados para criar uma estrutura de código clara, modular e escalável.
Materiais e Métodos
O desenvolvimento do projeto foi realizado em Java, uma linguagem fortemente orientada a objetos. O sistema foi estruturado a partir de classes que representam os principais elementos do jogo:
Classe Bola: Gerencia atributos como velocidade e lógica de colisão.


Classes Player e Enemy: Controlam o movimento das raquetes.


Herança: Compartilha comportamentos entre Player e Enemy.


Polimorfismo: Permite personalizar a lógica de controle (manual ou IA).


Durante o desenvolvimento, foram realizados testes para validar a funcionalidade e garantir a jogabilidade adequada.
Resultados e Discussão
O uso da POO permitiu uma estrutura clara e eficiente:
Encapsulamento: Facilitou a manutenção e o entendimento do código, isolando a lógica de cada objeto.


Classe Bola: Teve papel central, com destaque para os desafios relacionados à detecção de colisões.


Herança e Polimorfismo: Tornaram possível aplicar uma lógica comum a jogadores diferentes e implementar variações no comportamento sem reescrever código.


O resultado foi um jogo funcional, com código escalável e bem estruturado.

Conclusão
A experiência comprovou que a Programação Orientada a Objetos é uma abordagem eficaz para o desenvolvimento de jogos. Os conceitos de encapsulamento, herança e polimorfismo facilitaram a criação de um sistema modular, flexível e de fácil manutenção, sendo essenciais para projetos com maior complexidade.

– A Aplicação da Inteligência Artificial na Indústria: Benefícios e Desafios
Autores: Kayo Adrian M. Santos, Maxwell Nunes do Carmo
 Categoria: Trabalho Acadêmico
 Instituição: Faculdade Pitágoras de Uberlândia
Introdução
A Inteligência Artificial (IA) tem impulsionado a transformação digital nas indústrias, sendo um dos pilares da chamada Indústria 4.0. Tecnologias como aprendizado de máquina, análise preditiva e robótica avançada estão otimizando processos, aumentando a produtividade e melhorando a qualidade dos produtos. Apesar dos benefícios, a implementação da IA traz desafios relevantes, como a necessidade de requalificação da força de trabalho e o aumento dos riscos cibernéticos.
Objetivo
Investigar como a Inteligência Artificial está sendo integrada à indústria, identificando seus benefícios e os principais desafios enfrentados durante sua adoção.
Materiais e Métodos
A pesquisa adotou uma abordagem mista, com:
Revisão bibliográfica de artigos, relatórios e estudos de caso sobre IA na indústria;


Entrevistas com profissionais da área, incluindo especialistas e gestores envolvidos na implementação de soluções de IA;


Análise de dados para mapear tendências, identificar impactos positivos e obstáculos recorrentes.


Resultados e Discussão
A aplicação da IA mostrou-se benéfica em diversos aspectos:
Eficiência operacional aumentada e redução de erros humanos;


Análise preditiva: Otimiza processos e possibilita manutenção preventiva;


Automação robótica: Substitui tarefas repetitivas e perigosas.


No entanto, alguns desafios foram identificados:
Integração com sistemas legados complexos;


Altos custos iniciais de implementação;


Necessidade de capacitação dos colaboradores;


Segurança cibernética, que se torna mais crítica com a digitalização dos processos.


Conclusão
A IA tem se mostrado uma ferramenta poderosa na transformação da indústria, oferecendo ganhos significativos em produtividade e qualidade. No entanto, a adoção bem-sucedida exige superar barreiras técnicas e humanas. Investimentos em infraestrutura, segurança e capacitação contínua são fundamentais para explorar todo o potencial da Inteligência Artificial no ambiente industrial

A Aplicação do ChatGPT no Ambiente de Trabalho: Transformações e Impactos no Contexto Brasileiro
Autores: Pedro Henrique Souza Maximiano, Eduardo Pereira, Maxwell Nunes do Carmo, Amanda Cristina Mendes da Silva
 Categoria: Trabalho Acadêmico
 Instituição: Faculdade Pitágoras de Uberlândia

Introdução
A inteligência artificial tem provocado mudanças significativas no ambiente corporativo, e os modelos de linguagem, como o ChatGPT, estão entre os protagonistas dessa transformação. Desenvolvido pela OpenAI, o ChatGPT utiliza técnicas avançadas de Processamento de Linguagem Natural (NLP) para compreender e gerar textos de forma automatizada.
 No Brasil, a adoção dessa tecnologia tem ganhado força, impactando setores como atendimento ao cliente, produção de conteúdo, suporte técnico e automação de tarefas administrativas. Este artigo analisa as aplicações do ChatGPT no cenário profissional brasileiro e os impactos que essa inovação tem gerado no mercado de trabalho.

Objetivo
Investigar as principais formas de aplicação do ChatGPT no ambiente de trabalho brasileiro e analisar os efeitos dessa tecnologia em diferentes setores da economia.

Materiais e Métodos
A pesquisa foi baseada em revisão bibliográfica e análise documental, com foco em fontes nacionais e casos de uso práticos. Foram consideradas:
Artigos acadêmicos e estudos de caso publicados em periódicos brasileiros;


Relatórios de consultorias e instituições, como a FGV e a McKinsey Brasil;


Análises de implementação real em empresas brasileiras, como Magazine Luiza e Itaú Unibanco.


O objetivo foi mapear tendências, identificar benefícios e compreender os principais desafios enfrentados na adoção do ChatGPT no ambiente corporativo nacional.

Resultados e Discussão
A adoção do ChatGPT por empresas brasileiras está em expansão, com resultados expressivos em várias frentes:
Atendimento ao Cliente:
 Empresas como o Magazine Luiza implementaram soluções baseadas em ChatGPT para otimizar o suporte ao cliente, reduzindo o tempo de resposta e aumentando a eficiência no atendimento digital.


Automação de Processos Administrativos:
 O Itaú Unibanco e outras organizações estão utilizando o ChatGPT para automatizar tarefas como redação de e-mails, elaboração de relatórios e comunicação interna, permitindo que os colaboradores se concentrem em atividades mais estratégicas.


Essas aplicações têm gerado ganhos em produtividade, agilidade e redução de custos operacionais. No entanto, também surgem desafios, como:
Limitações no entendimento de contexto em interações mais complexas;


Questões éticas relacionadas ao uso da IA;


Necessidade de supervisão humana para evitar erros ou interpretações incorretas.



Conclusão
O ChatGPT tem se mostrado uma ferramenta poderosa para transformar o ambiente de trabalho brasileiro, promovendo melhorias significativas na comunicação, produtividade e eficiência operacional.
 Apesar de seus inúmeros benefícios, o uso dessa tecnologia requer uma abordagem consciente e responsável, que considere tanto suas potencialidades quanto os desafios éticos e técnicos que ainda precisam ser superados.
 Para uma adoção eficaz, é essencial que as organizações invistam em infraestrutura, capacitação profissional e gestão estratégica do uso da IA.

