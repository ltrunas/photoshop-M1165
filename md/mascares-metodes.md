# Màscares: com fer-les, invertir-les i netejar-les

Ja saps que una màscara amaga sense esborrar (**blanc es veu, negre s'amaga**). Aquí veiem **de quantes maneres es crea**, com es **gira**, com es **neteja** i com fer que un efecte afecti **només una zona**.

## <img class="ic" src="svg/ic-mask.svg" alt=""> Maneres de crear una màscara

| Mode | Com | Què passa |
|---|---|---|
| **Des d'una selecció** | Fes la selecció i clica el botó **Añadir máscara de capa** (rectangle amb cercle) | La zona seleccionada **es veu** i la resta **s'amaga** |
| **Màscara en blanc** | Clica el botó sense cap selecció (o **Capa > Máscara de capa > Mostrar todo**) | Tot es veu; pintaràs de negre el que vulguis amagar |
| **Màscara en negre** | **Alt** (**Opción** a Mac) + clic al botó de màscara (o **Ocultar todo**) | Tot s'amaga; pintaràs de blanc el que vulguis mostrar |
| **Des d'una selecció, a l'inrevés** | **Capa > Máscara de capa > Ocultar selección** | La zona seleccionada **s'amaga** i la resta es veu |

**Quin triar?** Si és més fàcil seleccionar l'objecte, parteix de la selecció. Si has de pintar zones petites una a una, parteix d'una màscara **negra** i ves destapant amb blanc.

## <img class="ic" src="svg/ic-wrench.svg" alt=""> Invertir una màscara

Si la màscara ha quedat **al revés** (es veu el que volies amagar), no cal refer-la:

| Què vols fer | Com |
|---|---|
| **Invertir la màscara** | Clica la miniatura de la màscara i prem **Ctrl + I** (**Cmd + I** a Mac) |
| **Invertir la selecció** abans de crear la màscara | **Maj + Ctrl + I** (**Maj + Cmd + I**) |
| **Carregar** la màscara com a selecció | **Ctrl** (**Cmd**) + clic a la miniatura de la màscara |

Compte amb la diferència: **Ctrl + I** inverteix els **colors de la màscara** (blanc ↔ negre) i **Maj + Ctrl + I** inverteix una **selecció**.

## <img class="ic" src="svg/ic-brush.svg" alt=""> Netejar la màscara amb pinzells

Una selecció rarament queda perfecta. La màscara es **retoca amb el Pincel** (**B**), amb la **miniatura de la màscara** seleccionada:

- **Negre** amaga (treu restes, aureoles, taques) i **blanc** mostra (recupera el que s'ha amagat). **X** intercanvia els dos colors.
- **Dureza alta** per vores nítides (el cuir d'una sabata) i **dureza baixa** per transicions suaus.
- Baixa l'**Opacidad** del pinzell per fer **grisos** i que l'efecte es noti a mitges.
- Per les **vores fines** o els racons, fes **zoom** (**Ctrl + +**) i redueix la mida del pinzell amb **[** i **]**.
- Per **veure només la màscara** i comprovar que és neta: **Alt** (**Opción**) + clic a la miniatura. Les restes grises o les taques es veuen millor així.

**Criteri de qualitat:** una màscara ben polida **no deixa halos** de color a la vora ni taques a les zones que no toquen.

## <img class="ic" src="svg/ic-steps.svg" alt=""> Màscara de recorte: que l'efecte afecti només aquí

Una **capa d'ajust** (Tono/Saturación, Niveles, color sólido…) afecta **totes** les capes que té a sota. Si vols que **només** afecti la capa de sota, la **retalles** a aquella capa:

1. Col·loca la capa d'ajust **just a sobre** de la capa on ha d'actuar.
2. Prem **Ctrl + Alt + G** (**Cmd + Opción + G** a Mac), o clic dret sobre la capa d'ajust > **Crear máscara de recorte**.
3. Veuràs una **fletxeta** a la capa d'ajust: ara només es veu **dins de la màscara** de la capa de sota.

Així, si la capa de sota només té la màscara de les sabates, el canvi de color **no s'escampa** pel fons ni pels pantalons.

## <img class="ic" src="svg/ic-pin.svg" alt=""> Per recordar

- Una màscara es pot crear **des d'una selecció**, **en blanc** (tot visible) o **en negre** (tot amagat, amb **Alt** + clic).
- **Ctrl + I** inverteix la màscara; **Maj + Ctrl + I** inverteix una selecció.
- Es neteja amb el **Pincel**: **negre amaga, blanc mostra, X intercanvia**.
- **Alt** + clic a la miniatura per veure només la màscara.
- **Ctrl + Alt + G** retalla un ajust a la capa de sota.
