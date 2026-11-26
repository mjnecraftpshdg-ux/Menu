# Ykaro Menu

Mod **client-side** para Minecraft Java **1.21.11**, Fabric, pensado para ser usado também pelo Zalith Launcher.

## Requisitos
- Minecraft Java 1.21.11
- Fabric Loader 0.18.1 ou superior compatível com 1.21.11
- Fabric API 0.141.1+1.21.11
- Java 21

## Recursos incluídos
- Painel com tecla `Right Shift`.
- Jogador: lista do registro de efeitos, configuração de nível (1–255), duração infinita ou minutos personalizados e limpar efeitos.
- Utilidades: saturação contínua (sem fome), visão noturna, conjunto de resistência, slow falling, modo criativo e Tree Capitator experimental.
- Mundo: waypoints salvos em `config/ykaromenu-waypoints.txt`, renomear, atualizar, excluir e teletransportar; busca de biomas nos chunks já carregados; teleporte por X/Y/Z.
- Janela de configuração de efeito arrastável.

## Compilar
É necessário Gradle 9.2+ e JDK 21. Na pasta do projeto:

```bash
gradle build
```

O arquivo final será gerado em `build/libs/` (use o JAR sem `-dev`). O workflow do GitHub Actions também compila automaticamente em cada push/tag.

## Instalar no Zalith
1. Instale Fabric para Minecraft 1.21.11 e a Fabric API da mesma versão.
2. Copie `ykaromenu-1.0.0.jar` para a pasta `mods` do perfil 1.21.11 Fabric.
3. Abra o jogo e pressione `Right Shift`.

## Limitações importantes
Este é um mod de cliente. As ações implementadas por comandos (efeitos, gamemode e teleporte) precisam ser permitidas pelo mundo/servidor. Em mundo solo, habilite cheats/ comandos. Em servidores, o servidor controla as permissões e pode recusar as solicitações.

A busca de biomas só examina os chunks atualmente carregados em um raio de 192 blocos; não faz exploração automática nem carrega chunks distantes. A verificação de destino exige espaço livre para o jogador e bloco de apoio, mas não substitui uma análise completa de perigos (lava, mobs, estruturas ou fluidos). O Tree Capitator é experimental, limitado a até 64 blocos conectados e depende da permissão de quebrar blocos.

Faça backup dos mundos antes de testar mods. O projeto fornece código-fonte; não declarei o JAR como testado, pois a compilação depende de baixar Gradle e as dependências do Fabric.
