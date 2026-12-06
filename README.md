# P5.1 · Organitza un viatge amb Google

**Nom i cognoms:** Arthur Labate

**Mòdul:** 0228 Aplicacions Web · RA5

**Curs/Grup:** SMX1B

---

## Fase 1: el correu

### 1.1 Sis eines de Google

| Eina            | Propòsit                                         | Target                                          |
| --------------- | ------------------------------------------------ | ----------------------------------------------- |
| Gmail           | Correu electrònic al navegador                   | Qualsevol usuari, empreses i centres educatius  |
| Google Calendar | Agenda, esdeveniments, convidats i recordatoris  | Persones i equips que han d'organitzar el temps |
| Google Maps     | Mapes, rutes i llocs                             | Viatgers, conductors, negocis locals            |
| Google Drive    | Emmagatzematge i compartició de fitxers al núvol | Estudiants, professionals, equips               |
| Google Sheets   | Full de càlcul amb fórmules                      | Estudiants, administratius, analistes           |
| Google Docs     | Processador de textos col·laboratiu              | Estudiants, redactors, equips                   |



### 1.2 Diferència entre IMAP i POP3

POP3 descarrega els missatges al dispositiu i normalment els esborra del servidor, de manera que el correu queda només en un lloc. IMAP deixa els missatges al servidor i els dispositius només els mostren i els sincronitzen: carpetes, etiquetes i estat de lectura són iguals a tot arreu. IMAP és millor si uses més d'un dispositiu; POP3 pot servir per estalviar espai al servidor o treballar sense connexió. Gmail suporta tots dos, però IMAP és el recomanat.

### 1.3 Etiqueta «institut» en verd

[Etiqueta institut verda]
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/8236813a-5606-4f8c-9f0e-dd47cd0e4c22" />

### 1.4 Els cinc filtres
 [Llista de filtres]
 
 <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1c00b5a7-8b4d-4702-bde8-ddb563fc2742" />


| #   | Criteri                                                  | Acció                                                     |
| --- | -------------------------------------------------------- | --------------------------------------------------------- |
| 1   | Conté «puig»                                             | Aplica l'etiqueta «institut»                              |
| 2   | Conté «publicitat»                                       | Aplica l'etiqueta «promocions» i omet l'entrada (arxivar) |
| 3   | De: professor/a 1                                        | Marcar com a important                                    |
| 4   | De: professor/a 2                                        | Marcar com a important                                    |
| 5   | (completa amb el cinquè filtre que indiqui la guia G5.1) |                                                           |

[Filtre 1]

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/498b96d5-4870-4582-b49b-64ba2a082f8a" />


[Filtre 2]
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/580b7596-3fc8-495f-9113-ec96278cfca4" />


[Filtre professor]
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b1876488-0a2b-4869-b854-c9355dfbcb87" />


### 1.5 Resposta automàtica de vacances

Text: «Estic de vacances!»

[Resposta automàtica]
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/30cba65f-9a84-4bc7-adae-82319ed09a58" />


---

## Fase 2: comprovar l'accés

### 2.1 Accés IMAP i taula de paràmetres

![IMAP activat](capturas/fase2-01-imap-activat.png)

| Paràmetre    | Servidor d'entrada (IMAP)             | Servidor de sortida (SMTP)            |
| ------------ | ------------------------------------- | ------------------------------------- |
| Servidor     | imap.gmail.com                        | smtp.gmail.com                        |
| Port         | 993                                   | 465 (SSL) / 587 (STARTTLS)            |
| Seguretat    | SSL/TLS                               | SSL/TLS o STARTTLS                    |
| Usuari       | la teva adreça completa               | la teva adreça completa               |
| Autenticació | contrasenya / contrasenya d'aplicació | contrasenya / contrasenya d'aplicació |

### 2.2 Dues sessions: enviar d'un compte a l'altre

![Dues sessions i missatge enviat](capturas/fase2-02-dues-sessions-enviat.png)

![Missatge rebut amb l'etiqueta](capturas/fase2-03-rebut-etiqueta.png)

### 2.3 Resposta que torna

![Resposta rebuda](capturas/fase2-04-resposta.png)

### 2.4 Original del missatge: SPF, DKIM i DMARC

![Mostra l'original](capturas/fase2-05-original.png)

- **SPF:** comprova que el servidor que envia el correu està autoritzat pel domini del remitent (llista d'IPs al DNS).
- **DKIM:** el missatge porta una signatura digital que demostra que no s'ha modificat i que ve del domini.
- **DMARC:** política del domini que diu què fer si falla SPF o DKIM (res, quarantena o rebutjar) i alinea el remitent visible amb els anteriors.

A l'original del meu missatge es veu: SPF = ____ , DKIM = ____ , DMARC = ____ .

### 2.5 Llista de proves del correu (mínim 10 files)

| #   | Prova                                 | Resultat esperat                        | Resultat obtingut | OK  |
| --- | ------------------------------------- | --------------------------------------- | ----------------- | --- |
| 1   | Etiqueta «institut» creada i en verd  | Es veu verda                            |                   |     |
| 2   | Enviar correu amb «puig» a l'assumpte | Arriba amb etiqueta «institut»          |                   |     |
| 3   | Enviar correu amb «publicitat»        | Va a «promocions» i no a l'entrada      |                   |     |
| 4   | Correu del professor/a 1              | Marcat com a important                  |                   |     |
| 5   | Correu del professor/a 2              | Marcat com a important                  |                   |     |
| 6   | Cinquè filtre                         | Fa l'acció configurada                  |                   |     |
| 7   | Resposta automàtica                   | L'altre compte rep «Estic de vacances!» |                   |     |
| 8   | Enviar d'un compte a l'altre          | El missatge arriba                      |                   |     |
| 9   | Respondre al missatge                 | La resposta torna                       |                   |     |
| 10  | IMAP actiu                            | Opció activada a la configuració        |                   |     |
| 11  | Capçaleres                            | SPF, DKIM i DMARC visibles a l'original |                   |     |

---

## Fase 3: el viatge

### 3.1 Ruta a Google Maps

**Destinació:** Portugal (Lisboa, Sintra, Coimbra i Oporto) · **Dies:** 7 (15 a 21 de març de 2027) · **Sortida i tornada:** Barcelona

**Enllaç a la ruta:** https://maps.app.goo.gl/XXXXXXXX

![Ruta a Maps](capturas/fase3-01-ruta-maps.png)

| Dia | Origen → Destinació      | Transport        |
| --- | ------------------------ | ---------------- |
| 1   | Barcelona → Lisboa       | Avió             |
| 2   | Lisboa (Belém i Alfama)  | Tramvia / a peu  |
| 3   | Lisboa → Sintra → Lisboa | Tren de rodalies |
| 4   | Lisboa → Coimbra         | Tren             |
| 5   | Coimbra → Oporto         | Tren             |
| 6   | Oporto                   | A peu / metro    |
| 7   | Oporto → Barcelona       | Avió             |

### 3.2 Pressupost (1.500 €)

**Enllaç al full de càlcul:** https://docs.google.com/spreadsheets/d/XXXXXXXX

![Pressupost](capturas/fase3-02-pressupost.png)

![Fórmules i cel·la IF](capturas/fase3-03-formules-if.png)

**La funció IF:** té tres parts: una condició, què passa si és certa i què passa si no. Al pressupost serveix per saber si em passo de 1.500 €:

```
=IF(F8<=1500; "Dins del pressupost"; "T'has passat")
```

El total és a la cel·la F8: 972 €, de manera que el resultat és «Dins del pressupost». En català el separador és el punt i coma.

| Categoria   | Import    |
| ----------- | --------- |
| Transport   | 227 €     |
| Allotjament | 410 €     |
| Menjar      | 245 €     |
| Activitats  | 90 €      |
| **Total**   | **972 €** |

![Full compartit amb el professorat](capturas/fase3-04-full-compartit.png)

### 3.3 Calendari `CALENDARI_ARTHUR_LABATE`

Inici: 15/03/2027 · Final: 21/03/2027. Un esdeveniment per dia amb lloc i activitats, més «Preparar la maleta» repetit 3 dies i amb final.

![Calendari creat](capturas/fase3-05-calendari-creat.png)

![Vista de la setmana del viatge](capturas/fase3-06-calendari-setmana.png)

![Esdeveniment amb lloc i activitats](capturas/fase3-07-esdeveniment-detall.png)

### 3.4 Prestacions

![Esdeveniment repetit amb final](capturas/fase3-08-repeticio.png)

![Convidat que respon](capturas/fase3-09-convidat.png)

![Recordatori](capturas/fase3-10-recordatori.png)

### 3.5 Llista de tasques (reserves i dates límit)

![Llista de tasques](capturas/fase3-11-tasques.png)

| Tasca                                             | Data límit |
| ------------------------------------------------- | ---------- |
| Reservar vols Barcelona-Lisboa i Oporto-Barcelona | 15/01/2027 |
| Reservar allotjament a Lisboa, Coimbra i Oporto   | 31/01/2027 |
| Contractar l'assegurança de viatge                | 15/02/2027 |
| Comprar entrades Palau da Pena i Livraria Lello   | 01/03/2027 |

### 3.6 Calendari compartit amb un company

![Compartit amb permís de veure tots els detalls](capturas/fase3-12-calendari-compartit.png)

![El calendari vist des del compte del company](capturas/fase3-13-calendari-vist-company.png)

---

## Fase 4: permisos i proves

### 4.1 Qui té accés

![Permisos del full](capturas/fase4-01-permisos-full.png)

![Permisos del calendari](capturas/fase4-02-permisos-calendari.png)

### 4.2 Verificació en dues passes

![Verificació en dues passes activa](capturas/fase4-03-dues-passes.png)

### 4.3 Llista de proves del calendari (mínim 10 files)

| #   | Prova                                 | Resultat esperat                  | Resultat obtingut | OK  |
| --- | ------------------------------------- | --------------------------------- | ----------------- | --- |
| 1   | Calendari creat amb el nom correcte   | Apareix a la llista               |                   |     |
| 2   | Un esdeveniment per dia               | 7 esdeveniments visibles          |                   |     |
| 3   | Lloc i activitats a cada esdeveniment | Es veuen a la descripció          |                   |     |
| 4   | Esdeveniment repetit amb final        | Es repeteix i s'atura a la data   |                   |     |
| 5   | Convidar un company                   | Rep la invitació                  |                   |     |
| 6   | El convidat respon                    | Es veu la resposta                |                   |     |
| 7   | Recordatori                           | Surt l'avís a l'hora indicada     |                   |     |
| 8   | Llista de tasques                     | Reserves amb data límit           |                   |     |
| 9   | Permís del company al calendari       | Veu tots els detalls              |                   |     |
| 10  | Permís del professorat al full        | Només veure                       |                   |     |
| 11  | Ruta de Maps                          | 7 dies i torna al punt de sortida |                   |     |

---

## Pregunta final

**Quina diferència hi ha entre compartir el full amb «qualsevol que tingui l'enllaç» i amb persones concretes, i quina he triat i per què?**

Amb «qualsevol que tingui l'enllaç», qualsevol persona que obtingui l'URL pot obrir el full sense identificar-se; si l'enllaç es reenvia o es publica, no puc controlar qui el veu. Amb persones concretes, només hi accedeixen els comptes que he afegit i han d'iniciar sessió, de manera que puc saber qui hi té accés i retirar-lo. He triat **persones concretes** (el professorat, amb permís de **veure**) perquè és més segur i segueix el principi del mínim privilegi: només l'accés que cal i només per llegir.

---

## Pujar nota (opcional)

- [ ] Escape room al full de càlcul (mínim 5 proves, mostra «HAS GUANYAT!»)
- [ ] Itinerari en HTML a GitHub Pages (amb taula de pressupost i imatges)


### 1.4 Els cinc filtres

![Llista de filtres](capturas/fase1-02-filtres-llista.png)

| #   | Criteri                                                  | Acció                                                     |
| --- | -------------------------------------------------------- | --------------------------------------------------------- |
| 1   | Conté «puig»                                             | Aplica l'etiqueta «institut»                              |
| 2   | Conté «publicitat»                                       | Aplica l'etiqueta «promocions» i omet l'entrada (arxivar) |
| 3   | De: professor/a 1                                        | Marcar com a important                                    |
| 4   | De: professor/a 2                                        | Marcar com a important                                    |
| 5   | (completa amb el cinquè filtre que indiqui la guia G5.1) |                                                           |

![Filtre 1](capturas/fase1-03-filtre-puig.png)

![Filtre 2](capturas/fase1-04-filtre-publicitat.png)

![Filtres professors](capturas/fase1-05-filtres-professors.png)

### 1.5 Resposta automàtica de vacances

Text: «Estic de vacances!»

![Resposta automàtica](capturas/fase1-06-vacances.png)

---

## Fase 2: comprovar l'accés

### 2.1 Accés IMAP i taula de paràmetres

![IMAP activat](capturas/fase2-01-imap-activat.png)

| Paràmetre    | Servidor d'entrada (IMAP)             | Servidor de sortida (SMTP)            |
| ------------ | ------------------------------------- | ------------------------------------- |
| Servidor     | imap.gmail.com                        | smtp.gmail.com                        |
| Port         | 993                                   | 465 (SSL) / 587 (STARTTLS)            |
| Seguretat    | SSL/TLS                               | SSL/TLS o STARTTLS                    |
| Usuari       | la teva adreça completa               | la teva adreça completa               |
| Autenticació | contrasenya / contrasenya d'aplicació | contrasenya / contrasenya d'aplicació |

### 2.2 Dues sessions: enviar d'un compte a l'altre

![Dues sessions i missatge enviat](capturas/fase2-02-dues-sessions-enviat.png)

![Missatge rebut amb l'etiqueta](capturas/fase2-03-rebut-etiqueta.png)

### 2.3 Resposta que torna

![Resposta rebuda](capturas/fase2-04-resposta.png)

### 2.4 Original del missatge: SPF, DKIM i DMARC

![Mostra l'original](capturas/fase2-05-original.png)

- **SPF:** comprova que el servidor que envia el correu està autoritzat pel domini del remitent (llista d'IPs al DNS).
- **DKIM:** el missatge porta una signatura digital que demostra que no s'ha modificat i que ve del domini.
- **DMARC:** política del domini que diu què fer si falla SPF o DKIM (res, quarantena o rebutjar) i alinea el remitent visible amb els anteriors.

A l'original del meu missatge es veu: SPF = ____ , DKIM = ____ , DMARC = ____ .

### 2.5 Llista de proves del correu (mínim 10 files)

| #   | Prova                                 | Resultat esperat                        | Resultat obtingut | OK  |
| --- | ------------------------------------- | --------------------------------------- | ----------------- | --- |
| 1   | Etiqueta «institut» creada i en verd  | Es veu verda                            |                   |     |
| 2   | Enviar correu amb «puig» a l'assumpte | Arriba amb etiqueta «institut»          |                   |     |
| 3   | Enviar correu amb «publicitat»        | Va a «promocions» i no a l'entrada      |                   |     |
| 4   | Correu del professor/a 1              | Marcat com a important                  |                   |     |
| 5   | Correu del professor/a 2              | Marcat com a important                  |                   |     |
| 6   | Cinquè filtre                         | Fa l'acció configurada                  |                   |     |
| 7   | Resposta automàtica                   | L'altre compte rep «Estic de vacances!» |                   |     |
| 8   | Enviar d'un compte a l'altre          | El missatge arriba                      |                   |     |
| 9   | Respondre al missatge                 | La resposta torna                       |                   |     |
| 10  | IMAP actiu                            | Opció activada a la configuració        |                   |     |
| 11  | Capçaleres                            | SPF, DKIM i DMARC visibles a l'original |                   |     |

---

## Fase 3: el viatge

### 3.1 Ruta a Google Maps

**Destinació:** Portugal (Lisboa, Sintra, Coimbra i Oporto) · **Dies:** 7 (15 a 21 de març de 2027) · **Sortida i tornada:** Barcelona

**Enllaç a la ruta:** https://maps.app.goo.gl/XXXXXXXX

![Ruta a Maps](capturas/fase3-01-ruta-maps.png)

| Dia | Origen → Destinació      | Transport        |
| --- | ------------------------ | ---------------- |
| 1   | Barcelona → Lisboa       | Avió             |
| 2   | Lisboa (Belém i Alfama)  | Tramvia / a peu  |
| 3   | Lisboa → Sintra → Lisboa | Tren de rodalies |
| 4   | Lisboa → Coimbra         | Tren             |
| 5   | Coimbra → Oporto         | Tren             |
| 6   | Oporto                   | A peu / metro    |
| 7   | Oporto → Barcelona       | Avió             |

### 3.2 Pressupost (1.500 €)

**Enllaç al full de càlcul:** https://docs.google.com/spreadsheets/d/XXXXXXXX

![Pressupost](capturas/fase3-02-pressupost.png)

![Fórmules i cel·la IF](capturas/fase3-03-formules-if.png)

**La funció IF:** té tres parts: una condició, què passa si és certa i què passa si no. Al pressupost serveix per saber si em passo de 1.500 €:

```
=IF(F8<=1500; "Dins del pressupost"; "T'has passat")
```

El total és a la cel·la F8: 972 €, de manera que el resultat és «Dins del pressupost». En català el separador és el punt i coma.

| Categoria   | Import    |
| ----------- | --------- |
| Transport   | 227 €     |
| Allotjament | 410 €     |
| Menjar      | 245 €     |
| Activitats  | 90 €      |
| **Total**   | **972 €** |

![Full compartit amb el professorat](capturas/fase3-04-full-compartit.png)

### 3.3 Calendari `CALENDARI_ARTHUR_LABATE`

Inici: 15/03/2027 · Final: 21/03/2027. Un esdeveniment per dia amb lloc i activitats, més «Preparar la maleta» repetit 3 dies i amb final.

![Calendari creat](capturas/fase3-05-calendari-creat.png)

![Vista de la setmana del viatge](capturas/fase3-06-calendari-setmana.png)

![Esdeveniment amb lloc i activitats](capturas/fase3-07-esdeveniment-detall.png)

### 3.4 Prestacions

![Esdeveniment repetit amb final](capturas/fase3-08-repeticio.png)

![Convidat que respon](capturas/fase3-09-convidat.png)

![Recordatori](capturas/fase3-10-recordatori.png)

### 3.5 Llista de tasques (reserves i dates límit)

![Llista de tasques](capturas/fase3-11-tasques.png)

| Tasca                                             | Data límit |
| ------------------------------------------------- | ---------- |
| Reservar vols Barcelona-Lisboa i Oporto-Barcelona | 15/01/2027 |
| Reservar allotjament a Lisboa, Coimbra i Oporto   | 31/01/2027 |
| Contractar l'assegurança de viatge                | 15/02/2027 |
| Comprar entrades Palau da Pena i Livraria Lello   | 01/03/2027 |

### 3.6 Calendari compartit amb un company

![Compartit amb permís de veure tots els detalls](capturas/fase3-12-calendari-compartit.png)

![El calendari vist des del compte del company](capturas/fase3-13-calendari-vist-company.png)

---

## Fase 4: permisos i proves

### 4.1 Qui té accés

![Permisos del full](capturas/fase4-01-permisos-full.png)

![Permisos del calendari](capturas/fase4-02-permisos-calendari.png)

### 4.2 Verificació en dues passes

![Verificació en dues passes activa](capturas/fase4-03-dues-passes.png)

### 4.3 Llista de proves del calendari (mínim 10 files)

| #   | Prova                                 | Resultat esperat                  | Resultat obtingut | OK  |
| --- | ------------------------------------- | --------------------------------- | ----------------- | --- |
| 1   | Calendari creat amb el nom correcte   | Apareix a la llista               |                   |     |
| 2   | Un esdeveniment per dia               | 7 esdeveniments visibles          |                   |     |
| 3   | Lloc i activitats a cada esdeveniment | Es veuen a la descripció          |                   |     |
| 4   | Esdeveniment repetit amb final        | Es repeteix i s'atura a la data   |                   |     |
| 5   | Convidar un company                   | Rep la invitació                  |                   |     |
| 6   | El convidat respon                    | Es veu la resposta                |                   |     |
| 7   | Recordatori                           | Surt l'avís a l'hora indicada     |                   |     |
| 8   | Llista de tasques                     | Reserves amb data límit           |                   |     |
| 9   | Permís del company al calendari       | Veu tots els detalls              |                   |     |
| 10  | Permís del professorat al full        | Només veure                       |                   |     |
| 11  | Ruta de Maps                          | 7 dies i torna al punt de sortida |                   |     |

---

## Pregunta final

**Quina diferència hi ha entre compartir el full amb «qualsevol que tingui l'enllaç» i amb persones concretes, i quina he triat i per què?**

Amb «qualsevol que tingui l'enllaç», qualsevol persona que obtingui l'URL pot obrir el full sense identificar-se; si l'enllaç es reenvia o es publica, no puc controlar qui el veu. Amb persones concretes, només hi accedeixen els comptes que he afegit i han d'iniciar sessió, de manera que puc saber qui hi té accés i retirar-lo. He triat **persones concretes** (el professorat, amb permís de **veure**) perquè és més segur i segueix el principi del mínim privilegi: només l'accés que cal i només per llegir.

---

## Pujar nota (opcional)

- [ ] Escape room al full de càlcul (mínim 5 proves, mostra «HAS GUANYAT!»)
- [ ] Itinerari en HTML a GitHub Pages (amb taula de pressupost i imatges)
