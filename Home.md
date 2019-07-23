# Resumo Aplicação

## Tecnologias Utilizadas
* Java 8
* Spring boot
* Spring MVC
* Spring Data
* JQuery
* Bootstrap
* MySql
* Maven

## Configurando a aplicação
Alterar dados do banco no arquivo propertie application.properties, os parâmetros são:

spring.datasource.url=jdbc:mysql://localhost:3306/sistema_atendimento
spring.datasource.username=root
spring.datasource.password=admin 

## Inicializando a aplicação
No pacote com.sistema.atendimento existe a classe SpringBootWebApplication, inicializar run no eclipse desta classe, ou utilizar o maven para realizar o build do projeto.

## Utilizando a aplicação
* Primeiramente utilizar a url de carga http://localhost:8080/cargaInicial
* Logo em seguida rodar a aplicação http://localhost:8080/

## Validando a funcionalidade

### Query Analítica
select ch.numero ,atend.* , equip.nome ,  resp.nome_grupo_responsavel, motivo.texto_padrao_motivo_avaria
from chamado_instalacao ch 
JOIN atendimento_chamado_instalacao atend ON ch.id = atend.id_chamadoinstalacao
JOIN equipamento_utilizado_atendimento_chamado_instalacao equip_atend ON atend.id = equip_atend.id_atendimento_chamado_instalacao
JOIN cadastro_equipamento equip ON equip_atend.id_cadastro_equipamento = equip.id
LEFT JOIN  motivo_avaria_equipamento motivo ON equip_atend.id_motivo_avaria_equipamento = motivo.id
LEFT JOIN responsavel_avaria resp ON motivo.id_responsavel_avaria = resp.id

### Total de Registros
select count(*)
from chamado_instalacao ch 
JOIN atendimento_chamado_instalacao atend ON ch.id = atend.id_chamadoinstalacao
JOIN equipamento_utilizado_atendimento_chamado_instalacao equip_atend ON atend.id = equip_atend.id_atendimento_chamado_instalacao
JOIN cadastro_equipamento equip ON equip_atend.id_cadastro_equipamento = equip.id
LEFT JOIN  motivo_avaria_equipamento motivo ON equip_atend.id_motivo_avaria_equipamento = motivo.id
LEFT JOIN responsavel_avaria resp ON motivo.id_responsavel_avaria = resp.id

### Chamados Finalizados
select count(*)
from chamado_instalacao ch 
JOIN atendimento_chamado_instalacao atend ON ch.id = atend.id_chamadoinstalacao
JOIN equipamento_utilizado_atendimento_chamado_instalacao equip_atend ON atend.id = equip_atend.id_atendimento_chamado_instalacao
JOIN cadastro_equipamento equip ON equip_atend.id_cadastro_equipamento = equip.id
LEFT JOIN  motivo_avaria_equipamento motivo ON equip_atend.id_motivo_avaria_equipamento = motivo.id
LEFT JOIN responsavel_avaria resp ON motivo.id_responsavel_avaria = resp.id
Where atend.instalacao_encerrada = 'S'

### Chamados Abertos
select count(*)
from chamado_instalacao ch 
JOIN atendimento_chamado_instalacao atend ON ch.id = atend.id_chamadoinstalacao
JOIN equipamento_utilizado_atendimento_chamado_instalacao equip_atend ON atend.id = equip_atend.id_atendimento_chamado_instalacao
JOIN cadastro_equipamento equip ON equip_atend.id_cadastro_equipamento = equip.id
LEFT JOIN  motivo_avaria_equipamento motivo ON equip_atend.id_motivo_avaria_equipamento = motivo.id
LEFT JOIN responsavel_avaria resp ON motivo.id_responsavel_avaria = resp.id
Where atend.instalacao_encerrada = 'N'

### Equipamentos com problemas de avarias
select count(*)
from chamado_instalacao ch 
JOIN atendimento_chamado_instalacao atend ON ch.id = atend.id_chamadoinstalacao
JOIN equipamento_utilizado_atendimento_chamado_instalacao equip_atend ON atend.id = equip_atend.id_atendimento_chamado_instalacao
JOIN cadastro_equipamento equip ON equip_atend.id_cadastro_equipamento = equip.id
JOIN  motivo_avaria_equipamento motivo ON equip_atend.id_motivo_avaria_equipamento = motivo.id
JOIN responsavel_avaria resp ON motivo.id_responsavel_avaria = resp.id

### Avarias causadas nos transporte
select count(*)
from chamado_instalacao ch 
JOIN atendimento_chamado_instalacao atend ON ch.id = atend.id_chamadoinstalacao
JOIN equipamento_utilizado_atendimento_chamado_instalacao equip_atend ON atend.id = equip_atend.id_atendimento_chamado_instalacao
JOIN cadastro_equipamento equip ON equip_atend.id_cadastro_equipamento = equip.id
JOIN  motivo_avaria_equipamento motivo ON equip_atend.id_motivo_avaria_equipamento = motivo.id
JOIN responsavel_avaria resp ON motivo.id_responsavel_avaria = resp.id
Where id_motivo_avaria_equipamento = 1

