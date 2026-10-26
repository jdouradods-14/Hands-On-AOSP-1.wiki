1. Objetivo

Preparar o ambiente de desenvolvimento do Android Open Source Project (AOSP), compilar o sistema, configurar o emulador e registrar o comportamento original da interface antes de realizar qualquer modificação no código-fonte.

Esta etapa estabelece uma referência (baseline) para comparar o comportamento do sistema antes e depois das alterações implementadas nas próximas etapas do projeto.

2. Escopo da atividade

Configuração do ambiente de compilação do AOSP.

Sincronização do código-fonte e seleção do produto de compilação.

Compilação do alvo de referência.

Inicialização e verificação do emulador Android.

Registro visual da interface original de segurança e privacidade.

Captura dos eventos de entrada durante a interação com a interface.

Documentação dos procedimentos necessários para reproduzir o ambiente.

3. Preparação do ambiente AOSP

3.1. Inicialização do repositório

Instalar previamente as dependências necessárias à compilação do Android e configurar o Git e o utilitário repo, conforme a documentação oficial do AOSP.

Criar o diretório de trabalho:

`mkdir -p ~/aosp
cd ~/aosp`

Inicializar o repositório. O exemplo abaixo utiliza a branch Android 14; o manifesto e a revisão devem corresponder à versão definida para o projeto.

`repo init -u https://android.googlesource.com/platform/manifest \
    -b android-14.0.0_r1`

3.2. Sincronização do código-fonte

Executar a sincronização dos repositórios:

`repo sync -c -j$(nproc)
`
O comando obtém os projetos definidos pelo manifesto selecionado e sincroniza o código-fonte necessário à compilação.

`repo status
repo manifest -r -o manifest-pinned.xml`

O arquivo manifest-pinned.xml registra as revisões dos projetos sincronizados, facilitando a reprodução do ambiente.

3.3. Configuração do ambiente de compilação

No diretório raiz do AOSP, carregar as funções de compilação e selecionar o produto de referência:

`cd ~/aosp
source build/envsetup.sh
lunch sdk_phone_x86_64-userdebug`

A variante userdebug permite executar ferramentas de depuração e realiza análises do sistema durante o desenvolvimento.

3.4. Compilação

Executar a compilação de referência:

`m`

4. Configuração e execução do emulador

Após a compilação, inicializar o ambiente do emulador Android. 

`emulator`

