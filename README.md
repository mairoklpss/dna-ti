# Polinização Relâmpago — placar ao vivo

O jogo é uma página estática (`index.html`). Vercel e GitHub Pages podem publicar esse arquivo sem servidor próprio. Todos os aparelhos compartilham o placar pelo **Firebase Realtime Database**.

## Configuração no Firebase

1. No console do projeto `dna-tia`, abra **Build → Realtime Database → Dados** e copie a URL exibida na raiz do banco. Ela começa com `https://` e termina em `firebasedatabase.app` ou `firebaseio.com`.
2. A URL `https://dna-tia-default-rtdb.firebaseio.com/` já está configurada em `index.html`. O banco e as credenciais do aplicativo pertencem ao projeto `dna-tia`.
3. Abra **Build → Authentication → Sign-in method** e ative **Anônimo**. O jogo entra automaticamente, sem pedir conta aos jogadores.
4. Em **Realtime Database → Regras**, publique as regras abaixo. Elas deixam cada aparelho alterar apenas seu próprio resultado. A regra de teste inicial do Firebase pode expirar, por isso não dependa dela no evento.

```json
{
  "rules": {
    "polinizacao_scores": {
      ".read": "auth != null",
      "$uid": {
        ".write": "auth != null && auth.uid === $uid && newData.exists()",
        ".validate": "newData.hasChildren(['name', 'dept', 'score', 'flowers', 'nodes', 'updatedAt']) && newData.child('name').isString() && newData.child('name').val().length > 0 && newData.child('name').val().length <= 24 && newData.child('dept').isString() && newData.child('score').isNumber() && newData.child('score').val() >= 0 && newData.child('flowers').isNumber() && newData.child('nodes').isNumber() && newData.child('updatedAt').isNumber()"
      }
    }
  }
}
```

Para iniciar uma nova rodada, apague **somente** o nó `polinizacao_scores` na aba **Dados** do Firebase antes de liberar o QR Code. O botão de limpeza no site foi retirado porque qualquer pessoa com o link poderia abri-lo no modo telão e zerar os resultados. A simulação no telão grava apenas o resultado do próprio navegador, para ensaios; limpe esse nó antes do evento.

## Publicar e testar

- **GitHub Pages:** envie o `index.html` atualizado ao repositório e, em **Settings → Pages**, escolha **Deploy from a branch**, branch principal, pasta `/ (root)`. Aguarde a URL HTTPS da página.
- **Vercel:** importe o mesmo repositório como site estático, sem comando de build; use a raiz do projeto como diretório de saída.
- Abra a URL publicada no computador com `?telao=1` (ex.: `https://seu-site.vercel.app/?telao=1`). O QR Code aponta para a mesma página sem esse parâmetro. Evite abrir o arquivo local `file://` no telão, pois o QR apontaria para um endereço inacessível no celular.
- Abra o QR Code em **outro aparelho**, jogue até o fim dos 25 segundos e confira o novo resultado no telão. Teste também com dados móveis, fora da rede do computador.
- O indicador no topo deve dizer **Ao vivo · Nuvem**. Se aparecer erro, abra o console do navegador: `auth/operation-not-allowed` indica login anônimo desativado; `permission_denied` indica regras incompatíveis ou expiradas; erro de URL indica `databaseURL` ausente ou incorreta.

O placar é atualizado após cada partida, não durante os 25 segundos. Uma conta anônima é criada por navegador; limpar os dados do navegador cria outra entrada. Como a pontuação é calculada no celular, essas regras impedem alterações em outros registros, mas **não** impedem que alguém falsifique a própria pontuação pelo console do navegador. Para uma competição com premiação, a validação deve ser feita em um servidor confiável.
