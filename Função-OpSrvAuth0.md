```vb
Public
Function
OpSrvAuth0(ByVal usersHash As String,
           ByVal landId As String,
           ByVal OpRemoteAddr As String) As CookieContainer
```
***
* ##### Essa função retorna um container de cookies válidos para uma sessão de usuário logado.
***
Os parâmetros equivalem, respectivamente:
* **usersHash** - Hash do usuário logado. **ATENÇÃO:** O hash de usuário pode ser obtido através do jogo, após ter feito login, basta copiar o valor do cookie "thisUsersHash";
* **landId** - Id das terras do jogador. **ATENÇÃO:** O id das terras pode ser obtido através do jogo, após ter feito login, basta copiar o valor do cookie "thisUsersLandId";
* **OpRemoteAddr** - O endereço do servidor que será utilizado para obter a sessão de jogador.

> Observe que, para servidores brasileiros, o endereço do servidor deverá ser: "https://br-do.gamigo.com". Não é permitido endereço com barra invertida no final, atente-se a isso.