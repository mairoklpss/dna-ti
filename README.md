# Mergulho do Bit — placar ao vivo

O jogo é uma página estática (`index.html`). O placar usa o **Firebase Realtime Database** do projeto `dna-ti-bit`. A configuração do aplicativo web, incluindo `databaseURL`, já está no HTML. Cada navegador entra com autenticação anônima e grava seu melhor resultado em `mergulho_bit_scores/<uid>`.

## Configuração no Firebase

1. No projeto **dna-ti-bit**, abra **Authentication → Sign-in method** e ative **Anônimo**.
2. Em **Authentication → Sign-in method**, ative também **E-mail/senha**. Em **Authentication → Users**, crie a conta que poderá zerar o placar e copie o UID exibido para ela.
3. Em **Realtime Database → Dados**, crie `admins/<UID>` com o valor booleano `true`, substituindo `<UID>` pelo identificador da conta criada. Não coloque a senha no banco nem no código.
4. Abra **Realtime Database → Regras** e publique as regras abaixo. Elas permitem a leitura aos jogadores autenticados, a escrita de cada jogador apenas no próprio resultado e a limpeza geral apenas ao UID cadastrado em `admins`. As regras do projeto antigo não são transferidas automaticamente.

```json
{
  "rules": {
    "mergulho_bit_scores": {
      ".read": "auth != null",
      ".write": "auth != null && root.child('admins').child(auth.uid).val() === true && !newData.exists()",
      "$uid": {
        ".write": "auth != null && auth.uid === $uid && newData.exists()",
        ".validate": "newData.hasChildren(['name', 'dept', 'score', 'solutions', 'automations', 'updatedAt']) && newData.child('name').isString() && newData.child('name').val().length > 0 && newData.child('name').val().length <= 24 && newData.child('dept').isString() && newData.child('dept').val().length > 0 && newData.child('dept').val().length <= 40 && newData.child('score').isNumber() && newData.child('score').val() >= 0 && newData.child('solutions').isNumber() && newData.child('solutions').val() >= 0 && newData.child('automations').isNumber() && newData.child('automations').val() >= 0 && newData.child('updatedAt').isNumber()"
      }
    }
  }
}
```

Para iniciar outra rodada, abra o modo telão, clique em **Nova rodada: zerar placar** e informe o e-mail e a senha da conta administrativa. O botão apaga apenas `mergulho_bit_scores`; o telão e todos os celulares recebem o placar vazio em tempo real. O administrador também pode apagar esse nó diretamente em **Realtime Database → Dados**. Como o resultado é calculado no celular, a autenticação anônima e essas regras protegem os registros de outros jogadores, mas não impedem alguém de falsificar o próprio resultado. Para competição com prêmio, valide a pontuação em um servidor confiável.

## Publicar e testar

- Publique `index.html` em HTTPS, por exemplo no GitHub Pages ou Vercel, sem etapa de build.
- Abra a página no telão com `?telao=1`. O QR Code aponta para a mesma URL sem esse parâmetro. Não use `file://`, pois o celular não conseguirá acessar esse endereço.
- Escaneie o QR Code em outro aparelho, conclua uma partida de 30 segundos e confira o resultado no telão. O placar é enviado ao fim da partida.
- O indicador deve mostrar **Ao Vivo • Nuvem**. Se mostrar **Modo Local Ativo** ou **Erro no placar**, confira o console do navegador e verifique se a autenticação anônima e as regras foram ativadas no projeto `dna-ti-bit`.

O modo local funciona apenas na memória e entre abas do mesmo navegador; ele não substitui o placar compartilhado pelo Firebase.

## Pontuação da partida

Cada partida de 30 segundos apresenta a mesma sequência de **80 bolinhas**: 40 azuis (+10 pontos), 20 amarelas (+25 pontos) e 20 vermelhas (−15 pontos). Vermelhas e amarelas são espaçadas ao longo de cada fase para evitar longos trechos sem uma cor e rajadas concentradas logo depois. A chuva acelera em cinco fases, com 3, 3, 4, 4 e 6 vermelhas; na última, uma bolinha chega aproximadamente a cada 0,17 segundo e cai mais rápido. Elas se distribuem por nove faixas da arena, nos mesmos momentos e posições relativas para todos. Quem pegar todas as azuis e amarelas, sem pegar nenhuma vermelha, faz **900 pontos**. A pontuação final depende das quantidades coletadas de cada cor, independentemente da ordem em que foram pegas.

O ranking mostra apenas resultados desta versão da pontuação. Resultados antigos continuam no banco até a limpeza administrativa, mas deixam de aparecer no placar. As regras acima aceitam o campo adicional `scoringVersion` gravado pelo jogo.
