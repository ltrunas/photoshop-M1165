# PR5, segona part: ordenar el projecte i canviar el color

A la segona part de la PR5 tornem a la foto de producte, però amb un objectiu nou: que el fitxer quedi **ordenat**, de manera que es pugui **canviar un color sense tocar la resta**.

![La foto original: sabates vermelles, pantalons grisos i fons blau](img/pr5-foto-original.png)

*La foto de partida: sabates vermelles, pantalons grisos i fons blau.*

## <img class="ic" src="svg/ic-steps.svg" alt=""> El mètode: el mateix per a cada zona

Es repeteix **quatre vegades** (sabates, sola i cordons, pantalons i fons):

| Pas | Què fas |
|---|---|
| **1. Duplica** | Duplica la imatge base amb **Ctrl + J** i posa-li un nom clar (per exemple **Mask pantalons**) |
| **2. Màscara** | Selecciona la zona i clica el botó de màscara |
| **3. Ajust retallat** | Afegeix l'ajust a sobre i **retalla'l** amb **Ctrl + Alt + G** |
| **4. Carpeta** | Posa tota la zona dins una **carpeta** (**Ctrl + G**) amb nom |

Cada zona és **una còpia de la foto amb la seva màscara**, i els ajustos hi van a sobre, **retallats** a aquella còpia. Així cada canvi **només afecta la seva zona**.

**Si la selecció no queda bé, no la refacis:** retoca la màscara amb el Pincel (negre amaga, blanc mostra).

## <img class="ic" src="svg/ic-steps.svg" alt=""> Ordenar el projecte amb carpetes

Un PSD ordenat s'entén d'una ullada. L'**ordre de les carpetes** és el mateix en tot el projecte, de dalt a baix:

1. **Canvi color sabates**
2. **Base sabates**
3. **Canvi pantalons**
4. **Canvi fons** (amb **Ombres cames**)
5. **Imatge base**, al final

![Panell Capas amb les cinc carpetes tancades i la imatge base al final](img/pr5-carpetes.png)

I així queda **tot desplegat**. Fixa't en què hi ha dins de cada carpeta: a sota la còpia amb la màscara i a sobre els ajustos amb la fletxeta de **retall**.

![Estructura completa: Canvi color sabates (color blau marí, color verd, color mostassa, BIN, Mask vermell), Base sabates (BIN, Mask sola i cordons), Canvi pantalons (Tono/saturació, màscara dels pantalons), Canvi fons (Ombres cames, Mask cames, Canvi color, Mask fons) i Imatge base](img/pr5-estructura-capes.png)

| Carpeta | De baix a dalt |
|---|---|
| **Canvi color sabates** | **Mask vermell** (cuir), **BIN** i les tres capes de color (mostassa, verd, blau marí) |
| **Base sabates** | **Mask sola i cordons** i la seva capa **BIN** |
| **Canvi pantalons** | Còpia amb la màscara dels pantalons i **Tono/saturación** retallada |
| **Canvi fons** | **Mask fons** + **Canvi color**, i la carpeta **Ombres cames** (**Mask cames** + capa **Ombres**) |

Dins de cada carpeta: **a sota** la còpia amb la màscara (**Mask…**) i **a sobre** els ajustos retallats. Posa **noms clars** a totes les capes i carpetes; et simplificaran la vida quan hagis de canviar un color.

## <img class="ic" src="svg/ic-palette.svg" alt=""> Tipus de canvi de color

No tots els canvis es fan igual. Segons el que necessitis:

| Tipus | Quan el fas servir |
|---|---|
| **Color sólido en mode Color** | Quan et donen un **codi hexadecimal** exacte |
| **Tono/Saturación** | Per canviar un to **a ull** de manera ràpida (pantalons) |
| **Mapa de degradado** de tres punts | Quan el color sòlid **no s'assembla al codi** (la mostassa) |
| **Niveles / Curvas** retallats | Per afinar la llum i que el color quedi com el codi |

La mostassa és un **Mapa de degradado**: es crea amb l'**Editor de degradados**, amb tres punts (ombra, to mitjà i llum).

![Editor de degradados amb un degradat de mostassa fosca a mostassa clara, amb tres detencions](img/pr5-editor-degradat.png)

Totes les capes de color de les sabates estan en **mode Color** i **només una és visible alhora**, per poder exportar cada variant.

![Variant verda: a Canvi color sabates només té l'ull obert la capa color verd; el blau marí i la mostassa estan amagats](img/pr5-variant-verd.png)

A l'exemple, només l'**ull** de **color verd** és obert: així la sabata surt verda. Per canviar de variant, **amaga** aquest color i **mostra** un altre.

![Variant blau marí: només té l'ull obert la capa color blau marí](img/pr5-variant-blau.png)

I aquí la variant **blau marí**: s'ha amagat el verd i s'ha mostrat el blau.

![Variant mostassa: només té l'ull obert la capa color mostassa, que és un Mapa de degradado](img/pr5-variant-mostassa.png)

I la variant **mostassa**. Recorda que aquesta capa és un **Mapa de degradado** de tres punts (ombra, to mitjà i llum) i no un color sòlid.

### La capa de blanc i negre (BIN)

Quan es canvia el color d'un objecte que **ja en té**, el color nou **se suma** al que hi havia i el resultat es barreja. Per evitar-ho, a sota dels colors s'hi posa una capa d'ajust **Blanco y negro**, anomenada **BIN**, retallada a la còpia amb màscara. N'hi ha una a **cada zona de les sabates**: la del cuir (a **Canvi color sabates**) i la de la sola i els cordons (a **Base sabates**).

Fixa't que és com **pintar una paret**: abans de la pintura final, s'hi dona una capa d'**imprimació** perquè el color antic no es noti. La capa **BIN** fa de **base neutra**: treu el color original i deixa només la **llum i les ombres**. Els colors que hi poses al damunt (en **mode Color**) s'hi aplicaran de manera neta, sense barrejar-se amb el vermell original.

![Panell Propiedades de la capa Blanco y negro (BIN) amb els sis colors (rojos, amarillos, verdes, cianes, azules i magentas)](img/pr5-bin-propietats.png)

La capa **BIN** és una capa d'ajust **Blanco y negro**. Al panell **Propiedades** pots retocar cada color per aclarir o enfosquir la zona abans de posar-hi el color nou.

## <img class="ic" src="svg/ic-palette.svg" alt=""> Els pantalons: Tono/Saturación amb Colorear

Els pantalons han de quedar del **blau marí** de la marca (#1F3A5F). A la carpeta **Canvi pantalons**, la còpia amb la màscara dels pantalons porta a sobre una capa d'ajust **Tono/Saturación**, **retallada**, amb **Colorear** marcat:

![Panell Propiedades de Tono/saturación amb Colorear marcat: Tono 211, Saturación 67 i Luminosidad −48](img/pr5-tono-pantalons.png)

| Control | Valor |
|---|---|
| **Colorear** | Marcat |
| **Tono** | 211 |
| **Saturación** | 67 |
| **Luminosidad** | −48 |

Són valors **orientatius**: comprova el resultat amb el **Cuentagotas** (**I**) i afina a ull, perquè depenen de la llum de la foto. Recorda que aquest mètode **no té camp hex**, així que el to només s'hi acosta.

## <img class="ic" src="svg/ic-mountain.svg" alt=""> El fons i les ombres: deixar que el fons «contagiï» les cames

Dins de **Canvi fons** hi ha **Mask fons** (còpia amb la màscara del fons) i, a sobre, la capa d'ajust **Canvi color** **retallada**, que posa el fons en un gris o un beige neutre. A la captura, l'ajust **Color e intensidad** amb la temperatura, el matís, la intensitat i la saturació retocats (valors orientatius: cada foto demana els seus).

![El resultat amb el fons canviat, i el panell Capas amb Canvi fons obert: Ombres cames, Mask cames, Canvi color i Mask fons](img/pr5-fons-ombres.png)

Quan canvies el fons, les cames han d'agafar una mica del color nou:

1. Dins la carpeta **Ombres cames**, crea una **capa buida** retallada a la còpia de les cames.
2. Posa-la en **Modo Multiplicar** i **Opacidad 23 %**.
3. Amb el **Cuentagotas** (**I**) agafa el **color del fons** i pinta **dins de les cames**.

## <img class="ic" src="svg/ic-pin.svg" alt=""> Per recordar

- El mateix mètode per a cada zona: **duplica, màscara, ajust retallat, carpeta**.
- Ordre fix de carpetes, **noms clars** i imatge base al final.
- **BIN** = capa de blanc i negre com a **imprimació**: neutralitza el color original.
- El **Mapa de degradado** de tres punts (ombra, to mitjà, llum) conserva els reflexos.
- Les ombres: capa buida retallada en **Multiplicar** al 23 % amb el color del fons.
