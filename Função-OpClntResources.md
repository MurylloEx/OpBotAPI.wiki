```vb
Public
Function
OpClntResources(ByRef s_cookies As CookieContainer,
                ByVal OpWorld As String,
                ByVal OpRemoteAddr As String) As OpClntUserResources
```
***
* ##### Essa função retorna uma estrutura contendo os recursos do usuário cliente através da estrutura **_[OpClntUserResources](jf)_**.
***
Os parâmetros exigidos são, respectivamente:
* **s_cookies** - Uma sessão aberta no jogo. Pode ser obtida por **_[OpSrvAuth0](dhdfh)_**;
* **OpWorld** - O Id do mundo ou frente. Exemplo: Átila -> world16 ;
* **OpRemoteAddr** - O endereço do servidor. **ATENÇÃO:** esse valor deve ser o mesmo fornecido para **_[OpSrvAuth0](fddfj)_**.