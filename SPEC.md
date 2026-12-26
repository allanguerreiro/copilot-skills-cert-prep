# SPEC: copilot-skills-cert-prep (v0.1)

Projeto não oficial, sem afiliação com o GitHub ou a Microsoft. Termos em [CONTEXT.md](CONTEXT.md).

## Objetivo
Preparar o aluno para o exame GH-300 (GitHub Copilot), em 30 ou 60 minutos por dia, num chat de IA num editor, com evolução mensurável.

## Exame
Só o GH-300. A fonte dos objetivos é o [guia de estudo oficial](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-300), habilidades medidas a partir de 7 de agosto de 2026, resumido com palavras próprias em [content/exams/GH-300.md](content/exams/GH-300.md). A nota mínima oficial é 700.

## Perfil
Idioma das explicações (pt-BR ou en), tempo por sessão (30 ou 60), dias por semana, plano do Copilot (Free, Student, Pro, Business ou Enterprise; Pro inclui Pro+ e Max), data da prova (opcional).

## Skills
| Skill | Faz |
|---|---|
| `copilot-setup` | perfil |
| `copilot-plan` | plano por sessões e aviso de ritmo |
| `copilot-study` | sessão de estudo |
| `copilot-mock` | diagnóstico, simulado e nota da avaliação prática |
| `copilot-cards` | revisão espaçada e exportação Anki |
| `copilot-report` | resultados e prontidão |

## Prática com o Copilot
Exercícios práticos só com o que o plano do aluno oferece; o restante é coberto com teoria e cenários. Todo exercício que gasta créditos avisa antes e é opcional.

## Banco de questões
60 no banco de estudo e 60 no simulado reservado, pelo peso dos domínios. Enunciados em inglês, com tradução a pedido. Há questões de uma resposta e de várias (a questão diz quantas); conta como certa só com todas as escolhas corretas.

Cada questão cita a página oficial (link e seção) e a data da conferência. Só é escrita depois de ler a seção, e fica como `ai-checked` até uma pessoa revisar. Nenhuma é copiada de prova, da avaliação prática ou de outro repositório. O formato está em [content/questions/README.md](content/questions/README.md).

## Avaliação
- Diagnóstico: 20 questões do banco de estudo, por peso, em 30 minutos.
- Simulado: 60 questões reservadas, em duas sessões de 50 minutos ou uma de 100.
- Avaliação prática da Microsoft (gratuita): feita depois de estudar todos os domínios e de novo antes da prova. O aluno informa o percentual.
- Questões reservadas já vistas são substituídas por variações, que contam.
- **Pronto:** 80% no último simulado reservado completo, pelo menos 70% em cada domínio, e 80% na última avaliação prática.

São metas do projeto e não reproduzem a escala da prova.

## Limites
No máximo 60 minutos por dia, salvo um simulado de 100 minutos feito de uma vez por escolha do aluno.

## Instalação e requisitos
Clonar o repositório (`AGENTS.md`) ou instalar como plugin. Somente Markdown e o manifesto JSON.

## Critérios de aceite
Ambiente: VS Code com GitHub Copilot Free.

1. Setup, plano, diagnóstico, estudo, simulado e relatório funcionam.
2. O simulado não mostra respostas antes do fim.
3. O relatório mostra o percentual geral e por domínio.
4. Uso por uma semana.

## Em aberto
- Revisão das 120 questões por uma pessoa.
- Tipos de item e número de questões da prova: não conferidos na avaliação prática nem no sandbox. O banco tem 6 itens de "escolha duas" em cada arquivo.
- Link e vídeo conferidos por domínio.
- O Copilot Free carrega Agent Skills? A página de planos diz que "Copilot Chat skills" nas IDEs não está no Free.
