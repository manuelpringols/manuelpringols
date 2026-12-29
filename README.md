<img src="assets/testata-fungo.svg" width="100%" alt="Un fungo atomico si alza sulla frequenza 140.85, Yoshi sotto tira fuori la lingua: costruisco cose che funzionano. Dietro, in rosso e sbarrato: male">

Due o tre anni di studio serio, su manuali e corsi, mentre lavoravo alle macchine CNC. **Certificazione Oracle Java Foundations** per le basi. **Java e Spring Boot** sono la parte che so meglio: API REST, Spring Security con JWT, JPA e Hibernate, MySQL e PostgreSQL. **ServiceNow** è il lavoro di tutti i giorni. Lato front-end **Angular**, TypeScript, Ionic e Capacitor per il mobile, Firebase, poi JavaScript puro, HTML, CSS, Three.js e shader GLSL. Sotto c'è **Linux**, Arch e Ubuntu: Bash, Docker, Nginx, VPS, firewall, WireGuard. **Python** per automazione, OCR e scansioni di rete. Generazione di immagini in locale, su CPU. Git, Maven, npm, LaTeX quando serve. Adesso la **sicurezza**: reti, pentest, eJPT in preparazione. Tutto quello che non è lavoro è esercizio di stile, per dimostrare che so. Continuo a farne.

<samp><b>Lavoro perché mi piace.</b> Il resto è qui sotto.</samp>

<a href="https://manuelpringols.github.io/SitoCurriculumV2/"><img src="assets/loghi/curriculum.svg" height="50" alt="Curriculum"></a>

<samp><a href="https://manuelpringols.github.io/SitoCurriculumV2/">In 3D</a>, perché in PDF ce l'hanno tutti.</samp>

<a href="https://manuelpringols.github.io/SitoCurriculumV2/"><img src="assets/sito-home.webp" width="100%" alt="Il mio curriculum in 3D: un sistema solare dove ogni pianeta è una sezione"></a>



<a href="https://manuelpringols.github.io/giolio-v2/"><img src="assets/loghi/giolio.svg" height="50" alt="Giolio"></a>

<samp>Un portfolio che si stropiccia. <a href="https://manuelpringols.github.io/giolio-v2/">Toccalo</a> e va in schegge.</samp>

<a href="https://manuelpringols.github.io/giolio-v2/"><img src="assets/giolio/giolio-schegge.webp" width="49%" alt="La copertina di Giolio esplode in schegge e si ricompone"></a> <a href="https://manuelpringols.github.io/giolio-v2/"><img src="assets/giolio/giolio-carta.webp" width="49%" alt="Una pagina di Giolio si apre da un foglio accartocciato e si riaccartoccia"></a>



<img src="assets/loghi/shooting.svg" height="88" alt="Shooting Oltresipario">

<samp><b>Zombie a San Leucio, in pixel art.</b></samp>

Lo facciamo in due, io e Licker ([Raitotokami](https://github.com/Raitotokami)). Il terzo è Claudio, che sarebbe Claude.

<img src="assets/giochi/gioco-liberade.webp" width="100%" alt="Il boss LiberAde attacca con la falce davanti alle vetrate del duomo">

<img src="assets/giochi/gioco-arrivo.png" width="49%" alt="L'arrivo a San Leucio al tramonto, tra gli zombie"> <img src="assets/giochi/gioco-zombie.png" width="49%" alt="Zombie poliziotti sparano davanti al Bar Sport">
<img src="assets/giochi/gioco-orso.png" width="49%" alt="L'orso si alza in piedi nel bosco"> <img src="assets/giochi/gioco-duomo.png" width="49%" alt="La facciata del duomo di notte">

<img src="assets/giochi/gioco-mammone.webp" width="100%" alt="Mammone, un gatto gigante viola, tira una zampata sotto la luna">

<samp><b>Il progetto è configurato apposta per Claudio.</b></samp>

Non gli scriviamo «fammi un gioco». Apre il repo e trova già tutto: chi siamo, come si lavora, cosa non si tocca.

- <samp><b>CLAUDE.md</b></samp> è la porta d'ingresso: il gioco, i vincoli, i comandi, le regole nostre. Si carica da solo a ogni sessione.
- <samp><b>metodo.md</b></samp> e <samp><b>codice.md</b></samp> dicono come si passa da una richiesta a un lavoro finito, e quali errori si fanno in silenzio.
- <samp><b>docs/</b></samp> è la memoria del progetto. L'indice è una tabella «dove guardare per…»: Claude cerca la riga che gli serve e legge solo quella. Il contesto costa.
- <samp><b>5 skill</b></samp>, cioè procedure da seguire passo passo: grafica, audio, quest, prestazioni sul telefono, impatto dei colpi.
- <samp><b>3 agenti</b></samp> che non si fidano uno dell'altro. L'art director vede solo gli screenshot e boccia. L'art fixer corregge. Il code reviewer legge il codice prima del commit e non può toccarlo.
- <samp><b>Scene, sprite e suoni</b></samp> nascono dal codice. Se una cosa è brutta si cambia il generatore, non il disegno.
- <samp><b>Un lavoro grosso, un piano. Un piano, una sessione.</b></samp> Mai due che scrivono insieme sugli stessi file.
- <samp><b>Finito vuol dire verificato.</b></samp> Uno script compila, rigenera, fa giocare il gioco da solo e scatta le foto. Il commit lo propone Claude, il sì lo diciamo noi.

<img src="assets/loghi/sprite-maker.svg" height="50" alt="Sprite Maker">

<samp><b>Gli strumenti che c'erano non ci bastavano, quindi ci siamo fatti il nostro.</b></samp>

Un editor di pixel art che gira nel browser. Disegni, animi, componi il livello a strati e lo esporti per Unity. I pezzi sono quelli del gioco e ognuno si cambia.

<img src="assets/giochi/sprite-maker.webp" width="100%" alt="Una strada di San Leucio che si compone un livello alla volta nell'editor Sprite Maker">

<samp><b>Poi c'è il live.</b></samp>

L'editor è anche un server MCP con 38 strumenti: matita, secchiello, livelli, libreria, anteprima, annulla. Claude usa gli stessi nostri, sullo stesso file.

Si apre <samp>localhost:8765/?live</samp> e si guarda. Un agente fatto apposta, `sprite-maker`, dice cosa sta per fare e poi lo fa, un pezzo alla volta. L'app lo segue in tempo reale: apre il progetto da sola, illumina i pixel appena cambiati e scrive sotto quello che lui sta pensando. Se sbaglia lo fermi, o annulli. Prima di salvare in libreria o esportare chiede l'ok.

<img src="assets/giochi/sprite-maker-live.webp" width="100%" alt="Claude disegna dal vivo nello Sprite Maker: prima un piccolo Mammone, poi la piazza del Duomo di notte con gli zombie">

<samp>Registrato dal vivo: qui Claude disegna un Mammone da zero, monta la piazza e ce lo mette dentro (è tutto d'esempio: questa scena nel gioco non c'è).</samp>

<img src="assets/loghi/immaginari.svg" height="50" alt="Immaginari">

<samp><b>Lo zombie slayer degli asset.</b></samp>

Una **VPS netcup** senza scheda video che macina immagini da sola. Dentro c'è **Stable Diffusion** su CPU: circa 4 minuti l'una, zero API a pagamento. Il prompt si monta a pezzi, soggetto, variante, inquadratura e stile, poi il risultato diventa pixel art con i colori del gioco. Adesso lavora per Shooting. Per un altro gioco si cambia la configurazione.

Io apro la pagina e decido. <samp><b>Tieni</b></samp> la salva, <samp><b>Scarta</b></samp> la butta, <samp><b>Sprite Maker</b></samp> la manda all'editor: da lì si importa già alla misura giusta e si mette nel livello.

<img src="assets/giochi/immaginari-galleria.webp" width="100%" alt="La galleria di Immaginari: ogni immagine generata ha accanto la versione in pixel art e i pulsanti Tieni, Sprite Maker e Scarta">

<img src="assets/loghi/local-ai.svg" height="50" alt="Local AI">

<samp><b>Per conto mio, un modello che gira in casa.</b></samp>

Sta su Ollama e a volte fa da server MCP a Claude. Lui si prende i riassunti, i log e la ricerca nei documenti, Claude ragiona e decide. Così non si spreca contesto e i dati privati restano in casa.

<b>Abbiamo progetti grossi e sogni ancora più grossi.</b><pre><i>Costruire il futuro, tenere vivo il passato.</i>[^1]</pre>

Per proposte di lavoro: [manuelpringols@gmail.com](mailto:manuelpringols@gmail.com).

[^1]: Snake, *Metal Gear Solid 2*.
