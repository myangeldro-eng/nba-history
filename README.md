
<html lang="el">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NBA - Η Ιστορία του Μπάσκετ</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background: #101010;
    color: white;
    font-family: Arial, sans-serif;
}

header {
    background: #080808;
    padding: 22px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    color: #ed4035;
    font-size: 32px;
    font-weight: bold;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 20px;
}

nav a:hover {
    color: #ed4035;
}

.hero {
    height: 550px;
    background:
    linear-gradient(90deg, rgba(0,0,0,.9), rgba(0,0,0,.3)),
    url("https://images.unsplash.com/photo-1546519638-68e109498ffc?w=1600")
    center/cover;
    display: flex;
    align-items: center;
    padding: 8%;
}

.hero h1 {
    font-size: 75px;
    line-height: 1;
    margin-bottom: 20px;
}

.hero h1 span {
    color: #ed4035;
}

.hero p {
    color: #ddd;
    font-size: 18px;
    max-width: 500px;
    line-height: 1.7;
}

.button {
    display: inline-block;
    background: #ed4035;
    color: white;
    padding: 15px 25px;
    margin-top: 25px;
    text-decoration: none;
    font-weight: bold;
}

section {
    padding: 75px 10%;
}

h2 {
    font-size: 40px;
    margin-bottom: 20px;
}

h2 span {
    color: #ed4035;
}

.about {
    background: #1b1b1b;
}

.about-content {
    display: flex;
    gap: 35px;
    align-items: center;
}

.about-content img {
    width: 50%;
    border-radius: 8px;
}

.about-content p {
    color: #bbb;
    line-height: 1.9;
    margin-bottom: 15px;
}

.timeline {
    border-left: 3px solid #ed4035;
    padding-left: 25px;
    margin-top: 35px;
}

.event {
    margin-bottom: 35px;
}

.event h3 {
    color: #ed4035;
    font-size: 27px;
    margin-bottom: 8px;
}

.event p {
    color: #bbb;
    line-height: 1.7;
}

.players {
    background: #1b1b1b;
}

.player-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
    margin-top: 35px;
}

.card {
    background: #292929;
    border-radius: 8px;
    overflow: hidden;
    transition: .3s;
}

.card:hover {
    transform: translateY(-8px);
}

.card img {
    width: 100%;
    height: 230px;
    object-fit: cover;
}

.card-content {
    padding: 20px;
}

.card h3 {
    font-size: 23px;
    margin-bottom: 10px;
}

.card h4 {
    color: #ed4035;
    margin-bottom: 12px;
}

.card p {
    color: #bbb;
    line-height: 1.6;
}

.stats {
    background: #ed4035;
    display: flex;
    justify-content: space-around;
    text-align: center;
    padding: 45px 5%;
}

.stats h2 {
    font-size: 45px;
    margin: 0;
}

.stats p {
    font-size: 13px;
}

.final {
    text-align: center;
    background:
    linear-gradient(rgba(0,0,0,.85), rgba(0,0,0,.9)),
    url("https://images.unsplash.com/photo-1504450758481-7338eba7524a?w=1500")
    center/cover;
}

.final p {
    color: #bbb;
    line-height: 1.8;
    max-width: 700px;
    margin: auto;
}

footer {
    background: #080808;
    text-align: center;
    padding: 30px;
    color: #888;
}

footer span {
    color: #ed4035;
}

@media(max-width: 750px) {
    header {
        flex-direction: column;
        gap: 20px;
    }

    nav a {
        margin: 0 7px;
        font-size: 13px;
    }

    .hero h1 {
        font-size: 48px;
    }

    .about-content {
        flex-direction: column;
    }

    .about-content img {
        width: 100%;
    }

    .player-grid {
        grid-template-columns: 1fr;
    }

    .stats {
        flex-wrap: wrap;
        gap: 25px;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">NBA.</div>
    <nav>
        <a href="#history">ΙΣΤΟΡΙΑ</a>
        <a href="#timeline">ΧΡΟΝΟΛΟΓΙΟ</a>
        <a href="#players">ΠΑΙΚΤΕΣ</a>
    </nav>
</header>

<div class="hero">
    <div>
        <h1>THE HISTORY<br>OF <span>NBA.</span></h1>
        <p>
            Από το 1946 μέχρι σήμερα, το NBA έχει χαρίσει
            στον κόσμο μερικές από τις πιο απίστευτες
            στιγμές στην ιστορία του αθλητισμού.
        </p>
        <a href="#history" class="button">ΑΝΑΚΑΛΥΨΕ ΤΗΝ ΙΣΤΟΡΙΑ</a>
    </div>
</div>

<section class="about" id="history">
    <h2>Η ΓΕΝΝΗΣΗ ΤΟΥ <span>NBA</span></h2>

    <div class="about-content">
        <div>
            <p>
                Το NBA δημιουργήθηκε στις 6 Ιουνίου 1946
                με την ονομασία Basketball Association of America.
            </p>

            <p>
                Το 1949, μετά τη συγχώνευσή του με το NBL,
                πήρε την ονομασία National Basketball Association.
            </p>

            <p>
                Με τα χρόνια έγινε ένα από τα πιο δημοφιλή
                αθλητικά πρωταθλήματα στον κόσμο, με εκατομμύρια
                φιλάθλους και κορυφαίους αθλητές.
            </p>
        </div>

        <img src="https://images.unsplash.com/photo-1505666287802-931dc83948e9?w=900"
        alt="Γήπεδο μπάσκετ">
    </div>
</section>

<section id="timeline">
    <h2>Η ΙΣΤΟΡΙΑ ΤΟΥ <span>NBA</span></h2>

    <div class="timeline">

        <div class="event">
            <h3>1946 - Η αρχή</h3>
            <p>Δημιουργείται η BAA, η διοργάνωση από την οποία προήλθε το NBA.</p>
        </div>

        <div class="event">
            <h3>1949 - NBA</h3>
            <p>Δημιουργείται επίσημα το National Basketball Association.</p>
        </div>

        <div class="event">
            <h3>1980 - Η χρυσή εποχή</h3>
            <p>Οι Magic Johnson και Larry Bird κάνουν το μπάσκετ πιο δημοφιλές.</p>
        </div>

        <div class="event">
            <h3>1990 - Michael Jordan</h3>
            <p>Οι Chicago Bulls κυριαρχούν και κατακτούν έξι πρωταθλήματα.</p>
        </div>

        <div class="event">
            <h3>2000 - Kobe Bryant</h3>
            <p>Ο Kobe Bryant γίνεται ένας από τους μεγαλύτερους θρύλους του αθλήματος.</p>
        </div>

        <div class="event">
            <h3>2010 - Stephen Curry</h3>
            <p>Το τρίποντο αλλάζει τον τρόπο με τον οποίο παίζεται το μπάσκετ.</p>
        </div>

        <div class="event">
            <h3>2020 - Νέα γενιά</h3>
            <p>Ο Giannis Antetokounmpo και άλλοι μεγάλοι αθλητές πρωταγωνιστούν.</p>
        </div>

    </div>
</section>

<section class="players" id="players">
    <h2>ΟΙ ΜΕΓΑΛΥΤΕΡΟΙ <span>ΘΡΥΛΟΙ</span></h2>

    <div class="player-grid">

        <div class="card">
            <img src="https://images.unsplash.com/photo-1519861531473-9200262188bf?w=700">
            <div class="card-content">
                <h3>Michael Jordan</h3>
                <h4>CHICAGO BULLS</h4>
                <p>Έξι πρωταθλήματα NBA και ένας από τους πιο εμβληματικούς παίκτες όλων των εποχών.</p>
            </div>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1546519638-68e109498ffc?w=700">
            <div class="card-content">
                <h3>Kobe Bryant</h3>
                <h4>LOS ANGELES LAKERS</h4>
                <p>Πέντε πρωταθλήματα και μια καριέρα γεμάτη σκληρή δουλειά και αφοσίωση.</p>
            </div>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1504450758481-7338eba7524a?w=700">
            <div class="card-content">
                <h3>LeBron James</h3>
                <h4>NBA SUPERSTAR</h4>
                <p>Ένας από τους πιο ολοκληρωμένους παίκτες στην ιστορία του μπάσκετ.</p>
            </div>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1519861531473-9200262188bf?w=700">
            <div class="card-content">
                <h3>Stephen Curry</h3>
                <h4>GOLDEN STATE WARRIORS</h4>
                <p>Ο παίκτης που άλλαξε το σύγχρονο παιχνίδι με τα απίστευτα τρίποντά του.</p>
            </div>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1505666287802-931dc83948e9?w=700">
            <div class="card-content">
                <h3>Giannis Antetokounmpo</h3>
                <h4>MILWAUKEE BUCKS</h4>
                <p>Ο Έλληνας superstar που κατέκτησε το πρωτάθλημα NBA το 2021.</p>
            </div>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1546519638-68e109498ffc?w=700">
            <div class="card-content">
                <h3>Nikola Jokic</h3>
                <h4>DENVER NUGGETS</h4>
                <p>Ένας ξεχωριστός παίκτης με μοναδική ικανότητα στη δημιουργία και την πάσα.</p>
            </div>
        </div>

    </div>
</section>

<div class="stats">
    <div>
        <h2>1946</h2>
        <p>ΙΔΡΥΣΗ</p>
    </div>

    <div>
        <h2>30</h2>
        <p>ΟΜΑΔΕΣ</p>
    </div>

    <div>
        <h2>82</h2>
        <p>ΑΓΩΝΕΣ REGULAR SEASON</p>
    </div>

    <div>
        <h2>1</h2>
        <p>ΠΡΩΤΑΘΛΗΤΗΣ</p>
    </div>
</div>

<section class="final">
    <h2>MORE THAN <span>A GAME.</span></h2>
    <p>
        Το NBA δεν είναι απλώς ένα άθλημα.
        Είναι πάθος, προσπάθεια, ομαδικότητα και ιστορία.
        Κάθε αγώνας είναι μια νέα ευκαιρία για να δημιουργηθεί
        ένας ακόμα θρύλος.
    </p>
    <a href="#" class="button">BACK TO TOP ↑</a>
</section>

<footer>
    NBA HISTORY PROJECT | CREATED WITH PASSION FOR BASKETBALL
    <br><br>
    <span>THE GAME NEVER STOPS.</span>
</footer>

</body>
</html>
