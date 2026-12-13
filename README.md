<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>AV Detailing - Chăm Sóc & Nâng Cấp Phụ Kiện Ô Tô Đà Nẵng | avdetailing.com</title>
    <meta name="description" content="AV Detailing - 69 Tuy Lý Vương, Ngũ Hành Sơn, Đà Nẵng. Hotline: 0905.451.509. Chuyên Màn hình Android, Camera 360, Độ loa, Độ đèn, Bọc ghế da, Phim cách nhiệt 3M và Dịch vụ chăm sóc xe chuyên nghiệp.">

    <!-- Ảnh thumbnail đại diện (logo trang web) khi chia sẻ link qua Zalo, Facebook, Messenger -->
    <meta property="og:type" content="website">
    <meta property="og:site_name" content="AV Detailing">
    <meta property="og:url" content="https://avdetailing.com">
    <meta property="og:title" content="AV Detailing - Phụ Kiện & Chăm Sóc Ô Tô Chuyên Nghiệp Đà Nẵng">
    <meta property="og:description" content="69 Tuy Lý Vương, Ngũ Hành Sơn, Đà Nẵng • Hotline: 0905.451.509 • Nâng cấp màn hình Android, Camera 360, Độ đèn, Âm thanh, Nội thất ô tô chính hãng.">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/13GDefEnWVptp-d_1hlj8758H6XHCOWp4=w1000">
    <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/13GDefEnWVptp-d_1hlj8758H6XHCOWp4=w1000">
    <meta property="og:image:width" content="1200">
    <meta property="og:image:height" content="630">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="AV Detailing - avdetailing.com">
    <meta name="twitter:description" content="Trung tâm chăm sóc & nâng cấp phụ kiện ô tô uy tín tại Đà Nẵng - 0905.451.509">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/13GDefEnWVptp-d_1hlj8758H6XHCOWp4=w1000">
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/13GDefEnWVptp-d_1hlj8758H6XHCOWp4=w256">

    <!-- Font Inter & Icon FontAwesome -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            dark: '#14171c',
                            charcoal: '#1f242d',
                            gold: '#c89b3c',
                            goldHover: '#b0842a',
                            red: '#c81e1e',
                            light: '#f6f7f9',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Reset chuẩn đảm bảo tuyệt đối không tràn viền ngang hay lệch sang phải */
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            font-family: 'Inter', sans-serif;
            background-color: #f6f7f9;
            color: #22252a;
            scroll-behavior: smooth;
        }

        /* Chiều ngang giao diện trên máy tính bằng 98% kích thước màn hình */
        .site-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }
        @media (min-width: 1024px) {
            .site-container {
                width: 98%;
                max-width: 98%;
                padding-left: 12px;
                padding-right: 12px;
            }
        }

        /* Thanh danh mục hàng dưới trên máy tính: nhỏ gọn, viết liền không bao giờ xuống dòng tên danh mục */
        .desktop-nav-list {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: center;
            gap: 2px 4px;
            list-style: none;
            margin: 0;
            padding: 0;
        }
        .desktop-nav-item {
            position: relative;
        }
        .desktop-nav-link {
            display: inline-flex;
            align-items: center;
            gap: 4px;
            white-space: nowrap;
            font-size: 11.5px;
            font-weight: 600;
            letter-spacing: 0.01em;
            color: #f3f4f6;
            padding: 10px 8px;
            text-transform: uppercase;
            transition: color 0.2s ease, background-color 0.2s ease;
            border-radius: 6px;
        }
        @media (min-width: 1280px) {
            .desktop-nav-link {
                font-size: 12px;
                padding: 11px 10px;
            }
        }
        .desktop-nav-link:hover,
        .desktop-nav-link.active {
            color: #c89b3c;
            background-color: rgba(255, 255, 255, 0.06);
        }

        /* Dropdown menu chuẩn Flatsome */
        .nav-dropdown {
            position: absolute;
            top: 100%;
            left: 0;
            min-width: 270px;
            background: #ffffff;
            border: 1px solid #e5e7eb;
            border-top: 2px solid #c89b3c;
            border-radius: 0 0 8px 8px;
            box-shadow: 0 12px 28px rgba(0, 0, 0, 0.14);
            opacity: 0;
            visibility: hidden;
            transform: translateY(6px);
            transition: all 0.2s ease;
            z-index: 60;
            padding: 6px 0;
        }
        .desktop-nav-item:hover > .nav-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }
        /* Giữ dropdown không bị tràn phải với các mục gần mép phải */
        .nav-dropdown-right {
            left: auto;
            right: 0;
        }
        .nav-dropdown a {
            display: block;
            padding: 8px 14px;
            font-size: 12.5px;
            font-weight: 500;
            color: #374151;
            text-decoration: none;
            transition: background-color 0.15s ease, color 0.15s ease;
        }
        .nav-dropdown a:hover {
            background-color: #f9fafb;
            color: #c89b3c;
        }

        /* Tỷ lệ khung Banner: Điện thoại 300x250 (6:5), Máy tính 1920x1000 */
        .hero-slider-box {
            position: relative;
            width: 100%;
            aspect-ratio: 300 / 250;
            overflow: hidden;
            background-color: #14171c;
        }
        @media (min-width: 768px) {
            .hero-slider-box {
                aspect-ratio: 1920 / 1000;
                max-height: 760px;
            }
        }
        .hero-slide {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            opacity: 0;
            visibility: hidden;
            transition: opacity 0.65s ease-in-out, visibility 0.65s ease-in-out;
        }
        .hero-slide.active {
            opacity: 1;
            visibility: visible;
            z-index: 10;
        }

        /* Tiêu đề Section chuẩn Flatsome UX Builder */
        .flatsome-section-header {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 8px;
            border-bottom: 2px solid #e5e7eb;
            margin-bottom: 16px;
            padding-bottom: 8px;
            position: relative;
        }
        .flatsome-section-title {
            font-size: 15px;
            font-weight: 700;
            text-transform: uppercase;
            color: #14171c;
            position: relative;
            padding-bottom: 8px;
            margin-bottom: -10px;
            border-bottom: 2px solid #c89b3c;
            letter-spacing: 0.02em;
        }
        @media (min-width: 768px) {
            .flatsome-section-title {
                font-size: 17px;
            }
        }

        /* Card sản phẩm chuẩn Flatsome */
        .flatsome-product-card {
            background: #ffffff;
            border: 1px solid #eceef2;
            border-radius: 8px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
        }
        .flatsome-product-card:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08);
            border-color: #d8c28c;
        }
        /* Badge % giảm giá góc trái bên trên chuẩn Flatsome */
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 10;
            background-color: #c81e1e;
            color: #ffffff;
            font-size: 11px;
            font-weight: 700;
            line-height: 1;
            padding: 5px 7px;
            border-radius: 4px;
            box-shadow: 0 2px 6px rgba(200, 30, 30, 0.3);
        }

        /* Nút liên hệ nổi Zalo, Facebook, Hotline */
        .floating-contact-stack {
            position: fixed;
            right: 12px;
            bottom: 16px;
            z-index: 80;
            display: flex;
            flex-direction: column;
            gap: 10px;
            align-items: flex-end;
        }
        @media (min-width: 768px) {
            .floating-contact-stack {
                right: 18px;
                bottom: 24px;
                gap: 12px;
            }
        }
        .contact-fab {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            border-radius: 9999px;
            color: #ffffff;
            font-weight: 600;
            font-size: 13px;
            text-decoration: none;
            box-shadow: 0 4px 14px rgba(0, 0, 0, 0.22);
            transition: transform 0.2s ease, box-shadow 0.2s ease;
            padding: 10px;
        }
        @media (min-width: 768px) {
            .contact-fab {
                padding: 9px 15px 9px 10px;
            }
        }
        .contact-fab:hover {
            transform: translateY(-2px) scale(1.03);
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.28);
        }
        @keyframes pulseRing {
            0% { box-shadow: 0 0 0 0 rgba(200, 30, 30, 0.55); }
            70% { box-shadow: 0 0 0 12px rgba(200, 30, 30, 0); }
            100% { box-shadow: 0 0 0 0 rgba(200, 30, 30, 0); }
        }
        .fab-hotline {
            background: linear-gradient(135deg, #d62828, #b01818);
            animation: pulseRing 2s infinite;
        }
        .fab-zalo {
            background: linear-gradient(135deg, #0068ff, #0052cc);
        }
        .fab-facebook {
            background: linear-gradient(135deg, #1877f2, #125ec4);
        }

        /* Ẩn thanh cuộn cho dải lọc danh mục ngang trên điện thoại */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="antialiased">

    <!-- ======================== HEADER (2 HÀNG CHUẨN FLATSOME) ======================== -->
    <header id="site-header" class="sticky top-0 z-50 w-full shadow-md">
        <!-- HÀNG TRÊN: Logo (gọn nhỏ) + Thanh tìm kiếm + Giỏ hàng (KHÔNG có nút gọi ngay tránh tràn viền) -->
        <div class="bg-white border-b border-gray-200">
            <div class="site-container py-2.5 flex items-center justify-between gap-2 sm:gap-4">
                <!-- Nút mở menu trên điện thoại -->
                <button
                    type="button"
                    id="mobile-menu-open"
                    aria-label="Mở danh mục"
                    class="lg:hidden inline-flex items-center justify-center w-9 h-9 rounded-lg border border-gray-200 text-brand-dark hover:bg-gray-100 shrink-0"
                >
                    <i class="fa-solid fa-bars text-base"></i>
                </button>

                <!-- Logo thương hiệu AV Detailing (gọn nhỏ, sắc nét) -->
                <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group">
                    <img
                        src="https://lh3.googleusercontent.com/d/13GDefEnWVptp-d_1hlj8758H6XHCOWp4=w400"
                        alt="Logo AV Detailing"
                        data-gd="13GDefEnWVptp-d_1hlj8758H6XHCOWp4"
                        onerror="handleImgError(this, '13GDefEnWVptp-d_1hlj8758H6XHCOWp4', 'AV+Detailing')"
                        class="h-9 sm:h-11 w-auto max-w-[130px] sm:max-w-[165px] object-contain rounded"
                    >
                    <div class="hidden sm:flex flex-col leading-tight">
                        <span class="text-sm font-extrabold tracking-tight text-brand-dark group-hover:text-brand-gold transition-colors">AV DETAILING</span>
                        <span class="text-[10.5px] font-medium text-gray-500">avdetailing.com</span>
                    </div>
                </a>

                <!-- Ô tìm kiếm sản phẩm ở giữa -->
                <div class="relative flex-1 max-w-xl mx-1 sm:mx-3">
                    <form id="header-search-form" class="relative flex items-center w-full">
                        <input
                            type="text"
                            id="header-search-input"
                            autocomplete="off"
                            placeholder="Tìm màn hình, camera, loa, phim 3M..."
                            class="w-full h-9 sm:h-10 pl-3.5 pr-10 text-xs sm:text-sm bg-gray-100 border border-gray-200 rounded-full focus:outline-none focus:bg-white focus:border-brand-gold transition-colors"
                        >
                        <button
                            type="submit"
                            aria-label="Tìm kiếm"
                            class="absolute right-1 w-7 h-7 sm:w-8 sm:h-8 rounded-full bg-brand-dark text-white hover:bg-brand-gold flex items-center justify-center transition-colors"
                        >
                            <i class="fa-solid fa-magnifying-glass text-xs"></i>
                        </button>
                    </form>
                    <!-- Kết quả tìm kiếm nhanh -->
                    <div id="search-results-dropdown" class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white border border-gray-200 rounded-xl shadow-xl z-50 max-h-80 overflow-y-auto"></div>
                </div>

                <!-- Nút Giỏ hàng -->
                <button
                    type="button"
                    id="cart-open-btn"
                    class="relative inline-flex items-center gap-2 px-2.5 sm:px-3.5 h-9 sm:h-10 rounded-full bg-brand-dark text-white hover:bg-brand-gold transition-colors shrink-0"
                >
                    <i class="fa-solid fa-bag-shopping text-sm"></i>
                    <span class="hidden md:inline text-xs font-semibold">Giỏ hàng</span>
                    <span id="cart-count-badge" class="inline-flex items-center justify-center min-w-[20px] h-5 px-1.5 rounded-full bg-brand-red text-white text-[11px] font-bold">0</span>
                </button>
            </div>
        </div>

        <!-- HÀNG DƯỚI: Thanh danh mục máy tính (nhỏ gọn, không xuống dòng tên danh mục) -->
        <nav aria-label="Danh mục chính" class="hidden lg:block bg-brand-dark border-b-2 border-brand-gold">
            <div class="site-container py-0.5">
                <ul class="desktop-nav-list">
                    <li class="desktop-nav-item">
                        <a href="#trang-chu" class="desktop-nav-link active">TRANG CHỦ</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#gioi-thieu" class="desktop-nav-link">GIỚI THIỆU</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#san-pham" class="desktop-nav-link">
                            SẢN PHẨM <i class="fa-solid fa-chevron-down text-[9px] opacity-75"></i>
                        </a>
                        <div class="nav-dropdown">
                            <a href="#cat-man-hinh-am-thanh" onclick="filterCategory('man-hinh-am-thanh')">Màn hình &amp; Âm thanh</a>
                            <a href="#cat-camera-an-toan" onclick="filterCategory('camera-an-toan')">Camera &amp; Thiết bị an toàn</a>
                            <a href="#cat-noi-that-tien-nghi" onclick="filterCategory('noi-that-tien-nghi')">Nội thất &amp; Tiện nghi trong xe</a>
                            <a href="#cat-do-den-ngoai-that" onclick="filterCategory('do-den-ngoai-that')">Độ đèn &amp; Ngoại thất</a>
                            <a href="#dich-vu-lap-dat">Dịch vụ lắp đặt &amp; Độ xe</a>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#cat-man-hinh-am-thanh" class="desktop-nav-link">
                            Màn hình &amp; Âm thanh <i class="fa-solid fa-chevron-down text-[9px] opacity-75"></i>
                        </a>
                        <div class="nav-dropdown">
                            <a href="#cat-man-hinh-am-thanh" onclick="filterSubCategory('man-hinh-am-thanh', 'Màn hình Android ô tô')">Màn hình Android ô tô (Zestech, OledPro, Gotech, Teyes...)</a>
                            <a href="#cat-man-hinh-am-thanh" onclick="filterSubCategory('man-hinh-am-thanh', 'Android Box ô tô')">Android Box ô tô</a>
                            <a href="#cat-man-hinh-am-thanh" onclick="filterSubCategory('man-hinh-am-thanh', 'Độ loa & Âm thanh')">Độ loa &amp; Âm thanh (Loa Sub, loa cánh, amply, cách âm)</a>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#cat-camera-an-toan" class="desktop-nav-link">
                            Camera &amp; Thiết bị an toàn <i class="fa-solid fa-chevron-down text-[9px] opacity-75"></i>
                        </a>
                        <div class="nav-dropdown">
                            <a href="#cat-camera-an-toan" onclick="filterSubCategory('camera-an-toan', 'Camera hành trình')">Camera hành trình (Vietmap, 70mai...)</a>
                            <a href="#cat-camera-an-toan" onclick="filterSubCategory('camera-an-toan', 'Camera 360 độ ô tô')">Camera 360 độ ô tô</a>
                            <a href="#cat-camera-an-toan" onclick="filterSubCategory('camera-an-toan', 'Cảm biến áp suất lốp')">Cảm biến áp suất lốp (TPMS)</a>
                            <a href="#cat-camera-an-toan" onclick="filterSubCategory('camera-an-toan', 'Cảm biến va chạm')">Cảm biến va chạm / Cảnh báo điểm mù</a>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#cat-noi-that-tien-nghi" class="desktop-nav-link">
                            Nội thất &amp; Tiện nghi trong xe <i class="fa-solid fa-chevron-down text-[9px] opacity-75"></i>
                        </a>
                        <div class="nav-dropdown nav-dropdown-right">
                            <a href="#cat-noi-that-tien-nghi" onclick="filterSubCategory('noi-that-tien-nghi', 'Bọc ghế da ô tô')">Bọc ghế da ô tô (Da Nappa, da công nghiệp, simili)</a>
                            <a href="#cat-noi-that-tien-nghi" onclick="filterSubCategory('noi-that-tien-nghi', 'Thảm lót sàn')">Thảm lót sàn (Thảm 360, thảm đúc TPE, thảm 5D/6D)</a>
                            <a href="#cat-noi-that-tien-nghi" onclick="filterSubCategory('noi-that-tien-nghi', 'Độ trần sao')">Độ trần sao / Bọc trần da lộn</a>
                            <a href="#cat-noi-that-tien-nghi" onclick="filterSubCategory('noi-that-tien-nghi', 'Cửa hít tự động')">Cửa hít tự động / Cốp điện tự động</a>
                            <a href="#cat-noi-that-tien-nghi" onclick="filterSubCategory('noi-that-tien-nghi', 'Đề nổ từ xa Smartkey')">Đề nổ từ xa Smartkey</a>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#cat-do-den-ngoai-that" class="desktop-nav-link">
                            Độ đèn &amp; Ngoại thất <i class="fa-solid fa-chevron-down text-[9px] opacity-75"></i>
                        </a>
                        <div class="nav-dropdown nav-dropdown-right">
                            <a href="#cat-do-den-ngoai-that" onclick="filterSubCategory('do-den-ngoai-that', 'Độ đèn tăng sáng')">Độ đèn tăng sáng (Bi Laser, Bi LED, Bi gầm)</a>
                            <a href="#cat-do-den-ngoai-that" onclick="filterSubCategory('do-den-ngoai-that', 'Đèn LED nội thất')">Đèn LED nội thất (Ambient Light)</a>
                            <a href="#cat-do-den-ngoai-that" onclick="filterSubCategory('do-den-ngoai-that', 'Dán phim cách nhiệt')">Dán phim cách nhiệt (3M, Llumar, Xpel, Ceramax...)</a>
                            <a href="#cat-do-den-ngoai-that" onclick="filterSubCategory('do-den-ngoai-that', 'Phụ kiện trang trí')">Phụ kiện trang trí (Vè che mưa, bệ bước, ốp chống trầy...)</a>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#dich-vu-lap-dat" class="desktop-nav-link">Dịch vụ lắp đặt &amp; Độ xe</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#tin-tuc" class="desktop-nav-link">Tin tức</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#lien-he" class="desktop-nav-link">Liên hệ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh danh mục cuộn ngang nhanh trên điện thoại (nhỏ gọn, không tràn viền) -->
        <div class="lg:hidden bg-brand-dark border-b-2 border-brand-gold">
            <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar px-2.5 py-2">
                <a href="#trang-chu" class="shrink-0 whitespace-nowrap text-[11px] font-semibold uppercase text-brand-gold bg-white/10 px-2.5 py-1 rounded">Trang chủ</a>
                <a href="#cat-man-hinh-am-thanh" class="shrink-0 whitespace-nowrap text-[11px] font-semibold text-gray-100 hover:text-brand-gold px-2.5 py-1 rounded">Màn hình &amp; Âm thanh</a>
                <a href="#cat-camera-an-toan" class="shrink-0 whitespace-nowrap text-[11px] font-semibold text-gray-100 hover:text-brand-gold px-2.5 py-1 rounded">Camera &amp; An toàn</a>
                <a href="#cat-noi-that-tien-nghi" class="shrink-0 whitespace-nowrap text-[11px] font-semibold text-gray-100 hover:text-brand-gold px-2.5 py-1 rounded">Nội thất &amp; Tiện nghi</a>
                <a href="#cat-do-den-ngoai-that" class="shrink-0 whitespace-nowrap text-[11px] font-semibold text-gray-100 hover:text-brand-gold px-2.5 py-1 rounded">Độ đèn &amp; Ngoại thất</a>
                <a href="#dich-vu-lap-dat" class="shrink-0 whitespace-nowrap text-[11px] font-semibold text-gray-100 hover:text-brand-gold px-2.5 py-1 rounded">Dịch vụ độ xe</a>
                <a href="#tin-tuc" class="shrink-0 whitespace-nowrap text-[11px] font-semibold text-gray-100 hover:text-brand-gold px-2.5 py-1 rounded">Tin tức</a>
                <a href="#lien-he" class="shrink-0 whitespace-nowrap text-[11px] font-semibold text-gray-100 hover:text-brand-gold px-2.5 py-1 rounded">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- ======================== MOBILE SLIDE-OUT MENU ======================== -->
    <div id="mobile-drawer-overlay" class="fixed inset-0 bg-black/60 z-[90] hidden transition-opacity"></div>
    <aside id="mobile-drawer" class="fixed top-0 left-0 bottom-0 w-[84%] max-w-[320px] bg-white z-[95] -translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
        <div class="flex items-center justify-between px-4 py-3 bg-brand-dark text-white border-b-2 border-brand-gold">
            <div class="flex items-center gap-2">
                <img
                    src="https://lh3.googleusercontent.com/d/13GDefEnWVptp-d_1hlj8758H6XHCOWp4=w256"
                    alt="AV Detailing"
                    onerror="handleImgError(this, '13GDefEnWVptp-d_1hlj8758H6XHCOWp4', 'AV')"
                    class="h-8 w-auto object-contain rounded bg-white/95 p-0.5"
                >
                <span class="text-sm font-bold tracking-wide">DANH MỤC</span>
            </div>
            <button type="button" id="mobile-menu-close" aria-label="Đóng danh mục" class="w-8 h-8 rounded-full bg-white/10 hover:bg-white/20 flex items-center justify-center text-white">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>

        <div class="flex-1 overflow-y-auto divide-y divide-gray-100 text-sm">
            <a href="#trang-chu" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-brand-dark hover:text-brand-gold">TRANG CHỦ</a>
            <a href="#gioi-thieu" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-brand-dark hover:text-brand-gold">GIỚI THIỆU</a>

            <!-- Accordion 1: Màn hình & Âm thanh -->
            <div>
                <button type="button" onclick="toggleMobileSub(this)" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-brand-dark">
                    <span>Màn hình &amp; Âm thanh</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-400 transition-transform"></i>
                </button>
                <div class="hidden bg-gray-50 px-5 py-2 space-y-2 text-xs text-gray-700">
                    <a href="#cat-man-hinh-am-thanh" onclick="closeMobileMenu(); filterSubCategory('man-hinh-am-thanh', 'Màn hình Android ô tô')" class="block py-1 hover:text-brand-gold">+ Màn hình Android ô tô (Zestech, OledPro, Gotech, Teyes...)</a>
                    <a href="#cat-man-hinh-am-thanh" onclick="closeMobileMenu(); filterSubCategory('man-hinh-am-thanh', 'Android Box ô tô')" class="block py-1 hover:text-brand-gold">+ Android Box ô tô</a>
                    <a href="#cat-man-hinh-am-thanh" onclick="closeMobileMenu(); filterSubCategory('man-hinh-am-thanh', 'Độ loa & Âm thanh')" class="block py-1 hover:text-brand-gold">+ Độ loa &amp; Âm thanh (Loa Sub, loa cánh, amply, cách âm)</a>
                </div>
            </div>

            <!-- Accordion 2: Camera & Thiết bị an toàn -->
            <div>
                <button type="button" onclick="toggleMobileSub(this)" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-brand-dark">
                    <span>Camera &amp; Thiết bị an toàn</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-400 transition-transform"></i>
                </button>
                <div class="hidden bg-gray-50 px-5 py-2 space-y-2 text-xs text-gray-700">
                    <a href="#cat-camera-an-toan" onclick="closeMobileMenu(); filterSubCategory('camera-an-toan', 'Camera hành trình')" class="block py-1 hover:text-brand-gold">+ Camera hành trình (Vietmap, 70mai...)</a>
                    <a href="#cat-camera-an-toan" onclick="closeMobileMenu(); filterSubCategory('camera-an-toan', 'Camera 360 độ ô tô')" class="block py-1 hover:text-brand-gold">+ Camera 360 độ ô tô</a>
                    <a href="#cat-camera-an-toan" onclick="closeMobileMenu(); filterSubCategory('camera-an-toan', 'Cảm biến áp suất lốp')" class="block py-1 hover:text-brand-gold">+ Cảm biến áp suất lốp (TPMS)</a>
                    <a href="#cat-camera-an-toan" onclick="closeMobileMenu(); filterSubCategory('camera-an-toan', 'Cảm biến va chạm')" class="block py-1 hover:text-brand-gold">+ Cảm biến va chạm / Cảnh báo điểm mù</a>
                </div>
            </div>

            <!-- Accordion 3: Nội thất & Tiện nghi trong xe -->
            <div>
                <button type="button" onclick="toggleMobileSub(this)" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-brand-dark">
                    <span>Nội thất &amp; Tiện nghi trong xe</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-400 transition-transform"></i>
                </button>
                <div class="hidden bg-gray-50 px-5 py-2 space-y-2 text-xs text-gray-700">
                    <a href="#cat-noi-that-tien-nghi" onclick="closeMobileMenu(); filterSubCategory('noi-that-tien-nghi', 'Bọc ghế da ô tô')" class="block py-1 hover:text-brand-gold">+ Bọc ghế da ô tô (Da Nappa, da công nghiệp, simili)</a>
                    <a href="#cat-noi-that-tien-nghi" onclick="closeMobileMenu(); filterSubCategory('noi-that-tien-nghi', 'Thảm lót sàn')" class="block py-1 hover:text-brand-gold">+ Thảm lót sàn (Thảm 360, thảm đúc TPE, thảm 5D/6D)</a>
                    <a href="#cat-noi-that-tien-nghi" onclick="closeMobileMenu(); filterSubCategory('noi-that-tien-nghi', 'Độ trần sao')" class="block py-1 hover:text-brand-gold">+ Độ trần sao / Bọc trần da lộn</a>
                    <a href="#cat-noi-that-tien-nghi" onclick="closeMobileMenu(); filterSubCategory('noi-that-tien-nghi', 'Cửa hít tự động')" class="block py-1 hover:text-brand-gold">+ Cửa hít tự động / Cốp điện tự động</a>
                    <a href="#cat-noi-that-tien-nghi" onclick="closeMobileMenu(); filterSubCategory('noi-that-tien-nghi', 'Đề nổ từ xa Smartkey')" class="block py-1 hover:text-brand-gold">+ Đề nổ từ xa Smartkey</a>
                </div>
            </div>

            <!-- Accordion 4: Độ đèn & Ngoại thất -->
            <div>
                <button type="button" onclick="toggleMobileSub(this)" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-brand-dark">
                    <span>Độ đèn &amp; Ngoại thất</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-400 transition-transform"></i>
                </button>
                <div class="hidden bg-gray-50 px-5 py-2 space-y-2 text-xs text-gray-700">
                    <a href="#cat-do-den-ngoai-that" onclick="closeMobileMenu(); filterSubCategory('do-den-ngoai-that', 'Độ đèn tăng sáng')" class="block py-1 hover:text-brand-gold">+ Độ đèn tăng sáng (Bi Laser, Bi LED, Bi gầm)</a>
                    <a href="#cat-do-den-ngoai-that" onclick="closeMobileMenu(); filterSubCategory('do-den-ngoai-that', 'Đèn LED nội thất')" class="block py-1 hover:text-brand-gold">+ Đèn LED nội thất (Ambient Light)</a>
                    <a href="#cat-do-den-ngoai-that" onclick="closeMobileMenu(); filterSubCategory('do-den-ngoai-that', 'Dán phim cách nhiệt')" class="block py-1 hover:text-brand-gold">+ Dán phim cách nhiệt (3M, Llumar, Xpel, Ceramax...)</a>
                    <a href="#cat-do-den-ngoai-that" onclick="closeMobileMenu(); filterSubCategory('do-den-ngoai-that', 'Phụ kiện trang trí')" class="block py-1 hover:text-brand-gold">+ Phụ kiện trang trí (Vè che mưa, bệ bước, ốp chống trầy...)</a>
                </div>
            </div>

            <a href="#dich-vu-lap-dat" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-brand-dark hover:text-brand-gold">Dịch vụ lắp đặt &amp; Độ xe</a>
            <a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-brand-dark hover:text-brand-gold">Tin tức</a>
            <a href="#lien-he" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-brand-dark hover:text-brand-gold">Liên hệ</a>
        </div>

        <div class="p-4 bg-gray-50 border-t border-gray-200 text-xs text-gray-600 space-y-1">
            <p class="font-bold text-brand-dark">AV DETAILING ĐÀ NẴNG</p>
            <p><i class="fa-solid fa-location-dot text-brand-gold mr-1.5"></i>69 Tuy Lý Vương, Ngũ Hành Sơn, Đà Nẵng</p>
            <p><i class="fa-solid fa-phone text-brand-gold mr-1.5"></i>0905.451.509</p>
        </div>
    </aside>

    <!-- ======================== MAIN CONTENT ======================== -->
    <main id="trang-chu" class="w-full">

        <!-- 1. HERO BANNER SLIDER (2 ẢNH TỰ TRƯỢT 3 GIÂY - MOBILE 300x250 / DESKTOP 1920x1000) -->
        <section class="site-container pt-2 sm:pt-3 pb-4">
            <div id="hero-slider" class="hero-slider-box rounded-xl shadow-lg select-none">

                <!-- Banner Slide 1 -->
                <div class="hero-slide active">
                    <img
                        src="https://lh3.googleusercontent.com/d/1f8GdrfuCoVDOLPNlmZqjjUc_XHVymxX1=w1920"
                        alt="Trung tâm chăm sóc xe AV Detailing Đà Nẵng"
                        onerror="handleImgError(this, '1f8GdrfuCoVDOLPNlmZqjjUc_XHVymxX1', 'AV+Detailing+Da+Nang')"
                        class="w-full h-full object-cover object-center"
                    >
                    <!-- Lớp phủ tối bảo vệ chữ nổi bật -->
                    <div class="absolute inset-0 bg-gradient-to-r from-black/85 via-black/65 to-black/35"></div>
                    <!-- Nội dung chữ cách xa 4 viền banner, đảm bảo không bao giờ thiếu chữ trên mobile 300x250 & desktop 1920x1000 -->
                    <div class="absolute inset-0 flex items-center justify-start px-9 py-7 sm:px-14 sm:py-10 md:px-20 lg:px-28">
                        <div class="max-w-[88%] sm:max-w-lg md:max-w-2xl text-white space-y-1.5 sm:space-y-3 md:space-y-4">
                            <p class="text-[10px] sm:text-xs md:text-sm font-semibold tracking-[0.16em] uppercase text-brand-gold">
                                AVDETAILING.COM • ĐÀ NẴNG
                            </p>
                            <h1 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight tracking-tight">
                                CHĂM SÓC &amp; NÂNG CẤP<br>PHỤ KIỆN Ô TÔ CHÍNH HÃNG
                            </h1>
                            <p class="text-[11px] sm:text-sm md:text-base text-gray-200 leading-snug max-w-xl">
                                Chuyên màn hình Android, Camera 360, Độ loa, Bọc ghế da, Phim cách nhiệt 3M chuẩn zin tại 69 Tuy Lý Vương, Ngũ Hành Sơn.
                            </p>
                            <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                                <a href="#san-pham" class="inline-flex items-center gap-1.5 bg-brand-gold hover:bg-brand-goldHover text-brand-dark font-bold text-[11px] sm:text-xs md:text-sm px-3.5 py-2 sm:px-6 sm:py-2.5 rounded-lg transition-colors">
                                    <span>Xem sản phẩm</span>
                                    <i class="fa-solid fa-arrow-right text-[10px] sm:text-xs"></i>
                                </a>
                                <a href="#bao-gia" class="inline-flex items-center gap-1.5 bg-white/15 hover:bg-white/25 text-white border border-white/35 font-semibold text-[11px] sm:text-xs md:text-sm px-3.5 py-2 sm:px-5 sm:py-2.5 rounded-lg transition-colors">
                                    <span>Nhận báo giá</span>
                                </a>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Banner Slide 2 -->
                <div class="hero-slide">
                    <img
                        src="https://lh3.googleusercontent.com/d/19OavOAB0FPzMvsLsxZCMtOLbxhh8mjwa=w1920"
                        alt="Xưởng lắp đặt phụ kiện và độ xe AV Detailing"
                        onerror="handleImgError(this, '19OavOAB0FPzMvsLsxZCMtOLbxhh8mjwa', 'Do+Xe+Chuyen+Nghiep')"
                        class="w-full h-full object-cover object-center"
                    >
                    <div class="absolute inset-0 bg-gradient-to-r from-black/85 via-black/65 to-black/35"></div>
                    <div class="absolute inset-0 flex items-center justify-start px-9 py-7 sm:px-14 sm:py-10 md:px-20 lg:px-28">
                        <div class="max-w-[88%] sm:max-w-lg md:max-w-2xl text-white space-y-1.5 sm:space-y-3 md:space-y-4">
                            <p class="text-[10px] sm:text-xs md:text-sm font-semibold tracking-[0.16em] uppercase text-brand-gold">
                                KỸ THUẬT CHUYÊN SÂU • BẢO HÀNH UY TÍN
                            </p>
                            <h2 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight tracking-tight">
                                ĐỘ ĐÈN BI LASER, ÂM THANH<br>&amp; TIỆN NGHI NỘI THẤT XE
                            </h2>
                            <p class="text-[11px] sm:text-sm md:text-base text-gray-200 leading-snug max-w-xl">
                                Thi công tỉ mỉ, không cắt trích dây điện zin, hỗ trợ tư vấn tận tâm theo từng dòng xe. Hotline: 0905.451.509.
                            </p>
                            <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                                <a href="#dich-vu-lap-dat" class="inline-flex items-center gap-1.5 bg-brand-gold hover:bg-brand-goldHover text-brand-dark font-bold text-[11px] sm:text-xs md:text-sm px-3.5 py-2 sm:px-6 sm:py-2.5 rounded-lg transition-colors">
                                    <span>Dịch vụ lắp đặt</span>
                                    <i class="fa-solid fa-wrench text-[10px] sm:text-xs"></i>
                                </a>
                                <a href="#hinh-anh-thuc-te" class="inline-flex items-center gap-1.5 bg-white/15 hover:bg-white/25 text-white border border-white/35 font-semibold text-[11px] sm:text-xs md:text-sm px-3.5 py-2 sm:px-5 sm:py-2.5 rounded-lg transition-colors">
                                    <span>Ảnh thực tế</span>
                                </a>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Nút điều hướng Trái / Phải tinh gọn sát viền, không che chữ -->
                <button
                    type="button"
                    id="slider-prev"
                    aria-label="Banner trước"
                    class="absolute left-1.5 sm:left-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/45 hover:bg-brand-gold text-white hover:text-brand-dark flex items-center justify-center transition-colors"
                >
                    <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
                </button>
                <button
                    type="button"
                    id="slider-next"
                    aria-label="Banner tiếp theo"
                    class="absolute right-1.5 sm:right-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/45 hover:bg-brand-gold text-white hover:text-brand-dark flex items-center justify-center transition-colors"
                >
                    <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
                </button>

                <!-- Chỉ báo chấm trượt Banner -->
                <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                    <button type="button" onclick="goToSlide(0)" aria-label="Slide 1" class="slider-dot w-6 h-1.5 rounded-full bg-brand-gold transition-all"></button>
                    <button type="button" onclick="goToSlide(1)" aria-label="Slide 2" class="slider-dot w-2.5 h-1.5 rounded-full bg-white/60 transition-all"></button>
                </div>
            </div>
        </section>

        <!-- 2. GIỚI THIỆU AV DETAILING & HÌNH ẢNH CỬA HÀNG (3 ẢNH CỬA HÀNG) -->
        <section id="gioi-thieu" class="site-container py-5">
            <div class="bg-white rounded-xl border border-gray-200/80 p-4 sm:p-6 shadow-sm">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Giới thiệu AV Detailing</h2>
                    <span class="text-xs text-gray-500">69 Tuy Lý Vương, Ngũ Hành Sơn, Đà Nẵng</span>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-center">
                    <!-- Nội dung giới thiệu -->
                    <div class="lg:col-span-5 space-y-3">
                        <h3 class="text-lg sm:text-xl font-bold text-brand-dark leading-snug">
                            Trung Tâm Chăm Sóc Xe &amp; Nâng Cấp Phụ Kiện Ô Tô Chuyên Nghiệp Tại Đà Nẵng
                        </h3>
                        <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">
                            <strong>AV Detailing</strong> tọa lạc tại <strong>69 Tuy Lý Vương, Ngũ Hành Sơn, Đà Nẵng</strong>, là điểm đến tin cậy của các chủ xe khi cần nâng cấp tiện nghi, tăng cường an toàn và làm đẹp nội ngoại thất ô tô. Chúng tôi phân phối và lắp đặt chính hãng các thương hiệu hàng đầu như <strong>Zestech, OledPro, Gotech, Teyes, TexPad, Vietmap, 70mai, Audison, Rainbow, X-Light, 3M, Kata, Kardo</strong>.
                        </p>
                        <div class="grid grid-cols-2 gap-2.5 pt-1">
                            <div class="p-3 rounded-lg bg-brand-light border border-gray-200/70">
                                <p class="text-xs font-bold text-brand-dark"><i class="fa-solid fa-shield-halved text-brand-gold mr-1.5"></i>Hàng chính hãng</p>
                                <p class="text-[11px] text-gray-500 mt-0.5">Bảo hành điện tử minh bạch</p>
                            </div>
                            <div class="p-3 rounded-lg bg-brand-light border border-gray-200/70">
                                <p class="text-xs font-bold text-brand-dark"><i class="fa-solid fa-screwdriver-wrench text-brand-gold mr-1.5"></i>Lắp đặt chuẩn zin</p>
                                <p class="text-[11px] text-gray-500 mt-0.5">Cắm giắc 100%, an toàn hệ điện</p>
                            </div>
                            <div class="p-3 rounded-lg bg-brand-light border border-gray-200/70">
                                <p class="text-xs font-bold text-brand-dark"><i class="fa-solid fa-car-side text-brand-gold mr-1.5"></i>Xưởng rộng rãi</p>
                                <p class="text-[11px] text-gray-500 mt-0.5">Tiếp nhận nhiều xe cùng lúc</p>
                            </div>
                            <div class="p-3 rounded-lg bg-brand-light border border-gray-200/70">
                                <p class="text-xs font-bold text-brand-dark"><i class="fa-solid fa-headset text-brand-gold mr-1.5"></i>Hỗ trợ tận tâm</p>
                                <p class="text-[11px] text-gray-500 mt-0.5">Tư vấn đúng nhu cầu thực tế</p>
                            </div>
                        </div>
                    </div>

                    <!-- 3 Hình ảnh cửa hàng thực tế -->
                    <div class="lg:col-span-7 grid grid-cols-12 gap-2.5 sm:gap-3">
                        <div class="col-span-12 sm:col-span-7 overflow-hidden rounded-lg border border-gray-200 cursor-pointer group" onclick="openLightbox('1f8GdrfuCoVDOLPNlmZqjjUc_XHVymxX1', 'Mặt tiền trung tâm AV Detailing Đà Nẵng')">
                            <img
                                src="https://lh3.googleusercontent.com/d/1f8GdrfuCoVDOLPNlmZqjjUc_XHVymxX1=w900"
                                alt="Cửa hàng AV Detailing Đà Nẵng"
                                onerror="handleImgError(this, '1f8GdrfuCoVDOLPNlmZqjjUc_XHVymxX1', 'Cua+Hang+AV+Detailing')"
                                class="w-full h-48 sm:h-64 object-cover group-hover:scale-105 transition-transform duration-300"
                            >
                        </div>
                        <div class="col-span-12 sm:col-span-5 grid grid-cols-2 sm:grid-cols-1 gap-2.5 sm:gap-3">
                            <div class="overflow-hidden rounded-lg border border-gray-200 cursor-pointer group" onclick="openLightbox('19OavOAB0FPzMvsLsxZCMtOLbxhh8mjwa', 'Khu vực thi công & chăm sóc xe AV Detailing')">
                                <img
                                    src="https://lh3.googleusercontent.com/d/19OavOAB0FPzMvsLsxZCMtOLbxhh8mjwa=w700"
                                    alt="Không gian xưởng AV Detailing"
                                    onerror="handleImgError(this, '19OavOAB0FPzMvsLsxZCMtOLbxhh8mjwa', 'Xuong+AV+Detailing')"
                                    class="w-full h-28 sm:h-[122px] object-cover group-hover:scale-105 transition-transform duration-300"
                                >
                            </div>
                            <div class="overflow-hidden rounded-lg border border-gray-200 cursor-pointer group" onclick="openLightbox('187kDH2UXEtEmj0kiW3dSJpi5eiLblCtc', 'Khu vực trưng bày phụ kiện ô tô AV Detailing')">
                                <img
                                    src="https://lh3.googleusercontent.com/d/187kDH2UXEtEmj0kiW3dSJpi5eiLblCtc=w700"
                                    alt="Trưng bày sản phẩm tại AV Detailing"
                                    onerror="handleImgError(this, '187kDH2UXEtEmj0kiW3dSJpi5eiLblCtc', 'Showroom+AV+Detailing')"
                                    class="w-full h-28 sm:h-[122px] object-cover group-hover:scale-105 transition-transform duration-300"
                                >
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 3. DANH MỤC SẢN PHẨM (CHIA THEO NHÓM CHUẨN FLATSOME - 2 CỘT TRÊN MOBILE) -->
        <div id="san-pham" class="site-container space-y-7 py-2">

            <!-- NHÓM 1: MÀN HÌNH & ÂM THANH -->
            <section id="cat-man-hinh-am-thanh" class="bg-white rounded-xl border border-gray-200/80 p-3.5 sm:p-5 shadow-sm">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Màn hình &amp; Âm thanh</h2>
                    <div class="flex flex-wrap items-center gap-1.5" data-filter-bar="man-hinh-am-thanh">
                        <button type="button" onclick="filterSubCategory('man-hinh-am-thanh', 'all')" class="sub-filter-btn active text-[11px] font-semibold px-2.5 py-1 rounded bg-brand-dark text-white">Tất cả</button>
                        <button type="button" onclick="filterSubCategory('man-hinh-am-thanh', 'Màn hình Android ô tô')" class="sub-filter-btn text-[11px] font-medium px-2.5 py-1 rounded bg-gray-100 text-gray-700 hover:bg-gray-200">Màn hình Android</button>
                        <button type="button" onclick="filterSubCategory('man-hinh-am-thanh', 'Android Box ô tô')" class="sub-filter-btn text-[11px] font-medium px-2.5 py-1 rounded bg-gray-100 text-gray-700 hover:bg-gray-200">Android Box</button>
                        <button type="button" onclick="filterSubCategory('man-hinh-am-thanh', 'Độ loa & Âm thanh')" class="sub-filter-btn text-[11px] font-medium px-2.5 py-1 rounded bg-gray-100 text-gray-700 hover:bg-gray-200">Độ loa &amp; Âm thanh</button>
                    </div>
                </div>
                <div id="grid-man-hinh-am-thanh" class="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-5 gap-2.5 sm:gap-4"></div>
            </section>

            <!-- NHÓM 2: CAMERA & THIẾT BỊ AN TOÀN -->
            <section id="cat-camera-an-toan" class="bg-white rounded-xl border border-gray-200/80 p-3.5 sm:p-5 shadow-sm">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Camera &amp; Thiết bị an toàn</h2>
                    <div class="flex flex-wrap items-center gap-1.5" data-filter-bar="camera-an-toan">
                        <button type="button" onclick="filterSubCategory('camera-an-toan', 'all')" class="sub-filter-btn active text-[11px] font-semibold px-2.5 py-1 rounded bg-brand-dark text-white">Tất cả</button>
                        <button type="button" onclick="filterSubCategory('camera-an-toan', 'Camera hành trình')" class="sub-filter-btn text-[11px] font-medium px-2.5 py-1 rounded bg-gray-100 text-gray-700 hover:bg-gray-200">Camera hành trình</button>
                        <button type="button" onclick="filterSubCategory('camera-an-toan', 'Camera 360 độ ô tô')" class="sub-filter-btn text-[11px] font-medium px-2.5 py-1 rounded bg-gray-100 text-gray-700 hover:bg-gray-200">Camera 360 độ</button>
                        <button type="button" onclick="filterSubCategory('camera-an-toan', 'Cảm biến áp suất lốp')" class="sub-filter-btn text-[11px] font-medium px-2.5 py-1 rounded bg-gray-100 text-gray-700 hover:bg-gray-200">Áp suất lốp TPMS</button>
                        <button type="button" onclick="filterSubCategory('camera-an-toan', 'Cảm biến va chạm')" class="sub-filter-btn text-[11px] font-medium px-2.5 py-1 rounded bg-gray-100 text-gray-700 hover:bg-gray-200">Cảm biến lùi / va chạm</button>
                    </div>
                </div>
                <div id="grid-camera-an-toan" class="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-5 gap-2.5 sm:gap-4"></div>
            </section>

            <!-- NHÓM 3: NỘI THẤT & TIỆN NGHI TRONG XE -->
            <section id="cat-noi-that-tien-nghi" class="bg-white rounded-xl border border-gray-200/80 p-3.5 sm:p-5 shadow-sm">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Nội thất &amp; Tiện nghi trong xe</h2>
                    <div class="flex flex-wrap items-center gap-1.5" data-filter-bar="noi-that-tien-nghi">
                        <button type="button" onclick="filterSubCategory('noi-that-tien-nghi', 'all')" class="sub-filter-btn active text-[11px] font-semibold px-2.5 py-1 rounded bg-brand-dark text-white">Tất cả</button>
                        <button type="button" onclick="filterSubCategory('noi-that-tien-nghi', 'Bọc ghế da ô tô')" class="sub-filter-btn text-[11px] font-medium px-2.5 py-1 rounded bg-gray-100 text-gray-700 hover:bg-gray-200">Bọc ghế da</button>
                        <button type="button" onclick="filterSubCategory('noi-that-tien-nghi', 'Thảm lót sàn')" class="sub-filter-btn text-[11px] font-medium px-2.5 py-1 rounded bg-gray-100 text-gray-700 hover:bg-gray-200">Thảm lót sàn</button>
                        <button type="button" onclick="filterSubCategory('noi-that-tien-nghi', 'Độ trần sao')" class="sub-filter-btn text-[11px] font-medium px-2.5 py-1 rounded bg-gray-100 text-gray-700 hover:bg-gray-200">Độ trần sao</button>
                        <button type="button" onclick="filterSubCategory('noi-that-tien-nghi', 'Cửa hít tự động')" class="sub-filter-btn text-[11px] font-medium px-2.5 py-1 rounded bg-gray-100 text-gray-700 hover:bg-gray-200">Cửa hít / Cốp điện</button>
                        <button type="button" onclick="filterSubCategory('noi-that-tien-nghi', 'Đề nổ từ xa Smartkey')" class="sub-filter-btn text-[11px] font-medium px-2.5 py-1 rounded bg-gray-100 text-gray-700 hover:bg-gray-200">Smartkey</button>
                    </div>
                </div>
                <div id="grid-noi-that-tien-nghi" class="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-5 gap-2.5 sm:gap-4"></div>
            </section>

            <!-- NHÓM 4: ĐỘ ĐÈN & NGOẠI THẤT -->
            <section id="cat-do-den-ngoai-that" class="bg-white rounded-xl border border-gray-200/80 p-3.5 sm:p-5 shadow-sm">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Độ đèn &amp; Ngoại thất</h2>
                    <div class="flex flex-wrap items-center gap-1.5" data-filter-bar="do-den-ngoai-that">
                        <button type="button" onclick="filterSubCategory('do-den-ngoai-that', 'all')" class="sub-filter-btn active text-[11px] font-semibold px-2.5 py-1 rounded bg-brand-dark text-white">Tất cả</button>
                        <button type="button" onclick="filterSubCategory('do-den-ngoai-that', 'Độ đèn tăng sáng')" class="sub-filter-btn text-[11px] font-medium px-2.5 py-1 rounded bg-gray-100 text-gray-700 hover:bg-gray-200">Độ đèn tăng sáng</button>
                        <button type="button" onclick="filterSubCategory('do-den-ngoai-that', 'Đèn LED nội thất')" class="sub-filter-btn text-[11px] font-medium px-2.5 py-1 rounded bg-gray-100 text-gray-700 hover:bg-gray-200">LED Ambient Light</button>
                        <button type="button" onclick="filterSubCategory('do-den-ngoai-that', 'Dán phim cách nhiệt')" class="sub-filter-btn text-[11px] font-medium px-2.5 py-1 rounded bg-gray-100 text-gray-700 hover:bg-gray-200">Phim cách nhiệt</button>
                        <button type="button" onclick="filterSubCategory('do-den-ngoai-that', 'Phụ kiện trang trí')" class="sub-filter-btn text-[11px] font-medium px-2.5 py-1 rounded bg-gray-100 text-gray-700 hover:bg-gray-200">Phụ kiện trang trí</button>
                    </div>
                </div>
                <div id="grid-do-den-ngoai-that" class="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </section>
        </div>

        <!-- 4. DỊCH VỤ LẮP ĐẶT & ĐỘ XE -->
        <section id="dich-vu-lap-dat" class="site-container py-5">
            <div class="bg-white rounded-xl border border-gray-200/80 p-4 sm:p-6 shadow-sm">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Dịch vụ lắp đặt &amp; Độ xe</h2>
                    <a href="#bao-gia" class="text-xs font-semibold text-brand-gold hover:underline">Đặt lịch thi công <i class="fa-solid fa-angle-right"></i></a>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-stretch">
                    <div class="lg:col-span-5 overflow-hidden rounded-xl border border-gray-200 cursor-pointer group" onclick="openLightbox('14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz', 'Dịch vụ lắp đặt & Độ xe chuyên nghiệp tại AV Detailing')">
                        <img
                            src="https://lh3.googleusercontent.com/d/14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz=w900"
                            alt="Dịch vụ lắp đặt và độ xe AV Detailing"
                            onerror="handleImgError(this, '14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz', 'Dich+Vu+Lap+Dat+Do+Xe')"
                            class="w-full h-60 sm:h-72 lg:h-full object-cover group-hover:scale-105 transition-transform duration-300"
                        >
                    </div>
                    <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                        <div class="p-4 rounded-xl bg-brand-light border border-gray-200/70 flex flex-col justify-between">
                            <div>
                                <div class="w-9 h-9 rounded-lg bg-brand-dark text-brand-gold flex items-center justify-center mb-2.5">
                                    <i class="fa-solid fa-display text-sm"></i>
                                </div>
                                <h3 class="text-sm font-bold text-brand-dark">Lắp Đặt Màn Hình, Camera &amp; Âm Thanh</h3>
                                <p class="text-xs text-gray-600 mt-1.5 leading-relaxed">
                                    Thi công màn hình Android, Android Box, Camera 360, loa sub &amp; loa cánh sử dụng giắc cắm zin theo xe, căn chỉnh DSP chuẩn âm học.
                                </p>
                            </div>
                            <a href="#bao-gia" onclick="prefillService('Lắp đặt Màn hình, Camera & Âm thanh')" class="mt-3 inline-flex items-center gap-1 text-xs font-semibold text-brand-gold hover:underline">
                                Đăng ký tư vấn <i class="fa-solid fa-arrow-right text-[10px]"></i>
                            </a>
                        </div>

                        <div class="p-4 rounded-xl bg-brand-light border border-gray-200/70 flex flex-col justify-between">
                            <div>
                                <div class="w-9 h-9 rounded-lg bg-brand-dark text-brand-gold flex items-center justify-center mb-2.5">
                                    <i class="fa-solid fa-lightbulb text-sm"></i>
                                </div>
                                <h3 class="text-sm font-bold text-brand-dark">Độ Đèn Bi Laser, Bi LED &amp; Ambient Light</h3>
                                <p class="text-xs text-gray-600 mt-1.5 leading-relaxed">
                                    Nâng cấp ánh sáng an toàn khi đi đêm, căn chỉnh máy đo chuẩn đăng kiểm, không gây chói mắt xe đối diện, kết hợp LED nội thất sang trọng.
                                </p>
                            </div>
                            <a href="#bao-gia" onclick="prefillService('Độ đèn Bi Laser / Bi LED & Ambient Light')" class="mt-3 inline-flex items-center gap-1 text-xs font-semibold text-brand-gold hover:underline">
                                Đăng ký tư vấn <i class="fa-solid fa-arrow-right text-[10px]"></i>
                            </a>
                        </div>

                        <div class="p-4 rounded-xl bg-brand-light border border-gray-200/70 flex flex-col justify-between">
                            <div>
                                <div class="w-9 h-9 rounded-lg bg-brand-dark text-brand-gold flex items-center justify-center mb-2.5">
                                    <i class="fa-solid fa-couch text-sm"></i>
                                </div>
                                <h3 class="text-sm font-bold text-brand-dark">Bọc Ghế Da, Trần Sao &amp; Cửa Hít Tự Động</h3>
                                <p class="text-xs text-gray-600 mt-1.5 leading-relaxed">
                                    May đo bọc ghế da Nappa, da công nghiệp ôm form chuẩn xác, lắp đặt thảm lót sàn Kata/Kardo, cửa hít Master Door và đề nổ từ xa Smartkey.
                                </p>
                            </div>
                            <a href="#bao-gia" onclick="prefillService('Bọc ghế da, Trần sao & Cửa hít tự động')" class="mt-3 inline-flex items-center gap-1 text-xs font-semibold text-brand-gold hover:underline">
                                Đăng ký tư vấn <i class="fa-solid fa-arrow-right text-[10px]"></i>
                            </a>
                        </div>

                        <div class="p-4 rounded-xl bg-brand-light border border-gray-200/70 flex flex-col justify-between">
                            <div>
                                <div class="w-9 h-9 rounded-lg bg-brand-dark text-brand-gold flex items-center justify-center mb-2.5">
                                    <i class="fa-solid fa-sparkles text-sm"></i>
                                </div>
                                <h3 class="text-sm font-bold text-brand-dark">Dán Phim Cách Nhiệt &amp; Chăm Sóc Detailing</h3>
                                <p class="text-xs text-gray-600 mt-1.5 leading-relaxed">
                                    Phòng dán phim cách nhiệt 3M tiêu chuẩn kín bụi, rửa xe chi tiết, vệ sinh khoang máy, phủ ceramic và đánh bóng hiệu chỉnh bề mặt sơn.
                                </p>
                            </div>
                            <a href="#bao-gia" onclick="prefillService('Dán phim cách nhiệt & Chăm sóc Detailing')" class="mt-3 inline-flex items-center gap-1 text-xs font-semibold text-brand-gold hover:underline">
                                Đăng ký tư vấn <i class="fa-solid fa-arrow-right text-[10px]"></i>
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 5. HÌNH ẢNH THI CÔNG THỰC TẾ TẠI AV DETAILING (10 ẢNH THỰC TẾ) -->
        <section id="hinh-anh-thuc-te" class="site-container py-4">
            <div class="bg-white rounded-xl border border-gray-200/80 p-4 sm:p-6 shadow-sm">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Hình ảnh thi công thực tế</h2>
                    <span class="text-xs text-gray-500">Bấm vào ảnh để xem kích thước lớn</span>
                </div>
                <div id="real-gallery-grid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-5 gap-2.5 sm:gap-3.5"></div>
            </div>
        </section>

        <!-- 6. DANH MỤC BÀI VIẾT / TIN TỨC TRANG CHỦ -->
        <section id="tin-tuc" class="site-container py-5">
            <div class="bg-white rounded-xl border border-gray-200/80 p-4 sm:p-6 shadow-sm">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Tin tức &amp; Kinh nghiệm chăm sóc xe</h2>
                    <div class="flex flex-wrap items-center gap-1.5">
                        <button type="button" onclick="filterPosts('all', this)" class="post-filter-btn text-[11px] font-semibold px-2.5 py-1 rounded bg-brand-dark text-white">Tất cả</button>
                        <button type="button" onclick="filterPosts('Kinh nghiệm độ xe', this)" class="post-filter-btn text-[11px] font-medium px-2.5 py-1 rounded bg-gray-100 text-gray-700 hover:bg-gray-200">Kinh nghiệm độ xe</button>
                        <button type="button" onclick="filterPosts('Chăm sóc xe', this)" class="post-filter-btn text-[11px] font-medium px-2.5 py-1 rounded bg-gray-100 text-gray-700 hover:bg-gray-200">Chăm sóc xe</button>
                        <button type="button" onclick="filterPosts('Tư vấn phụ kiện', this)" class="post-filter-btn text-[11px] font-medium px-2.5 py-1 rounded bg-gray-100 text-gray-700 hover:bg-gray-200">Tư vấn phụ kiện</button>
                    </div>
                </div>
                <div id="posts-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
            </div>
        </section>

        <!-- 7. FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ -->
        <section id="bao-gia" class="site-container py-4">
            <div class="bg-brand-dark text-white rounded-xl p-5 sm:p-8 shadow-md overflow-hidden">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
                    <div class="lg:col-span-5 space-y-3">
                        <p class="text-xs font-bold uppercase tracking-widest text-brand-gold">Tư vấn miễn phí • Báo giá nhanh</p>
                        <h2 class="text-xl sm:text-2xl font-extrabold leading-snug">
                            Gửi Yêu Cầu Tư Vấn &amp; Nhận Báo Giá Phụ Kiện Ô Tô
                        </h2>
                        <p class="text-xs sm:text-sm text-gray-300 leading-relaxed">
                            Để lại thông tin dòng xe và hạng mục bạn đang quan tâm, kỹ thuật viên AV Detailing sẽ liên hệ tư vấn cấu hình phù hợp và báo giá ưu đãi nhất trong vòng 15 phút.
                        </p>
                        <div class="pt-2 space-y-2 text-xs sm:text-sm text-gray-200">
                            <p><i class="fa-solid fa-location-dot text-brand-gold w-5"></i>69 Tuy Lý Vương, Ngũ Hành Sơn, Đà Nẵng</p>
                            <p><i class="fa-solid fa-phone text-brand-gold w-5"></i>Hotline / Zalo: <a href="tel:0905451509" class="font-bold text-white hover:text-brand-gold">0905.451.509</a></p>
                            <p><i class="fa-solid fa-clock text-brand-gold w-5"></i>Giờ làm việc: 08:00 – 18:00 (Thứ 2 – Chủ Nhật)</p>
                        </div>
                    </div>

                    <div class="lg:col-span-7 bg-white text-brand-dark rounded-xl p-4 sm:p-6 shadow-lg">
                        <form id="quote-form" class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                            <div>
                                <label for="q-name" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                                <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3.5 py-2.5 text-xs sm:text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-gold">
                            </div>
                            <div>
                                <label for="q-phone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                                <input id="q-phone" type="tel" required placeholder="Ví dụ: 0905..." class="w-full px-3.5 py-2.5 text-xs sm:text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-gold">
                            </div>
                            <div>
                                <label for="q-car" class="block text-xs font-semibold text-gray-700 mb-1">Dòng xe &amp; Đời xe</label>
                                <input id="q-car" type="text" placeholder="Ví dụ: Mazda CX-5 2024, VF3..." class="w-full px-3.5 py-2.5 text-xs sm:text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-gold">
                            </div>
                            <div>
                                <label for="q-service" class="block text-xs font-semibold text-gray-700 mb-1">Sản phẩm / Dịch vụ quan tâm</label>
                                <select id="q-service" class="w-full px-3.5 py-2.5 text-xs sm:text-sm border border-gray-300 rounded-lg bg-white focus:outline-none focus:border-brand-gold">
                                    <option value="Màn hình Android & Android Box">Màn hình Android &amp; Android Box</option>
                                    <option value="Độ loa & Âm thanh ô tô">Độ loa &amp; Âm thanh ô tô</option>
                                    <option value="Camera hành trình & Camera 360">Camera hành trình &amp; Camera 360</option>
                                    <option value="Cảm biến áp suất lốp & Cảm biến lùi">Cảm biến áp suất lốp &amp; Cảm biến lùi</option>
                                    <option value="Bọc ghế da, Thảm sàn & Trần sao">Bọc ghế da, Thảm sàn &amp; Trần sao</option>
                                    <option value="Cửa hít, Cốp điện & Smartkey">Cửa hít, Cốp điện &amp; Smartkey</option>
                                    <option value="Độ đèn Bi Laser / Bi LED & Ambient Light">Độ đèn Bi Laser / Bi LED &amp; Ambient Light</option>
                                    <option value="Dán phim cách nhiệt 3M & Phụ kiện ngoại thất">Dán phim cách nhiệt 3M &amp; Phụ kiện ngoại thất</option>
                                    <option value="Dịch vụ lắp đặt & Độ xe tổng hợp">Dịch vụ lắp đặt &amp; Độ xe tổng hợp</option>
                                </select>
                            </div>
                            <div class="sm:col-span-2">
                                <label for="q-note" class="block text-xs font-semibold text-gray-700 mb-1">Nội dung yêu cầu chi tiết</label>
                                <textarea id="q-note" rows="3" placeholder="Nhập nhu cầu cụ thể để chúng tôi báo giá chính xác nhất..." class="w-full px-3.5 py-2 text-xs sm:text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-gold"></textarea>
                            </div>
                            <div class="sm:col-span-2 flex flex-col sm:flex-row items-stretch sm:items-center justify-between gap-3 pt-1">
                                <button type="submit" class="inline-flex items-center justify-center gap-2 bg-brand-gold hover:bg-brand-goldHover text-brand-dark font-bold text-xs sm:text-sm px-6 py-3 rounded-lg transition-colors">
                                    <i class="fa-solid fa-paper-plane"></i>
                                    <span>Gửi yêu cầu báo giá</span>
                                </button>
                                <span class="text-[11px] text-gray-500">Hoặc gọi trực tiếp: <strong class="text-brand-red">0905.451.509</strong></span>
                            </div>
                        </form>
                        <!-- Thông báo gửi thành công (không dùng alert) -->
                        <div id="quote-feedback" class="hidden mt-3 p-3 rounded-lg bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs sm:text-sm font-medium"></div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 8. BẢN ĐỒ GOOGLE MAP & FANPAGE FACEBOOK TRANG CHỦ -->
        <section id="lien-he" class="site-container py-5">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
                <!-- Cột Trái: Google Map 69 Tuy Lý Vương, Ngũ Hành Sơn, Đà Nẵng -->
                <div class="lg:col-span-7 bg-white rounded-xl border border-gray-200/80 p-4 sm:p-5 shadow-sm flex flex-col">
                    <div class="flatsome-section-header">
                        <h2 class="flatsome-section-title">Bản đồ chỉ đường Google Map</h2>
                        <a
                            href="https://www.google.com/maps/search/?api=1&query=69+Tuy+L%C3%BD+V%C6%B0%C6%A1ng,+Ng%C5%A9+H%C3%A0nh+S%C6%A1n,+%C4%90%C3%A0+N%E1%BA%B5ng"
                            target="_blank"
                            rel="noopener noreferrer"
                            class="text-xs font-semibold text-brand-gold hover:underline"
                        >
                            Mở Google Maps <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i>
                        </a>
                    </div>
                    <p class="text-xs text-gray-600 mb-3">
                        <i class="fa-solid fa-location-dot text-brand-red mr-1"></i>
                        <strong>AV Detailing:</strong> 69 Tuy Lý Vương, Ngũ Hành Sơn, Đà Nẵng — SĐT: <strong>0905.451.509</strong>
                    </p>
                    <div class="w-full flex-1 min-h-[300px] sm:min-h-[360px] rounded-lg overflow-hidden border border-gray-200 bg-gray-100">
                        <iframe
                            title="Bản đồ AV Detailing - 69 Tuy Lý Vương, Ngũ Hành Sơn, Đà Nẵng"
                            src="https://maps.google.com/maps?q=69%20Tuy%20L%C3%BD%20V%C6%B0%C6%A1ng,%20Ng%C5%A9%20H%C3%A0nh%20S%C6%A1n,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                            class="w-full h-full min-h-[300px] sm:min-h-[360px] border-0"
                            loading="lazy"
                            referrerpolicy="no-referrer-when-downgrade"
                        ></iframe>
                    </div>
                </div>

                <!-- Cột Phải: Fanpage Facebook AV Detailing -->
                <div class="lg:col-span-5 bg-white rounded-xl border border-gray-200/80 p-4 sm:p-5 shadow-sm flex flex-col">
                    <div class="flatsome-section-header">
                        <h2 class="flatsome-section-title">Fanpage Facebook AV Detailing</h2>
                        <a
                            href="https://www.facebook.com/profile.php?id=100094992084905"
                            target="_blank"
                            rel="noopener noreferrer"
                            class="text-xs font-semibold text-[#1877f2] hover:underline"
                        >
                            Theo dõi ngay <i class="fa-brands fa-facebook"></i>
                        </a>
                    </div>

                    <!-- Thẻ nhận diện Fanpage hiển thị rõ ràng trên mọi trình duyệt -->
                    <div class="rounded-lg border border-gray-200 overflow-hidden mb-3">
                        <div class="relative h-28 bg-brand-dark overflow-hidden">
                            <img
                                src="https://lh3.googleusercontent.com/d/1f8GdrfuCoVDOLPNlmZqjjUc_XHVymxX1=w800"
                                alt="Ảnh bìa Fanpage AV Detailing"
                                onerror="handleImgError(this, '1f8GdrfuCoVDOLPNlmZqjjUc_XHVymxX1', 'AV+Detailing+Fanpage')"
                                class="w-full h-full object-cover opacity-70"
                            >
                            <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/30 to-transparent"></div>
                            <div class="absolute bottom-2.5 left-3 right-3 flex items-center gap-3">
                                <img
                                    src="https://lh3.googleusercontent.com/d/13GDefEnWVptp-d_1hlj8758H6XHCOWp4=w200"
                                    alt="Avatar AV Detailing"
                                    onerror="handleImgError(this, '13GDefEnWVptp-d_1hlj8758H6XHCOWp4', 'AV')"
                                    class="w-12 h-12 rounded-lg object-contain bg-white p-1 border-2 border-brand-gold shrink-0"
                                >
                                <div class="min-w-0 text-white">
                                    <p class="text-sm font-bold truncate">AV Detailing</p>
                                    <p class="text-[11px] text-gray-200 truncate">Chăm sóc &amp; Độ phụ kiện ô tô Đà Nẵng</p>
                                </div>
                            </div>
                        </div>
                        <div class="p-3 bg-gray-50 flex flex-wrap items-center justify-between gap-2">
                            <span class="text-xs text-gray-600"><i class="fa-solid fa-phone text-brand-gold mr-1"></i>0905.451.509</span>
                            <div class="flex items-center gap-2">
                                <a
                                    href="https://www.facebook.com/profile.php?id=100094992084905"
                                    target="_blank"
                                    rel="noopener noreferrer"
                                    class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded bg-[#1877f2] hover:bg-[#125ec4] text-white text-xs font-semibold transition-colors"
                                >
                                    <i class="fa-brands fa-facebook-f"></i> Thích Trang
                                </a>
                                <a
                                    href="https://www.facebook.com/profile.php?id=100094992084905"
                                    target="_blank"
                                    rel="noopener noreferrer"
                                    class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded bg-white border border-gray-300 hover:bg-gray-100 text-gray-700 text-xs font-semibold transition-colors"
                                >
                                    <i class="fa-brands fa-facebook-messenger text-[#0084ff]"></i> Nhắn tin
                                </a>
                            </div>
                        </div>
                    </div>

                    <!-- Khung nhúng trực tiếp Facebook Page Plugin -->
                    <div class="w-full flex-1 min-h-[215px] rounded-lg overflow-hidden border border-gray-200 bg-gray-50">
                        <iframe
                            title="Fanpage Facebook AV Detailing"
                            src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D100094992084905&tabs=timeline&width=500&height=230&small_header=true&adapt_container_width=true&hide_cover=false&show_facepile=true"
                            class="w-full h-[230px] border-0 overflow-hidden"
                            scrolling="no"
                            frameborder="0"
                            allowfullscreen="true"
                            allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                        ></iframe>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ======================== FOOTER CHUẨN FLATSOME ======================== -->
    <footer class="bg-brand-dark text-gray-300 border-t-4 border-brand-gold mt-6">
        <div class="site-container py-9 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-7 text-xs sm:text-sm">
            <!-- Cột 1: Thông tin cửa hàng -->
            <div class="space-y-3">
                <div class="flex items-center gap-2.5">
                    <img
                        src="https://lh3.googleusercontent.com/d/13GDefEnWVptp-d_1hlj8758H6XHCOWp4=w300"
                        alt="AV Detailing Logo"
                        onerror="handleImgError(this, '13GDefEnWVptp-d_1hlj8758H6XHCOWp4', 'AV+Detailing')"
                        class="h-10 w-auto object-contain rounded bg-white p-1"
                    >
                    <div>
                        <p class="text-white font-extrabold text-sm">AV DETAILING</p>
                        <p class="text-[11px] text-brand-gold">avdetailing.com</p>
                    </div>
                </div>
                <p class="text-xs text-gray-400 leading-relaxed">
                    Trung tâm chăm sóc xe hơi và nâng cấp phụ kiện ô tô chính hãng tại Đà Nẵng. Uy tín – Chất lượng – Tận tâm trên từng chi tiết.
                </p>
                <div class="space-y-1.5 text-xs">
                    <p><i class="fa-solid fa-location-dot text-brand-gold w-4"></i>69 Tuy Lý Vương, Ngũ Hành Sơn, Đà Nẵng</p>
                    <p><i class="fa-solid fa-phone text-brand-gold w-4"></i>Hotline: <a href="tel:0905451509" class="text-white font-semibold hover:text-brand-gold">0905.451.509</a></p>
                    <p><i class="fa-solid fa-globe text-brand-gold w-4"></i>Website: <a href="https://avdetailing.com" class="text-white hover:text-brand-gold">avdetailing.com</a></p>
                </div>
            </div>

            <!-- Cột 2: Danh mục sản phẩm -->
            <div>
                <h3 class="text-white font-bold uppercase text-xs tracking-wider pb-2 mb-3 border-b border-white/10">Danh mục sản phẩm</h3>
                <ul class="space-y-2 text-xs">
                    <li><a href="#cat-man-hinh-am-thanh" class="hover:text-brand-gold transition-colors">Màn hình Android &amp; Android Box</a></li>
                    <li><a href="#cat-man-hinh-am-thanh" class="hover:text-brand-gold transition-colors">Độ loa Sub, Loa cánh &amp; Âm thanh</a></li>
                    <li><a href="#cat-camera-an-toan" class="hover:text-brand-gold transition-colors">Camera hành trình &amp; Camera 360 độ</a></li>
                    <li><a href="#cat-camera-an-toan" class="hover:text-brand-gold transition-colors">Cảm biến áp suất lốp &amp; Cảm biến lùi</a></li>
                    <li><a href="#cat-noi-that-tien-nghi" class="hover:text-brand-gold transition-colors">Bọc ghế da, Thảm sàn, Cửa hít &amp; Smartkey</a></li>
                    <li><a href="#cat-do-den-ngoai-that" class="hover:text-brand-gold transition-colors">Độ đèn Bi Laser, LED Ambient &amp; Phim 3M</a></li>
                </ul>
            </div>

            <!-- Cột 3: Hỗ trợ & Dịch vụ -->
            <div>
                <h3 class="text-white font-bold uppercase text-xs tracking-wider pb-2 mb-3 border-b border-white/10">Dịch vụ &amp; Hỗ trợ</h3>
                <ul class="space-y-2 text-xs">
                    <li><a href="#gioi-thieu" class="hover:text-brand-gold transition-colors">Giới thiệu AV Detailing</a></li>
                    <li><a href="#dich-vu-lap-dat" class="hover:text-brand-gold transition-colors">Dịch vụ lắp đặt &amp; Độ xe</a></li>
                    <li><a href="#hinh-anh-thuc-te" class="hover:text-brand-gold transition-colors">Hình ảnh thi công thực tế</a></li>
                    <li><a href="#tin-tuc" class="hover:text-brand-gold transition-colors">Tin tức &amp; Kinh nghiệm chăm sóc xe</a></li>
                    <li><a href="#bao-gia" class="hover:text-brand-gold transition-colors">Yêu cầu báo giá theo dòng xe</a></li>
                    <li><a href="#lien-he" class="hover:text-brand-gold transition-colors">Chỉ đường đến cửa hàng</a></li>
                </ul>
            </div>

            <!-- Cột 4: Kết nối nhanh -->
            <div>
                <h3 class="text-white font-bold uppercase text-xs tracking-wider pb-2 mb-3 border-b border-white/10">Kết nối với AV Detailing</h3>
                <p class="text-xs text-gray-400 mb-3">Liên hệ ngay qua Zalo, Facebook hoặc Hotline để được tư vấn trực tiếp từ kỹ thuật viên.</p>
                <div class="flex flex-wrap gap-2">
                    <a href="tel:0905451509" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-lg bg-brand-red text-white text-xs font-semibold hover:opacity-90">
                        <i class="fa-solid fa-phone"></i> 0905.451.509
                    </a>
                    <a href="https://zalo.me/0905451509" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-lg bg-[#0068ff] text-white text-xs font-semibold hover:opacity-90">
                        <i class="fa-solid fa-comment-dots"></i> Zalo
                    </a>
                    <a href="https://www.facebook.com/profile.php?id=100094992084905" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-lg bg-[#1877f2] text-white text-xs font-semibold hover:opacity-90">
                        <i class="fa-brands fa-facebook-f"></i> Facebook
                    </a>
                </div>
            </div>
        </div>

        <div class="border-t border-white/10 py-3.5 text-center text-[11px] sm:text-xs text-gray-400">
            <div class="site-container">
                © 2026 <strong>AV Detailing (avdetailing.com)</strong> – 69 Tuy Lý Vương, Ngũ Hành Sơn, Đà Nẵng. Hotline: 0905.451.509.
            </div>
        </div>
    </footer>

    <!-- ======================== NÚT LIÊN HỆ NỔI (ZALO, FACEBOOK, HOTLINE) ======================== -->
    <div class="floating-contact-stack" aria-label="Liên hệ nhanh">
        <!-- Nút Facebook -->
        <a
            href="https://www.facebook.com/profile.php?id=100094992084905"
            target="_blank"
            rel="noopener noreferrer"
            class="contact-fab fab-facebook"
            title="Facebook AV Detailing"
        >
            <span class="w-7 h-7 rounded-full bg-white/20 flex items-center justify-center shrink-0">
                <i class="fa-brands fa-facebook-f text-sm"></i>
            </span>
            <span class="hidden md:inline whitespace-nowrap">Facebook</span>
        </a>

        <!-- Nút Zalo -->
        <a
            href="https://zalo.me/0905451509"
            target="_blank"
            rel="noopener noreferrer"
            class="contact-fab fab-zalo"
            title="Chat Zalo AV Detailing"
        >
            <span class="w-7 h-7 rounded-full bg-white/20 flex items-center justify-center shrink-0 font-extrabold text-[11px]">
                Zalo
            </span>
            <span class="hidden md:inline whitespace-nowrap">Zalo 0905.451.509</span>
        </a>

        <!-- Nút Hotline -->
        <a
            href="tel:0905451509"
            class="contact-fab fab-hotline"
            title="Gọi Hotline 0905.451.509"
        >
            <span class="w-7 h-7 rounded-full bg-white/20 flex items-center justify-center shrink-0">
                <i class="fa-solid fa-phone-volume text-sm"></i>
            </span>
            <span class="hidden md:inline whitespace-nowrap">0905.451.509</span>
        </a>
    </div>

    <!-- ======================== GIỎ HÀNG SLIDE-OUT (CHUẨN FLATSOME) ======================== -->
    <div id="cart-overlay" class="fixed inset-0 bg-black/60 z-[90] hidden"></div>
    <aside id="cart-drawer" class="fixed top-0 right-0 bottom-0 w-[90%] max-w-[380px] bg-white z-[95] translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
        <div class="flex items-center justify-between px-4 py-3.5 bg-brand-dark text-white border-b-2 border-brand-gold">
            <h3 class="text-sm font-bold uppercase tracking-wide"><i class="fa-solid fa-bag-shopping text-brand-gold mr-2"></i>Giỏ hàng của bạn</h3>
            <button type="button" id="cart-close-btn" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-full bg-white/10 hover:bg-white/20 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>

        <div id="cart-items-list" class="flex-1 overflow-y-auto p-4 space-y-3"></div>

        <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-semibold text-gray-700">Tạm tính:</span>
                <span id="cart-subtotal" class="text-base font-extrabold text-brand-red">0₫</span>
            </div>
            <div id="cart-checkout-box" class="space-y-2">
                <input id="cart-customer-phone" type="tel" placeholder="Nhập SĐT của bạn để đặt lịch lắp đặt..." class="w-full px-3 py-2 text-xs border border-gray-300 rounded-lg focus:outline-none focus:border-brand-gold">
                <button type="button" id="cart-order-btn" class="w-full py-2.5 rounded-lg bg-brand-gold hover:bg-brand-goldHover text-brand-dark font-bold text-xs sm:text-sm transition-colors">
                    Đặt hàng &amp; Giữ giá ưu đãi
                </button>
            </div>
            <div id="cart-feedback" class="hidden p-2.5 rounded-lg bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs font-medium"></div>
        </div>
    </aside>

    <!-- ======================== MODAL CHI TIẾT SẢN PHẨM (FLATSOME QUICK VIEW) ======================== -->
    <div id="product-modal" class="fixed inset-0 z-[100] hidden items-center justify-center bg-black/70 p-3 sm:p-5">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button type="button" onclick="closeProductModal()" aria-label="Đóng" class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-gray-200 text-gray-700 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="product-modal-body" class="p-4 sm:p-6"></div>
        </div>
    </div>

    <!-- ======================== MODAL ĐỌC BÀI VIẾT TIN TỨC ======================== -->
    <div id="post-modal" class="fixed inset-0 z-[100] hidden items-center justify-center bg-black/70 p-3 sm:p-5">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button type="button" onclick="closePostModal()" aria-label="Đóng bài viết" class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-gray-200 text-gray-700 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="post-modal-body" class="p-5 sm:p-7"></div>
        </div>
    </div>

    <!-- ======================== LIGHTBOX XEM ẢNH THỰC TẾ ======================== -->
    <div id="lightbox-modal" class="fixed inset-0 z-[110] hidden items-center justify-center bg-black/90 p-4" onclick="closeLightbox(event)">
        <button type="button" onclick="closeLightbox()" aria-label="Đóng ảnh" class="absolute top-4 right-4 w-10 h-10 rounded-full bg-white/15 hover:bg-white/30 text-white flex items-center justify-center text-lg">
            <i class="fa-solid fa-xmark"></i>
        </button>
        <div class="max-w-4xl w-full flex flex-col items-center gap-3" onclick="event.stopPropagation()">
            <img id="lightbox-img" src="" alt="Xem ảnh thực tế" class="max-h-[80vh] w-auto max-w-full rounded-lg object-contain shadow-2xl">
            <p id="lightbox-caption" class="text-white text-xs sm:text-sm text-center font-medium"></p>
        </div>
    </div>

    <!-- Toast thông báo gọn nhẹ -->
    <div id="toast-box" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-[120] hidden bg-brand-dark text-white text-xs sm:text-sm font-medium px-4 py-2.5 rounded-full shadow-xl border border-brand-gold/50"></div>

    <!-- ======================== JAVASCRIPT LOGIC ======================== -->
    <script>
        /* =========================================================================
           1. TIỆN ÍCH ẢNH GOOGLE DRIVE CÓ FALLBACK AN TOÀN
        ========================================================================= */
        function gdUrl(fileId, width = 700) {
            return `https://lh3.googleusercontent.com/d/${fileId}=w${width}`;
        }

        function handleImgError(imgEl, fileId, fallbackText) {
            const step = Number(imgEl.dataset.errStep || 0);
            if (step === 0) {
                imgEl.dataset.errStep = 1;
                imgEl.src = `https://drive.google.com/thumbnail?id=${fileId}&sz=w800`;
            } else if (step === 1) {
                imgEl.dataset.errStep = 2;
                imgEl.src = `https://placehold.co/600x480/14171c/c89b3c?text=${encodeURIComponent(fallbackText || 'AV Detailing')}`;
            }
        }

        function formatVND(amount) {
            return Number(amount).toLocaleString('vi-VN') + '₫';
        }

        function calcDiscount(original, sale) {
            if (!original || original <= sale) return 0;
            return Math.round(((original - sale) / original) * 100);
        }

        /* =========================================================================
           2. DỮ LIỆU ĐẦY ĐỦ 23 SẢN PHẨM CHÍNH XÁC THEO DANH MỤC & ẢNH GOOGLE DRIVE
        ========================================================================= */
        const PRODUCTS = [
            // --- MÀN HÌNH & ÂM THANH ---
            {
                id: 'sp-1',
                name: 'Màn Hình Z100 Zestech',
                category: 'man-hinh-am-thanh',
                subCategory: 'Màn hình Android ô tô',
                imgId: '1LzU7l66kXTclnBLUJcEV1PgZ9s0lRwNg',
                originalPrice: 8400000,
                salePrice: 7400000,
                desc: 'Màn hình Android Zestech Z100 chính hãng, cấu hình ổn định, tích hợp điều khiển giọng nói Kiki, bản đồ chỉ đường thông minh và kho giải trí đa phương tiện.'
            },
            {
                id: 'sp-2',
                name: 'Màn Hình DVD Android OledPro A3 PlaTinum',
                category: 'man-hinh-am-thanh',
                subCategory: 'Màn hình Android ô tô',
                imgId: '1tZC9e54fy_V52g31HKq3MqvNLmComkRC',
                originalPrice: 6500000,
                salePrice: 5500000,
                desc: 'Màn hình DVD Android OledPro A3 Platinum tấm nền QLED sắc nét, cảm ứng mượt mà, hỗ trợ chia đôi màn hình và kết nối sim 4G tốc độ cao.'
            },
            {
                id: 'sp-3',
                name: 'Màn hình ô tô thông minh Gotech G3',
                category: 'man-hinh-am-thanh',
                subCategory: 'Màn hình Android ô tô',
                imgId: '14rvKFzdePxGGwnTkt-nEpg1_Q_9NoPvF',
                originalPrice: 7200000,
                salePrice: 6400000,
                desc: 'Màn hình thông minh Gotech G3 thiết kế tinh tế, tích hợp trợ lý ảo Gotech Assistant, Apple CarPlay không dây và bảo hành điện tử chính hãng.'
            },
            {
                id: 'sp-4',
                name: 'Màn Hình Teyes CC4 Pro',
                category: 'man-hinh-am-thanh',
                subCategory: 'Màn hình Android ô tô',
                imgId: '1TaiIihAQVy2N-zHEvZw99XhYloiNvsxv',
                originalPrice: 28900000,
                salePrice: 26990000,
                desc: 'Siêu phẩm màn hình cao cấp Teyes CC4 Pro hiệu năng vượt trội, hiển thị 2K siêu nét, bộ xử lý âm thanh DSP cao cấp dành cho chủ xe đam mê công nghệ.'
            },
            {
                id: 'sp-5',
                name: 'Android Box Texpad TP650 Plus',
                category: 'man-hinh-am-thanh',
                subCategory: 'Android Box ô tô',
                imgId: '1lzzCpPziESmFucaObp6M-ZVho3eYKE8q',
                originalPrice: 7500000,
                salePrice: 6800000,
                desc: 'Chuyển đổi màn hình zin có Apple CarPlay thành màn hình Android thông minh chỉ với 1 thao tác cắm giắc USB, giữ nguyên 100% hệ thống zin của xe.'
            },
            {
                id: 'sp-6',
                name: 'Loa Sub ô tô Audison APBX 10DS',
                category: 'man-hinh-am-thanh',
                subCategory: 'Độ loa & Âm thanh',
                imgId: '1H3diUFgbZoVctUdN1hFFoMQdDNXvrvdT',
                originalPrice: 11500000,
                salePrice: 9800000,
                desc: 'Loa siêu trầm Audison APBX 10DS thương hiệu Ý, kích thước thùng gọn gàng tối ưu không gian cốp, tái tạo dải trầm sâu, chắc và đầy nội lực.'
            },
            {
                id: 'sp-7',
                name: 'Loa cánh Rainbow SL C6.2',
                category: 'man-hinh-am-thanh',
                subCategory: 'Độ loa & Âm thanh',
                imgId: '1lFGu32Ejw8_AWZ4Ip2LHSZwxm7kz-GNt',
                originalPrice: 8900000,
                salePrice: 7800000,
                desc: 'Bộ loa cánh 2-way Rainbow SL C6.2 chuẩn âm thanh Đức, chất âm trong trẻo, chi tiết dải trung và dải cao mượt mà, nâng tầm trải nghiệm nghe nhạc trên xe.'
            },

            // --- CAMERA & THIẾT BỊ AN TOÀN ---
            {
                id: 'sp-8',
                name: 'Camera hành trình Vietmap S720',
                category: 'camera-an-toan',
                subCategory: 'Camera hành trình',
                imgId: '1rJTqf-IudE7Z-I9PNF_d9SloT7XOeYuR',
                originalPrice: 3990000,
                salePrice: 3590000,
                desc: 'Camera hành trình Vietmap S720 ghi hình 4K siêu nét trước sau, cảnh báo biển báo giao thông bằng giọng nói, kết nối Wi-Fi trích xuất video nhanh chóng.'
            },
            {
                id: 'sp-9',
                name: 'Camera hành trình 70mai A800SE SpeedEye',
                category: 'camera-an-toan',
                subCategory: 'Camera hành trình',
                imgId: '1y7tzFaEj9B0_47ZOA7vFBUIIRW_DzdW-',
                originalPrice: 3590000,
                salePrice: 3190000,
                desc: 'Camera hành trình 70mai A800SE SpeedEye ghi hình chuẩn 4K UHD sắc nét ngày và đêm, tích hợp GPS, hỗ trợ cảnh báo lái xe an toàn ADAS.'
            },
            {
                id: 'sp-10',
                name: 'Camera 360 ô tô TexPad Zone 4 Plus',
                category: 'camera-an-toan',
                subCategory: 'Camera 360 độ ô tô',
                imgId: '1cVhdCOBPo1PBcysohPNzWues-typv640',
                originalPrice: 11800000,
                salePrice: 9800000,
                desc: 'Hệ thống 4 mắt camera Sony sắc nét quan sát toàn cảnh xung quanh xe, xóa bỏ hoàn toàn điểm mù khi lùi đỗ hoặc di chuyển trong đường hẹp.'
            },
            {
                id: 'sp-11',
                name: 'Cảm Biến Áp Suất Lốp Ô Tô TexPad TX900',
                category: 'camera-an-toan',
                subCategory: 'Cảm biến áp suất lốp',
                imgId: '1grVSNuxtImpuFVIvnDrUikuaaJ00GA2Q',
                originalPrice: 2800000,
                salePrice: 2400000,
                desc: 'Cảm biến áp suất lốp van trong TexPad TX900 theo dõi chính xác áp suất và nhiệt độ 4 bánh xe theo thời gian thực, cảnh báo kịp thời khi lốp xì hơi.'
            },
            {
                id: 'sp-12',
                name: 'Cảm biến lùi TexPad Zone 3 Sensor',
                category: 'camera-an-toan',
                subCategory: 'Cảm biến va chạm',
                imgId: '1QrWiXWd-GC15sU3o5Y8jpiheFbtMyVTp',
                originalPrice: 2500000,
                salePrice: 2100000,
                desc: 'Bộ cảm biến lùi & chống va chạm TexPad Zone 3 Sensor đo khoảng cách chướng ngại vật chính xác, cảnh báo bằng âm thanh và hiển thị trực quan.'
            },

            // --- NỘI THẤT & TIỆN NGHI TRONG XE ---
            {
                id: 'sp-13',
                name: 'Bọc Ghế Da Ô Tô Nappa',
                category: 'noi-that-tien-nghi',
                subCategory: 'Bọc ghế da ô tô',
                imgId: '1gHpjY5t6n2WyMBIHO5VSk-S3-QT46akc',
                originalPrice: 9500000,
                salePrice: 8200000,
                desc: 'Chất liệu da Nappa cao cấp mềm mịn, thoáng khí, không mùi, đường may tỉ mỉ ôm sát form ghế giúp khoang nội thất sang trọng và đẳng cấp hơn.'
            },
            {
                id: 'sp-14',
                name: 'Bọc ghế da công nghiệp cho ô tô',
                category: 'noi-that-tien-nghi',
                subCategory: 'Bọc ghế da ô tô',
                imgId: '1Nb5-cO3brIj2ezYl0DM2FeToraLmQPUN',
                originalPrice: 6200000,
                salePrice: 5400000,
                desc: 'Bọc ghế da công nghiệp độ bền cao, chống thấm nước, dễ dàng vệ sinh, đa dạng màu sắc phối theo phong thủy và sở thích của chủ xe.'
            },
            {
                id: 'sp-15',
                name: 'Thảm Lót Sàn ô tô Kata',
                category: 'noi-that-tien-nghi',
                subCategory: 'Thảm lót sàn',
                imgId: '1lg3cEcllr-CQMEXT4vCo3EIiejl74Ip2',
                originalPrice: 2390000,
                salePrice: 1990000,
                desc: 'Thảm lót sàn Kata PVC nguyên sinh an toàn tuyệt đối, không mùi khó chịu, thiết kế cắt CNC vừa khít sàn từng dòng xe, chống trơn trượt vượt trội.'
            },
            {
                id: 'sp-16',
                name: 'Thảm lót sàn ô tô Kardo',
                category: 'noi-that-tien-nghi',
                subCategory: 'Thảm lót sàn',
                imgId: '1AWSosI9HzvhRmlz5FkRY0CCtgurHa-A6',
                originalPrice: 2600000,
                salePrice: 2250000,
                desc: 'Thảm đúc khuôn TPE Kardo thiết kế tràn viền chống nước, giữ bụi bẩn hiệu quả, dễ dàng tháo rửa chỉ trong vài phút và bền bỉ theo năm tháng.'
            },
            {
                id: 'sp-17',
                name: 'Led trần sao rơi (360 bóng)',
                category: 'noi-that-tien-nghi',
                subCategory: 'Độ trần sao',
                imgId: '1DG7Gt4dP9Zhkc4D1NexfMX48CtneVjOA',
                originalPrice: 5500000,
                salePrice: 4500000,
                desc: 'Độ trần sao rơi 360 sợi quang lấp lánh kết hợp hiệu ứng sao băng độc đáo, điều chỉnh màu sắc và chế độ nháy theo nhạc qua điện thoại.'
            },
            {
                id: 'sp-18',
                name: 'Cửa hít ô tô tự động Master Door',
                category: 'noi-that-tien-nghi',
                subCategory: 'Cửa hít tự động',
                imgId: '1Yu_EACTGqjhRSOd1hFlC5PZKncWrW1nW',
                originalPrice: 14500000,
                salePrice: 12800000,
                desc: 'Cửa hít tự động Master Door đóng cửa êm ái không cần dùng lực mạnh, tích hợp cảm biến chống kẹt an toàn cho trẻ nhỏ, lắp đặt hoàn toàn theo ngàm zin.'
            },
            {
                id: 'sp-19',
                name: 'Smartkey Ô Tô DSmart - Chìa Khóa Thông Minh Thế Hệ Mới',
                category: 'noi-that-tien-nghi',
                subCategory: 'Đề nổ từ xa Smartkey',
                imgId: '16-iOHohmiLJS43Rglte04zGcrSRyZvlT',
                originalPrice: 4200000,
                salePrice: 3600000,
                desc: 'Hệ thống đề nổ từ xa Smartkey DSmart giúp làm mát khoang xe trước khi lên, tự động đóng mở cửa khi lại gần hoặc đi xa, nâng cao sự tiện nghi.'
            },

            // --- ĐỘ ĐÈN & NGOẠI THẤT ---
            {
                id: 'sp-20',
                name: 'Đèn bi Laser Mini Xlight F+ Ultra',
                category: 'do-den-ngoai-that',
                subCategory: 'Độ đèn tăng sáng',
                imgId: '1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm',
                originalPrice: 10500000,
                salePrice: 9450000,
                desc: 'Module Bi Laser Mini X-Light F+ Ultra thiết kế nhỏ gọn phù hợp các dòng xe chóa đèn hẹp, ánh sáng Cos rộng mịn và Pha Laser chiếu xa mạnh mẽ.'
            },
            {
                id: 'sp-21',
                name: 'Bộ đèn LED khoang nội thất Ambient light V3 cao cấp',
                category: 'do-den-ngoai-that',
                subCategory: 'Đèn LED nội thất',
                imgId: '1RyV6gmXqICgSLpfOFsGL2SHiPeZ6agkx',
                originalPrice: 4500000,
                salePrice: 3800000,
                desc: 'Bộ đèn LED viền nội thất Ambient Light V3 64 màu đổi màu mượt mà, tích hợp chế độ chạy đuổi và đồng bộ theo điệu nhạc qua ứng dụng di động.'
            },
            {
                id: 'sp-22',
                name: 'Phim Cách Nhiệt 3M CR20 Cho Kính Sườn Giữa Xe Ô Tô',
                category: 'do-den-ngoai-that',
                subCategory: 'Dán phim cách nhiệt',
                imgId: '1yTAntL8hY5wy3nkVgvMleeqsfP_MZVpV',
                originalPrice: 4800000,
                salePrice: 4100000,
                desc: 'Phim cách nhiệt 3M Crystalline CR20 chính hãng công nghệ quang học 200 lớp, cản tia UV 99.9%, giảm chói tối ưu và bảo vệ sự riêng tư khoang xe.'
            },
            {
                id: 'sp-23',
                name: 'Vè che mưa xe Chevrolet Aveo (2011-2025) ABS cao cấp viền Inox',
                category: 'do-den-ngoai-that',
                subCategory: 'Phụ kiện trang trí',
                imgId: '1ulCe8i9-TnMJLsFirqc7Wa8p4zA3Q61I',
                originalPrice: 650000,
                salePrice: 520000,
                desc: 'Bộ vè che mưa nhựa ABS cao cấp phối viền Inox sáng bóng dành cho Chevrolet Aveo (2011-2025), giúp hé kính thoáng khí khi trời mưa và tăng thẩm mỹ ngoại thất.'
            }
        ];

        /* =========================================================================
           3. DỮ LIỆU 10 ẢNH THI CÔNG THỰC TẾ TẠI AV DETAILING
        ========================================================================= */
        const REAL_PHOTOS = [
            { id: '1MNb6aSWUDnvmTpBsEkFSINoWqw-baB8F', title: 'Thi công thực tế tại AV Detailing #1' },
            { id: '1-cOVeygdnAjZKZh9qKAqkYu9_A0Oq5ZG', title: 'Thi công thực tế tại AV Detailing #2' },
            { id: '1zAxv0NsNXjnYdAxOqhk7UV7Vyu0G12i8', title: 'Thi công thực tế tại AV Detailing #3' },
            { id: '1BGTBC42ViRdZ_x7rtrHaCT2MAGS8W1_3', title: 'Thi công thực tế tại AV Detailing #4' },
            { id: '1rkxNAaXAOtlq8cc2EfadGJZhEwicVsaQ', title: 'Thi công thực tế tại AV Detailing #5' },
            { id: '1k6BtZB1YwuObW0aXq4DTPIi4OwntG4rv', title: 'Thi công thực tế tại AV Detailing #6' },
            { id: '1n8yc-U7EmXg2r21HtTsMaFVM1-jthRQx', title: 'Thi công thực tế tại AV Detailing #7' },
            { id: '1joDyCJEgLyoIp4Sofge_dGFmTln2Y1V-', title: 'Thi công thực tế tại AV Detailing #8' },
            { id: '1dVHP6XVChVjierGMDZE3IwHHKs0Kh0Jm', title: 'Thi công thực tế tại AV Detailing #9' },
            { id: '152EvEMm724f4NKb5hm0b65odkey_FCYX', title: 'Thi công thực tế tại AV Detailing #10' }
        ];

        /* =========================================================================
           4. DỮ LIỆU DANH MỤC BÀI VIẾT / TIN TỨC TRANG CHỦ
        ========================================================================= */
        const BLOG_POSTS = [
            {
                id: 'post-1',
                category: 'Kinh nghiệm độ xe',
                date: '10/12/2026',
                imgId: '1MNb6aSWUDnvmTpBsEkFSINoWqw-baB8F',
                title: 'Nên Chọn Màn Hình Android Hay Android Box Cho Ô Tô Đời Mới?',
                excerpt: 'So sánh chi tiết ưu nhược điểm giữa việc thay màn hình Android Zestech/Teyes và cắm Android Box TexPad giữ zin màn hình nguyên bản.',
                content: 'Nếu xe bạn đã có màn hình zin sắc nét hỗ trợ Apple CarPlay và bạn muốn giữ nguyên bản 100%, Android Box như TexPad TP650 Plus là lựa chọn nhanh gọn. Ngược lại, nếu màn hình zin nhỏ hoặc thiếu tính năng giải trí, nâng cấp màn hình Android Zestech Z100, OledPro A3 Platinum hay Teyes CC4 Pro sẽ mang lại trải nghiệm mượt mà, hiển thị rộng rãi và dễ dàng tích hợp Camera 360 độ.'
            },
            {
                id: 'post-2',
                category: 'Tư vấn phụ kiện',
                date: '06/12/2026',
                imgId: '1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm',
                title: 'Kinh Nghiệm Độ Đèn Bi Laser An Toàn, Sáng Đẹp Và Chuẩn Đăng Kiểm',
                excerpt: 'Những lưu ý quan trọng khi nâng cấp đèn tăng sáng Bi Laser Mini X-Light F+ Ultra để đi đêm rõ nét mà không gây chói xe ngược chiều.',
                content: 'Khi nâng cấp đèn tăng sáng tại AV Detailing Đà Nẵng, kỹ thuật viên luôn sử dụng pát zin theo từng dòng xe, giữ nguyên hệ thống điện và căn chỉnh đường cắt ánh sáng bằng bảng tiêu chuẩn. Nhờ đó, ánh sáng Cos trải rộng bám đường, Pha Laser chiếu xa sắc nét giúp lái xe đường trường, đèo dốc an toàn hơn rất nhiều.'
            },
            {
                id: 'post-3',
                category: 'Chăm sóc xe',
                date: '02/12/2026',
                imgId: '1yTAntL8hY5wy3nkVgvMleeqsfP_MZVpV',
                title: 'Vì Sao Chủ Xe Tại Đà Nẵng Ưu Tiên Dán Phim Cách Nhiệt 3M Crystalline?',
                excerpt: 'Thời tiết nắng nóng miền Trung khiến khoang xe nhanh xuống cấp. Khám phá khả năng cách nhiệt và chống tia UV vượt trội của phim 3M CR20.',
                content: 'Phim cách nhiệt 3M Crystalline sử dụng công nghệ quang học đa lớp phi kim loại, không gây cản sóng GPS/ETC và giảm nhiệt lượng truyền vào khoang lái rõ rệt. Dán phim đúng kỹ thuật trong phòng kín bụi tại AV Detailing giúp bảo vệ da tay, nội thất da Nappa và tiết kiệm nhiên liệu điều hòa đáng kể.'
            },
            {
                id: 'post-4',
                category: 'Kinh nghiệm độ xe',
                date: '28/11/2026',
                imgId: '1H3diUFgbZoVctUdN1hFFoMQdDNXvrvdT',
                title: 'Giải Pháp Nâng Cấp Âm Thanh Ô Tô Ngon - Bổ - Hợp Lý Với Audison & Rainbow',
                excerpt: 'Chỉ cần bổ sung loa Sub Audison APBX 10DS kết hợp bộ loa cánh Rainbow SL C6.2 sẽ thay đổi hoàn toàn chất lượng giải trí trên xe.',
                content: 'Hệ thống loa nguyên bản trên nhiều mẫu xe phổ thông thường thiếu dải trầm và âm trung chưa tách bạch. Việc nâng cấp loa cánh Rainbow SL C6.2 cùng loa siêu trầm Audison APBX 10DS giúp tái tạo sân khấu âm thanh sống động, trung thực mà vẫn đảm bảo thẩm mỹ gọn gàng nguyên bản cho khoang nội thất.'
            }
        ];

        /* =========================================================================
           5. RENDER SẢN PHẨM CHUẨN FLATSOME (CHỮ NHỎ, ĐẦY ĐỦ TÊN, % GIẢM GIÁ GÓC TRÁI)
        ========================================================================= */
        function createProductCardHTML(p) {
            const discount = calcDiscount(p.originalPrice, p.salePrice);
            return `
                <article class="flatsome-product-card group">
                    <div class="relative w-full aspect-square bg-white overflow-hidden cursor-pointer border-b border-gray-100" onclick="openProductModal('${p.id}')">
                        ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
                        <img
                            src="${gdUrl(p.imgId, 600)}"
                            alt="${p.name}"
                            loading="lazy"
                            onerror="handleImgError(this, '${p.imgId}', '${p.name.slice(0, 18)}')"
                            class="w-full h-full object-contain p-2 group-hover:scale-105 transition-transform duration-300"
                        >
                    </div>
                    <div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between gap-2">
                        <div>
                            <p class="text-[10px] text-gray-400 uppercase tracking-wide mb-0.5">${p.subCategory}</p>
                            <h3
                                onclick="openProductModal('${p.id}')"
                                class="text-[12px] sm:text-[13px] font-medium text-gray-800 hover:text-brand-gold leading-snug break-words cursor-pointer transition-colors"
                            >
                                ${p.name}
                            </h3>
                        </div>
                        <div class="space-y-2 pt-1">
                            <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                                <span class="text-[11px] text-gray-400 line-through">${formatVND(p.originalPrice)}</span>
                                <span class="text-[13px] sm:text-[14px] font-bold text-brand-red">${formatVND(p.salePrice)}</span>
                            </div>
                            <button
                                type="button"
                                onclick="addToCart('${p.id}')"
                                class="w-full py-1.5 px-2 rounded-md bg-brand-light hover:bg-brand-dark text-brand-dark hover:text-white border border-gray-200 hover:border-brand-dark text-[11px] sm:text-xs font-semibold transition-colors flex items-center justify-center gap-1.5"
                            >
                                <i class="fa-solid fa-cart-plus text-[11px]"></i>
                                <span>Thêm vào giỏ</span>
                            </button>
                        </div>
                    </div>
                </article>
            `;
        }

        function renderCategoryProducts(categoryKey, subFilter = 'all') {
            const container = document.getElementById(`grid-${categoryKey}`);
            if (!container) return;
            const list = PRODUCTS.filter(p =>
                p.category === categoryKey && (subFilter === 'all' || p.subCategory === subFilter)
            );
            container.innerHTML = list.map(createProductCardHTML).join('');
        }

        function filterSubCategory(categoryKey, subFilter) {
            renderCategoryProducts(categoryKey, subFilter);
            // Cập nhật trạng thái nút lọc
            const bar = document.querySelector(`[data-filter-bar="${categoryKey}"]`);
            if (bar) {
                const buttons = bar.querySelectorAll('.sub-filter-btn');
                buttons.forEach(btn => {
                    const isMatch = (subFilter === 'all' && btn.textContent.trim() === 'Tất cả') ||
                        btn.getAttribute('onclick')?.includes(`'${subFilter}'`);
                    if (isMatch) {
                        btn.className = 'sub-filter-btn active text-[11px] font-semibold px-2.5 py-1 rounded bg-brand-dark text-white';
                    } else {
                        btn.className = 'sub-filter-btn text-[11px] font-medium px-2.5 py-1 rounded bg-gray-100 text-gray-700 hover:bg-gray-200';
                    }
                });
            }
        }

        function filterCategory(categoryKey) {
            filterSubCategory(categoryKey, 'all');
        }

        /* =========================================================================
           6. RENDER 10 ẢNH THỰC TẾ & DANH MỤC BÀI VIẾT TIN TỨC
        ========================================================================= */
        function renderRealGallery() {
            const grid = document.getElementById('real-gallery-grid');
            if (!grid) return;
            grid.innerHTML = REAL_PHOTOS.map(photo => `
                <div
                    onclick="openLightbox('${photo.id}', '${photo.title}')"
                    class="relative aspect-[4/3] rounded-lg overflow-hidden border border-gray-200 bg-gray-100 cursor-pointer group"
                >
                    <img
                        src="${gdUrl(photo.id, 600)}"
                        alt="${photo.title}"
                        loading="lazy"
                        onerror="handleImgError(this, '${photo.id}', 'AV+Detailing')"
                        class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                    >
                    <div class="absolute inset-0 bg-black/0 group-hover:bg-black/30 transition-colors flex items-center justify-center">
                        <span class="opacity-0 group-hover:opacity-100 w-9 h-9 rounded-full bg-white/90 text-brand-dark flex items-center justify-center transition-opacity">
                            <i class="fa-solid fa-magnifying-glass-plus text-sm"></i>
                        </span>
                    </div>
                </div>
            `).join('');
        }

        function renderPosts(category = 'all') {
            const grid = document.getElementById('posts-grid');
            if (!grid) return;
            const list = category === 'all' ? BLOG_POSTS : BLOG_POSTS.filter(p => p.category === category);
            grid.innerHTML = list.map(post => `
                <article onclick="openPostModal('${post.id}')" class="bg-white rounded-lg border border-gray-200 overflow-hidden hover:shadow-md transition-shadow cursor-pointer flex flex-col">
                    <div class="aspect-[16/10] bg-gray-100 overflow-hidden">
                        <img
                            src="${gdUrl(post.imgId, 600)}"
                            alt="${post.title}"
                            loading="lazy"
                            onerror="handleImgError(this, '${post.imgId}', 'Tin+Tuc+AV')"
                            class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                        >
                    </div>
                    <div class="p-3.5 flex flex-col flex-1 justify-between gap-2">
                        <div>
                            <div class="flex items-center justify-between text-[11px] text-gray-400 mb-1">
                                <span class="font-semibold text-brand-gold">${post.category}</span>
                                <span>${post.date}</span>
                            </div>
                            <h3 class="text-[13px] font-bold text-brand-dark leading-snug hover:text-brand-gold transition-colors">
                                ${post.title}
                            </h3>
                            <p class="text-xs text-gray-600 mt-1.5 leading-relaxed line-clamp-3">
                                ${post.excerpt}
                            </p>
                        </div>
                        <span class="text-xs font-semibold text-brand-dark hover:text-brand-gold inline-flex items-center gap-1 pt-1">
                            Đọc tiếp <i class="fa-solid fa-arrow-right text-[10px]"></i>
                        </span>
                    </div>
                </article>
            `).join('');
        }

        function filterPosts(category, btnEl) {
            renderPosts(category);
            document.querySelectorAll('.post-filter-btn').forEach(btn => {
                btn.className = 'post-filter-btn text-[11px] font-medium px-2.5 py-1 rounded bg-gray-100 text-gray-700 hover:bg-gray-200';
            });
            if (btnEl) {
                btnEl.className = 'post-filter-btn text-[11px] font-semibold px-2.5 py-1 rounded bg-brand-dark text-white';
            }
        }

        /* =========================================================================
           7. HERO SLIDER TỰ TRƯỢT 3 GIÂY + HỖ TRỢ VUỐT TRÊN ĐIỆN THOẠI
        ========================================================================= */
        let currentSlide = 0;
        let sliderTimer = null;

        function goToSlide(index) {
            const slides = document.querySelectorAll('#hero-slider .hero-slide');
            const dots = document.querySelectorAll('#hero-slider .slider-dot');
            if (!slides.length) return;
            currentSlide = (index + slides.length) % slides.length;

            slides.forEach((s, i) => s.classList.toggle('active', i === currentSlide));
            dots.forEach((d, i) => {
                if (i === currentSlide) {
                    d.className = 'slider-dot w-6 h-1.5 rounded-full bg-brand-gold transition-all';
                } else {
                    d.className = 'slider-dot w-2.5 h-1.5 rounded-full bg-white/60 transition-all';
                }
            });
        }

        function startSliderAutoPlay() {
            clearInterval(sliderTimer);
            sliderTimer = setInterval(() => {
                goToSlide(currentSlide + 1);
            }, 3000); // Tự trượt sau mỗi 3 giây
        }

        function initSlider() {
            const prevBtn = document.getElementById('slider-prev');
            const nextBtn = document.getElementById('slider-next');
            const sliderEl = document.getElementById('hero-slider');

            prevBtn.addEventListener('click', () => {
                goToSlide(currentSlide - 1);
                startSliderAutoPlay();
            });
            nextBtn.addEventListener('click', () => {
                goToSlide(currentSlide + 1);
                startSliderAutoPlay();
            });

            // Hỗ trợ vuốt cảm ứng trên điện thoại
            let touchStartX = 0;
            sliderEl.addEventListener('touchstart', e => {
                touchStartX = e.changedTouches[0].screenX;
            }, { passive: true });
            sliderEl.addEventListener('touchend', e => {
                const diff = touchStartX - e.changedTouches[0].screenX;
                if (Math.abs(diff) > 40) {
                    goToSlide(diff > 0 ? currentSlide + 1 : currentSlide - 1);
                    startSliderAutoPlay();
                }
            }, { passive: true });

            startSliderAutoPlay();
        }

        /* =========================================================================
           8. GIỎ HÀNG, TÌM KIẾM & MODAL CHI TIẾT
        ========================================================================= */
        let cart = [];

        function showToast(msg) {
            const box = document.getElementById('toast-box');
            box.textContent = msg;
            box.classList.remove('hidden');
            clearTimeout(box._t);
            box._t = setTimeout(() => box.classList.add('hidden'), 2400);
        }

        function addToCart(productId, qty = 1) {
            const product = PRODUCTS.find(p => p.id === productId);
            if (!product) return;
            const existing = cart.find(item => item.id === productId);
            if (existing) {
                existing.qty += qty;
            } else {
                cart.push({ ...product, qty });
            }
            updateCartUI();
            showToast(`Đã thêm "${product.name}" vào giỏ hàng`);
        }

        function updateCartQty(productId, delta) {
            const item = cart.find(i => i.id === productId);
            if (!item) return;
            item.qty += delta;
            if (item.qty <= 0) {
                cart = cart.filter(i => i.id !== productId);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const badge = document.getElementById('cart-count-badge');
            const listEl = document.getElementById('cart-items-list');
            const subtotalEl = document.getElementById('cart-subtotal');

            const totalQty = cart.reduce((sum, i) => sum + i.qty, 0);
            const subtotal = cart.reduce((sum, i) => sum + i.salePrice * i.qty, 0);

            badge.textContent = totalQty;
            subtotalEl.textContent = formatVND(subtotal);

            if (cart.length === 0) {
                listEl.innerHTML = `
                    <div class="text-center py-12 text-gray-400 space-y-2">
                        <i class="fa-solid fa-bag-shopping text-3xl opacity-40"></i>
                        <p class="text-xs sm:text-sm">Giỏ hàng của bạn đang trống.</p>
                    </div>
                `;
                return;
            }

            listEl.innerHTML = cart.map(item => `
                <div class="flex items-center gap-3 p-2.5 rounded-lg border border-gray-200 bg-white">
                    <img
                        src="${gdUrl(item.imgId, 200)}"
                        alt="${item.name}"
                        onerror="handleImgError(this, '${item.imgId}', 'SP')"
                        class="w-14 h-14 object-contain rounded border border-gray-100 shrink-0"
                    >
                    <div class="flex-1 min-w-0">
                        <p class="text-xs font-semibold text-gray-800 leading-snug break-words">${item.name}</p>
                        <p class="text-xs font-bold text-brand-red mt-0.5">${formatVND(item.salePrice)}</p>
                        <div class="flex items-center gap-2 mt-1.5">
                            <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-gray-300 text-xs hover:bg-gray-100">-</button>
                            <span class="text-xs font-semibold w-5 text-center">${item.qty}</span>
                            <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-gray-300 text-xs hover:bg-gray-100">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function openCart() {
            document.getElementById('cart-overlay').classList.remove('hidden');
            document.getElementById('cart-drawer').classList.remove('translate-x-full');
        }

        function closeCart() {
            document.getElementById('cart-overlay').classList.add('hidden');
            document.getElementById('cart-drawer').classList.add('translate-x-full');
        }

        // Modal chi tiết sản phẩm
        function openProductModal(productId) {
            const p = PRODUCTS.find(x => x.id === productId);
            if (!p) return;
            const discount = calcDiscount(p.originalPrice, p.salePrice);
            const body = document.getElementById('product-modal-body');
            body.innerHTML = `
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-center">
                    <div class="relative bg-gray-50 rounded-xl border border-gray-200 p-4 aspect-square flex items-center justify-center">
                        ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
                        <img
                            src="${gdUrl(p.imgId, 700)}"
                            alt="${p.name}"
                            onerror="handleImgError(this, '${p.imgId}', 'AV+Detailing')"
                            class="w-full h-full object-contain"
                        >
                    </div>
                    <div class="space-y-3">
                        <p class="text-[11px] font-semibold uppercase text-brand-gold">${p.subCategory}</p>
                        <h3 class="text-base sm:text-lg font-bold text-brand-dark leading-snug">${p.name}</h3>
                        <div class="flex items-baseline gap-2.5">
                            <span class="text-sm text-gray-400 line-through">${formatVND(p.originalPrice)}</span>
                            <span class="text-xl font-extrabold text-brand-red">${formatVND(p.salePrice)}</span>
                        </div>
                        <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">${p.desc}</p>
                        <div class="p-3 rounded-lg bg-brand-light border border-gray-200 text-xs text-gray-700 space-y-1">
                            <p><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Lắp đặt trực tiếp tại 69 Tuy Lý Vương, Đà Nẵng</p>
                            <p><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Cam kết hàng chính hãng, bảo hành đầy đủ</p>
                        </div>
                        <div class="flex flex-col sm:flex-row gap-2 pt-1">
                            <button type="button" onclick="addToCart('${p.id}'); closeProductModal(); openCart();" class="flex-1 py-2.5 px-4 rounded-lg bg-brand-gold hover:bg-brand-goldHover text-brand-dark font-bold text-xs sm:text-sm transition-colors">
                                <i class="fa-solid fa-cart-plus mr-1.5"></i>Thêm vào giỏ
                            </button>
                            <a href="https://zalo.me/0905451509" target="_blank" rel="noopener noreferrer" class="flex-1 py-2.5 px-4 rounded-lg bg-[#0068ff] hover:bg-[#0052cc] text-white font-bold text-xs sm:text-sm text-center transition-colors">
                                Tư vấn Zalo
                            </a>
                        </div>
                    </div>
                </div>
            `;
            const modal = document.getElementById('product-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeProductModal() {
            const modal = document.getElementById('product-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        // Modal bài viết tin tức
        function openPostModal(postId) {
            const post = BLOG_POSTS.find(x => x.id === postId);
            if (!post) return;
            document.getElementById('post-modal-body').innerHTML = `
                <div class="space-y-4">
                    <div class="flex items-center gap-2 text-xs text-gray-500">
                        <span class="font-bold text-brand-gold">${post.category}</span>
                        <span>•</span>
                        <span>${post.date}</span>
                    </div>
                    <h3 class="text-lg sm:text-xl font-extrabold text-brand-dark leading-snug">${post.title}</h3>
                    <img
                        src="${gdUrl(post.imgId, 900)}"
                        alt="${post.title}"
                        onerror="handleImgError(this, '${post.imgId}', 'AV+Detailing')"
                        class="w-full max-h-72 object-cover rounded-lg border border-gray-200"
                    >
                    <p class="text-sm text-gray-700 leading-relaxed">${post.excerpt}</p>
                    <p class="text-sm text-gray-700 leading-relaxed">${post.content}</p>
                    <div class="pt-3 border-t border-gray-200 flex flex-wrap items-center justify-between gap-2">
                        <span class="text-xs text-gray-600">Cần tư vấn chi tiết cho xe của bạn?</span>
                        <a href="#bao-gia" onclick="closePostModal()" class="px-4 py-2 rounded-lg bg-brand-gold text-brand-dark font-bold text-xs">Nhận báo giá ngay</a>
                    </div>
                </div>
            `;
            const modal = document.getElementById('post-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closePostModal() {
            const modal = document.getElementById('post-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        // Lightbox xem ảnh lớn
        function openLightbox(fileId, caption) {
            const modal = document.getElementById('lightbox-modal');
            const img = document.getElementById('lightbox-img');
            const cap = document.getElementById('lightbox-caption');
            img.dataset.errStep = 0;
            img.src = gdUrl(fileId, 1200);
            img.onerror = () => handleImgError(img, fileId, 'AV+Detailing');
            cap.textContent = caption || 'AV Detailing Đà Nẵng';
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeLightbox() {
            const modal = document.getElementById('lightbox-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        // Điền sẵn dịch vụ vào Form báo giá
        function prefillService(serviceName) {
            const note = document.getElementById('q-note');
            if (note) {
                note.value = `Tôi cần tư vấn và báo giá hạng mục: ${serviceName}`;
            }
        }

        // Menu điện thoại
        function openMobileMenu() {
            document.getElementById('mobile-drawer-overlay').classList.remove('hidden');
            document.getElementById('mobile-drawer').classList.remove('-translate-x-full');
        }
        function closeMobileMenu() {
            document.getElementById('mobile-drawer-overlay').classList.add('hidden');
            document.getElementById('mobile-drawer').classList.add('-translate-x-full');
        }
        function toggleMobileSub(btn) {
            const sub = btn.nextElementSibling;
            const icon = btn.querySelector('i');
            sub.classList.toggle('hidden');
            icon.classList.toggle('rotate-180');
        }

        // Tìm kiếm sản phẩm trực tiếp trên Header
        function initSearch() {
            const input = document.getElementById('header-search-input');
            const dropdown = document.getElementById('search-results-dropdown');
            const form = document.getElementById('header-search-form');

            function runSearch() {
                const q = input.value.trim().toLowerCase();
                if (!q) {
                    dropdown.classList.add('hidden');
                    return;
                }
                const matches = PRODUCTS.filter(p =>
                    p.name.toLowerCase().includes(q) || p.subCategory.toLowerCase().includes(q)
                );
                if (matches.length === 0) {
                    dropdown.innerHTML = `<div class="p-3 text-xs text-gray-500 text-center">Không tìm thấy sản phẩm phù hợp với "${input.value}".</div>`;
                } else {
                    dropdown.innerHTML = matches.map(p => `
                        <button
                            type="button"
                            onclick="openProductModal('${p.id}'); document.getElementById('search-results-dropdown').classList.add('hidden');"
                            class="w-full flex items-center gap-3 p-2.5 hover:bg-gray-50 border-b border-gray-100 text-left"
                        >
                            <img src="${gdUrl(p.imgId, 160)}" alt="${p.name}" onerror="handleImgError(this, '${p.imgId}', 'SP')" class="w-10 h-10 object-contain rounded border border-gray-100 shrink-0">
                            <div class="min-w-0 flex-1">
                                <p class="text-xs font-semibold text-gray-800 leading-snug break-words">${p.name}</p>
                                <p class="text-xs font-bold text-brand-red">${formatVND(p.salePrice)}</p>
                            </div>
                        </button>
                    `).join('');
                }
                dropdown.classList.remove('hidden');
            }

            input.addEventListener('input', runSearch);
            form.addEventListener('submit', e => {
                e.preventDefault();
                runSearch();
            });
            document.addEventListener('click', e => {
                if (!form.contains(e.target) && !dropdown.contains(e.target)) {
                    dropdown.classList.add('hidden');
                }
            });
        }

        /* =========================================================================
           9. KHỞI TẠO TOÀN BỘ TRANG KHI TẢI XONG
        ========================================================================= */
        window.addEventListener('DOMContentLoaded', () => {
            try {
                // Render sản phẩm cho 4 danh mục
                renderCategoryProducts('man-hinh-am-thanh');
                renderCategoryProducts('camera-an-toan');
                renderCategoryProducts('noi-that-tien-nghi');
                renderCategoryProducts('do-den-ngoai-that');

                // Render 10 ảnh thực tế & bài viết tin tức
                renderRealGallery();
                renderPosts('all');

                // Khởi chạy Slider 3 giây, Giỏ hàng & Tìm kiếm
                initSlider();
                updateCartUI();
                initSearch();

                // Sự kiện mở/đóng menu mobile & giỏ hàng
                document.getElementById('mobile-menu-open').addEventListener('click', openMobileMenu);
                document.getElementById('mobile-menu-close').addEventListener('click', closeMobileMenu);
                document.getElementById('mobile-drawer-overlay').addEventListener('click', closeMobileMenu);

                document.getElementById('cart-open-btn').addEventListener('click', openCart);
                document.getElementById('cart-close-btn').addEventListener('click', closeCart);
                document.getElementById('cart-overlay').addEventListener('click', closeCart);

                // Xử lý đặt hàng nhanh trong giỏ hàng
                document.getElementById('cart-order-btn').addEventListener('click', () => {
                    const feedback = document.getElementById('cart-feedback');
                    const phoneInput = document.getElementById('cart-customer-phone');
                    if (cart.length === 0) {
                        feedback.textContent = 'Vui lòng chọn ít nhất 1 sản phẩm vào giỏ hàng trước khi đặt.';
                        feedback.className = 'p-2.5 rounded-lg bg-amber-50 border border-amber-200 text-amber-800 text-xs font-medium';
                        feedback.classList.remove('hidden');
                        return;
                    }
                    if (!phoneInput.value.trim()) {
                        feedback.textContent = 'Vui lòng nhập số điện thoại để AV Detailing xác nhận lịch lắp đặt.';
                        feedback.className = 'p-2.5 rounded-lg bg-amber-50 border border-amber-200 text-amber-800 text-xs font-medium';
                        feedback.classList.remove('hidden');
                        phoneInput.focus();
                        return;
                    }
                    feedback.textContent = `Cảm ơn quý khách! AV Detailing đã nhận đơn hàng (${cart.length} sản phẩm) và sẽ gọi ngay tới số ${phoneInput.value.trim()}.`;
                    feedback.className = 'p-2.5 rounded-lg bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs font-medium';
                    feedback.classList.remove('hidden');
                    cart = [];
                    phoneInput.value = '';
                    updateCartUI();
                });

                // Xử lý Form yêu cầu & báo giá trang chủ
                document.getElementById('quote-form').addEventListener('submit', e => {
                    e.preventDefault();
                    const name = document.getElementById('q-name').value.trim();
                    const phone = document.getElementById('q-phone').value.trim();
                    const service = document.getElementById('q-service').value;
                    const feedback = document.getElementById('quote-feedback');

                    feedback.innerHTML = `<i class="fa-solid fa-circle-check mr-1.5"></i>Cảm ơn <strong>${name}</strong>! AV Detailing đã nhận yêu cầu báo giá hạng mục <strong>${service}</strong> và sẽ liên hệ SĐT <strong>${phone}</strong> trong ít phút.`;
                    feedback.classList.remove('hidden');
                    e.target.reset();
                });

                // Đóng modal khi nhấn ra ngoài
                document.getElementById('product-modal').addEventListener('click', e => {
                    if (e.target.id === 'product-modal') closeProductModal();
                });
                document.getElementById('post-modal').addEventListener('click', e => {
                    if (e.target.id === 'post-modal') closePostModal();
                });
            } catch (err) {
                console.error('Lỗi khởi tạo giao diện AV Detailing:', err);
            }
        });
    </script>
</body>
</html>
