# Zwevezele FPV

[Vlieg op het speelplein](https://bramgunst.github.io/zwevezele-fpv/)

## Free flight en Race

Bij **Drone** stel je de camerahoek in van 0° tot 60°. De browser onthoudt de hoek per controllerpreset. De standaard is 6°.

Kies **Race** voor de Boslus. Start vanaf de gewone plek en vlieg in de aangegeven richting door de limegroene poort. De klok start bij die eerste passage. Volg de stippellijn langs alle 26 poorten. Na de finish loopt de volgende ronde meteen door. Bij een gemiste poort vlieg je er opnieuw langs de voorkant door. R, disarmen of het menu openen breekt de lopende ronde af.

Je persoonlijk record en je snelste rondes blijven in deze browser bewaard. Online kiest de host de modus voor iedereen. Een moduswissel brengt iedereen terug naar de start. De ranglijst toont de beste rondetijd per aanwezige piloot in de huidige race. Het zijn tijden die de simulator van elke speler zelf meet.

## Samen vliegen

Kies **Multiplayer**, vul je pilootnaam in, kies een kleur en klik op **Lobby maken**.
Stuur de uitnodiging naar maximaal drie vrienden. Zij openen de link en kiezen **Meedoen** of vullen de code handmatig in. Kies daarna **Naar startmenu** en **Fly**. Naamlabels kun je in de lobby uitzetten. Drones vliegen door elkaar heen. Elke piloot kiest eigen bediening en beeldkwaliteit.

De eerste piloot host de sessie en houdt het tabblad actief. GitHub Pages levert de simulator. PeerJS Cloud helpt bij het opzetten van de WebRTC-verbinding. De host en gasten kunnen elkaars IP-adres zien. Deel de code alleen met vrienden. De pilootnaam, kleur en vluchtstatus gaan naar je medespelers. Sommige bedrijfsnetwerken, mobiele netwerken of firewalls blokkeren WebRTC. Als de host wegvalt kun je solo verder vliegen.

## Besturing

Gebruik een browser met hardwareversnelling. Op je telefoon kun je via **Controller** ook **Schermsticks gebruiken** kiezen. Draai je telefoon horizontaal en tik na **Fly** op **Arm**. Links bedien je gas en yaw, rechts pitch en roll. Bij loslaten gaat het gas naar nul.

Kies onder Drone de beeldkwaliteit. **Performance** gebruikt 530.000 splats (4,6 MB), **Medium** 3,1 miljoen (24 MB), **High** en **Max** de volledige 7,43 miljoen (71 MB). Max verhoogt de renderresolutie. De browser onthoudt je keuze. Wacht tot de laadbalk op 100% staat.

1. Sluit je RadioMaster met een USB-datakabel aan en kies **USB Joystick** op je zender. Beweeg een stick met het tabblad actief.
2. Kies **Controller → Sticks kalibreren**. Volg de aanwijzingen en sla je preset op. Je kunt ook een armschakelaar koppelen.
3. Klik op **Fly**. Zet gas onderaan en arm met de spatiebalk of je schakelaar.

Je preset en drone-instellingen blijven in deze browser op dit apparaat. Bij een volgend bezoek herkent de simulator een passende preset zodra de zender zichtbaar is. De offline versie heeft een eigen opslag.

**R** terug naar start · **Esc** menu · **L** lens · **O** OSD · **F** volledig scherm

Zonder zender kies je **Controller → Toetsenbord gebruiken**. Gebruik W/S voor gas, A/D voor yaw en de pijltjes voor pitch en roll.

[Credits en licenties van derden](THIRD-PARTY.txt)
