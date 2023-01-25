## Analyseren
Voor deze sprint moesten we een interactieve website ontwerpen voor de opdrachtgever. Ik ben verder gegaan met hetzelfde user story en een vragenlijst toegevoegd, met gebruik van formulier methode in html.Leden zullen een vragenlijst invullen om de eerste aanbevelingen te krijgen.

## Ontwerpen
Ik heb schets gemaakt van de vragenlijst en wat de interactie wordt door het gebruiken van de buttons en invullen van de vragen. 
de pagina's zijn gemaakt maar moet nog gekoppeld worden, voor toegankelijkheid wil ik nog een progressbar toevoegen voor screenreaders. 



![895C35D8-1857-4A01-B4A7-18ADE12AF24D](https://user-images.githubusercontent.com/94745953/208305575-f3b6930a-a35c-4be7-961b-a0166ea53245.jpeg)


<img width="1314" alt="Screenshot 2023-01-08 at 12 21 17" src="https://user-images.githubusercontent.com/94745953/211661263-f61a29ed-789d-49f3-b9f4-75bf17f38e45.png">

<img width="1120" alt="Screenshot 2023-01-10 at 22 26 48" src="https://user-images.githubusercontent.com/94745953/211666150-ca8c02a9-c122-4dee-89cc-afbffee6be6b.png">
<img width="1142" alt="Screenshot 2023-01-08 at 12 46 24" src="https://user-images.githubusercontent.com/94745953/211661275-8f960a51-57b0-4678-8871-bbc8309ff853.png">

<img width="1058" alt="Screenshot 2023-01-08 at 12 50 56" src="https://user-images.githubusercontent.com/94745953/211661285-356d6c25-11f5-4b10-b46c-5c51d3532b5d.png">
<img width="1139" alt="Screenshot 2023-01-08 at 12 45 47" src="https://user-images.githubusercontent.com/94745953/211661412-0d983617-055b-41e4-82c2-6f87af18a158.png">

## Bouwen

```
<form>
      <!-- Vraag 4 radio buttons -->
      <div class="container-form">
      <div class="question">
       <h1>
            Zoek je boeken in andere formaten zoals audio/e-boeken?
       </h1>
       <label for="required">verplicht</label>
          <div>
            <input id="radioButton" name="Field1" type="hidden" value="" />
            <div>
              <input
                id="Field1_0"
                name="Field1"
                type="radio"
                value="First Choice"
                tabindex="1"
                checked="checked"
              />
              <label class="choice" for="Field1_0">ja</label>
            </div>
            <div>
              <input
                id="Field1_1"
                name="Field1"
                type="radio"
                value="Second Choice"
                tabindex="2"
              />
              <label class="choice" for="Field1_1">nee</label>
            </div>
          </div>
        </fieldset>

        <div class="buttons">
          <button type="button" id="previous">Terug</button>
          <button type="button" id="next">Volgende</button>
        </div>
      
      </div>
  
![D8637DE4-9778-4B45-83CF-F2A799FEB89F](https://user-images.githubusercontent.com/94745953/214532599-c1b1d238-6682-493f-bb6f-5b65c8689644.jpeg)
![00BEA50E-01B5-4721-B884-CD6D105A3A06](https://user-images.githubusercontent.com/94745953/214532607-260b6886-68de-4a70-8eac-f34d939e640e.jpeg)
    </div>
    </form>
```
## Integreren
De site staat online op Github en kan worden bekeken.
(http://fix-flow-interactive-web.student.fdnd.nl)
## Testen

![00937163-184D-418D-A084-F81C59CE6B84](https://user-images.githubusercontent.com/94745953/214532703-864cda07-b2c4-4bbd-aaba-eeec3bf5b930.jpeg)
![321A07D4-89C9-4C13-B896-B84C3733D7B8](https://user-images.githubusercontent.com/94745953/214532719-1ee7f30f-e706-46ab-9574-7f7ddc338e4d.jpeg)






