# Roteiro de Validacao na Hostinger Antes de Substituir Arquivos

Objetivo: validar a nova versao do MobilizaPro em ambiente real PHP/MySQL sem substituir a versao em producao.

## Opcao rapida no GitHub Pages

O GitHub Pages nao executa PHP nem MySQL. Portanto, a URL normal deve mostrar aviso de hospedagem incorreta.

Para validar apenas telas, navegacao e regras de interface, use:

`https://SEU-USUARIO.github.io/SEU-REPOSITORIO/?demo=1`

Esse modo:

- entra com usuario gerencial de validacao;
- mostra banner de modo estatico;
- salva dados apenas no navegador via `localStorage`;
- nao chama `api/auth.php`;
- nao chama `api/store.php`;
- nao valida banco, CSRF, sessao PHP ou concorrencia real.

Use esse modo para conferir rapidamente recrutador, grafico, ASO e navegacao. Para aprovar salvamento real e multiusuario, use a homologacao Hostinger abaixo.

## 1. Criar uma pasta de homologacao

No Gerenciador de Arquivos da Hostinger, crie uma pasta separada, por exemplo:

`public_html/mobilizapro-homologacao`

Nao envie inicialmente para a pasta oficial usada em producao.

## 2. Usar banco de homologacao

Recomendado: criar um banco MySQL separado para teste, por exemplo:

`u365253722_mobiliza_homolog`

Depois importe um backup recente do banco de producao para esse banco de homologacao.

Evite testar diretamente no banco oficial, porque os lancamentos de teste podem virar dados reais.

## 3. Configurar o arquivo config/config.php

Na pasta de homologacao, edite:

`config/config.php`

Preencha os dados do banco de homologacao:

- host
- database
- user
- pass

Mantenha `charset` como `utf8mb4`.

## 4. Rodar verificacao tecnica

Acesse no navegador:

`https://SEU-DOMINIO/mobilizapro-homologacao/preflight.php`

Validar se aparecem como OK:

- PHP 8.1 ou superior
- PDO MySQL
- Conexao com MySQL
- Permissao de sessao
- Arquivos principais encontrados

## 5. Rodar atualizacao segura do banco

Depois acesse:

`https://SEU-DOMINIO/mobilizapro-homologacao/database/upgrade.php`

O upgrade foi preparado para ser incremental:

- cria tabelas ausentes
- adiciona colunas faltantes
- nao executa DROP
- nao executa TRUNCATE
- nao executa DELETE fisico

## 6. Testar login

Acesse:

`https://SEU-DOMINIO/mobilizapro-homologacao/`

Validar:

- Tela de login abre sem alerta de resposta invalida
- CPF e senha entram normalmente
- Usuario aparece no topo/sessao
- Logout funciona
- Perfil sem permissao nao edita modulo bloqueado

## 7. Testar regras solicitadas

### Recrutador

1. Logar com usuario de recrutamento.
2. Lancar ou recrutar uma pessoa.
3. Abrir o card do recrutamento.
4. Confirmar que aparece o nome do recrutador conforme usuario logado.

### Grafico

1. Abrir o grafico do pipeline/crachas.
2. Conferir se a leitura agora e Vagas Solicitadas x Vagas Declinadas.
3. Validar se os numeros batem com solicitacoes de vagas e vagas declinadas.

### Medicina/ASO

1. Abrir Medicina/ASO.
2. Confirmar campos:
   - Data Marcacao ASO
   - Status Pendente
   - Data Emissao ASO
   - Status Concluido
3. Testar caso atrasado conforme matriz.
4. Confirmar que o sistema exige justificativa antes de concluir.

## 8. Testar salvamento multiusuario

Use dois navegadores diferentes ou uma janela normal e uma anonima.

1. Usuario A entra no sistema.
2. Usuario B entra no sistema.
3. Usuario A lanca um registro.
4. Usuario B lanca outro registro quase ao mesmo tempo.
5. Confirmar que nenhum alerta fica sem orientacao.
6. Confirmar que o indicador de salvamento pendente some apos confirmar.
7. Recarregar as duas sessoes.
8. Confirmar que os dois lancamentos aparecem.

Teste adicional recomendado:

1. Desligar temporariamente a internet de uma sessao.
2. Fazer um lancamento.
3. Religar a internet.
4. Confirmar que o sistema tenta reenviar e processa a pendencia.

## 9. Validar que nao ha erro no console

No navegador, aperte F12 e abra Console.

Nao deve haver erro vermelho relacionado a:

- `api/auth.php`
- `api/store.php`
- JSON invalido
- CSRF
- MySQL

## 10. Depois de aprovado

Somente apos todos os testes:

1. Fazer backup dos arquivos atuais da producao.
2. Fazer backup do banco oficial.
3. Substituir os arquivos da pasta oficial.
4. Copiar para producao o `config/config.php` com os dados do banco oficial.
5. Acessar `database/upgrade.php` uma vez na producao.
6. Testar login e um lancamento real controlado.
7. Remover ou bloquear `preflight.php`, `database/install.php` e `database/upgrade.php` se a politica interna exigir.

## Criterio de aprovacao

A versao pode substituir a producao quando:

- Login funciona na homologacao.
- Dados salvam e aparecem apos recarregar.
- Dois usuarios simultaneos nao perdem lancamento.
- Recrutador aparece corretamente.
- Grafico usa vagas solicitadas x vagas declinadas.
- ASO exige justificativa quando atrasado.
- Nao ha erro vermelho no console.
- Backup de arquivos e banco foi feito antes da troca.
