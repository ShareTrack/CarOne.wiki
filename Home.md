<h1>CarOne - ShareTrack</h1>
</div>
Projeto da disiplina "Programação de Sistemas I" do 2o - Semestre de Sistemas de Informação da instituição 
Universidade Presbiteriana Mackenzie.


*Colaboradores:*

> - Beatriz Pimenta de Camargo - RA: 10428378
> - Isabella Sofia Martins - RA: 10420398
> - Letícia Santiago da Silva - RA: 10420655

## Sumário
1. [Objetivo](https://github.com/bpdc/Despesas-Pessoais/wiki/ShareTrack#1-objetivo)
2. [Descrição do Problema](https://github.com/bpdc/Despesas-Pessoais/wiki/ShareTrack#2-descri%C3%A7%C3%A3o-do-problema)
3. [Solução do Problema](https://github.com/bpdc/Despesas-Pessoais/wiki/ShareTrack#3-solu%C3%A7%C3%A3o-do-problema)
4. [Requisitos Funcionais](https://github.com/bpdc/Despesas-Pessoais/wiki/ShareTrack#4-requisitos-funcionais)
5. [Requisitos Técnicos](https://github.com/bpdc/Despesas-Pessoais/wiki/ShareTrack#5-requisitos-t%C3%A9cnicos)
6. [Referências](https://github.com/bpdc/Despesas-Pessoais/wiki/ShareTrack#6-refer%C3%AAncias)

## 1. Objetivo
O objetivo geral do projeto é desenvolver um </u>**software em Java**</u> para caronas, visando enfrentar os desafios da mobilidade urbana nas grandes cidades do Brasil. A proposta é criar uma aplicação que permita aos usuários compartilhar viagens de forma eficiente, reduzindo o número de veículos nas ruas e, consequentemente, as emissões de carbono. Além disso, a aplicação busca promover interações sociais entre os usuários, fortalecendo laços sociais e criando uma comunidade engajada com a mobilidade colaborativa.

## 2. Descrição do Problema
O software ShareTrack está abordando um desafio significativo enfrentado pelos grandes centros urbanos no Brasil: a dificuldade da mobilidade urbana. Ao facilitar o compartilhamento de viagens, ele contribui para reduzir o número de veículos em circulação, o que, por sua vez, diminui o congestionamento e as emissões de carbono.

De acordo com o portal de notícias "Exame", foi publicada uma matéria no ano de 2017 enfatizando como os veículos podem prejudicar o meio ambiente.

> Um estudo inédito lançado pelo Instituto de Energia e Meio Ambiente (IEMA) revela que os automóveis são respon
sáveis por 72,6% das emissões de gases efeito estufa (GEE), vilões do aquecimento global, e respondem por > 88% dos quilômetros rodados por veículos motorizados na capital.

**Notícia Completa acesse:** https://exame.com/brasil/carros-representam-726-da-emissao-de-gases-efeito-estufa-em-sp/

## 3. Solução do Problema
O ShareTrack é uma plataforma que resolve o problema da mobilidade urbana ao conectar motoristas e passageiros para compartilhar viagens semelhantes. Isso reduz o número de veículos em circulação, diminui congestionamentos e emissões de carbono, promovendo um transporte sustentável. Além disso, incentiva interações sociais, fortalece laços comunitários e estimula uma cultura de mobilidade colaborativa, tornando-se uma solução completa para os desafios urbanos de mobilidade.

## 4. Requisitos Funcionais
<u>*4.1 Cadastro de Usuários:*</u>  Os usuários devem criar um perfil na plataforma, fornecendo informações pessoais como nome, endereço, e-mail e telefone. O acesso é permitido apenas a usuários cadastrados, com login validado por senha.

<u>*4.2 Cadastro de Viagens:*</u> Motoristas podem cadastrar viagens indicando o número de lugares disponíveis, local de partida, destino e trajeto planejado. O trajeto é composto por locais de embarque e desembarque.

<u>*4.3 Buscar Caronas:*</u> Passageiros informam o local de partida e destino, e o sistema retorna viagens compatíveis próximas a esses locais, permitindo uma variação de até 2km.

<u>*4.4 Confirmar Carona:*</u> Passageiros podem selecionar uma viagem compatível e solicitar a confirmação. O sistema notifica o motorista, registrando o passageiro na viagem se confirmada.

<u>*4.5 Avaliações:*</u> Os usuários podem avaliar viagens com notas de 1 a 5, podendo adicionar comentários. Apenas usuários que viajaram juntos podem avaliar.

<u>*4.6 Menu de Opções:*</u> O menu oferece operações específicas para motoristas e passageiros, permitindo cadastrar viagens, consultar passageiros, buscar caronas, pedir carona e avaliar viagens.

## 5. Requisitos Técnicos
<u>*5.1 Implementação em Java:*</u> O projeto deve ser desenvolvido na linguagem de programação java.

<u>*5.2 Modelagem com Classes e Objetos:*</u> Os elementos do sistema (usuários, viagens, trajetos) serão modelados utilizando conceitos de classes e objetos.

<u>*5.3 Utilização de ArrayLists:*</u> ArraysLists serão usados para armazenar coleções de objetos, simplificando a gestão de dados.

<u>*5.4 Validações de Entrada de Dados:*</u> O sistema terá validações para evitar o armazenamento de informações inválidas.

<u>*5.5 Interface de Usuário (Console):*</u> O sistema terá uma interface simples em console para interação dos usuários.

## 6. Referências
Traue, Thiago Graziani. Sistemas de Informação. Universidade Presbiteriana Mackenzie, São Paulo, 2024.
Fernandes, Leandro Carlos. Sistemas de Informação. Universidade Presbiteriana Mackenzie, São Paulo, 2024.