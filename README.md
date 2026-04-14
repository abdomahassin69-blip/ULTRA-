!DOCTYPE html>
<html la<ng="fr">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>UltraCharge - Power Banks & Accessoires de Charge</title>
    <link rel="stylesheet" href="style.css">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
</head>

<body>
    <header>
        <div class="container">
            <div class="logo">
                <h1>🚀 UltraCharge</h1>
            </div>
            <div class="contact">
                <a href="tel:0625703787">📞 06 25 70 37 87</a>
            </div>
        </div>
    </header>

    <main class="container">
        <section class="hero">
            <div class="product-images">
                <img src="https://images.unsplash.com/photo-1578825931028-877fe3a92da5?w=600&h=600&fit=crop&auto=format"
                    alt="Power Bank UltraCharge 20000mAh" class="main-image">
                <div class="thumbnails">
                    <img src="https://images.unsplash.com/photo-1610945262588-8f9f7fa748d9?w=150&h=150&fit=crop&auto=format"
                        alt="Vue latérale">
                    <img src="https://images.unsplash.com/photo-1628258334165-d16a91f26930?w=150&h=150&fit=crop&auto=format"
                        alt="Vue dos">
                    <img src="https://images.unsplash.com/photo-1587829741301-dc798b83add3?w=150&h=150&fit=crop&auto=format"
                        alt="Ports USB">
                </div>
            </div>

            <div class="product-info">
                <h2>Power Bank UltraCharge 20 000 mAh</h2>
                <div class="price">199 DH</div>

                <ul class="features">
                    <li>⚡ Charge rapide PD 30W + QC 3.0</li>
                    <li>🔋 Capacité 20 000 mAh (73 Wh)</li>
                    <li>📏 Ultra compacte: 140x68x18mm</li>
                    <li>🔌 3 ports USB (Type-C + USB-A)</li>
                    <li>✈️ Autorisée en cabine avion</li>
                </ul>

                <button class="cta-button"
                    onclick="document.getElementById('order-form').scrollIntoView({behavior: 'smooth'})">
                    🛒 Commander maintenant
                </button>

                <div class="description">
                    <h3>Pourquoi choisir UltraCharge ?</h3>
                    <p>La batterie externe ultime pour votre quotidien. Chargez votre smartphone, tablette ou écouteurs
                        en un temps record. Design premium en aluminium brossé, poids plume de 380g seulement.</p>
                </div>
            </div>
        </section>

        <section class="order-section" id="order-form">
            <h3>📋 Formulaire de commande</h3>
            <form class="order-form">
                <div class="form-group">
                    <label for="full-name">Nom complet *</label>
                    <input type="text" id="full-name" name="full-name" required>
                </div>

                <div class="form-group">
                    <label for="phone">Numéro de téléphone *</label>
                    <input type="tel" id="phone" name="phone" placeholder="06 XX XX XX XX" required>
                </div>

                <div class="form-group">
                    <label for="city">Ville *</label>
                    <input type="text" id="city" name="city" required>
                </div>

                <div class="form-group">
                    <label for="address">Adresse complète (optionnel)</label>
                    <textarea id="address" name="address" rows="3" placeholder="Rue, numéro, quartier..."></textarea>
                </div>

                <div class="form-actions">
                    <button type="submit" class="submit-button">✅ Confirmer la commande</button>
                    <p class="note">Nous vous contacterons dans les 24h pour finaliser votre commande. Livraison
                        gratuite à Casablanca !</p>
                </div>
            </form>
        </section>
    </main>

    <footer>
        <div class="container">
            <p>&copy; 2024 UltraCharge. Tous droits réservés. | <a href="tel:0625703787">06 25 70 37 87</a></p>
        </div>
    </footer>
</body>
<!DOCTYPE html>
<html lang="fr">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>UltraCharge - Power Banks</title>

    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: #0f172a;
            color: white;
        }

        /* HEADER */
        header {
            background: linear-gradient(90deg, #0ea5e9, #f97316);
            padding: 15px;
            text-align: center;
            font-size: 22px;
            font-weight: bold;
        }

        /* PRODUCT */
        .container {
            padding: 20px;
            text-align: center;
        }

        .product-img {
            width: 90%;
            max-width: 320px;
            border-radius: 15px;
            box-shadow: 0 0 20px rgba(255, 255, 255, 0.2);
        }

        /* BUTTON */
        .btn {
            background: #f97316;
            border: none;
            padding: 15px;
            width: 90%;
            max-width: 320px;
            color: white;
            font-size: 18px;
            margin-top: 20px;
            border-radius: 10px;
            cursor: pointer;
        }

        .btn:hover {
            background: #ea580c;
        }

        /* FORM POPUP */
        .form-popup {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.8);
            justify-content: center;
            align-items: center;
        }

        .form-box {
            background: white;
            color: black;
            padding: 20px;
            border-radius: 15px;
            width: 90%;
            max-width: 350px;
        }

        input {
            width: 100%;
            padding: 10px;
            margin: 8px 0;
        }

        .submit {
            background: #0ea5e9;
            color: white;
            padding: 10px;
            border: none;
            width: 100%;
            border-radius: 10px;
        }

        .close {
            float: right;
            cursor: pointer;
            color: red;
            font-size: 18px;
        }
    </style>
</head>

<body>

    <header>
        ⚡ UltraCharge - Power Banks & Charging Accessories
    </header>

    <div class="container">

        <!-- IMAGE REAL POWER BANK -->
        <img class="product-img" src="https://m.media-amazon.com/images/I/61Z3Y8KX3BL._AC_SL1500_.jpg" alt="power bank">

        <h2>Power Bank UltraCharge 20000mAh</h2>

        <p>
            🔋 Batterie externe haute capacité<br>
            ⚡ Charge rapide (Fast Charge)<br>
            📱 Compacte et moderne<br>
            🔌 Compatible tous appareils
        </p>

        <button class="btn" onclick="openForm()">
            Commander maintenant
        </button>

    </div>

    <!-- FORM -->
    <div class="form-popup" id="form">
        <div class="form-box">
            <span class="close" onclick="closeForm()">✖</span>

            <h3>Commande UltraCharge</h3>

            <form>
                <input type="text" placeholder="Nom complet (Nom & Prénom)" required>
                <input type="tel" placeholder="Numéro de téléphone 0625703787" required>
                <input type="text" placeholder="Ville" required>
                <input type="text" placeholder="Adresse complète (optionnel)">
                <button class="submit">Valider la commande</button>
            </form>

        </div>
    </div>

    <script>
        function openForm() {
            document.getElementById("form").style.display = "flex";
        }
        function closeForm() {
            document.getElementById("form").style.display = "none";
        }
    </script>

</body>

</html>

</html>
