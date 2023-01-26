Bij het bouwen ben ik begonnen met een navigatie. Dit vond ik eigenlijk al best ingewikkeld, omdat ik mobile first ben gaan bouwen. Dit was even schakelen. Daarna heb ik mij gefocust op het maken van de illustratie van de homepage. Hier heeft uiteindelijk erg veel tijd in gezeten. Ik heb voor de homepage eerst een afbeelding gebruikt, zodat ik verder kon met het bouwen. 

<h3>HTML</h3>
Ik heb geprobeerd gestructureerd te werken met een nette structuur in de code door middel van comments. In dit volgende voorbeeld zie je de html code voor de team slider en zie je hoe ik met gebruik van comments de structuur overzichtelijk probeer te houden. 
<br>

```html

  <!--===== TEAM SECTION ======-->
        <section class="team" id="team">
            <h2 class="team__title">Team</h2>

            <div class="team__container container swiper-container">
                <div class="swiper-wrapper">

                    <!--==================== MEES ====================-->
                    <div class="team__card swiper-slide">
                        <img src="assets/mees1.png" alt="" class="team__img">
                        <div class="team__data">
                            <h2 class="team__title">Mees</h2>
                            <h3 class="team__description">meesmw@gmail.com</h3>
                        </div>
                    </div>

                    <!--==================== JESSE ====================-->
                    <div class="team__card swiper-slide">
                        <img src="assets/jesse.png" alt="" class="team__img">
                        <div class="team__data">
                            <h2 class="team__title">Jesse</h2>
                            <h3 class="team__description">jesse?@gmail.com</h3>
                        </div>
                    </div>

                    <!--==================== TIMO ====================-->
                    <div class="team__card swiper-slide">
                        <img src="assets/timo.png" alt="" class="team__img">
                        <div class="team__data">
                            <h2 class="team__title">Timo</h2>
                            <h3 class="team__description">timonathan1@gmail.com</h3>
                        </div>
                    </div>
                </div>
            </div>
        </section>
```



In de testomgeving heb ik met Javascript een multistep een vragenlijst gemaakt. Dit was erg lastig en ben ook nog niet tevreden met het resultaat. De vragenlijst werkt in ieder geval wel en als je op de 'gereed' knop klikt, ga je uiteindelijk naar de pagina waar het product staat wat uit de test kwam.

De animatie waardoor de vragenlijst beweegt en slide heb ik met de volgende code gedaan: