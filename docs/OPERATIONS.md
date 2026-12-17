# Runbook Operativo & Incident Recovery — Chiara Morocutti Academy

Questo documento descrive le procedure operative, di diagnostica incidenti, gestione utenti e ripristino per lo stack di produzione `corso-video-chiara` in `us-east-1` (API: `https://nyer89lvbj.execute-api.us-east-1.amazonaws.com/prod`).

---

## 🔒 1. Identità AWS & Regola di Sicurezza

Usare **sempre** il profilo AWS `personale`, account `170884089098` (`videocorso-admin`) e region `us-east-1`.  
Se il comando restituito non è `170884089098`, fermarsi immediatamente:

```bash
export PATH=$PATH:/usr/local/aws-cli
aws --profile personale sts get-caller-identity
```

---

## 🛠️ 2. Console di Sistema & Risoluzione Errori in Tempo Reale

L'applicazione dispone di una console operativa dedicata accessibile dall'area amministrativa su **`/admin/system-logs`**.

### 🔍 Monitoraggio & Diagnosi Guasti:
1. **Se una corsista segnala un problema (es. non riesce a pagare, non vede un video, non ha ricevuto l'accesso):**
   * Apri `/admin/system-logs`.
   * Incolla la sua **email** o l'ID acquisto (`pi_...`) nella barra di ricerca.
   * La console ti mostra l'intera cronologia temporale dell'utente.
2. **Ispezione Tecnica:**
   * Clicca su **"Ispeziona"** per aprire il drawer diagnostico.
   * Trovi il messaggio di errore in chiaro, il payload JSON e lo **Stack Trace Python** con la riga di codice esatta.
3. **Pulsante "Copia Report per Assistenza":**
   * Genera una sintesi in formato markdown pronta da copiare e incollare per far intervenire il supporto tecnico in meno di un minuto.

---

## ⚖️ 3. Procedura Contestazioni Bancarie & Chargeback (Dossier Legale)

Quando un cliente apre un chargeback o una contestazione fraudolenta con la propria banca:

1. Accedi a **Pannello Admin → Acquisti** e seleziona l'acquisto contestato.
2. Nella pagina di dettaglio (`/admin/purchases/:id`), trovi:
   * **Consenso Legale**: Timestamp UTC di accettazione termini e **rinuncia espressa al diritto di recesso di 14 giorni** (Art. 59 Codice del Consumo).
   * **Autenticazione Stripe**: ID `pi_...`, `ch_...`, stato 3D Secure / SCA.
   * **Registro Fruizione Video (`video-access-logs`)**: Elenco certificato con data/ora di ogni singola lezione visualizzata dal cliente.
3. Clicca su **"Esporta Dossier Contestazione"**:
   * Ti scarica la memoria difensiva strutturata con tutti i log probatori da caricare nel portale Stripe Dispute.

---

## 👥 4. Gestione Utenti & AWS Cognito

* **User Pool Produzione (`prod`)**: `us-east-1_YMVsKScIc`
* **App Client ID**: configurato nelle variabili Amplify.
* **Email Sending**: Configurato in modalità `DEVELOPER` con AWS SES (`SourceArn: arn:aws:ses:us-east-1:170884089098:identity/chiaramorocuttiacademy.it`).
* **Mittente ufficiale**: `Chiara Morocutti Academy <noreply@chiaramorocuttiacademy.it>`.
* **Reply-To**: `info@chiaramorocuttiacademy.it`.

### Comandi Rapidi per Gestione Corsiste:

#### 1. Verificare lo stato di un account:
```bash
aws --profile personale --region us-east-1 cognito-idp admin-get-user \
  --user-pool-id us-east-1_YMVsKScIc \
  --username corsista@email.it
```

#### 2. Reimpostare la password in modo definitivo (`CONFIRMED`):
```bash
aws --profile personale --region us-east-1 cognito-idp admin-set-user-password \
  --user-pool-id us-east-1_YMVsKScIc \
  --username corsista@email.it \
  --password "PasswordTemporanea123!" \
  --permanent
```

#### 3. Promuovere un account ad Amministratore:
```bash
aws --profile personale --region us-east-1 cognito-idp admin-add-user-to-group \
  --user-pool-id us-east-1_YMVsKScIc \
  --username admin@email.it \
  --group-name admin
```

---

## 🔑 5. Gestione Segreti (SSM Parameter Store)

Tutti i segreti di produzione sono memorizzati come `SecureString` in AWS SSM Parameter Store e non compaiono mai nel codice Git (le email transazionali sono invece inviate direttamente tramite permessi IAM nativi su AWS SES senza dipendenze o chiavi esterne):

| Parametro SSM | Funzione |
| --- | --- |
| `/videocorso/prod/stripe/secret-key` | Chiave API segreta Stripe per incasso pagamenti |
| `/videocorso/prod/stripe/webhook-secret` | Firma crittografica per validazione webhook Stripe |
| `/videocorso/prod/cloudfront/private-key` | Chiave privata RSA degli URL video firmati (Standard SecureString) |

### Aggiornamento di un Segreto:
```bash
aws --profile personale --region us-east-1 ssm put-parameter \
  --name "/videocorso/prod/stripe/secret-key" \
  --value "sk_live_..." \
  --type "SecureString" \
  --overwrite
```

---

## 📦 6. Gestione Lambda Layer Condiviso (`prod-videocorso-shared`)

Tutte le 8 funzioni Lambda importano le logiche critiche (`purchase_access`, `audit_logger`, `stripe`, `resend`) dal layer condiviso.

Per aggiornare e ripubblicare il layer:
```bash
cd backend/layers/shared
rm -f /tmp/shared_layer.zip
zip -r /tmp/shared_layer.zip python > /dev/null

LAYER_ARN=$(aws --profile personale --region us-east-1 lambda publish-layer-version \
  --layer-name prod-videocorso-shared \
  --zip-file fileb:///tmp/shared_layer.zip \
  --compatible-runtimes python3.11 \
  --query "LayerVersionArn" --output text)

echo "Nuovo Layer ARN: $LAYER_ARN"

# Aggiornamento automatico su tutte le 8 Lambda
for FN in prod-videocorso-admin-handler prod-videocorso-payment-handler prod-videocorso-provisioning-outbox prod-videocorso-video-handler prod-videocorso-course-handler prod-videocorso-progress-handler prod-videocorso-coupon-reservation-recovery prod-videocorso-video-transcode; do
  aws --profile personale --region us-east-1 lambda update-function-configuration --function-name $FN --layers $LAYER_ARN > /dev/null
  aws --profile personale --region us-east-1 lambda wait function-updated --function-name $FN
done
```

---

## 📹 7. Distribuzione video privata e storage S3

* **Bucket Video Sorgente & Streaming**: `prod-videocorso-content`
* **Bucket Copertine / Thumbnail**: `prod-videocorso-thumbnails`
* `EnableTranscoding=false` è il vincolo di produzione: la Lambda non avvia MediaConvert e non genera costi di transcodifica.
* CloudFront usa OAC per leggere il bucket privato e accetta i video soltanto con URL firmati SHA-256 a scadenza.
* La chiave privata è conservata come parametro SSM `Standard`; la chiave pubblica appartiene al Trusted Key Group CloudFront.
* Gli URL anonimi devono restituire `403`; un URL emesso da `prod-videocorso-video-handler` deve restituire `206` a una richiesta Range.
* La compressione e le eventuali rendition si generano esclusivamente in locale con `ffmpeg`, quando l'SSD dei sorgenti è collegato. Prima di sostituire un originale bisogna verificare durata, orientamento e backup.

Verifica rapida della protezione, senza stampare token o chiavi nei log:

```bash
aws --profile personale cloudfront get-distribution-config \
  --id E3RGTK4NRBCHH1 \
  --query 'DistributionConfig.DefaultCacheBehavior.TrustedKeyGroups'
```

---

## 📧 8. Dominio Route 53 & AWS SES (`chiaramorocuttiacademy.it`)

Il dominio ufficiale della piattaforma è registrato e gestito interamente su **AWS Route 53** con recapito email transazionale autenticato tramite **AWS Simple Email Service (SES)** in `us-east-1`.

### Riepilogo Infrastruttura Email & DNS:
* **Dominio**: `chiaramorocuttiacademy.it`
* **Hosted Zone Route 53**: `Z05326521WTI2F8WSWCGI`
* **Identità SES**: `chiaramorocuttiacademy.it` (Account `170884089098`, regione `us-east-1`)
* **Quota Invio SES**: 50.000 email/24h a 14 email/sec (**Production Access Abilitato**)
* **Mittente Predefinito**: `Chiara Morocutti Academy <noreply@chiaramorocuttiacademy.it>`
* **Reply-To**: `info@chiaramorocuttiacademy.it`

### Record DNS Attivi per Deliverability Anti-Spam:
1. **DKIM (Easy DKIM RSA 2048-bit)**: 3 record CNAME (`._domainkey.chiaramorocuttiacademy.it`).
2. **Custom MAIL FROM (Allineamento SPF 100%)**:
   - Host: `mail.chiaramorocuttiacademy.it`
   - Record MX: `10 feedback-smtp.us-east-1.amazonses.com`
   - Record TXT: `v=spf1 include:amazonses.com ~all`
3. **SPF Dominio Principale**: Record TXT su `chiaramorocuttiacademy.it` (`v=spf1 include:amazonses.com ~all`).
4. **DMARC**: Record TXT su `_dmarc.chiaramorocuttiacademy.it` (`v=DMARC1; p=none;`).

### Comandi Operativi Diagnostica SES:

#### 1. Verificare lo stato di validazione dell'identità:
```bash
aws --profile personale --region us-east-1 sesv2 get-email-identity \
  --email-identity chiaramorocuttiacademy.it
```

#### 2. Inviare un'email di test in produzione:
```bash
aws --profile personale --region us-east-1 sesv2 send-email \
  --from-email-address "Chiara Morocutti Academy <noreply@chiaramorocuttiacademy.it>" \
  --destination '{"ToAddresses":["tuamail@example.com"]}' \
  --content '{"Simple":{"Subject":{"Data":"Test SES","Charset":"UTF-8"},"Body":{"Html":{"Data":"<p>Test consegna riuscito</p>","Charset":"UTF-8"}}}}'
```

---

## 🪵 9. CloudWatch Logs Retention & Archiviazione Errori (`us-east-1`)

Per contenere il rumore dei log operativi senza perdere la tracciabilità dei guasti, i log di produzione sono divisi su due livelli:

1. **Log completi delle 8 Lambda (`retention: 60 giorni`)**:
   - `/aws/lambda/prod-videocorso-admin-handler`
   - `/aws/lambda/prod-videocorso-coupon-reservation-recovery`
   - `/aws/lambda/prod-videocorso-course-handler`
   - `/aws/lambda/prod-videocorso-payment-handler`
   - `/aws/lambda/prod-videocorso-progress-handler`
   - `/aws/lambda/prod-videocorso-provisioning-outbox`
   - `/aws/lambda/prod-videocorso-video-handler`
   - `/aws/lambda/prod-videocorso-video-transcode`

2. **Archivio permanente SOLO errori (`Never expire`)**:
   - Ogni Log Group ha un Subscription Filter (`videocorso-errors-only`) con pattern:
     `?"ERROR" ?"error" ?"Error" ?"Traceback" ?"Exception" ?"Failed" ?"failed" ?"Task timed out" ?"Process exited"`
   - La Lambda **`prod-videocorso-error-archiver`** (ruolo `prod-videocorso-error-archiver-role`, log propri a 14 giorni) riceve i soli eventi di errore e li salva:
     - su **CloudWatch Logs** nel Log Group dedicato **`/aws/videocorso/errors-only`** (`retention: None`);
     - su **S3** in `s3://prod-videocorso-cloudfront-logs-170884089098/lambda-errors/YYYY/MM/DD/*.jsonl`.

### Comandi Rapidi Consultazione Errori:
```bash
# Ultimi errori di tutte le Lambda negli ultimi 30 giorni
aws logs tail /aws/videocorso/errors-only --since 30d --profile personale --region us-east-1

# Lista archivi JSONL su S3
aws s3 ls s3://prod-videocorso-cloudfront-logs-170884089098/lambda-errors/ --recursive --profile personale
```
