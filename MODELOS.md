# Lista de modelos recomendados (modelos.json)

O Ecoa Studio e o Live+ Studio leem o arquivo `modelos.json` deste repositório uma vez por dia.
Quando o modelo recomendado para o tipo de computador do cliente muda, o app **pergunta ao cliente**
se pode instalar. Com a permissão, ele trava o app, baixa, testa no próprio computador e só troca
se o modelo novo passar nos testes. Se falhar, mantém o anterior e não oferece aquele modelo de novo.

## Funções

| Chave | O que é | Campo que troca |
|---|---|---|
| `texto` | IA do app (Ollama): escreve textos, legendas, roteiros | `id` = nome do modelo no Ollama (ex.: `qwen3:8b`) |
| `transcricao` | Whisper: transcrição e legendas | `scan_model` (passada rápida) e `caption_model` (passada caprichada) |
| `imagem` | Imagens dos posts no ComfyUI | `familias` (só valores de `valores_aceitos.imagem_familias`) |

## Tipos de computador (chaves dentro de cada função)

`estudio`, `alta`, `intermediaria`, `leve` (Windows com NVIDIA ou sem placa forte),
`estudio_amd`, `alta_amd`, `intermediaria_amd` (placas AMD),
`mac_estudio`, `mac_alta`, `mac_intermediaria`, `mac_leve` (Mac com chip da Apple).

Referência de hardware de cada um:
- estudio: placa NVIDIA com 16 GB ou mais | alta: NVIDIA com 12 a 15 GB | intermediaria: NVIDIA com 4 a 11 GB | leve: qualquer computador
- estudio_amd: Radeon RX 7000/9000 com 16 GB+ | alta_amd: Radeon RX 6000+ com 12 GB+ | intermediaria_amd: Radeon com 4 GB+
- mac_estudio: M Max/Ultra com 64 GB+ | mac_alta: M Pro/Max com 32 GB+ | mac_intermediaria: M1+ com 16 GB | mac_leve: Intel ou M com 8 GB

## Campos de cada item

- `gb`: tamanho aproximado para baixar (o app exige 1,3 × isso + 3 GB livres)
- `min_ram_gb`, `min_vram_gb`: o app só oferece se o PC tiver pelo menos isso
- `porque`: uma frase curta, em português simples, que aparece para o cliente

## Regras para quem atualiza (inclusive a tarefa mensal)

1. Só troque quando o novo for **claramente melhor** para aquela função (qualidade em português, para texto e transcrição) e **couber no mesmo tipo de PC**, com folga. Na dúvida, mantenha.
2. `texto`: use só modelos que existem na biblioteca do Ollama, com a tag exata. Prefira licença que permite uso comercial.
3. `transcricao`: use só nomes de `valores_aceitos.transcricao_modelos` (Mac: `transcricao_modelos_mac`). Modelo novo fora dessa lista precisa de atualização do app: anote no resumo, não coloque aqui.
4. `imagem`: use só famílias de `valores_aceitos.imagem_familias`. Um modelo de imagem novo precisa de código novo no app (fluxo do ComfyUI): anote no resumo como sugestão para o Gabriel.
5. Atualize `atualizado` com a data de hoje e valide o JSON antes de publicar.
6. Não mexa em `valores_aceitos`: eles refletem o que o app sabe usar.
