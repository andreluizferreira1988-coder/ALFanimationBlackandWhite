# ALF Black & White

**Versão atual: v5.10.0-beta** — liberada para a comunidade contribuir e
alterar. Criada por André Luiz Ferreira.

Skill de animação para mini filmes narrados: personagem 2D articulado em
cenário 2.5D leve (camadas, parallax, profundidade por luz/sombra), temas
**Black dark** e **White claro de verdade**, Short 9:16 e longo 16:9,
foco principal em **atuação real dos personagens**.

## 🤝 Contribua!

Este projeto está aberto: faça fork, proponha alterações por Pull Request
ou abra uma Issue com ideias, bugs e melhorias. Leia o
[CONTRIBUTING.md](CONTRIBUTING.md) — leva 2 minutos.

## O que mudou na v5.10.0-beta

- **Atuação real (v5.9):** 26 atuações nomeadas de corpo inteiro
  (antecipação → ação → segurar → settle), andar de verdade atravessando
  a cena com pé plantado sem deslize, carro/barco com motorista e
  passageiro atuando, conversar e interagir em dupla sem lip-sync.
  Personagem parado em pose fixa = cena reprovada.
- **2.5D leve:** cenário em camadas com parallax e profundidade por luz,
  sem 3D pesado; custo de atuação praticamente zero por frame.
- **Rig e timing (v5.10):** rig hierárquico com limites por articulação,
  anti-corte de corpo, andar em 5 fases nomeadas, timing pela voz
  (reação pousa na palavra), movimento secundário contínuo (nunca
  estático), câmera deslizando suave e QC de junções em movimento.
- **Régua de resultado:** documentário animado como referência de
  estrutura — tese cedo, capítulos com função dramática, viradas
  nomeadas, mapa ↔ cena atuada ↔ documento, fontes declaradas.
- Biblioteca: 85 presets, 63 peças, 39 builders, 15 lugares, 46 props,
  13 animais animados, 78 SFX reais licenciados, camada documental,
  close gigante opt-in, mundo escuro de época e transições com motivo.
- **Regra que não falha:** frames de todas as cenas conferidos e
  aprovados antes de renderizar.

## Skills englobadas (créditos e licenças)

Princípios reimplementados em código nosso, identidade ALF preservada:

- [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video) — Apache-2.0
- [bradautomates/claude-video](https://github.com/bradautomates/claude-video) — MIT
- [CloudAI-X/threejs-skills](https://github.com/CloudAI-X/threejs-skills) — MIT
- [AustinZ21/cinematic-skills](https://github.com/AustinZ21/cinematic-skills) — MIT
- [anthropics/skills — webapp-testing](https://github.com/anthropics/skills/tree/main/skills/webapp-testing) — Apache-2.0
- cartoon-audio-short (rig articulado, andar com pé travado, parallax)

## Pacote

- Arquivo: `ALF-Black-White-v5.10.0-beta.zip` (34 MB, testado em pasta limpa)
- SHA256: `f1f2f4f9a1110213a6d44d8788e49fe147da457442a0590952e785d43cc7f068`
- Release: https://github.com/andreluizferreira1988-coder/ALFanimationBlackandWhite/releases/tag/v5.10.0-beta

## Começar

Baixe o zip da Release, descompacte e rode:

```bash
node tools/setup.mjs        # 1x, com internet
python3 tools/doctor.py     # confere tudo
```

Requer Node ≥ 22 e ffmpeg. Documentação completa em `SKILL.md` e
`references/` dentro do pacote.

## Ressalvas de licença (honestidade)

- A base do motor veio do **Kit E se Animado 1.2.0**, usado com
  autorização do André, mas o pacote original não traz arquivo LICENSE
  formal do autor — redistribuir/vender exige regularizar isso.
- **GSAP** tem licença própria (não é open-source clássica); three.js e
  HyperFrames são MIT/Apache; SFX Kenney/uisfx CC0; músicas Incompetech
  CC BY (creditar na descrição do vídeo); fontes OFL.
- Vídeos gerados com a skill são de quem os produz. Contribuições de
  código são bem-vindas; ao contribuir, você concorda que sua alteração
  entra no projeto nos mesmos termos em que ele é distribuído.
