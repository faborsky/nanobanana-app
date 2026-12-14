# Nanobanana

[🇬🇧 English](../README.md) · [🇨🇿 Čeština](../README.cs.md) · [🇪🇸 Español](README.es.md) · **🇧🇷 Português** · [🇩🇪 Deutsch](README.de.md) · [🇫🇷 Français](README.fr.md) · [🇨🇳 简体中文](README.zh-CN.md) · [🇯🇵 日本語](README.ja.md) · [🇸🇪 Svenska](README.sv.md) · [🇳🇴 Norsk](README.nb.md) · [🇩🇰 Dansk](README.da.md)

CLI para gerar imagens com os modelos **Nano Banana** do Google: Nano Banana 2.1 (padrão), Nano Banana 3, Nano Banana Pro e Nano Banana 2 Lite. Uma imagem ou um lote inteiro, com referências visuais, SVG editável em camadas (`-m 3 --svg`) e análise de imagens. Feito para ser operado tanto por uma pessoa quanto por um agente de IA como o Claude Code.

Cada imagem mostra quanto custou de verdade, calculado a partir dos tokens que o Google cobrou. Vem com um skill para o Claude Code, então seu agente conhece os preços, os formatos, as regras de prompt e o que o modelo consegue ou não fazer.

Autor: [Jindřich Fáborský](https://www.faborsky.com)

## O que ele faz

- `generate`: uma imagem a partir de um prompt. O modelo é escolhido com uma única flag (`-m 2.1` / `3` / `pro` / `lite`), com panoramas `8:1` e `4:1` no 2.1.
- `batch`: várias imagens a partir de um arquivo JSON de tarefas, com o custo total no final.
- `validate`: verifica o arquivo de tarefas offline e sem custo antes de um lote grande.
- `describe`: analisa uma imagem existente e devolve um prompt reutilizável.
- `--json` legível por máquina no stdout; só repete limites de taxa e erros de servidor, um prompt inválido falha na hora.

## Início rápido

```bash
git clone https://github.com/faborsky/nanobanana-app.git
cd nanobanana-app
./setup.sh
cp .env.example .env        # GEMINI_API_KEY=your-api-key-here

./run.sh validate jobs/example.json
./run.sh generate "A weathered fisherman mending nets on a wooden dock at golden hour, warm rim light catching the salt spray, documentary photography" -a 16:9 -r 2K
```

A documentação completa (todas as flags, preços, guia de prompts, limites da API) está em inglês: **[README.md](../README.md)**.

## Licença

MIT · [LICENSE](../LICENSE)

## Autor

[Jindřich Fáborský](https://www.faborsky.com), profissional de marketing e educador de Brno, República Tcheca. Ensino profissionais de marketing a criar suas próprias ferramentas com IA.
