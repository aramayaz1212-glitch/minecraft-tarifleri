# minecraft-tarifleri<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Minecraft Tarif Rehberi</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <h1>Minecraft Eşya Tarifleri</h1>
        <input type="text" id="aramaKutusu" placeholder="Eşya adı ara... (Örn: Piston, Meşale)">
    </header>

    <main id="esyaListesi">
        </main>

    <div id="tarifModal" class="gizli">
        <div class="modal-icerik">
            <span id="kapatButonu">&times;</span>
            <h2 id="modalEsyaAdi">Eşya Adı</h2>
            <div class="crafting-grid">
                <div class="kutu" id="c1"></div><div class="kutu" id="c2"></div><div class="kutu" id="c3"></div>
                <div class="kutu" id="c4"></div><div class="kutu" id="c5"></div><div class="kutu" id="c6"></div>
                <div class="kutu" id="c7"></div><div class="kutu" id="c8"></div><div class="kutu" id="c<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Minecraft Tarif Rehberi</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <h1>Minecraft Eşya Tarifleri</h1>
        <input type="text" id="aramaKutusu" placeholder="Eşya adı ara... (Örn: Piston, Meşale)">
    </header>

    <main id="esyaListesi">
        </main>

    <div id="tarifModal" class="gizli">
        <div class="modal-icerik">
            <span id="kapatButonu">&times;</span>
            <h2 id="modalEsyaAdi">Eşya Adı</h2>
            <div class="crafting-grid">
                <div class="kutu" id="c1"></div><div class="kutu" id="c2"></div><div class="kutu" id="c3"></div>
                <div class="kutu" id="c4"></div><div class="kutu" id="c5"></div><div class="kutu" id="c6"></div>
                <div class="kutu" id="c7"></div><div class="kutu" id="c8"></div><div class="kutu" id="cbody {
    background-color: #1e1e1e;
    color: #ffffff;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    margin: 0;
    padding: 20px;
    text-align: center;
}

header h1 {
    color: #55ff55; /* Minecraft yeşili */
}

#aramaKutusu {
    padding: 12px;
    width: 60%;
    max-width: 400px;
    border: 2px solid #555;
    background-color: #333;
    color: white;
    border-radius: 5px;
    font-size: 16px;
}

#esyaListesi {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 20px;
    margin-top: 30px;
}

.esya-kartı {
    background-color: #2d2d2d;
    border: 2px solid #444;
    padding: 15px;
    width: 120px;
    cursor: pointer;
    border-radius: 8px;
    transition: 0.2s;
}

.esya-kartı:hover {
    border-color: #55ff55;
    background-color: #383838;
}

/* 3x3 Üretim Masası Tasarımı */
.crafting-grid {
    display: grid;
    grid-template-columns: repeat(3, 60px);
    grid-gap: 5px;
    justify-content: center;
    margin-top: 2// Eşya veritabanımız (Buraya istediğiniz kadar eşya ekleyebilirsiniz)
const esyalar = [
    {
        ad: "Meşale",
        tarif: ["Kömür", "", "", "Çubuk", "", "", "", "", ""] // 3x3 yerleşimi
    },
    {
        ad: "Kılıç (Tahta)",
        tarif: ["Tahta", "", "", "Tahta", "", "", "Çubuk", "", ""]
    },
    {
        ad: "Piston",
        tarif: ["Tahta", "Tahta", "Tahta", "Kırıktaş", "Demir", "Kırıktaş", "Kırıktaş", "Kızıltaş", "Kırıktaş"]
    }
];

const listeAlani = document.getElementById("esyaListesi");
const aramaKutusu = document.getElementById("aramaKutusu");
const modal = document.getElementById("tarifModal");

// Eşyaları ekrana basan fonksiyon
function esyalariListele(filtre = "") {
    listeAlani.innerHTML = "";
    const aranan = filtre.toLowerCase();

    esyalar.forEach(esya => {
        if (esya.ad.toLowerCase().includes(aranan)) {
            const kart = document.createElement("div");
            kart.className = "esya-kartı";
            kart.innerText = esya.
