# Hjælp til brugen af Git
## Forord
Jeg har forsøgt at lave en kort forklaring over funktionaliteten af **Git** via GitHub Desktop, da jeg tænker det kan være lidt intimiderende at bruge her i starten. Et hurtigt råd er at i ikke kan komme til at gøre noget forkert. Vi kan altid finde tidligere versioner af alt frem igen.

Jeg håber det er til at forstå og ellers så må vi ændre i den som vi kommer videre i projektet. Jeg er helt sikker på at det hele giver mening når vi har fået brugt det.

GitHub selv har også en god liste over termer: https://help.github.com/articles/github-glossary/

Vær opmærksom på at hele denne side tager udgangspunkt i at vi bruger et grafisk interface til at gøre brug af **Git** kommandoer, der er derfor ikke forklaringer på hvordan man bruger **Git** gennem en kommandopromt. Et cheat sheet til disse kommandoer kan findes fra [GitHub](https://education.github.com/git-cheat-sheet-education.pdf) og fra [BitBucket](https://www.atlassian.com/git/tutorials/atlassian-git-cheatsheet) (En konkurrent til GitHub)

## Introduktion
**Git** er skabt af Linus Thorvalds med hovedformålet at styre udviklingen af Linuxkernen. Denne baggrund gør at **Git** traditionelt er tekstbaseret via command line interface (CLI). For at gøre det hele lidt lettere for os findes der dog et utal af klienter der giver et brugerinterface til alle de kommandoer **Git** implementerer. 

## Brugen af Git via GitHub Desktop
Når vi arbejder med selve udviklingen af kode sker dette i NetBeans 8.2, inden vi kan begynde at arbejde på noget kode skal vi først have hentet den nyeste version af koden direkte fra GitHub.com. Dette klarer vi via **Git** gennem GitHub Desktop. I hele forståelsen for denne process er det vigtigt at forestille sig at GitHub Desktop laver en lokal kopi af det repository der er på GitHub.com.

De vigtigste kommandoer via **Git** som vi kommer til at bruge gennem GitHub Desktop vises illustrativt på denne tegning:
![](https://illustrated-git.readthedocs.io/en/latest/_images/git-flows.svg)
Alle objekter på illustrationen vil blive forklaret længere nede.

### Hent GitHub Desktop
Du kan hente GitHub Desktop clienten til Windows eller macOS via https://desktop.github.com/ helt gratis

### Remote (Repository)
Dette er stedet hvor vi samler al koden til deling, i vores tilfælde via GitHub.com

### (Local) Repository
Dette er det eller de repositories som er oprettet eller klonet til vores lokale maskine.

### Index
En fil der holder styr på hvilke ændringer vi ønsker at gennemføre. F.eks. Vi har ændret to filer Game.java og Parser.java, vi er dog ikke helt færdige med Parser.java så denne ønsker vi ikke at sende videre endnu. Vi kan derfor fortælle GitHub Desktop at denne fil skal undlades i det næste __commit__.

### Workspace
Selve den fysiske position af filerne på din harddisk. Du vil når en fil er i __workspace__ så kan du se den i din stifinder (Explorer)

### Fetch/clone
Fetch eller clone tager den nuværende version af alle filer i et givent branch af et repository og gemmer dem i et lokalt repository. Man bruger oftest denne funktion inden man lavet et __push__ for at tjekke om andre har lavet noget nyt i den tid mellem du først hentede filerne fra GitHub.com og du blev klar til at gemme ændringerne på GitHub.com

### Checkout
Checkout sender filerne fra det lokale repository ned i __workspace__, hvorfra man nu kan ændre i filerne lokalt.
Denne handling udføres automatisk af GitHub Desktop.

#### OBS 
Denne funktion vil overskrive filerne i dit __workspace__ og du kan derfor risikerer at miste noget arbejde, da **Git** eller GitHub Desktop først holder styr på versioner af filer når der er lavet et __push__ eller et __commit__.
Da GitHub Desktop automatisk udfører denne handling ved et Fetch overskrives filer ikke. Du vil heller ikke kunne få GitHub Desktop til at lave et Checkout, uden at bruge kommandopromten. 

### Pull
Som illustrationen viser så er Pull bare en måde at gøre Fetch/clone og Checkout på med en kommando. Vær obs. på faren ved Checkout når du gør dette.

Pull er en god idé at gøre når man starter med at arbejde på koden, så er man sikker på at ens lokale version er den samme som den på GitHub.com

### Add
Add fortæller **Git** at den eller disse filer man __Add'er__ skal medtages i det næste _commit_. Man fortæller altså GitHub Desktop at man har lavet ændringerne i filerne fra __workspace__ og at GitHub Desktop skal tage dem med i næste commit.

GitHub Desktop holder selv styr på add kommandoen og du skal derfor ikke gøre noget. For at fjerne en fil fra index kan man uncheck filen.

### Commit
Commit gemmer de ændringer der er angivet i _index_ i det lokale repository, et commit skal for samarbejdets skyld **ALTID** have en kort men præcis beskrivelse af ændringerne. Da vi koder på engelsk, så skrives disse også som udgangspunkt på engelsk (Men vi kan godt aftale at skrive på tysk, hvis det skulle være et ønske).
Når man har lavet et commit så kan GitHub Desktop holde styr på ændringerne, og man kan herefter finde gamle versioner af filer frem.

### Push
Det sidste step i GitHub Desktop er push. Denne kommando fletter det lokale repository sammen med det på GitHub.com

### Workflow
Jeg anbefaler helt klart denne help article fra GitHub.com når det kommer til at arbejde med **Git** i GitHub: https://guides.github.com/introduction/flow/

### Visuel GitHub Desktop gennemgang
https://imgur.com/a/Qbyxp8Z
