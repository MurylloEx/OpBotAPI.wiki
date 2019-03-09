```vb
Public
Function
OpClntData(ByRef s_cookies As CookieContainer,
           ByVal OpWorld As String,
           ByVal OpRemoteAddr As String) As OpClntInternalData
```
***
* ##### Retorna os dados internos do usuário cliente. Consulte a estrutura **_[OpClntInternalData](https://github.com/MurylloEx/OpBotAPI/wiki/Estrutura-OpClntInternalData)_** para mais informações.
***
Parâmetros:
* **s_cookies** - Sessão de usuário cliente aberta. Pode ser obtido a partir de **_[OpSrvAuth0](https://github.com/MurylloEx/OpBotAPI/wiki/Fun%C3%A7%C3%A3o-OpSrvAuth0)_**;
* **OpWorld** - Id da frente ou mundo (Exemplo: Átila -> world16);
* **OpRemoteAddr** - Endereço remoto do servidor (**Deve ser igual ao endereço remoto fornecido na função** **_[OpSrvAuth0](https://github.com/MurylloEx/OpBotAPI/wiki/Fun%C3%A7%C3%A3o-OpSrvAuth0)_**);
***
**_Valor de retorno:_** Uma estrutura **_[OpClntInternalData](https://github.com/MurylloEx/OpBotAPI/wiki/Estrutura-OpClntInternalData)_** contendo todos os dados do usuário.