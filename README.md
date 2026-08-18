<?php
// إعداد بيانات الكتاب والعروض لسهولة التعديل مستقبلاً
$bookTitle = "This Is Me: A Reckoning";
$bookAuthor = "Hayden Panettiere";
$originalPrice = "$20.00";
$rating = "4.4 out of 5 (787 ratings) | 3.8 on Goodreads";
$coverImage = "https://m.media-amazon.com/images/I/81PWshPOeEL._AC_UF1000,1000_QL80_FMwebp_.webp";
$description = 'Hayden Panettiere shares her emotional journey from child star in "Remember the Titans" and "Heroes" to confronting postpartum depression, addiction, domestic abuse, and loss.';

// ضع روابط الـ CPA الخاصة بك هنا
$cpaOffer1 = "https://lockerpreview.com/cl/i/veovdx";
$cpaOffer2 = "https://lockerpreview.com/cl/i/veovdx";
?>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Download "<?php echo $bookTitle; ?>" for FREE - <?php echo $bookAuthor; ?></title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700;800&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary-color: #ff9900;
            --bg-color: #0f1115;
            --card-bg: #1a1d24;
            --text-color: #ffffff;
            --text-secondary: #9aa0a6;
            --accent-green: #00c853;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Poppins', sans-serif;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-color);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 15px;
        }

        /* Amazon Small Logo Header */
        .amazon-header {
            width: 100%;
            max-width: 550px;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 10px 0 20px 0;
        }

        .amazon-logo {
            height: 28px;
            filter: brightness(0) invert(1);
            opacity: 0.9;
        }

        /* Live Notification Toast */
        .notification-toast {
            position: fixed;
            top: 20px;
            left: 20px;
            background: rgba(26, 29, 36, 0.95);
            border-left: 4px solid var(--accent-green);
            border-radius: 8px;
            padding: 12px 18px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.5);
            display: flex;
            align-items: center;
            gap: 12px;
            z-index: 1000;
            transform: translateX(-150%);
            transition: transform 0.5s cubic-bezier(0.68, -0.55, 0.27, 1.55);
        }

        .notification-toast.show {
            transform: translateX(0);
        }

        .notification-toast img {
            width: 35px;
            height: 35px;
            border-radius: 50%;
        }

        .notification-text {
            font-size: 0.82rem;
            color: #e0e0e0;
        }

        .notification-text span {
            color: var(--accent-green);
            font-weight: 600;
        }

        /* Container Card */
        .container {
            max-width: 550px;
            width: 100%;
            background-color: var(--card-bg);
            border-radius: 16px;
            padding: 25px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.6);
            text-align: center;
            border: 1px solid #2a2e38;
        }

        .badge {
            display: inline-block;
            background: linear-gradient(135deg, #ff9900, #e68a00);
            color: #000;
            padding: 6px 16px;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 0.5px;
            margin-bottom: 15px;
        }

        .book-cover {
            width: 100%;
            max-width: 220px;
            border-radius: 10px;
            box-shadow: 0 12px 24px rgba(0,0,0,0.6);
            margin-bottom: 15px;
            transition: transform 0.3s ease;
        }

        .book-cover:hover {
            transform: scale(1.02);
        }

        h1 {
            font-size: 1.6rem;
            margin-bottom: 4px;
            font-weight: 700;
        }

        .author {
            color: var(--text-secondary);
            font-size: 0.95rem;
            margin-bottom: 12px;
        }

        .rating {
            color: #ffb400;
            font-size: 0.9rem;
            margin-bottom: 15px;
        }

        .pricing-box {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 12px;
            margin-bottom: 20px;
            background: rgba(255, 255, 255, 0.03);
            padding: 10px;
            border-radius: 8px;
        }

        .original-price {
            text-decoration: line-through;
            color: #888;
            font-size: 1.1rem;
        }

        .free-price {
            color: var(--accent-green);
            font-size: 1.3rem;
            font-weight: 800;
        }

        .description {
            background-color: rgba(255, 255, 255, 0.03);
            padding: 15px;
            border-radius: 10px;
            font-size: 0.9rem;
            line-height: 1.6;
            color: #d1d5db;
            margin-bottom: 25px;
            text-align: left;
            border-left: 3px solid var(--primary-color);
        }

        .description h3 {
            color: #fff;
            font-size: 1rem;
            margin-bottom: 6px;
        }

        /* Offers Lock Section */
        .offers-section {
            background: #12141a;
            padding: 20px;
            border-radius: 12px;
            border: 1px dashed var(--primary-color);
        }

        .offers-title {
            font-size: 1.1rem;
            font-weight: 700;
            margin-bottom: 8px;
            color: #fff;
        }

        .offers-instruction {
            font-size: 0.85rem;
            color: var(--text-secondary);
            margin-bottom: 18px;
        }

        .offer-btn {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            width: 100%;
            background: linear-gradient(135deg, #ff9900, #ff8000);
            color: #000;
            text-decoration: none;
            padding: 14px;
            border-radius: 8px;
            font-weight: 700;
            margin-bottom: 12px;
            transition: all 0.2s ease;
            border: none;
            cursor: pointer;
            font-size: 0.95rem;
            box-shadow: 0 4px 15px rgba(255, 153, 0, 0.2);
        }

        .offer-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(255, 153, 0, 0.4);
            background: linear-gradient(135deg, #ffaa1a, #ff9900);
        }

        .footer-note {
            margin-top: 15px;
            font-size: 0.75rem;
            color: var(--text-secondary);
        }
    </style>
</head>
<body>

    <!-- Amazon Logo Header -->
    <div class="amazon-header">
        <img src="https://upload.wikimedia.org/wikipedia/commons/a/a9/Amazon_logo.svg" alt="Amazon Logo" class="amazon-logo">
    </div>

    <!-- Live Notification Popup -->
    <div class="notification-toast" id="notification">
        <img src="https://cdn-icons-png.flaticon.com/512/847/847969.png" alt="User Avatar">
        <div class="notification-text">
            <strong id="user-name">Sarah M.</strong> from <span id="user-loc">USA</span> completed an offer & downloaded the PDF!
        </div>
    </div>

    <!-- Main Content Container -->
    <div class="container">
        <span class="badge">Limited Time Free Access</span>
        
        <br>
        <img src="<?php echo $coverImage; ?>" alt="<?php echo $bookTitle; ?> Cover" class="book-cover">

        <h1><?php echo $bookTitle; ?></h1>
        <p class="author">by <?php echo $bookAuthor; ?></p>
        
        <div class="rating">
            ★ <?php echo $rating; ?>
        </div>

        <!-- Pricing Tag -->
        <div class="pricing-box">
            <span>List Price: <span class="original-price"><?php echo $originalPrice; ?></span></span>
            <span>Today: <span class="free-price">FREE</span></span>
        </div>

        <div class="description">
            <h3>What's it about?</h3>
            <?php echo $description; ?>
        </div>

        <!-- CPA Locker Section -->
        <div class="offers-section">
            <div class="offers-title">🔓 Unlock Full PDF eBook</div>
            <p class="offers-instruction">Please complete <strong>ONE simple offer</strong> below to verify you are human and unlock your instant download link:</p>
            
            <a href="<?php echo $cpaOffer1; ?>" target="_blank" class="offer-btn">
                📲 Offer #1: Quick Phone Number Verification
            </a>
            <a href="<?php echo $cpaOffer2; ?>" target="_blank" class="offer-btn">
                📋 Offer #2: Complete a Brief 1-Minute Survey
            </a>
        </div>

        <p class="footer-note">Once the offer is completed, your original PDF high-quality book will start downloading automatically.</p>
    </div>

    <script>
        // English Names & Locations for Live Notifications
        const users = [
            { name: "Emily R.", loc: "USA" },
            { name: "James K.", loc: "UK" },
            { name: "Jessica W.", loc: "Canada" },
            { name: "Michael B.", loc: "Australia" },
            { name: "Samantha L.", loc: "USA" },
            { name: "David P.", loc: "Germany" },
            { name: "Ashley T.", loc: "UK" },
            { name: "Matthew S.", loc: "USA" }
        ];

        const notificationEl = document.getElementById('notification');
        const userNameEl = document.getElementById('user-name');
        const userLocEl = document.getElementById('user-loc');

        function showNotification() {
            const randomUser = users[Math.floor(Math.random() * users.length)];
            userNameEl.textContent = randomUser.name;
            userLocEl.textContent = randomUser.loc;

            notificationEl.classList.add('show');

            setTimeout(() => {
                notificationEl.classList.remove('show');
            }, 4000);
        }

        setTimeout(showNotification, 2000);

        setInterval(() => {
            showNotification();
        }, Math.floor(Math.random() * (11000 - 7000 + 1)) + 7000);
    </script>
</body>
</html>
