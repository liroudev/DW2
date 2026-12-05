# Pendências do Guia Digimon World 2 (mod DW2O)

Informações que as notas do mod não deixaram claras. Quando descobrir alguma, marque `[x]`, anote a fonte e peça ao Claude para atualizar o guia.

Onde mudar no guia: `Guia Digimon World 2 v2.html`, nos blocos `ATUALIZAÇÕES DO MOD DW2O` (logo depois de `const DATA = …`).
No guia, valor desconhecido aparece como `?` e evolução sem faixa de DP conhecida aparece como `0+`.

Última revisão: 05/12/2026 (notas até a versão 1.6.1 + evento Renamon Hunt).

---

## 1. Especialidade (elemento) dos Digimons novos

Especialidade = **elemento** do Digimon (Fogo, Água, Natureza, Máquina, Escuridão ou None). Não confundir com o **tipo** (Vaccine / Data / Virus), que as notas já informaram para todos.

As notas não dizem. No guia está `?`, e o testador de Elementos trata como "sem especialidade".

| Feito | Digimon | Versão | No guia agora | Valor certo | Fonte |
|---|---|---|---|---|---|
| [x] | BlackGatomon | 1.3.0 | None | None | jogador, 05/12/2026 |
| [x] | LadyDevimon | 1.3.0 | Escuridão | Escuridão | jogador, 05/12/2026 |
| [x] | Beelzemon | 1.3.0 | Escuridão | Escuridão | jogador, 05/12/2026 |
| [x] | BeelStarmon | 1.3.0 | Escuridão | Escuridão | jogador, 05/12/2026 |
| [x] | Renamon | 1.5.4 | None | None | jogador, 05/12/2026 |
| [x] | Kyubimon | 1.5.4 | Fogo | Fogo | notas do evento Renamon Hunt, confirmado pelo jogador |
| [x] | Taomon | 1.5.4 | Escuridão | Escuridão | notas do evento Renamon Hunt, confirmado pelo jogador |
| [x] | Sakuyamon | 1.5.4 | None | None | jogador, 05/12/2026 |
| [x] | Sakuyamon MM | 1.5.4 | None | None | jogador, 05/12/2026 |
| [x] | Gundramon | 1.6.0 | Máquina | Máquina | notas 1.6.0 + jogador |
| [x] | Omnimon Zwart | 1.5.0 | Escuridão | Escuridão | jogador, 05/12/2026 |

## 2. Skills com dados faltando

Lembrete: o mod mostra o poder no **dobro** da escala do guia. Exemplo: Vulcan's Hammer está 22,5 no guia e 45 no mod. Anote o valor do mod; o guia guarda a metade.

| Feito | Skill | Digimon | O que falta | No guia agora | Valor certo | Fonte |
|---|---|---|---|---|---|---|
| [x] | Diamond Storm | Renamon | poder, MP, alvo, elemento | poder 7,5 (mod: Pow 15), 8 MP, todos os inimigos, sem elemento | Pow 15, MP 8, All foes, sem elemento | descrição no jogo (print do jogador), 05/12/2026 |
| [ ] | Fox Tail Inferno | Kyubimon | poder, MP, alvo (elemento assumido Fogo) | ? | | |
| [ ] | Talisman of Light | Taomon | elemento | ? | | |
| [ ] | Amethyst Wind | Sakuyamon | elemento | ? | | |
| [ ] | Amethyst Mandala | Sakuyamon MM | elemento | ? | | |
| [ ] | Darkness Aura | BeelStarmon | efeito exato (só diz "aura em todos os aliados") | Buff | | |
| [ ] | (skill de Omnimon Zwart) | Omnimon Zwart | qual skill aprende | nenhuma | | |
| [ ] | Darkness Aura | BeelStarmon | quando aprende: a 1.4.2 diz "no próximo nível", a 1.4.4 diz "só Megas" | — | | |

## 3. Faixas de DP de evolução

| Feito | Evolução | Versão | No guia agora | Valor certo | Fonte |
|---|---|---|---|---|---|
| [x] | Gazimon → Nanimon | 1.3.0 | DP 0–2 | DP 0–2 | confirmado pelo jogador, 05/12/2026 |
| [x] | BlackGatomon → LadyDevimon | 1.3.0 | DP 0+ | DP 0+ | confirmado pelo jogador, 05/12/2026 |
| [x] | Renamon → Kyubimon | 1.5.4 | DP 0+ | DP 0+ | confirmado pelo jogador, 05/12/2026 |
| [x] | Kyubimon → Taomon | 1.5.4 | DP 0+ | DP 0+ | confirmado pelo jogador, 05/12/2026 |
| [x] | Taomon → Sakuyamon | 1.5.4 | DP 0–19 | DP 0–19 | confirmado pelo jogador, 05/12/2026 |

## 4. Fusões DNA

| Feito | Dúvida | Versão | Como está no guia | Resposta | Fonte |
|---|---|---|---|---|---|
| [x] | BlackGatomon + (LadyDevimon, Beelzemon ou BeelStarmon): qual filho? As notas só dizem "dois Champions dão Gazimon" | 1.5.5 | Gazimon (regra "um estágio abaixo do pai mais baixo", igual à linha do Renamon) | Correto: fusões dentro da própria linha (Gazimon/BlackGatomon e Renamon) dão Digimons da mesma linha | confirmado pelo jogador, 05/12/2026 |
| [ ] | Linha das trevas com Digimons de fora: as notas dizem "não mudou", mas não listam os pares | 1.5.5 | sem fusões com Digimons de fora | | |
| [ ] | Linha do Renamon com Digimons de fora | 1.5.7 | sem fusões com Digimons de fora | | |
| [~] | Gundramon e Omnimon Zwart como pais de DNA | 1.5.0 / 1.6.0 | a ficha avisa que podem ser pais, mas não mostra resultados | Podem ser usados em fusão (confirmado pelo jogador, 05/12/2026). **Falta:** quais filhos saem das fusões com cada parceiro | jogador |
| [x] | Resultados por DP do filho (Gabumon→Renamon 5+, Wizardmon→Kyubimon 10+, Piximon→Taomon 15+): valem só durante o evento ou ficaram para sempre? | 1.5.8 | valem sempre | Ficam para sempre | confirmado pelo jogador, 05/12/2026 |
| [x] | Devimon→BlackGatomon (10+) e Myotismon→LadyDevimon (15+) se misturam com as regras da linha das trevas da 1.5.5? | 1.5.8 | aplicadas as duas | Sim, valem as duas | confirmado pelo jogador, 05/12/2026 |
| [x] | Tipo de MegaSeadramon e MetalMamemon nas fusões novas do H-Kabuterimon (a 1.5.7 só fala de "Vaccine") | 1.5.7 | tipo original da planilha | Confirmado como está no guia | confirmado pelo jogador, 05/12/2026 |

## 5. Regras gerais não aplicadas

| Feito | Regra | Versão | Por que ficou de fora | Resposta | Fonte |
|---|---|---|---|---|---|
| [x] | Megas feitos por evolução ou DNA aprendem as 3 skills da forma selvagem | 1.2.6 | as notas não dizem quais são as 3 skills de cada Mega | Não é uma lista própria de cada Mega: o Digimon mantém as skills de Mega que já tinha herdado de fusões anteriores. Nada a mudar no guia | explicado pelo jogador, 05/12/2026 |
| [ ] | Fusões Chaos (C-WarGreymon, C-Pierrotmon, C-Seadramon, Chaosdramon) pedem Lv. 31 | 1.4.8 | o guia não tem as receitas Chaos; Chaosdramon nem está nos dados | | |
| [ ] | Valor 0,8 do chão de elemento (citado em fontes antigas) | — | ninguém explica quando vale; o testador só usa o bônus de 1,2 | | |

## 6. Imagens que faltam

Salvar na pasta `Image` e pedir ao Claude para recortar no padrão (160×160).

| Feito | Digimon |
|---|---|
| [x] | Gundramon |
| [x] | Renamon |
| [x] | Kyubimon |
| [x] | Taomon |
| [x] | Sakuyamon |
| [x] | Sakuyamon MM |
| [x] | Omnimon Zwart |

Também sem imagem (não estão no Digievolution Chart): C-Pierrotmon, C-Seadramon, C-WarGreymon, ChaosLord, Guardian-Data, Guardian-Vaccine, Guardian-Virus, Left Hand, Right Hand, NeoCrimson, Overlord GAIA, Overlord GAIA (2), No Rookie Form.

---

## Histórico

- 05/12/2026: arquivo criado (notas até 1.6.1 + evento Renamon Hunt).
- 05/12/2026: imagens dos 7 Digimons novos adicionadas; guia ganhou o idioma indonésio (ID).
- 05/12/2026: especialidades dos Digimons novos preenchidas (seção 1 concluída).
- 05/12/2026: faixas de DP de evolução confirmadas pelo jogador (seção 3 concluída).
- 05/12/2026: regra das fusões dentro das linhas do BlackGatomon e do Renamon confirmada pelo jogador.
- 05/12/2026: resultados por DP do filho (Renamon, Kyubimon, Taomon) confirmados como permanentes.
- 05/12/2026: Diamond Storm preenchida com a descrição do jogo.
- 05/12/2026: regra das "3 skills da forma selvagem" esclarecida (herança de skills, sem mudança no guia).
- 05/12/2026: regras de DP da linha das trevas e tipos das fusões do H-Kabuterimon confirmados.
- 05/12/2026: Gundramon e Omnimon Zwart podem ser pais de DNA (resultados ainda desconhecidos; `[~]` = parcialmente resolvido).
