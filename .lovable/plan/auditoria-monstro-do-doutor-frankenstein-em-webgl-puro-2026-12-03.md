# Auditoria: Monstro do Doutor Frankenstein em WebGL puro

## Diagnóstico
Arquivos verificados em Arquivos (/mnt/documents):
- frankenstein-webgl-puro.html (31 KB) — a versão do plano.
- doutor-frankenstein-3d.html (5,7 KB) — a versão anterior, com three.js; intacta (data 2/12 13:00, anterior à nova).
- frankenstein_capitulo1_v2.html — o jogo melhorado; fora deste plano.
O app do projeto (src/) não contém nenhuma dessas cenas; o plano previa só arquivos avulsos, então isso está correto.

Implementado (confirmado no código):
- HTML único, sem nenhum script externo nem import: funciona offline.
- WebGL 1 puro: getContext, shaders próprios, drawElements.
- Sombra por shadow map (função shadow, linha 108) e framebuffers.
- Rim light e subsurface falso (linha 166); névoa exponencial (linha 167).
- Bloom (passo 3, linha 418); partículas em gl.POINTS; piscar dos olhos.
- Controles: arrastar (pointer), zoom (wheel), toque; raio com clarão.
- Testado antes em navegador sem placa de vídeo: carregou sem erros.

Faltas ou divergências do plano:
- Brilho especular Blinn-Phong não aparece de forma explícita (sem termo especular identificável); vale confirmar.
- Texturas procedurais (ruído, tijolo, pedra, tecido): não há função de ruído nomeada; os padrões podem estar simplificados.

Riscos:
- Índices de 32 bits dependem de OES_element_index_uint (linha 25) sem verificar retorno: em aparelhos sem essa extensão, a cena não desenha.
- Desempenho real em celular e com GPU nunca foi medido.
- devicePixelRatio alto pode pesar em telas retina.

## Passos para concluir
1. Verificar e, se faltar, adicionar o termo especular Blinn-Phong.
2. Adicionar ruído procedural para pele, tijolo, pedra e tecido.
3. Checar a extensão de índices; se ausente, usar índices de 16 bits.
4. Limitar a resolução da tela (máx. 2x) e reduzir sombra/bloom quando lento.
5. Salvar como novo arquivo e conferir com captura de tela; manter as versões anteriores.