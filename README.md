<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vận Tải Minh Châu Đà Nẵng | Thuê Xe Tải Chở Đồ & Chuyển Trọ Trọn Gói</title>
    <meta name="description" content="Vận tải Minh Châu Đà Nẵng - Dịch vụ thuê xe tải chở đồ, chuyển trọ trọn gói A-Z, chuyển phòng trọ sinh viên giá rẻ, chuyển nhà chung cư, văn phòng nhỏ và bốc xếp tháo lắp nội thất. Hotline: 0932.598.681.">

    <!-- Meta Open Graph & Thumbnail khi chia sẻ link website (sử dụng ảnh logo) -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://vantaiminhchau.com/">
    <meta property="og:title" content="Vận Tải Minh Châu Đà Nẵng - Thuê Xe Tải & Chuyển Trọ Trọn Gói">
    <meta property="og:description" content="Dịch vụ vận chuyển uy tín tại Đà Nẵng: Thuê xe tải 500kg - 2 tấn, chuyển trọ sinh viên giá rẻ, chuyển nhà trọn gói. Gọi ngay: 0932.598.681.">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1BE9JZFWeW5dvX8mbo-jYN2RLMMeqPMbt=w1200">
    <meta property="og:image:width" content="1200">
    <meta property="og:image:height" content="630">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Vận Tải Minh Châu Đà Nẵng | vantaiminhchau.com">
    <meta name="twitter:description" content="Thuê xe tải chở đồ, chuyển trọ trọn gói A-Z giá rẻ tại Đà Nẵng. Hotline: 0932.598.681.">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1BE9JZFWeW5dvX8mbo-jYN2RLMMeqPMbt=w1200">
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1BE9JZFWeW5dvX8mbo-jYN2RLMMeqPMbt=w256">

    <!-- Google Font: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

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
                            primary: '#0B3B78',   /* Xanh dương đậm chủ đạo thương hiệu vận tải */
                            dark: '#07254D',      /* Xanh navy đậm nền banner / footer */
                            light: '#EBF3FC',     /* Xanh nhạt nền phụ */
                            accent: '#F26522',    /* Cam nổi bật theo điểm nhấn logo */
                            accentDark: '#D95314',
                            sale: '#D61F26',      /* Đỏ giá khuyến mãi chuẩn Flatsome */
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Chống tràn viền ngang và lệch trang trên mọi thiết bị */
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            scroll-behavior: smooth;
            font-family: 'Inter', sans-serif;
            color: #1E293B;
            background-color: #FFFFFF;
        }

        /* Khung giao diện chuẩn Flatsome: trên máy tính rộng 98% màn hình */
        .mc-container {
            width: 96%;
            max-width: 96%;
            margin-left: auto;
            margin-right: auto;
        }
        @media (min-width: 1024px) {
            .mc-container {
                width: 98%;
                max-width: 98%;
            }
        }

        /* Tỷ lệ 2 ảnh Banner chuẩn kích thước yêu cầu:
           - Điện thoại: 300 x 250 px
           - Máy tính: 1920 x 1000 px */
        .mc-banner-stage {
            position: relative;
            width: 100%;
            aspect-ratio: 300 / 250;
            overflow: hidden;
            background-color: #07254D;
        }
        @media (min-width: 768px) {
            .mc-banner-stage {
                aspect-ratio: 1920 / 1000;
                max-height: 1000px;
            }
        }

        /* Track trượt mượt sang phải */
        .mc-slider-track {
            display: flex;
            width: 200%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
        }
        .mc-slide {
            position: relative;
            width: 50%;
            height: 100%;
            flex-shrink: 0;
            overflow: hidden;
        }

        /* Menu Dropdown trên máy tính */
        .nav-dropdown-parent:hover .nav-dropdown-menu,
        .nav-dropdown-parent:focus-within .nav-dropdown-menu,
        .nav-dropdown-parent.open .nav-dropdown-menu {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }
        .nav-dropdown-menu {
            opacity: 0;
            visibility: hidden;
            transform: translateY(6px);
            transition: all 0.2s ease;
        }

        /* Hiệu ứng thẻ sản phẩm/dịch vụ chuẩn Flatsome */
        .flatsome-card {
            transition: box-shadow 0.25s ease, transform 0.25s ease;
        }
        .flatsome-card:hover {
            box-shadow: 0 10px 24px -6px rgba(11, 59, 120, 0.14);
            transform: translateY(-2px);
        }
        .flatsome-card:hover .flatsome-img {
            transform: scale(1.04);
        }
        .flatsome-img {
            transition: transform 0.4s ease;
        }

        /* Nút liên hệ nổi bật có hiệu ứng rung nhẹ cho Hotline */
        @keyframes mcPulseRing {
            0% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(242, 101, 34, 0.65); }
            70% { transform: scale(1); box-shadow: 0 0 0 12px rgba(242, 101, 34, 0); }
            100% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(242, 101, 34, 0); }
        }
        .hotline-pulse {
            animation: mcPulseRing 2s infinite;
        }

        /* Thanh cuộn gọn cho bảng giá trên màn hình nhỏ */
        .table-scroll::-webkit-scrollbar {
            height: 6px;
        }
        .table-scroll::-webkit-scrollbar-thumb {
            background: #CBD5E1;
            border-radius: 9999px;
        }
    </style>
</head>
<body class="bg-white text-slate-800 antialiased">

    <!-- ==================== HEADER CHUẨN FLATSOME (2 HÀNG) ==================== -->
    <!-- Hàng trên: Logo gọn nhỏ + Tìm kiếm + Giỏ hàng (KHÔNG có nút gọi ngay tránh tràn viền) -->
    <!-- Hàng dưới: Danh mục 1 hàng gọn đẹp, có dropdown -->
    <header class="sticky top-0 z-40 bg-white shadow-sm border-b border-slate-200 w-full">

        <!-- HÀNG TRÊN HEADER -->
        <div class="mc-container py-2 md:py-2.5 flex items-center justify-between gap-2 sm:gap-4">

            <!-- Nút mở Menu Mobile (chỉ hiện trên màn hình nhỏ) -->
            <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục"
                class="lg:hidden flex items-center justify-center w-10 h-10 rounded-lg border border-slate-200 text-brand-primary hover:bg-brand-light flex-shrink-0 transition">
                <i class="fa-solid fa-bars text-lg"></i>
            </button>

            <!-- Logo Vận Tải Minh Châu (chỉnh gọn nhỏ lại) -->
            <a href="#trang-chu" class="flex items-center gap-2 flex-shrink-0 group">
                <img
                    src="https://lh3.googleusercontent.com/d/1BE9JZFWeW5dvX8mbo-jYN2RLMMeqPMbt=w400"
                    alt="Logo Vận Tải Minh Châu"
                    onerror="handleDriveImgError(this, '1BE9JZFWeW5dvX8mbo-jYN2RLMMeqPMbt', 'MINH CHAU')"
                    class="h-9 sm:h-10 md:h-11 w-auto max-w-[130px] sm:max-w-[160px] object-contain rounded"
                >
                <div class="hidden sm:flex flex-col leading-tight">
                    <span class="text-sm md:text-[15px] font-extrabold text-brand-primary tracking-tight uppercase">Vận Tải Minh Châu</span>
                    <span class="text-[11px] text-slate-500 font-medium">vantaiminhchau.com • Đà Nẵng</span>
                </div>
            </a>

            <!-- Ô Tìm Kiếm (Desktop & Tablet) -->
            <form id="desktopSearchForm" class="hidden md:flex flex-1 max-w-xl mx-2 items-center relative">
                <input
                    id="desktopSearchInput"
                    type="text"
                    placeholder="Tìm dịch vụ: thuê xe tải 1 tấn, chuyển trọ sinh viên..."
                    class="w-full h-9 pl-4 pr-11 text-xs lg:text-sm bg-slate-50 border border-slate-300 rounded-full focus:outline-none focus:border-brand-primary focus:bg-white transition"
                >
                <button type="submit" aria-label="Tìm kiếm"
                    class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 rounded-full bg-brand-primary text-white hover:bg-brand-accent flex items-center justify-center transition">
                    <i class="fa-solid fa-magnifying-glass text-xs"></i>
                </button>
            </form>

            <!-- Khu vực phải: Nút Tìm kiếm (Mobile) + Giỏ hàng đặt dịch vụ -->
            <div class="flex items-center gap-1.5 sm:gap-2 flex-shrink-0">
                <!-- Nút bật ô tìm kiếm trên điện thoại -->
                <button id="mobileSearchToggle" type="button" aria-label="Tìm kiếm dịch vụ"
                    class="md:hidden flex items-center justify-center w-9 h-9 rounded-full bg-slate-100 text-brand-primary hover:bg-brand-light transition">
                    <i class="fa-solid fa-magnifying-glass text-sm"></i>
                </button>

                <!-- Nút Giỏ hàng / Dịch vụ đã chọn (Chuẩn Flatsome) -->
                <button id="openCartBtn" type="button" aria-label="Giỏ dịch vụ"
                    class="flex items-center gap-1.5 px-2.5 sm:px-3.5 h-9 rounded-full border border-brand-primary/25 bg-brand-light/60 hover:bg-brand-primary hover:text-white text-brand-primary transition group">
                    <div class="relative flex items-center">
                        <i class="fa-solid fa-cart-shopping text-sm"></i>
                        <span id="cartCountBadge"
                            class="absolute -top-2 -right-2.5 min-w-[17px] h-[17px] px-1 rounded-full bg-brand-accent text-white text-[10px] font-bold flex items-center justify-center leading-none">0</span>
                    </div>
                    <span class="hidden sm:inline text-xs font-semibold ml-1 whitespace-nowrap">Giỏ đặt xe</span>
                </button>
            </div>
        </div>

        <!-- Thanh tìm kiếm thả xuống trên điện thoại -->
        <div id="mobileSearchBox" class="hidden md:hidden border-t border-slate-100 bg-slate-50 px-3 py-2">
            <form id="mobileSearchForm" class="flex items-center gap-2">
                <input
                    id="mobileSearchInput"
                    type="text"
                    placeholder="Tìm dịch vụ chuyển trọ, thuê xe tải..."
                    class="flex-1 h-9 px-3 text-xs bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary"
                >
                <button type="submit" class="h-9 px-3.5 bg-brand-primary text-white text-xs font-semibold rounded-lg whitespace-nowrap">
                    Tìm
                </button>
            </form>
        </div>

        <!-- HÀNG DƯỚI HEADER: THANH DANH MỤC (MÁY TÍNH 1 HÀNG GỌN ĐẸP, KHÔNG XUỐNG DÒNG CHỮ) -->
        <nav class="hidden lg:block bg-brand-primary text-white border-t border-white/10">
            <div class="mc-container">
                <ul class="flex items-center justify-center flex-wrap gap-x-1 xl:gap-x-3 py-0 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight">

                    <!-- 1. TRANG CHỦ -->
                    <li class="whitespace-nowrap">
                        <a href="#trang-chu" class="inline-flex items-center px-3 py-2.5 hover:bg-brand-dark hover:text-amber-300 transition whitespace-nowrap">
                            TRANG CHỦ
                        </a>
                    </li>

                    <!-- 2. DỊCH VỤ (Dropdown) -->
                    <li class="relative nav-dropdown-parent whitespace-nowrap">
                        <button type="button" onclick="toggleDesktopDropdown(this)"
                            class="inline-flex items-center gap-1.5 px-3 py-2.5 hover:bg-brand-dark hover:text-amber-300 transition uppercase whitespace-nowrap">
                            <span>DỊCH VỤ</span>
                            <i class="fa-solid fa-chevron-down text-[10px]"></i>
                        </button>
                        <ul class="nav-dropdown-menu absolute left-0 top-full w-72 bg-white text-slate-800 shadow-xl rounded-b-lg border border-slate-200 py-1.5 z-50 normal-case font-medium text-[13px]">
                            <li><a href="#dich-vu" onclick="filterServices('thue-xe')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Thuê xe tải chở đồ</a></li>
                            <li><a href="#dich-vu" onclick="filterServices('chuyen-tro')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Chuyển trọ trọn gói (A-Z)</a></li>
                            <li><a href="#dich-vu" onclick="filterServices('sinh-vien')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Chuyển phòng trọ sinh viên (Giá rẻ)</a></li>
                            <li><a href="#dich-vu" onclick="filterServices('chuyen-nha')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Chuyển nhà / Căn hộ chung cư</a></li>
                            <li><a href="#dich-vu" onclick="filterServices('van-phong')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Chuyển văn phòng nhỏ</a></li>
                            <li><a href="#dich-vu" onclick="filterServices('boc-xep')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Dịch vụ bốc xếp / Tháo lắp nội thất</a></li>
                        </ul>
                    </li>

                    <!-- 3. BẢNG GIÁ (Dropdown) -->
                    <li class="relative nav-dropdown-parent whitespace-nowrap">
                        <button type="button" onclick="toggleDesktopDropdown(this)"
                            class="inline-flex items-center gap-1.5 px-3 py-2.5 hover:bg-brand-dark hover:text-amber-300 transition uppercase whitespace-nowrap">
                            <span>BẢNG GIÁ</span>
                            <i class="fa-solid fa-chevron-down text-[10px]"></i>
                        </button>
                        <ul class="nav-dropdown-menu absolute left-0 top-full w-80 bg-white text-slate-800 shadow-xl rounded-b-lg border border-slate-200 py-1.5 z-50 normal-case font-medium text-[13px]">
                            <li><a href="#bang-gia" onclick="switchPriceTab('tab-tai-trong')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Bảng giá thuê xe theo tải trọng (500kg - 2 tấn)</a></li>
                            <li><a href="#bang-gia" onclick="switchPriceTab('tab-chuyen-tro')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Bảng giá gói chuyển trọ trọn gói</a></li>
                            <li><a href="#bang-gia" onclick="switchPriceTab('tab-phu-phi')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Phụ phí (phí chờ, đi tỉnh, bưng bê lên lầu)</a></li>
                        </ul>
                    </li>

                    <!-- 4. QUY TRÌNH -->
                    <li class="whitespace-nowrap">
                        <a href="#quy-trinh" class="inline-flex items-center px-3 py-2.5 hover:bg-brand-dark hover:text-amber-300 transition whitespace-nowrap">
                            QUY TRÌNH
                        </a>
                    </li>

                    <!-- 5. TIN TỨC -->
                    <li class="whitespace-nowrap">
                        <a href="#tin-tuc" class="inline-flex items-center px-3 py-2.5 hover:bg-brand-dark hover:text-amber-300 transition whitespace-nowrap">
                            TIN TỨC
                        </a>
                    </li>

                    <!-- 6. LIÊN HỆ -->
                    <li class="whitespace-nowrap">
                        <a href="#lien-he" class="inline-flex items-center px-3 py-2.5 hover:bg-brand-dark hover:text-amber-300 transition whitespace-nowrap">
                            LIÊN HỆ
                        </a>
                    </li>

                    <!-- Liên kết nhanh báo giá trên cùng 1 hàng -->
                    <li class="whitespace-nowrap">
                        <a href="#bao-gia-nhanh" class="inline-flex items-center px-3 py-2.5 text-amber-300 hover:bg-brand-dark transition whitespace-nowrap">
                            YÊU CẦU BÁO GIÁ
                        </a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- THANH DANH MỤC GỌN DƯỚI HEADER CHO ĐIỆN THOẠI (Có nút Dropdown nhanh) -->
        <div class="lg:hidden bg-brand-primary text-white border-t border-white/10">
            <div class="mc-container flex items-center justify-between py-1.5 text-[11px] font-semibold uppercase">
                <a href="#trang-chu" class="px-2 py-1 whitespace-nowrap">Trang chủ</a>
                <button type="button" onclick="openMobileMenuWith('mob-dich-vu')" class="inline-flex items-center gap-1 px-2 py-1 whitespace-nowrap">
                    <span>Dịch vụ</span><i class="fa-solid fa-caret-down text-[10px]"></i>
                </button>
                <button type="button" onclick="openMobileMenuWith('mob-bang-gia')" class="inline-flex items-center gap-1 px-2 py-1 whitespace-nowrap">
                    <span>Bảng giá</span><i class="fa-solid fa-caret-down text-[10px]"></i>
                </button>
                <a href="#quy-trinh" class="px-2 py-1 whitespace-nowrap">Quy trình</a>
                <a href="#tin-tuc" class="px-2 py-1 whitespace-nowrap">Tin tức</a>
            </div>
        </div>
    </header>

    <!-- ==================== MENU TRƯỢT TRÊN ĐIỆN THOẠI (CÓ DROPDOWN) ==================== -->
    <div id="mobileDrawerBackdrop" class="fixed inset-0 bg-black/50 z-50 hidden opacity-0 transition-opacity duration-200"></div>
    <aside id="mobileDrawer"
        class="fixed top-0 left-0 bottom-0 w-[82%] max-w-[320px] bg-white z-50 shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col overflow-y-auto">
        <div class="flex items-center justify-between px-4 py-3 bg-brand-primary text-white">
            <div class="flex items-center gap-2">
                <img src="https://lh3.googleusercontent.com/d/1BE9JZFWeW5dvX8mbo-jYN2RLMMeqPMbt=w200"
                    alt="Logo Minh Châu"
                    onerror="handleDriveImgError(this, '1BE9JZFWeW5dvX8mbo-jYN2RLMMeqPMbt', 'MC')"
                    class="h-8 w-auto bg-white rounded px-1 object-contain">
                <span class="text-xs font-bold uppercase tracking-wide">Vận Tải Minh Châu</span>
            </div>
            <button id="closeMobileMenuBtn" type="button" aria-label="Đóng menu" class="w-8 h-8 flex items-center justify-center rounded-full hover:bg-white/15">
                <i class="fa-solid fa-xmark text-lg"></i>
            </button>
        </div>

        <ul class="divide-y divide-slate-100 text-sm font-semibold text-slate-800">
            <li>
                <a href="#trang-chu" onclick="closeMobileMenu()" class="block px-4 py-3 hover:bg-brand-light hover:text-brand-primary">TRANG CHỦ</a>
            </li>
            <!-- Dropdown Dịch vụ Mobile -->
            <li>
                <button type="button" onclick="toggleMobileAccordion('mob-dich-vu', this)"
                    class="w-full flex items-center justify-between px-4 py-3 hover:bg-brand-light hover:text-brand-primary">
                    <span>DỊCH VỤ</span>
                    <i class="fa-solid fa-chevron-down text-xs transition-transform duration-200"></i>
                </button>
                <ul id="mob-dich-vu" class="hidden bg-slate-50 border-t border-slate-100 text-xs font-medium text-slate-700 divide-y divide-slate-100">
                    <li><a href="#dich-vu" onclick="filterServices('thue-xe'); closeMobileMenu();" class="block pl-7 pr-4 py-2.5 hover:text-brand-primary">Thuê xe tải chở đồ</a></li>
                    <li><a href="#dich-vu" onclick="filterServices('chuyen-tro'); closeMobileMenu();" class="block pl-7 pr-4 py-2.5 hover:text-brand-primary">Chuyển trọ trọn gói (A-Z)</a></li>
                    <li><a href="#dich-vu" onclick="filterServices('sinh-vien'); closeMobileMenu();" class="block pl-7 pr-4 py-2.5 hover:text-brand-primary">Chuyển phòng trọ sinh viên (Giá rẻ)</a></li>
                    <li><a href="#dich-vu" onclick="filterServices('chuyen-nha'); closeMobileMenu();" class="block pl-7 pr-4 py-2.5 hover:text-brand-primary">Chuyển nhà / Căn hộ chung cư</a></li>
                    <li><a href="#dich-vu" onclick="filterServices('van-phong'); closeMobileMenu();" class="block pl-7 pr-4 py-2.5 hover:text-brand-primary">Chuyển văn phòng nhỏ</a></li>
                    <li><a href="#dich-vu" onclick="filterServices('boc-xep'); closeMobileMenu();" class="block pl-7 pr-4 py-2.5 hover:text-brand-primary">Dịch vụ bốc xếp / Tháo lắp nội thất</a></li>
                </ul>
            </li>
            <!-- Dropdown Bảng giá Mobile -->
            <li>
                <button type="button" onclick="toggleMobileAccordion('mob-bang-gia', this)"
                    class="w-full flex items-center justify-between px-4 py-3 hover:bg-brand-light hover:text-brand-primary">
                    <span>BẢNG GIÁ</span>
                    <i class="fa-solid fa-chevron-down text-xs transition-transform duration-200"></i>
                </button>
                <ul id="mob-bang-gia" class="hidden bg-slate-50 border-t border-slate-100 text-xs font-medium text-slate-700 divide-y divide-slate-100">
                    <li><a href="#bang-gia" onclick="switchPriceTab('tab-tai-trong'); closeMobileMenu();" class="block pl-7 pr-4 py-2.5 hover:text-brand-primary">Bảng giá thuê xe theo tải trọng (500kg - 2 tấn)</a></li>
                    <li><a href="#bang-gia" onclick="switchPriceTab('tab-chuyen-tro'); closeMobileMenu();" class="block pl-7 pr-4 py-2.5 hover:text-brand-primary">Bảng giá gói chuyển trọ trọn gói</a></li>
                    <li><a href="#bang-gia" onclick="switchPriceTab('tab-phu-phi'); closeMobileMenu();" class="block pl-7 pr-4 py-2.5 hover:text-brand-primary">Phụ phí (phí chờ, đi tỉnh, bưng bê lên lầu)</a></li>
                </ul>
            </li>
            <li>
                <a href="#quy-trinh" onclick="closeMobileMenu()" class="block px-4 py-3 hover:bg-brand-light hover:text-brand-primary">QUY TRÌNH</a>
            </li>
            <li>
                <a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-4 py-3 hover:bg-brand-light hover:text-brand-primary">TIN TỨC</a>
            </li>
            <li>
                <a href="#bao-gia-nhanh" onclick="closeMobileMenu()" class="block px-4 py-3 hover:bg-brand-light hover:text-brand-primary">YÊU CẦU BÁO GIÁ</a>
            </li>
            <li>
                <a href="#lien-he" onclick="closeMobileMenu()" class="block px-4 py-3 hover:bg-brand-light hover:text-brand-primary">LIÊN HỆ</a>
            </li>
        </ul>

        <div class="mt-auto p-4 bg-slate-50 border-t border-slate-200 text-xs text-slate-600 space-y-1.5">
            <p class="font-bold text-brand-primary">VẬN TẢI MINH CHÂU - ĐÀ NẴNG</p>
            <p><i class="fa-solid fa-phone text-brand-accent mr-1.5"></i>Hotline: 0932.598.681</p>
            <p><i class="fa-solid fa-globe text-brand-primary mr-1.5"></i>vantaiminhchau.com</p>
        </div>
    </aside>

    <!-- ==================== MAIN CONTENT (CẤU TRÚC ĐƠN GIẢN DỄ DỰNG UX BUILDER) ==================== -->
    <main id="trang-chu" class="w-full">

        <!-- UX BUILDER SECTION 1: 2 ẢNH BANNER TỰ TRƯỢT SANG PHẢI 3 GIÂY -->
        <!-- Desktop: 1920 x 1000 px | Mobile: 300 x 250 px | Nền đậm đọc rõ chữ | Chữ cách xa viền banner -->
        <section class="w-full bg-slate-100 py-2 md:py-3">
            <div class="mc-container">
                <div id="heroBannerStage" class="mc-banner-stage rounded-xl shadow-md select-none">
                    <div id="heroSliderTrack" class="mc-slider-track">

                        <!-- BANNER 1 -->
                        <div class="mc-slide">
                            <img
                                src="https://lh3.googleusercontent.com/d/1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I=w1600"
                                alt="Vận tải Minh Châu Đà Nẵng - Thuê xe tải chở đồ"
                                onerror="handleDriveImgError(this, '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I', 'VAN TAI MINH CHAU')"
                                class="absolute inset-0 w-full h-full object-cover object-center"
                            >
                            <!-- Lớp phủ nền màu đậm giúp chữ nổi bật và đọc rõ trên mọi màn hình -->
                            <div class="absolute inset-0 bg-gradient-to-r from-[#041630]/92 via-[#092B5A]/82 to-[#041630]/72"></div>

                            <!-- Nội dung chữ cách xa 4 viền banner, đảm bảo không bị thiếu chữ trên mobile 300x250 & desktop 1920x1000 -->
                            <div class="relative z-10 h-full w-full flex flex-col justify-center items-start px-7 py-6 sm:px-14 sm:py-10 md:px-20 md:py-14 lg:px-28 lg:py-20">
                                <div class="max-w-full md:max-w-3xl space-y-2 sm:space-y-3 md:space-y-5">
                                    <p class="text-[10px] sm:text-xs md:text-base font-bold uppercase tracking-widest text-amber-400">
                                        VẬN TẢI MINH CHÂU • ĐÀ NẴNG
                                    </p>
                                    <h1 class="text-base sm:text-2xl md:text-4xl lg:text-5xl xl:text-6xl font-extrabold text-white leading-snug md:leading-tight drop-shadow">
                                        THUÊ XE TẢI CHỞ ĐỒ &amp; CHUYỂN TRỌ TRỌN GÓI A-Z
                                    </h1>
                                    <p class="text-[11px] sm:text-sm md:text-lg lg:text-xl text-slate-100 leading-relaxed max-w-2xl">
                                        Xe tải 500kg, 1 tấn, 1.5 tấn, 2 tấn phục vụ 24/7 tại Đà Nẵng. Báo giá minh bạch, hỗ trợ bốc xếp tận tâm.
                                    </p>
                                    <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                                        <a href="#bao-gia-nhanh"
                                            class="inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-lg bg-brand-accent hover:bg-brand-accentDark text-white text-[11px] sm:text-sm md:text-base font-bold shadow-lg transition">
                                            <span>Nhận báo giá ngay</span>
                                            <i class="fa-solid fa-arrow-right text-[10px] sm:text-xs"></i>
                                        </a>
                                        <a href="#bang-gia"
                                            class="inline-flex items-center px-3 py-1.5 sm:px-5 sm:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-sm md:text-base font-semibold backdrop-blur-sm transition">
                                            Xem bảng giá
                                        </a>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- BANNER 2 -->
                        <div class="mc-slide">
                            <img
                                src="https://lh3.googleusercontent.com/d/1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n=w1600"
                                alt="Chuyển nhà chung cư và chuyển phòng trọ sinh viên giá rẻ Đà Nẵng"
                                onerror="handleDriveImgError(this, '1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n', 'CHUYEN NHA TRON GOI')"
                                class="absolute inset-0 w-full h-full object-cover object-center"
                            >
                            <!-- Lớp phủ nền đậm đồng bộ -->
                            <div class="absolute inset-0 bg-gradient-to-r from-[#041630]/92 via-[#092B5A]/82 to-[#041630]/72"></div>

                            <!-- Nội dung chữ nằm gọn trong vùng an toàn, cách xa viền -->
                            <div class="relative z-10 h-full w-full flex flex-col justify-center items-start px-7 py-6 sm:px-14 sm:py-10 md:px-20 md:py-14 lg:px-28 lg:py-20">
                                <div class="max-w-full md:max-w-3xl space-y-2 sm:space-y-3 md:space-y-5">
                                    <p class="text-[10px] sm:text-xs md:text-base font-bold uppercase tracking-widest text-amber-400">
                                        ƯU ĐÃI SINH VIÊN &amp; GIA ĐÌNH TẠI ĐÀ NẴNG
                                    </p>
                                    <h2 class="text-base sm:text-2xl md:text-4xl lg:text-5xl xl:text-6xl font-extrabold text-white leading-snug md:leading-tight drop-shadow">
                                        CHUYỂN NHÀ CHUNG CƯ &amp; PHÒNG TRỌ GIÁ RẺ
                                    </h2>
                                    <p class="text-[11px] sm:text-sm md:text-lg lg:text-xl text-slate-100 leading-relaxed max-w-2xl">
                                        Đóng gói cẩn thận, tháo lắp nội thất chuyên nghiệp, cam kết an toàn đồ đạc, không phát sinh chi phí ẩn.
                                    </p>
                                    <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                                        <a href="#dich-vu"
                                            class="inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-lg bg-brand-accent hover:bg-brand-accentDark text-white text-[11px] sm:text-sm md:text-base font-bold shadow-lg transition">
                                            <span>Xem các gói dịch vụ</span>
                                            <i class="fa-solid fa-truck-fast text-[10px] sm:text-xs"></i>
                                        </a>
                                        <a href="tel:0932598681"
                                            class="inline-flex items-center gap-1.5 px-3 py-1.5 sm:px-5 sm:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-sm md:text-base font-semibold backdrop-blur-sm transition">
                                            <i class="fa-solid fa-phone text-[10px] sm:text-xs"></i>
                                            <span>0932.598.681</span>
                                        </a>
                                    </div>
                                </div>
                            </div>
                        </div>

                    </div>

                    <!-- Nút điều hướng Trái / Phải tinh gọn -->
                    <button type="button" onclick="prevSlide()" aria-label="Banner trước"
                        class="absolute left-2 sm:left-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-brand-accent text-white flex items-center justify-center transition">
                        <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
                    </button>
                    <button type="button" onclick="nextSlide()" aria-label="Banner tiếp theo"
                        class="absolute right-2 sm:right-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-brand-accent text-white flex items-center justify-center transition">
                        <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
                    </button>

                    <!-- Chấm chỉ báo Banner -->
                    <div class="absolute bottom-2 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                        <button type="button" onclick="goToSlide(0)" id="dot-0" aria-label="Banner 1"
                            class="w-6 h-2 rounded-full bg-brand-accent transition-all"></button>
                        <button type="button" onclick="goToSlide(1)" id="dot-1" aria-label="Banner 2"
                            class="w-2 h-2 rounded-full bg-white/50 hover:bg-white transition-all"></button>
                    </div>
                </div>
            </div>
        </section>

        <!-- UX BUILDER SECTION 2: DANH MỤC DỊCH VỤ CHUẨN FLATSOME -->
        <!-- Mobile: 2 cột | Desktop: 3 cột | Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn/thiếu chữ | % giảm giá góc trái trên -->
        <section id="dich-vu" class="py-8 md:py-12 bg-white">
            <div class="mc-container">
                <!-- Tiêu đề mục kiểu Flatsome Section Title -->
                <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-3 border-b-2 border-slate-100 pb-3 mb-5">
                    <div>
                        <h2 class="text-base sm:text-lg md:text-xl font-extrabold text-brand-primary uppercase tracking-tight">
                            DỊCH VỤ VẬN TẢI MINH CHÂU
                        </h2>
                        <p class="text-xs sm:text-sm text-slate-500 mt-0.5">
                            Phục vụ nhanh chóng tại tất cả quận, huyện thành phố Đà Nẵng và đi tỉnh
                        </p>
                    </div>
                    <!-- Bộ lọc danh mục nhỏ gọn -->
                    <div id="serviceFilterBar" class="flex flex-wrap items-center gap-1.5">
                        <button type="button" onclick="filterServices('all')" data-filter="all"
                            class="filter-btn px-2.5 py-1 rounded text-[11px] sm:text-xs font-semibold bg-brand-primary text-white transition whitespace-nowrap">
                            Tất cả
                        </button>
                        <button type="button" onclick="filterServices('thue-xe')" data-filter="thue-xe"
                            class="filter-btn px-2.5 py-1 rounded text-[11px] sm:text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-brand-light transition whitespace-nowrap">
                            Thuê xe tải
                        </button>
                        <button type="button" onclick="filterServices('chuyen-tro')" data-filter="chuyen-tro"
                            class="filter-btn px-2.5 py-1 rounded text-[11px] sm:text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-brand-light transition whitespace-nowrap">
                            Chuyển trọ
                        </button>
                        <button type="button" onclick="filterServices('chuyen-nha')" data-filter="chuyen-nha"
                            class="filter-btn px-2.5 py-1 rounded text-[11px] sm:text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-brand-light transition whitespace-nowrap">
                            Nhà &amp; Văn phòng
                        </button>
                        <button type="button" onclick="filterServices('boc-xep')" data-filter="boc-xep"
                            class="filter-btn px-2.5 py-1 rounded text-[11px] sm:text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-brand-light transition whitespace-nowrap">
                            Bốc xếp
                        </button>
                    </div>
                </div>

                <!-- Lưới sản phẩm/dịch vụ: 2 cột trên điện thoại, 3 cột trên máy tính -->
                <div id="servicesGrid" class="grid grid-cols-2 md:grid-cols-3 gap-3 sm:gap-4 lg:gap-5">
                    <!-- Được render bằng JavaScript từ danh sách chuẩn bên dưới -->
                </div>

                <!-- Thông báo nếu tìm kiếm không thấy kết quả -->
                <div id="noSearchResult" class="hidden text-center py-10 bg-slate-50 rounded-xl border border-slate-200 mt-4">
                    <p class="text-sm text-slate-600 mb-3">Không tìm thấy dịch vụ phù hợp với từ khóa của bạn.</p>
                    <button type="button" onclick="resetSearchAndFilter()" class="px-4 py-2 bg-brand-primary text-white text-xs font-semibold rounded-lg">
                        Xem tất cả dịch vụ
                    </button>
                </div>
            </div>
        </section>

        <!-- UX BUILDER SECTION 3: BẢNG GIÁ DỊCH VỤ (3 NHÓM BẢNG GIÁ THEO YÊU CẦU) -->
        <section id="bang-gia" class="py-8 md:py-12 bg-slate-50 border-y border-slate-200/80">
            <div class="mc-container">
                <div class="text-center max-w-2xl mx-auto mb-6">
                    <h2 class="text-base sm:text-lg md:text-xl font-extrabold text-brand-primary uppercase">
                        BẢNG GIÁ VẬN CHUYỂN MINH BẠCH
                    </h2>
                    <p class="text-xs sm:text-sm text-slate-600 mt-1">
                        Cập nhật bảng giá thuê xe tải theo tải trọng, gói chuyển trọ trọn gói và các khoản phụ phí rõ ràng tại Đà Nẵng
                    </p>
                </div>

                <!-- 3 Tab chuyển nhanh chuẩn Flatsome Tabs -->
                <div class="flex flex-wrap justify-center gap-2 mb-6">
                    <button type="button" id="btn-tab-tai-trong" onclick="switchPriceTab('tab-tai-trong')"
                        class="price-tab-btn px-3.5 py-2 rounded-lg text-xs sm:text-sm font-bold bg-brand-primary text-white shadow-sm transition">
                        1. Thuê xe theo tải trọng
                    </button>
                    <button type="button" id="btn-tab-chuyen-tro" onclick="switchPriceTab('tab-chuyen-tro')"
                        class="price-tab-btn px-3.5 py-2 rounded-lg text-xs sm:text-sm font-bold bg-white text-slate-700 border border-slate-200 hover:border-brand-primary transition">
                        2. Gói chuyển trọ trọn gói
                    </button>
                    <button type="button" id="btn-tab-phu-phi" onclick="switchPriceTab('tab-phu-phi')"
                        class="price-tab-btn px-3.5 py-2 rounded-lg text-xs sm:text-sm font-bold bg-white text-slate-700 border border-slate-200 hover:border-brand-primary transition">
                        3. Phụ phí vận chuyển
                    </button>
                </div>

                <!-- TAB 1: Bảng giá thuê xe theo tải trọng (500kg, 1 tấn, 1.5 tấn, 2 tấn...) -->
                <div id="tab-tai-trong" class="price-tab-panel bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
                    <div class="px-4 py-3 bg-brand-primary/5 border-b border-slate-200 flex items-center justify-between flex-wrap gap-2">
                        <h3 class="text-xs sm:text-sm font-bold text-brand-primary uppercase">
                            Bảng giá thuê xe tải theo tải trọng (500kg, 1 tấn, 1.5 tấn, 2 tấn...)
                        </h3>
                        <span class="text-[11px] text-slate-500">Áp dụng nội thành Đà Nẵng</span>
                    </div>
                    <div class="overflow-x-auto table-scroll">
                        <table class="w-full text-left border-collapse min-w-[600px]">
                            <thead>
                                <tr class="bg-brand-primary text-white text-xs uppercase">
                                    <th class="py-3 px-4 font-semibold">Loại xe tải</th>
                                    <th class="py-3 px-4 font-semibold">Kích thước thùng (D×R×C)</th>
                                    <th class="py-3 px-4 font-semibold">Giá mở cửa (4km đầu)</th>
                                    <th class="py-3 px-4 font-semibold">Từ km thứ 5 trở đi</th>
                                    <th class="py-3 px-4 font-semibold text-center">Đặt xe</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-slate-200 text-xs sm:text-sm">
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3 px-4 font-bold text-brand-primary">Xe tải 500kg (Nhỏ gọn vào hẻm)</td>
                                    <td class="py-3 px-4 text-slate-600">2.0m × 1.3m × 1.3m</td>
                                    <td class="py-3 px-4 font-bold text-brand-sale">200.000đ</td>
                                    <td class="py-3 px-4 text-slate-700">12.000đ / km</td>
                                    <td class="py-3 px-4 text-center">
                                        <button type="button" onclick="selectQuoteVehicle('Xe tải 500kg')" class="px-3 py-1.5 rounded bg-brand-accent hover:bg-brand-accentDark text-white text-xs font-semibold transition">Đặt xe</button>
                                    </td>
                                </tr>
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3 px-4 font-bold text-brand-primary">Xe tải 1 tấn (Phòng trọ tiêu chuẩn)</td>
                                    <td class="py-3 px-4 text-slate-600">3.0m × 1.6m × 1.6m</td>
                                    <td class="py-3 px-4 font-bold text-brand-sale">260.000đ</td>
                                    <td class="py-3 px-4 text-slate-700">14.000đ / km</td>
                                    <td class="py-3 px-4 text-center">
                                        <button type="button" onclick="selectQuoteVehicle('Xe tải 1 tấn')" class="px-3 py-1.5 rounded bg-brand-accent hover:bg-brand-accentDark text-white text-xs font-semibold transition">Đặt xe</button>
                                    </td>
                                </tr>
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3 px-4 font-bold text-brand-primary">Xe tải 1.5 tấn (Căn hộ / Nhà nhỏ)</td>
                                    <td class="py-3 px-4 text-slate-600">3.5m × 1.7m × 1.7m</td>
                                    <td class="py-3 px-4 font-bold text-brand-sale">320.000đ</td>
                                    <td class="py-3 px-4 text-slate-700">15.000đ / km</td>
                                    <td class="py-3 px-4 text-center">
                                        <button type="button" onclick="selectQuoteVehicle('Xe tải 1.5 tấn')" class="px-3 py-1.5 rounded bg-brand-accent hover:bg-brand-accentDark text-white text-xs font-semibold transition">Đặt xe</button>
                                    </td>
                                </tr>
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3 px-4 font-bold text-brand-primary">Xe tải 2 tấn (Chuyển nhà / Văn phòng)</td>
                                    <td class="py-3 px-4 text-slate-600">4.3m × 1.8m × 1.85m</td>
                                    <td class="py-3 px-4 font-bold text-brand-sale">420.000đ</td>
                                    <td class="py-3 px-4 text-slate-700">18.000đ / km</td>
                                    <td class="py-3 px-4 text-center">
                                        <button type="button" onclick="selectQuoteVehicle('Xe tải 2 tấn')" class="px-3 py-1.5 rounded bg-brand-accent hover:bg-brand-accentDark text-white text-xs font-semibold transition">Đặt xe</button>
                                    </td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>

                <!-- TAB 2: Bảng giá gói chuyển trọ trọn gói -->
                <div id="tab-chuyen-tro" class="price-tab-panel hidden">
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                        <div class="bg-white rounded-xl border border-slate-200 p-5 flex flex-col justify-between shadow-sm">
                            <div>
                                <h3 class="text-sm font-extrabold text-brand-primary uppercase">Gói Sinh Viên Tiết Kiệm</h3>
                                <p class="text-xs text-slate-500 mt-1">Phù hợp 1 sinh viên, đồ cá nhân cơ bản</p>
                                <div class="mt-3 pb-3 border-b border-slate-100 flex items-baseline gap-2">
                                    <span class="text-xl font-extrabold text-brand-sale">290.000đ</span>
                                    <span class="text-xs text-slate-400 line-through">380.000đ</span>
                                </div>
                                <ul class="mt-3 space-y-2 text-xs text-slate-700">
                                    <li><i class="fa-solid fa-check text-emerald-600 mr-2"></i>Xe tải 500kg nội thành dưới 8km</li>
                                    <li><i class="fa-solid fa-check text-emerald-600 mr-2"></i>Tài xế hỗ trợ sắp xếp đồ lên xuống xe</li>
                                    <li><i class="fa-solid fa-check text-emerald-600 mr-2"></i>Miễn phí dây buộc và bạt che mưa</li>
                                    <li><i class="fa-solid fa-check text-emerald-600 mr-2"></i>Chở kèm 1 xe máy an toàn</li>
                                </ul>
                            </div>
                            <button type="button" onclick="selectQuoteService('Chuyển phòng trọ sinh viên (Giá rẻ)')"
                                class="mt-5 w-full py-2.5 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs font-bold transition">
                                Chọn gói này
                            </button>
                        </div>

                        <div class="bg-white rounded-xl border-2 border-brand-accent p-5 flex flex-col justify-between shadow-md">
                            <div>
                                <h3 class="text-sm font-extrabold text-brand-primary uppercase">Gói Chuyển Trọ Trọn Gói (A-Z)</h3>
                                <p class="text-xs text-slate-500 mt-1">Phòng trọ đầy đủ tủ lạnh, máy giặt, nệm</p>
                                <div class="mt-3 pb-3 border-b border-slate-100 flex items-baseline gap-2">
                                    <span class="text-xl font-extrabold text-brand-sale">550.000đ</span>
                                    <span class="text-xs text-slate-400 line-through">650.000đ</span>
                                </div>
                                <ul class="mt-3 space-y-2 text-xs text-slate-700">
                                    <li><i class="fa-solid fa-check text-emerald-600 mr-2"></i>Xe tải 1 tấn hoặc 1.5 tấn thùng kín</li>
                                    <li><i class="fa-solid fa-check text-emerald-600 mr-2"></i>02 nhân viên bốc xếp trọn gói từ phòng cũ đến mới</li>
                                    <li><i class="fa-solid fa-check text-emerald-600 mr-2"></i>Hỗ trợ bọc màng PE chống trầy tủ lạnh, máy giặt</li>
                                    <li><i class="fa-solid fa-check text-emerald-600 mr-2"></i>Bố trí đồ đạc đúng vị trí yêu cầu</li>
                                </ul>
                            </div>
                            <button type="button" onclick="selectQuoteService('Chuyển trọ trọn gói (A-Z)')"
                                class="mt-5 w-full py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentDark text-white text-xs font-bold transition">
                                Chọn gói trọn gói
                            </button>
                        </div>

                        <div class="bg-white rounded-xl border border-slate-200 p-5 flex flex-col justify-between shadow-sm">
                            <div>
                                <h3 class="text-sm font-extrabold text-brand-primary uppercase">Gói Căn Hộ / Nhà Nguyên Căn</h3>
                                <p class="text-xs text-slate-500 mt-1">Căn hộ 1-2 phòng ngủ, nhiều nội thất</p>
                                <div class="mt-3 pb-3 border-b border-slate-100 flex items-baseline gap-2">
                                    <span class="text-xl font-extrabold text-brand-sale">1.150.000đ</span>
                                    <span class="text-xs text-slate-400 line-through">1.400.000đ</span>
                                </div>
                                <ul class="mt-3 space-y-2 text-xs text-slate-700">
                                    <li><i class="fa-solid fa-check text-emerald-600 mr-2"></i>Xe tải 1.5 tấn - 2 tấn chuyên dụng</li>
                                    <li><i class="fa-solid fa-check text-emerald-600 mr-2"></i>03 nhân viên đóng gói, tháo lắp giường tủ</li>
                                    <li><i class="fa-solid fa-check text-emerald-600 mr-2"></i>Cung cấp thùng carton, băng keo, xốp nổ</li>
                                    <li><i class="fa-solid fa-check text-emerald-600 mr-2"></i>Cam kết đền bù 100% nếu hư hại do vận chuyển</li>
                                </ul>
                            </div>
                            <button type="button" onclick="selectQuoteService('Chuyển nhà / Căn hộ chung cư')"
                                class="mt-5 w-full py-2.5 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs font-bold transition">
                                Chọn gói căn hộ
                            </button>
                        </div>
                    </div>
                </div>

                <!-- TAB 3: Phụ phí (phí chờ, phí đi tỉnh, phí bưng bê lên lầu) -->
                <div id="tab-phu-phi" class="price-tab-panel hidden bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
                    <div class="px-4 py-3 bg-brand-primary/5 border-b border-slate-200">
                        <h3 class="text-xs sm:text-sm font-bold text-brand-primary uppercase">
                            Bảng phụ phí công khai (Chỉ áp dụng khi phát sinh thực tế)
                        </h3>
                    </div>
                    <div class="overflow-x-auto table-scroll">
                        <table class="w-full text-left border-collapse min-w-[540px]">
                            <thead>
                                <tr class="bg-brand-primary text-white text-xs uppercase">
                                    <th class="py-3 px-4 font-semibold">Hạng mục phụ phí</th>
                                    <th class="py-3 px-4 font-semibold">Đơn giá tham khảo</th>
                                    <th class="py-3 px-4 font-semibold">Quy định áp dụng</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-slate-200 text-xs sm:text-sm">
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3 px-4 font-bold text-slate-800">Phí chờ bốc xếp</td>
                                    <td class="py-3 px-4 font-bold text-brand-sale">60.000đ / giờ</td>
                                    <td class="py-3 px-4 text-slate-600">Miễn phí 45 phút đầu chờ bốc hàng, chỉ tính từ phút thứ 46 trở đi.</td>
                                </tr>
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3 px-4 font-bold text-slate-800">Phí đi tỉnh (Quảng Nam, Huế, Quảng Ngãi...)</td>
                                    <td class="py-3 px-4 font-bold text-brand-sale">11.000đ - 15.000đ / km</td>
                                    <td class="py-3 px-4 text-slate-600">Giảm đến 50% cước chiều về nếu khách đi hai chiều trong ngày.</td>
                                </tr>
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3 px-4 font-bold text-slate-800">Phí bưng bê lên lầu (cầu thang bộ)</td>
                                    <td class="py-3 px-4 font-bold text-brand-sale">50.000đ - 100.000đ / tầng</td>
                                    <td class="py-3 px-4 text-slate-600">Miễn phí tầng trệt hoặc chung cư có thang máy rộng chuyển đồ thuận tiện.</td>
                                </tr>
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3 px-4 font-bold text-slate-800">Phí tháo lắp nội thất / điện lạnh</td>
                                    <td class="py-3 px-4 font-bold text-brand-sale">Từ 100.000đ / bộ</td>
                                    <td class="py-3 px-4 text-slate-600">Tủ gỗ, giường, bàn làm việc, máy giặt, bình nóng lạnh (báo giá trước khi làm).</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </section>

        <!-- UX BUILDER SECTION 4: QUY TRÌNH ĐẶT XE & VẬN CHUYỂN -->
        <section id="quy-trinh" class="py-8 md:py-12 bg-white">
            <div class="mc-container">
                <div class="text-center max-w-2xl mx-auto mb-7">
                    <h2 class="text-base sm:text-lg md:text-xl font-extrabold text-brand-primary uppercase">
                        QUY TRÌNH ĐẶT XE &amp; VẬN CHUYỂN
                    </h2>
                    <p class="text-xs sm:text-sm text-slate-500 mt-1">
                        4 bước đơn giản, nhanh gọn giúp khách hàng tiết kiệm tối đa thời gian và chi phí
                    </p>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
                    <div class="p-5 rounded-xl bg-slate-50 border border-slate-200 flex flex-col items-center text-center">
                        <div class="w-12 h-12 rounded-full bg-brand-primary text-white flex items-center justify-center text-lg font-extrabold mb-3 shadow">
                            01
                        </div>
                        <h3 class="text-sm font-bold text-slate-900 mb-1.5">Tiếp nhận yêu cầu</h3>
                        <p class="text-xs text-slate-600 leading-relaxed">
                            Khách hàng gọi Hotline 0932.598.681, nhắn Zalo hoặc điền form báo giá cung cấp địa điểm đi/đến và khối lượng đồ đạc.
                        </p>
                    </div>

                    <div class="p-5 rounded-xl bg-slate-50 border border-slate-200 flex flex-col items-center text-center">
                        <div class="w-12 h-12 rounded-full bg-brand-primary text-white flex items-center justify-center text-lg font-extrabold mb-3 shadow">
                            02
                        </div>
                        <h3 class="text-sm font-bold text-slate-900 mb-1.5">Tư vấn &amp; Báo giá</h3>
                        <p class="text-xs text-slate-600 leading-relaxed">
                            Tư vấn chọn loại xe phù hợp (500kg - 2 tấn) và gửi báo giá trọn gói công khai, chốt lịch xe đến đúng giờ.
                        </p>
                    </div>

                    <div class="p-5 rounded-xl bg-slate-50 border border-slate-200 flex flex-col items-center text-center">
                        <div class="w-12 h-12 rounded-full bg-brand-primary text-white flex items-center justify-center text-lg font-extrabold mb-3 shadow">
                            03
                        </div>
                        <h3 class="text-sm font-bold text-slate-900 mb-1.5">Bốc xếp &amp; Vận chuyển</h3>
                        <p class="text-xs text-slate-600 leading-relaxed">
                            Đội ngũ Minh Châu đóng gói, tháo lắp cẩn thận, sắp xếp gọn gàng lên xe và vận chuyển an toàn đến địa chỉ mới.
                        </p>
                    </div>

                    <div class="p-5 rounded-xl bg-slate-50 border border-slate-200 flex flex-col items-center text-center">
                        <div class="w-12 h-12 rounded-full bg-brand-accent text-white flex items-center justify-center text-lg font-extrabold mb-3 shadow">
                            04
                        </div>
                        <h3 class="text-sm font-bold text-slate-900 mb-1.5">Nghiệm thu &amp; Thanh toán</h3>
                        <p class="text-xs text-slate-600 leading-relaxed">
                            Khách hàng kiểm tra đầy đủ tài sản, xác nhận hài lòng tại nhà mới rồi mới tiến hành thanh toán cước phí.
                        </p>
                    </div>
                </div>
            </div>
        </section>

        <!-- UX BUILDER SECTION 5: FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ -->
        <section id="bao-gia-nhanh" class="py-8 md:py-12 bg-brand-dark text-white">
            <div class="mc-container">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-8 items-center">
                    <!-- Thông tin cam kết bên trái -->
                    <div class="lg:col-span-5 space-y-4">
                        <h2 class="text-lg sm:text-xl md:text-2xl font-extrabold uppercase leading-snug">
                            GỬI YÊU CẦU &amp; NHẬN BÁO GIÁ TRỌN GÓI TRONG 5 PHÚT
                        </h2>
                        <p class="text-xs sm:text-sm text-slate-200 leading-relaxed">
                            Để lại thông tin chuyến hàng hoặc nhu cầu chuyển trọ, chuyển nhà của bạn tại Đà Nẵng. Nhân viên Vận Tải Minh Châu sẽ liên hệ tư vấn loại xe tiết kiệm nhất và báo giá chính xác.
                        </p>
                        <div class="space-y-2.5 pt-2 text-xs sm:text-sm">
                            <div class="flex items-center gap-3">
                                <span class="w-8 h-8 rounded-lg bg-white/10 flex items-center justify-center text-amber-400 flex-shrink-0">
                                    <i class="fa-solid fa-clock"></i>
                                </span>
                                <span>Có mặt nhanh sau 20 - 30 phút đặt xe tại Đà Nẵng</span>
                            </div>
                            <div class="flex items-center gap-3">
                                <span class="w-8 h-8 rounded-lg bg-white/10 flex items-center justify-center text-amber-400 flex-shrink-0">
                                    <i class="fa-solid fa-shield-halved"></i>
                                </span>
                                <span>Cam kết bảo đảm an toàn đồ đạc, không phát sinh chi phí</span>
                            </div>
                            <div class="flex items-center gap-3">
                                <span class="w-8 h-8 rounded-lg bg-white/10 flex items-center justify-center text-amber-400 flex-shrink-0">
                                    <i class="fa-solid fa-phone-volume"></i>
                                </span>
                                <span>Hotline / Zalo hỗ trợ 24/7: <strong class="text-amber-300">0932.598.681</strong></span>
                            </div>
                        </div>
                    </div>

                    <!-- Form báo giá bên phải -->
                    <div class="lg:col-span-7 bg-white text-slate-800 rounded-xl p-5 sm:p-6 shadow-xl">
                        <form id="quoteForm" class="space-y-3.5">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                                <div>
                                    <label for="qName" class="block text-xs font-bold text-slate-700 mb-1">Họ và tên *</label>
                                    <input id="qName" type="text" required placeholder="Nhập họ tên của bạn"
                                        class="w-full h-10 px-3 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                </div>
                                <div>
                                    <label for="qPhone" class="block text-xs font-bold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                                    <input id="qPhone" type="tel" required placeholder="VD: 0932 598 681"
                                        class="w-full h-10 px-3 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                                <div>
                                    <label for="qService" class="block text-xs font-bold text-slate-700 mb-1">Dịch vụ cần thuê</label>
                                    <select id="qService"
                                        class="w-full h-10 px-3 text-xs sm:text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-primary">
                                        <option value="Thuê xe tải chở đồ">Thuê xe tải chở đồ</option>
                                        <option value="Chuyển trọ trọn gói (A-Z)">Chuyển trọ trọn gói (A-Z)</option>
                                        <option value="Chuyển phòng trọ sinh viên (Giá rẻ)">Chuyển phòng trọ sinh viên (Giá rẻ)</option>
                                        <option value="Chuyển nhà / Căn hộ chung cư">Chuyển nhà / Căn hộ chung cư</option>
                                        <option value="Chuyển văn phòng nhỏ">Chuyển văn phòng nhỏ</option>
                                        <option value="Dịch vụ bốc xếp / Tháo lắp nội thất">Dịch vụ bốc xếp / Tháo lắp nội thất</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="qVehicle" class="block text-xs font-bold text-slate-700 mb-1">Tải trọng xe dự kiến</label>
                                    <select id="qVehicle"
                                        class="w-full h-10 px-3 text-xs sm:text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-primary">
                                        <option value="Cần tư vấn chọn xe">Cần tư vấn chọn xe phù hợp</option>
                                        <option value="Xe tải 500kg">Xe tải 500kg</option>
                                        <option value="Xe tải 1 tấn">Xe tải 1 tấn</option>
                                        <option value="Xe tải 1.5 tấn">Xe tải 1.5 tấn</option>
                                        <option value="Xe tải 2 tấn">Xe tải 2 tấn</option>
                                    </select>
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                                <div>
                                    <label for="qFrom" class="block text-xs font-bold text-slate-700 mb-1">Địa chỉ đi (Đà Nẵng)</label>
                                    <input id="qFrom" type="text" placeholder="VD: Hòa Khánh, Liên Chiểu..."
                                        class="w-full h-10 px-3 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                </div>
                                <div>
                                    <label for="qTo" class="block text-xs font-bold text-slate-700 mb-1">Địa chỉ đến</label>
                                    <input id="qTo" type="text" placeholder="VD: Hải Châu, Sơn Trà..."
                                        class="w-full h-10 px-3 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                </div>
                            </div>

                            <div>
                                <label for="qNote" class="block text-xs font-bold text-slate-700 mb-1">Ghi chú đồ đạc / Thời gian chuyển</label>
                                <textarea id="qNote" rows="2" placeholder="VD: Có tủ lạnh, máy giặt, cần thêm 2 người bốc xếp vào sáng Chủ Nhật..."
                                    class="w-full p-3 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary"></textarea>
                            </div>

                            <button type="submit"
                                class="w-full h-11 rounded-lg bg-brand-accent hover:bg-brand-accentDark text-white text-sm font-bold uppercase tracking-wide shadow-md transition">
                                GỬI YÊU CẦU BÁO GIÁ NGAY
                            </button>

                            <div id="quoteFeedback" class="hidden p-3 rounded-lg bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs sm:text-sm font-medium"></div>
                        </form>
                    </div>
                </div>
            </div>
        </section>

        <!-- UX BUILDER SECTION 6: DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ -->
        <section id="tin-tuc" class="py-8 md:py-12 bg-white">
            <div class="mc-container">
                <div class="flex items-end justify-between border-b-2 border-slate-100 pb-3 mb-6">
                    <div>
                        <h2 class="text-base sm:text-lg md:text-xl font-extrabold text-brand-primary uppercase">
                            TIN TỨC &amp; KINH NGHIỆM CHUYỂN NHÀ
                        </h2>
                        <p class="text-xs sm:text-sm text-slate-500 mt-0.5">
                            Chia sẻ mẹo đóng gói, chọn xe tải và hình ảnh vận chuyển thực tế của Vận Tải Minh Châu
                        </p>
                    </div>
                </div>

                <div id="newsGrid" class="grid grid-cols-1 md:grid-cols-3 gap-5">
                    <!-- Render 3 bài viết cùng 3 ảnh Google Drive thực tế từ yêu cầu -->
                </div>
            </div>
        </section>

        <!-- UX BUILDER SECTION 7: GOOGLE MAP & FANPAGE FACEBOOK RA NGOÀI TRANG CHỦ -->
        <section id="lien-he" class="py-8 md:py-12 bg-slate-50 border-t border-slate-200">
            <div class="mc-container">
                <div class="text-center max-w-2xl mx-auto mb-6">
                    <h2 class="text-base sm:text-lg md:text-xl font-extrabold text-brand-primary uppercase">
                        BẢN ĐỒ GOOGLE MAP &amp; FANPAGE CHÍNH THỨC
                    </h2>
                    <p class="text-xs sm:text-sm text-slate-600 mt-1">
                        Vận Tải Minh Châu phục vụ khắp thành phố Đà Nẵng • Hotline: 0932.598.681
                    </p>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 items-stretch">
                    <!-- CỘT 1: BẢN ĐỒ GOOGLE MAP ĐÀ NẴNG -->
                    <div class="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
                        <div class="px-4 py-3 border-b border-slate-100 flex items-center justify-between gap-2">
                            <div class="flex items-center gap-2">
                                <i class="fa-solid fa-location-dot text-brand-accent"></i>
                                <h3 class="text-xs sm:text-sm font-bold text-brand-primary uppercase">Bản đồ khu vực hoạt động - Đà Nẵng</h3>
                            </div>
                            <a href="https://maps.google.com/?q=Đà+Nẵng,+Việt+Nam" target="_blank" rel="noopener"
                                class="text-[11px] font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">
                                Mở bản đồ lớn <i class="fa-solid fa-arrow-up-right-from-square ml-0.5"></i>
                            </a>
                        </div>
                        <div class="w-full flex-1 min-h-[280px] sm:min-h-[340px] bg-slate-100">
                            <iframe
                                title="Bản đồ Vận Tải Minh Châu Đà Nẵng"
                                src="https://maps.google.com/maps?q=%C4%90%C3%A0%20N%E1%BA%B5ng,%20Vi%E1%BB%87t%20Nam&t=&z=12&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full min-h-[280px] sm:min-h-[340px] border-0"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade">
                            </iframe>
                        </div>
                    </div>

                    <!-- CỘT 2: FANPAGE FACEBOOK VẬN TẢI MINH CHÂU -->
                    <div class="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
                        <div class="px-4 py-3 border-b border-slate-100 flex items-center justify-between gap-2">
                            <div class="flex items-center gap-2">
                                <i class="fa-brands fa-facebook text-[#1877F2]"></i>
                                <h3 class="text-xs sm:text-sm font-bold text-brand-primary uppercase">Fanpage Facebook Vận Tải Minh Châu</h3>
                            </div>
                            <a href="https://www.facebook.com/profile.php?id=100063980807878" target="_blank" rel="noopener"
                                class="text-[11px] font-semibold text-[#1877F2] hover:underline whitespace-nowrap">
                                Theo dõi trang <i class="fa-solid fa-arrow-up-right-from-square ml-0.5"></i>
                            </a>
                        </div>

                        <div class="p-4 flex-1 flex flex-col justify-between gap-4">
                            <!-- Thẻ nhận diện Fanpage hiển thị rõ ràng kể cả khi trình duyệt chặn iframe Facebook -->
                            <div class="rounded-lg border border-slate-200 bg-slate-50 p-4 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-3">
                                <div class="flex items-center gap-3">
                                    <img
                                        src="https://lh3.googleusercontent.com/d/1BE9JZFWeW5dvX8mbo-jYN2RLMMeqPMbt=w200"
                                        alt="Avatar Fanpage Vận Tải Minh Châu"
                                        onerror="handleDriveImgError(this, '1BE9JZFWeW5dvX8mbo-jYN2RLMMeqPMbt', 'MC')"
                                        class="w-14 h-14 rounded-full border-2 border-[#1877F2] bg-white object-contain p-0.5 flex-shrink-0"
                                    >
                                    <div>
                                        <p class="text-sm font-extrabold text-slate-900">Vận Tải Minh Châu - Đà Nẵng</p>
                                        <p class="text-xs text-slate-600">Chuyển nhà, chuyển trọ trọn gói • Thuê xe tải chở đồ 24/7</p>
                                        <p class="text-xs text-brand-primary font-semibold mt-0.5">Hotline: 0932.598.681</p>
                                    </div>
                                </div>
                                <a href="https://www.facebook.com/profile.php?id=100063980807878" target="_blank" rel="noopener"
                                    class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-lg bg-[#1877F2] hover:bg-[#1465D1] text-white text-xs font-bold whitespace-nowrap transition">
                                    <i class="fa-brands fa-facebook-f"></i>
                                    <span>Vào Fanpage</span>
                                </a>
                            </div>

                            <!-- Nhúng Facebook Page Plugin chính thức -->
                            <div class="w-full overflow-hidden rounded-lg border border-slate-100 bg-white flex justify-center">
                                <iframe
                                    title="Fanpage Facebook Vận Tải Minh Châu"
                                    src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D100063980807878&tabs=timeline&width=500&height=230&small_header=true&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                    width="500"
                                    height="230"
                                    style="border:none;overflow:hidden;max-width:100%;"
                                    scrolling="no"
                                    frameborder="0"
                                    allowfullscreen="true"
                                    allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share">
                                </iframe>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
    <footer class="bg-brand-dark text-slate-200 pt-10 pb-20 md:pb-10">
        <div class="mc-container">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 pb-8 border-b border-white/10">
                <!-- Cột 1: Giới thiệu -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2.5">
                        <img src="https://lh3.googleusercontent.com/d/1BE9JZFWeW5dvX8mbo-jYN2RLMMeqPMbt=w300"
                            alt="Logo Vận Tải Minh Châu"
                            onerror="handleDriveImgError(this, '1BE9JZFWeW5dvX8mbo-jYN2RLMMeqPMbt', 'MINH CHAU')"
                            class="h-10 w-auto bg-white rounded px-1.5 py-0.5 object-contain">
                        <div>
                            <p class="text-sm font-extrabold text-white uppercase">Vận Tải Minh Châu</p>
                            <p class="text-[11px] text-amber-300">vantaiminhchau.com</p>
                        </div>
                    </div>
                    <p class="text-xs text-slate-300 leading-relaxed">
                        Đơn vị cung cấp dịch vụ thuê xe tải chở đồ, chuyển phòng trọ sinh viên giá rẻ, chuyển nhà chung cư và văn phòng uy tín hàng đầu tại Đà Nẵng.
                    </p>
                </div>

                <!-- Cột 2: Dịch vụ chính -->
                <div>
                    <h4 class="text-xs font-extrabold uppercase text-white tracking-wider mb-3">Dịch vụ chính</h4>
                    <ul class="space-y-2 text-xs text-slate-300">
                        <li><a href="#dich-vu" onclick="filterServices('thue-xe')" class="hover:text-amber-300 transition">Thuê xe tải chở đồ</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('chuyen-tro')" class="hover:text-amber-300 transition">Chuyển trọ trọn gói (A-Z)</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('sinh-vien')" class="hover:text-amber-300 transition">Chuyển phòng trọ sinh viên (Giá rẻ)</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('chuyen-nha')" class="hover:text-amber-300 transition">Chuyển nhà / Căn hộ chung cư</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('van-phong')" class="hover:text-amber-300 transition">Chuyển văn phòng nhỏ</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('boc-xep')" class="hover:text-amber-300 transition">Bốc xếp / Tháo lắp nội thất</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Hỗ trợ khách hàng -->
                <div>
                    <h4 class="text-xs font-extrabold uppercase text-white tracking-wider mb-3">Thông tin bảng giá</h4>
                    <ul class="space-y-2 text-xs text-slate-300">
                        <li><a href="#bang-gia" onclick="switchPriceTab('tab-tai-trong')" class="hover:text-amber-300 transition">Bảng giá xe 500kg, 1 tấn, 1.5 tấn, 2 tấn</a></li>
                        <li><a href="#bang-gia" onclick="switchPriceTab('tab-chuyen-tro')" class="hover:text-amber-300 transition">Bảng giá gói chuyển trọ trọn gói</a></li>
                        <li><a href="#bang-gia" onclick="switchPriceTab('tab-phu-phi')" class="hover:text-amber-300 transition">Phụ phí chờ, đi tỉnh, bưng bê lên lầu</a></li>
                        <li><a href="#quy-trinh" class="hover:text-amber-300 transition">Quy trình đặt xe &amp; vận chuyển</a></li>
                        <li><a href="#tin-tuc" class="hover:text-amber-300 transition">Tin tức &amp; Kinh nghiệm chuyển nhà</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Liên hệ -->
                <div>
                    <h4 class="text-xs font-extrabold uppercase text-white tracking-wider mb-3">Thông tin liên hệ</h4>
                    <ul class="space-y-2.5 text-xs text-slate-300">
                        <li class="flex items-start gap-2">
                            <i class="fa-solid fa-location-dot text-brand-accent mt-0.5"></i>
                            <span>Địa chỉ: Thành phố Đà Nẵng</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-phone text-brand-accent"></i>
                            <a href="tel:0932598681" class="font-bold text-amber-300 hover:underline">0932.598.681</a>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-globe text-brand-accent"></i>
                            <span>Website: vantaiminhchau.com</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-brands fa-facebook text-brand-accent"></i>
                            <a href="https://www.facebook.com/profile.php?id=100063980807878" target="_blank" rel="noopener" class="hover:text-amber-300 transition">
                                Fanpage Vận Tải Minh Châu
                            </a>
                        </li>
                    </ul>
                </div>
            </div>

            <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] text-slate-400">
                <p>© 2026 Vận Tải Minh Châu (vantaiminhchau.com) - Đà Nẵng. Bảo lưu mọi quyền.</p>
                <p>Phục vụ vận chuyển 24/7 kể cả ngày lễ &amp; Chủ Nhật.</p>
            </div>
        </div>
    </footer>

    <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE) ==================== -->
    <!-- Tương thích gọn đẹp trên cả máy tính và điện thoại, không che nội dung, không tràn viền -->
    <div class="fixed bottom-4 right-3 sm:bottom-5 sm:right-5 z-40 flex flex-col items-end gap-2.5">
        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/profile.php?id=100063980807878" target="_blank" rel="noopener" aria-label="Nhắn tin Facebook Vận Tải Minh Châu"
            class="flex items-center gap-2 bg-[#1877F2] hover:bg-[#1465D1] text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2 transition">
            <i class="fa-brands fa-facebook-messenger text-lg sm:text-base w-5 h-5 flex items-center justify-center"></i>
            <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Facebook</span>
        </a>

        <!-- Nút Zalo -->
        <a href="https://zalo.me/0932598681" target="_blank" rel="noopener" aria-label="Chat Zalo 0932.598.681"
            class="flex items-center gap-2 bg-[#0068FF] hover:bg-[#0054CC] text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2 transition">
            <span class="w-5 h-5 rounded-full bg-white text-[#0068FF] font-extrabold text-[10px] flex items-center justify-center leading-none">Zalo</span>
            <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Chat Zalo</span>
        </a>

        <!-- Nút Hotline -->
        <a href="tel:0932598681" aria-label="Gọi Hotline 0932.598.681"
            class="hotline-pulse flex items-center gap-2 bg-brand-accent hover:bg-brand-accentDark text-white rounded-full shadow-xl p-2.5 sm:px-4 sm:py-2.5 transition">
            <i class="fa-solid fa-phone-volume text-base w-5 h-5 flex items-center justify-center"></i>
            <span class="text-xs font-extrabold whitespace-nowrap">0932.598.681</span>
        </a>
    </div>

    <!-- ==================== NGĂN KÉO GIỎ ĐẶT DỊCH VỤ (FLATSOME CART DRAWER) ==================== -->
    <div id="cartBackdrop" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
    <aside id="cartDrawer"
        class="fixed top-0 right-0 bottom-0 w-[90%] max-w-[380px] bg-white z-50 shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
        <div class="px-4 py-3.5 bg-brand-primary text-white flex items-center justify-between">
            <h3 class="text-sm font-bold uppercase flex items-center gap-2">
                <i class="fa-solid fa-cart-shopping"></i>
                <span>Giỏ dịch vụ đã chọn</span>
            </h3>
            <button id="closeCartBtn" type="button" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-full hover:bg-white/15 flex items-center justify-center">
                <i class="fa-solid fa-xmark text-lg"></i>
            </button>
        </div>

        <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3">
            <!-- Danh sách dịch vụ trong giỏ -->
        </div>

        <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-semibold text-slate-600">Tạm tính ước lượng:</span>
                <span id="cartTotalText" class="font-extrabold text-brand-sale text-base">0đ</span>
            </div>
            <button type="button" onclick="proceedCartToQuote()"
                class="w-full py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentDark text-white text-xs sm:text-sm font-bold uppercase transition">
                Gửi yêu cầu đặt xe ngay
            </button>
        </div>
    </aside>

    <!-- ==================== MODAL XEM CHI TIẾT DỊCH VỤ / BÀI VIẾT ==================== -->
    <div id="detailModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/60 p-3 sm:p-5">
        <div class="bg-white rounded-xl max-w-xl w-full max-h-[88vh] overflow-y-auto shadow-2xl">
            <div class="sticky top-0 bg-white px-4 py-3 border-b border-slate-200 flex items-center justify-between z-10">
                <h3 id="modalTitle" class="text-sm sm:text-base font-extrabold text-brand-primary pr-3">Chi tiết</h3>
                <button type="button" onclick="closeDetailModal()" aria-label="Đóng" class="w-8 h-8 rounded-full hover:bg-slate-100 flex items-center justify-center text-slate-600">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div id="modalBody" class="p-4 sm:p-5"></div>
        </div>
    </div>

    <!-- ==================== TOAST THÔNG BÁO NHẸ (KHÔNG DÙNG ALERT) ==================== -->
    <div id="mcToast"
        class="fixed top-20 right-4 z-50 hidden bg-brand-dark text-white text-xs sm:text-sm font-medium px-4 py-2.5 rounded-lg shadow-xl border border-white/15">
    </div>

    <!-- ==================== JAVASCRIPT XỬ LÝ TƯƠNG TÁC ==================== -->
    <script>
        /**
         * Hàm dự phòng khi tải ảnh từ Google Drive:
         * Thử lần lượt lh3 -> thumbnail -> uc -> ảnh placeholder để luôn hiển thị đẹp.
         */
        function handleDriveImgError(img, fileId, fallbackText) {
            if (!img.dataset.triedThumb) {
                img.dataset.triedThumb = "1";
                img.src = "https://drive.google.com/thumbnail?id=" + fileId + "&sz=w1000";
            } else if (!img.dataset.triedUc) {
                img.dataset.triedUc = "1";
                img.src = "https://drive.google.com/uc?export=view&id=" + fileId;
            } else {
                img.onerror = null;
                img.src = "https://placehold.co/600x450/0B3B78/FFFFFF?text=" + encodeURIComponent(fallbackText);
            }
        }

        /**
         * Dữ liệu 6 dịch vụ chính kèm ảnh thực tế Google Drive & giá khuyến mãi chuẩn Flatsome
         */
        const SERVICES = [
            {
                id: 'svc-1',
                category: 'thue-xe',
                categoryLabel: 'XE TẢI CHỞ ĐỒ',
                name: 'Thuê xe tải chở đồ (500kg - 2 tấn)',
                driveId: '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I',
                originalPrice: 250000,
                salePrice: 200000,
                discount: 20,
                unit: '/ chuyến nội thành',
                summary: 'Đa dạng tải trọng xe tải 500kg, 1 tấn, 1.5 tấn, 2 tấn thùng kín sạch sẽ, chạy linh hoạt mọi tuyến đường Đà Nẵng.',
                highlights: [
                    'Xe tải đời mới, thùng kín chống mưa nắng tuyệt đối',
                    'Tài xế rành đường Đà Nẵng, hỗ trợ xếp dỡ đồ lên xe',
                    'Phục vụ 24/7 kể cả buổi tối và cuối tuần'
                ]
            },
            {
                id: 'svc-2',
                category: 'chuyen-tro',
                categoryLabel: 'CHUYỂN TRỌ A-Z',
                name: 'Chuyển trọ trọn gói (A-Z)',
                driveId: '1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0',
                originalPrice: 650000,
                salePrice: 550000,
                discount: 15,
                unit: '/ gói trọn bộ',
                summary: 'Lo trọn từ khâu đóng gói, bốc xếp, vận chuyển đến sắp xếp tại phòng mới. Khách hàng không cần tốn công khuân vác.',
                highlights: [
                    'Bao gồm xe tải phù hợp và đội ngũ 2 nhân viên bốc xếp',
                    'Hỗ trợ bọc màng PE chống trầy xước tủ lạnh, máy giặt',
                    'Báo giá 1 lần trọn gói, cam kết không phát sinh'
                ]
            },
            {
                id: 'svc-3',
                category: 'sinh-vien',
                categoryLabel: 'ƯU ĐÃI SINH VIÊN',
                name: 'Chuyển phòng trọ sinh viên (Giá rẻ)',
                driveId: '1wVJURAIBSqDqaTltm5w27VGSk_c0__Zt',
                originalPrice: 380000,
                salePrice: 290000,
                discount: 24,
                unit: '/ chuyến giá sinh viên',
                summary: 'Gói chuyển trọ siêu tiết kiệm dành riêng cho sinh viên các trường đại học, cao đẳng trên địa bàn Đà Nẵng.',
                highlights: [
                    'Xe tải 500kg - 1 tấn vào tận kiệt, hẻm khu trọ sinh viên',
                    'Hỗ trợ chở kèm xe máy, bàn học, quạt, kệ sách',
                    'Giảm giá thêm khi rủ bạn cùng chuyển hoặc đặt lịch sớm'
                ]
            },
            {
                id: 'svc-4',
                category: 'chuyen-nha',
                categoryLabel: 'CHUYỂN NHÀ & CHUNG CƯ',
                name: 'Chuyển nhà / Căn hộ chung cư',
                driveId: '1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n',
                originalPrice: 1400000,
                salePrice: 1150000,
                discount: 18,
                unit: '/ gói gia đình',
                summary: 'Quy trình chuyển nhà nguyên căn, căn hộ chung cư chuyên nghiệp, đảm bảo an toàn tuyệt đối cho đồ điện tử và nội thất.',
                highlights: [
                    'Cung cấp thùng carton, băng keo, xốp nổ bọc đồ dễ vỡ',
                    'Tháo lắp giường, tủ quần áo, bàn ăn đúng kỹ thuật',
                    'Phối hợp thủ tục đăng ký thang máy chuyển đồ tại chung cư'
                ]
            },
            {
                id: 'svc-5',
                category: 'van-phong',
                categoryLabel: 'CHUYỂN VĂN PHÒNG',
                name: 'Chuyển văn phòng nhỏ',
                driveId: '14bYOmXe7wOl4GHeUJvYHZzbIewwdfkeN',
                originalPrice: 1800000,
                salePrice: 1500000,
                discount: 17,
                unit: '/ gói văn phòng',
                summary: 'Chuyển văn phòng công ty nhỏ, cửa hàng, showroom nhanh gọn ngoài giờ hành chính hoặc cuối tuần không gián đoạn công việc.',
                highlights: [
                    'Phân loại hồ sơ, chứng từ, máy tính và thiết bị văn phòng gọn gàng',
                    'Tháo lắp bàn ghế, vách ngăn, kệ trưng bày chuyên nghiệp',
                    'Hỗ trợ xuất biên nhận, hợp đồng vận chuyển rõ ràng'
                ]
            },
            {
                id: 'svc-6',
                category: 'boc-xep',
                categoryLabel: 'BỐC XẾP & THÁO LẮP',
                name: 'Dịch vụ bốc xếp / Tháo lắp nội thất',
                driveId: '1WmhFO-N9owwlmwGlJu7yyVgqdJyw8k3D',
                originalPrice: 350000,
                salePrice: 280000,
                discount: 20,
                unit: '/ nhân công',
                summary: 'Cung cấp nhân công bốc xếp hàng hóa khỏe mạnh, nhiệt tình và thợ tháo lắp giường tủ, bàn ghế tận nhà tại Đà Nẵng.',
                highlights: [
                    'Nhân công kinh nghiệm, cẩn thận khi khiêng vác cầu thang bộ',
                    'Đầy đủ dụng cụ máy khoan, tua vít tháo lắp nội thất gỗ công nghiệp',
                    'Nhận bốc xếp theo giờ, theo chuyến hoặc theo khối lượng hàng'
                ]
            }
        ];

        /**
         * Dữ liệu 3 bài viết tin tức kèm 3 ảnh Google Drive thực tế
         */
        const NEWS_ARTICLES = [
            {
                id: 'news-1',
                driveId: '1jYpAHLvOQwCXmjZDAGpvbT0TvMxIvr76',
                date: '28/12/2026',
                category: 'Kinh nghiệm chuyển trọ',
                title: 'Kinh nghiệm chuyển phòng trọ sinh viên Đà Nẵng tiết kiệm, không thất lạc đồ',
                excerpt: 'Hướng dẫn cách phân loại quần áo, sách vở, đồ dùng bếp gọn gàng và chọn khung giờ đặt xe tải giá tốt nhất.',
                content: 'Khi chuẩn bị chuyển phòng trọ tại Đà Nẵng, bạn nên bắt đầu gom đồ trước 2 ngày. Hãy phân loại riêng đồ dễ vỡ, giấy tờ quan trọng và quần áo vào từng thùng carton có dán nhãn rõ ràng. Với tủ lạnh, cần rút điện trước ít nhất 4 tiếng để xả đá hoàn toàn. Liên hệ Vận Tải Minh Châu qua số 0932.598.681 để được tư vấn xe tải 500kg hoặc 1 tấn vừa vặn với kiệt hẻm, giúp tiết kiệm tối đa chi phí.'
            },
            {
                id: 'news-2',
                driveId: '1ZxESJj2puuNI7S6QaaI9rb2q1Pep5d_0',
                date: '22/12/2026',
                category: 'Tư vấn chọn xe',
                title: 'Cách chọn xe tải 500kg, 1 tấn, 1.5 tấn hay 2 tấn phù hợp khối lượng đồ đạc',
                excerpt: 'Chọn đúng tải trọng xe giúp bạn chỉ cần đi 1 chuyến duy nhất, vừa tiết kiệm tiền cước vừa đảm bảo đồ không bị chèn ép.',
                content: 'Xe tải 500kg phù hợp cho phòng trọ sinh viên ít đồ (1 tủ nhựa, quạt, nệm, vài thùng đồ). Xe tải 1 tấn chứa tốt đồ của phòng trọ đầy đủ tủ lạnh, máy giặt và xe máy. Với căn hộ chung cư 1-2 phòng ngủ hoặc nhà gia đình có giường, tủ gỗ, sofa thì xe tải 1.5 tấn đến 2 tấn là lựa chọn tối ưu nhất để xếp gọn trong 1 chuyến.'
            },
            {
                id: 'news-3',
                driveId: '1ZE7jS4g09LBQeNh3lzlClqg_kW9xxaHt',
                date: '15/12/2026',
                category: 'Đóng gói an toàn',
                title: 'Quy trình bọc lót đồ điện lạnh và tháo lắp nội thất an toàn từ A đến Z',
                excerpt: 'Đội ngũ bốc xếp Vận Tải Minh Châu sử dụng màng PE, chăn mền dày và dụng cụ chuyên dụng bảo vệ tài sản của bạn.',
                content: 'Các thiết bị như tủ lạnh, máy giặt, tivi và tủ gỗ công nghiệp rất dễ trầy xước nếu vận chuyển thiếu kinh nghiệm. Tại Vận Tải Minh Châu, nhân viên luôn tháo rời phụ kiện, bọc lót góc cạnh bằng bìa carton và quấn màng PE nhiều lớp trước khi đưa lên xe, sau đó chằng buộc cố định chắc chắn trên thùng xe để tránh va đập khi di chuyển.'
            }
        ];

        let cart = [];
        let currentFilter = 'all';
        let currentSearchQuery = '';
        let currentSlide = 0;
        let sliderInterval = null;

        function formatVND(amount) {
            return amount.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + 'đ';
        }

        function showToast(message) {
            const toast = document.getElementById('mcToast');
            toast.textContent = message;
            toast.classList.remove('hidden');
            clearTimeout(toast._timer);
            toast._timer = setTimeout(() => {
                toast.classList.add('hidden');
            }, 2600);
        }

        /* ==================== RENDER LƯỚI DỊCH VỤ CHUẨN FLATSOME ==================== */
        function renderServices() {
            const grid = document.getElementById('servicesGrid');
            const emptyBox = document.getElementById('noSearchResult');

            const filtered = SERVICES.filter(item => {
                let matchCat = currentFilter === 'all' || item.category === currentFilter;
                if (currentFilter === 'chuyen-tro') {
                    matchCat = item.category === 'chuyen-tro' || item.category === 'sinh-vien';
                } else if (currentFilter === 'chuyen-nha') {
                    matchCat = item.category === 'chuyen-nha' || item.category === 'van-phong';
                }
                const q = currentSearchQuery.trim().toLowerCase();
                const matchSearch = !q || item.name.toLowerCase().includes(q) || item.summary.toLowerCase().includes(q);
                return matchCat && matchSearch;
            });

            if (filtered.length === 0) {
                grid.innerHTML = '';
                emptyBox.classList.remove('hidden');
                return;
            }
            emptyBox.classList.add('hidden');

            grid.innerHTML = filtered.map(svc => `
                <article class="flatsome-card bg-white rounded-lg border border-slate-200/90 overflow-hidden flex flex-col justify-between">
                    <div>
                        <!-- Khung ảnh sản phẩm + Badge % giảm giá ở góc trái bên trên chuẩn Flatsome -->
                        <div class="relative aspect-[4/3] w-full bg-slate-100 overflow-hidden cursor-pointer" onclick="openServiceDetail('${svc.id}')">
                            <img
                                src="https://lh3.googleusercontent.com/d/${svc.driveId}=w800"
                                alt="${svc.name}"
                                loading="lazy"
                                onerror="handleDriveImgError(this, '${svc.driveId}', '${svc.name}')"
                                class="flatsome-img w-full h-full object-cover"
                            >
                            <!-- Nhãn % giảm giá góc trái bên trên kiểu Flatsome -->
                            <span class="absolute top-2 left-2 z-10 w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-brand-accent text-white text-[11px] sm:text-xs font-extrabold flex items-center justify-center shadow">
                                -${svc.discount}%
                            </span>
                        </div>

                        <!-- Nội dung tên sản phẩm chữ nhỏ chuẩn Flatsome (không tràn, không thiếu chữ) -->
                        <div class="p-2.5 sm:p-3.5">
                            <p class="text-[10px] font-semibold uppercase tracking-wide text-slate-400 mb-0.5">
                                ${svc.categoryLabel}
                            </p>
                            <h3 onclick="openServiceDetail('${svc.id}')"
                                class="text-[12px] sm:text-[13px] md:text-[14px] font-semibold text-slate-800 hover:text-brand-primary leading-snug cursor-pointer break-words">
                                ${svc.name}
                            </h3>

                            <!-- Giá gốc gạch ngang & giá giảm chuẩn Flatsome -->
                            <div class="mt-2 flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                                <span class="text-[11px] sm:text-xs text-slate-400 line-through">
                                    ${formatVND(svc.originalPrice)}
                                </span>
                                <span class="text-xs sm:text-sm font-extrabold text-brand-sale">
                                    ${formatVND(svc.salePrice)}
                                </span>
                            </div>
                            <p class="text-[10px] sm:text-[11px] text-slate-500 mt-0.5">${svc.unit}</p>
                        </div>
                    </div>

                    <!-- Nút hành động gọn đẹp trên cả mobile 2 cột và desktop -->
                    <div class="px-2.5 pb-2.5 sm:px-3.5 sm:pb-3.5 pt-1 flex items-center gap-1.5">
                        <button type="button" onclick="addToCart('${svc.id}')"
                            class="flex-1 py-1.5 sm:py-2 px-2 rounded bg-brand-primary hover:bg-brand-accent text-white text-[11px] sm:text-xs font-bold transition text-center">
                            Đặt dịch vụ
                        </button>
                        <button type="button" onclick="openServiceDetail('${svc.id}')" aria-label="Xem chi tiết ${svc.name}"
                            class="py-1.5 sm:py-2 px-2.5 rounded border border-slate-200 hover:border-brand-primary text-slate-600 hover:text-brand-primary text-[11px] sm:text-xs font-semibold transition">
                            Chi tiết
                        </button>
                    </div>
                </article>
            `).join('');
        }

        function filterServices(cat) {
            currentFilter = cat;
            document.querySelectorAll('.filter-btn').forEach(btn => {
                const isActive = btn.dataset.filter === cat ||
                    (cat === 'sinh-vien' && btn.dataset.filter === 'chuyen-tro') ||
                    (cat === 'van-phong' && btn.dataset.filter === 'chuyen-nha');
                if (isActive) {
                    btn.classList.remove('bg-slate-100', 'text-slate-700');
                    btn.classList.add('bg-brand-primary', 'text-white');
                } else {
                    btn.classList.remove('bg-brand-primary', 'text-white');
                    btn.classList.add('bg-slate-100', 'text-slate-700');
                }
            });
            renderServices();
        }

        function resetSearchAndFilter() {
            currentSearchQuery = '';
            const dInput = document.getElementById('desktopSearchInput');
            const mInput = document.getElementById('mobileSearchInput');
            if (dInput) dInput.value = '';
            if (mInput) mInput.value = '';
            filterServices('all');
        }

        /* ==================== RENDER 3 BÀI VIẾT TIN TỨC ==================== */
        function renderNews() {
            const container = document.getElementById('newsGrid');
            container.innerHTML = NEWS_ARTICLES.map(post => `
                <article onclick="openNewsDetail('${post.id}')"
                    class="flatsome-card bg-white rounded-xl border border-slate-200 overflow-hidden cursor-pointer flex flex-col">
                    <div class="aspect-[16/10] w-full bg-slate-100 overflow-hidden">
                        <img
                            src="https://lh3.googleusercontent.com/d/${post.driveId}=w900"
                            alt="${post.title}"
                            loading="lazy"
                            onerror="handleDriveImgError(this, '${post.driveId}', 'TIN TUC MINH CHAU')"
                            class="flatsome-img w-full h-full object-cover"
                        >
                    </div>
                    <div class="p-4 flex-1 flex flex-col justify-between">
                        <div>
                            <div class="flex items-center gap-2 text-[11px] text-slate-500 mb-1.5">
                                <span class="font-semibold text-brand-accent">${post.category}</span>
                                <span>•</span>
                                <span>${post.date}</span>
                            </div>
                            <h3 class="text-sm font-bold text-slate-900 hover:text-brand-primary leading-snug">
                                ${post.title}
                            </h3>
                            <p class="text-xs text-slate-600 mt-2 leading-relaxed">
                                ${post.excerpt}
                            </p>
                        </div>
                        <span class="inline-flex items-center gap-1 text-xs font-bold text-brand-primary mt-3">
                            Đọc tiếp <i class="fa-solid fa-arrow-right text-[10px]"></i>
                        </span>
                    </div>
                </article>
            `).join('');
        }

        /* ==================== BANNER SLIDER TỰ TRƯỢT SANG PHẢI 3 GIÂY ==================== */
        function updateSliderUI() {
            const track = document.getElementById('heroSliderTrack');
            track.style.transform = `translateX(-${currentSlide * 50}%)`;
            for (let i = 0; i < 2; i++) {
                const dot = document.getElementById('dot-' + i);
                if (i === currentSlide) {
                    dot.classList.remove('w-2', 'bg-white/50');
                    dot.classList.add('w-6', 'bg-brand-accent');
                } else {
                    dot.classList.remove('w-6', 'bg-brand-accent');
                    dot.classList.add('w-2', 'bg-white/50');
                }
            }
        }

        function nextSlide() {
            currentSlide = (currentSlide + 1) % 2;
            updateSliderUI();
        }

        function prevSlide() {
            currentSlide = (currentSlide - 1 + 2) % 2;
            updateSliderUI();
        }

        function goToSlide(index) {
            currentSlide = index;
            updateSliderUI();
            restartAutoSlide();
        }

        function restartAutoSlide() {
            clearInterval(sliderInterval);
            sliderInterval = setInterval(nextSlide, 3000);
        }

        /* ==================== CHUYỂN TAB BẢNG GIÁ ==================== */
        function switchPriceTab(tabId) {
            document.querySelectorAll('.price-tab-panel').forEach(p => p.classList.add('hidden'));
            const target = document.getElementById(tabId);
            if (target) target.classList.remove('hidden');

            document.querySelectorAll('.price-tab-btn').forEach(btn => {
                btn.classList.remove('bg-brand-primary', 'text-white', 'shadow-sm');
                btn.classList.add('bg-white', 'text-slate-700', 'border', 'border-slate-200');
            });
            const activeBtn = document.getElementById('btn-' + tabId);
            if (activeBtn) {
                activeBtn.classList.remove('bg-white', 'text-slate-700', 'border', 'border-slate-200');
                activeBtn.classList.add('bg-brand-primary', 'text-white', 'shadow-sm');
            }
        }

        /* ==================== ĐIỀN NHANH FORM BÁO GIÁ ==================== */
        function selectQuoteVehicle(vehicleName) {
            document.getElementById('qService').value = 'Thuê xe tải chở đồ';
            document.getElementById('qVehicle').value = vehicleName;
            document.getElementById('bao-gia-nhanh').scrollIntoView({ behavior: 'smooth' });
            showToast('Đã chọn ' + vehicleName + ' vào biểu mẫu báo giá');
        }

        function selectQuoteService(serviceName) {
            document.getElementById('qService').value = serviceName;
            document.getElementById('bao-gia-nhanh').scrollIntoView({ behavior: 'smooth' });
            showToast('Đã chọn gói "' + serviceName + '"');
        }

        /* ==================== GIỎ HÀNG ĐẶT DỊCH VỤ ==================== */
        function addToCart(serviceId) {
            const svc = SERVICES.find(s => s.id === serviceId);
            if (!svc) return;
            const existing = cart.find(c => c.id === serviceId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...svc, qty: 1 });
            }
            renderCart();
            showToast('Đã thêm "' + svc.name + '" vào giỏ đặt xe');
        }

        function updateCartQty(serviceId, delta) {
            const idx = cart.findIndex(c => c.id === serviceId);
            if (idx === -1) return;
            cart[idx].qty += delta;
            if (cart[idx].qty <= 0) cart.splice(idx, 1);
            renderCart();
        }

        function renderCart() {
            const badge = document.getElementById('cartCountBadge');
            const container = document.getElementById('cartItemsContainer');
            const totalEl = document.getElementById('cartTotalText');

            const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
            const totalPrice = cart.reduce((sum, item) => sum + (item.salePrice * item.qty), 0);

            badge.textContent = totalQty;
            totalEl.textContent = formatVND(totalPrice);

            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-12 text-slate-400">
                        <i class="fa-solid fa-truck text-3xl mb-2"></i>
                        <p class="text-xs">Chưa có dịch vụ nào được chọn.</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = cart.map(item => `
                <div class="flex items-center gap-3 p-2.5 rounded-lg border border-slate-200 bg-white">
                    <img src="https://lh3.googleusercontent.com/d/${item.driveId}=w200"
                        alt="${item.name}"
                        onerror="handleDriveImgError(this, '${item.driveId}', 'MC')"
                        class="w-14 h-12 rounded object-cover flex-shrink-0">
                    <div class="flex-1 min-w-0">
                        <p class="text-xs font-bold text-slate-800 leading-snug">${item.name}</p>
                        <p class="text-xs font-extrabold text-brand-sale mt-0.5">${formatVND(item.salePrice)}</p>
                    </div>
                    <div class="flex items-center gap-1">
                        <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded bg-slate-100 hover:bg-slate-200 text-xs font-bold">-</button>
                        <span class="w-5 text-center text-xs font-bold">${item.qty}</span>
                        <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded bg-slate-100 hover:bg-slate-200 text-xs font-bold">+</button>
                    </div>
                </div>
            `).join('');
        }

        function openCartDrawer() {
            document.getElementById('cartBackdrop').classList.remove('hidden');
            document.getElementById('cartDrawer').classList.remove('translate-x-full');
        }

        function closeCartDrawer() {
            document.getElementById('cartBackdrop').classList.add('hidden');
            document.getElementById('cartDrawer').classList.add('translate-x-full');
        }

        function proceedCartToQuote() {
            if (cart.length > 0) {
                const summary = cart.map(i => `${i.name} (x${i.qty})`).join(', ');
                document.getElementById('qNote').value = 'Dịch vụ đã chọn từ giỏ: ' + summary;
                document.getElementById('qService').value = cart[0].name.includes('Thuê xe tải') ? 'Thuê xe tải chở đồ' : cart[0].name;
            }
            closeCartDrawer();
            document.getElementById('bao-gia-nhanh').scrollIntoView({ behavior: 'smooth' });
            showToast('Vui lòng nhập SĐT để Minh Châu liên hệ xác nhận xe!');
        }

        /* ==================== MODAL CHI TIẾT DỊCH VỤ & BÀI VIẾT ==================== */
        function openServiceDetail(serviceId) {
            const svc = SERVICES.find(s => s.id === serviceId);
            if (!svc) return;
            document.getElementById('modalTitle').textContent = svc.name;
            document.getElementById('modalBody').innerHTML = `
                <div class="space-y-4">
                    <div class="relative aspect-[16/10] w-full rounded-lg overflow-hidden bg-slate-100">
                        <img src="https://lh3.googleusercontent.com/d/${svc.driveId}=w1000"
                            alt="${svc.name}"
                            onerror="handleDriveImgError(this, '${svc.driveId}', '${svc.name}')"
                            class="w-full h-full object-cover">
                        <span class="absolute top-3 left-3 px-2.5 py-1 rounded-full bg-brand-accent text-white text-xs font-extrabold">
                            Giảm ${svc.discount}%
                        </span>
                    </div>
                    <div class="flex items-baseline gap-2.5">
                        <span class="text-xl font-extrabold text-brand-sale">${formatVND(svc.salePrice)}</span>
                        <span class="text-sm text-slate-400 line-through">${formatVND(svc.originalPrice)}</span>
                        <span class="text-xs text-slate-500">${svc.unit}</span>
                    </div>
                    <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">${svc.summary}</p>
                    <ul class="space-y-1.5 text-xs sm:text-sm text-slate-700 bg-slate-50 p-3.5 rounded-lg border border-slate-200">
                        ${svc.highlights.map(h => `<li class="flex items-start gap-2"><i class="fa-solid fa-circle-check text-emerald-600 mt-0.5"></i><span>${h}</span></li>`).join('')}
                    </ul>
                    <div class="flex flex-wrap gap-2 pt-2">
                        <button type="button" onclick="addToCart('${svc.id}'); closeDetailModal();"
                            class="flex-1 py-2.5 px-4 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs sm:text-sm font-bold transition">
                            Thêm vào giỏ đặt xe
                        </button>
                        <a href="tel:0932598681"
                            class="py-2.5 px-4 rounded-lg bg-brand-accent hover:bg-brand-accentDark text-white text-xs sm:text-sm font-bold transition text-center">
                            Gọi 0932.598.681
                        </a>
                    </div>
                </div>
            `;
            const modal = document.getElementById('detailModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function openNewsDetail(newsId) {
            const post = NEWS_ARTICLES.find(n => n.id === newsId);
            if (!post) return;
            document.getElementById('modalTitle').textContent = post.category;
            document.getElementById('modalBody').innerHTML = `
                <div class="space-y-3.5">
                    <h4 class="text-base sm:text-lg font-extrabold text-slate-900 leading-snug">${post.title}</h4>
                    <p class="text-xs text-slate-500">Đăng ngày ${post.date} • Vận Tải Minh Châu Đà Nẵng</p>
                    <img src="https://lh3.googleusercontent.com/d/${post.driveId}=w1000"
                        alt="${post.title}"
                        onerror="handleDriveImgError(this, '${post.driveId}', 'TIN TUC')"
                        class="w-full rounded-lg object-cover aspect-[16/10]">
                    <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">${post.content}</p>
                    <div class="p-3 rounded-lg bg-brand-light text-brand-primary text-xs font-semibold flex items-center justify-between flex-wrap gap-2">
                        <span>Cần thuê xe tải hoặc chuyển trọ tại Đà Nẵng?</span>
                        <a href="tel:0932598681" class="px-3 py-1.5 rounded bg-brand-accent text-white font-bold">Gọi 0932.598.681</a>
                    </div>
                </div>
            `;
            const modal = document.getElementById('detailModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeDetailModal() {
            const modal = document.getElementById('detailModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        /* ==================== MENU MOBILE & DROPDOWN ==================== */
        function openMobileMenu() {
            const backdrop = document.getElementById('mobileDrawerBackdrop');
            const drawer = document.getElementById('mobileDrawer');
            backdrop.classList.remove('hidden');
            setTimeout(() => backdrop.classList.remove('opacity-0'), 10);
            drawer.classList.remove('-translate-x-full');
        }

        function openMobileMenuWith(accordionId) {
            openMobileMenu();
            const list = document.getElementById(accordionId);
            if (list && list.classList.contains('hidden')) {
                list.classList.remove('hidden');
            }
        }

        function closeMobileMenu() {
            const backdrop = document.getElementById('mobileDrawerBackdrop');
            const drawer = document.getElementById('mobileDrawer');
            backdrop.classList.add('opacity-0');
            drawer.classList.add('-translate-x-full');
            setTimeout(() => backdrop.classList.add('hidden'), 200);
        }

        function toggleMobileAccordion(id, btn) {
            const el = document.getElementById(id);
            const icon = btn.querySelector('i');
            if (!el) return;
            el.classList.toggle('hidden');
            if (icon) icon.classList.toggle('rotate-180');
        }

        function toggleDesktopDropdown(btn) {
            const parent = btn.closest('.nav-dropdown-parent');
            if (!parent) return;
            const isOpen = parent.classList.contains('open');
            document.querySelectorAll('.nav-dropdown-parent').forEach(p => p.classList.remove('open'));
            if (!isOpen) parent.classList.add('open');
        }

        /* ==================== KHỞI TẠO SỰ KIỆN KHI TẢI TRANG ==================== */
        window.onload = function () {
            renderServices();
            renderNews();
            renderCart();
            restartAutoSlide();

            // Tạm dừng banner khi rê chuột vào trên máy tính
            const bannerStage = document.getElementById('heroBannerStage');
            bannerStage.addEventListener('mouseenter', () => clearInterval(sliderInterval));
            bannerStage.addEventListener('mouseleave', restartAutoSlide);

            // Vuốt cảm ứng chuyển banner trên điện thoại
            let touchStartX = 0;
            bannerStage.addEventListener('touchstart', e => {
                touchStartX = e.changedTouches[0].screenX;
            }, { passive: true });
            bannerStage.addEventListener('touchend', e => {
                const diff = e.changedTouches[0].screenX - touchStartX;
                if (diff < -40) { nextSlide(); restartAutoSlide(); }
                else if (diff > 40) { prevSlide(); restartAutoSlide(); }
            }, { passive: true });

            // Nút mở / đóng menu mobile & giỏ hàng
            document.getElementById('mobileMenuBtn').addEventListener('click', openMobileMenu);
            document.getElementById('closeMobileMenuBtn').addEventListener('click', closeMobileMenu);
            document.getElementById('mobileDrawerBackdrop').addEventListener('click', closeMobileMenu);

            document.getElementById('openCartBtn').addEventListener('click', openCartDrawer);
            document.getElementById('closeCartBtn').addEventListener('click', closeCartDrawer);
            document.getElementById('cartBackdrop').addEventListener('click', closeCartDrawer);

            // Nút bật ô tìm kiếm mobile
            document.getElementById('mobileSearchToggle').addEventListener('click', () => {
                document.getElementById('mobileSearchBox').classList.toggle('hidden');
            });

            // Tìm kiếm dịch vụ
            function handleSearch(e, inputId) {
                e.preventDefault();
                currentSearchQuery = document.getElementById(inputId).value || '';
                renderServices();
                document.getElementById('dich-vu').scrollIntoView({ behavior: 'smooth' });
            }
            document.getElementById('desktopSearchForm').addEventListener('submit', e => handleSearch(e, 'desktopSearchInput'));
            document.getElementById('mobileSearchForm').addEventListener('submit', e => handleSearch(e, 'mobileSearchInput'));

            // Đóng modal khi bấm nền tối
            document.getElementById('detailModal').addEventListener('click', e => {
                if (e.target.id === 'detailModal') closeDetailModal();
            });

            // Đóng dropdown desktop khi click ra ngoài
            document.addEventListener('click', e => {
                if (!e.target.closest('.nav-dropdown-parent')) {
                    document.querySelectorAll('.nav-dropdown-parent').forEach(p => p.classList.remove('open'));
                }
            });

            // Xử lý gửi form yêu cầu & báo giá
            document.getElementById('quoteForm').addEventListener('submit', function (e) {
                e.preventDefault();
                const name = document.getElementById('qName').value.trim();
                const phone = document.getElementById('qPhone').value.trim();
                const service = document.getElementById('qService').value;
                const vehicle = document.getElementById('qVehicle').value;
                const feedback = document.getElementById('quoteFeedback');

                feedback.innerHTML = `<i class="fa-solid fa-circle-check mr-1.5"></i>Cảm ơn <strong>${name}</strong>! Yêu cầu <strong>${service} (${vehicle})</strong> của bạn đã được ghi nhận. Vận Tải Minh Châu sẽ gọi lại số <strong>${phone}</strong> để báo giá trong vài phút.`;
                feedback.classList.remove('hidden');
                this.reset();
                showToast('Đã gửi yêu cầu báo giá thành công!');
            });
        };
    </script>
</body>
</html>
