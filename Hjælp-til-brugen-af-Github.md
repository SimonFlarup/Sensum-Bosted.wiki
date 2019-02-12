# Hjælp til brugen af GitHub

## Forord
Jeg har forsøgt at lave en kort forklaring over funktionaliteten af GitHub, da jeg tænker det kan være lidt intimiderende at bruge her i starten. Et hurtigt råd er at i ikke kan komme til at gøre noget forkert. Vi kan altid finde tidligere versioner af alt frem igen. 

Jeg håber det er til at forstå og ellers så må vi ændre i den som vi kommer videre i projektet. Jeg er helt sikker på at det hele giver mening når vi har fået brugt det.

GitHub selv har også en god liste over termer: https://help.github.com/articles/github-glossary/

##### Note
Denne side beskriver ikke noget om selve **Git**, altså hvordan man henter eller ligger ny kode op på Github. Jeg regner med at lave en side til det, med udgangspunkt i GitHub Desktop applikationen. Meget af informationen her burde også komme i programmeringstimerne.

## Introduktion

GitHub er først og fremmest en hjemmeside: https://github.com derudover er GitHub også en service, som giver os et sted at gemme og holde styr på vores kode.

GitHub er en af mange forskellige services som gøre brug af version styrings systemet **Git** heraf navnet **Git**Hub som antyder at denne side er et samlingssted for version styrings systemet.

## Funktionalitet på github.com
GitHub har en grafisk tilgang, den som du er tilgået via din browser nu her. GitHub har også en tekstbaseret adgang som tillader at du kan hente og lægge filer op. (Oftest kode eller tekstfiler)
### Repositories
_Repositories_ er den lokation hvor alle filer i et givent projekt er gemt. Semesterprojektet er et repository, og i dette repository vil alt der omhandler kodningen m.v af projektet være at finde.

#### Forking
At _fork_ et repository betyder kort sagt at man laver en kopi af hele repository. Bruges oftest i open source projekter når man ønsker at lave ændringer til kildekoden, men ikke nødvendigvis har adgang til at ændre i selve kildekoden. F.eks. hvis vi lod en anden gruppe se vores repository, men ikke lod dem ændre noget, så ville de kunne lave en _fork_ også har de en præcis kopi af vores, men de kan gøre som de vil nu uden at påvirke vores filer.

#### Branches
Tænker man et repository som et træ, så indeholder et repository altid en stamme eller en base. Dette er i vores repository _master branch_ og det rundt om denne gren at vi udvikler videre. Til at starte med har jeg tilføjet kilde koden til _master branch_. Ud over _master branch_ kan man lave mange andre grene, disse grene kan udspring, altså basere sig på _master branch_ eller fra andre grene hvis der eksisterer sådan nogle. Funktionaliteten med _branches_ er at man isolerer den kode man er ved at arbejde på, så man i teorien står med to kopier af kilde koden, den originale i _master branch_ og kopien man arbejder med i en anden branch. Dette er et centralt aspekt i version styrings systemet **Git**

Når man er færdig med at kode ændringer, og man har tjekket for fejl osv. så kan man flette de to _branches_ sammen på en kontrolleret måde. Dette gøres med såkaldte pull requests (forkortet _PR_) mere om dem senere.

##### Note
Den nuværende tilstand af dette repository har to _branches_:
* master
* prototype-fighting

Master indeholder kildekoden: World of Zuul i et NetBeans projekt og intet andet
Prototype-fighting indeholder foruden alt i Master også de ændringer jeg har lavet på koden. Dette inkluderer:
* En main metode der opretter et game objekt og starter spillet.
* En prototype på et kampsystem ud fra vores brainstorm
* En main metode til at starte den ovenstående prototype
* En klasse der formaterer tekst på en grafisk måde

Dette er et godt eksempel på brugen af branches, og vil også være en del af det korrekte flow i forhold til at tilføje ændringer til vores kode (Mere om det i Pull Requests).

### Navigere i et repository
Et repository kan indeholde 6 tabs (7 hvis man er ejeren)
* Code
* Issues
* Pull requests (PR)
* Projects
* Wiki
* Insights
* Settings (Kun for ejeren)

Man har som ejer af et repository mulighed for at skjule nogle af disse tabs.

#### Code
_Code_ indeholder en oversigt over alle filer i et repository. Filerne er opstillet meget lig en almindelig stifinder (Explorer). I dette repository vil opstillingen være afhængig af den måde NetBeans organiserer koden. Derfor findes selve filerne med koden i mappen _src/semestreprojekt_

Der findes en oversigt over filer for hver _branch_ i et repository

#### Issues
Github beskriver selv issues sådan:
> Issues are used to track todos, bugs, feature requests, and more. As issues are created, they’ll appear here in a searchable and filterable list.

Som navnet antyder er denne tab til for at oprette, håndtere, diskutere og løse problemer med ens kode. Man bruger denne tab til at oprette _issues_ på blandt andet:
* Fejl / bugs
* Manglende planlagt funktionalitet
* Ønsket ny funktionalitet

Når en _issue_ er blevet oprettet har man mulighed for at:
* Kommentere
* Tildele personer dette problem
* Tildele det et tag for bedre at skelne mellem forskellige typer af problemer. (Der findes en række prædefinerede tags, der vil hjælpe på forståelsen for dette)
* 
* Tildele en _milestone_
* Subscribe på dette problem, således at du kan få notifikationer ved ændringer.

#### Pull requests
Pull requests forholder sig til den process i **Git** som omhandler _merges_ altså at sætte noget sammen.
Pull requests kan virke som en lidt misvisende betegnelse i forhold til det koncept i **Git**, der hedder **Pull**
Disse laves ud fra en _branch_ eller _fork_ og det _branch_ man ønsker at flette ind i.
En pull request giver et overblik over ændringer foretaget mellem den base man har valgt (Den _branch_ man ønsker at flette ind i) og den _branch_ eller _fork_ man ønsker at flette med. Formålet med en pull request er at gennemføre et kode review på de nye ændringer og sikre sig at de passer ind i ens base. Man kan her diskutere ændringerne og se hvilke ændringer (commits) der er lavet på den _branch_ eller _fork_ man vil flette med.

Til sidst kan man vælge at _merge_ ændringerne til basen. Nogen gange kan dette gøres automatisk af GitHub. Dette kun i tilfælde hvor der ikke er nogle konflikter. Hvis der er nogle konflikter skal man først tage stilling til hvilken version af den eller de filer som har konflikter der skal beholdes.

##### Note
Pull requests vil blive noget, vi bruger rigtig meget i forbindelse med synkronisering af kode lavet af os, hver for sig. Fordelen er at i stedet for at _commit_ direkte til _master branch_ så laver man sin egen _branch_ med et deskriptivt navn der beskriver kort og præcist de ændringer der laves på koden. Herefter laver man en _PR_ (pull request) hvorefter vi andre kan review ændringerne og derefter beslutte om vi er parate til at flette ændringerne ind i _master branch_.

#### Projects
**Kommer senere**

I korte træk, en opslagstavle for _To-Do_ _In-Progress_ og _Done_

#### Wiki
**[Undladt]**

#### Insights
**[Undladt]**

I korte træk, statistik for et repository.

#### Settings
**[Undladt]**
Lav eventuelt et privat repository selv for at se indholdet af denne.

## Flere koncepter:

### Milestones
**Kommer senere**

I korte træk, en måde at holde styr på fremskridt.

### Revision / History
Alt på GitHub har en historik. Du kan altid tjekke historikken på en fil, sammenligne og rulle tilbage.

## Yderligere hjælp
GitHub har selv en udførlig guide til alt, som kan findes her: https://help.github.com/

Brug for at forstå arbejdsgangen med Git og GitHub? Se dette flow: https://help.github.com/articles/github-flow/

Derudover findes der også et utal af guides, videoer og ELI5 (**E**xplain it **L**ike **I**'m **5** [years old]) ved en hurtig søgning på google (Duckduckgo, Bing, etc... 😛)

