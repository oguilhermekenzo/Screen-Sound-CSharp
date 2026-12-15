# Screen Sound 🎵

Aplicação de console em **C#** criada como projeto de estudo. O Screen Sound permite registrar bandas, avaliá-las com notas e consultar a média de cada uma, tudo por um menu interativo no terminal.

## Funcionalidades

| Opção | Ação |
|-------|------|
| `1` | Registrar uma nova banda |
| `2` | Listar todas as bandas registradas |
| `3` | Avaliar uma banda (nota de 0 a 10) |
| `4` | Exibir a média de notas de uma banda |
| `-1` | Sair |

A aplicação já inicia com duas bandas de exemplo: **Linkin Park** (com notas 8, 9 e 7) e **The Beatles** (sem avaliações).

## Tecnologias

- C# com top-level statements
- .NET 10 (`net10.0`)
- Nullable reference types e implicit usings habilitados

## Conceitos praticados

- `Dictionary<string, List<int>>` para associar cada banda às suas notas
- Funções locais e organização do fluxo do programa
- `switch` para o menu de opções
- Entrada e saída no console (`Console.ReadLine`, `Console.ReadKey`, `Console.Clear`)
- Interpolação de strings e formatação numérica (`{media:F2}`)
- LINQ (`Average()`)
- Constantes (`const`)

## Como executar

Pré-requisito: [.NET SDK 10](https://dotnet.microsoft.com/download) instalado.

```bash
git clone https://github.com/oguilhermekenzo/Screen-Sound-CSharp.git
cd Screen-Sound-CSharp/PrimeiroProjeto
dotnet run
```

## Estrutura

```
PrimeiroProjeto/
├── PrimeiroProjeto.slnx
└── PrimeiroProjeto/
    ├── PrimeiroProjeto.csproj
    └── Program.cs
```

## Possíveis melhorias

- Validar entradas inválidas (`int.Parse` falha com texto não numérico)
- Tratar nomes de banda repetidos ao registrar
- Restringir as notas ao intervalo de 0 a 10
- Substituir as chamadas recursivas ao menu por um laço `while`
- Persistir os dados em arquivo ou banco de dados

## Autor

Feito por [guilherme kenzo](https://github.com/oguilhermekenzo) como parte dos estudos de C#.
