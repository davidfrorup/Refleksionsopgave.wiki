## Målpinde for Grundlæggende programmering:

**1. Lærlingen kan anvende et programmeringssprog til at udarbejde mindre konsolprogrammer, herunder fejlfinde og teste dem.**

**2. Lærlingen kan vælge en hensigtsmæssig datatype til en opgave.**

**3. Lærlingen kan oprette og gøre brug af både enkelt- og multidimensionelle arrays.**

**4. Lærlingen kan erklære og anvende simple metoder.**

**5. Lærlingen kan diagrammere sit arbejde.**

**6. Lærlingen kan benytte forskellige kontrolstrukturer.**

**7. Lærlingen kan erklære og bruge variable samt konstanter.**

**8. Lærlingen kan redegøre for brugen af kodekommentar.**

**9. Lærlingen kan versionsstyre sit arbejde.**

**10. Lærlingen kan benytte et debugging-værktøj.**

**11. Lærlingen kan vælge hensigtsmæssige datatyper til variable og metoder.**

**12. Lærlingen kan erklære og oprette metoder i et objekt med og uden returværdi og parametre, samt gøre brug af disse.**
>
>
>
>
>
>
>
>

## Aflevering:
[Værksteds app](https://github.com/davidfrorup/V-rkstedsBilRegistreringsApp)

## Besvarelse:

**1. Lærlingen kan anvende et programmeringssprog til at udarbejde mindre konsolprogrammer, herunder fejlfinde og teste dem.**
- I grundlæggende programmering gjorde vi brug af Visual Studio, hvor vi brugte C# til at udarbejde vores konsolprogrammer, samt til at fejlfinde og teste dem.

**2. Lærlingen kan vælge en hensigtsmæssig datatype til en opgave.**
- I C# blev vi introduceret til datatyper som:
String, char, bool, DateTime, int og double.

**3. Lærlingen kan oprette og gøre brug af både enkelt- og multidimensionelle arrays.**
- Først blev vi introduceret til enkelte arrays, som bruges til at lagre flere values i en enkelt variabel. Her lærte vi også om lister.
![image](https://github.com/davidfrorup/Refleksionsopgave/assets/7168923/a1a722fe-0b8e-406c-be15-7a22ae736b5e)

For at lave en todimensionel tabel, eller større, skal man gøre brug af multidimensionelle arrays, hvilket afgøres ved brugen af ",".

![image](https://github.com/davidfrorup/Refleksionsopgave/assets/7168923/439b70f0-bdc4-4951-897b-362d343211a7)

Det vil altså sige, for at lave et to dimensionelt array, skal man sætte ét komma i [,] 

int[,] numbers = { {1, 4, 2}, {3, 6, 8} };

Og hvis man så vil gøre det større, tilføjer man ekstra kommaer, altså vil en tredimensionelt array se således ud [,,] osv..

**4. Lærlingen kan erklære og anvende simple metoder.**
- En metode er en blok af kode, som kun bliver kørt, når den bliver kaldt på. Et eksempel kunne være:

![image](https://github.com/davidfrorup/Refleksionsopgave/assets/7168923/084cc827-7c92-413d-baa8-498a172e2ac0)

En metode defineres af, at den har følgende parameter "()" efter metodens navn.

For at kalde på en metode gør man følgende:

![image](https://github.com/davidfrorup/Refleksionsopgave/assets/7168923/adeb7453-cbe9-4b48-9c56-937df0a7d7b0)

**5. Lærlingen kan diagrammere sit arbejde.**

- Vores første introduktion til diagrammer var at lave et flowchart af et sænke slagskibs spil og derfor lavede jeg følgende diagram:

![image](https://github.com/davidfrorup/Refleksionsopgave/assets/7168923/79a2d587-0fe0-4c59-be59-fd288952c9a5)

**6. Lærlingen kan benytte forskellige kontrolstrukturer.**

- Vi blev introduceret til forskellige kontrolstrukturer, så som if-statements og loops.

**7. Lærlingen kan erklære og bruge variable samt konstanter.**

- 

**8. Lærlingen kan redegøre for brugen af kodekommentar.**

- 

**9. Lærlingen kan versionsstyre sit arbejde.**

**10. Lærlingen kan benytte et debugging-værktøj.**

**11. Lærlingen kan vælge hensigtsmæssige datatyper til variable og metoder.**

**12. Lærlingen kan erklære og oprette metoder i et objekt med og uden returværdi og parametre, samt gøre brug af disse.**

```mermaid
classDiagram
      Animal <|-- Duck
      Animal <|-- Fish
      Animal <|-- Zebra
      Animal : +int age
      Animal : +String gender
      Animal: +isMammal()
      Animal: +mate()
      class Duck{
          +String beakColor
          +swim()
          +quack()
      }
      class Fish{
          -int sizeInFeet
          -canEat()
      }
      class Zebra{
          +bool is_wild
          +run()
      }
```

```mermaid
graph LR
A[Hard edge] -->B(Round edge)
    B --> C{Decision}
    C -->|One| D[Result one]
    C -->|Two| E[Result two]
```