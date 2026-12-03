# Monstro do Doutor Frankenstein em WebGL puro

Um novo arquivo HTML, único e independente, sem nenhuma biblioteca (sem three.js), que funciona offline. A versão anterior continua igual.

## O que a pessoa vai ver
- Monstro de corpo inteiro: cabeça achatada com cabelo preto, testa com cicatriz e pontos de costura, sobrancelhas grossas, olhos que brilham e piscam, nariz, boca com costura, orelhas, parafusos no pescoço, paletó escuro, camisa, mãos grandes e botas pesadas.
- Respiração suave, cabeça que acompanha o mouse e braços que se mexem quando cai um raio.
- Laboratório: piso de pedra, paredes de tijolo, mesa de operação, duas bobinas com raios elétricos animados, frascos com líquido brilhante e poeira flutuando no ar.
- Iluminação dramática com luz verde, sombras reais e clarão forte quando o raio cai.
- Controles: arrastar para girar, rolar para zoom, clicar para disparar raio, tocar no celular funciona igual.

## Detalhes técnicos
- WebGL 1 puro com shaders GLSL escritos à mão; matemática de matrizes/vetores própria.
- Geometria gerada por código: esferas, cilindros, cápsulas e "superelipsoides" deformados por vértice para a cabeça e o rosto; normais calculadas.
- Shading: Blinn-Phong com rim light, subsurface falso na pele, texturas procedurais no shader (ruído para pele, tijolos, pedra, tecido).
- Shadow map de uma luz principal; névoa; pós-efeito de bloom simples em framebuffer para olhos, raios e frascos.
- Raios: polilinhas fractais regeneradas a cada quadro, desenhadas com blending aditivo.
- Partículas de poeira em pontos.
- Salvar em /mnt/documents/frankenstein-webgl-puro.html e conferir com captura de tela no navegador headless.