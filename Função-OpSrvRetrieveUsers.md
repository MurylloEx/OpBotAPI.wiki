```vb
Public
Function
OpSrvRetrieveUsers(ByRef s_cookies As CookieContainer,
                   ByVal OpRetrieveUsersCallback As OpRetrieveUsers,
                   ByVal startIndex As UShort,
                   ByVal endIndex As UShort,
                   ByVal OpWorld As String,
                   ByVal OpRemoteAddr As String) As Boolean
```
***
* ##### Função responsável por enumerar ou listar todos os jogadores a partir do ranking **startIndex** até **endIndex**.
***
Os seguintes parâmetros são requeridos:
* **s_cookies** - Sessão de usuário aberta. Consulte **_[OpSrvAuth0](shhs)_** para mais informações;
* **OpRetrieveUsersCallback** - Um ponteiro para uma função de enumeração de usuários. Consulte **_[OpRetrieveUsers](jgfj)_** para obter a declaração da função;
* **startIndex** - Índice de início de enumeração (posição do primeiro usuário na matriz de usuários do ranking);
* **endIndex** - Índice de término de enumeração (posição do último usuário na matriz de usuários do ranking);
* **OpWorld** - O Id do mundo ou frente a ser analisado o ranking;
* **OpRemoteAddr** - O endereço do servidor. **ATENÇÃO:** o endereço fornecido aqui deve ser exatamente o mesmo endereço fornecido para a função **_[OpSrvAuth0](jgfj)_**.
> **Observação:** Não confunda posição de usuário na matriz de usuários do ranking com o ranking do jogador. Por exemplo, se um determinado jogador possui **Ranking 12**, sua posição na matriz de usuários será **11**, tal que para N = número do ranking, a posição **P = N - 1**.