Bij het bouwen ben ik begonnen met een navigatie. Dit vond ik eigenlijk al best ingewikkeld, omdat ik mobile first ben gaan bouwen. Dit was even schakelen. Daarna heb ik mij gefocust op het maken van de illustratie van de homepage. Hier heeft uiteindelijk erg veel tijd in gezeten. Ik heb voor de homepage eerst een afbeelding gebruikt, zodat ik verder kon met het bouwen. 

<h3>HTML</h3>
Ik heb geprobeerd gestructureerd te werken met een nette structuur in de code door middel van comments. In dit volgende voorbeeld zie je de html code voor de team slider en zie je hoe ik met gebruik van comments de structuur overzichtelijk probeer te houden. 
<br>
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

<h3> CSS </h3>
Ook met de CSS heb ik mijn best gedaan om netjes en DRY te werken. Dit vind ik soms nog wel lastig. Ik heb de CSS per section gebouwd en ook met comments overzichtelijk proberen te maken. Ook heb ik gebruik gemaakt van variabelen voor de kleuren. De media queries zijn onderaan de code geschreven. 

```css

:root {
    /* COLORS */
    --spat: #7faec5;
    --lg-bg: #fafafa;
    --green: #4ecd5d;
    --darkblue: #384b61;
}
```