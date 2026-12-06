# language: pt
Funcionalidade: Mapeamento de dados pessoais no sistema de repasses judiciais
  Como analista de qualidade da FinCourt
  Quero identificar e classificar os dados pessoais processados pelo sistema
  Para garantir conformidade com a LGPD e subsidiar o plano de adequação

  Contexto:
    Dado que o sistema FinCourt processa repasses de verbas judiciais
    E possui componentes legados em COBOL, rotinas batch e APIs REST
    E lida com dados de usuários, tribunais, estados, comarcas, prefeituras e empresas

  Cenário: Identificar campo com dado pessoal em sistema legado
    Dado que o analista acessa o dicionário de dados do sistema legado COBOL
    Quando localiza o campo "NOME_BENEFICIARIO" na tabela de repasses
    Então o campo deve ser classificado como "dado pessoal"
    E deve ser registrado no inventário de dados da FinCourt
    E deve receber a marcação de "requer adequação à LGPD"

  Cenário: Identificar dado sensível em cadastro de usuário
    Dado que o sistema possui cadastro de usuários com campos de saúde ou biometria
    Quando o analista realiza a varredura do cadastro
    Então os campos sensíveis devem ser classificados como "dado pessoal sensível"
    E devem receber tratamento diferenciado conforme Art. 5º, II, da LGPD
    E devem ser incluídos no relatório de riscos do projeto

  Cenário: Mapear fluxo de dados entre legado e API
    Dado que uma API REST consome dados de uma tabela SQL alimentada por batch COBOL
    Quando o analista rastreia o fluxo ponta a ponta
    Então deve ser possível visualizar a origem e o destino do dado pessoal
    E o fluxo deve ser documentado no inventário de dados
    E deve ser sinalizado se há transferência para terceiros ou nuvem

  Esquema do Cenário: Classificação por tipo de entidade
    Dado que o sistema processa dados de "<entidade>"
    Quando o analista aplica a regra de classificação
    Então o dado deve ser tratado como "<classificacao>"

    Exemplos:
      | entidade      | classificacao          |
      | Usuário       | dado pessoal           |
      | Tribunal      | dado institucional     |
      | Comarca       | dado institucional     |
      | Prefeitura    | dado institucional     |
      | Empresa       | dado pessoal (sócio)   |
