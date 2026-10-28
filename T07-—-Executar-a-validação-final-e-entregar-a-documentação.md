<p dir="ltr"><strong>Etapa: Documentação</strong></p>
<p dir="ltr"><strong>Objetivo.</strong> Entregar a Tela Soma de forma compreensível, reproduzível e demonstrada de ponta a ponta. A Tela Soma é um novo modo de tela de bloqueio para o AOSP Android 14 (android-14.0.0_r27): o usuário vê dois números de 0 a 9 e desbloqueia digitando a soma.</p>
<hr>
<p dir="ltr"><strong>1. Buscas e conceitos</strong></p>
<p dir="ltr">Para implementar a Tela Soma, foi preciso entender como o Android decide qual tela de bloqueio mostrar. Os conceitos principais estudados foram:</p>
<ul dir="ltr">
<li><strong>Keyguard:</strong> a parte do SystemUI responsável pela tela de bloqueio e pelo <em>bouncer</em>, que é a tela onde o usuário digita PIN, senha ou padrão.</li>
<li><strong>SecurityMode:</strong> a lista de tipos de bloqueio que o Keyguard conhece (PIN, senha, padrão, nenhum etc.). A Tela Soma entrou como um novo modo, chamado <em>Math</em>.</li>
<li><strong>Padrão View + Controller:</strong> cada tela do bouncer tem uma parte visual (View) e uma parte com a lógica (Controller). A Tela Soma seguiu o mesmo padrão das telas que já existem.</li>
<li><strong>Settings.Secure:</strong> área de configurações do Android gravada em disco e separada por usuário. Foi usada para que a escolha da Tela Soma sobreviva ao reinício.</li>
<li><strong>Ciclo de build do AOSP:</strong> compilar somente o SystemUI ou o Settings e enviar ao emulador sem gerar a imagem inteira de novo.</li>
</ul>
<p dir="ltr"><strong>2. Decisões técnicas</strong></p>
<ul dir="ltr">
<li><strong>Não é uma credencial real.</strong> Criar uma credencial de verdade exigiria alterar o serviço de senhas, o Gatekeeper e a criptografia do armazenamento. A Tela Soma foi tratada como uma demonstração de customização do Keyguard e substitui apenas o modo “Deslizar”.</li>
<li><strong>A credencial real sempre vence.</strong> Se houver PIN, padrão ou senha, o sistema ignora a Tela Soma. Assim, a mudança nunca enfraquece um bloqueio existente.</li>
<li><strong>Novos números a cada erro.</strong> Isso impede que alguém tente todos os resultados de 0 a 18 em sequência.</li>
<li><strong>Os erros não contam como tentativas de senha.</strong> Errar a soma não afeta o contador de tentativas das credenciais reais.</li>
<li><strong>O desbloqueio não conta como autenticação forte.</strong> Assim, a Tela Soma não reativa a biometria nem o Smart Lock.</li>
<li><strong>Uma única fonte da verdade.</strong> Um único componente decide se o aparelho está “seguro” por causa da Tela Soma, e os demais apenas consultam esse estado.</li>
<li><strong>Persistência em Settings.Secure.</strong> A primeira versão usava uma propriedade de depuração que se perdia no reinício. Ela foi substituída por uma chave gravada em disco.</li>
<li><strong>Textos em arquivos de recursos.</strong> Isso permite tradução e segue o padrão do AOSP. Os textos ficaram em arquivos separados para evitar conflitos em atualizações.</li>
</ul>
<p dir="ltr"><strong>3. Arquivos criados e alterados</strong></p>
<p dir="ltr"><em>SystemUI — arquivos criados</em></p>
<ul dir="ltr">
<li><strong>strings_math_lock.xml:</strong> textos da Tela Soma no bouncer.</li>
<li><strong>keyguard_math_view.xml:</strong> layout da tela, com a conta, o campo de resposta, a mensagem de erro e o botão.</li>
<li><strong>KeyguardMathView.java:</strong> a parte visual; só mostra o que o Controller manda.</li>
<li><strong>KeyguardMathViewController.java:</strong> a lógica; sorteia os números, confere a resposta, gera uma nova conta a cada erro e desbloqueia quando o usuário acerta.</li>
<li><strong>KeyguardMathLockConfig.java:</strong> o interruptor; lê a configuração salva e avisa o sistema quando ela muda.</li>
</ul>
<p dir="ltr"><em>SystemUI — arquivos alterados</em></p>
<ul dir="ltr">
<li><strong>KeyguardSecurityModel.java:</strong> recebeu o novo modo <em>Math</em> e passou a escolhê-lo quando não há credencial e a Tela Soma está ligada.</li>
<li><strong>AuthenticationRepository.kt:</strong> o modo <em>Math</em> foi tratado como PIN, para que o sistema não considere o aparelho desbloqueado.</li>
<li><strong>KeyguardInputViewController.java:</strong> passou a criar o Controller da Tela Soma.</li>
<li><strong>KeyguardSecurityViewFlipperController.java:</strong> passou a carregar o layout da Tela Soma.</li>
<li><strong>KeyguardSecurityContainerController.java:</strong> passou a aceitar o desbloqueio vindo do modo <em>Math</em>.</li>
<li><strong>KeyguardStateControllerImpl.java:</strong> com a Tela Soma ligada, o aparelho passa a ser considerado “seguro”, e o estado é recalculado quando a configuração muda.</li>
<li><strong>KeyguardViewMediator.java:</strong> passou a consultar o estado acima.</li>
</ul>
<p dir="ltr"><em>Settings — arquivos criados e alterados</em></p>
<ul dir="ltr">
<li><strong>strings_math_lock.xml (criado):</strong> nome e descrição da opção.</li>
<li><strong>ic_lock_math.xml (criado):</strong> ícone “+”.</li>
<li><strong>security_settings_picker.xml (alterado):</strong> a Tela Soma entrou na lista de Bloqueio de tela, logo abaixo de “Deslizar”.</li>
<li><strong>ScreenLockType.java (alterado):</strong> novo tipo <em>MATH</em>, com o mesmo nível de segurança do “Deslizar”.</li>
<li><strong>ChooseLockGenericController.java (alterado):</strong> controla quando a opção aparece e qual título ela recebe. Ela fica escondida em perfis de trabalho e quando o sistema exige um bloqueio seguro.</li>
</ul>
<p dir="ltr"><strong>4. Reprodutibilidade</strong></p>
<ul dir="ltr">
<li><strong>Ambiente:</strong> AOSP android-14.0.0_r27, alvo sdk_phone_x86_64-userdebug, branch de trabalho tela-soma nos projetos frameworks/base e packages/apps/Settings.</li>
<li><strong>Passos:</strong> preparar o ambiente de build, iniciar o emulador com o sistema gravável, compilar o SystemUI e o Settings, enviar os arquivos ao emulador e reiniciar os apps.</li>
<li><strong>Ativação:</strong> pela opção em Configurações › Bloqueio de tela ou, enquanto a Etapa 7 não termina, por um comando adb.</li>
</ul>
<p dir="ltr"><strong>5. Roteiro do vídeo (1 a 2 minutos)</strong></p>
<ol dir="ltr">
<li>Mostrar Configurações › Bloqueio de tela, com a opção “Tela Soma” na lista.</li>
<li>Ativar a Tela Soma e apagar a tela.</li>
<li>Acender a tela e deslizar: aparece a conta.</li>
<li>Errar de propósito: aparece a mensagem de erro e novos números.</li>
<li>Acertar a soma: o aparelho desbloqueia.</li>
<li>Reiniciar o emulador e mostrar que a Tela Soma continua ativa.</li>
<li>Trocar para PIN e mostrar que o PIN é pedido. Depois, voltar para “Deslizar”.</li>
</ol>
</div>
<p dir="ltr"><strong>6. Fontes consultadas e adaptações</strong></p>
<ul dir="ltr">
<li>Código-fonte do AOSP Android 14, em especial as telas de PIN e SIM PUK do Keyguard, que serviram de modelo para a View e o Controller da Tela Soma.</li>
<li>Tratamento da opção “Deslizar” no Settings, adaptado para a nova opção.</li>
<li>[Adicionar aqui os links da documentação oficial, tutoriais, fóruns e ferramentas de IA usados.]</li>
</ul>
<p dir="ltr"><strong>7. Limitações</strong></p>
<ul dir="ltr">
<li>A Tela Soma não é um mecanismo de segurança: os números ficam visíveis e qualquer pessoa resolve a conta.</li>
<li>Ela substitui apenas o “Deslizar”. Com PIN, padrão ou senha, não aparece.</li>
<li>Ela vale apenas para o usuário atual do aparelho. Não foi testada com vários usuários.</li>


https://github.com/user-attachments/assets/9817336b-eed1-4ebb-846f-9225b161803a