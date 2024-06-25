# Analyseren

Mijn taak voor sprint 20 bij team vervoerregio bestaat uit het automatiseren van de toegankelijkheidscheck in de website van vervoerregio. Dit betekent dat een gebruiker een website moet kunnen toevoegen en dan met een knop automatisch ingevuld krijgen aan welke WCAG regels ze voldoen en welke niet. Om mee te beginnen heb ik van Joost een repo gekregen waar hij zelf al had rondgespeeld met de IBM accessibility checker. Ik heb de waarschuwing gekregen dat er niet veel documentatie bestond voor deze accessibility checker dus ik begon met het lezen van wat er wel was.

[NPM pagina van IBM accessibility checker](https://www.npmjs.com/package/accessibility-checker)  
[Github van IBM accessibility checker](https://github.com/IBMa/equal-access#readme)  

Buiten de npm en github paginas was er eigenlijk geen documentatie te vinden. De npm pagina heeft een redelijk uitgebreide uitleg over installatie, opzet en gebruik. Wel bleek uit de documentatie dat deze tool eigenlijk op een testing framework hoort te draaien.  
  
![image](https://github.com/MokhtarAkle/vervoerregio-amsterdam/assets/45001009/6a79ddb5-fbc2-41ac-9cca-de053ef48cdc)
  
De repo van Joost bestond uit een Express app dus het leek ook anders te kunnen. Ik heb er toen voor besloten om de logica verder uit te werken in de los gekoppelde repo. Helaas bleek uiteindelijk dat de integratie in het vervoerregio project niet mogelijk zou zijn vanwege de structuur van de npm module. De module maakt namelijk gebruik van code die gebruik maakt van .process.argv, een node proces dat niet beschikbaar is als je dit in een svelte applicatie probeert te draaien. Om dit op te lossen ben ik langs gegaan bij verschillende docenten waar ik het advies heb gekregen om een alternatief te zoeken samen met 2 suggesties. De suggesties bestonden uit de Axe devtools en lighthouse. Om te beginnen heb ik allebei opgezocht en geanalyseerd. De axe hoofdpagina geeft meteen een meer corporate gevoel af met een betaalde service als hoofdproduct.

_[Axe devtools landing page](https://www.deque.com/axe/)_  
![image](https://github.com/MokhtarAkle/vervoerregio-amsterdam/assets/45001009/755bdc54-f232-4589-84fb-6726cc6d3556)

De lighthouse documentatie bevindt zich daarentegen op de npm pagina en in een github repo zoals de IBM accessibility checker. Na beide door te lezen koos ik ervoor om een account aan te maken bij axe en begon ik met het opstellen van de checker. Ik koos hiervoor omdat axe er meer volledig en ondersteund uit zag met meer documentatie en hulp te vinden. Na de initiele stappen te nemen kwam ik er helaas achter dat de axe auditor, de applicatie waarmee je handmatig sites kan testen, een betaalde applicatie is. Er was een mogelijkheid voor een gratis demo maar aangezien één van de voorwaarde voor de checker is dat deze gratis moest zijn, kwam de axe implementatie hier tot een einde.

_Axe opties en verwarring_  
![image](https://github.com/MokhtarAkle/vervoerregio-amsterdam/assets/45001009/8a4db502-8272-4998-bc33-17b67bca5a42)

Dit betekende dat de lighthouse node module als enige optie over bleef. Gelukkig liet de documentatie zien dat de module bruikbaar zou moeten zijn in een svelte project. De documentatie bestaat uit een npm pagina, een github pagina, verschillende voorbeelden en een uitleg over de lightouse architectuur. Dit was een stuk meer dan de originele IBM checker maar een stuk minder dan de axe tool beschikbaar had. Gebaseerd op de informatie uit de github readme ben ik toen begonnen met de applicatie uitbouwen.

[Lighthouse npm pagina](https://www.npmjs.com/package/lighthouse)  
[Lighthouse github readme](https://github.com/GoogleChrome/lighthouse/blob/HEAD/docs/readme.md#using-programmatically)  

_Uitleg lighthouse structuur_   
![image](https://github.com/MokhtarAkle/vervoerregio-amsterdam/assets/45001009/ba47a0c4-d43d-446b-853d-23b4fe3731c8)

# Ontwerpen

# Bouwen

## IBM

De initiele repo van Joost had de checker al geinstalleerd en opgezet met de functionaliteit van een website testen en resultaten terug krijgen actief. Verder was er ook een functie om de ruleset op te halen en een stuk data terug te sturen. Deze functie werkte niet zoals verwacht maar haalde wel correct de ruleset op. Het report object gaf een lijst terug met alle geteste criteria, de status hiervan, een uitleg en een samenvatting. Het ruleset object gaf daarentegen een lijst terug met alle beschikbare criteria met een uitleg en belangrijker, een WCAG id. Het probleem met de geteste criteria in het report object was dat deze een tekst titel terug gaf maar geen WCAG id (1.1.1 _criteria_). Mijn eerste taak was dus een link maken tussen de WCAG id's van de ruleset en de titels van het andere object.

_Report resultaten_  
![image](https://github.com/MokhtarAkle/vervoerregio-amsterdam/assets/45001009/61bdb8e2-f28d-4e2f-9ba0-e3cdf4e6b14f)

_Ruleset resultaten_  
![image](https://github.com/MokhtarAkle/vervoerregio-amsterdam/assets/45001009/87d16c29-0538-49a1-ac66-8c5b292cd867)

Het eerste probleem waar ik tegen aan liep was dat de originele functie waarmee gefaalde criteria uit het report object gefilterd worden, niet werkte. Er was gebruik gemaakt van `.includes` om te checken of de value `FAIL` bestond in het array, maar dit was inconsistent tussen de verschillende criteria. Ik heb er toen voor gekozen om op andere data te filteren, namelijk de `.level` value. Hier heb ik gebruik gemaakt van `.Map` om de results in een object op te slaan waarna ik check of de `level` waarde geen `pass` is waarna ik de `ruleid `als item opsla in de `Map`. Na dit te implementeren kreeg ik correct de gefaalde criteria ruleIds terug maar omdat sommige criteria meerdere keren worden getest, kreeg ik duplicates in de map. Om de duplicates te verwijderen heb ik gebruik gemaakt van Set over de Map heen. Omdat waardes in een set maar één keer mogen voorkomen, worden de duplicates uit de Map verwijderd als ze aan de Set toegevoegd worden.

_Code Result Map en Set_  
![image](https://github.com/MokhtarAkle/vervoerregio-amsterdam/assets/45001009/802b925f-27cd-45c8-b6b5-440644416f50)

_Resultaat Map en Set_  
![image](https://github.com/MokhtarAkle/vervoerregio-amsterdam/assets/45001009/d1b0786a-d91e-4533-a526-75a3dc52ce64)

Het volgende probleem was de WCAG id's ophalen en deze linken aan de bovenstaande resultaten zodat dit in de site gebruikt kan worden die gebruik maakt van WCAG id's. Het ruleset object geeft een lijst aan checkpoints terug met een WCAG id, naam en rules array. Dit array heeft alle id's van criteria die bij deze regel horen en dus de informatie die ik nodig had.

_Checkpoint data_  
![image](https://github.com/MokhtarAkle/vervoerregio-amsterdam/assets/45001009/4f7472a3-c161-4a8e-99e2-576a541d4e6e)

_Rules data_  
![image](https://github.com/MokhtarAkle/vervoerregio-amsterdam/assets/45001009/97b3c86e-01fb-4c61-8ba1-ce44b3309b9f)

De volgende stap was dus om over alle checkpoints te loopen met behulp van een for loop gebaseerd op de length van checkpoints. Vervolgens maak ik gebruik van een if statement om te checken of rules bestaan voor de checkpoint aangezien er lege varianten van zijn. Verder is rules ook een array waardoor ik hier ook een for loop heb gebruikt om over de rules te loopen gebaseerd op de length. Op dit punt kreeg ik dus alle regels van alle checkpoints terug per checkpoint. Op dit punt heb ik gebruik gemaakt van een if statement om het eerder gemaakte failed object te matchen met de id's die zich bevinden in de rules array. Hier heb ik gebruik gemaakt van .includes waarna ik alleen rules terug kreeg die geen pass level hadden. Ten slotte heb ik de id van de rules samengevoegd met de WCAG id in een nieuwe variabele die dus de exacte resultaten teruggaf die ik nodig had.

_Code rules matching_  
![image](https://github.com/MokhtarAkle/vervoerregio-amsterdam/assets/45001009/5aae2f02-f433-4fe0-8106-870ac676e848)

_Resultaat rules matching_  
![image](https://github.com/MokhtarAkle/vervoerregio-amsterdam/assets/45001009/f643e342-b7d8-4290-92a6-9c03cb7c12db)

## Lighthouse

Nadat ik de documentatie had gelezen en begrepen, ben ik begonnen aan het implementeren van Lighthouse in het project. Gelukkig is de lighthouse module via npm te downloaden en kan met een import statement toegevoegd worden. Dit betekende dat ik meteen in de page.server.js van de checklist pagina kon coderen in plaats van een los project. Buiten de lighthouse module is er ook een chrome launcher module nodig omdat de lighthouse test blijkbaar in een virtuele chrome omgeving moet worden uitgevoerd. Ten slotte wordt er gebruik gemaakt van het file system om een json bestand toe te voegen en om deze te kunnen bewerken. Ten slotte heb ik een custom config bestand gemaakt met de benodigde instellingen voor mijn project. Deze importeer ik en voeg ik toe als ik het lighthouse object call.

_Code opzet lighthouse_  
![image](https://github.com/MokhtarAkle/vervoerregio-amsterdam/assets/45001009/88776bd3-5b27-4878-abc2-148b85abeacd)
![image](https://github.com/MokhtarAkle/vervoerregio-amsterdam/assets/45001009/06eb46e4-da10-4e87-854e-3cb732c7cbd0)

Met alle installatie en opzet af, ben ik begonnen met de functionaliteit toevoegen. Om te beginnen moet er een chrome sessie gestart worden doormiddel van de eerder geimporteerde chromelauncher. Deze launcher geef ik een headless flag mee om deze zonder ui op te starten. Vervolgens start ik de lighthouse test door de lighthouse module te callen. Ik geef hier een hard-coded site mee voor testing doeleinde maar dit wordt uiteindelijk een variabele. Verder geef ik aan dat lighthouse in de virtuele chrome omgeving moet draaien door de chrome.port mee te geven als port. Ten slotte geef ik de geimporteerde config mee als de opties. De resultaten sla ik vervolgens op in een variabele waarna ik deze naar een json bestand schrijf doormiddel van writeFileSync. Ten slotte log ik de resultaten, de geteste website en de score gebaseerd op lighthouse criteria naar de console. Om de WCAG ids toe te voegen heb ik deze meegegeven in de config als een optie voor de audits.

_Code resultaten ophalen en weergeven_  
![image](https://github.com/MokhtarAkle/vervoerregio-amsterdam/assets/45001009/6803d9e9-ab2e-4333-983b-7d1a77663d91)
![image](https://github.com/MokhtarAkle/vervoerregio-amsterdam/assets/45001009/01be110d-c2d9-4e4d-a4f1-abbf759f3dc8)

# Integreren

## IBM

Nadat de logica was uitgewerkt in de Express app moest ik de functie integreren met het bestaande svelte project. Hier liep ik al snel tegen problemen aan. De huidige maakte namelijk gebruik van een require(), een functionaliteit voor CJS scripts waar wij geen gebruik van maakte in de huidige opzet. Gelukkig leek een import uit node modules ook te werken dus ben ik begonnen met de functie over kopiëren. Ik heb hiervoor een apart js bestand gemaakt in de lib zodat deze flexibel ingezet zou kunnen worden. Ik moest wel een manier hebben om de functie te gebruiken in een svelte pagina dus heb ik de functie geëxporteerd met matchingitems als return. Vervolgens importeer en voer ik de functie uit in het script in het checkList component waar ik de data wil gebruiken. 

_Code eerste implementatie_  
![image](https://github.com/MokhtarAkle/vervoerregio-amsterdam/assets/45001009/9c616f19-e3db-4541-9a5f-b5528d7d48fe)
![image](https://github.com/MokhtarAkle/vervoerregio-amsterdam/assets/45001009/9a9b0cfd-8fda-41ca-af7c-b2c1695ddb54)

Helaas kreeg ik hier voor de eerste keer de error die de hele implementatie zou vastlopen.

_.process error_  
![image](https://github.com/MokhtarAkle/vervoerregio-amsterdam/assets/45001009/2c675617-d5d8-42a7-ba2a-4d41739bb2ea)

Na deze error voor de eerste keer te krijgen, ben ik gaan googlen naar oplossingen. Uit de resultaten bleek het een error zijn die ontstond als een functie geen toegang had tot node variables. Om dit op te lossen heb ik zelf verschillende methodes geprobeerd zoals de functie als <script> element in laden, de plaatsing van het script bestand veranderen, het js bestand veranderen naar .cjs en require gebruiken. Nadat al deze veranderingen niet hebben geholpen, ben ik naar een docent gestapt. Samen met Cyd zijn we naar de code gaan kijken zoals de functie een load functie maken en fetch meegeven als parameter en de items returnen als props. Helaas bleek dit ook niet te werken en aangezien Krijn in de buurt was hebben we hem ook om hulp gevraagd waarna we tot de conclusie kwamen dat het een betere oplossing zou zijn om een alternatief te gebruiken.

_Code troubleshooting en oplossingen_  
![image](https://github.com/MokhtarAkle/vervoerregio-amsterdam/assets/45001009/a8ba28e0-57f1-447c-aa7d-dabb48cb2fea)
![image](https://github.com/MokhtarAkle/vervoerregio-amsterdam/assets/45001009/3d8d27ff-fb68-4221-9de9-b528b833d804)
![image](https://github.com/MokhtarAkle/vervoerregio-amsterdam/assets/45001009/272ae434-3225-4ae4-a666-9dcd29193b5f)
![image](https://github.com/MokhtarAkle/vervoerregio-amsterdam/assets/45001009/6c1a0947-faf0-4bf0-9644-bb0cf813ac48)
![image](https://github.com/MokhtarAkle/vervoerregio-amsterdam/assets/45001009/8f893e0d-922f-4e41-ad47-ba47cb80faf3)

# Testen

