# Verbose Boot

## Cos'è? O.o

Il verbose boot è un normalissimo boot, ma al posto di vedere la barra di caricamento classica vedrete l'output di quello che sta succedendo durante il caricamento di macOS, ecco un esempio:


<img src="http://www.applicando.com/wp-content/uploads/sites/15/2016/05/verbose.png" height="480" width="480">


### Come avvio in Verbose?

Semplicissimo, basta tenere premuto `Command+V` durante l'avvio.

### Come posso impostarlo di default?

Apri il terminale e digita `sudo nvram boot-args="-v"`

Per tornare come prima invece basterà usare `sudo nvram boot-args=""`


