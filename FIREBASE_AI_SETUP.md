# Configuração do Gemini com Firebase AI Logic

O app usa Firebase AI Logic com o modelo `gemini-2.5-flash`. Para habilitar respostas ao vivo:

1. Crie ou selecione um projeto no Firebase Console e adicione um app Android com o ID `com.aistudio.iudisensix.kqzmpw`.
2. Ative Firebase AI Logic e a API Gemini Developer no projeto.
3. Baixe o `google-services.json` desse app e coloque-o em `app/google-services.json`. Ele é configuração do cliente Android; não coloque chaves privadas de servidor nele.
4. Sincronize o Gradle e execute o app com acesso à internet.

As mensagens enviadas ao chat são processadas pelo serviço Gemini do Google. Sem configuração Firebase, o chat informa como habilitar o serviço; as sugestões de sensibilidade e HUD continuam usando exemplos locais. A opção “Gráfico de massinha” é apenas uma prévia do IUDI SENSIX e um guia para as configurações gráficas oficiais: ela não modifica o Free Fire.
