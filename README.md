# daRosa - Simulador de Piscina

Simulação interativa de fluxo de água, calor e consumo de energia em uma piscina ao longo de 24 horas (22h às 22h), comparando quatro situações noturnas: com ou sem lona, com ou sem aquecedor e circulação.

Abra `index.html` no navegador ou acesse a versão publicada no GitHub Pages.

## O modelo

- Corte longitudinal 2D (Boussinesq) de uma piscina com parte maior de 20 m × 4 m × 1 m, ligada por uma passagem rasa (1 m × 0,3 m) a uma parte menor de 6 m.
- Perdas por evaporação, convecção e radiação; lona na parte maior; ganho solar e variação da temperatura do ar durante o dia.
- Bomba de calor com termostato, retornos e ralos configuráveis, e estimativa de consumo elétrico e custo.

É um modelo simplificado para comparar cenários. Não é um CFD 3D e não prevê décimos de grau nem a conta de luz exata.
