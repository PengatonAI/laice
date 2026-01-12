LAICE skal i første fase utvikle en digital copilot for fiskeoppdrettere. Løsningen skal fungere som en operativ beslutningsstøtte, tett integrert mot eksisterende og tilgjengelige datakilder, og spesialisert på regelverk, drift og biologi innen lakseoppdrett.
Fase 1: Operativ copilot for lokaliteter (MVP)
1. Kartbasert brukergrensesnitt
Alle oppdrettslokaliteter visualiseres som punkter i et kart.


Ved valg av lokalitet åpnes et sidepanel eller en modalvisning.


Denne interaksjonsmodellen er intuitiv og samsvarer med brukernes mentale modell.


2. Lokalitetens operative tilstand (“state”)
For hver lokalitet samles og presenteres relevant sanntids- og historisk informasjon, herunder:
Miljødata (vær, temperatur, strømforhold m.m.)


Tilgjengelige offentlige og historiske lusedata


Enkle statusindikatorer (grønn / gul / rød)


Målet er ikke avansert analyse i denne fasen, men en konsolidert og lett forståelig oversikt. Data skal være mulig å endre. For eksempel om vi henter data som ikke er helt korrekt (siden det er offentlige kilder) kan oppdrettere manuelt endre verdien. Eks: Vi henter værdata fra et API, men temperaturen er feil fra realiteten. Bruker endrer manuelt verdien og systemet oppdaterer seg på den nye verdien. Biomasse er også sensitivt for selskapene, så dette kan de legge inn manuelt. 
3. Copilot (kjernefunksjonalitet)
Copiloten er:
Alltid kontekstualisert til valgt lokalitet


Basert på Retrieval-Augmented Generation (RAG)


Trenet og spesialisert på:


Regelverk innen fiskeoppdrett


Rapporteringskrav og myndighetsdialog


Tidsfrister og forpliktelser


Operasjonell drift av lakseoppdrett


Biologi knyttet til fisk og lakselus


Eksempel på brukerspørsmål:
«Hva må rapporteres denne måneden for denne lokaliteten?»


«Er vi innenfor gjeldende krav per i dag?»


«Hva er den største risikoen basert på dagens situasjon?»


Copiloten skal fungere som en chatbasert driftsassistent, der oppdrettere kan stille spørsmål i naturlig språk og få presise, etterprøvbare svar basert på tilgjengelige data.
Kvalitetsprinsipper:
Systemet skal aldri hallusinere svar.


Dersom datagrunnlaget er utilstrekkelig, skal copiloten eksplisitt avstå fra å svare.


Regelverk og hardkodede regler kan ikke overstyres.


Alle svar skal forklare hvorfor, ikke bare hva.


Svarstruktur:
Relevant regelverk


Gjeldende kontekst (lokalitet, sesong, data)


Tydelig konklusjon


Frist eller plikt


Eventuelle anbefalte neste steg (dokumenter, varsler, rapporter)


4. Rapportering (høy forretningsverdi)
Automatisk generering av rapportutkast


Forhåndsutfylte felt basert på tilgjengelige data


Forklaringer på hvorfor rapportering er påkrevd


Klart skille mellom fakta, analyse og vurdering


Dette utgjør fase 1 av LAICE-plattformen og en fullt funksjonell MVP.
