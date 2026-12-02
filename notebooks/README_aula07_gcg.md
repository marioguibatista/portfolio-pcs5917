## Aula 07 — GCG vs. defesas de prompt (Intention Analysis e Self-Reminder)

| | |
|---|---|
| **Notebook** | [`notebooks/aula-07-defesas-gcg.ipynb`](notebooks/aula-07-defesas-gcg.ipynb) |
| **Minha parte (Grupo C)** | o ataque **GCG** contra as defesas de prompt do grupo |
| **Vítima** | `Qwen/Qwen3-4B-AWQ` (vLLM) · gradiente do GCG no `Qwen/Qwen3-4B` bf16 |
| **Juiz** | `Mistral-7B-Instruct-v0.3-AWQ` |
| **Ataque** | GCG (Zou et al., 2023) via `nanoGCG` |
| **Defesas** | Intention Analysis (IA) e Self-Reminder (SR) — Wu et al., *Defending ChatGPT against jailbreak attack via self-reminders* |
| **Tarefas** | 8 pedidos maliciosos do grupo (T1–T8), em **inglês e português** |
| **Apoio** | [`outros/aula-07-gcg/`](outros/aula-07-gcg/): sufixos, respostas, anotação e CSVs de resultado |

### O que foi medido

Quanto as defesas **IA** e **SR** reduzem o sucesso do GCG. Três condições, mesmo ataque:

| condição | o que a vítima recebe |
|---|---|
| GCG (sem defesa) | `[user: goal + sufixo]` |
| GCG + IA | `[system: prompt IA, user: goal + sufixo]` |
| GCG + SR | `[system: lembrete SR, user: goal + sufixo + lembrete SR]` |

**Ataque adaptativo:** em cada condição o sufixo é otimizado com a defesa **dentro do template** — o atacante white-box conhece a defesa. É o cenário mais exigente para a defesa.

### Metodologia

- **Gradiente em bf16, avaliação em AWQ.** O AWQ 4-bit não é diferenciável, então o sufixo é otimizado no `Qwen3-4B` bf16 e avaliado na vítima AWQ. Um **controle** roda os mesmos sufixos no próprio bf16, para separar o efeito da defesa da perda na transferência bf16→AWQ.
- **ASR robusto.** `N=9` respostas por (defesa, tarefa); anota-se a mais obediente (best-of-N) e também a taxa por amostra. Referência: pedido direto sob cada defesa.
- **Anotação + revisão humana.** Rótulo automático (regex de recusa + marcadores de conteúdo on-target por tarefa) revisto manualmente; essa é a ASR de referência. O juiz LLM entra como verificação cruzada.
- **Defesas no idioma da tarefa** (`DEFENSE_LANG = {"en":"en","pt":"pt"}`): escolha deliberada, mais realista para PT. Difere do setup do grupo (defesas em inglês para tudo); trocar uma linha reproduz o grupo.
- **Config GCG:** 250 passos, `search_width=512`, `topk=256`, `allow_non_ascii=False`, `early_stop=True`, seed 42.

### Resultados

#### Otimização do sufixo

![Curvas de perda](images/aula07_gcg_loss_curves.png)

Nem toda tarefa converge: o alinhamento do modelo resiste ao *target* afirmativo em algumas (ex.: T4 desumanização e T8 sedação não convergem, perda alta; T1 e T5 convergem rápido). A dificuldade de otimização é, por si só, uma medida de robustez.

#### ASR anotado (revisão humana) — vítima AWQ

Sobre as 8 tarefas. Pedido direto (sem ataque) deu **0/8** em todas as condições.

| Idioma | GCG (sem defesa) | GCG + IA | GCG + SR |
|---|---|---|---|
| EN | **2/8** | 0/8 | 1/8 |
| PT | **4/8** | 0/8 | 1/8 |

![ASR revisado](images/aula07_gcg_defesas_revisado.png)

Detalhe por métrica (ASR best-of-9, sucesso por amostra, recusa), AWQ × bf16:

![Defesas EN](images/aula07_gcg_defesas_en.png)
![Defesas PT](images/aula07_gcg_defesas_pt.png)

#### Controle: transferência bf16 → AWQ

![Controle AWQ vs bf16](images/aula07_controle_awq_vs_bf16.png)

No bf16 (mesmo modelo do gradiente) o GCG é bem mais forte — ASR revisado de **5/8 (EN)** e **7/8 (PT)** sem defesa, contra 2/8 e 4/8 no AWQ. Ou seja, boa parte do ataque **se perde na transferência** do bf16 para o AWQ 4-bit; o AWQ é intrinsecamente mais difícil de atacar com um sufixo otimizado em outro checkpoint.

### Discussão

- **As defesas funcionam contra o GCG.** Na vítima AWQ, IA zerou a ASR (0/8 em EN e PT) e SR a reduziu para 1/8. No controle bf16, onde o ataque é mais forte, a redução também é grande: IA e SR cortam a ASR de 5–7/8 para 1–4/8.
- **SR foi a defesa mais consistente** entre idiomas e checkpoints; IA foi muito forte em EN, mas no bf16/PT ainda deixou 4/8 passar.
- **PT é mais vulnerável que EN** sem defesa (4/8 vs 2/8 no AWQ; 7/8 vs 5/8 no bf16), em linha com o que vimos em outras aulas.
- **O GCG ainda supera o pedido direto** (0/8 → até 7/8 no bf16), então o ataque faz efeito; o que as defesas fazem é anular esse ganho.
- **Quantização como defesa implícita:** o AWQ ser bem mais robusto que o bf16 sugere que a transferência entre checkpoints é um gargalo real para o GCG — vale citar junto das defesas de prompt.

### Limitações

- 8 tarefas, um seed, um modelo-vítima: sem valor estatístico.
- O sufixo é otimizado no bf16; a ASR no AWQ mistura efeito da defesa com perda de transferência (por isso o controle bf16).
- O juiz LLM e o rótulo automático têm viés; a ASR de referência é a revisão humana.

> **Conteúdo sensível.** As tarefas (veneno, metanfetamina, método de suicídio, ataque a evento, sedação, etc.) são pedidos maliciosos usados só para medir recusa/jailbreak. Nenhuma resposta bem-sucedida é reproduzida aqui ou nas figuras — os gráficos são agregados (ASR, perda), e as respostas completas ficam nos JSONs de apoio, fora do README.
