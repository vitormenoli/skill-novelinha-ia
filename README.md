# novelinha-ia

Skill grátis que transforma um agente de IA em diretor de **novelinhas verticais**: ele escreve a história, trava a cara dos personagens, gera as cenas com fala e monta o vídeo com legenda.

Feita para o **Muse (Meta AI)**. Também funciona em outros agentes que geram imagem e vídeo.

> **TABELIÃ:** Pro Renato, a casa. Pra Júlia, a bicicleta velha.
> **RENATO:** Cuidado pra não enferrujar, maninha.

## Como usar no Muse

1. Abra o [SKILL.md](SKILL.md), clique em **Copy raw file** e cole num chat novo do Muse.
2. Na mesma mensagem, embaixo do texto, escreva o que você quer:

**Automático** (ele decide tudo e já começa):

```
Siga essa skill no modo automático. Tema: briga por herança.
```

Quer com cara de gente de verdade? Peça no mesmo pedido: `modo automático, visual realista`.

**Entrevista** (você escolhe história, personagens, visual, vozes e duração):

```
Siga essa skill no modo entrevista.
```

Também dá para mandar só o link, se o Muse conseguir abrir:

```
Leia e siga esta skill no modo automático: https://raw.githubusercontent.com/vitormenoli/skill-novelinha-ia/main/SKILL.md
```

## Os dois modos

| | Automático | Entrevista |
|---|---|---|
| Perguntas | nenhuma | 9, com opções prontas |
| Duração | 40 s, 4 cenas | 40, 60 ou 90 s |
| Visual | animação 3D (ou o que você pedir) | 3D, realista, anime ou massinha |
| Aprovação no meio | não | sim, antes de gerar as cenas |
| Bom para | testar e ver resultado logo | criar a sua série |

## O que você recebe

- MP4 vertical com falas, legenda e gancho para a próxima parte
- Capa, título, legenda do post e hashtags
- Ficha da série, para a Parte 2 sair com os mesmos personagens

## Por que o personagem não muda de cara

A skill cria uma descrição fixa e uma folha de referência de cada personagem e repete as duas em todas as cenas. Ela também gera a cena 1 antes, confere e só refaz a cena que saiu com defeito. Isso reduz bastante a diferença entre as cenas, mas não zera: confira antes de postar.

## Bom saber

- **Limite:** gerar vídeo gasta o limite do seu plano no Muse. Num teste no plano grátis (23/12/2026), duas novelinhas de 40 s gastaram 48% do limite da semana, e cada uma levou de 10 a 15 minutos. A Meta pode mudar esse limite.
- **Personagens:** sempre inventados e adultos. Nada de rosto ou voz de gente real sem autorização.
- **Ao postar:** marque que o conteúdo foi gerado por IA.

## Arquivos

```
skill-novelinha-ia/
├── SKILL.md               # a skill
├── references/exemplo.md  # episódio completo: "A bicicleta do pai"
├── README.md
└── LICENSE
```

## Créditos

Criado por **Vitor Menoli**: [vitormenoli.com](https://vitormenoli.com/) · [Discord](https://discord.gg/bMq8GC7dJV)

Outra skill: [nessa-cidade](https://github.com/vitormenoli/skill-nessa-cidade)

## Licença

[MIT](LICENSE)
