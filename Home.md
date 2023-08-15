
# Simulação de veículos autônomos em ambiente 3D usando reinforcement learning

Aluno(s): João Antonio Oldenburg Vieira 

Orientador: ENIO DOS SANTOS SILVA

# Objetivo geral
> Viabilizar o treinamento de reinforcement learning voltado a veículos autonomos em ambiente 3D simulado por meio de interface voltada a ensino.

# Objetivos específicos
*  Criar ambiente simulado 3D visualmente agradável;
*  Criar script de reinforcement learning(RL) eficiente;
*  Integrar ambiente 3D e  script RL para treinamento de modelo;
*  Disponibilizar  visualização e estatísticas do treinamento por meio de interface agradável;



# Introdução

Segundo o Índice Global 2022 de Adoção de Inteligência Artificial (artifical intelligence - AI) (Watson, 2022), publicado recentemente pela empresa IBM, companhias de todo o mundo vêm adotando cada vez mais, e de maneira consistente, o uso de AI em seus modelos de negócios (I. Corporation, 2022). 
Nesse contexto, o aumento do interesse da indústria por serviços de tecnologias envolvendo aprendizado de máquina machine learning  (ML) e AI vem motivando a comunidade acadêmica para a formação de recursos humanos em AI e ML aplicados em diferentes problemas do mundo real (R. Sundaram, 2022). Para a área da robótica, a AI consiste na investigação de agentes (inteligentes) que recebem sinais de percepção de um ambiente e executam determinadas ações de acordo com o sinal recebido, isto é, implementam funções que mapeiam sequências de percepções em ações (D. Hemkemaier, 2017). Nesse contexto, as áreas de AI relacionadas a aplicações e desenvolvimento de veículos autônomos vêm ganhando um importante destaque na industria e na literatura do estado-da-arte em AI e ML (X. Ruan,2022) (Alamri, 2021). Dentre toda a gama de aplicações, os veículos autônomos podem exercer funções simples como a de limpeza e controle de estoque, e até as mais complexas como a navegação de agentes robóticos que exploram ambientes e tomam decisões seguras e condizentes com os objetivos  anteriormente sugeridos. 

Independente dos cenários e aplicações considerados, os veículos autônomos são constituídos por diversos sensores utilizados como ferramentas para a aquisição de sinais de entrada que são utilizados pelos sistemas de AI e ML. Especificamente, as leituras dos sensores são utilizadas para a determinação de ações (tomada de decisão) sequenciais com base no histórico de sinais adquiridos em tempo real. 

Dessa forma, buscando a solução de problemas de navegação e visando simular a complexidade dos ambientes supramencionados, a simulação 3D de tráfego é considerada como objeto de estudo neste trabalho. Atualmente, o estado da arte na área de veículos autônomos investiga  tecnologias destinadas à estimação de séries temporais e classificação de processos estocásticos, onde a tomada de decisão é realizada com base no histórico de um dado sinal ou sistema (processo de decisão de Markov) (AMINI, 2022) (yurtsever, 2020) (wang , 2022). Considerando o estado da arte da área, tais tecnologias empregam soluções usando aprendizado por reforço (reinforcement learning - RL)(wang , 2022)(Goodfellow-et-al, 2016). Nesse contexto, a abordagem de RL com Deep Q-Learning tem sido de grande valia para a solução de problemas de navegação, pois tal abordagem permite que um agente aprenda a tomar decisões ``ótimas'' a partir de regiões desconhecidas, através do uso de fatores de recompensas e penalidades, os quais dependem da escolha da ação a ser tomada pelo agente. Em resumo, RL com Deep Q-Learning é uma subárea de ML e AI que dedica atenção especial ao treinamento de modelos (denominados agentes) para, a partir de tomadas de decisões sequenciais, alcançarem um objetivo (destino) específico dentro de um ambiente (cenário) arbitrário.
Portanto, visando a elaboração e investigação de uma navegação inteligente com gestão de auto-localização, planejamento de rotas, este trabalho investigada tecnologias de AI e ML (RL com Deep Q-Learning) aplicadas em  veículos (robôs) autônomos destinados a  se locomoverem adequadamente em ambientes de simulação de tráfego 3D.


# Cronograma
Clique [aqui](https://github.com/users/joaoOldenburg/projects/2/views/1?layout=board&visibleFields=%5B%22Title%22%2C%22Assignees%22%2C%22Status%22%2C53945636%2C53945637%5D) para acessar o cronograma.

# Lista de materiais
* Computador IFSC
* Computador pessoal
* Software Unity e suas bibliotecas
* Python e suas bibliotecas
* Pytorch
* Google Colab


# Unidades curriculares envolvidas
- Processamento de Sinais digitais
- Sinais e sistemas;
- Programação 1 e 2;
- Machine learning;
- Computação científica;
- Estatística e probabilidade.
