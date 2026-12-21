<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>Minh Trần Garden - Thiết Kế & Thi Công Cảnh Quan Cây Xanh Đà Nẵng</title>
  <meta name="description" content="Minh Trần Garden (minhtrangarden.com) - Chuyên thiết kế cảnh quan, thi công cây xanh, cung cấp cây công trình, thảm cỏ và bảo dưỡng định kỳ tại Đà Nẵng. Hotline: 0935.000.219." />

  <!-- Open Graph / Thumbnail khi chia sẻ link trang web (sử dụng Logo Minh Trần Garden) -->
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://minhtrangarden.com/" />
  <meta property="og:title" content="Minh Trần Garden - Thiết Kế & Thi Công Cảnh Quan Đà Nẵng" />
  <meta property="og:description" content="Thiết kế cảnh quan, thi công cây xanh, cung cấp cây công trình và chăm sóc sân vườn chuyên nghiệp tại Đà Nẵng. Hotline: 0935.000.219." />
  <meta property="og:image" content="https://drive.google.com/thumbnail?id=1QSXrQkXZcgYn8CysBCq0Za37DGtV63Te&sz=w1200" />
  <meta property="og:image:alt" content="Logo Minh Trần Garden" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1QSXrQkXZcgYn8CysBCq0Za37DGtV63Te&sz=w1200" />
  <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1QSXrQkXZcgYn8CysBCq0Za37DGtV63Te&sz=w256" />

  <!-- Font Inter chuẩn giao diện hiện đại & Flatsome -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            brand: {
              50: '#eef7f0',
              100: '#d6ecd9',
              200: '#b0d9b7',
              500: '#2e7d32',
              600: '#236627',
              700: '#1b511f',
              800: '#143f18',
              900: '#0d2c10',
            },
            accent: {
              500: '#c89b3c',
              600: '#b2852a',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Đảm bảo toàn bộ giao diện không bao giờ tràn viền hay lệch sang phải */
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
      color: #2b302b;
      background-color: #ffffff;
      scroll-behavior: smooth;
    }

    /* Chiều ngang giao diện trên máy tính bằng 98% màn hình, gọn gàng trên mobile */
    .flatsome-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 12px;
      padding-right: 12px;
    }
    @media (min-width: 1024px) {
      .flatsome-container {
        width: 98%;
        max-width: 98%;
        padding-left: 8px;
        padding-right: 8px;
      }
    }

    /* Tiêu đề Section chuẩn Flatsome UX Builder */
    .fl-section-title {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 14px;
      margin-bottom: 20px;
    }
    .fl-section-title::before,
    .fl-section-title::after {
      content: "";
      flex: 1;
      height: 1px;
      background-color: #dce6dd;
    }
    .fl-section-title h2 {
      font-size: 1.05rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: #1b511f;
      text-align: center;
      white-space: nowrap;
    }
    @media (min-width: 768px) {
      .fl-section-title h2 {
        font-size: 1.25rem;
      }
    }

    /* Dropdown Menu Flatsome mượt mà */
    .nav-dropdown {
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: all 0.2s ease;
      pointer-events: none;
    }
    .nav-item:hover > .nav-dropdown,
    .nav-item:focus-within > .nav-dropdown {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
      pointer-events: auto;
    }

    /* Nhãn % giảm giá chuẩn Flatsome góc trái bên trên sản phẩm */
    .fl-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      width: 38px;
      height: 38px;
      border-radius: 9999px;
      background-color: #236627;
      color: #ffffff;
      font-size: 11px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 10;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.16);
      line-height: 1;
    }
    @media (min-width: 768px) {
      .fl-sale-badge {
        width: 42px;
        height: 42px;
        font-size: 12px;
      }
    }

    /* Banner Slider chuyển động mượt */
    .hero-track {
      display: flex;
      transition: transform 0.55s cubic-bezier(0.25, 0.8, 0.25, 1);
      will-change: transform;
    }
    .hero-slide {
      flex: 0 0 100%;
      width: 100%;
      min-width: 100%;
    }

    /* Hiệu ứng nhẹ cho nút liên hệ nổi */
    @keyframes softPulse {
      0% { box-shadow: 0 0 0 0 rgba(35, 102, 39, 0.45); }
      70% { box-shadow: 0 0 0 10px rgba(35, 102, 39, 0); }
      100% { box-shadow: 0 0 0 0 rgba(35, 102, 39, 0); }
    }
    .pulse-ring {
      animation: softPulse 2.2s infinite;
    }

    /* Ẩn thanh cuộn phụ cho thanh tab trượt ngang trên mobile */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="bg-white text-gray-800 antialiased">

  <!-- ==================== HEADER CHUẨN FLATSOME (2 HÀNG) ==================== -->
  <!-- Hàng trên: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng (KHÔNG có nút Gọi ngay để không tràn viền) -->
  <!-- Hàng dưới: Danh mục viết liền trên 1 hàng chữ nhỏ gọn, không xuống dòng tên danh mục -->
  <header id="site-header" class="sticky top-0 z-40 bg-white shadow-sm border-b border-gray-100 w-full">
    <!-- HÀNG TRÊN: Logo, Tìm kiếm, Giỏ hàng -->
    <div class="flatsome-container py-2 md:py-2.5">
      <div class="flex items-center justify-between gap-2 md:gap-6">
        <!-- Nút mở menu trên điện thoại -->
        <button id="open-mobile-menu" type="button" aria-label="Mở danh mục"
          class="lg:hidden flex items-center justify-center w-10 h-10 rounded-lg border border-gray-200 text-brand-700 hover:bg-brand-50 active:scale-95 transition shrink-0">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>

        <!-- Logo chỉnh gọn nhỏ lại -->
        <a href="#trang-chu" class="flex items-center gap-2 shrink-0 min-w-0">
          <img
            src="https://drive.google.com/thumbnail?id=1QSXrQkXZcgYn8CysBCq0Za37DGtV63Te&sz=w400"
            alt="Logo Minh Trần Garden"
            onerror="handleImgFallback(this, '1QSXrQkXZcgYn8CysBCq0Za37DGtV63Te', 'MTG')"
            class="h-9 md:h-11 w-auto max-w-[130px] object-contain rounded-md"
          />
          <div class="leading-tight hidden sm:block">
            <span class="block text-sm md:text-base font-bold text-brand-700 tracking-tight whitespace-nowrap">MINH TRẦN GARDEN</span>
            <span class="block text-[10px] md:text-[11px] text-gray-500 whitespace-nowrap">minhtrangarden.com</span>
          </div>
        </a>

        <!-- Thanh tìm kiếm Desktop (Hàng trên) -->
        <div class="hidden lg:flex flex-1 max-w-xl mx-auto">
          <form id="desktop-search-form" class="relative w-full">
            <input
              id="desktop-search-input"
              type="text"
              placeholder="Tìm cây xanh, thảm cỏ, dịch vụ thiết kế cảnh quan..."
              class="w-full h-9 pl-4 pr-10 text-xs bg-gray-50 border border-gray-200 rounded-full focus:outline-none focus:border-brand-500 focus:bg-white transition"
            />
            <button type="submit" aria-label="Tìm kiếm"
              class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 rounded-full bg-brand-600 text-white flex items-center justify-center hover:bg-brand-700 transition">
              <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M17 11a6 6 0 11-12 0 6 6 0 0112 0z" />
              </svg>
            </button>
          </form>
        </div>

        <!-- Cụm Tìm kiếm (Mobile) & Giỏ hàng (Desktop + Mobile) -->
        <div class="flex items-center gap-1.5 sm:gap-2.5 shrink-0">
          <!-- Nút bật ô tìm kiếm trên điện thoại -->
          <button id="toggle-mobile-search" type="button" aria-label="Tìm kiếm"
            class="lg:hidden flex items-center justify-center w-9 h-9 rounded-full bg-gray-100 text-gray-700 hover:bg-brand-50 hover:text-brand-700 transition">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M17 11a6 6 0 11-12 0 6 6 0 0112 0z" />
            </svg>
          </button>

          <!-- Nút Giỏ hàng chuẩn Flatsome -->
          <button id="open-cart-btn" type="button" aria-label="Giỏ hàng"
            class="flex items-center gap-2 px-2.5 sm:px-3.5 h-9 rounded-full border border-brand-200 bg-brand-50/70 hover:bg-brand-600 hover:text-white text-brand-800 transition group">
            <span class="hidden sm:inline text-xs font-semibold whitespace-nowrap">Giỏ hàng</span>
            <span class="relative flex items-center justify-center">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-1.5 6h13M9 21a1 1 0 100-2 1 1 0 000 2zm8 0a1 1 0 100-2 1 1 0 000 2z" />
              </svg>
              <span id="cart-count-badge"
                class="ml-1 min-w-[18px] h-[18px] px-1 rounded-full bg-brand-600 group-hover:bg-white group-hover:text-brand-700 text-white text-[10px] font-bold flex items-center justify-center">0</span>
            </span>
          </button>
        </div>
      </div>

      <!-- Thanh tìm kiếm sổ xuống trên Mobile -->
      <div id="mobile-search-bar" class="hidden lg:hidden mt-2 pb-1">
        <form id="mobile-search-form" class="relative w-full">
          <input
            id="mobile-search-input"
            type="text"
            placeholder="Tìm cây công trình, thảm cỏ, dịch vụ..."
            class="w-full h-9 pl-3.5 pr-10 text-xs bg-gray-50 border border-gray-200 rounded-full focus:outline-none focus:border-brand-500"
          />
          <button type="submit" aria-label="Thực hiện tìm kiếm"
            class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 rounded-full bg-brand-600 text-white flex items-center justify-center">
            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M17 11a6 6 0 11-12 0 6 6 0 0112 0z" />
            </svg>
          </button>
        </form>
      </div>
    </div>

    <!-- HÀNG DƯỚI (DESKTOP): Thanh danh mục chữ nhỏ gọn, viết liền trên 1 hàng, không xuống dòng tên danh mục -->
    <nav aria-label="Danh mục chính" class="hidden lg:block bg-brand-700 text-white border-t border-brand-800/40">
      <div class="flatsome-container">
        <ul class="flex items-center justify-center flex-nowrap gap-x-1 xl:gap-x-3 py-0">
          <li class="shrink-0">
            <a href="#trang-chu" class="block px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-600 transition rounded-t-sm">
              Trang chủ
            </a>
          </li>
          <li class="shrink-0">
            <a href="#gioi-thieu" class="block px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-600 transition">
              Giới thiệu
            </a>
          </li>

          <!-- Dropdown Dịch vụ -->
          <li class="nav-item relative shrink-0">
            <a href="#dich-vu" class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-600 transition">
              <span>Dịch vụ</span>
              <svg class="w-3 h-3 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </a>
            <div class="nav-dropdown absolute left-0 top-full w-[640px] bg-white text-gray-800 shadow-xl rounded-b-xl border border-gray-100 p-4 grid grid-cols-2 gap-4 z-50">
              <div>
                <a href="#dich-vu" onclick="selectServiceGroup('thiet-ke')" class="block text-xs font-bold uppercase text-brand-700 pb-1.5 mb-1.5 border-b border-brand-100 hover:text-brand-500">
                  Thiết kế cảnh quan
                </a>
                <ul class="space-y-1 text-xs text-gray-600">
                  <li><a href="#dich-vu" onclick="selectServiceGroup('thiet-ke')" class="block py-1 hover:text-brand-600">• Sân vườn biệt thự, nhà phố</a></li>
                  <li><a href="#dich-vu" onclick="selectServiceGroup('thiet-ke')" class="block py-1 hover:text-brand-600">• Resort, khách sạn, quán cafe</a></li>
                  <li><a href="#dich-vu" onclick="selectServiceGroup('thiet-ke')" class="block py-1 hover:text-brand-600">• Khu công nghiệp, nhà máy, công viên, đô thị</a></li>
                </ul>

                <a href="#dich-vu" onclick="selectServiceGroup('cung-cap')" class="block text-xs font-bold uppercase text-brand-700 pt-3 pb-1.5 mb-1.5 border-b border-brand-100 hover:text-brand-500">
                  Cung cấp cây xanh & Vật tư
                </a>
                <ul class="space-y-1 text-xs text-gray-600">
                  <li><a href="#dich-vu" onclick="selectServiceGroup('cung-cap')" class="block py-1 hover:text-brand-600">• Cây công trình, cây bóng mát, cây ăn trái</a></li>
                  <li><a href="#dich-vu" onclick="selectServiceGroup('cung-cap')" class="block py-1 hover:text-brand-600">• Thảm cỏ (cỏ nhung nhật, cỏ lá gừng...)</a></li>
                </ul>
              </div>
              <div>
                <a href="#dich-vu" onclick="selectServiceGroup('thi-cong')" class="block text-xs font-bold uppercase text-brand-700 pb-1.5 mb-1.5 border-b border-brand-100 hover:text-brand-500">
                  Thi công cây xanh & Cảnh quan
                </a>
                <ul class="space-y-1 text-xs text-gray-600">
                  <li><a href="#dich-vu" onclick="selectServiceGroup('thi-cong')" class="block py-1 hover:text-brand-600">• Trồng cây xanh công trình, cây bóng mát</a></li>
                  <li><a href="#dich-vu" onclick="selectServiceGroup('thi-cong')" class="block py-1 hover:text-brand-600">• Thảm cỏ, mảng xanh văn phòng, vườn tường đứng</a></li>
                  <li><a href="#dich-vu" onclick="selectServiceGroup('thi-cong')" class="block py-1 hover:text-brand-600">• Tiểu cảnh sân vườn, hồ cá Koi, hòn non bộ</a></li>
                </ul>

                <a href="#dich-vu" onclick="selectServiceGroup('cham-soc')" class="block text-xs font-bold uppercase text-brand-700 pt-3 pb-1.5 mb-1.5 border-b border-brand-100 hover:text-brand-500">
                  Chăm sóc & Bảo dưỡng định kỳ
                </a>
                <ul class="space-y-1 text-xs text-gray-600">
                  <li><a href="#dich-vu" onclick="selectServiceGroup('cham-soc')" class="block py-1 hover:text-brand-600">• Cắt tỉa cây xanh, thảm cỏ, bón phân, phòng sâu bệnh</a></li>
                  <li><a href="#dich-vu" onclick="selectServiceGroup('cham-soc')" class="block py-1 hover:text-brand-600">• Cắt tỉa cây cao đô thị, xử lý cây ngã đổ</a></li>
                </ul>
              </div>
            </div>
          </li>

          <!-- Dropdown Dự án đã thi công -->
          <li class="nav-item relative shrink-0">
            <a href="#du-an" class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-600 transition">
              <span>Dự án đã thi công</span>
              <svg class="w-3 h-3 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </a>
            <div class="nav-dropdown absolute left-0 top-full w-64 bg-white text-gray-800 shadow-xl rounded-b-xl border border-gray-100 py-2 z-50">
              <a href="#du-an" class="block px-4 py-2 text-xs hover:bg-brand-50 hover:text-brand-700">Khu công nghiệp & Nhà máy</a>
              <a href="#du-an" class="block px-4 py-2 text-xs hover:bg-brand-50 hover:text-brand-700">Resort, Khách sạn & Nhà hàng</a>
              <a href="#du-an" class="block px-4 py-2 text-xs hover:bg-brand-50 hover:text-brand-700">Đô thị, Công viên & Đường phố</a>
              <a href="#du-an" class="block px-4 py-2 text-xs hover:bg-brand-50 hover:text-brand-700">Biệt thự & Sân vườn tư nhân</a>
            </div>
          </li>

          <!-- Dropdown Sản phẩm -->
          <li class="nav-item relative shrink-0">
            <a href="#san-pham" class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-600 transition">
              <span>Sản phẩm</span>
              <svg class="w-3 h-3 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </a>
            <div class="nav-dropdown absolute left-0 top-full w-64 bg-white text-gray-800 shadow-xl rounded-b-xl border border-gray-100 py-2 z-50">
              <a href="#san-pham" onclick="filterProducts('cay-bong-mat')" class="block px-4 py-2 text-xs hover:bg-brand-50 hover:text-brand-700">Cây bóng mát / Cây công trình</a>
              <a href="#san-pham" onclick="filterProducts('cay-bui')" class="block px-4 py-2 text-xs hover:bg-brand-50 hover:text-brand-700">Cây bụi / Cây trồng viền</a>
              <a href="#san-pham" onclick="filterProducts('cay-noi-that')" class="block px-4 py-2 text-xs hover:bg-brand-50 hover:text-brand-700">Cây nội thất / Cây văn phòng</a>
              <a href="#san-pham" onclick="filterProducts('co-cong-trinh')" class="block px-4 py-2 text-xs hover:bg-brand-50 hover:text-brand-700">Các loại cỏ công trình</a>
            </div>
          </li>

          <li class="shrink-0">
            <a href="#anh-thuc-te" class="block px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-600 transition">
              Ảnh thực tế
            </a>
          </li>
          <li class="shrink-0">
            <a href="#tin-tuc" class="block px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-600 transition">
              Tin tức
            </a>
          </li>
          <li class="shrink-0">
            <a href="#lien-he" class="block px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-600 transition">
              Liên hệ
            </a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- HÀNG DANH MỤC NHANH TRÊN ĐIỆN THOẠI (Gọn đẹp, trượt ngang 1 hàng mượt mà, không xuống dòng) -->
    <div class="lg:hidden bg-brand-700 text-white border-t border-brand-800/30">
      <div class="flex items-center overflow-x-auto no-scrollbar px-2 py-1.5 gap-1">
        <a href="#trang-chu" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded-md hover:bg-brand-600">Trang chủ</a>
        <a href="#gioi-thieu" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded-md hover:bg-brand-600">Giới thiệu</a>
        <a href="#dich-vu" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded-md hover:bg-brand-600">Dịch vụ</a>
        <a href="#du-an" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded-md hover:bg-brand-600">Dự án</a>
        <a href="#san-pham" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded-md hover:bg-brand-600">Sản phẩm</a>
        <a href="#tin-tuc" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded-md hover:bg-brand-600">Tin tức</a>
        <a href="#lien-he" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded-md hover:bg-brand-600">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- ==================== MENU DRAWER ĐIỆN THOẠI (CHỈNH GỌN VÀ ĐẸP) ==================== -->
  <div id="mobile-drawer-overlay" class="fixed inset-0 bg-black/50 z-50 hidden opacity-0 transition-opacity duration-200"></div>
  <aside id="mobile-drawer" class="fixed top-0 left-0 h-full w-[285px] max-w-[85vw] bg-white z-50 shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
    <div class="flex items-center justify-between px-4 py-3 border-b border-gray-100 bg-brand-50">
      <div class="flex items-center gap-2">
        <img src="https://drive.google.com/thumbnail?id=1QSXrQkXZcgYn8CysBCq0Za37DGtV63Te&sz=w300"
          alt="Minh Trần Garden"
          onerror="handleImgFallback(this, '1QSXrQkXZcgYn8CysBCq0Za37DGtV63Te', 'MTG')"
          class="h-8 w-auto object-contain rounded" />
        <span class="text-xs font-bold text-brand-800 uppercase">Minh Trần Garden</span>
      </div>
      <button id="close-mobile-menu" type="button" aria-label="Đóng menu"
        class="w-8 h-8 rounded-full bg-white text-gray-600 flex items-center justify-center shadow-sm">
        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>

    <div class="flex-1 overflow-y-auto px-3 py-3 text-sm divide-y divide-gray-100">
      <a href="#trang-chu" onclick="closeMobileMenu()" class="block py-2.5 px-2 font-semibold text-gray-800 hover:text-brand-700">Trang chủ</a>
      <a href="#gioi-thieu" onclick="closeMobileMenu()" class="block py-2.5 px-2 font-semibold text-gray-800 hover:text-brand-700">Giới thiệu</a>

      <!-- Accordion Dịch vụ -->
      <div class="py-1">
        <button type="button" onclick="toggleSubmenu('mob-sub-dv', this)" class="w-full flex items-center justify-between py-2 px-2 font-semibold text-gray-800">
          <span>Dịch vụ</span>
          <svg class="w-4 h-4 text-gray-400 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
        </button>
        <div id="mob-sub-dv" class="hidden pl-3 pb-2 space-y-1.5 text-xs text-gray-600">
          <a href="#dich-vu" onclick="selectServiceGroup('thiet-ke'); closeMobileMenu();" class="block py-1 text-brand-700 font-medium">• Thiết kế cảnh quan</a>
          <a href="#dich-vu" onclick="selectServiceGroup('thi-cong'); closeMobileMenu();" class="block py-1 text-brand-700 font-medium">• Thi công cây xanh & Cảnh quan</a>
          <a href="#dich-vu" onclick="selectServiceGroup('cung-cap'); closeMobileMenu();" class="block py-1 text-brand-700 font-medium">• Cung cấp cây xanh & Vật tư</a>
          <a href="#dich-vu" onclick="selectServiceGroup('cham-soc'); closeMobileMenu();" class="block py-1 text-brand-700 font-medium">• Chăm sóc & Bảo dưỡng định kỳ</a>
        </div>
      </div>

      <!-- Accordion Dự án -->
      <div class="py-1">
        <button type="button" onclick="toggleSubmenu('mob-sub-da', this)" class="w-full flex items-center justify-between py-2 px-2 font-semibold text-gray-800">
          <span>Dự án đã thi công</span>
          <svg class="w-4 h-4 text-gray-400 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
        </button>
        <div id="mob-sub-da" class="hidden pl-3 pb-2 space-y-1.5 text-xs text-gray-600">
          <a href="#du-an" onclick="closeMobileMenu()" class="block py-1">• Khu công nghiệp & Nhà máy</a>
          <a href="#du-an" onclick="closeMobileMenu()" class="block py-1">• Resort, Khách sạn & Nhà hàng</a>
          <a href="#du-an" onclick="closeMobileMenu()" class="block py-1">• Đô thị, Công viên & Đường phố</a>
          <a href="#du-an" onclick="closeMobileMenu()" class="block py-1">• Biệt thự & Sân vườn tư nhân</a>
        </div>
      </div>

      <!-- Accordion Sản phẩm -->
      <div class="py-1">
        <button type="button" onclick="toggleSubmenu('mob-sub-sp', this)" class="w-full flex items-center justify-between py-2 px-2 font-semibold text-gray-800">
          <span>Sản phẩm</span>
          <svg class="w-4 h-4 text-gray-400 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
        </button>
        <div id="mob-sub-sp" class="hidden pl-3 pb-2 space-y-1.5 text-xs text-gray-600">
          <a href="#san-pham" onclick="filterProducts('cay-bong-mat'); closeMobileMenu();" class="block py-1">• Cây bóng mát / Cây công trình</a>
          <a href="#san-pham" onclick="filterProducts('cay-bui'); closeMobileMenu();" class="block py-1">• Cây bụi / Cây trồng viền</a>
          <a href="#san-pham" onclick="filterProducts('cay-noi-that'); closeMobileMenu();" class="block py-1">• Cây nội thất / Cây văn phòng</a>
          <a href="#san-pham" onclick="filterProducts('co-cong-trinh'); closeMobileMenu();" class="block py-1">• Các loại cỏ công trình</a>
        </div>
      </div>

      <a href="#anh-thuc-te" onclick="closeMobileMenu()" class="block py-2.5 px-2 font-semibold text-gray-800 hover:text-brand-700">Ảnh thực tế</a>
      <a href="#tin-tuc" onclick="closeMobileMenu()" class="block py-2.5 px-2 font-semibold text-gray-800 hover:text-brand-700">Tin tức</a>
      <a href="#lien-he" onclick="closeMobileMenu()" class="block py-2.5 px-2 font-semibold text-gray-800 hover:text-brand-700">Liên hệ</a>
    </div>

    <div class="p-3 bg-gray-50 border-t border-gray-100 text-xs text-gray-600 space-y-1">
      <p class="font-semibold text-brand-700">Hotline: 0935.000.219</p>
      <p>Địa chỉ: TP. Đà Nẵng</p>
    </div>
  </aside>

  <!-- ==================== HERO BANNER SLIDER TỰ TRƯỢT 3 GIÂY ==================== -->
  <!-- Chữ cách xa viền an toàn (px-10 sm:px-14 md:px-20), không bao giờ tràn chữ hay thiếu chữ trên mobile & desktop -->
  <section id="trang-chu" class="w-full bg-brand-900">
    <div class="flatsome-container !px-0 lg:!px-2 py-0 lg:py-2.5">
      <div id="hero-slider" class="relative w-full overflow-hidden lg:rounded-xl shadow-md select-none bg-brand-900">
        <div id="hero-track" class="hero-track">

          <!-- Slide 1 -->
          <div class="hero-slide relative min-h-[270px] sm:min-h-[360px] md:min-h-[450px] lg:min-h-[500px] flex items-center">
            <img
              src="https://drive.google.com/thumbnail?id=1HaTwgdzklyf0F47_RAvxIWn_BDEByp1h&sz=w1600"
              alt="Thiết kế cảnh quan sân vườn biệt thự Minh Trần Garden"
              onerror="handleImgFallback(this, '1HaTwgdzklyf0F47_RAvxIWn_BDEByp1h', 'Minh Tran Garden')"
              class="absolute inset-0 w-full h-full object-cover object-center"
            />
            <div class="absolute inset-0 bg-gradient-to-r from-black/75 via-black/50 to-black/25"></div>
            <div class="relative z-10 w-full px-11 sm:px-16 md:px-20 py-8 sm:py-12">
              <div class="max-w-xl text-white">
                <p class="text-[11px] sm:text-xs md:text-sm font-medium uppercase tracking-widest text-brand-200 mb-2">
                  Minh Trần Garden • Đà Nẵng
                </p>
                <h1 class="text-lg sm:text-2xl md:text-4xl font-bold leading-snug mb-2.5 sm:mb-4">
                  Thiết Kế & Thi Công Cảnh Quan Sân Vườn Chuyên Nghiệp
                </h1>
                <p class="text-xs sm:text-sm md:text-base text-gray-100 leading-relaxed mb-4 sm:mb-6">
                  Kiến tạo không gian xanh đẳng cấp cho biệt thự, nhà phố, resort và khu công nghiệp tại Đà Nẵng & miền Trung.
                </p>
                <div class="flex flex-wrap items-center gap-2.5">
                  <a href="#bao-gia" class="px-4 sm:px-5 py-2 sm:py-2.5 rounded-full bg-brand-500 hover:bg-brand-600 text-white text-xs sm:text-sm font-semibold transition shadow">
                    Nhận báo giá ngay
                  </a>
                  <a href="#dich-vu" class="px-4 sm:px-5 py-2 sm:py-2.5 rounded-full bg-white/15 hover:bg-white/25 backdrop-blur-sm border border-white/40 text-white text-xs sm:text-sm font-semibold transition">
                    Xem dịch vụ
                  </a>
                </div>
              </div>
            </div>
          </div>

          <!-- Slide 2 -->
          <div class="hero-slide relative min-h-[270px] sm:min-h-[360px] md:min-h-[450px] lg:min-h-[500px] flex items-center">
            <img
              src="https://drive.google.com/thumbnail?id=1eR57PNJ625JjoPCW1MHrUv8EjS_vueSe&sz=w1600"
              alt="Thiết kế cảnh quan resort khách sạn quán cafe"
              onerror="handleImgFallback(this, '1eR57PNJ625JjoPCW1MHrUv8EjS_vueSe', 'Resort Landscape')"
              class="absolute inset-0 w-full h-full object-cover object-center"
            />
            <div class="absolute inset-0 bg-gradient-to-r from-black/75 via-black/50 to-black/25"></div>
            <div class="relative z-10 w-full px-11 sm:px-16 md:px-20 py-8 sm:py-12">
              <div class="max-w-xl text-white">
                <p class="text-[11px] sm:text-xs md:text-sm font-medium uppercase tracking-widest text-brand-200 mb-2">
                  Giải Pháp Mảng Xanh Toàn Diện
                </p>
                <h2 class="text-lg sm:text-2xl md:text-4xl font-bold leading-snug mb-2.5 sm:mb-4">
                  Cảnh Quan Resort, Khách Sạn & Khu Công Nghiệp
                </h2>
                <p class="text-xs sm:text-sm md:text-base text-gray-100 leading-relaxed mb-4 sm:mb-6">
                  Thi công trọn gói cây bóng mát, thảm cỏ, hồ cá Koi, vườn tường đứng với tiến độ chuẩn xác và thẩm mỹ bền vững.
                </p>
                <div class="flex flex-wrap items-center gap-2.5">
                  <a href="#du-an" class="px-4 sm:px-5 py-2 sm:py-2.5 rounded-full bg-brand-500 hover:bg-brand-600 text-white text-xs sm:text-sm font-semibold transition shadow">
                    Dự án đã thi công
                  </a>
                  <a href="#lien-he" class="px-4 sm:px-5 py-2 sm:py-2.5 rounded-full bg-white/15 hover:bg-white/25 backdrop-blur-sm border border-white/40 text-white text-xs sm:text-sm font-semibold transition">
                    Tư vấn trực tiếp
                  </a>
                </div>
              </div>
            </div>
          </div>

          <!-- Slide 3 -->
          <div class="hero-slide relative min-h-[270px] sm:min-h-[360px] md:min-h-[450px] lg:min-h-[500px] flex items-center">
            <img
              src="https://drive.google.com/thumbnail?id=13gMQDguqvdSB9jTrnzMYjrMWUsj7ErEc&sz=w1600"
              alt="Cung cấp cây công trình và chăm sóc bảo dưỡng cây xanh"
              onerror="handleImgFallback(this, '13gMQDguqvdSB9jTrnzMYjrMWUsj7ErEc', 'Cay Cong Trinh')"
              class="absolute inset-0 w-full h-full object-cover object-center"
            />
            <div class="absolute inset-0 bg-gradient-to-r from-black/75 via-black/50 to-black/25"></div>
            <div class="relative z-10 w-full px-11 sm:px-16 md:px-20 py-8 sm:py-12">
              <div class="max-w-xl text-white">
                <p class="text-[11px] sm:text-xs md:text-sm font-medium uppercase tracking-widest text-brand-200 mb-2">
                  Vườn Ươm Cây Xanh & Vật Tư
                </p>
                <h2 class="text-lg sm:text-2xl md:text-4xl font-bold leading-snug mb-2.5 sm:mb-4">
                  Cung Cấp Cây Công Trình, Thảm Cỏ & Bảo Dưỡng Định Kỳ
                </h2>
                <p class="text-xs sm:text-sm md:text-base text-gray-100 leading-relaxed mb-4 sm:mb-6">
                  Đa dạng chủng loại cây bóng mát, cây nội thất, cỏ Nhung Nhật, cỏ Lá Gừng với giá tận vườn và dịch vụ chăm sóc tận tâm.
                </p>
                <div class="flex flex-wrap items-center gap-2.5">
                  <a href="#san-pham" class="px-4 sm:px-5 py-2 sm:py-2.5 rounded-full bg-brand-500 hover:bg-brand-600 text-white text-xs sm:text-sm font-semibold transition shadow">
                    Xem sản phẩm
                  </a>
                  <a href="#bao-gia" class="px-4 sm:px-5 py-2 sm:py-2.5 rounded-full bg-white/15 hover:bg-white/25 backdrop-blur-sm border border-white/40 text-white text-xs sm:text-sm font-semibold transition">
                    Yêu cầu báo giá
                  </a>
                </div>
              </div>
            </div>
          </div>

        </div>

        <!-- Nút điều hướng trái / phải đặt sát mép gọn gàng -->
        <button id="hero-prev" type="button" aria-label="Banner trước"
          class="absolute left-2 sm:left-3 top-1/2 -translate-y-1/2 w-8 h-8 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-brand-600 text-white flex items-center justify-center transition z-20">
          <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
          </svg>
        </button>
        <button id="hero-next" type="button" aria-label="Banner tiếp theo"
          class="absolute right-2 sm:right-3 top-1/2 -translate-y-1/2 w-8 h-8 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-brand-600 text-white flex items-center justify-center transition z-20">
          <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
          </svg>
        </button>

        <!-- Chấm tròn chỉ báo slide -->
        <div id="hero-dots" class="absolute bottom-3 left-1/2 -translate-x-1/2 flex items-center gap-2 z-20">
          <button type="button" data-slide="0" aria-label="Slide 1" class="hero-dot w-6 h-2 rounded-full bg-white transition-all"></button>
          <button type="button" data-slide="1" aria-label="Slide 2" class="hero-dot w-2 h-2 rounded-full bg-white/50 transition-all"></button>
          <button type="button" data-slide="2" aria-label="Slide 3" class="hero-dot w-2 h-2 rounded-full bg-white/50 transition-all"></button>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== PHẦN 1: GIỚI THIỆU NGẮN GỌN ==================== -->
  <section id="gioi-thieu" class="py-8 md:py-12 bg-white">
    <div class="flatsome-container">
      <div class="fl-section-title">
        <h2>Giới thiệu Minh Trần Garden</h2>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center bg-brand-50/50 border border-brand-100 rounded-xl p-4 sm:p-6 md:p-8">
        <div class="lg:col-span-5">
          <div class="overflow-hidden rounded-xl shadow-sm aspect-[16/10] bg-gray-100">
            <img
              src="https://drive.google.com/thumbnail?id=1K6GHu8Vxa7c0qGTca-qNleMMqdGbeNk5&sz=w1000"
              alt="Minh Trần Garden Đà Nẵng"
              onerror="handleImgFallback(this, '1K6GHu8Vxa7c0qGTca-qNleMMqdGbeNk5', 'Minh Tran Garden')"
              class="w-full h-full object-cover"
            />
          </div>
        </div>
        <div class="lg:col-span-7 space-y-3">
          <h3 class="text-base sm:text-lg md:text-xl font-bold text-brand-800">
            Đơn Vị Thiết Kế, Thi Công & Cung Cấp Cây Xanh Cảnh Quan Uy Tín Tại Đà Nẵng
          </h3>
          <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">
            <strong>Minh Trần Garden</strong> (minhtrangarden.com) tự hào mang đến giải pháp cảnh quan toàn diện từ khâu tư vấn ý tưởng, thiết kế bản vẽ 3D đến thi công hoàn thiện và bảo dưỡng định kỳ. Chúng tôi phục vụ đa dạng công trình: sân vườn biệt thự, nhà phố, quán cafe, khách sạn, resort, khu công nghiệp và công viên đô thị.
          </p>
          <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">
            Với nguồn cây công trình, cây bóng mát, cây bụi và thảm cỏ chất lượng trực tiếp từ vườn ươm cùng đội ngũ kỹ thuật viên giàu kinh nghiệm tại Đà Nẵng, Minh Trần Garden cam kết tiến độ nhanh chóng, chi phí tối ưu và bảo hành cây xanh chu đáo.
          </p>
          <div class="grid grid-cols-3 gap-2.5 pt-2">
            <div class="bg-white rounded-lg p-3 text-center border border-brand-100">
              <div class="text-base sm:text-xl font-bold text-brand-700">10+</div>
              <div class="text-[11px] sm:text-xs text-gray-500">Năm kinh nghiệm</div>
            </div>
            <div class="bg-white rounded-lg p-3 text-center border border-brand-100">
              <div class="text-base sm:text-xl font-bold text-brand-700">500+</div>
              <div class="text-[11px] sm:text-xs text-gray-500">Công trình thực tế</div>
            </div>
            <div class="bg-white rounded-lg p-3 text-center border border-brand-100">
              <div class="text-base sm:text-xl font-bold text-brand-700">100%</div>
              <div class="text-[11px] sm:text-xs text-gray-500">Bảo hành cây trồng</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== PHẦN 2: DỊCH VỤ (4 NHÓM CHÍNH, ĐẦY ĐỦ 10 HẠNG MỤC) ==================== -->
  <section id="dich-vu" class="py-8 md:py-12 bg-[#f7faf7]">
    <div class="flatsome-container">
      <div class="fl-section-title">
        <h2>Dịch vụ của chúng tôi</h2>
      </div>

      <!-- Bộ lọc nhóm dịch vụ gọn gàng trên 1 hàng trượt ngang mobile / căn giữa desktop -->
      <div id="service-tabs" class="flex items-center justify-start md:justify-center overflow-x-auto no-scrollbar gap-2 mb-6 pb-1">
        <button type="button" data-group="all" onclick="selectServiceGroup('all')"
          class="service-tab shrink-0 px-3.5 py-1.5 rounded-full text-xs font-semibold border transition bg-brand-700 text-white border-brand-700">
          Tất cả dịch vụ
        </button>
        <button type="button" data-group="thiet-ke" onclick="selectServiceGroup('thiet-ke')"
          class="service-tab shrink-0 px-3.5 py-1.5 rounded-full text-xs font-semibold border transition bg-white text-gray-700 border-gray-200 hover:border-brand-500">
          Thiết kế cảnh quan
        </button>
        <button type="button" data-group="thi-cong" onclick="selectServiceGroup('thi-cong')"
          class="service-tab shrink-0 px-3.5 py-1.5 rounded-full text-xs font-semibold border transition bg-white text-gray-700 border-gray-200 hover:border-brand-500">
          Thi công cây xanh & Cảnh quan
        </button>
        <button type="button" data-group="cung-cap" onclick="selectServiceGroup('cung-cap')"
          class="service-tab shrink-0 px-3.5 py-1.5 rounded-full text-xs font-semibold border transition bg-white text-gray-700 border-gray-200 hover:border-brand-500">
          Cung cấp cây xanh & Vật tư
        </button>
        <button type="button" data-group="cham-soc" onclick="selectServiceGroup('cham-soc')"
          class="service-tab shrink-0 px-3.5 py-1.5 rounded-full text-xs font-semibold border transition bg-white text-gray-700 border-gray-200 hover:border-brand-500">
          Chăm sóc & Bảo dưỡng định kỳ
        </button>
      </div>

      <!-- Khu vực render các nhóm dịch vụ -->
      <div id="services-container" class="space-y-8"></div>
    </div>
  </section>

  <!-- ==================== PHẦN 3: DỰ ÁN ĐÃ THI CÔNG (4 DANH MỤC) ==================== -->
  <section id="du-an" class="py-8 md:py-12 bg-white">
    <div class="flatsome-container">
      <div class="fl-section-title">
        <h2>Dự án đã thi công</h2>
      </div>

      <div id="projects-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 md:gap-5">
        <!-- Render bằng JS từ dữ liệu chuẩn -->
      </div>
    </div>
  </section>

  <!-- ==================== PHẦN 4: SẢN PHẨM (CHUẨN FLATSOME - 2 CỘT TRÊN ĐIỆN THOẠI) ==================== -->
  <!-- Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn/thiếu chữ, % giảm giá ở góc trái bên trên -->
  <section id="san-pham" class="py-8 md:py-12 bg-[#f7faf7]">
    <div class="flatsome-container">
      <div class="fl-section-title">
        <h2>Sản phẩm cây xanh & Thảm cỏ</h2>
      </div>

      <!-- Thanh lọc danh mục sản phẩm -->
      <div id="product-tabs" class="flex items-center justify-start md:justify-center overflow-x-auto no-scrollbar gap-2 mb-6 pb-1">
        <button type="button" data-cat="all" onclick="filterProducts('all')"
          class="product-tab shrink-0 px-3.5 py-1.5 rounded-full text-xs font-semibold border transition bg-brand-700 text-white border-brand-700">
          Tất cả sản phẩm
        </button>
        <button type="button" data-cat="cay-bong-mat" onclick="filterProducts('cay-bong-mat')"
          class="product-tab shrink-0 px-3.5 py-1.5 rounded-full text-xs font-semibold border transition bg-white text-gray-700 border-gray-200 hover:border-brand-500">
          Cây bóng mát / Cây công trình
        </button>
        <button type="button" data-cat="cay-bui" onclick="filterProducts('cay-bui')"
          class="product-tab shrink-0 px-3.5 py-1.5 rounded-full text-xs font-semibold border transition bg-white text-gray-700 border-gray-200 hover:border-brand-500">
          Cây bụi / Cây trồng viền
        </button>
        <button type="button" data-cat="cay-noi-that" onclick="filterProducts('cay-noi-that')"
          class="product-tab shrink-0 px-3.5 py-1.5 rounded-full text-xs font-semibold border transition bg-white text-gray-700 border-gray-200 hover:border-brand-500">
          Cây nội thất / Cây văn phòng
        </button>
        <button type="button" data-cat="co-cong-trinh" onclick="filterProducts('co-cong-trinh')"
          class="product-tab shrink-0 px-3.5 py-1.5 rounded-full text-xs font-semibold border transition bg-white text-gray-700 border-gray-200 hover:border-brand-500">
          Các loại cỏ công trình
        </button>
      </div>

      <!-- Trạng thái lọc tìm kiếm nếu có -->
      <div id="search-status-bar" class="hidden mb-4 flex items-center justify-between bg-white border border-brand-200 rounded-lg px-3.5 py-2 text-xs">
        <span id="search-status-text" class="text-gray-700"></span>
        <button type="button" onclick="resetSearch()" class="text-brand-700 font-semibold hover:underline ml-3 shrink-0">Xem tất cả</button>
      </div>

      <!-- Lưới sản phẩm: 2 cột trên điện thoại, 4 cột trên máy tính -->
      <div id="products-grid" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4 md:gap-5">
        <!-- Render bằng JS -->
      </div>
    </div>
  </section>

  <!-- ==================== PHẦN 5: ẢNH THỰC TẾ (CHỈ ĐỂ ẢNH, KHÔNG GHI TÊN) ==================== -->
  <section id="anh-thuc-te" class="py-8 md:py-12 bg-white">
    <div class="flatsome-container">
      <div class="fl-section-title">
        <h2>Hình ảnh thi công thực tế</h2>
      </div>

      <!-- Chỉ hiển thị hình ảnh thực tế, hoàn toàn không ghi chữ/tên -->
      <div id="real-gallery-grid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-3.5">
        <!-- Render bằng JS -->
      </div>
    </div>
  </section>

  <!-- ==================== PHẦN 6: DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC) ==================== -->
  <section id="tin-tuc" class="py-8 md:py-12 bg-[#f7faf7]">
    <div class="flatsome-container">
      <div class="fl-section-title">
        <h2>Tin tức & Kinh nghiệm cây xanh</h2>
      </div>

      <div id="blog-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 md:gap-5">
        <!-- Render bằng JS -->
      </div>
    </div>
  </section>

  <!-- ==================== PHẦN 7: FORM YÊU CẦU BÁO GIÁ + GOOGLE MAP + FANPAGE ==================== -->
  <section id="lien-he" class="py-8 md:py-12 bg-white">
    <div class="flatsome-container">
      <div class="fl-section-title">
        <h2>Yêu cầu báo giá & Kết nối cùng Minh Trần Garden</h2>
      </div>

      <!-- Form yêu cầu & báo giá trang chủ -->
      <div id="bao-gia" class="grid grid-cols-1 lg:grid-cols-12 gap-5 md:gap-6 mb-8">
        <!-- Cột Form báo giá -->
        <div class="lg:col-span-6 bg-[#f7faf7] border border-brand-100 rounded-xl p-5 sm:p-6">
          <h3 class="text-base sm:text-lg font-bold text-brand-800 mb-1">Gửi Yêu Cầu Tư Vấn & Báo Giá</h3>
          <p class="text-xs text-gray-500 mb-4">Để lại thông tin, đội ngũ kỹ sư cảnh quan Minh Trần Garden sẽ khảo sát và báo giá nhanh trong ngày.</p>

          <form id="quote-form" class="space-y-3">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-semibold text-gray-700 mb-1" for="q-name">Họ và tên *</label>
                <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn"
                  class="w-full h-10 px-3 text-xs sm:text-sm bg-white border border-gray-200 rounded-lg focus:outline-none focus:border-brand-500" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-gray-700 mb-1" for="q-phone">Số điện thoại *</label>
                <input id="q-phone" type="tel" required placeholder="Ví dụ: 0935..."
                  class="w-full h-10 px-3 text-xs sm:text-sm bg-white border border-gray-200 rounded-lg focus:outline-none focus:border-brand-500" />
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-semibold text-gray-700 mb-1" for="q-service">Dịch vụ / Sản phẩm quan tâm</label>
                <select id="q-service"
                  class="w-full h-10 px-3 text-xs sm:text-sm bg-white border border-gray-200 rounded-lg focus:outline-none focus:border-brand-500">
                  <option value="Thiết kế cảnh quan sân vườn biệt thự, nhà phố">Thiết kế cảnh quan sân vườn biệt thự, nhà phố</option>
                  <option value="Thiết kế cảnh quan resort, khách sạn, quán cafe">Thiết kế cảnh quan resort, khách sạn, quán cafe</option>
                  <option value="Thiết kế cảnh quan KCN, nhà máy, công viên">Thiết kế cảnh quan KCN, nhà máy, công viên</option>
                  <option value="Thi công cây xanh, thảm cỏ, hồ cá Koi">Thi công cây xanh, thảm cỏ, hồ cá Koi</option>
                  <option value="Cung cấp cây công trình & thảm cỏ">Cung cấp cây công trình & thảm cỏ</option>
                  <option value="Chăm sóc & bảo dưỡng cây xanh định kỳ">Chăm sóc & bảo dưỡng cây xanh định kỳ</option>
                </select>
              </div>
              <div>
                <label class="block text-xs font-semibold text-gray-700 mb-1" for="q-area">Địa điểm / Diện tích dự kiến</label>
                <input id="q-area" type="text" placeholder="VD: Hải Châu, Đà Nẵng - 200m2"
                  class="w-full h-10 px-3 text-xs sm:text-sm bg-white border border-gray-200 rounded-lg focus:outline-none focus:border-brand-500" />
              </div>
            </div>

            <div>
              <label class="block text-xs font-semibold text-gray-700 mb-1" for="q-note">Nội dung yêu cầu chi tiết</label>
              <textarea id="q-note" rows="3" placeholder="Mô tả nhu cầu thiết kế, số lượng cây hoặc diện tích cần thi công..."
                class="w-full p-3 text-xs sm:text-sm bg-white border border-gray-200 rounded-lg focus:outline-none focus:border-brand-500"></textarea>
            </div>

            <button type="submit"
              class="w-full sm:w-auto px-6 h-10 rounded-lg bg-brand-700 hover:bg-brand-800 text-white text-xs sm:text-sm font-semibold transition shadow-sm">
              Gửi yêu cầu báo giá
            </button>
            <div id="quote-feedback" class="hidden text-xs font-medium text-brand-700 bg-brand-100/70 border border-brand-200 rounded-lg p-3"></div>
          </form>
        </div>

        <!-- Cột Fanpage Facebook trên trang chủ -->
        <div class="lg:col-span-6 flex flex-col justify-between bg-white border border-gray-200 rounded-xl p-5 sm:p-6">
          <div>
            <div class="flex items-center justify-between mb-3">
              <h3 class="text-base sm:text-lg font-bold text-brand-800">Fanpage Chính Thức</h3>
              <a href="https://www.facebook.com" target="_blank" rel="noopener noreferrer" class="text-xs font-semibold text-[#1877F2] hover:underline">
                Mở Facebook →
              </a>
            </div>

            <!-- Khung giao diện Fanpage hiển thị rõ nét trên mọi trình duyệt -->
            <div class="rounded-xl overflow-hidden border border-gray-200 shadow-sm bg-white">
              <!-- Ảnh bìa Fanpage -->
              <div class="relative h-36 sm:h-44 w-full bg-brand-900">
                <img
                  src="https://drive.google.com/thumbnail?id=1Htt2r1MjYLGwcsj4sXJJcsQSkfPT6GJV&sz=w1000"
                  alt="Bìa Fanpage Minh Trần Garden"
                  onerror="handleImgFallback(this, '1Htt2r1MjYLGwcsj4sXJJcsQSkfPT6GJV', 'Minh Tran Garden Fanpage')"
                  class="w-full h-full object-cover"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/30 to-transparent"></div>
                <div class="absolute bottom-3 left-3 right-3 flex items-end justify-between gap-2">
                  <div class="flex items-center gap-2.5 min-w-0">
                    <img
                      src="https://drive.google.com/thumbnail?id=1QSXrQkXZcgYn8CysBCq0Za37DGtV63Te&sz=w300"
                      alt="Avatar Fanpage Minh Trần Garden"
                      onerror="handleImgFallback(this, '1QSXrQkXZcgYn8CysBCq0Za37DGtV63Te', 'MTG')"
                      class="w-12 h-12 rounded-lg border-2 border-white bg-white object-contain shrink-0"
                    />
                    <div class="text-white min-w-0">
                      <div class="text-sm font-bold truncate">Minh Trần Garden - Cảnh Quan Đà Nẵng</div>
                      <div class="text-[11px] text-gray-200">12.480 người theo dõi • Cây xanh & Cảnh quan</div>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Thanh thao tác Fanpage -->
              <div class="p-3.5 bg-gray-50 flex flex-wrap items-center justify-between gap-2 border-b border-gray-100">
                <div class="text-xs text-gray-600">
                  Theo dõi Fanpage để xem công trình thi công mới nhất mỗi ngày.
                </div>
                <div class="flex items-center gap-2">
                  <a href="https://www.facebook.com" target="_blank" rel="noopener noreferrer"
                    class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-md bg-[#1877F2] hover:bg-[#1465d1] text-white text-xs font-semibold transition">
                    <svg class="w-3.5 h-3.5 fill-current" viewBox="0 0 24 24"><path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/></svg>
                    Thích Trang
                  </a>
                  <a href="https://zalo.me/0935000219" target="_blank" rel="noopener noreferrer"
                    class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-md bg-white border border-gray-300 hover:bg-gray-100 text-gray-700 text-xs font-semibold transition">
                    Nhắn tin
                  </a>
                </div>
              </div>

              <!-- Thông tin liên hệ nhanh -->
              <div class="p-3.5 grid grid-cols-1 sm:grid-cols-2 gap-2 text-xs text-gray-600">
                <div class="flex items-center gap-2">
                  <span class="w-2 h-2 rounded-full bg-brand-500 shrink-0"></span>
                  <span>Website: <strong class="text-gray-800">minhtrangarden.com</strong></span>
                </div>
                <div class="flex items-center gap-2">
                  <span class="w-2 h-2 rounded-full bg-brand-500 shrink-0"></span>
                  <span>Hotline/Zalo: <strong class="text-brand-700">0935.000.219</strong></span>
                </div>
                <div class="flex items-center gap-2 sm:col-span-2">
                  <span class="w-2 h-2 rounded-full bg-brand-500 shrink-0"></span>
                  <span>Địa chỉ: <strong class="text-gray-800">TP. Đà Nẵng, Việt Nam</strong></span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Bản đồ Google Map đưa trực tiếp ra ngoài trang chủ -->
      <div class="bg-white border border-gray-200 rounded-xl overflow-hidden shadow-sm">
        <div class="flex flex-wrap items-center justify-between gap-2 px-4 py-3 bg-[#f7faf7] border-b border-gray-200">
          <div class="flex items-center gap-2">
            <svg class="w-4 h-4 text-brand-700 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 21s-6-5.686-6-10a6 6 0 1112 0c0 4.314-6 10-6 10z" />
              <circle cx="12" cy="11" r="2.2" />
            </svg>
            <h3 class="text-xs sm:text-sm font-bold text-brand-800 uppercase">Bản đồ chỉ đường - Minh Trần Garden Đà Nẵng</h3>
          </div>
          <a href="https://maps.google.com/?q=Da+Nang,Vietnam" target="_blank" rel="noopener noreferrer"
            class="text-xs font-semibold text-brand-700 hover:underline">
            Xem bản đồ lớn trên Google Maps →
          </a>
        </div>
        <div class="w-full h-[280px] sm:h-[340px] md:h-[380px] bg-gray-100">
          <iframe
            title="Bản đồ Minh Trần Garden Đà Nẵng"
            src="https://maps.google.com/maps?q=%C4%90%C3%A0%20N%E1%BA%B5ng,%20Vi%E1%BB%87t%20Nam&t=&z=13&ie=UTF8&iwloc=&output=embed"
            class="w-full h-full border-0"
            loading="lazy"
            referrerpolicy="no-referrer-when-downgrade">
          </iframe>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
  <footer class="bg-brand-900 text-gray-200 pt-10 pb-20 md:pb-10">
    <div class="flatsome-container">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-7 pb-8 border-b border-white/10">
        <!-- Cột 1: Thông tin thương hiệu -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5">
            <img
              src="https://drive.google.com/thumbnail?id=1QSXrQkXZcgYn8CysBCq0Za37DGtV63Te&sz=w300"
              alt="Logo Minh Trần Garden"
              onerror="handleImgFallback(this, '1QSXrQkXZcgYn8CysBCq0Za37DGtV63Te', 'MTG')"
              class="h-10 w-auto bg-white rounded-md p-1 object-contain"
            />
            <div>
              <div class="text-sm font-bold text-white">MINH TRẦN GARDEN</div>
              <div class="text-[11px] text-brand-200">minhtrangarden.com</div>
            </div>
          </div>
          <p class="text-xs text-gray-300 leading-relaxed">
            Chuyên thiết kế cảnh quan, thi công cây xanh, cung cấp cây công trình, thảm cỏ và bảo dưỡng cảnh quan chuyên nghiệp tại Đà Nẵng.
          </p>
          <div class="text-xs space-y-1.5 pt-1">
            <p><strong class="text-white">Địa chỉ:</strong> TP. Đà Nẵng, Việt Nam</p>
            <p><strong class="text-white">Hotline / Zalo:</strong> <a href="tel:0935000219" class="text-brand-200 font-semibold hover:underline">0935.000.219</a></p>
            <p><strong class="text-white">Website:</strong> minhtrangarden.com</p>
          </div>
        </div>

        <!-- Cột 2: Dịch vụ chính -->
        <div>
          <h4 class="text-xs font-bold uppercase tracking-wider text-white pb-2 mb-3 border-b border-brand-700 inline-block">
            Dịch vụ chính
          </h4>
          <ul class="space-y-2 text-xs text-gray-300">
            <li><a href="#dich-vu" onclick="selectServiceGroup('thiet-ke')" class="hover:text-white transition">Thiết kế cảnh quan sân vườn, resort, KCN</a></li>
            <li><a href="#dich-vu" onclick="selectServiceGroup('thi-cong')" class="hover:text-white transition">Thi công cây xanh, hồ cá Koi, vườn tường</a></li>
            <li><a href="#dich-vu" onclick="selectServiceGroup('cung-cap')" class="hover:text-white transition">Cung cấp cây công trình & thảm cỏ</a></li>
            <li><a href="#dich-vu" onclick="selectServiceGroup('cham-soc')" class="hover:text-white transition">Chăm sóc bảo dưỡng & cắt tỉa cây đô thị</a></li>
          </ul>
        </div>

        <!-- Cột 3: Danh mục sản phẩm -->
        <div>
          <h4 class="text-xs font-bold uppercase tracking-wider text-white pb-2 mb-3 border-b border-brand-700 inline-block">
            Danh mục sản phẩm
          </h4>
          <ul class="space-y-2 text-xs text-gray-300">
            <li><a href="#san-pham" onclick="filterProducts('cay-bong-mat')" class="hover:text-white transition">Cây bóng mát / Cây công trình</a></li>
            <li><a href="#san-pham" onclick="filterProducts('cay-bui')" class="hover:text-white transition">Cây bụi / Cây trồng viền</a></li>
            <li><a href="#san-pham" onclick="filterProducts('cay-noi-that')" class="hover:text-white transition">Cây nội thất / Cây văn phòng</a></li>
            <li><a href="#san-pham" onclick="filterProducts('co-cong-trinh')" class="hover:text-white transition">Các loại cỏ công trình</a></li>
          </ul>
        </div>

        <!-- Cột 4: Hỗ trợ khách hàng -->
        <div>
          <h4 class="text-xs font-bold uppercase tracking-wider text-white pb-2 mb-3 border-b border-brand-700 inline-block">
            Liên kết nhanh
          </h4>
          <ul class="space-y-2 text-xs text-gray-300">
            <li><a href="#gioi-thieu" class="hover:text-white transition">Giới thiệu công ty</a></li>
            <li><a href="#du-an" class="hover:text-white transition">Dự án đã thi công</a></li>
            <li><a href="#anh-thuc-te" class="hover:text-white transition">Thư viện ảnh thực tế</a></li>
            <li><a href="#tin-tuc" class="hover:text-white transition">Tin tức & Kiến thức cây xanh</a></li>
            <li><a href="#bao-gia" class="hover:text-white transition">Đăng ký nhận báo giá</a></li>
          </ul>
        </div>
      </div>

      <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] text-gray-400">
        <p>© 2026 Minh Trần Garden (minhtrangarden.com). Tất cả quyền được bảo lưu.</p>
        <p>Thiết kế chuẩn bố cục Flatsome • Đà Nẵng</p>
      </div>
    </div>
  </footer>

  <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE) ==================== -->
  <!-- Tương thích gọn đẹp trên cả máy tính và điện thoại, không che khuất nội dung -->
  <div class="fixed bottom-4 right-3 sm:bottom-5 sm:right-5 z-40 flex flex-col items-end gap-2.5">
    <!-- Nút lên đầu trang -->
    <button id="back-to-top" type="button" aria-label="Lên đầu trang"
      class="hidden w-10 h-10 rounded-full bg-white text-brand-700 border border-brand-200 shadow-md hover:bg-brand-50 flex items-center justify-center transition">
      <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M5 15l7-7 7 7" />
      </svg>
    </button>

    <!-- Nút Facebook -->
    <a href="https://www.facebook.com" target="_blank" rel="noopener noreferrer" aria-label="Facebook Minh Trần Garden"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#1465d1] text-white rounded-full p-2.5 sm:px-3.5 sm:py-2 shadow-lg transition active:scale-95">
      <svg class="w-5 h-5 fill-current shrink-0" viewBox="0 0 24 24">
        <path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/>
      </svg>
      <span class="hidden sm:inline text-xs font-semibold whitespace-nowrap">Facebook</span>
    </a>

    <!-- Nút Zalo -->
    <a href="https://zalo.me/0935000219" target="_blank" rel="noopener noreferrer" aria-label="Chat Zalo 0935.000.219"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0055d4] text-white rounded-full p-2.5 sm:px-3.5 sm:py-2 shadow-lg transition active:scale-95">
      <span class="w-5 h-5 rounded-full bg-white text-[#0068FF] font-extrabold text-[10px] flex items-center justify-center shrink-0">Zalo</span>
      <span class="hidden sm:inline text-xs font-semibold whitespace-nowrap">Chat Zalo</span>
    </a>

    <!-- Nút Hotline -->
    <a href="tel:0935000219" aria-label="Gọi Hotline 0935.000.219"
      class="pulse-ring flex items-center gap-2 bg-brand-600 hover:bg-brand-700 text-white rounded-full p-2.5 sm:px-4 sm:py-2.5 shadow-lg transition active:scale-95">
      <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
      </svg>
      <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">0935.000.219</span>
    </a>
  </div>

  <!-- ==================== GIỎ HÀNG TRƯỢT (FLATSOME CART DRAWER) ==================== -->
  <div id="cart-overlay" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
  <aside id="cart-drawer" class="fixed top-0 right-0 h-full w-[340px] max-w-[92vw] bg-white z-50 shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
    <div class="flex items-center justify-between px-4 py-3.5 border-b border-gray-100">
      <h3 class="text-sm font-bold uppercase text-brand-800">Giỏ hàng của bạn</h3>
      <button id="close-cart-btn" type="button" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-full hover:bg-gray-100 flex items-center justify-center text-gray-500">
        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
      </button>
    </div>

    <div id="cart-items-list" class="flex-1 overflow-y-auto p-4 space-y-3">
      <!-- Render danh sách sản phẩm trong giỏ -->
    </div>

    <div class="p-4 border-t border-gray-100 bg-gray-50 space-y-3">
      <div class="flex items-center justify-between text-sm font-bold">
        <span>Tạm tính:</span>
        <span id="cart-subtotal" class="text-brand-700">0đ</span>
      </div>
      <button type="button" onclick="checkoutCart()" class="w-full py-2.5 rounded-lg bg-brand-700 hover:bg-brand-800 text-white text-xs font-bold uppercase tracking-wide transition">
        Gửi đơn hàng & Nhận báo giá
      </button>
    </div>
  </aside>

  <!-- ==================== MODAL XEM NHANH / CHI TIẾT BÀI VIẾT / LIGHTBOX ẢNH ==================== -->
  <div id="app-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/70 p-3 sm:p-5">
    <div id="app-modal-content" class="relative bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl">
      <!-- Nội dung modal được render động -->
    </div>
  </div>

  <!-- Thông báo Toast gọn gàng (không dùng alert) -->
  <div id="toast-box" class="fixed top-16 left-1/2 -translate-x-1/2 z-50 hidden px-4 py-2.5 rounded-full bg-brand-800 text-white text-xs font-medium shadow-lg whitespace-nowrap"></div>

  <!-- ==================== JAVASCRIPT QUẢN LÝ DỮ LIỆU & TƯƠNG TÁC ==================== -->
  <script>
    /**
     * Hàm tạo URL ảnh Google Drive chuẩn hiển thị mượt mà và có fallback an toàn
     */
    function driveImg(id, size = 'w1000') {
      return `https://drive.google.com/thumbnail?id=${id}&sz=${size}`;
    }

    function handleImgFallback(imgEl, driveId, label) {
      if (!imgEl.dataset.fallbackStep) {
        imgEl.dataset.fallbackStep = '1';
        imgEl.src = `https://lh3.googleusercontent.com/d/${driveId}=w1000`;
      } else if (imgEl.dataset.fallbackStep === '1') {
        imgEl.dataset.fallbackStep = '2';
        const safeText = encodeURIComponent(label || 'Minh Tran Garden');
        imgEl.src = `https://placehold.co/800x600/eef7f0/1b511f?text=${safeText}`;
      }
    }

    /**
     * 1. DỮ LIỆU DỊCH VỤ (4 NHÓM CHÍNH - ĐÚNG ẢNH TỪ GOOGLE DRIVE)
     */
    const serviceGroups = [
      {
        id: 'thiet-ke',
        groupName: 'Thiết kế cảnh quan',
        items: [
          {
            title: 'Thiết kế cảnh quan sân vườn biệt thự, nhà phố',
            desc: 'Tư vấn bố cục không gian xanh hài hòa phong thủy, phối cảnh 3D chi tiết cho biệt thự và nhà phố hiện đại.',
            imgId: '1HaTwgdzklyf0F47_RAvxIWn_BDEByp1h'
          },
          {
            title: 'Thiết kế cảnh quan resort, khách sạn, quán cafe',
            desc: 'Tạo điểm nhấn kiến trúc xanh thu hút khách hàng, tối ưu không gian nghỉ dưỡng và check-in ấn tượng.',
            imgId: '1eR57PNJ625JjoPCW1MHrUv8EjS_vueSe'
          },
          {
            title: 'Thiết kế cảnh quan khu công nghiệp, nhà máy, công viên, đô thị',
            desc: 'Quy hoạch mảng xanh quy mô lớn đạt chuẩn mật độ cây xanh, giảm bụi, cải thiện vi khí hậu khu vực.',
            imgId: '15wKCupAhZYRd5XDrUzPB3-XlI07cpmgs'
          }
        ]
      },
      {
        id: 'thi-cong',
        groupName: 'Thi công cây xanh & Cảnh quan',
        items: [
          {
            title: 'Thi công trồng cây xanh công trình, cây bóng mát',
            desc: 'Cung ứng và trồng cây công trình đúng kỹ thuật chống cọc, bảo đảm tỷ lệ sống cao và an toàn mùa mưa bão.',
            imgId: '13gMQDguqvdSB9jTrnzMYjrMWUsj7ErEc'
          },
          {
            title: 'Thi công thảm cỏ, mảng xanh văn phòng, vườn tường đứng',
            desc: 'Trải thảm cỏ mịn đều, thi công tường cây đứng và tiểu cảnh xanh thanh lọc không khí cho văn phòng.',
            imgId: '1pcLyF7lhiBgqRa4uagt1DkQ8BhzvXcgR'
          },
          {
            title: 'Thi công tiểu cảnh sân vườn, hồ cá Koi, hòn non bộ',
            desc: 'Thiết kế hệ lọc chuẩn kỹ thuật cho hồ cá Koi, đắp hòn non bộ tự nhiên kết hợp cây bonsai và đèn sân vườn.',
            imgId: '1K6GHu8Vxa7c0qGTca-qNleMMqdGbeNk5'
          }
        ]
      },
      {
        id: 'cung-cap',
        groupName: 'Cung cấp cây xanh & Vật tư',
        items: [
          {
            title: 'Cung cấp cây công trình, cây bóng mát, cây ăn trái',
            desc: 'Đa dạng cây Bàng Đài Loan, Giáng hương, Lát hoa, cây ăn trái đã dâm ủ khỏe mạnh, giao tận công trình.',
            imgId: '1BAb1IC-_xa7qjULPq9Zgy-pUwHD0hsNe'
          },
          {
            title: 'Cung cấp thảm cỏ (cỏ nhung nhật, cỏ lá gừng...)',
            desc: 'Thảm cỏ tươi cắt trực tiếp tại vườn: cỏ Nhung Nhật, cỏ Lá Gừng, cỏ Đậu Phộng, giá sỉ cho mọi diện tích.',
            imgId: '1Z1tbwY2gM3mMwbMxs7BGElkvq3b2N2Bd'
          }
        ]
      },
      {
        id: 'cham-soc',
        groupName: 'Chăm sóc & Bảo dưỡng định kỳ',
        items: [
          {
            title: 'Cắt tỉa cây xanh, thảm cỏ, bón phân, phòng trừ sâu bệnh',
            desc: 'Gói bảo dưỡng cảnh quan định kỳ hàng tháng giữ cho sân vườn, nhà máy và khu đô thị luôn xanh mướt.',
            imgId: '1cHrftO3Yhw2CWtOzwdOpYPSfWM59E8vK'
          },
          {
            title: 'Dịch vụ cắt tỉa cây cao đô thị, xử lý cây ngã đổ',
            desc: 'Đội ngũ chuyên nghiệp cùng xe nâng, thiết bị cắt tỉa cành cao an toàn và xử lý nhanh cây xanh mùa mưa bão.',
            imgId: '1M4t61jAOHdR37YZFSmaWcGaSWeP2dFCb'
          }
        ]
      }
    ];

    /**
     * 2. DỮ LIỆU DỰ ÁN ĐÃ THI CÔNG (4 DANH MỤC)
     */
    const projectsData = [
      {
        title: 'Khu công nghiệp & Nhà máy',
        location: 'Đà Nẵng & Quảng Nam',
        desc: 'Thi công trồng cây bóng mát, thảm cỏ và bảo dưỡng cảnh quan khuôn viên nhà máy quy mô lớn.',
        imgId: '1G6ybKTsG3XMo1cwCIl5ll8zCpQX68mo0'
      },
      {
        title: 'Resort, Khách sạn & Nhà hàng',
        location: 'Ven biển Đà Nẵng',
        desc: 'Thiết kế và hoàn thiện mảng xanh nhiệt đới, cây dừa cảnh, thảm cỏ và tiểu cảnh hồ nước.',
        imgId: '1Htt2r1MjYLGwcsj4sXJJcsQSkfPT6GJV'
      },
      {
        title: 'Đô thị, Công viên & Đường phố',
        location: 'TP. Đà Nẵng',
        desc: 'Cung cấp và thi công hàng cây bóng mát tuyến phố, công viên dạo bộ và thảm cỏ công cộng.',
        imgId: '1bdNyoGMazJQeGMAsBLpJvLxFbGZxP703'
      },
      {
        title: 'Biệt thự & Sân vườn tư nhân',
        location: 'Khu đô thị Hòa Xuân, Sơn Trà',
        desc: 'Thiết kế sân vườn biệt thự trọn gói kết hợp lối đi đá bước dạo, hồ cá Koi và cây cảnh phong thủy.',
        imgId: '1P6sSXCjN7iSZgtcArNeYxH98Dx5ZS9K1'
      }
    ];

    /**
     * 3. DỮ LIỆU SẢN PHẨM CHUẨN FLATSOME (TÊN CHỮ NHỎ, GIÁ GỐC, GIÁ GIẢM, % GIẢM GIÁ GÓC TRÁI)
     */
    const productsData = [
      {
        id: 'sp-1',
        category: 'cay-bong-mat',
        categoryLabel: 'Cây bóng mát / Cây công trình',
        name: 'Cây Bàng Đài Loan công trình (cao 3m - 4m)',
        originalPrice: 1200000,
        salePrice: 980000,
        discount: 18,
        unit: 'cây',
        imgId: '1mFudmHg2bx2LqNCi5vQrAPAE5KTbHk2w',
        desc: 'Cây Bàng Đài Loan tán tầng đẹp, lá nhỏ ít rụng, thích hợp trồng vỉa hè, biệt thự, khu công nghiệp và trường học.'
      },
      {
        id: 'sp-2',
        category: 'cay-bong-mat',
        categoryLabel: 'Cây bóng mát / Cây công trình',
        name: 'Cây Giáng Hương / Lát Hoa bóng mát đô thị',
        originalPrice: 1650000,
        salePrice: 1350000,
        discount: 18,
        unit: 'cây',
        imgId: '1BAb1IC-_xa7qjULPq9Zgy-pUwHD0hsNe',
        desc: 'Cây bóng mát công trình thân thẳng, rễ khỏe chịu gió bão tốt tại khu vực miền Trung, đã dâm ủ kỹ tại vườn.'
      },
      {
        id: 'sp-3',
        category: 'cay-bui',
        categoryLabel: 'Cây bụi / Cây trồng viền',
        name: 'Cây Chuỗi Ngọc / Cây Lá Màu trồng viền',
        originalPrice: 35000,
        salePrice: 28000,
        discount: 20,
        unit: 'bầu',
        imgId: '1OBqowMngvEkut1eHkn0ZNe0z3dkJGZAV',
        desc: 'Cây bụi trồng viền dễ cắt tỉa tạo hình hàng rào, màu sắc nổi bật giúp phân khu lối đi sân vườn và công viên.'
      },
      {
        id: 'sp-4',
        category: 'cay-bui',
        categoryLabel: 'Cây bụi / Cây trồng viền',
        name: 'Cây Chiều Tím / Cây Bụi Hoa Công Trình',
        originalPrice: 45000,
        salePrice: 38000,
        discount: 15,
        unit: 'bầu',
        imgId: '1OBqowMngvEkut1eHkn0ZNe0z3dkJGZAV',
        desc: 'Cây hoa bụi bền nắng, nở hoa quanh năm, phù hợp trồng viền bồn hoa, dải phân cách và sân vườn resort.'
      },
      {
        id: 'sp-5',
        category: 'cay-noi-that',
        categoryLabel: 'Cây nội thất / Cây văn phòng',
        name: 'Cây Kim Tiền / Lưỡi Hổ chậu sứ văn phòng',
        originalPrice: 420000,
        salePrice: 350000,
        discount: 17,
        unit: 'chậu',
        imgId: '1h6rJ4EcqV8Kean-8CHC6TR5rWj0EE8nQ',
        desc: 'Cây nội thất ưa bóng râm, thanh lọc không khí và mang ý nghĩa tài lộc, phù hợp đặt sảnh lễ tân và bàn làm việc.'
      },
      {
        id: 'sp-6',
        category: 'cay-noi-that',
        categoryLabel: 'Cây nội thất / Cây văn phòng',
        name: 'Cây Trầu Bà Leo Cột / Cây Bàng Singapore',
        originalPrice: 580000,
        salePrice: 490000,
        discount: 15,
        unit: 'chậu',
        imgId: '1pcLyF7lhiBgqRa4uagt1DkQ8BhzvXcgR',
        desc: 'Cây văn phòng xanh mướt, dễ chăm sóc trong môi trường máy lạnh, đi kèm chậu composite hoặc chậu sứ cao cấp.'
      },
      {
        id: 'sp-7',
        category: 'co-cong-trinh',
        categoryLabel: 'Các loại cỏ công trình',
        name: 'Thảm Cỏ Nhung Nhật xanh mịn (tính theo m²)',
        originalPrice: 55000,
        salePrice: 45000,
        discount: 18,
        unit: 'm²',
        imgId: '1GlUAZ479OUZsqGN45jpJGUcFPiXCDZB4',
        desc: 'Cỏ Nhung Nhật lá mảnh êm chân, tạo nền xanh sang trọng cho sân vườn biệt thự, tiểu cảnh và khu nghỉ dưỡng.'
      },
      {
        id: 'sp-8',
        category: 'co-cong-trinh',
        categoryLabel: 'Các loại cỏ công trình',
        name: 'Thảm Cỏ Lá Gừng / Cỏ Lá Gừng Thái Lan (m²)',
        originalPrice: 42000,
        salePrice: 35000,
        discount: 17,
        unit: 'm²',
        imgId: '1Z1tbwY2gM3mMwbMxs7BGElkvq3b2N2Bd',
        desc: 'Cỏ Lá Gừng khỏe mạnh, chịu giẫm đạp và chịu nắng tốt, tiết kiệm công chăm sóc cho công viên và khu công nghiệp.'
      }
    ];

    /**
     * 4. DANH SÁCH ẢNH THỰC TẾ (CHỈ HIỂN THỊ ẢNH, KHÔNG GHI TÊN)
     */
    const realGalleryIds = [
      '1u9D-q5EcvzoH-1Dbga73dqsRhYLiJtCm',
      '1Lw_Pc_nkKOkFU1cME2e9zCJyDw6aEl34',
      '1qB4kgzGLXHybTiePHOM5ZB4z-LKAYRCN',
      '19Qqm2_lPRyksZzHaXvn6OwcMpyIDNSAI',
      '177dZa6XftFixx1-vnmAd6L3ORoM_ZhBh',
      '1egv_N3Qd1EFJ7koio79IdAXFyduPH_Xx',
      '1arAnFcWBwN1UacmWDUJPeMO3smjvbRrd',
      '1LDJPOWh8LM8JnH4jv0-cBCquUCMYKRNI',
      '1yVpqP4-9a9F6hczT7BaS6RVWP2CTWd8G',
      '1yxsgV_uvMRlBhRc3_t5Q7G63AhB9_Ejo',
      '1rUH8OYjK40frprIf6MNf1ofYR5FUA4N7',
      '1HaTwgdzklyf0F47_RAvxIWn_BDEByp1h'
    ];

    /**
     * 5. DỮ LIỆU BÀI VIẾT TIN TỨC TRANG CHỦ
     */
    const blogPosts = [
      {
        id: 'post-1',
        title: 'Kinh nghiệm chọn cây bóng mát công trình chịu bão tốt tại Đà Nẵng',
        date: '18/12/2026',
        excerpt: 'Tổng hợp các giống cây công trình rễ bám sâu như Bàng Đài Loan, Giáng Hương, Lát Hoa phù hợp khí hậu miền Trung.',
        imgId: '13gMQDguqvdSB9jTrnzMYjrMWUsj7ErEc',
        content: 'Đà Nẵng là khu vực chịu ảnh hưởng của gió biển và mùa mưa bão. Khi lựa chọn cây bóng mát cho công trình, đường phố hay khu công nghiệp, chủ đầu tư nên ưu tiên những loài cây có bộ rễ cọc vững chắc, tán gọn và dẻo dai như Giáng Hương, Lát Hoa, Bàng Đài Loan hay Sao Đen. Ngoài ra, kỹ thuật đào hố trồng, cố định cọc chống 3 chân và cắt tỉa tạo tán định kỳ trước mùa mưa sẽ giúp giảm tối đa nguy cơ gãy đổ.'
      },
      {
        id: 'post-2',
        title: 'So sánh Cỏ Nhung Nhật và Cỏ Lá Gừng: Loại nào hợp sân vườn nhà bạn?',
        date: '12/12/2026',
        excerpt: 'Phân tích ưu nhược điểm, chi phí trồng và chế độ chăm sóc giữa hai loại thảm cỏ phổ biến nhất hiện nay.',
        imgId: '1GlUAZ479OUZsqGN45jpJGUcFPiXCDZB4',
        content: 'Cỏ Nhung Nhật có thân nhỏ, lá mịn tạo bề mặt xanh mướt như thảm nhung, rất phù hợp cho biệt thự, sân vườn tiểu cảnh và resort. Tuy nhiên cỏ Nhung Nhật cần đủ nắng và tưới đều. Trong khi đó, Cỏ Lá Gừng và Cỏ Lá Gừng Thái Lan có sức sống mạnh mẽ, chịu bóng bán phần và ít tốn công chăm sóc, cực kỳ lý tưởng cho công viên, nhà máy và sân vườn rộng.'
      },
      {
        id: 'post-3',
        title: 'Quy trình thiết kế và thi công hồ cá Koi sân vườn biệt thự chuẩn kỹ thuật',
        date: '05/12/2026',
        excerpt: 'Các bước chống thấm, thiết kế hệ lọc 3 ngăn và phối cảnh đá tự nhiên giúp nước hồ cá Koi luôn trong sạch.',
        imgId: '1K6GHu8Vxa7c0qGTca-qNleMMqdGbeNk5',
        content: 'Một hồ cá Koi đẹp bền vững cần đảm bảo độ sâu tối thiểu từ 0.8m đến 1.2m, hệ thống hút đáy, hút mặt và ngăn lọc vi sinh hoạt động tuần hoàn ổn định. Minh Trần Garden luôn kết hợp khéo léo giữa đá kè tự nhiên, cây bonsai tầm trung và thảm cỏ xung quanh để tạo nên không gian thư giãn đẳng cấp ngay trong khuôn viên nhà.'
      },
      {
        id: 'post-4',
        title: 'Lịch chăm sóc, bón phân và cắt tỉa cây xanh định kỳ cho khu công nghiệp',
        date: '28/11/2026',
        excerpt: 'Hướng dẫn duy trì cảnh quan xanh sạch đẹp quanh năm và phòng trừ sâu bệnh hiệu quả cho mảng xanh lớn.',
        imgId: '1cHrftO3Yhw2CWtOzwdOpYPSfWM59E8vK',
        content: 'Để thảm cỏ và hàng cây xanh luôn phát triển đồng đều, công tác bảo dưỡng định kỳ cần được thực hiện bài bản: cắt cỏ mỗi 20 - 30 ngày, xới gốc và bón phân NPK cân đối theo mùa, kiểm tra sâu đục thân và rệp sáp định kỳ, đồng thời kiểm tra hệ thống tưới tự động để tối ưu lượng nước.'
      }
    ];

    /* ==================== TRẠNG THÁI ỨNG DỤNG ==================== */
    let activeServiceGroup = 'all';
    let activeProductCategory = 'all';
    let currentSearchQuery = '';
    let cart = [];

    function formatVND(amount) {
      return amount.toLocaleString('vi-VN') + 'đ';
    }

    function showToast(msg) {
      const toast = document.getElementById('toast-box');
      toast.textContent = msg;
      toast.classList.remove('hidden');
      clearTimeout(window._toastTimer);
      window._toastTimer = setTimeout(() => {
        toast.classList.add('hidden');
      }, 2600);
    }

    /* ==================== RENDER DỊCH VỤ ==================== */
    function renderServices() {
      const container = document.getElementById('services-container');
      const groupsToRender = activeServiceGroup === 'all'
        ? serviceGroups
        : serviceGroups.filter(g => g.id === activeServiceGroup);

      container.innerHTML = groupsToRender.map(group => {
        const colsClass = group.items.length === 2 ? 'sm:grid-cols-2 lg:grid-cols-2' : 'sm:grid-cols-2 lg:grid-cols-3';
        return `
          <div class="space-y-3.5">
            <div class="flex items-center justify-between border-b border-brand-200 pb-2">
              <h3 class="text-sm sm:text-base font-bold text-brand-800 uppercase tracking-tight">
                ${group.groupName}
              </h3>
              <a href="#bao-gia" onclick="prefillQuote('${group.groupName}')" class="text-xs font-semibold text-brand-600 hover:text-brand-800 whitespace-nowrap">
                Báo giá →
              </a>
            </div>
            <div class="grid grid-cols-1 ${colsClass} gap-4">
              ${group.items.map(item => `
                <article class="bg-white rounded-xl border border-gray-100 shadow-sm hover:shadow-md transition overflow-hidden flex flex-col">
                  <div class="aspect-[16/10] w-full overflow-hidden bg-gray-100">
                    <img
                      src="${driveImg(item.imgId, 'w900')}"
                      alt="${item.title}"
                      loading="lazy"
                      onerror="handleImgFallback(this, '${item.imgId}', 'Dich Vu')"
                      class="w-full h-full object-cover hover:scale-105 transition duration-500"
                    />
                  </div>
                  <div class="p-4 flex-1 flex flex-col justify-between">
                    <div>
                      <h4 class="text-sm font-bold text-gray-800 leading-snug mb-1.5">${item.title}</h4>
                      <p class="text-xs text-gray-600 leading-relaxed mb-3">${item.desc}</p>
                    </div>
                    <a href="#bao-gia" onclick="prefillQuote('${item.title.replace(/'/g, "\\'")}')"
                      class="inline-flex items-center gap-1 text-xs font-semibold text-brand-700 hover:text-brand-500">
                      <span>Yêu cầu tư vấn</span>
                      <span>→</span>
                    </a>
                  </div>
                </article>
              `).join('')}
            </div>
          </div>
        `;
      }).join('');
    }

    function selectServiceGroup(groupId) {
      activeServiceGroup = groupId;
      document.querySelectorAll('.service-tab').forEach(btn => {
        const isActive = btn.dataset.group === groupId;
        btn.className = isActive
          ? 'service-tab shrink-0 px-3.5 py-1.5 rounded-full text-xs font-semibold border transition bg-brand-700 text-white border-brand-700'
          : 'service-tab shrink-0 px-3.5 py-1.5 rounded-full text-xs font-semibold border transition bg-white text-gray-700 border-gray-200 hover:border-brand-500';
      });
      renderServices();
    }

    /* ==================== RENDER DỰ ÁN ĐÃ THI CÔNG ==================== */
    function renderProjects() {
      const grid = document.getElementById('projects-grid');
      grid.innerHTML = projectsData.map(proj => `
        <article class="group bg-white rounded-xl border border-gray-100 shadow-sm hover:shadow-md transition overflow-hidden flex flex-col">
          <div class="aspect-[4/3] w-full overflow-hidden bg-gray-100">
            <img
              src="${driveImg(proj.imgId, 'w900')}"
              alt="${proj.title}"
              loading="lazy"
              onerror="handleImgFallback(this, '${proj.imgId}', 'Du An')"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
            />
          </div>
          <div class="p-4 flex-1 flex flex-col justify-between">
            <div>
              <h3 class="text-sm font-bold text-brand-800 leading-snug mb-1">${proj.title}</h3>
              <p class="text-[11px] text-gray-500 mb-2">Khu vực: ${proj.location}</p>
              <p class="text-xs text-gray-600 leading-relaxed">${proj.desc}</p>
            </div>
          </div>
        </article>
      `).join('');
    }

    /* ==================== RENDER SẢN PHẨM CHUẨN FLATSOME ==================== */
    function renderProducts() {
      const grid = document.getElementById('products-grid');
      const statusBar = document.getElementById('search-status-bar');
      const statusText = document.getElementById('search-status-text');

      let filtered = productsData.filter(p => {
        const matchCat = activeProductCategory === 'all' || p.category === activeProductCategory;
        const matchSearch = !currentSearchQuery ||
          p.name.toLowerCase().includes(currentSearchQuery) ||
          p.categoryLabel.toLowerCase().includes(currentSearchQuery) ||
          p.desc.toLowerCase().includes(currentSearchQuery);
        return matchCat && matchSearch;
      });

      if (currentSearchQuery) {
        statusBar.classList.remove('hidden');
        statusText.textContent = `Kết quả tìm kiếm cho "${currentSearchQuery}": ${filtered.length} sản phẩm`;
      } else {
        statusBar.classList.add('hidden');
      }

      if (filtered.length === 0) {
        grid.innerHTML = `
          <div class="col-span-2 md:col-span-4 text-center py-10 bg-white rounded-xl border border-gray-100 text-xs sm:text-sm text-gray-500">
            Không tìm thấy sản phẩm phù hợp. Vui lòng thử từ khóa khác hoặc nhấn "Xem tất cả".
          </div>
        `;
        return;
      }

      grid.innerHTML = filtered.map(p => `
        <article class="bg-white rounded-xl border border-gray-100 shadow-sm hover:shadow-md transition overflow-hidden flex flex-col">
          <!-- Khung ảnh sản phẩm + % giảm giá chuẩn Flatsome góc trái bên trên -->
          <div class="relative aspect-square w-full overflow-hidden bg-gray-100 cursor-pointer" onclick="openProductModal('${p.id}')">
            ${p.discount > 0 ? `<span class="fl-sale-badge">-${p.discount}%</span>` : ''}
            <img
              src="${driveImg(p.imgId, 'w800')}"
              alt="${p.name}"
              loading="lazy"
              onerror="handleImgFallback(this, '${p.imgId}', 'San Pham')"
              class="w-full h-full object-cover hover:scale-105 transition duration-500"
            />
          </div>

          <!-- Thông tin sản phẩm chữ nhỏ chuẩn Flatsome, không tràn viền, không cắt mất chữ -->
          <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between">
            <div>
              <p class="text-[10px] sm:text-[11px] uppercase text-gray-400 tracking-wide mb-1 break-words">${p.categoryLabel}</p>
              <h3 onclick="openProductModal('${p.id}')"
                class="text-[12px] sm:text-[13.5px] font-medium text-gray-800 hover:text-brand-700 leading-snug mb-2 cursor-pointer break-words">
                ${p.name}
              </h3>
            </div>

            <div>
              <!-- Giá gốc gạch ngang + Giá giảm chuẩn Flatsome -->
              <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 mb-2.5">
                <span class="text-[11px] sm:text-xs text-gray-400 line-through">${formatVND(p.originalPrice)}</span>
                <span class="text-[13px] sm:text-sm font-bold text-brand-700">${formatVND(p.salePrice)}</span>
              </div>

              <button type="button" onclick="addToCart('${p.id}')"
                class="w-full py-1.5 sm:py-2 px-2 rounded-lg border border-brand-600 text-brand-700 hover:bg-brand-600 hover:text-white text-[11px] sm:text-xs font-semibold transition">
                Thêm vào giỏ
              </button>
            </div>
          </div>
        </article>
      `).join('');
    }

    function filterProducts(catId) {
      activeProductCategory = catId;
      document.querySelectorAll('.product-tab').forEach(btn => {
        const isActive = btn.dataset.cat === catId;
        btn.className = isActive
          ? 'product-tab shrink-0 px-3.5 py-1.5 rounded-full text-xs font-semibold border transition bg-brand-700 text-white border-brand-700'
          : 'product-tab shrink-0 px-3.5 py-1.5 rounded-full text-xs font-semibold border transition bg-white text-gray-700 border-gray-200 hover:border-brand-500';
      });
      renderProducts();
    }

    /* ==================== RENDER ẢNH THỰC TẾ (CHỈ ẢNH, KHÔNG CHỮ) ==================== */
    function renderRealGallery() {
      const grid = document.getElementById('real-gallery-grid');
      grid.innerHTML = realGalleryIds.map((id, idx) => `
        <div onclick="openLightbox('${id}')" class="aspect-[4/3] w-full overflow-hidden rounded-xl bg-gray-100 cursor-pointer shadow-sm hover:shadow-md transition">
          <img
            src="${driveImg(id, 'w800')}"
            alt="Ảnh thực tế ${idx + 1}"
            loading="lazy"
            onerror="handleImgFallback(this, '${id}', '')"
            class="w-full h-full object-cover hover:scale-105 transition duration-500"
          />
        </div>
      `).join('');
    }

    /* ==================== RENDER BÀI VIẾT TRANG CHỦ ==================== */
    function renderBlogPosts() {
      const grid = document.getElementById('blog-grid');
      grid.innerHTML = blogPosts.map(post => `
        <article onclick="openBlogModal('${post.id}')" class="bg-white rounded-xl border border-gray-100 shadow-sm hover:shadow-md transition overflow-hidden flex flex-col cursor-pointer">
          <div class="aspect-[16/10] w-full overflow-hidden bg-gray-100">
            <img
              src="${driveImg(post.imgId, 'w800')}"
              alt="${post.title}"
              loading="lazy"
              onerror="handleImgFallback(this, '${post.imgId}', 'Tin Tuc')"
              class="w-full h-full object-cover hover:scale-105 transition duration-500"
            />
          </div>
          <div class="p-4 flex-1 flex flex-col justify-between">
            <div>
              <p class="text-[11px] text-gray-400 mb-1">${post.date}</p>
              <h3 class="text-sm font-bold text-gray-800 hover:text-brand-700 leading-snug mb-2">${post.title}</h3>
              <p class="text-xs text-gray-600 leading-relaxed mb-3">${post.excerpt}</p>
            </div>
            <span class="text-xs font-semibold text-brand-700">Đọc bài viết →</span>
          </div>
        </article>
      `).join('');
    }

    /* ==================== GIỎ HÀNG FLATSOME ==================== */
    function addToCart(productId) {
      const prod = productsData.find(p => p.id === productId);
      if (!prod) return;
      const existing = cart.find(item => item.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...prod, qty: 1 });
      }
      updateCartUI();
      showToast(`Đã thêm "${prod.name}" vào giỏ hàng`);
    }

    function changeCartQty(productId, delta) {
      const idx = cart.findIndex(i => i.id === productId);
      if (idx === -1) return;
      cart[idx].qty += delta;
      if (cart[idx].qty <= 0) {
        cart.splice(idx, 1);
      }
      updateCartUI();
    }

    function updateCartUI() {
      const badge = document.getElementById('cart-count-badge');
      const list = document.getElementById('cart-items-list');
      const subtotalEl = document.getElementById('cart-subtotal');

      const totalQty = cart.reduce((sum, i) => sum + i.qty, 0);
      const totalPrice = cart.reduce((sum, i) => sum + i.salePrice * i.qty, 0);

      badge.textContent = totalQty;
      subtotalEl.textContent = formatVND(totalPrice);

      if (cart.length === 0) {
        list.innerHTML = `
          <div class="text-center py-12 text-xs text-gray-500">
            Chưa có sản phẩm nào trong giỏ hàng.
          </div>
        `;
        return;
      }

      list.innerHTML = cart.map(item => `
        <div class="flex items-center gap-3 pb-3 border-b border-gray-100">
          <img src="${driveImg(item.imgId, 'w300')}" alt="${item.name}"
            onerror="handleImgFallback(this, '${item.imgId}', 'SP')"
            class="w-14 h-14 rounded-lg object-cover bg-gray-100 shrink-0" />
          <div class="flex-1 min-w-0">
            <div class="text-xs font-semibold text-gray-800 leading-snug mb-1">${item.name}</div>
            <div class="text-xs font-bold text-brand-700 mb-1.5">${formatVND(item.salePrice)}</div>
            <div class="flex items-center gap-2">
              <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">-</button>
              <span class="text-xs font-semibold w-5 text-center">${item.qty}</span>
              <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function checkoutCart() {
      if (cart.length === 0) {
        showToast('Giỏ hàng của bạn đang trống!');
        return;
      }
      const summary = cart.map(i => `${i.name} (SL: ${i.qty})`).join(', ');
      closeCart();
      document.getElementById('q-note').value = `Đặt hàng / Báo giá sản phẩm: ${summary}`;
      document.getElementById('bao-gia').scrollIntoView({ behavior: 'smooth' });
      showToast('Đã chuyển danh sách sản phẩm vào form báo giá!');
    }

    /* ==================== MODAL CHI TIẾT & LIGHTBOX ==================== */
    function openModal(html) {
      const modal = document.getElementById('app-modal');
      const content = document.getElementById('app-modal-content');
      content.innerHTML = html;
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeModal() {
      const modal = document.getElementById('app-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function openProductModal(productId) {
      const p = productsData.find(item => item.id === productId);
      if (!p) return;
      openModal(`
        <button type="button" onclick="closeModal()" aria-label="Đóng"
          class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-white/90 shadow text-gray-600 flex items-center justify-center hover:bg-gray-100">✕</button>
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 p-4 sm:p-6">
          <div class="relative aspect-square rounded-xl overflow-hidden bg-gray-100">
            ${p.discount > 0 ? `<span class="fl-sale-badge">-${p.discount}%</span>` : ''}
            <img src="${driveImg(p.imgId, 'w900')}" alt="${p.name}"
              onerror="handleImgFallback(this, '${p.imgId}', 'San Pham')"
              class="w-full h-full object-cover" />
          </div>
          <div class="flex flex-col justify-between space-y-3">
            <div>
              <p class="text-[11px] uppercase text-gray-400 mb-1">${p.categoryLabel}</p>
              <h3 class="text-base font-bold text-gray-800 mb-2">${p.name}</h3>
              <div class="flex items-baseline gap-2 mb-3">
                <span class="text-xs text-gray-400 line-through">${formatVND(p.originalPrice)}</span>
                <span class="text-lg font-bold text-brand-700">${formatVND(p.salePrice)} / ${p.unit}</span>
              </div>
              <p class="text-xs text-gray-600 leading-relaxed mb-3">${p.desc}</p>
              <p class="text-xs text-gray-500">Giao hàng & thi công trồng tận nơi tại Đà Nẵng và các tỉnh lân cận.</p>
            </div>
            <div class="flex gap-2 pt-2">
              <button type="button" onclick="addToCart('${p.id}'); closeModal();"
                class="flex-1 py-2.5 rounded-lg bg-brand-700 hover:bg-brand-800 text-white text-xs font-semibold transition">
                Thêm vào giỏ hàng
              </button>
              <a href="tel:0935000219"
                class="px-4 py-2.5 rounded-lg border border-brand-600 text-brand-700 text-xs font-semibold hover:bg-brand-50 transition">
                Gọi tư vấn
              </a>
            </div>
          </div>
        </div>
      `);
    }

    function openBlogModal(postId) {
      const post = blogPosts.find(b => b.id === postId);
      if (!post) return;
      openModal(`
        <button type="button" onclick="closeModal()" aria-label="Đóng"
          class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-white/90 shadow text-gray-600 flex items-center justify-center hover:bg-gray-100">✕</button>
        <div class="p-4 sm:p-6 space-y-3">
          <img src="${driveImg(post.imgId, 'w1000')}" alt="${post.title}"
            onerror="handleImgFallback(this, '${post.imgId}', 'Tin Tuc')"
            class="w-full aspect-[16/9] object-cover rounded-xl bg-gray-100" />
          <p class="text-xs text-gray-400">Đăng ngày: ${post.date} • Minh Trần Garden</p>
          <h3 class="text-base sm:text-lg font-bold text-brand-800 leading-snug">${post.title}</h3>
          <p class="text-xs sm:text-sm text-gray-700 leading-relaxed">${post.content}</p>
          <div class="pt-2 border-t border-gray-100 flex items-center justify-between">
            <span class="text-xs text-gray-500">Cần tư vấn thêm? Liên hệ 0935.000.219</span>
            <button type="button" onclick="closeModal()" class="px-4 py-1.5 rounded-lg bg-brand-700 text-white text-xs font-semibold">Đóng</button>
          </div>
        </div>
      `);
    }

    function openLightbox(imgId) {
      openModal(`
        <button type="button" onclick="closeModal()" aria-label="Đóng ảnh"
          class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-white/90 shadow text-gray-700 flex items-center justify-center hover:bg-white">✕</button>
        <div class="p-2 bg-black rounded-xl">
          <img src="${driveImg(imgId, 'w1400')}" alt="Ảnh thực tế"
            onerror="handleImgFallback(this, '${imgId}', '')"
            class="w-full max-h-[82vh] object-contain rounded-lg mx-auto" />
        </div>
      `);
    }

    /* ==================== HERO SLIDER TỰ TRƯỢT 3 GIÂY + VUỐT MOBILE ==================== */
    let heroIndex = 0;
    const totalSlides = 3;
    let heroTimer = null;

    function goToSlide(idx) {
      heroIndex = (idx + totalSlides) % totalSlides;
      const track = document.getElementById('hero-track');
      track.style.transform = `translateX(-${heroIndex * 100}%)`;

      document.querySelectorAll('.hero-dot').forEach((dot, i) => {
        if (i === heroIndex) {
          dot.classList.add('w-6', 'bg-white');
          dot.classList.remove('w-2', 'bg-white/50');
        } else {
          dot.classList.remove('w-6', 'bg-white');
          dot.classList.add('w-2', 'bg-white/50');
        }
      });
    }

    function startHeroAutoplay() {
      stopHeroAutoplay();
      heroTimer = setInterval(() => {
        goToSlide(heroIndex + 1);
      }, 3000); // Tự động trượt sau mỗi 3 giây
    }

    function stopHeroAutoplay() {
      if (heroTimer) clearInterval(heroTimer);
    }

    /* ==================== HỖ TRỢ MENU, TÌM KIẾM & FORM ==================== */
    function openMobileMenu() {
      const drawer = document.getElementById('mobile-drawer');
      const overlay = document.getElementById('mobile-drawer-overlay');
      overlay.classList.remove('hidden');
      setTimeout(() => overlay.classList.remove('opacity-0'), 10);
      drawer.classList.remove('-translate-x-full');
    }

    function closeMobileMenu() {
      const drawer = document.getElementById('mobile-drawer');
      const overlay = document.getElementById('mobile-drawer-overlay');
      drawer.classList.add('-translate-x-full');
      overlay.classList.add('opacity-0');
      setTimeout(() => overlay.classList.add('hidden'), 220);
    }

    function toggleSubmenu(id, btn) {
      const sub = document.getElementById(id);
      const icon = btn.querySelector('svg');
      sub.classList.toggle('hidden');
      icon.classList.toggle('rotate-180');
    }

    function openCart() {
      document.getElementById('cart-overlay').classList.remove('hidden');
      document.getElementById('cart-drawer').classList.remove('translate-x-full');
    }

    function closeCart() {
      document.getElementById('cart-overlay').classList.add('hidden');
      document.getElementById('cart-drawer').classList.add('translate-x-full');
    }

    function prefillQuote(serviceText) {
      const select = document.getElementById('q-service');
      const note = document.getElementById('q-note');
      let matched = false;
      for (const opt of select.options) {
        if (opt.value.toLowerCase().includes(serviceText.toLowerCase().slice(0, 15))) {
          select.value = opt.value;
          matched = true;
          break;
        }
      }
      if (!matched) {
        note.value = `Tôi cần tư vấn & báo giá hạng mục: ${serviceText}`;
      }
    }

    function performSearch(query) {
      currentSearchQuery = query.trim().toLowerCase();
      activeProductCategory = 'all';
      filterProducts('all');
      document.getElementById('san-pham').scrollIntoView({ behavior: 'smooth' });
    }

    function resetSearch() {
      currentSearchQuery = '';
      document.getElementById('desktop-search-input').value = '';
      document.getElementById('mobile-search-input').value = '';
      renderProducts();
    }

    /* ==================== KHỞI TẠO SỰ KIỆN KHI TẢI TRANG ==================== */
    window.addEventListener('DOMContentLoaded', () => {
      renderServices();
      renderProjects();
      renderProducts();
      renderRealGallery();
      renderBlogPosts();
      updateCartUI();
      startHeroAutoplay();

      // Điều khiển Banner
      document.getElementById('hero-prev').addEventListener('click', () => {
        goToSlide(heroIndex - 1);
        startHeroAutoplay();
      });
      document.getElementById('hero-next').addEventListener('click', () => {
        goToSlide(heroIndex + 1);
        startHeroAutoplay();
      });
      document.querySelectorAll('.hero-dot').forEach(dot => {
        dot.addEventListener('click', () => {
          goToSlide(Number(dot.dataset.slide));
          startHeroAutoplay();
        });
      });

      // Hỗ trợ vuốt cảm ứng trên điện thoại cho Banner
      const sliderEl = document.getElementById('hero-slider');
      let touchStartX = 0;
      sliderEl.addEventListener('touchstart', e => {
        touchStartX = e.changedTouches[0].screenX;
        stopHeroAutoplay();
      }, { passive: true });
      sliderEl.addEventListener('touchend', e => {
        const diff = e.changedTouches[0].screenX - touchStartX;
        if (Math.abs(diff) > 40) {
          goToSlide(diff < 0 ? heroIndex + 1 : heroIndex - 1);
        }
        startHeroAutoplay();
      }, { passive: true });

      // Menu Mobile & Tìm kiếm Mobile
      document.getElementById('open-mobile-menu').addEventListener('click', openMobileMenu);
      document.getElementById('close-mobile-menu').addEventListener('click', closeMobileMenu);
      document.getElementById('mobile-drawer-overlay').addEventListener('click', closeMobileMenu);

      document.getElementById('toggle-mobile-search').addEventListener('click', () => {
        const bar = document.getElementById('mobile-search-bar');
        bar.classList.toggle('hidden');
        if (!bar.classList.contains('hidden')) {
          document.getElementById('mobile-search-input').focus();
        }
      });

      document.getElementById('desktop-search-form').addEventListener('submit', e => {
        e.preventDefault();
        performSearch(document.getElementById('desktop-search-input').value);
      });
      document.getElementById('mobile-search-form').addEventListener('submit', e => {
        e.preventDefault();
        performSearch(document.getElementById('mobile-search-input').value);
      });

      // Giỏ hàng
      document.getElementById('open-cart-btn').addEventListener('click', openCart);
      document.getElementById('close-cart-btn').addEventListener('click', closeCart);
      document.getElementById('cart-overlay').addEventListener('click', closeCart);

      // Đóng modal khi bấm ra ngoài
      document.getElementById('app-modal').addEventListener('click', e => {
        if (e.target.id === 'app-modal') closeModal();
      });

      // Xử lý Form báo giá
      document.getElementById('quote-form').addEventListener('submit', e => {
        e.preventDefault();
        const name = document.getElementById('q-name').value.trim();
        const phone = document.getElementById('q-phone').value.trim();
        const fb = document.getElementById('quote-feedback');
        fb.textContent = `Cảm ơn anh/chị ${name}! Minh Trần Garden đã nhận yêu cầu và sẽ liên hệ qua số ${phone} trong thời gian sớm nhất.`;
        fb.classList.remove('hidden');
        showToast('Gửi yêu cầu báo giá thành công!');
        e.target.reset();
      });

      // Nút lên đầu trang
      const btt = document.getElementById('back-to-top');
      window.addEventListener('scroll', () => {
        if (window.scrollY > 360) {
          btt.classList.remove('hidden');
          btt.classList.add('flex');
        } else {
          btt.classList.add('hidden');
          btt.classList.remove('flex');
        }
      });
      btt.addEventListener('click', () => window.scrollTo({ top: 0, behavior: 'smooth' }));
    });
  </script>
</body>
</html>
