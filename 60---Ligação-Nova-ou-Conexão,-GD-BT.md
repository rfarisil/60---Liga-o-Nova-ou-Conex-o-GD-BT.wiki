![cópia-banner-com logos](https://user-images.githubusercontent.com/124386955/217047565-a1d57d76-213f-4bda-ae65-3525348371dd.png)

## 1.2 Escolher Serviço

*O frontend irá selecionar o serviço que deseja realizar, neste caso será alimentado o json com a informação: "cd_Classificacao":60*

## 1.3 Deseja Realizar Orçamento Estimado?

*Após selecionar o tipo de atividade, terá um radio buton para escolher entre os tipos de orçamentos. Caso o projetista escolha Orçamento Estimado, será redirecionado a outro site [A DEFINIR]*

*Caso o projetista escolha Orçamento Conexão, seguirá para a etapa 1.4*

## 1.4 Escolher Entre Ligação Nova ou Conexão

*Nesta etapa será necessário consultar o cep e número no endpoint (/api/instalação/endereço/{cep}/{numero}):*


![image](https://user-images.githubusercontent.com/124386955/225088630-b9393531-fac0-4f77-8e01-d8ed2d3ae6bf.png)

*Validaremos em seguida o endpoint (api/criarprojeto/necessariaaprovacaopreviaprojeto60?MaisDeUmMedidor={mais um medidor}&QuantidadeMedidor={quantidade de medidor}&Categoria={categoria}&Tensao={tensao}&RamalSubterraneo={ramal subterraneo}&MedicaoPosteDist={medicao poste}&CodigoClassificacao={classificacao})*

![image](https://user-images.githubusercontent.com/124386955/225088768-fb39ba06-9a0c-4718-8822-898cc599d770.png)

* Também o número prévio da atividade da atividade no endpoint (/api/criarprojeto/consultardadosprojetoprevio?numeroAtividadeProjetoPrevio={numeroAtividadeProjetoPrevio}): *

![image](https://user-images.githubusercontent.com/124386955/225088845-5d424aed-58cc-451d-b56c-545cd9add431.png)

*E na sequência consulta o numero de instalação no endpoint (/api/instalacao/numero/{numeroInstalacao}):*

![image](https://user-images.githubusercontent.com/124386955/225088942-589fea05-2549-47d4-810d-8fc559f48e70.png)


##  1.5 Necessária Aprovação Prévia de Projeto?

*Nesta etapa de aprovação prévia de projeto, após passar pelo cadastro reduzido e anexos, será iniciado um protocolo, número de atividade e nota de serviço.*

## 1.6 Informar Dados da Instalação

*É necessário informar os dados de instalação para montagem do json que iremos criar o projeto*

## 1.7 Informar Dados do Cliente 

*Iremos informar os dados do cliente, iniciando pelo endpoint (/api/parceironegocio/consultar/{documento}/{tipodocumento}) para validar o tipo de documento e se o mesmo está válido*

![image](https://user-images.githubusercontent.com/124386955/225089879-c29dd43f-a4e8-43b2-ac74-8206846a46dd.png)

*Posteriormente iremos validar a atividade econômica no endpoint (/api/criarprojeto/consultaratividadeeconomica)*














🔎
####  [ESPECIFICAÇÃO FUNCIONAL](https://everisgroup.sharepoint.com/sites/CPFL-ProjetoModernizaoPP/Documentos%20compartidos/Forms/AllItems.aspx?ct=1674129895118&or=Teams%2DHL&ga=1&noAuthRedirect=1&OR=Teams%2DHL&CT=1675966514137&clickparams=eyJBcHBOYW1lIjoiVGVhbXMtRGVza3RvcCIsIkFwcFZlcnNpb24iOiIyNy8yMzAxMDEwMDkxMyIsIkhhc0ZlZGVyYXRlZFVzZXIiOmZhbHNlfQ%3D%3D&id=%2Fsites%2FCPFL%2DProjetoModernizaoPP%2FDocumentos%20compartidos%2FGeneral%2F3%20%2D%20Execu%C3%A7%C3%A3o%2F1%20%2D%20Funcional%2F60%20%2D%20Liga%C3%A7%C3%A3o%20Nova%20ou%20Conex%C3%A3o%2C%20GD%20BT&viewid=2f393e46%2Dbc93%2D424d%2D81ed%2Da26e5ea5fd2c)