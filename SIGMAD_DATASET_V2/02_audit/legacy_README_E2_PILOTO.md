# UAV Forest AI V2 — Dataset E2 PILOTO combinado

Fecha: 10 de noviembre de 2026. No es el experimento definitivo.

## Composición

- `train`: 72 imágenes (35 anteriores + 37 de vuelo nublado), 497 máscaras (369 + 128).
- `valid`: 11 imágenes, 39 máscaras del **bloque nublado 001:000**, disjunto por píxeles de los bloques de entrenamiento del mismo vuelo.
- **NO hay test en este kit**. Las 16 imágenes de validación y 6 de prueba originales del vuelo nublado están reservadas para futura anotación independiente. No usar durante el ajuste del piloto.
- Se excluyeron del vuelo nublado IDs 3, 45 y 49 (contienen máscaras `iscrowd=1` codificadas como RLE que requieren confirmar si representan instancias individuales); IDs 4 y 9 (sin anotaciones, no se asume que sean negativos reales).
- Se excluyeron 9 imágenes del dataset anterior con polígonos inválidos y el ID 2 del anterior, que contenía máscaras casi idénticas. El total elegible del origen anterior es 35 imágenes y 369 máscaras.
- Los polígonos autointersectados **restantes del vuelo nublado** se normalizaron geométricamente mediante buffer(0) para que puedan leerse como instancias COCO. Los originales no se modificaron, pero se recomienda revisión humana de esos contornos en CVAT antes del experimento final.
- El entrenamiento usa una sola clase `tree_crown`. Los atributos de especie están preservados como metadatos de origen, **no** se usan para entrenar especie debido a la necesidad de verificación taxonómica.

## Riesgos y alcance

- La auditoría visual previa encontró que todavía puede haber árboles visibles sin máscara. Estas omisiones inducen falsos ejemplos de fondo y sesgan métricas. Este conjunto permite entrenar un **piloto técnico**, pero no permite declaraciones de precisión científica definitiva.
- Las imágenes válidas se eligieron conservando la división por bloques para una validación interna preliminar. No hay prueba ciega disponible aquí. No presentaremos AP/F1 de validación interna como generalización definitiva.
- El entrenamiento comparativo de Mask DINO y Mask R-CNN necesita **congelar el mismo dataset y la misma referencia** antes de la prueba final.
- Las variables de volumen, biomasa y carbono todavía requieren validación dasométrica independiente; el resultado de segmentación no autoriza cálculos volumétricos directamente.

## Pasos para usar

1. Sube `E2_PILOTO_COMBINADO_COCO.zip` a tu Google Drive, dentro de `MyDrive/UAV_Forest_AI_V2/`.
2. Abre `UAV_Forest_AI_V2_E2_MaskRCNN_Colab.ipynb` en Google Colab.
3. Activa GPU, ejecuta las celdas en orden, monta Drive cuando lo solicite.
4. Ejecuta primero el piloto combinado. El notebook guarda `best.pth`, `history.csv`, `resultados_val.json` y una gráfica de convergencia.
5. Guarda los registros y no reportes resultados de test porque ese conjunto todavía no se incluyó.
