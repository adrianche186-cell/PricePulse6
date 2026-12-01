# PricePulse 3.2.1 – remediere build și semnare

Proiect complet bazat pe 3.2; MainActivity corectat, versionCode 8, applicationId neschimbat. Nu s-au modificat schema Room sau funcțiile UI. Compilarea Android nu a fost verificată local.

## Semnare permanentă
Workflow-ul cere patru repository secrets în Settings → Secrets and variables → Actions. Folosește cheia originală dacă este disponibilă și cunoști parolele. Altfel, folosește cheia nouă furnizată separat, numai după ce ai salvat datele vechi. O cheie nouă NU poate actualiza o aplicație semnată cu alt certificat. Nu dezinstala înainte de a salva datele; exportul CSV nu garantează restaurarea completă a istoricului.

- PRICEPULSE_KEYSTORE_BASE64: conținutul binar al cheii codificat Base64, pe o singură linie
- PRICEPULSE_STORE_PASSWORD
- PRICEPULSE_KEY_ALIAS
- PRICEPULSE_KEY_PASSWORD

Nu încărca cheia sau fișierele cu parole în repository. Păstrează copii private ale cheii și secretelor. Folosește aceleași valori în toate repository-urile viitoare. Workflow-ul eșuează explicit dacă lipsesc secretele, în loc să genereze altă semnătură. După configurare, rulează Actions → Build APK → Run workflow.
