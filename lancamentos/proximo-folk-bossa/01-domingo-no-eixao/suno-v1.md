# Domingo no Eixão — pacote Suno v1

> 06/12/2026 · `bawm-arranjador` sobre a letra **v0** (proposta do Claude, `rascunhos/v0-proposta-claude-2026-12-06.md`).
> ⚠️ É um **teste de métrica e de som**. Quando o Carlos fechar a letra dele (v1+), as tags migram para a letra nova e o pacote vira v2.
> Carlos Odas não tem bíblia de persona como o Caô. Este pacote é o primeiro rascunho dela: se funcionar, o Styles abaixo vira o bloco base do projeto.

## 1. Mapa da faixa

Homenagem dominante: **Kings of Convenience**. Dois violões que conversam, duas vozes quase sussurradas e nenhuma bateria. Os Smiths entram só pelo **baixo melódico**, a partir do verso 2.

| Seção | Quem toca | O que muda | Duração aprox. |
|---|---|---|---|
| Intro | nylon sozinho, batida de bossa leve → **tema do refrão assobiado** | o gancho vem antes da primeira palavra | 12–15 s |
| Verso 1 | uma voz · nylon + violão de aço dedilhado, entrelaçados | o Eixão, a cidade na rua. Sem baixo | ~35 s |
| Refrão | **segunda voz em terças** · baixo entra | a moldura clara | ~20 s |
| Verso 2 | uma voz · **baixo acústico melódico à frente**, cantando a segunda melodia · shaker | o pai, a mãe, a esquina. Sobe a densidade, não o volume | ~35 s |
| Refrão | duas vozes · assobio dobrando a melodia, bem baixo | | ~20 s |
| **Silêncio** | um compasso inteiro de pausa | o único buraco da faixa. Prepara a ponte | ~2 s |
| Ponte | **só nylon e uma voz**, quase falada | subtração: sai o aço, sai o baixo, sai o shaker | ~25 s |
| Refrão final | tudo volta · duas vozes | "eu volto pra casa assobiando" | ~20 s |
| Outro | **assobio sozinho** sobre o nylon, uma vez | **fim seco**, sem fade | ~12 s |

Duração projetada: **~3:10–3:30**.
Intenção de arranjo (não é instrução ao Suno): **Ré maior · ~112 BPM**. O Ré com cordas soltas é o mais aberto do violão, e a luz vem daí.

## 2. Styles

```
chamber bossa nova foundation with British acoustic folk, two hushed voices in close harmony, nylon-string guitar, fingerpicked steel-string guitar, melodic upright bass, dry intimate room recording with space and silence, sunny and wistful
```

7 descritores, nesta ordem de peso:
1. fundação de gênero: bossa de câmara **com** folk britânico como tempero (regra 3 da `suno-pro`)
2. as vozes: a dupla em terças, que é a assinatura do projeto
3–5. três instrumentos: os dois violões e o baixo melódico (a potada de Smiths)
6. produção: a estética do silêncio
7. mood: o contraste do disco inteiro em três palavras

Nenhum nome de artista (é filtro de moderação no Suno) e nenhum gênero vocal (é botão).

## 3. Exclude styles

```
drum kit, autotune, synth pads, heavy reverb
```

`drum kit` tira a bateria e deixa passar o shaker. `heavy reverb` protege a sala seca: reverb de catedral é assinatura do Caô.

## 4. Lyrics

```
[Intro - nylon guitar, whistling]

[Verse - fingerpicked guitars, sparse]
Domingo fecham o Eixão e a pista vira da gente
a cidade inteira desce dos prédios pra tomar sol
tem pai soltando a mão do filho na bicicleta
tem namorado, tem cachorro, tem pipa, tem futebol
e eu ando pelo meio da faixa feito quem tem pra onde ir
de fone no ouvido sem música, só pra ninguém perguntar
se eu tô bem, se eu tô triste, se é coisa da idade
dezesseis anos é um lugar difícil de explicar

[Chorus - harmony in thirds]
O céu daqui é grande e limpo
e sobra lugar pra estar sozinho
é domingo, é domingo
e a estrada hoje é só caminho

[Verse - melodic upright bass]
Meu pai diz que essa cidade foi feita pro futuro
e que o futuro passou por aqui num dia que ninguém viu
minha mãe guarda uma foto de quando ela era moça
deitada num gramado, debaixo de um céu de abril
e eu fico procurando em que esquina a gente vira adulto
numa cidade que foi desenhada sem esquina nenhuma
talvez seja num domingo, no meio de tanta gente
talvez seja agora, e a gente só percebe quando já foi

[Chorus - harmony, soft whistling]
O céu daqui é grande e limpo
e sobra lugar pra estar sozinho
é domingo, é domingo
e a estrada hoje é só caminho

[Break - silence]

[Bridge - nylon and voice]
Se um dia alguém te contar que eu fui um menino triste
diz que não, diz que eu era só um menino quieto
que aprendeu a assobiar antes de saber dizer
o que é que pesava tanto num dia tão claro

[Final Chorus - harmony in thirds]
O céu daqui é grande e limpo
e sobra lugar pra estar sozinho
eu volto pra casa assobiando
e a estrada hoje é só caminho

[Outro - solo whistling]

[End]
```

## 5. Controles

**Vocal Gender:** Male · **Weirdness:** 30 · **Style Influence:** 80 (perfil "câmara mais nua")

## Notas para a geração

- **Comece pelo teste de métrica** (alerta da direção): gere primeiro só **Intro + Verso 1 + Refrão**. Se o verso 1 sair atropelado, o problema é sílaba e não tag: volte à letra. As duas linhas candidatas a corte são *"e eu ando pelo meio da faixa feito quem tem pra onde ir"* e *"e que o futuro passou por aqui num dia que ninguém viu"*.
- **Assobio.** Funciona como cue de seção (**consenso**), mas o Suno às vezes o troca por flauta ou por "uuh" cantado (**anedótico**). Se a intro vier sem assobio, não encha a tag: faça **Replace Section** só na intro. Último recurso: gravar um assobio de verdade e montar no Audacity, o que ainda acrescenta autoria humana ao fonograma.
- **`[Break - silence]`.** Pausa total é a coisa que o Suno mais ignora (**anedótico**). Se ele preencher o buraco, o corte se faz no Audacity e se registra no bloco 3 do dossiê. A estética do silêncio pode ter que ser feita à mão.
- **Sinal de reprovação:** se a geração parecer uma faixa norueguesa cantada em português, com sotaque estrangeiro e sem nada de Brasil, descarte. A batida do nylon tem que ser bossa, não folk com acorde de sétima.
- **Voz de Carlos Odas.** Se *Saudades Do Futuro* foi gerado com uma voz ou Persona salva no Suno, decida agora: manter a continuidade ou assumir que o projeto é uma voz nova. Registre a decisão no dossiê.
- **Teste controlado:** 2 gerações com este pacote → escolha → registre no bloco 2 o que foi descartado e por quê.
