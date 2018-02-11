## Hvordan er spillet lavet?

# Objekter
Jeg har lavet spillet i Intellij, hvor jeg har skrevet koden primært i java og i FXGL, som er et JavaFX library. 
Jeg har udarbejdet koden til spillet i java i IntelliJ IDE, hvor al koden er skrevet og forbundet sammen med .json og .tmx filer fra et eksternt program der hedder "Tiled". I tiled kan du lave grafik, og jeg har brugt det til at lave banerne til mit spil. 

Her ses et billede fra Tiled, hvor mit første level er:
![](https://image.prntscr.com/image/osj0cJHDQACBveh8K3jVjQ.png)

Jeg har brugt Tiled til 2 forskellige ting - object og tile layers. I tile layers, som er vist på billedet, vises der at jeg har indsat tiles fra et tileset jeg har downloaded, hvor jeg modelerer banen som jeg vil have den.
Efterfølgende har jeg været inde i "Object Layeret", hvor jeg bestemmer hvilken type hvert tile skal have. F.eks. skal platformene havde typen "Platform" - disse typer har jeg efterfølgende indsat i en ENUM klasse, og lavet en @Spawns metode i mit program, for at bestemme hvilke egenskaber typen skal have. 

Her ses en @Spawns metode:
![](https://image.prntscr.com/image/jEVsRxhWQl67ZlwcS7E2ww.png) 

SpawnData giver væsentlige egenskaber til objektet, der er selvfølgelig typen "Platform", som jeg også har defineret i min ENUM klasse, herefter har jeg typecastet højden og bredten af typen til integer, gjort så objektet er solidt (PhysicsComponent), og til sidst bygges objektet. Når man har gjort det på denne måde, gøres dette til gældende for alle objekter med typen "Platform" - så alle andre tiles jeg har defineret i Tiled som "Platform" får altså også disse egenskaber. 

Denne metode har jeg brugt til alle forskellige typer af objekter jeg har i mit spil - door, enemy, coin, player. Dog har de hver deres unikke egenskaber. 

Her ses min @Spawns til min ene enemy (der er både enemy og enemy1, som er to forskellige typer enemy):
![](https://image.prntscr.com/image/bp9UASNtRn6x13raj_NeUQ.png)

Her starter jeg igen ud med at definere typen "Enemy", som er i min ENUM klasse. Herefter definerer jeg hitboxen, altså hvor tæt man skal være på objektet for at kollidere med det - dette er relevant, da du "dør" hvis du rammer en fjende. Yderligere skal man kunne kollidere med det, derfor CollidableComponent(true) - uden dette, ville man bare kunne skubbe objektet rundt, som det passer en. Yderligere har jeg en klasse der hedder "EnemyControl" hvor jeg har defineret hvad objekter af typen "Enemy" skal gøre. 

Her ses min enemycontrol klasse:
![](https://image.prntscr.com/image/RQBfMVgJRJ_J4eyuGKm3PA.png)
Her starter jeg ud med at lave definere en boolean, som skal se om en enemy bevæger sig. Dette er først relevant senere i koden. Jeg har efterfølgende lavet to AnimationChannels, som skulle være hhv. idle og walk - dette er relevant, fordi jeg har givet "Enemy" en "sprite", med flere frames - som kan ses på de næste to linjer. Her starter jeg ud med at definere de to animationchannels - dette er betydende for, hvordan spriten skal se ud, når den er i bevægelse eller når den er idle. 

![](https://image.prntscr.com/image/fI6f6xa4TBmRByHey0x2Ow.png)

Dette er matt.png, som er 132x42. 

Størrelsen er betydende, når du skal definere hver frame for bevægelsen af spriten - jeg har her 4 frames, som hver er 33x42, hvilket er width og height i koden. Herefter definerer jeg hvor lang tid hver frame skal være i bevægelse, hvilket er 1 sekund. Da alle 4 frames i dette eksempel er den samme, sætter jeg blot Start og Endframe til at være 1 (det første frame). Jeg har valgt at gøre det på denne måde, grundet at hvis jeg kun havde en .png fil med 1 frame, ville det enten vise dele eller slet ingenting af denne frame. På denne måde får jeg lavet spriten på den måde som jeg vil have. 

Jeg har gjort det på denne måde, da det også er sådan jeg har defineret min player sprite, men da denne har forskellige frames ville den se anderledes ud i koden. Den har 4 forskellige frames, og startframe og endframe for min player sprite er anderledes (1,1 og 0,3).

Efterfølgende har jeg tilføjet en funktion til min enemy - en jumptimer, som gør at enemies vil hoppe på et interval. Der skal "captures" hver gang et objekt har hoppet, da dette starter timeren på ny, så det rette interval opnåes. Dette har jeg sat til at være 3 sekunder. Herefter bruges min boolean fra tidligere til at definere hvilken animationchannel der skal bruges. Til sidst defineres der hvad der skal ske, når objektet skal hoppe - dets Y-koordinat sættes til -300, hvilket gør at den hopper opad. 

Størstedelen af min playercontrol klasse er det samme, som enemy klassen, og jeg vil derfor kun lige forklare det der er unikt for playerklassen - hvilket er movement. 

![](https://image.prntscr.com/image/0fhwccFvRX22qVdeXTIfGQ.png)

Her ses koden for hvad der skal ske, når karakteren skal bevæge sig. 
Når man trykker på A (venstre) skal karakteren flytte sig -125X - hvilket betyder 125 pixels til venstre. "SetScaleX(1/-1)" vender karakteren mod den side, som man flytter sig. Det samme er gældende når man trykker på D, udover at man da bevæger sig den anden vej. Når man hopper har jeg lavet et if-statement, der finder ud af, om karakteren er i bevægelse op af Y-aksen. Hvis den ikke er (velocityY == 0), tillades et hop. Da sættes karakteren til at hoppe 400 pixels op. Til sidst er blot en simpel funktion, der gør at man kan stoppe sin karakter på stedet (hvis man er midt i et hop, falder man blot ned hvor man stoppede). 

# Når man starter spillet:

![](https://image.prntscr.com/image/80tod7TeT6O284shs9WidQ.png)

Det første der sker, når koden køres, er at der åbnes en vindue. Her et størrelsen defineret, og der sættes en titel på vinduet (Basic Game).

![](https://image.prntscr.com/image/wPdnLZ7gTg_cpzaPV9658w.png)

Her vises, hvordan man som player styrer sin figur i spillet. Det er blot når man trykker på en af de respektive knapper, går man den vej, stopper eller hopper. Lige med undtagelse af R - hvis man trykker på R, bliver man respawned i starten af banen. Denne kan f.eks. bruges hvis du ryger ud fra banen, og ikke har lyst til at skulle genstarte spillet. 

![](https://image.prntscr.com/image/k9tcNv-8S8e7_-TfVBBUPg.png)

Dette er koden, som er det første der sker når man starter spillet. Først indlæses hvilket map man starter på - dette er BasicGame.json, som er vist i Tiled tidligere. Dette map skiftes hver gang man går igennem en dør. 

Herefter defineres grænserne for, hvordan man ser inde i banen. Dette sættes blot til nogle koordinater, og så er du låst fast til kun at kunne se inde for visse grænser. Herefter låses kameraet fast til spilleren, så kameraet følger spilleren. Til sidst "spawnes" der to enemies, som jeg har forklaret hvordan fungerer tidligere. Disse bliver spawned på nogle koordinater, og så står de der og laver deres funktion. 

Hvor disse fjender spawner i hvert niveau er forskelligt.

![](https://image.prntscr.com/image/8v5Za6H0S_2S-Yq8-8KK4A.png)

Her ses mine collisionhandlers - koden der gør, at der sker noget når spillere kollidere med objekter. Her ses både enemy samt coin.

Når en spiller kollidere med en enemy får man første en messagebox op på skærmen, som fortæller dig "You have died!" - efterfølgende respawner spilleren, i starten af banen. Dette er gældende for alle baner, og både når man rammer enemy eller enemy1. 

Den anden collisionhandler er når man kollidere med coins i banen. Det første der sker, er at coinen fjernes fra banen. Dette er så man ikke kan samle den samme coin to gange i samme spil. Herefter bliver der i konsollen printet at man har samlet en coin. Til sidst har jeg en UI, som tæller hvor mange coins man har samlet, i øverste venstre hjørne. Den sidste linje kode fortæller UIen at der er samlet en coin, og den øger derfor mængden af coins man har samlet med +1. 

![](https://image.prntscr.com/image/QDDOnaPcS5qEDrB9BzGjgw.png)

Her ses collisionhandler mellem spiller og dør. Her er både for første og andet level. Først får du en besked op på skærmen om at du har klaret det respektive level. Herefter sættes der et nyt map - dette er så BasicGame2.json, som er mit andet map jeg har lavet i Tiled. Herefter bliver spilleren repositioned til det nye map, og til sidst spawnes der nogle fjender i banen. 

Det er det samme der sker, når spilleren går igennem de andre døre, med den eneste forskel er at det er et nyt map, og at der spawnes andre enemies (både af type, og deres placering i banen) - som kan ses i nederste del af koden, hvor der både er enemy og enemy1 spawnet i den nye bane. 

Når spilleren går igennem objektet "Door5" som er døren i level 6, kommer der en besked op på skærmen, der fortæller dig at du har klaret spillet. Spillet er WIP, og der er derfor kun 6 levels indtil videre, med mulighed for at udvikle flere baner. 