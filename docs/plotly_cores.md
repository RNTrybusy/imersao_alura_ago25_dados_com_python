## Cores do Plotly
Você pode usar qualquer um dos seguintes nomes como valores de string para definir argumentos contínuos_color_scale ou escala de cores. Essas strings são insensíveis a minúsculas e você pode anexar `_r` a eles para reverter a ordem da escala de cores.

```
aggrnyl     agsunset    blackbody   bluered     blues       blugrn      bluyl       brwnyl
bugn        bupu        burg        burgyl      cividis     darkmint    electric    emrld
gnbu        greens      greys       hot         inferno     jet         magenta     magma
mint        orrd        oranges     oryel       peach       pinkyl      plasma      plotly3
pubu        pubugn      purd        purp        purples     purpor      rainbow     rdbu
rdpu        redor       reds        sunset      sunsetdark  teal        tealgrn     turbo
viridis     ylgn        ylgnbu      ylorbr      ylorrd      algae       amp         deep
dense       gray        haline      ice         matter      solar       speed       tempo
thermal     turbid      armyrose    brbg        earth       fall        geyser      prgn
piyg        picnic      portland    puor        rdgy        rdylbu      rdylgn      spectral
tealrose    temps       tropic      balance     curl        delta       oxy         edge
hsv         icefire     phase       twilight    mrybm       mygbm
```

### Parâmetro usado `colors.sequential.nomeDaCor`:
```python
import plotly.express as px

print(px.colors.sequential.Viridis)
```
#### Resultado: 
Resultado é imprimido no console a lista de cores:
```
['#440154', '#482878', '#3e4989', '#31688e', '#26828e', '#1f9e89', '#35b779', '#6ece58', '#b5de2b', '#fde725']
```