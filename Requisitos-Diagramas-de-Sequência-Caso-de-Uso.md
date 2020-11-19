

## **Requisitos Funcionais**
* **RF01** – Contratante tem uma ferramenta de busca para encontrar o serviço
desejado.

* **RF02** – Contratante pode orçar o serviço a ser prestado de acordo com a
demanda de trabalho específica.

* **RF03** – Contratante pode encaminhar fotos e fazer demais especificações a
partir de um formulário.

* **RF04** – Contratado pode fornecer estimativa de duração do serviço.

* **RF05** – Contratante e contratado podem negociar quem deve fornecer os
materiais a serem usados no serviço.

* **RF06** – Contratado pode escolher formas de pagamento que aceita.

* **RF07** – Contratante escolhe forma de pagamento dentre as disponibilizadas pelo
contratado

* **RF08** – Contratante deve aceitar um contrato de serviços pré-estabelecido pela
plataforma.

* **RF09** – Contratado deve aceitar um contrato de serviços pré-estabelecidos pela
plataforma.

* **RF10** – Contratado marca quando o serviço for concluído.

* **RF11** – Contratante marca quando o serviço for concluído.

* **RF12** - Contratado efetua o pagamento após a execução do serviço, podendo ver reajustes ou não.

* **RF13** – Contratante pode buscar um serviço de acordo com localização e
reputação.

* **RF14** – O contratante pode escrever uma avaliação do serviço prestado.

* **RF15** – Contratado responde a uma pesquisa de satisfação após a execução do serviço

* **RF16** – O administrador acompanha o progresso do serviço através de um DashBoard, que é atualizado de acordo com o Contratado.

* **RF17** – O contratante tem direito a 5 orçamentos gratuitos por serviço.

* **RF18** – A taxa do marketplace é debitada automaticamente no ato do pagamento.

* **RF19** – Na confirmação do serviço o contratado deve disponibilizar nome e foto de todos os prestadores de serviço que realizarão o trabalho. 

* **RF19** – O contratante pode ser PJ


## **Requisitos Não Funcionais**
* **RNF01** – O sistema deve estar disponível 99,99% do tempo.

* **RNF02** – O sistema deve suportar 1000 usuários simultâneos com degradação
de desempenho de no máximo 10% em qualquer operação.

* **RNF03** – O sistema deve se adaptar a diferentes tamanhos de tela (responsivo).

* **RNF04** – O sistema de garantir a segurança dos dados dos usuários.

* **RNF05** – Uma requisição no sistema deve levar menos que 3s.

* **RNF06** – O sistema não apresentará aos usuários quaisquer dados de cunho privativo.

* **RNF07** – O sistema deve se comunicar com um banco de dados.

## Regras de Négocio
* **RN01** – O cliente somente poderá se afiliar, caso forneça todas as informações obrigatórias.

* **RN02** – Cliente confirma o cadastramento através do link.

* **RN03** – Deve ser afiliado.

* **RN04** – O Serviço só poderá ser contratado após a confirmação de Afiliação.

* **RN05** – O Serviço só poderá contratado apôs a confirmação do orçamento.

* **RN06** – O Serviço só pode ser agendando em horários disponíveis na agenda do Contratado.

* **RN07** – Um orçamento é válido por até 3 dias a partir da data de requisição.

* **RN08** – O prestador de serviço tem até 24h para disponibilizar um orçamento solicitado.

* **RN09** – A nota que o contratante dá ao serviço contratado vai de 1 a 5.

* **RN10** – A página do prestador de serviço tem as avaliações de seus últimos 5 serviços em sua página.

* **RN11** – O Contratante pode solicitar até 5 orçamentos gratuitos.

* **RN12** – O administrador poderá visualizar dados semanais, mensais e anuais a partir de um relatório.

* **RN13** – O administrador não poderá interferir nos valores dos serviços propostos.

* **RN14** – A aprovação dos serviços somente será realizada se o serviço estiver no escopo da plataforma.

* **RN15** – Caso a contratada selecione um serviço adicional a plataforma, após cadastro, o administrador deve avaliar a qualidade dos serviços já prestados.

* **RN16** – A aprovação dos serviços somente será realizada se o serviço estiver no escopo da plataforma.

* **RN17** – A justificativa será aceita se realmente houver alguma discrepância do serviço acordado.

* **RN18** – A justificativa será aceita se houver de acordo do cliente.


## Modelo de Domínio 

## Diagrama de Caso de Uso (Contratante)

![image](https://user-images.githubusercontent.com/54124223/98980558-80ba0d00-24fb-11eb-8f00-9c2745b7138b.png)

### Fluxos de execução#1
![image](https://user-images.githubusercontent.com/54124223/98988372-53269100-2506-11eb-9424-c356660ac99c.png)



### Diagramas de Sequência#1
![image](https://user-images.githubusercontent.com/54124223/98988446-718c8c80-2506-11eb-92ce-6f46ee439fc1.png)



### Fluxo de execução#2
![image](https://user-images.githubusercontent.com/54124223/98988628-ad275680-2506-11eb-89ab-76eec17e68a4.png)

### Diagrama de Sequência#2
![image](https://user-images.githubusercontent.com/54124223/98988678-c16b5380-2506-11eb-9ad6-2d72df4133c6.png)


### Fluxo de execução#3
![image](https://user-images.githubusercontent.com/54124223/98988751-dd6ef500-2506-11eb-9211-1667f71bc8f8.png)


### Diagrama de Sequência#3
![image](https://user-images.githubusercontent.com/54124223/98988796-ee1f6b00-2506-11eb-81bf-c0300bb054ca.png)

### Fluxo de execução#4
![image](https://user-images.githubusercontent.com/54124223/99110439-25eee700-25c9-11eb-80c9-ec164eb97206.png)

### Diagrama de Sequência#4
![image](https://user-images.githubusercontent.com/54124223/99107949-60568500-25c5-11eb-8616-303950fd24e1.png)

### Fluxo de execução#5
![image](https://user-images.githubusercontent.com/54124223/99110508-3ef79800-25c9-11eb-9b2a-386b01734893.png)

### Diagrama de Sequência#5
![image](https://user-images.githubusercontent.com/54124223/99107949-60568500-25c5-11eb-8616-303950fd24e1.png)

### Fluxo de execução#6
![image](https://user-images.githubusercontent.com/54124223/99110567-59317600-25c9-11eb-9644-e2331d9ffaef.png)

### Diagrama de Sequência#6
![image](https://user-images.githubusercontent.com/54124223/99110865-ce9d4680-25c9-11eb-9cf9-201fd050d90c.png)

### Fluxo de execução#7
![image](https://user-images.githubusercontent.com/54124223/99110908-e2e14380-25c9-11eb-9052-c4590552d89a.png)

### Diagrama de Sequência#7
![image](https://user-images.githubusercontent.com/54124223/99110865-ce9d4680-25c9-11eb-9cf9-201fd050d90c.png)

## Diagrama de Caso de Uso (Contratado)
![image](https://user-images.githubusercontent.com/54124223/98980941-181f6000-24fc-11eb-964f-2bf888a60bff.png)

### Fluxo de execução#8
![image](https://user-images.githubusercontent.com/54124223/99111587-2ab49a80-25cb-11eb-9a84-b1b29f50a7dc.png)

### Diagrama de Sequência#8
![image](https://user-images.githubusercontent.com/54124223/99111647-45870f00-25cb-11eb-8a3b-63f06f796b09.png)

### Fluxo de execução#9
![image](https://user-images.githubusercontent.com/54124223/99111738-69e2eb80-25cb-11eb-8767-17d4f33ccd1b.png)

### Diagrama de Sequência#9
![image](https://user-images.githubusercontent.com/54124223/99111789-7b2bf800-25cb-11eb-87b1-8e3ec6d5ccd0.png)

### Fluxo de execução#10
![image](https://user-images.githubusercontent.com/54124223/99111831-8b43d780-25cb-11eb-98e9-625099796d3f.png)

### Diagrama de Sequência#10
![image](https://user-images.githubusercontent.com/54124223/99111898-a282c500-25cb-11eb-91ae-175573986c07.png)

### Fluxo de execução#11
![image](https://user-images.githubusercontent.com/54124223/99111959-b75f5880-25cb-11eb-9b0d-6094acc270e4.png)

### Diagrama de Sequência#11
![ConclusãoServiço](https://user-images.githubusercontent.com/54124223/99112248-2177fd80-25cc-11eb-87a6-8bcaf93d280b.jpg)

### Fluxo de execução#12
![image](https://user-images.githubusercontent.com/54124223/99112324-3eaccc00-25cc-11eb-96e4-606b62841703.png)

### Diagrama de Sequência#12
![AtualizaValorServico](https://user-images.githubusercontent.com/54124223/99112364-4e2c1500-25cc-11eb-82b8-64d7b3711730.jpg)

### Fluxo de execução#13
![image](https://user-images.githubusercontent.com/54124223/99112431-6d2aa700-25cc-11eb-9932-c4582df1a913.png)

### Diagrama de Sequência#13
![AvaliaContratante](https://user-images.githubusercontent.com/54124223/99112552-9b0feb80-25cc-11eb-8dec-c2bd036aa030.jpg)

## Diagrama de Caso de Uso (Administrador)
![image](https://user-images.githubusercontent.com/54124223/98980999-29686c80-24fc-11eb-9b76-e2ede1daa8e5.png)

### Fluxo de execução#14
![image](https://user-images.githubusercontent.com/54124223/99113308-c8a96480-25cd-11eb-9044-196281ccbdc9.png)

### Diagrama de Sequência#14
![image](https://user-images.githubusercontent.com/54124223/99113340-d9f27100-25cd-11eb-9e05-a7d86ea26ef3.png)

### Fluxo de execução#15
![image](https://user-images.githubusercontent.com/54124223/99113496-1de57600-25ce-11eb-9acc-04459a235e02.png)


### Diagrama de Sequência#15
![image](https://user-images.githubusercontent.com/54124223/99113661-643ad500-25ce-11eb-81c7-de3f29b37be8.png)

### Fluxo de execução#16
![image](https://user-images.githubusercontent.com/54124223/99113953-d1e70100-25ce-11eb-98d0-b5debdc49ef5.png)

### Diagrama de Sequência#16
![image](https://user-images.githubusercontent.com/54124223/99114005-e5926780-25ce-11eb-8484-9de16b91bd6b.png)


