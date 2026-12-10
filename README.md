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
| 3   | De: professor                                            | Marcar com a important                                    |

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


## Fase 2: comprovar l'accés

### 2.1 Accés IMAP i taula de paràmetres

[IMAP activat]

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/65807402-a921-4ced-9cc9-3751cab7a4c7" />


| Paràmetre    | Servidor d'entrada (IMAP)             | Servidor de sortida (SMTP)            |
| ------------ | ------------------------------------- | ------------------------------------- |
| Servidor     | imap.gmail.com                        | smtp.gmail.com                        |
| Port         | 993                                   | 465 (SSL) / 587 (STARTTLS)            |
| Seguretat    | SSL/TLS                               | SSL/TLS o STARTTLS                    |
| Usuari       | la teva adreça completa               | la teva adreça completa               |
| Autenticació | contrasenya / contrasenya d'aplicació | contrasenya / contrasenya d'aplicació |

### 2.2 Dues sessions: enviar d'un compte a l'altre

[Dues sessions i missatge enviat]
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5a10e5e3-05f2-447d-a339-f0af811f7009" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/22f238eb-156b-48d8-9fed-98553682e30d" />


### 2.4 Original del missatge: SPF, DKIM i DMARC

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/317d44ec-a49c-43d8-88ed-7269095b8550" />

- **SPF:** comprova que el servidor que envia el correu està autoritzat pel domini del remitent (llista d'IPs al DNS).
- **DKIM:** el missatge porta una signatura digital que demostra que no s'ha modificat i que ve del domini.
- **DMARC:** política del domini que diu què fer si falla SPF o DKIM (res, quarantena o rebutjar) i alinea el remitent visible amb els anteriors.

A l'original del meu missatge es veu: SPF = PASS (IP 209.85.220.41), DKIM = PASS (domini gmail.com), DMARC = PASS.

### 2.5 Llista de proves del correu (mínim 10 files)

| #   | Prova                                 | Resultat esperat                        | OK
| --- | ------------------------------------- | --------------------------------------- | ----------------- 
| 1   | Etiqueta «institut» creada i en verd  | Es veu verda                            | OK  
| 2   | Enviar correu amb «puig» a l'assumpte | Arriba amb etiqueta «institut»          | OK           
| 3   | Enviar correu amb «publicitat»        | Va a «promocions» i no a l'entrada      | OK
| 4   | Correu del professor                  | Marcat com a important                  | OK              
| 6   | Cinquè filtre                         | Fa l'acció configurada                  | OK             
| 7   | Resposta automàtica                   | L'altre compte rep «Estic de vacances!» | OK                
| 8   | Enviar d'un compte a l'altre          | El missatge arriba                      | OK                  
| 9   | Respondre al missatge                 | La resposta torna                       | OK                  
| 10  | IMAP actiu                            | Opció activada a la configuració        | OK                   
| 11  | Capçaleres                            | SPF, DKIM i DMARC visibles a l'original | OK                 

---

## Fase 3: el viatge

### 3.1 Ruta a Google Maps

**Destinació:** Portugal (Lisboa, Sintra, Coimbra i Oporto) · **Dies:** 7 (15 a 21 de març de 2027) · **Sortida i tornada:** Barcelona

**Enllaç a la ruta:** (https://maps.app.goo.gl/G5AScpnydUVqGyBL7)

[Ruta a Maps]

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/6e22cd31-ec8b-4094-8007-2edba974f9a6" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d52153ad-30b3-4999-9fee-62569c85ce2c" />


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

**Enllaç al full de càlcul:** https://docs.google.com/spreadsheets/d/17PrO0qkspKAfebbB0W6YLfe8hIMif5Y1j2_Refp7mLQ/edit?usp=sharing

[Pressupost]
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b482989c-43be-46b2-9d52-0baeef4479ef" />


[Fórmules i cel·la IF]

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b55d945f-2ccf-49ff-b94f-3360ee3b6a21" />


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

[Full compartit amb el professorat]

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4b404235-4634-4ba3-bea6-65b6cf2d67ef" />


### 3.3 Calendari `CALENDARI_ARTHUR_LABATE`

Inici: 15/03/2027 · Final: 21/03/2027. Un esdeveniment per dia amb lloc i activitats, més «Preparar la maleta» repetit 3 dies i amb final.

[Calendari creat]

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a9d1a03f-c88a-4f65-a0b9-2f1493985b83" />

[Vista de la setmana del viatge]

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/619c026d-958a-43da-82b4-5d192af3a3da" />

### 3.4 Prestacions

[Esdeveniment repetit amb final]

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/acfc5136-10c4-4c6f-91fd-b438e637e70b" />

[Convidat que respon]

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4ee4216d-f6ad-4811-8684-e9d47d7773d7" />

[Recordatori]

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/68d06d59-e4b5-4fee-ba2b-ad17762080df" />


### 3.5 Llista de tasques (reserves i dates límit)

[Llista de tasques]

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/765ccca8-6c4f-44a9-92a2-939dd0f79f5b" />


| Tasca                                             | Data límit |
| ------------------------------------------------- | ---------- |
| Reservar vols Barcelona-Lisboa i Oporto-Barcelona | 15/01/2027 |
| Reservar allotjament a Lisboa, Coimbra i Oporto   | 31/01/2027 |
| Contractar l'assegurança de viatge                | 15/02/2027 |
| Comprar entrades Palau da Pena i Livraria Lello   | 01/03/2027 |
---

## Fase 4: permisos i proves

### 4.1 Qui té accés

[Permisos del full]

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b773ad07-8357-403e-9cfb-4b3c44e2d492" />


[Permisos del calendari]

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/0e309b68-62e6-4050-8b3d-e49a30ee8940" />


### 4.3 Llista de proves del calendari (mínim 10 files)

| #   | Prova                                 | Resultat esperat                  | OK  
| --- | ------------------------------------- | --------------------------------- |----
| 1   | Calendari creat amb el nom correcte   | Apareix a la llista               | OK                
| 2   | Un esdeveniment per dia               | 7 esdeveniments visibles          | OK                
| 3   | Lloc i activitats a cada esdeveniment | Es veuen a la descripció          | OK                 
| 4   | Esdeveniment repetit amb final        | Es repeteix i s'atura a la data   | OK              
| 5   | Convidar un company                   | Rep la invitació                  | OK                 
| 6   | El convidat respon                    | Es veu la resposta                | OK                
| 7   | Recordatori                           | Surt l'avís a l'hora indicada     | OK                
| 8   | Llista de tasques                     | Reserves amb data límit           | OK                
| 9   | Permís del professorat al full        | Només veure                       | OK               
| 10  | Ruta de Maps                          | 7 dies i torna al punt de sortida | OK               

---

## Pregunta final

**Quina diferència hi ha entre compartir el full amb «qualsevol que tingui l'enllaç» i amb persones concretes, i quina he triat i per què?**
Que amb enllaç obert tothom hi accedeix sense identificar-se, mentre que amb persones concretes només hi entren comptes autoritzats.

Amb «qualsevol que tingui l'enllaç», qualsevol persona que obtingui l'URL pot obrir el full sense identificar-se; si l'enllaç es reenvia o es publica, no puc controlar qui el veu. Amb persones concretes, només hi accedeixen els comptes que he afegit i han d'iniciar sessió, de manera que puc saber qui hi té accés i retirar-lo. He triat **persones concretes** (el professorat, amb permís de **veure**) perquè és més segur i segueix el principi del mínim privilegi: només l'accés que cal i només per llegir.
