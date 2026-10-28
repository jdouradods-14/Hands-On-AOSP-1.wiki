**Etapa:** Desbloqueio

## Objetivo

Implementar a interface da Tela Soma no Keyguard, permitindo que o usuário informe a resposta do desafio matemático e solicite o desbloqueio.

## 1. Implementação da interface

Conforme as páginas 6 a 13 da documentação, foram criados os seguintes arquivos no SystemUI:

- `keyguard_math_view.xml`: define o layout com a expressão matemática, campo numérico, mensagem de erro e botão **Desbloquear**.
- `KeyguardMathView.java`: controla a apresentação dos elementos da interface.
- `KeyguardMathViewController.java`: gera os números, valida a resposta e gerencia o desbloqueio.
- `strings_math_lock.xml`: contém as instruções, os textos e as mensagens da interface.

## 2. Validação da resposta

O método `verifyAnswer()` compara a entrada do usuário com a soma esperada.

- **Resposta correta:** chama `dismiss()` para solicitar o desbloqueio.
- **Resposta incorreta:** gera novos números, limpa o campo e exibe uma mensagem de erro.
- **Entrada vazia:** não permite prosseguir com a validação.

A resposta pode ser enviada pelo botão **Desbloquear** ou pela ação de conclusão do teclado (`IME_ACTION_DONE`/Enter).

## 3. Integração com o Keyguard

Conforme as páginas 16 a 20, foram modificados arquivos do SystemUI para integrar a nova interface ao fluxo de autenticação:

- `KeyguardSecurityModel.java`: seleciona o modo `Math`.
- `KeyguardInputViewController.java`: instancia o Controller da Tela Soma.
- `KeyguardSecurityViewFlipperController.java`: associa o modo ao layout.
- `KeyguardSecurityContainerController.java`: trata a finalização do desbloqueio.
- `KeyguardStateControllerImpl.java` e `KeyguardViewMediator.java`: integram o estado de bloqueio.

## 4. Comparação entre cadastro e desbloqueio

O cadastro ocorre no aplicativo **Settings**, onde a Tela Soma aparece como opção de bloqueio. O desbloqueio ocorre no **SystemUI**, que apresenta o desafio e valida a resposta digitada.

Os arquivos `ScreenLockType.java`, `ChooseLockGenericController.java` e `security_settings_picker.xml` participam da disponibilização da opção nas Configurações.

## 5. Evidências e testes

Registrar capturas de tela ou vídeo demonstrando:

- Exibição do desafio e do campo numérico.
- Envio de resposta correta e desbloqueio.
- Tratamento de resposta incorreta e geração de novo desafio.
- Comparação entre a seleção do método nas Configurações e a interface de desbloqueio.

## Conclusão

A T05 implementa a interface e a lógica de entrada da Tela Soma, integrando-as ao Keyguard do AOSP Android 14.

**Limitação:** a Tela Soma é demonstrativa e não constitui uma credencial de segurança real, conforme descrito na página 3 da documentação.

<img width="1245" height="2560" alt="image" src="https://github.com/user-attachments/assets/047dcaf9-4901-4329-9297-dad39ca8e78b" />
