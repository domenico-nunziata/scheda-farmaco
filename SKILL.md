---
name: scheda-farmaco
description: Genera una scheda tecnica dettagliata ed esaustiva di un farmaco a partire dal nome del principio attivo o del nome commerciale. Utilizzare quando l'utente chiede informazioni complete su un farmaco, inclusi dati di farmacodinamica, farmacocinetica, interazioni, effetti avversi, indicazioni e black box warnings.
---

# Scheda Farmaco

Questo strumento genera una scheda farmacologica clinica completa e strutturata ogni volta che l'utente fornisce il nome di un principio attivo o di un farmaco commerciale.

## Quando Usare
- Quando l'utente fornisce il nome di un farmaco o principio attivo e richiede informazioni cliniche/farmacologiche complete.
- Quando si richiede una scheda sintetica ma esaustiva contenente parametri farmacocinetici e farmacodinamici precisi.

## Requisiti di Risposta

Per ogni farmaco analizzato, fornisci **sempre** i seguenti punti rispettando rigorosamente la struttura indicata:

### 1. Dati Generali
- **Nome commerciale principali** (es. Italia/internazionale)
- **Produttore/i principale/i**

### 2. Farmacodinamica
- Meccanismo d'azione principale, recettori o bersagli molecolari, effetti fisiologici e di classe.

### 3. Farmacocinetica
- **Via/e di somministrazione:** (es. IV, IM, PO, SC)
- **Legame farmaco-proteico:** (% di legame alle proteine plasmatiche)
- **Volume di distribuzione (Vd):** (espresso in L o L/kg)
- **Emivita ($t_{1/2}$):** (emivita di eliminazione)
- **Steady State:** (tempo stimato o numero di emivite per il raggiungimento dello stato stazionario)
- **Intervalli di assunzione e sospensione:** (posologia standard e tempistiche di sospensione/washout pre-operatorio o transizione)
- **Metabolismo:** (enzimi coinvolti, p.es. CYP450, metaboliti attivi o inattivi)
- **Eliminazione:** (vie di escrezione, es. renale/fecale e quote)

### 4. Interazioni
- **Interazioni Farmacodinamiche:** (sinergismi, antagonismi, somministrazione concomitante di farmaci con tossicità sovrapposta)
- **Interazioni Farmacocinetiche:** (initori/induttori CYP, trasportatori P-gp, alterazioni di assorbimento o escrezione)

### 5. Profilo Clinico e Sicurezza
- **Indicazioni terapeutiche:** (indicazioni approvate ed eventuali principali usi off-label rilevanti)
- **Effetti avversi:** (organizzati per frequenza o per apparato/sistema)
- **Warning Box / Black Box Warnings:** (avvertenze speciali di sicurezza, controindicazioni assolute o rischi critici)

## Linee Guida di Stile
- Sii preciso, sintetico e clinicamente rigoroso.
- Usa formattazione Markdown (elenchi e grassetti) per garantire la massima leggibilità.
