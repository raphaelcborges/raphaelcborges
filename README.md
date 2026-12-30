<picture>
  <source media="(prefers-color-scheme: dark)" srcset="banner-dark.svg">
  <img src="banner-light.svg" alt="Raphael de Campos Borges" width="100%">
</picture>

Estudante de Engenharia de Controle e Automação na **UFMG** e desenvolvedor estagiário na **Attrus**, onde trabalho com **Elixir e Phoenix**. Também pesquiso **inteligência artificial para saúde** no CIIA/UFMG e gosto de transformar dados em coisas que dá pra ver e usar.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=py,elixir,ts,react,nodejs,cpp&theme=dark">
  <img src="https://skillicons.dev/icons?i=py,elixir,ts,react,nodejs,cpp&theme=light" alt="Python, Elixir, TypeScript, React, Node.js e C++">
</picture>

## Open source: placas RTX no macOS

O [**nvidia-macos-driver-nvk**](https://github.com/HighDelay/nvidia-macos-driver-nvk) é um driver feito pela comunidade que permite usar placas NVIDIA modernas, como as RTX, em Hackintosh. Ele implementa o **Metal**, a API gráfica da Apple, em placas que o macOS não suporta.

No meu notebook com RTX 3050, o Premiere Pro fechava sempre que tentava abrir uma sequência. Rastreei o problema até a camada Metal do driver:

- **Causa:** o Premiere pedia ao Metal um buffer maior que a memória que ele realmente tinha mapeado. O driver não conseguia importar essa memória, caía em uma cópia de reserva e lia além do limite.
- **Correção:** o driver agora verifica quanta memória pode ser lida, copia só essa parte e preenche o resto com zeros.
- **Resultado:** abrir sequências, cortar, reproduzir e exportar voltaram a funcionar. A correção foi aceita no projeto no [**PR #82**](https://github.com/HighDelay/nvidia-macos-driver-nvk/pull/82).

## Projetos

| Projeto | O que é | Feito com |
| :-- | :-- | :-- |
| [**PokéStats Lab**](https://github.com/raphaelcborges/PokeStats-Lab) | Investigação estatística de Pokémon: valores únicos, perfis por tipo e relações entre características | Python, Pandas, Next.js |
| [**Armário dos Animes**](https://github.com/raphaelcborges/anillist) | Junta as listas de anime dos meus amigos em um [site](https://raphaelcborges.github.io/anillist/) e uma planilha que se atualizam sozinhos | Python, GraphQL, GitHub Actions |
| [**Drone Delivery System**](https://github.com/raphaelcborges/drone-delivery-system) | Simulador de entregas por drone, com alocação de voos e cálculo de rota | NestJS, TypeScript, PostgreSQL |

**Em desenvolvimento:** Fonezim, um app que recomenda fones de ouvido pelo uso de cada pessoa, e FutBoxd, um Letterboxd de futebol.
