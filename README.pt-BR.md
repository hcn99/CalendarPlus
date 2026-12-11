<p align="center">
  <img src="docs/assets/calendarplus-icon.png" width="96" height="96" alt="Ícone do CalendarPlus">
</p>

<h1 align="center">CalendarPlus</h1>

<p align="center">
  Um calendário nativo para Windows, offline-first, escrito em Rust, com um
  complemento Fabric para Minecraft 1.21.11.
</p>

[English](README.md) · [Português (BR)](README.pt-BR.md) · [Português (PT)](README.pt-PT.md) · [Español (ES)](README.es-ES.md) · [Español (AR)](README.es-AR.md) · [简体中文](README.zh-CN.md)

O CalendarPlus guarda eventos pessoais, tarefas e lembretes em um banco SQLite
local. Ele funciona sem conta e sem conexão com a internet. O mod de Minecraft
mostra os próximos eventos dentro do jogo por uma conexão local.

Não há Electron, JavaScript, TypeScript, web view, telemetria nem serviço
hospedado do CalendarPlus.

## Recursos

### Calendário para desktop

- Oito visualizações: mês, dia, semana, agenda, próximos, ano, tarefas e
  estatísticas.
- Eventos e tarefas com dia inteiro, fusos horários, notas, locais, anexos
  locais, cores, categorias e prioridades.
- Eventos recorrentes (diários, semanais, mensais, anuais) com intervalos,
  seleção de dias da semana e término por contagem ou por data.
- Vários lembretes por item, incluindo intervalos personalizados em minutos.
- Pesquisa, filtros por calendário, categoria, status e prioridade, além de
  reagendamento por arrastar e soltar.
- Notificações nativas do Windows e central de notificações no aplicativo.
- Temas claro, escuro e do sistema; seis cores de destaque; três densidades.
- Seis idiomas de interface com troca instantânea, datas, horas, início da
  semana e números adaptados ao idioma.
- Backup e restauração em JSON, importação e exportação ICS, histórico de
  alterações e informações do banco de dados.
- Inicialização opcional com o Windows e modo offline.
- Todos os dados ficam em `%APPDATA%\CalendarPlus`.

### Integração com Minecraft (opcional)

- Mod Fabric do lado do cliente para Minecraft 1.21.11, Java 21.
- HUD com os próximos eventos: posição, quantidade, escala, dia inteiro e
  local.
- Cartões de lembrete no jogo enviados pelos lembretes do desktop.
- Tela de visão geral do calendário com paginação.
- Código de pareamento de uso único (`CAL-XXXX-XXXX`, validade de dez minutos).
- API HTTP/WebSocket somente local em `127.0.0.1:48765`; os tokens dos
  dispositivos são guardados com hash no desktop.
- Tela de configurações própria, com integração ao Mod Menu quando instalado.

Consulte [Integração com Minecraft](docs/minecraft.md) e a
[referência do protocolo](docs/protocol.md).

## Componentes

| Componente | Tecnologia | Artefato |
| --- | --- | --- |
| Aplicativo desktop | Rust, `eframe`/`egui`, SQLite | `calendarplus.exe` |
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

Quando o mantenedor publicar uma versão no GitHub, ela conterá o instalador, o
executável portátil, o jar do mod e `SHA256SUMS.txt` em
<https://github.com/hcn99/CalendarPlus/releases>. Este código-fonte não afirma
que uma versão já exista.

1. Execute `CalendarPlus-Setup.exe`.
2. Escolha o atalho opcional na área de trabalho e selecione
   **Install CalendarPlus**.
3. Abra o CalendarPlus pelo menu Iniciar.
4. Adicione eventos locais.

O instalador coloca o aplicativo em `%LOCALAPPDATA%\CalendarPlus` e cria um
atalho no menu Iniciar, uma entrada de desinstalação por usuário e,
opcionalmente, um atalho na área de trabalho. Os dados do calendário ficam
separados em `%APPDATA%\CalendarPlus` e sobrevivem a atualizações e
desinstalações, a menos que sejam excluídos explicitamente.

Para uso portátil, execute `calendarplus.exe` diretamente. Consulte
[Instalação](docs/installation.md) para opções silenciosas, desinstalação,
observações sobre o SmartScreen e solução de problemas.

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

1. Crie um calendário ou use os calendários locais já incluídos.
2. Adicione um evento ou tarefa com o botão **Novo evento**.
3. Defina um lembrete e deixe o aplicativo aberto para receber uma notificação
   do Windows.
4. Abra **Configurações → Aparência** para alterar tema, cor de destaque,
   densidade, idioma, início da semana e formato de hora.
5. Abra **Configurações → Minecraft** para parear o mod.

## Idiomas

A interface do desktop está disponível em:

| Localidade | Idioma |
| --- | --- |
| `en-US` | Inglês (Estados Unidos), padrão |
| `en-GB` | Inglês (Reino Unido) |
| `en-AU` | Inglês (Austrália) |
| `pt-BR` | Português (Brasil) |
| `pt-PT` | Português (Portugal) |
| `zh-CN` | Chinês simplificado |

A troca de idioma é imediata, sem reiniciar. Todos os catálogos têm as mesmas
chaves de mensagem; chaves ausentes ou identificadores crus reprovam os testes.

A documentação existe em inglês, português (Brasil e Portugal), espanhol
(Espanha e Argentina) e chinês simplificado. O espanhol é um idioma de
documentação; a interface do desktop ainda não inclui um catálogo em espanhol.

## Dados e privacidade

| Caminho | Conteúdo |
| --- | --- |
| `%APPDATA%\CalendarPlus\calendarplus.db` | Calendários, eventos, tarefas, configurações, hashes de dispositivos pareados e metadados de sincronização |
| `%APPDATA%\CalendarPlus\logs\calendarplus.log` | Log de diagnóstico rotativo |
| `%USERPROFILE%\Documents\CalendarPlus` | Pasta padrão para backups e exportações ICS |
| `%LOCALAPPDATA%\CalendarPlus` | Aplicativo instalado e desinstalador |

- Não há telemetria, análise, envio de falhas nem conta na nuvem.
- O servidor de Minecraft escuta somente no loopback.
- Backups e arquivos ICS exportados contêm dados privados do calendário;
  armazene e compartilhe com cuidado.
- O aplicativo lê os caminhos de anexos locais que você adicionar; ele não os
  envia para lugar nenhum.

## Estrutura do repositório

```text
desktop/          Aplicativo desktop em Rust, catálogos Fluent, testes
installer/        Instalador e desinstalador por usuário em Rust
minecraft-mod/    Mod Fabric para Minecraft 1.21.11
docs/             Instalação, arquitetura, protocolo, desenvolvimento, publicação
docs/assets/      Ícone do projeto
dist/             Artefatos de versão compilados localmente (ignorados pelo Git)
```

## Documentação

- [Instalação](docs/installation.md)
- [Arquitetura](docs/architecture.md)
- [Integração com Minecraft](docs/minecraft.md)
- [Protocolo de sincronização local](docs/protocol.md)
- [Desenvolvimento](docs/development.md)
- [Publicação](docs/releasing.md)

## Contribuição

Relatos de bugs, traduções e pull requests são bem-vindos. Leia
[CONTRIBUTING.md](CONTRIBUTING.md) antes de começar. Não inclua credenciais
OAuth, tokens, bancos de dados nem exportações pessoais de calendário em issues
ou commits.

## Licença

MIT. Consulte [LICENSE](LICENSE). Minecraft é uma marca registrada da Mojang
Studios. O CalendarPlus não é afiliado à Mojang, Microsoft ou Google.
