# Hemberedskap

Hemberedskap visar om hushållet klarar ett längre avbrott, vad som behöver göras och vad ni gör när det händer. Varje mobil har en egen kopia och fungerar utan ström, nät och server.

## 1. Lägg till appen

1. Öppna **Inställningar > Appar > Appbutiken** i Home Assistant.
2. Öppna menyn uppe till höger, välj **Repositories** och lägg till `https://github.com/binbin2000/ha-hemberedskap`.
3. Välj Hemberedskap i butiken och installera.

Menyernas namn kan vara översatta i din version av Home Assistant.

## 2. Välj adress

Mobilerna behöver en fast adress med HTTPS, till exempel `https://beredskap.exempel.se`. Låt namnet peka på Home Assistants adress i hemmanätet. Ingen port behöver öppnas mot internet.

Ändra inte adressen senare. Mobilens kopia hör till adressen, så efter ett byte måste kopian flyttas med **Spara filkopia** och **Läs in filkopia**.

## 3. Ordna HTTPS

Välj ett av sätten.

**Certifikat i appen.** Installera appen Let's Encrypt och använd DNS-metoden. Den lägger `fullchain.pem` och `privkey.pem` i mappen `ssl`. Låt HTTPS i appen vara på.

Let's Encrypt-appen förnyar inte certifikatet själv. Den måste startas om regelbundet, annars slutar mobilerna att synka efter ungefär 90 dagar. Skapa den här automationen i Home Assistant:

```yaml
alias: Förnya certifikat
triggers:
  - trigger: time
    at: "03:40:00"
actions:
  - action: hassio.addon_restart
    data:
      addon: core_letsencrypt
```

Hemberedskap börjar använda ett förnyat certifikat inom en timme. Sidomenyn varnar när det är mindre än tre veckor kvar.

**Nginx Proxy Manager eller liknande.** Stäng av HTTPS i appen och ta bort porten under Nätverk. Skicka adressen vidare till port 8787 på appens värdnamn, som står på appens informationssida.

Om en annan app redan använder port 443 får du ett fel vid start. Använd då det andra sättet, eller välj en annan port och ta med den i adressen, till exempel `https://beredskap.exempel.se:8443`.

## 4. Starta

Fyll i **Mobilernas adress** under Konfiguration och starta appen. Slå på **Visa i sidofältet**. Om en inställning är fel stannar appen, och loggen säger vilken.

## 5. Anslut mobilerna

1. Öppna adressen i mobilens webbläsare.
2. Lägg sidan på hemskärmen och öppna den därifrån. Gör det före nästa steg, eftersom iPhone skiljer på webbläsarens och hemskärmens uppgifter.
3. Öppna Hemberedskap i Home Assistants sidomeny och välj **Visa kod**.
4. Välj **Synk** på mobilen och skriv in koden och ett namn på mobilen.

Koden gäller en mobil i tio minuter. Mobilen förblir ansluten så länge den används minst en gång på 180 dagar.

Slå gärna på det lokala låset. Utan lås är uppgifterna på mobilen inte krypterade. Lösenfrasen går inte att återställa.

## Borttappad mobil

Välj **Koppla bort** vid mobilen i sidomenyn. Den kan då inte hämta eller ändra något mer. Det som redan finns på mobilen ligger kvar där, skyddat av mobilens skärmlås och det lokala låset. Alla kan koppla bort sina egna mobiler. Administratörer kan koppla bort alla.

## Säkerhetskopia

Appen ingår i Home Assistants säkerhetskopia, med uppgifter, anslutna mobiler och inställningar. Appen är stoppad en kort stund medan kopian görs. Spara även kopior utanför Home Assistant-datorn.

Efter en återställning kan servern sakna uppgifter som finns på mobilerna. Synken pausas då. Välj under **Synk** på en mobil om servern ska återställas från mobilen eller om serverns innehåll ska gälla. Övriga mobiler följer valet.

En äldre kopia kan innehålla mobiler som ni har kopplat bort sedan dess. Kontrollera **Anslutna mobiler** efter varje återställning och koppla bort dem igen.

**Prova en återställning innan ni lägger in riktiga uppgifter.**

## Anslutna tjänster

Allt här är valfritt.

- **Sensorer:** ange sensorns id, till exempel `sensor.batteri`. Ange `min`, `max` eller `expected` för att få en varning.
- **Grocy:** ange adress och API-nyckel. Under **Förråd från Grocy** kopplar du en resurs till produktens nummer. Faktorn räknar om till liter vatten, familjedygn mat, portioner hundmat, kilo ved, wattimmar el eller dygn hygien.
- **Dokument:** pdf- och textfiler i Nextcloud som mobilerna kan spara, högst 25 MB styck.
- **AI:** en AI kan läsa läget på `/mcp` med läsnyckeln. Med förslagsnyckeln kan den lämna förslag. En människa godkänner dem under **Granska**.
