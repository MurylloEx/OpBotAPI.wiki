```vb
Public
Function
OpSrvRetrieveUserDetails(ByRef s_cookies As CookieContainer,
                         ByVal OpRetrieveUserDetailsCallback As OpRetrieveUserDetails,
                         ByVal playerProfileAddr As String) As Boolean
```
***
* ##### Função responsável por obter detalhes sobre os usuários do servidor. Consultar **_[OpRetrieveUserDetails](fd)_**.
***
Segue lista dos parâmetros exigidos:
* **s_cookies** - Uma sessão de usuário aberta. Consulte **_[OpSrvAuth0](shh)_** para obter essa sessão;
* **OpRetrieveUserDetailsCallback** - Um ponteiro para a função de callback que receberá as informações detalhadas do usuário. A declaração da função callback deve ser idêntica à **_[OpRetrieveUserDetails](dfhdfj)_**;
* **playerProfileAddr** - O endereço do perfil do usuário que será detalhado.

> **Valor de retorno:** caso a função obtenha sucesso, seu valor de retorno será **true**, do contrário, **false**.