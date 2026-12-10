# Els modes de fusió

El **mode de fusió** (*blend mode*) decideix **com es barregen els colors d'una capa amb els de les capes de sota**. Es canvia al desplegable on posa **Normal**, a dalt a l'esquerra del panell **Capas**. A **Normal** la capa simplement tapa el que té a sota; amb un altre mode, els colors **es combinen** i apareix un resultat nou.

**Per què és tan útil?** Perquè pots canviar el to, la llum o l'ambient d'una foto **sense tocar-ne els píxels**: només cal posar una capa a sobre i triar el mode.

## <img class="ic" src="svg/ic-compass.svg" alt=""> Com es fa servir

1. Selecciona la capa que vols barrejar.
2. Obre el desplegable **Normal** del panell **Capas** i tria un mode.
3. Ajusta l'**Opacidad** (o el **Relleno**) per dosificar l'efecte.

**Truc:** amb l'eina **Mover** (**V**) activa, prem **Maj + +** o **Maj + −** per **passar d'un mode al següent** sense obrir el menú. Així veus ràpidament quin et va millor.

## <img class="ic" src="svg/ic-fog.svg" alt=""> Les famílies de modes

El desplegable agrupa els modes en famílies separades per una línia. No cal aprendre'ls tots: n'hi ha prou amb saber **què fa cada família**.

| Família | Modes | Què fa |
|---|---|---|
| **Normal** | **Normal**, **Disolver** | La capa tapa la de sota |
| **Enfosquir** | **Oscurecer**, **Multiplicar**, **Subexposición de color**, **Subexposición lineal** | El resultat és **més fosc**. El **blanc desapareix** |
| **Aclarir** | **Aclarar**, **Trama**, **Sobreexposición de color**, **Sobreexposición lineal (añadir)** | El resultat és **més clar**. El **negre desapareix** |
| **Contrast** | **Superponer**, **Luz suave**, **Luz intensa**, **Luz focal**, **Luz lineal**, **Mezcla definida** | **Augmenten el contrast**: aclareixen les llums i enfosqueixen les ombres |
| **Comparació** | **Diferencia**, **Exclusión**, **Restar**, **Dividir** | Treuen la **diferència** entre dues capes |
| **Components** | **Tono**, **Saturación**, **Color**, **Luminosidad** | Apliquen **només una part** del color de la capa |

## <img class="ic" src="svg/ic-bulb.svg" alt=""> Els que farem servir més

| Mode | Què fa | Per a què |
|---|---|---|
| **Multiplicar** | Enfosqueix; **el blanc desapareix** | **Ombres**, textures fosques sobre una foto |
| **Trama** | Aclareix; **el negre desapareix** | **Llums**, resplendors, flares |
| **Superponer** | Reforça el contrast i el color de la capa de sota | Donar **ambient** i to a una foto |
| **Luz suave** | Com Superponer, però **més suau** | Retocs finos de llum i color |
| **Diferencia** | Mostra on **dues capes són diferents** | **Comparar** dues versions d'una imatge |
| **Color** | Aplica **el color** de la capa i **conserva la llum** de la foto | **Canviar el color** d'un objecte |
| **Luminosidad** | Aplica **la llum** de la capa i conserva el color de la foto | Retocs de llum sense canviar el color |

### El blanc, el negre i el gris

Una manera fàcil de recordar-ho:

- Amb **Multiplicar**, el **blanc** no fa res i el **negre** es queda negre. Tot el que no és blanc **enfosqueix**.
- Amb **Trama**, passa al revés: el **negre** no fa res i el **blanc** es queda blanc. Tot el que no és negre **aclareix**.
- Amb **Superponer**, el **gris mitjà** no fa res: el que és més clar aclareix i el que és més fosc enfosqueix.

## <img class="ic" src="svg/ic-palette.svg" alt=""> Els modes a la PR5

Els fem servir a la segona part de la pràctica:

| On | Mode | Per què |
|---|---|---|
| **Les capes de color de les sabates** | **Color** | El color nou es veu, però es **conserven els reflexos i les ombres** del cuir |
| **Les ombres de les cames** | **Multiplicar** (**Opacidad** 23 %) | Només enfosqueix: afegeix ombra sense tapar la pell |

Compte: el mode **Color** respecta la **llum** de la foto. Si la sabata original és molt fosca, el color nou gairebé no es veu, i per això s'hi afegeix la capa **BIN** (blanc i negre) a sota.

## <img class="ic" src="svg/ic-pin.svg" alt=""> Per recordar

- El **mode de fusió** és com es barregen els colors d'una capa amb els de sota. Es canvia al desplegable **Normal**.
- **Multiplicar** enfosqueix (el blanc desapareix) i **Trama** aclareix (el negre desapareix).
- **Superponer** i **Luz suave** donen contrast i ambient.
- **Color** canvia el color i **conserva la llum**; **Luminosidad** fa el contrari.
- Amb **Mover** actiu, **Maj + +** i **Maj + −** canvien de mode sense obrir el menú.
- No cal aprendre'ls tots: **prova'ls i mira el resultat**.
