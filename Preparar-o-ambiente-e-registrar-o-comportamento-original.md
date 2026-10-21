# 1. Objetivo
Preparar o ambiente de desenvolvimento do Android Open Source Project (AOSP), compilar uma imagem do Android 14 e executá-la em um emulador, estabelecendo uma versão de referência antes da realização de quaisquer alterações no sistema.

Essa etapa também tem como finalidade registrar o comportamento original da interface e das opções disponíveis no dispositivo, permitindo comparações posteriores com a versão modificada.


# 2. Ambiente utilizado

Sistema Operacional - Ubuntu 22.04.4 LTS
Kernel - Linux 5.15.0-198-generic
Projeto - Android Open Source Project (AOSP)
Versáo do Android - Android 14
Manifesto utilizado - android-14.0.0_r27

# 3. Porcedimento Executado
## 3.1. Inicialização do repositório AOSP
Inicialmente, foi acessado o diretório pessoal do usuário e criado o diretório destinado ao código-fonte do AOSP.

`cd ~
mkdir aosp
cd aosp`

Como o diretório aosp já existia, o comando mkdir retornou a mensagem File exists. Isso não impediu a continuidade do processo, pois o diretório existente foi reutilizado.

Em seguida, foi inicializado o repositório com o manifesto correspondente a versão escolhida do Android:

`repo init --depth=1 \
  -u https://android.googlesource.com/platform/manifest \
  -b android-14.0.0_r27`

O parâmetro --depth=1 limita a profundidade do histórico Git obtido, enquanto -b seleciona a revisão do Android utilizada no projeto.

### 3.2. Sincronização do código-fonte

Após a inicialização, foi realizada a sincronização dos repositórios:

`repo sync -c -j$(nproc)`
Resultado: a sincronização foi concluída com sucesso, abrangendo 1.233 projetos.

A saída do terminal confirmou:

`Syncing: 100% (1233/1233), done
repo sync has finished successfully.
`
### 3.3. Configuração do ambiente de compilação

Após a sincronização, foi carregado o ambiente de compilação do AOSP:
`source build/envsetup.sh
`
Em seguida, foi selecionado o alvo de compilação para o emulador:

`lunch sdk_phone_x86_64-userdebug
`
A configuração foi concluída corretamente. Entre os parâmetros identificados na saída estão:


`PLATFORM_VERSION=14
TARGET_PRODUCT=sdk_phone_x86_64
TARGET_BUILD_VARIANT=userdebug
TARGET_ARCH=x86_64
HOST_OS=linux
`
#### 3.4. Compilação do AOSP

Com o ambiente configurado, foi executado a compilacão

`m`

O sistema apresentou um aviso sobre a memória disponível, indicando aproximadamente 15,4 GB, abaixo da referência de 16 GB recomendada para a configuração utilizada.

Apesar desse aviso, a compilação foi concluída com sucesso:

ninja: no work to do.

#### build completed successfully (13 seconds) ####


A mensagem ninja: no work to do indica que não havia tarefas de compilação pendentes naquele momento.

3.5. Inicialização do emulador

Foi inicializado o comando do emalador

`Emulator &`

O emulador foi inicializado e informou a conclusão do processo de boot:
`INFO | Android emulator version 34.1.1.0
INFO | Setting display: 0 configuration to: 1440x2960, dpi: 560x560
INFO | Boot completed in 29541 ms`

O tempo de inicialização registrado foi de aproximadamente 29,5 segundos.

Também foram apresentados avisos relacionados à biblioteca Vulkan e à autenticação do serviço gRPC. Esses avisos não impediram a inicialização do emulador, conforme demonstrado pela mensagem Boot completed.

Observação: a inicialização do processo do emulador foi confirmada pelo terminal. A validação visual completa da interface e o registro das opções originais devem ser documentados com uma captura de tela ou gravação do dispositivo.

4. Guia de reproducão

cd ~/aosp

repo init --depth=1 \
  -u https://android.googlesource.com/platform/manifest \
  -b android-14.0.0_r27

repo sync -c -j$(nproc)

source build/envsetup.sh
lunch sdk_phone_x86_64-userdebug

m
emulator

Essa Wiki, pressupõe que as dependencias do AOSP já estejam instaladas corretamente.
Observacão: Essa compilação inicial completa pode exigir bastante tempo, espaço em disco e memória.