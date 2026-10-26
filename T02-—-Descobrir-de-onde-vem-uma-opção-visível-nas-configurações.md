# 1. Objetivo

Investigar a origem de um elemento visível na interface de configurações do Android, identificando o recurso de texto correspondente, seus pontos de utilização no código-fonte e os componentes envolvidos na construção da tela.

A investigação utiliza como referência a opção de configuração do bloqueio de tela, com o texto "Choose a screen lock".

O objetivo é construir um mapa inicial dos arquivos, recursos e referências que poderão ser analisados nas próximas etapas de modificação do AOSP.

# 2. Escopo da investigação

Identificar o texto exibido na interface.

Localizar a definição da string nos recursos do aplicativo Settings.

Identificar o nome simbólico do recurso Android.

Pesquisar as referências desse identificador no código-fonte.

Diferenciar arquivos de tradução de referências utilizadas pela implementação.

Investigar o fluxo entre a interface, os componentes Java/Kotlin e a lógica de configuração do bloqueio de tela.

Registrar o procedimento e os resultados para reprodução pela equipe.

# 3. Identificação do texto na interface

Durante a navegação pelas configurações de segurança do Android, foi selecionado o texto:

`Choose a screen lock`

Esse texto é utilizado como ponto de partida para a investigação. Em vez de procurar diretamente por uma classe ou método, a análise começa pelo recurso textual que representa o conteúdo exibido na interface.

Essa abordagem permite relacionar um elemento visual a um identificador interno do projeto Android.

# 4. Localização do recurso de texto

## 4.1. Arquivo de recursos

No código-fonte do AOSP, a definição da string foi localizada no arquivo:

`packages/apps/Settings/res/values/strings.xml`

Trecho encontrado:

`<string name="lock_settings_picker_new_lock_title">
    Choose a screen lock
</string>`

O identificador do recurso é:

`lock_settings_picker_new_lock_title`

O arquivo strings.xml contém recursos textuais utilizados pelo aplicativo Settings.

O atributo name define o nome simbólico do recurso. Durante o processo de build do Android, os recursos são processados e disponibilizados à aplicação por meio do sistema de recursos Android, permitindo sua referência no código e nos layouts.

O identificador lock_settings_picker_new_lock_title indica que o texto está relacionado ao título da tela de seleção de um mecanismo de bloqueio de tela.

Observação: o nome do recurso sugere sua finalidade, mas a confirmação de onde ele é exibido depende do rastreamento de suas referências no código e, quando necessário, da análise do fluxo executado em tempo de execução.

# 5. Pesquisa das referências no código-fonte

## 5.1. Comando utilizado

A pesquisa foi realizada no diretório raiz do AOSP utilizando grep:

`grep -rnw . -e "lock_settings_picker_new_lock_title"`

### 5.2. Resultados observados

A pesquisa identificou referências em diversos arquivos de recursos, incluindo:

`packages/apps/Settings/res/values/strings.xml
packages/apps/Settings/res/values-pt-rBR/strings.xml
packages/apps/Settings/res/values-en-rGB/strings.xml
packages/apps/Settings/res/values-es/strings.xml
packages/apps/Settings/res/values-fr/strings.xml
packages/apps/Settings/res/values-ja/strings.xml
packages/apps/Settings/res/values-zh-rCN/strings.xml`