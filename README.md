<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Untuk Kamu ❤️</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            display: flex; justify-content: center; align-items: center; min-height: 100vh;
            background: linear-gradient(135deg, #ffe6e6, #ffb3b3);
            font-family: Arial, sans-serif; text-align: center; overflow: hidden;
        }
        .container {
            background: rgba(255, 255, 255, 0.95); padding: 25px;
            border-radius: 20px; box-shadow: 0 10px 25px rgba(0,0,0,0.1);
            max-width: 350px; width: 85%; position: relative;
        }
        h1 { color: #ff4d6d; font-size: 1.5rem; margin-bottom: 20px; line-height: 1.4; }
        .gif-container img { width: 140px; margin-bottom: 15px; border-radius: 10px; }
        .buttons { display: flex; justify-content: center; gap: 15px; margin-top: 20px; min-height: 50px; }
        button { padding: 12px 25px; font-size: 1rem; font-weight: bold; border: none; border-radius: 10px; cursor: pointer; }
        #yesBtn { background-color: #ff4d6d; color: white; }
        #noBtn { background-color: #777; color: white; position: absolute; transition: all 0.1s ease; }
    </style>
</head>
<body>

    <div class="container">
        <div class="gif-container">
            <img id="imageDisplay" src="https://media.tenor.com/00fS_VvGv7sAAAAi/bubu-dudu-bubu.gif" alt="Cute GIF">
        </div>
        <h1 id="question">Aku suka banget sama kamu. Kamu mau gak jadi pacar aku? 🥺👉👈</h1>
        <div class="buttons">
            <button id="yesBtn" onclick="accepted()">Mau</button>
            <button id="noBtn" ontouchstart="moveButton()" onclick="moveButton()">Enggak</button>
        </div>
    </div>

    <script>
        const noBtn = document.getElementById('noBtn');
        const yesBtn = document.getElementById('yesBtn');
        const question = document.getElementById('question');
        const imageDisplay = document.getElementById('imageDisplay');

        // Fungsi khusus HP: tombol langsung kabur begitu disentuh layar (ontouchstart)
        function moveButton() {
            const padding = 60;
            // Menghitung batas area layar HP
            const maxX = window.innerWidth - noBtn.offsetWidth - padding;
            const maxY = window.innerHeight - noBtn.offsetHeight - padding;
            
            // Angka acak posisi baru, minimal di jarak aman dari tepi
            const randomX = Math.max(padding, Math.floor(Math.random() * maxX));
            const randomY = Math.max(padding, Math.floor(Math.random() * maxY));
            
            noBtn.style.position = 'fixed';
            noBtn.style.left = randomX + 'px';
            noBtn.style.top = randomY + 'px';
        }

        function accepted() {
            question.innerHTML = "Yeayyy! Makasih ya! ❤️ Kabarin aku di WhatsApp sekarang!";
            imageDisplay.src = "https://media.tenor.com/gU9v2V95998AAAAi/bubu-bubu-dudu.gif";
            noBtn.style.display = 'none';
            
            yesBtn.innerHTML = "Chat WA Aku 💬";
            yesBtn.onclick = function() {
                const nomorWa = "6289616066926"; // ⚠️ GANTI DENGAN NOMOR WA KAMU (Awal 628)
                const teks = encodeURIComponent("Aku mau jadi pacar kamu! 🥰❤️");
                window.open("https://wa.me/" + nomorWa + "?text=" + teks, '_blank');
            }
        }
    </script>
</body>
</html>
