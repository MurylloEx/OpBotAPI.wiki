```vb
Public
Sub
OpSrvUpdateInfo(ByRef s_cookies As CookieContainer,
                ByVal OpWorld As String,
                ByVal OpRemoteAddr As String,
                ByVal startIndex As UShort,
                ByVal endIndex As UShort,
                ByVal OpProgressCallback As OpSrvUpdateProgress,
                ByVal binaryFile As String)
```
***
* ##### Atualiza as informações dos usuários do servidor salvas no arquivo especificado em **binaryFile**.
***
Seus parâmetros necessários são:
* **s_cookies** - Sessão de usuário aberta. Consulte **_[OpSrvAuth0](fdh)_** para mais informações;
* **OpWorld** - O Id da frente a ser recebida as informações. (Exemplo: Átila -> world16);
* **OpRemoteAddr** - O endereço remoto do servidor (**ATENÇÃO:** esse parâmetro é, por padrão, igual ao endereço fornecido para **_[OpSrvAuth0](fdh)_**);
* **startIndex** - Índice de início de enumeração (posição do primeiro usuário na matriz de usuários do ranking);
* **endIndex** - Índice de término de enumeração (posição do último usuário na matriz de usuários do ranking);
* **OpProgressCallback** - Ponteiro para função que receberá notificação do progresso percentual da atualização. Veja **_[OpSrvUpdateProgress](dfhdfh)_**;
* **binaryFile** - Caminho do arquivo de despejo das informações em formato binário.