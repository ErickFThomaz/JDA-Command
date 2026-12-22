# JDA-Command

**Biblioteca de comandos por prefixo para bots do Discord.** Comecei este projeto para separar a lógica de cada comando do código que recebe mensagens, identifica permissões e controla o intervalo entre execuções.

Java 8 · JDA 4.3 · Reflections · Gradle 6.1

> Projeto arquivado de 2021. O código usa a API de mensagens da JDA 4. Os exemplos se referem a essa geração da biblioteca.

## Da mensagem ao comando

1. O `CommandBuilder` recebe uma instância de `JDA` ou `ShardManager`, o prefixo e o pacote de comandos.
2. O `CommandManager` procura métodos com `@RegisterCommand` no pacote configurado. Cada método deve ser público, estático, sem parâmetros e retornar `ICommand`.
3. O listener identifica o comando ou um de seus apelidos. A ação recebe um `CommandEvent` com o autor, a mensagem e os argumentos.

## Configuração no bot

Com uma instância de JDA já inicializada, inclua a configuração em um método que trate a exceção de `build()`. Informe o ID do responsável pelo bot e troque o pacote pelo que contém os comandos do seu bot.

```java
new CommandBuilder(jda)
    .setOwners("ID_DO_RESPONSAVEL")
    .setPrefix("!")
    .setAlternativePrefix("?")
    .setPackegeCommands("br.com.exemplo.bot.comandos")
    .build();
```

A grafia `setPackegeCommands` corresponde ao nome do método no código original. A biblioteca precisa receber um pacote para descobrir os comandos.

## Onde explorar o código

| Arquivo | O que procurar |
| --- | --- |
| [CommandBuilder](src/main/java/com/github/nigthcrawlerx1/jdacommands/CommandBuilder.java) | Prefixos, responsáveis pelo bot e registro do listener |
| [ICommand](src/main/java/com/github/nigthcrawlerx1/jdacommands/command/ICommand.java) | Nome, aliases, descrição, ação, permissões e cooldown |
| [CommandManager](src/main/java/com/github/nigthcrawlerx1/jdacommands/command/manager/CommandManager.java) | Descoberta por anotação e reflexão |
| [CommandEvent](src/main/java/com/github/nigthcrawlerx1/jdacommands/command/CommandEvent.java) | Acesso aos dados da mensagem e aos argumentos |

## Compilação

Use um JDK compatível com o Gradle 6.1, como o JDK 8. Na raiz, execute `./gradlew build` ou `.\gradlew.bat build` no Windows. O build depende de artefatos históricos da JDA. As versões estão em [build.gradle](build.gradle).

[Licença](LICENSE.md) · [Erick Thomaz](https://github.com/ErickFThomaz)
