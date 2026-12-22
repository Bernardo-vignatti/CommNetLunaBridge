<div align="center">

# CommNet Luna Bridge

**Mantém o CommNet Constellation sincronizado em sessões Luna Multiplayer do Kerbal Space Program.**<br>
Plugin de cliente, plugin de servidor com autoridade e ferramenta de migração offline.

[![Núcleo e migrador](https://github.com/Bernardo-vignatti/CommNetLunaBridge/actions/workflows/ci.yml/badge.svg)](https://github.com/Bernardo-vignatti/CommNetLunaBridge/actions/workflows/ci.yml)
[![Licença GPL-3.0](https://img.shields.io/badge/licen%C3%A7a-GPL--3.0-7c5cff)](LICENSE)
![KSP](https://img.shields.io/badge/KSP-1.12.5-f08030)
![Luna Multiplayer](https://img.shields.io/badge/Luna%20Multiplayer-0.29.2-2f6db5)
![Estado](https://img.shields.io/badge/estado-experimental-c0392b)

[Read in English](README.md) · [Download](https://github.com/Bernardo-vignatti/CommNetLunaBridge/releases) · [Manual](docs/MANUAL.md) · [Changelog](CHANGELOG.md)

</div>

> [!WARNING]
> **Experimental.** As DLLs compilam e os testes automáticos passam, inclusive a serialização no Mono do KSP. Ainda **não** houve validação com dois clientes KSP reais. Faça backup do universo do servidor e dos mods antes de testar.

## Por que existe

O CommNet Constellation divide a rede de comunicação por frequências. Numa sessão Luna Multiplayer, as redes, estações e antenas editadas por um jogador não são aplicadas ao jogo em andamento dos outros. O bridge torna o servidor a fonte única da verdade e aplica cada mudança aceita em todos os clientes.

## Recursos

| | |
|---|---|
| 📡 **Redes** | Criar, renomear, trocar cor e frequência e excluir, com identidade estável para cada rede. |
| 🛰️ **Antenas** | Frequência, nome e uso, em naves carregadas ou não, respeitando os locks do Luna. |
| 🗼 **Estações** | Edição das existentes, com upgrades em carreira que conferem custo e saldo. |
| 🧾 **Autoridade do servidor** | Cada operação tem revisão, é validada e salva de forma atômica, com backup. |
| 🔁 **Recuperação** | Snapshot completo ao entrar, repetição sem duplicar e reversão de edições rejeitadas. |
| 📦 **Migração** | Ferramenta offline lê um universo existente e nunca altera o original. |

## Como funciona

```mermaid
flowchart LR
  A[Jogador edita<br>rede ou antena] --> B[Plugin do cliente<br>hooks Harmony]
  B -- "canal confiável do Luna" --> C[Plugin do servidor<br>validação + revisão]
  C --> D[(state.json<br>+ backup)]
  C -- broadcast --> E[Todos os clientes<br>aplicam na thread principal]
```

Não há servidor TCP ou HTTP adicional: as mensagens passam pelo canal de mods do Luna. Preferências visuais, como estações ocultas, ficam só com cada jogador.

## Instalação

Requer **KSP 1.12.5.3190, CommNet Constellation 1.5.7, Luna Multiplayer 0.29.2 e Harmony 2.2.1**.

1. Baixe o pacote em [Releases](https://github.com/Bernardo-vignatti/CommNetLunaBridge/releases) e encerre o servidor e os clientes.
2. Em **cada cliente**, copie `Client/GameData/CommNetLunaBridge` para `GameData`.
3. No **servidor**, copie `Server/Plugins/CommNetLunaBridge.Server.dll` para `Plugins`.
4. Rode o migrador numa **cópia** do universo e revise o resultado.

O [manual](docs/MANUAL.md) traz o comando de migração, permissões, custos, diagnóstico e desinstalação. Cliente e servidor precisam da mesma versão do bridge.

## Desenvolvimento

Requer o SDK do .NET 6. Os testes do núcleo não precisam do jogo:

```powershell
dotnet run --project tests/Tests.csproj -c Release
dotnet build src/Migrate/Migrate.csproj -c Release
```

A compilação completa usa as suas instalações do KSP e do Luna, porque os assemblies deles não são redistribuídos:

```powershell
& .\build.ps1 -KspRoot 'D:\KSP-teste' -LmpServerRoot 'D:\LMP-teste'
```

<details>
<summary><b>Estrutura do projeto</b></summary>

```
src/Client/     plugin do KSP (net472)
src/Server/     plugin do servidor Luna
src/Shared/     protocolo, autoridade, topologia e persistência
src/Migrate/    migrador offline (net6.0)
tests/          núcleo, plugin, ABI, JSON e Mono do KSP
docs/           manual, cobertura, roteiro de teste e relatório técnico
```
</details>

## Validação

Resultados da 0.1.3, segundo o [relatório técnico](docs/RELATORIO.md):

| Verificação | Resultado |
|---|---|
| Núcleo e migração | 62 testes passaram |
| Plugin do servidor, com DLLs reais do Luna e clientes sintéticos | 24 passaram |
| Vínculos ABI com os mods instalados | 49 conferidos |
| Serialização JSON | 18 passaram |
| Serialização no Mono do KSP | 16 passaram |
| Dois clientes KSP reais | **Ainda não testado** |

## Limitações conhecidas

- Multiplayer real, atualização do mapa, docking e reconexão ainda precisam de validação no jogo.
- As estações podem ser editadas, mas não criadas ou excluídas.
- Cada cliente pode ter uma operação pendente por vez.
- Todos os jogadores precisam dos mesmos mods e das mesmas estações.

## Créditos e licença

Código sob [GPL-3.0](LICENSE). Veja [dependências e licenças](docs/DEPENDENCIAS.md) e [como contribuir](CONTRIBUTING.md). Projeto independente, sem afiliação ou endosso dos autores de KSP, CommNet Constellation ou Luna Multiplayer.
