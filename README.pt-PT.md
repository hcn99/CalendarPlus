<p align="center">
  <img src="docs/assets/calendarplus-icon.png" width="96" height="96" alt="Ícone do CalendarPlus">
</p>

<h1 align="center">CalendarPlus</h1>

<p align="center">
  Um calendário nativo para Windows, offline-first, escrito em Rust, com um
  complemento Fabric para Minecraft 1.21.11.
</p>

[English](README.md) · [Português (BR)](README.pt-BR.md) · [Português (PT)](README.pt-PT.md) · [Español (ES)](README.es-ES.md) · [Español (AR)](README.es-AR.md) · [简体中文](README.zh-CN.md)

O CalendarPlus guarda eventos pessoais, tarefas e lembretes numa base de dados
SQLite local. Funciona sem conta e sem ligação à internet. O mod de Minecraft
mostra os próximos eventos dentro do jogo através de uma ligação local.

Não existe Electron, JavaScript, TypeScript, web view, telemetria nem serviço
alojado do CalendarPlus.

## Funcionalidades

### Calendário para desktop

- Oito vistas: mês, dia, semana, agenda, próximos, ano, tarefas e estatísticas.
- Eventos e tarefas com dia inteiro, fusos horários, notas, locais, anexos
  locais, cores, categorias e prioridades.
- Eventos recorrentes (diários, semanais, mensais, anuais) com intervalos,
  seleção de dias da semana e fim por contagem ou por data.
- Vários lembretes por item, incluindo intervalos personalizados em minutos.
- Pesquisa, filtros por calendário, categoria, estado e prioridade, e
  reagendamento por arrastar e largar.
- Notificações nativas do Windows e centro de notificações na aplicação.
- Temas claro, escuro e do sistema; seis cores de destaque; três densidades.
- Seis idiomas de interface com mudança imediata, datas, horas, início da
  semana e números adaptados ao idioma.
- Cópia de segurança e restauro em JSON, importação e exportação ICS,
  histórico de alterações e informações da base de dados.
- Arranque opcional com o Windows e modo offline.
- Todos os dados ficam em `%APPDATA%\CalendarPlus`.

### Integração com Minecraft (opcional)

- Mod Fabric do lado do cliente para Minecraft 1.21.11, Java 21.
- HUD com os próximos eventos: posição, quantidade, escala, dia inteiro e
  local.
- Cartões de lembrete no jogo enviados pelos lembretes do desktop.
- Ecrã de visão geral do calendário com paginação.
- Código de emparelhamento de utilização única (`CAL-XXXX-XXXX`, validade de dez
  minutos).
- API HTTP/WebSocket apenas local em `127.0.0.1:48765`; os tokens dos
  dispositivos são guardados com hash no desktop.
- Ecrã de definições próprio, com integração no Mod Menu quando instalado.

Consulte [Integração com Minecraft](docs/minecraft.md) e a
[referência do protocolo](docs/protocol.md).

## Componentes

| Componente | Tecnologia | Artefacto |
| --- | --- | --- |
| Aplicação desktop | Rust, `eframe`/`egui`, SQLite | `calendarplus.exe` |
| Instalador | Rust, `eframe`/`egui` | `CalendarPlus-Setup.exe` |
| Mod de Minecraft | Java 21, Fabric | `calendarplus-1.0.0.jar` |

## Requisitos

**Desktop:** Windows 10 ou 11, x86-64. O instalador não exige privilégios de
administrador.

**Compilação:** Rust 1.85+ e Git. O mod exige Java 21; o wrapper do Gradle está
incluído.

**Mod em execução:** Minecraft 1.21.11, Fabric Loader 0.20.1+, Fabric API,
Java 21 e, opcionalmente, Mod Menu 17.0.1+. Consulte
[Integração com Minecraft](docs/minecraft.md) para as versões exatas.


## Instalação

Quando o mantenedor publicar uma versão no GitHub, esta incluirá o instalador, o
executável portátil, o jar do mod e `SHA256SUMS.txt` em
<https://github.com/hcn99/CalendarPlus/releases>. Este código-fonte não afirma
que uma versão já exista.

1. Execute `CalendarPlus-Setup.exe`.
2. Escolha o atalho opcional no ambiente de trabalho e selecione
   **Install CalendarPlus**.
3. Abra o CalendarPlus no menu Iniciar.
4. Adicione eventos locais.

O instalador coloca a aplicação em `%LOCALAPPDATA%\CalendarPlus` e cria um
atalho no menu Iniciar, uma entrada de desinstalação por utilizador e,
opcionalmente, um atalho no ambiente de trabalho. Os dados do calendário ficam
separados em `%APPDATA%\CalendarPlus` e sobrevivem a atualizações e
desinstalações, a menos que sejam eliminados explicitamente.

Para utilização portátil, execute `calendarplus.exe` diretamente. Consulte
[Instalação](docs/installation.md) para opções silenciosas, desinstalação,
avisos do SmartScreen e resolução de problemas.

## Compilar a partir do código-fonte

```powershell
# Desktop
cd desktop
cargo build --release
New-Item -ItemType Directory -Force ..\dist | Out-Null
Copy-Item target\release\calendarplus.exe ..\dist\calendarplus.exe -Force

# Instalador (incorpora dist\calendarplus.exe)
cd ..\installer
cargo build --release
Copy-Item target\release\calendarplus-installer.exe ..\dist\CalendarPlus-Setup.exe -Force

# Mod de Minecraft
cd ..\minecraft-mod
.\gradlew.bat build --no-daemon --console=plain
Copy-Item build\libs\calendarplus-1.0.0.jar ..\dist\ -Force
```

Execute as verificações:

```powershell
cd desktop
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings
cargo test
```

Consulte [Desenvolvimento](docs/development.md) para o fluxo completo e
[Publicação](docs/releasing.md) para empacotamento, somas de verificação, tags e
comandos de publicação no GitHub.

## Primeiros passos

1. Crie um calendário ou utilize os calendários locais já incluídos.
2. Adicione um evento ou tarefa com o botão **Novo evento**.
3. Defina um lembrete e deixe a aplicação aberta para receber uma notificação do
   Windows.
4. Abra **Definições → Aparência** para alterar tema, cor de destaque,
   densidade, idioma, início da semana e formato de hora.
5. Abra **Definições → Minecraft** para emparelhar o mod.

## Idiomas

A interface do desktop está disponível em:

| Localidade | Idioma |
| --- | --- |
| `en-US` | Inglês (Estados Unidos), predefinição |
| `en-GB` | Inglês (Reino Unido) |
| `en-AU` | Inglês (Austrália) |
| `pt-BR` | Português (Brasil) |
| `pt-PT` | Português (Portugal) |
| `zh-CN` | Chinês simplificado |

A mudança de idioma é imediata, sem reiniciar. Todos os catálogos têm as mesmas
chaves de mensagem; chaves em falta ou identificadores em bruto reprovam os
testes.

A documentação existe em inglês, português (Brasil e Portugal), espanhol
(Espanha e Argentina) e chinês simplificado. O espanhol é um idioma de
documentação; a interface do desktop ainda não inclui um catálogo em espanhol.

## Dados e privacidade

| Caminho | Conteúdo |
| --- | --- |
| `%APPDATA%\CalendarPlus\calendarplus.db` | Calendários, eventos, tarefas, definições, hashes de dispositivos emparelhados e metadados de sincronização |
| `%APPDATA%\CalendarPlus\logs\calendarplus.log` | Registo de diagnóstico rotativo |
| `%USERPROFILE%\Documents\CalendarPlus` | Pasta predefinida para cópias de segurança e exportações ICS |
| `%LOCALAPPDATA%\CalendarPlus` | Aplicação instalada e desinstalador |

- Não existe telemetria, análise, envio de falhas nem conta na nuvem.
- O servidor de Minecraft escuta apenas no loopback.
- As cópias de segurança e os ficheiros ICS exportados contêm dados privados do
  calendário; guarde-os e partilhe-os com cuidado.
- A aplicação lê os caminhos de anexos locais que adicionar; não os envia para
  lado nenhum.

## Estrutura do repositório

```text
desktop/          Aplicação desktop em Rust, catálogos Fluent, testes
installer/        Instalador e desinstalador por utilizador em Rust
minecraft-mod/    Mod Fabric para Minecraft 1.21.11
docs/             Instalação, arquitetura, protocolo, desenvolvimento, publicação
docs/assets/      Ícone do projeto
dist/             Artefactos de versão compilados localmente (ignorados pelo Git)
```

## Documentação

- [Instalação](docs/installation.md)
- [Arquitetura](docs/architecture.md)
- [Integração com Minecraft](docs/minecraft.md)
- [Protocolo de sincronização local](docs/protocol.md)
- [Desenvolvimento](docs/development.md)
- [Publicação](docs/releasing.md)

## Contribuição

Relatos de erros, traduções e pull requests são bem-vindos. Leia
[CONTRIBUTING.md](CONTRIBUTING.md) antes de começar. Não inclua credenciais
OAuth, tokens, bases de dados nem exportações pessoais de calendário em issues
ou commits.

## Licença

MIT. Consulte [LICENSE](LICENSE). Minecraft é uma marca registada da Mojang
Studios. O CalendarPlus não é afiliado à Mojang, Microsoft ou Google.
