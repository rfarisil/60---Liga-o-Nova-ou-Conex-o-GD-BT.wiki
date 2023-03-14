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

![image](https://user-images.githubusercontent.com/124386955/225090103-e0f33c77-9a2f-4f19-83b3-8b801670aecd.png)

*E na sequência sua natureza jurídica no endpoint (/api/criarprojeto/consultarnaturezajuridica)*

![image](https://user-images.githubusercontent.com/124386955/225090197-01090108-d348-4063-948f-74d8003918e4.png)


*Posteriormente iremos verificar o cep no endpoint (api/internal/getendereco/{cep})*


![image](https://user-images.githubusercontent.com/124386955/225090283-e6304645-42ae-4007-b436-dc65dbfc5ad6.png)


## 1.9 Informar a Categoria Existente

*Caso existir a Categoria Cadastrada (Escolher entre Ligação Nova ou Conexão) não há necessidade de fazer o preenchimento manual da Categoria Existente.  
Caso não existir a Categoria Cadastrada, habilitar a tabela abaixo para que o projetista informe a Categoria Existente. Informações adicionadas ao json do validar projeto*


## 1.10 Informar Dados de Geração


*Será informado os dados de geração ao json do validar projeto*

## 1.11 Calcular Categoria da Potência do Gerador

*Caso seja Análise Prévia de Projeto, utilizaremos o campo Potência Instalada do Gerador (Informar Dados de Carga) para realizar o cálculo da Categoria da Potência do Gerador.  Informações adicionadas ao json do validar projeto*

## 1.12 Calcular Carga Projetada ou Utilizar a Categoria Existente

*Será calculado a carga projetada e adicionado ao json do validar projeto*

## 1.13 Calcular Categoria Resultante e Informar a Categoria Selecionada
 
*Conforme regras acima, iremos comparar a Categoria da Potência do Gerador com a Categoria da Carga Projetada ou a Categoria Existente. A maior categoria entre as duas será a Categoria Resultante.*

## 1.14 Informar Dados das Beneficiárias
 
*Nesta etapa do fluxo iremos transformar o ANEXO G em campos estruturados.*

## 1.15 Confirmar Envio do Pedido

*Nesse momento será apresentado a tela para confirmação do pedido que irá realizar posts nos endpoints: (/api/criarProjeto/validarprojeto)*

![image](https://user-images.githubusercontent.com/124386955/225091999-1b3aed36-8410-432b-8440-5fc84fc830b2.png)

*Depois iremos bater no endpoint (/api/criarprojeto)*

![image](https://user-images.githubusercontent.com/124386955/225092053-74d8246c-47e9-4527-a925-1a31c49e66d4.png)

### Clique para Expandir Lista JSON
<details><summary>Expandir</summary>
<p>


```
{
  "cd_Classificacao": 60,
  "cd_Classe": 1,
  "id_Subclasse": 1,
  "id_Finalidade_Uso": 1, 
  "dt_Ligacao_Prevista": "2023-12-31",  
  "vl_Potencia_Gerador": 25,  
  "ds_Titulo": "TESTE PROJETO 60",
  "vl_carga_total_projetada": 35,
  "email_Profissional_Responsavel": "teste@teste.com",
  "enderecoInstalacao": {
    "cd_Segmento": 5,
    "cd_Logradouro": 2020831,
    "cd_Bairro": 145521,
    "cd_Municipio": 3520509,
    "nr_Cep": "13348380",
    "nm_Logradouro": "R ANTONIO CANTELLI",
    "nm_Bairro": "JD MORADA DO SOL",
    "nr_Imovel": "616",
    "cd_Tipo_complemento": "BL",
    "cd_Tipo_complemento_2": "AP",
    "ds_Complemento": "A",
    "ds_Complemento_2": "210",
    "ds_Referencia": "Em frente ao posto de gasolina",
    "ds_Localizacao": "URBANA"  },
  "cliente": {
    "tipoPessoa": 1,
    "razaoSocial": "ILIARIOS S",
    "nomeFantasia": "",
    "dataInicioAtividadeEconomica": "11/06/2007",
    "cnpj": "08891158000100",
    "telefone": "string",
    "celular": "(19)99140-0808",
    "email": "karina.barrufi@pdg.com.br",
    "codigoNaturezaJuridica": "213-5",
    "IdFinalidadeUso": 280  },
  "enderecoCliente": {
    "cd_Segmento": 5,
    "cd_Logradouro": 2020831,
    "cd_Bairro": 145521,
    "cd_Municipio": 3520509,
    "nr_Cep": "13348380",
    "nm_Logradouro": "R ANTONIO CANTELLI",
    "nm_Bairro": "JD MORADA DO SOL",
    "nr_Imovel": "600",
    "cd_Tipo_complemento": "BL",
    "cd_Tipo_complemento_2": "AP",
    "ds_Complemento": "B",
    "ds_Complemento_2": "200",
    "ds_Referencia": "Em frente ao posto de gasolina",
    "ds_Localizacao": "URBANA"  },  
  "enderecoCorrespondencia": {
    "eIgualEnderecoInstalacao": true  },
  "formularioAnexoF": {
    "nm_Usina": "Usina Itaipú",
    "outorga_Registro": true,
    "ceg": "abcde",
    "nr_Ato_Outorga_Registro": "4756374865",
    "Ano_Ato_Outorga_Registro": "2022",
    "fontesGeracao": [
      {
        "cd_Fonte_Geradora": 2,
        "dt_Imp_Un_Geradora": "2021-06-01",
        "area_Ocupada_Arranjo": 12,
        "modulos": [
          {
            "qtd_Total": 1,
            "fabricante": "Weg",
            "modelo": "fgt-32345",
            "potencia_Pico": 10          }
        ],
        "inversores": [
          {
            "qtd_Total": 1,
            "fabricante": "Seg",
            "modelo": "54645-faadf",
            "potencia_Nominal": 20          }
        ],
        "Potencia_Pico_Total_Modulos": 10,
        "Potencia_Total_Inversores": 20,
        "Potencia_Nominal_Geracao": 10      }
    ]
  },
  "contatoComercial": {
    "nome": "ANDRÉ",
    "sobrenome": "MUNIZ",
    "email": "andremuniz@gmail.com",
    "cpf": "210.497.288-40",
    "telefone": "(19) 3945-3652",
    "celular": "(19) 99352-4367"  },
  "projetoInformacoesAdicionais": {
    "latitude": "-22.85692",
    "longitude": "-47.04598",
    "Nr_Uc_Medidor_Vizinho": "140",
    "cd_Fonte_Geradora": "01",
    "cd_Sistema_Compensacao": "01",     
    "nr_Atividade_Analise_Previa": "109876354",
    "fg_Ligacao": true,
    "fg_conexao":false,
    "fg_Mudanca_Posicao_Ponto_Entrega": true,
    "fg_Extensao_Complementacao_Rede_Distribuicao": true,
    "inscricaoEstadual": "445068647110",
    "fg_Autoriza_Entrega_Documento_Custo_Obra": true,
    "Cd_Categoria_Existente": 1,
    "Cd_Categoria_Cadastrada": 1,
    "Cd_Categoria_Escolhida": 1  },
    "instalacaoSap": {
        "tensaoFornecimento": "380"    
	}
}

```

</p>
</details>




## 1.16 Anexar Arquivos

*Nesta etapa devemos anexar os arquivos (/api/arquivos/salvararquivo) solicitados na EF, conforme os prints*


![image](https://user-images.githubusercontent.com/124386955/225092277-bbc55bcf-7412-4e3d-a5e1-fe986e50ae3d.png)

![image](https://user-images.githubusercontent.com/124386955/225092298-1cc89244-26e2-4c12-b80f-e53009319d73.png)

![image](https://user-images.githubusercontent.com/124386955/225092326-4760c166-2b0a-4a5a-8b94-8b6846057892.png)

![image](https://user-images.githubusercontent.com/124386955/225092352-1ead0e2e-a83e-4dcb-a4a5-87b7e47ca6d4.png)

![image](https://user-images.githubusercontent.com/124386955/225092387-ffd585c1-60d3-4a89-b33e-2db64bfaa754.png)

![image](https://user-images.githubusercontent.com/124386955/225092427-435bd553-6206-47b4-8ea4-ad83363f3a99.png)

*Após os anexos serem adicionados, devemos finalizar o projeto no endpoint (/api/finalizarprojeto?codigoProjeto={codigoProjeto})*


########### FALTA PRINT ################





















🔎
####  [ESPECIFICAÇÃO FUNCIONAL](https://everisgroup.sharepoint.com/sites/CPFL-ProjetoModernizaoPP/Documentos%20compartidos/Forms/AllItems.aspx?ct=1674129895118&or=Teams%2DHL&ga=1&noAuthRedirect=1&OR=Teams%2DHL&CT=1675966514137&clickparams=eyJBcHBOYW1lIjoiVGVhbXMtRGVza3RvcCIsIkFwcFZlcnNpb24iOiIyNy8yMzAxMDEwMDkxMyIsIkhhc0ZlZGVyYXRlZFVzZXIiOmZhbHNlfQ%3D%3D&id=%2Fsites%2FCPFL%2DProjetoModernizaoPP%2FDocumentos%20compartidos%2FGeneral%2F3%20%2D%20Execu%C3%A7%C3%A3o%2F1%20%2D%20Funcional%2F60%20%2D%20Liga%C3%A7%C3%A3o%20Nova%20ou%20Conex%C3%A3o%2C%20GD%20BT&viewid=2f393e46%2Dbc93%2D424d%2D81ed%2Da26e5ea5fd2c)