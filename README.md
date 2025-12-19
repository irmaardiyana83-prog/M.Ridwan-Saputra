# M.Ridwan-Saputra
hopefully you will read this❤️ 
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Untuk Semestaku ❤️</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(to bottom, #ffdde1, #ee9ca7);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
            color: #d63384;
            text-align: center;
        }

        .container {
            background: rgba(255, 255, 255, 0.8);
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            max-width: 80%;
        }

        h1 { font-size: 2.5rem; margin-bottom: 10px; }
        p { font-size: 1.2rem; }

        .photo-frame {
            width: 200px;
            height: 200px;
            border: 5px solid white;
            border-radius: 50%;
            overflow: hidden;
            margin: 20px auto;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }

        .photo-frame img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        button {
            background-color: #d63384;
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 25px;
            font-size: 1rem;
            cursor: pointer;
            transition: 0.3s;
            margin-top: 20px;
        }

        button:hover {
            background-color: #b02a6b;
            transform: scale(1.1);
        }

        #secret-message {
            display: none;
            margin-top: 20px;
            font-style: italic;
            color: #555;
            line-height: 1.6;
        }

        /* Animasi Hati */
        .heart {
            position: fixed;
            color: #ff4d4d;
            font-size: 20px;
            user-select: none;
            pointer-events: none;
            animation: fall linear forwards;
        }

        @keyframes fall {
            to { transform: translateY(100vh); opacity: 0; }
        }
    </style>
</head>
<body>

    <div class="container">
        <div class="photo-frame">
            <img src="https://via.placeholder.com/200" alt="Foto Pacar">
        </div>
        
        <h1>Halo, Sayang! ❤️</h1>
        <p>Cuma mau bilang kalau kamu berharga banget buat aku.</p>
        
        <button onclick="showMessage()">Klik Untuk Pesan Rahasia</button>
        
        <div id="secret-message">
            "Terima kasih sudah ada di hidupku. <br> 
            Setiap hari bareng kamu itu anugerah. <br>
            I love you more than words can say! 🌹"
        </div>
    </div>

    <script>
        function showMessage() {
            const msg = document.getElementById('secret-message');
            msg.style.display = 'block';
            msg.scrollIntoView({ behavior: 'smooth' });
            createHearts();
        }

        function createHearts() {
            for (let i = 0; i < 30; i++) {
                setTimeout(() => {
                    const heart = document.createElement('div');
                    heart.classList.add('heart');
                    heart.innerHTML = '❤️';
                    heart.style.left = Math.random() * 100 + 'vw';
                    heart.style.animationDuration = (Math.random() * 3 + 2) + 's';
                    document.body.appendChild(heart);
                    
                    setTimeout(() => heart.remove(), 5000);
                }, i * 100);
            }
        }
    </script>
</body>
</html>
