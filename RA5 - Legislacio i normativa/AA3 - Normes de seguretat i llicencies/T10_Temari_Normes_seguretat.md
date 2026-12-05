# RA5 · AA3 — Normes de seguretat, correu electrònic i llicències

*SGSI, ISO/IEC 27001, ENS i NIS2; seguretat del correu electrònic; llicències de programari.*

## 1. Introducció: lleis i normes

A les AA1 i AA2 hem vist **lleis** (RGPD, LOPD-GDD, LSSI): són obligatòries i el seu incompliment comporta sancions. Però la seguretat de la informació també es regeix per **normes** (estàndards): documents elaborats per organismes de normalització que recullen les bones pràctiques acordades per experts.

| | Legislació | Normes tècniques (estàndards) |
|---|---|---|
| **Qui la fa** | Parlaments i governs (UE, estat, comunitats) | Organismes de normalització (ISO, IEC, UNE) |
| **Obligatòria?** | Sí, per a qui entra en el seu àmbit | No, és voluntària (tret que una llei o un contracte l'exigeixin) |
| **Exemples** | RGPD, LOPD-GDD, LSSI, Esquema Nacional de Seguretat, Directiva NIS2 | ISO/IEC 27001, ISO/IEC 27002, ISO 22301 |
| **Com es demostra** | Complint-la (inspeccions, sancions) | Amb una certificació d'una entitat acreditada |

> ⚠️ L'Esquema Nacional de Seguretat sembla una norma tècnica pel seu contingut, però és un **reial decret**: per al sector públic és obligatori.

## 2. El sistema de gestió de seguretat de la informació (SGSI)

Un **SGSI** és el conjunt de polítiques, procediments, recursos i controls que una organització aplica de manera sistemàtica per protegir la seva informació. L'objectiu és preservar les tres propietats que ja vam veure a la RA1:

- **Confidencialitat:** només hi accedeix qui està autoritzat.
- **Integritat:** la informació és exacta i no s'ha alterat sense autorització.
- **Disponibilitat:** és accessible quan es necessita.

Un SGSI no és un projecte que s'acaba, sinó un procés de **millora contínua** que segueix el **cicle PDCA** (o cicle de Deming):

| Fase | Què es fa |
|---|---|
| **Planificar** (*Plan*) | Definir l'abast i la política de seguretat, fer l'**anàlisi de riscos** (actius, amenaces, vulnerabilitats, impacte) i triar els controls. |
| **Fer** (*Do*) | Implantar els controls i formar el personal. |
| **Verificar** (*Check*) | Revisar i auditar si els controls funcionen (indicadors, auditories internes). |
| **Actuar** (*Act*) | Corregir el que no funciona i tornar a començar el cicle. |

![Cicle PDCA](media/cicle_pdca.png)

*El cicle PDCA: el SGSI és un procés de millora contínua.*

## 3. La família de normes ISO/IEC 27000

Les normes de la sèrie **ISO/IEC 27000**, publicades per l'ISO i la IEC (a Espanya, adoptades per l'UNE), són la referència internacional en seguretat de la informació:

- **ISO/IEC 27000:** vocabulari i visió general de la família.
- **ISO/IEC 27001:** **requisits** que ha de complir un SGSI. És l'única de la família **certificable**: una entitat acreditada audita l'organització i, si compleix, n'emet el certificat (vàlid 3 anys, amb auditories de seguiment anuals).
- **ISO/IEC 27002:** **guia de bones pràctiques** que explica com aplicar cadascun dels controls. No és certificable.
- **ISO/IEC 27005:** gestió dels riscos de seguretat de la informació.
- **ISO/IEC 27701:** extensió per a la privacitat, útil per demostrar el compliment del RGPD.

La versió vigent de la ISO/IEC 27001 és de **2022**. El seu annex A recull **93 controls** agrupats en quatre temes:

| Tema | Controls | Exemples |
|---|---|---|
| **Organitzatius** | 37 | Política de seguretat, inventari d'actius, gestió d'incidents, ús acceptable de la informació |
| **De persones** | 8 | Formació i conscienciació, acords de confidencialitat, teletreball |
| **Físics** | 14 | Perímetres i control d'accés físic, protecció d'equips, destrucció segura de suports |
| **Tecnològics** | 34 | Control d'accés lògic, protecció contra el malware, còpies de seguretat, xifratge, registre d'esdeveniments |

> 💡 Molts d'aquests controls ja els hem treballat al mòdul: SAI i seguretat física (RA1), còpies de seguretat (RA2), malware i criptografia (RA3) o tallafocs (RA4). La ISO/IEC 27001 els organitza dins d'un sistema de gestió.

## 4. L'Esquema Nacional de Seguretat (ENS)

L'**ENS** està regulat pel **Reial decret 311/2022** i és **obligatori per a tot el sector públic** (administracions, ajuntaments, universitats, centres educatius públics...) i també per a les **empreses que els presten serveis** o els proporcionen solucions tecnològiques.

- **Categories dels sistemes:** segons l'impacte que tindria un incident, cada sistema es classifica en categoria **BÀSICA**, **MITJANA** o **ALTA**. Com més alta, més mesures cal aplicar.
- **Mesures de seguretat:** s'organitzen en tres grups: marc organitzatiu (política i normativa), marc operacional (planificació, control d'accés, explotació, monitoratge) i mesures de protecció. Entre aquestes hi ha una mesura específica de **protecció del correu electrònic**.
- **Conformitat:** els sistemes de categoria MITJANA o ALTA han de superar una auditoria de certificació; els de categoria BÀSICA poden fer una autoavaluació.
- **Qui hi dona suport:** el **Centre Criptològic Nacional (CCN)** i el seu equip de resposta a incidents, el **CCN-CERT**, publiquen les guies CCN-STIC per aplicar l'ENS.

> 📌 Si una empresa com Puig Castellar Tech manté els servidors d'un ajuntament, ha de complir l'ENS per a aquest servei i pot haver d'acreditar-ho amb un certificat de conformitat.

## 5. La Directiva NIS2

La **Directiva (UE) 2022/2555 (NIS2)** fixa un nivell comú de ciberseguretat a tota la UE. S'aplica a les entitats mitjanes i grans de sectors crítics (energia, transport, banca, salut, aigua, infraestructura digital, administració pública...) i d'altres sectors importants (serveis postals, gestió de residus, indústria, proveïdors digitals...), que es classifiquen com a **entitats essencials** o **importants**.

- **Gestió de riscos:** han d'aplicar mesures de seguretat (anàlisi de riscos, gestió d'incidents, continuïtat de negoci, seguretat de la cadena de subministrament, xifratge, autenticació multifactor...).
- **Responsabilitat de la direcció:** els òrgans de direcció han d'aprovar aquestes mesures i en poden respondre personalment.
- **Notificació d'incidents significatius:** una **alerta primerenca** en un màxim de **24 hores**, una **notificació** en **72 hores** i un **informe final** en el termini d'**1 mes**.
- **Sancions:** fins a 10 milions d'euros o el 2% de la facturació mundial per a les entitats essencials, i fins a 7 milions o l'1,4% per a les importants.

> ⚠️ Com que és una directiva, cada estat l'ha de transposar. A Espanya, el Govern va aprovar el gener de 2025 l'avantprojecte de **Llei de coordinació i governança de la ciberseguretat**, però a finals de 2026 encara no s'havia publicat al BOE. Mentrestant continua vigent la normativa anterior (Reial decret llei 12/2018).

## 6. Seguretat del correu electrònic

El correu electrònic és una de les eines més utilitzades a les empreses i també una de les principals vies d'atac: la majoria d'atacs de **phishing** i de **ransomware** comencen amb un correu (RA4). Per això les normes i les lleis hi dediquen una atenció especial.

### 6.1. El problema: el correu no es va dissenyar per ser segur

El protocol **SMTP** és dels anys vuitanta i no comprova qui envia un missatge: qualsevol pot escriure un remitent fals (**spoofing**). A més, per defecte els missatges viatgen sense xifrar. Per resoldre-ho s'han afegit diversos estàndards tècnics:

| Estàndard | Què fa |
|---|---|
| **SPF** | Registre DNS del domini (comença per `v=spf1`) que indica quins servidors poden enviar correu en nom seu. Acaba amb `-all` (rebutjar els correus d'altres servidors) o `~all` (acceptar-los, però marcar-los com a sospitosos). |
| **DKIM** | Signatura digital que el servidor afegeix a cada missatge; el receptor la comprova amb una clau pública publicada al DNS i detecta si el missatge s'ha alterat. |
| **DMARC** | Registre DNS (a `_dmarc.domini`, comença per `v=DMARC1`) que diu què ha de fer el receptor si un correu no supera SPF ni DKIM (`p=none`, `p=quarantine` o `p=reject`) i on cal enviar-ne els informes. |
| **TLS (STARTTLS)** | Xifra la connexió entre servidors i entre el client i el servidor (protegeix el missatge mentre viatja). |
| **S/MIME i OpenPGP** | Xifratge i signatura **d'extrem a extrem**: només el destinatari pot llegir el missatge, i pot verificar qui l'ha enviat (RA3 i RA4). |

![Comprovació SPF, DKIM i DMARC](media/comprovacio_spf_dkim_dmarc.png)

*Com comprova un servidor que un correu és legítim: SPF, DKIM i DMARC.*

> 💡 Des del 2024, Google i Yahoo exigeixen SPF, DKIM i DMARC als remitents que envien grans volums de correu: sense aquests registres, els seus missatges poden acabar a la carpeta de correu brossa o ser rebutjats.

### 6.2. El correu electrònic i la llei

- **Constitució (article 18.3):** garanteix el **secret de les comunicacions**. Interceptar o llegir el correu d'una altra persona sense autorització pot ser delicte.
- **LSSI (articles 20 i 21):** prohibeix l'**spam** i obliga a identificar la publicitat i a oferir la baixa (AA2).
- **RGPD:** una adreça de correu és una dada personal. Enviar un correu massiu amb tots els destinataris visibles (a *Per a* o *A/c*) en lloc de fer servir la **còpia oculta (CCO)** vulnera la confidencialitat. Els adjunts amb dades sensibles s'han de xifrar, i un correu enviat per error a qui no tocava pot ser una **violació de seguretat** que caldrà notificar en 72 hores (AA1).
- **LOPD-GDD (article 87):** els treballadors tenen dret a la intimitat en l'ús dels dispositius digitals de l'empresa. L'empresa pot controlar el correu corporatiu per verificar que es compleixen les obligacions laborals, però abans ha d'establir **criteris d'ús** i **informar-ne** clarament el personal.

> 📌 **Cas real:** l'AEPD ha sancionat diverses organitzacions per enviar correus massius sense CCO. Per exemple, una empresa va ser multada amb 3.000 € per haver enviat, el 2023, un correu a unes 350 persones amb totes les adreces visibles.

### 6.3. Bones pràctiques en el correu corporatiu

- Publicar els registres **SPF**, **DKIM** i **DMARC** del domini de l'empresa.
- Activar l'**autenticació multifactor** a les bústies i fer servir filtres **antispam** i **antimalware**.
- Fer servir la **CCO** en els enviaments a molts destinataris i **xifrar** els adjunts amb dades sensibles.
- Tenir una **política d'ús del correu electrònic** que el personal conegui: quins usos estan permesos, com detectar i comunicar el phishing, què cal fer en cas d'incident... L'INCIBE en publica un model a les seves *Polítiques de seguretat per a la pime*.

## 7. Llicències de programari (resum)

Una altra norma que qualsevol tècnic ha de respectar és la **Llei de propietat intel·lectual** (LPI, Reial decret legislatiu 1/1996).

- **El programari és una obra protegida:** la LPI el tracta com una obra literària. L'autor (o l'empresa, si el crea un treballador en les seves funcions) en té els drets d'explotació (reproducció, distribució, comunicació pública i transformació) durant tota la seva vida i 70 anys més.
- **Sense llicència no hi ha cap dret:** una **llicència** és el contracte que diu què es pot fer amb un programa. Instal·lar programari sense llicència és una infracció de la LPI i, si es fa per obtenir-ne un benefici econòmic, pot ser delicte (article 270 del Codi Penal).

| Tipus | Característiques | Exemples |
|---|---|---|
| **Propietari** | Només dona dret d'ús; el codi font no és accessible. | Windows, Microsoft Office |
| **Lliure / codi obert** | Garanteix les 4 llibertats: executar-lo, estudiar-lo, redistribuir-lo i millorar-lo (cal el codi font). "Free" vol dir llibertat, no gratuïtat. | Linux, LibreOffice, Firefox |
| **Gratuït (freeware)** | Es pot fer servir sense pagar, però no és lliure. | WhatsApp Desktop, Adobe Acrobat Reader |
| **De prova (shareware)** | Es pot provar gratis durant un temps o amb funcions limitades; per fer-lo servir del tot cal pagar la llicència. | WinRAR, versions de prova de programari comercial |

- **GPL** (*copyleft*): les obres derivades s'han de distribuir amb la mateixa llicència i amb el codi font. **MIT / BSD / Apache**: permissives, permeten fins i tot crear programari propietari a partir del codi.
- **Creative Commons:** per a textos, imatges o materials educatius. Combinen les condicions BY (atribució), NC (no comercial), ND (sense obres derivades) i SA (compartir igual). Aquests apunts es distribueixen amb llicència **CC BY-SA**.
- **Bona pràctica:** mantenir un **inventari de llicències** (*Software Asset Management*) i comprovar periòdicament que no hi ha més instal·lacions que llicències.

## Resum de l'apartat

- Les **lleis** són obligatòries; les **normes** tècniques són voluntàries i es poden certificar.
- Un **SGSI** protegeix la confidencialitat, la integritat i la disponibilitat amb un procés de millora contínua (cicle PDCA).
- La **ISO/IEC 27001** fixa els requisits d'un SGSI i és certificable; la **ISO/IEC 27002** n'explica els controls.
- L'**ENS** (RD 311/2022) és obligatori per al sector públic i els seus proveïdors; la **NIS2** obliga les entitats essencials i importants a gestionar riscos i a notificar incidents en 24 h / 72 h / 1 mes.
- El correu es protegeix amb **SPF, DKIM, DMARC, TLS i S/MIME o OpenPGP**, i amb bones pràctiques com la **CCO** i una **política d'ús**.
- El programari està protegit per la **LPI**: cal tenir-ne la llicència i distingir entre programari propietari, lliure, gratuït (freeware) i de prova (shareware).

## Per saber-ne més

- ISO — [ISO/IEC 27001:2022 Information security management systems](https://www.iso.org/standard/27001).
- [Reial decret 311/2022](https://www.boe.es/buscar/act.php?id=BOE-A-2022-7191), pel qual es regula l'Esquema Nacional de Seguretat (BOE) · [Portal de l'ENS del CCN](https://ens.ccn.cni.es/).
- [Directiva (UE) 2022/2555 (NIS2)](https://eur-lex.europa.eu/legal-content/CA/TXT/?uri=CELEX:32022L2555) (EUR-Lex, en català).
- INCIBE — [Políticas de seguridad para la pyme](https://www.incibe.es/empresas/herramientas/politicas) (inclou la política d'ús del correu electrònic i la de compliment legal).
- [Real Decreto Legislativo 1/1996](https://www.boe.es/buscar/act.php?id=BOE-A-1996-8930), Ley de Propiedad Intelectual (BOE) · Free Software Foundation — ["Què és el programari lliure?"](https://www.gnu.org/philosophy/free-sw.ca.html) · [Creative Commons](https://creativecommons.org/licenses/?lang=ca).

---
*Mòdul 0226 · Seguretat informàtica — CFGM SMX2 — Institut Puig Castellar*
