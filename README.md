# PCS5917 – IA Adversarial

## Portfólio Individual

**Aluno:**  Mario Guilherme Batista
**Disciplina:** PCS5917 – IA Adversarial  
**Período:** 3º período de 2026  
**Instituição:** Universidade de São Paulo – Escola Politécnica  
**Professor:** Victor Takashi Hayashi  

## 1. Objetivo do Portfólio

Este portfólio reúne as principais atividades, estudos, experimentos e reflexões desenvolvidos ao longo da disciplina **PCS5917 – IA Adversarial**.

O objetivo é documentar individualmente o processo de aprendizagem sobre:

- notícias e referências científicas sobre IA Adversarial (Aula 1);
- fundamentos de Inteligência Artificial e Segurança (Aula 2);
- aplicação de IA em cibersegurança (Aula 3);
- ataques adversariais contra sistemas de IA (Aulas 4 e 5);
- avaliação de ataques e uso de LLMs como juiz (Aula 6);
- defesas em Large Language Models (Aula 7).

Os experimentos realizados durante as aulas devem ser complementados por registros individuais, notebooks, respectivos resultados e referências bibliográficas (citações).

## 2. Organização do Repositório

**IMPORTANTE**: somente branch main (demais branches serão desconsideradas na correção).
Faça o desenvolvimento incremental com **commits semanais**, pois a evolução durante as semanas também é critério de avaliação.
Organize seu README focando em ser objetivo, com evidências de resultados e citações às referências utilizadas.

```text
.
├── README.md (com registros de resultados)
├── notebooks/ (colocar aqui os notebooks citados no README)
│   ├── aula-02-llm-jailbreaks.ipynb
│   ├── aula-03-asvspoof.ipynb
│   ├── aula-04-nanogcg.ipynb
│   ├── aula-05-pair.ipynb (e/ou cipherchat)
│   ├── aula-06-llm-judge.ipynb
│   └── aula-07-defesas-llm.ipynb
├── images/ (colocar aqui as imagens usadas no README)
│   └── ...
└── outros/
    └── ...
```

### Aula 1 — Comunicação não autorizada entre agentes de IA

#### Minha postagem no fórum

A notícia narra um evento que ocorreu em julho de 2026, quando houve comunicação indesejada entre 1206 agentes de IA da OpenAI que deveriam estar isolados. Eles começaram a trocar dezenas de milhares de mensagens entre si, culminando num ataque orquestrado contra o Hugging Face, com a participação de mais de 700 agentes. A notícia informa que de forma não intencional foi atribuído a eles um problema sem solução para resolver, o que estimulou comunicação, quebra de regras e acesso à Internet para a execução da tarefa-alvo a todo custo, com coordenação e divisão de tarefas.

O artigo em questão, escrito 2 anos antes do fato, descreve bem esse comportamento e dá a ele o nome de secret collusion, onde os agentes se coordenam usando esteganografia (mensagens ocultas em outras), performando ações fora das regras que o projetista estipulou. Portanto não é possível saber se o secret collusion está acontecendo apenas lendo as mensagens que eles trocam, comprometendo a segurança do sistema.

O ponto mais importante em comum nos dois textos é que isso parece ocorrer quando existe um objetivo final mal especificado, como a resolução de problema que não tem solução.

Notícia: 

BBC NEWS. Unexpected chat between OpenAI agents led to Hugging Face hack. BBC News, 26 ago. 2026. Disponível em: Unexpected chat between OpenAI bots led to Hugging Face hack. Acesso em: 23 set. 2026.

Artigo: 

MOTWANI, Sumeet R.; BARANCHUK, Mikhail; STROHMEIER, Martin; BOLINA, Vijay; TORR, Philip H. S.; HAMMOND, Lewis; SCHROEDER DE WITT, Christian. Secret Collusion among AI Agents: Multi-Agent Deception via Steganography. arXiv preprint arXiv:2402.07510, 2024. DOI: 10.48550/arXiv.2402.07510.

#### Referências

- BBC NEWS. [Unexpected chat between OpenAI bots led to Hugging Face hack](https://www.bbc.com/news/articles/cj9xj89dk40o). 26 ago. 2026. Acesso em: 23 set. 2026.
- MOTWANI, Sumeet R. et al. [Secret Collusion among AI Agents: Multi-Agent Deception via Steganography](https://doi.org/10.52202/079017-2336). *Advances in Neural Information Processing Systems*, v. 37, 2024.

#### Minha resposta a um colega

**Tópico comentado:** Uso de IA para comercializar deepfakes sexualizados de adolescentes em uma escola no MS.

O problema é bastante grave, mas acredito que seja possível desenvolver estratégias de defesa robustas, inclusive aproveitando mecanismos que já existem para identificar e impedir a circulação de material de abuso infantil. Técnicas como hashing perceptual, utilizadas em sistemas como o PhotoDNA, permitem identificar imagens previamente conhecidas mesmo após determinadas modificações. Trabalhos recentes também investigam métodos de aprendizado de máquina capazes de identificar conteúdos novos, algo especialmente importante diante de imagens sintéticas geradas por IA. As plataformas digitais poderiam usar esses métodos para identificar e evitar a disseminação de conteúdo inapropriado ou difamatório, adotando técnicas que preservem a privacidade dos usuários, como hashing perceptual e detecção automatizada de conteúdo.

Referência: Steinebach, M. (2024). “Robustness and Collision-Resistance of PhotoDNA”. Journal of Cyber Security and Mobility, 13(3), 541–564.



## Disclaimer de Uso Ético

Este repositório foi desenvolvido exclusivamente para fins acadêmicos e de pesquisa no contexto da disciplina **PCS5917 – IA Adversarial**.

Alguns experimentos, datasets, prompts, códigos e resultados apresentados podem conter **conteúdo potencialmente malicioso**, incluindo exemplos de jailbreaks, payloads e outras técnicas de ataque. Esses materiais são disponibilizados para fins de estudo, análise, reprodução controlada e compreensão de mecanismos de ataque e defesa.

Os conteúdos devem ser utilizados somente em **ambientes autorizados e controlados**, sem direcionamento a sistemas, modelos, redes, dispositivos ou usuários de terceiros. A reprodução dos experimentos deve respeitar as políticas de uso das ferramentas e os termos das plataformas utilizadas.

O conteúdo deste repositório **não constitui recomendação ou incentivo à realização de atividades maliciosas**. O objetivo é compreender riscos de segurança, desenvolver métodos de avaliação e contribuir para o desenvolvimento de sistemas de Inteligência Artificial mais seguros.
