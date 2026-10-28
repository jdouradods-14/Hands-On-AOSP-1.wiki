Etapa: Validação

Objetivo. Garantir que a Tela Soma continue protegendo o aparelho quando o usuário troca de método de bloqueio, reinicia o aparelho ou apaga e acende a tela.

Como a persistência foi resolvida. Na primeira versão, a Tela Soma era ligada por uma propriedade temporária do sistema, que se perdia a cada reinício. Para esta etapa, a configuração passou a ser gravada nas configurações seguras do Android, por usuário. Esse valor fica salvo em disco, sobrevive ao reinício e pode ser alterado pelo próprio app de Configurações. A regra adotada é: quando não houver credencial cadastrada, a Tela Soma substitui o simples deslizar. Se houver PIN, padrão ou senha, a credencial real sempre tem prioridade, então a Tela Soma nunca enfraquece um bloqueio existente.

Testes de troca de método. Todos começam com o bloqueio em “Deslizar”.

Deslizar - Tela Soma: escolher Tela Soma em Configurações › Bloqueio de tela, apagar e acender a tela. Esperado: ao deslizar, aparece a conta em vez do desbloqueio direto.
Tela Soma - PIN (troca para um método existente): escolher PIN, apagar e acender. Esperado: o aparelho pede o PIN, e não a Tela Soma.
PIN - Tela Soma: voltar para a Tela Soma. O sistema pede o PIN atual antes de permitir a troca. Depois, apagar e acender. Esperado: a Tela Soma volta a aparecer.
Tela Soma - Deslizar (retorno a um método existente): escolher Deslizar, apagar e acender. Esperado: deslizar desbloqueia direto, como no Android original.

Testes de mudança de estado

Reinício: com a Tela Soma ativa, reiniciar o aparelho. Esperado: depois do boot, a Tela Soma continua ativa.
Apagar/acender após erro: errar a soma, apagar e acender a tela. Esperado: aparecem novos números e o aparelho continua bloqueado.
Mudança com a tela de bloqueio visível: ligar ou desligar a Tela Soma enquanto a tela de bloqueio está aberta. Esperado: o comportamento muda na hora, sem precisar reiniciar o sistema.

https://github.com/user-attachments/assets/83007d38-a5f8-4f0c-9119-6ad26f67f135



