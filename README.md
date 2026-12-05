[nh_ph_n_ph_i_i_n_gia_d_ng_ti_n_th_nh_index_html_admin_html.html](https://github.com/user-attachments/files/35899470/nh_ph_n_ph_i_i_n_gia_d_ng_ti_n_th_nh_index_html_admin_html.html)
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Nhà Phân Phối Điện Gia Dụng Tiến Thịnh - Bán Lẻ, Bán Sỉ, Đại Lý & Dự Án Toàn Quốc</title>
  <meta name="description" content="Tổng kho phân phối điện gia dụng đa thương hiệu Tiến Thịnh: Panasonic, Daikin, LG, Samsung, Electrolux, Toshiba, Sharp, Kangaroo, Sunhouse, Bosch, Philips, Mitsubishi." />
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: { sans: ['Inter', 'sans-serif'] },
          colors: {
            brand: {
              red: '#D32F2F',
              dark: '#B71C1C',
              light: '#FFEBEE',
              gray: '#F5F5F5',
              text: '#333333'
            }
          }
        }
      }
    };
  </script>
  <style>
    body { font-family: 'Inter', sans-serif; color: #333333; background-color: #F5F5F5; }
    .scrollbar-thin::-webkit-scrollbar { width: 6px; height: 6px; }
    .scrollbar-thin::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 9999px; }
    .line-clamp-2 { display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; }
    .line-clamp-3 { display: -webkit-box; -webkit-line-clamp: 3; -webkit-box-orient: vertical; overflow: hidden; }
    @media print {
      .no-print { display: none !important; }
      body { background: #fff !important; }
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- THANH CHUYỂN ĐỔI MÔI TRƯỜNG DEMO & SAO LƯU DỮ LIỆU -->
  <div class="bg-neutral-900 text-white text-xs py-2 px-3 sm:px-6 sticky top-0 z-50 shadow-md border-b border-neutral-700 no-print">
    <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
      <div class="flex items-center gap-2 flex-wrap">
        <span class="inline-flex items-center gap-1.5 bg-amber-500/20 text-amber-300 border border-amber-500/40 px-2.5 py-0.5 rounded-full text-[11px] font-semibold">
          <i class="fa-solid fa-database"></i> Demo LocalStorage Đồng Bộ
        </span>
        <span class="hidden xl:inline text-neutral-300 text-[11px]">Lưu ý: Bản demo chạy thuần frontend trên LocalStorage. Vận hành thực tế sử dụng Backend API, CSDL bảo mật & HTTPS.</span>
      </div>
      <div class="flex items-center gap-1.5 flex-wrap">
        <button id="btn-switch-store" onclick="AppRouter.switchMode('store')" class="px-3 py-1.5 rounded-lg font-bold text-xs transition flex items-center gap-1.5 bg-[#D32F2F] text-white shadow">
          <i class="fa-solid fa-store"></i> <span>1. Trang Khách Hàng (index.html)</span>
        </button>
        <button id="btn-switch-admin" onclick="AppRouter.switchMode('admin')" class="px-3 py-1.5 rounded-lg font-bold text-xs transition flex items-center gap-1.5 bg-neutral-700 hover:bg-neutral-600 text-neutral-200">
          <i class="fa-solid fa-user-shield"></i> <span>2. Quản Trị Admin (admin.html)</span>
        </button>
        <button onclick="StorageEngine.exportJSON()" title="Xuất sao lưu JSON" class="px-2.5 py-1.5 rounded-lg bg-neutral-800 hover:bg-neutral-700 text-emerald-300 text-xs border border-neutral-600">
          <i class="fa-solid fa-download"></i> <span class="hidden md:inline">Xuất JSON</span>
        </button>
        <label title="Nhập khôi phục JSON" class="cursor-pointer px-2.5 py-1.5 rounded-lg bg-neutral-800 hover:bg-neutral-700 text-sky-300 text-xs border border-neutral-600">
          <i class="fa-solid fa-upload"></i> <span class="hidden md:inline">Nhập JSON</span>
          <input type="file" accept=".json" onchange="StorageEngine.importJSON(event)" class="hidden" />
        </label>
        <button onclick="StorageEngine.confirmReset()" title="Đặt lại dữ liệu gốc" class="px-2.5 py-1.5 rounded-lg bg-neutral-800 hover:bg-red-900/60 text-amber-300 text-xs border border-neutral-600">
          <i class="fa-solid fa-rotate-left"></i> <span class="hidden md:inline">Đặt lại gốc</span>
        </button>
      </div>
    </div>
  </div>

  <!-- TOAST THÔNG BÁO -->
  <div id="toast-container" class="fixed bottom-4 right-4 z-[100] flex flex-col gap-2 max-w-sm w-full pointer-events-none px-4 sm:px-0"></div>

  <!-- ===================================================================== -->
  <!-- PHẦN 1: TRANG KHÁCH HÀNG (index.html)                                 -->
  <!-- ===================================================================== -->
  <div id="app-store" class="flex-1 flex flex-col">
    <!-- Thanh thông tin Topbar -->
    <div class="bg-[#B71C1C] text-white text-xs py-2 px-4">
      <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
        <div class="flex flex-wrap items-center gap-4">
          <span><i class="fa-solid fa-phone-volume mr-1.5"></i>Hotline: <strong id="store-top-hotline">1900 6868</strong></span>
          <span class="hidden sm:inline"><i class="fa-regular fa-clock mr-1.5"></i>Giờ làm việc: <span id="store-top-hours">07:30 - 21:00 (T2 - CN)</span></span>
        </div>
        <div class="flex items-center gap-3">
          <span id="store-top-notice" class="truncate max-w-xs sm:max-w-lg font-medium">
            <i class="fa-solid fa-tags mr-1"></i>Chiết khấu đại lý lên tới 25% • Giao hàng & lắp đặt miễn phí nội thành đơn từ 2.000.000đ
          </span>
        </div>
      </div>
    </div>

    <!-- Header chính -->
    <header class="bg-white shadow-sm border-b border-gray-200 relative z-30">
      <div class="max-w-7xl mx-auto px-4 py-3.5 flex flex-wrap items-center justify-between gap-3">
        <!-- Logo -->
        <a href="javascript:void(0)" onclick="CustomerService.navigate('home')" class="flex items-center gap-3 group">
          <div class="w-11 h-11 sm:w-12 sm:h-12 rounded-xl bg-gradient-to-br from-[#D32F2F] to-[#B71C1C] text-white flex items-center justify-center shadow-md group-hover:scale-105 transition">
            <i class="fa-solid fa-bolt text-xl sm:text-2xl"></i>
          </div>
          <div>
            <div class="text-lg sm:text-xl font-black tracking-tight text-[#D32F2F] leading-none">TIẾN THỊNH</div>
            <div class="text-[11px] sm:text-xs font-semibold text-gray-500 mt-1">TỔNG KHO ĐIỆN GIA DỤNG</div>
          </div>
        </a>

        <!-- Ô tìm kiếm realtime có gợi ý -->
        <div class="order-3 md:order-2 w-full md:flex-1 md:max-w-xl relative">
          <form onsubmit="ProductService.handleQuickSearchSubmit(event)" class="relative flex">
            <input id="header-search-input" type="text" autocomplete="off"
              oninput="ProductService.handleRealtimeSearch(this.value)"
              onfocus="ProductService.handleRealtimeSearch(this.value)"
              placeholder="Tìm tên sản phẩm, mã SP (TT-...), model, thương hiệu..."
              class="w-full pl-4 pr-12 py-2.5 text-sm bg-gray-50 border border-gray-300 rounded-l-xl focus:outline-none focus:border-[#D32F2F] focus:bg-white transition" />
            <button type="submit" class="px-5 bg-[#D32F2F] hover:bg-[#B71C1C] text-white rounded-r-xl font-medium text-sm transition flex items-center justify-center">
              <i class="fa-solid fa-magnifying-glass"></i>
            </button>
          </form>
          <!-- Dropdown gợi ý tìm kiếm realtime -->
          <div id="realtime-search-dropdown" class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white rounded-2xl shadow-2xl border border-gray-200 max-h-96 overflow-y-auto z-50 divide-y divide-gray-100"></div>
        </div>

        <!-- Tài khoản & Giỏ hàng -->
        <div class="order-2 md:order-3 flex items-center gap-2 sm:gap-3">
          <button onclick="CustomerService.openOrderLookupModal()" title="Tra cứu đơn hàng" class="hidden sm:flex items-center gap-1.5 px-3 py-2 rounded-xl border border-gray-200 hover:border-[#D32F2F] text-xs font-semibold text-gray-700 hover:text-[#D32F2F] transition">
            <i class="fa-solid fa-truck-fast text-[#D32F2F]"></i>
            <span>Tra đơn</span>
          </button>

          <button onclick="CustomerService.openAuthModal()" class="flex items-center gap-2 px-3 py-2 rounded-xl border border-gray-200 hover:border-[#D32F2F] hover:bg-red-50/40 text-sm transition">
            <i class="fa-regular fa-user text-[#D32F2F] text-base"></i>
            <div class="text-left hidden sm:block">
              <div class="text-[10px] text-gray-500 leading-none">Khách hàng</div>
              <div id="header-account-label" class="font-bold text-gray-800 text-xs mt-0.5 max-w-[110px] truncate">Đăng nhập / ĐK</div>
            </div>
          </button>

          <button onclick="CartService.openDrawer()" class="relative flex items-center gap-2 px-3.5 py-2.5 rounded-xl bg-[#D32F2F] hover:bg-[#B71C1C] text-white text-sm font-bold shadow-sm transition">
            <i class="fa-solid fa-cart-shopping text-base"></i>
            <span class="hidden sm:inline">Giỏ hàng</span>
            <span id="cart-badge-count" class="bg-white text-[#D32F2F] text-xs font-black px-1.5 py-0.5 rounded-full min-w-[20px] text-center">0</span>
          </button>
        </div>
      </div>

      <!-- Menu điều hướng 8 mục -->
      <nav class="bg-white border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4 overflow-x-auto scrollbar-thin">
          <ul class="flex items-center gap-1 sm:gap-1.5 py-2 text-xs sm:text-sm font-semibold whitespace-nowrap">
            <li><button onclick="CustomerService.navigate('home')" data-nav="home" class="store-nav-link px-3.5 py-2 rounded-lg text-[#D32F2F] bg-red-50 font-bold">Trang chủ</button></li>
            <li><button onclick="CustomerService.navigate('products')" data-nav="products" class="store-nav-link px-3.5 py-2 rounded-lg text-gray-700 hover:text-[#D32F2F] hover:bg-gray-50">Sản phẩm</button></li>
            <li><button onclick="CustomerService.navigate('brands')" data-nav="brands" class="store-nav-link px-3.5 py-2 rounded-lg text-gray-700 hover:text-[#D32F2F] hover:bg-gray-50">Thương hiệu</button></li>
            <li><button onclick="CustomerService.navigate('promo')" data-nav="promo" class="store-nav-link px-3.5 py-2 rounded-lg text-gray-700 hover:text-[#D32F2F] hover:bg-gray-50"><i class="fa-solid fa-fire text-[#D32F2F] mr-1"></i>Khuyến mãi</button></li>
            <li><button onclick="CustomerService.navigate('wholesale')" data-nav="wholesale" class="store-nav-link px-3.5 py-2 rounded-lg text-gray-700 hover:text-[#D32F2F] hover:bg-gray-50">Mua sỉ - Đại lý</button></li>
            <li><button onclick="CustomerService.navigate('warranty')" data-nav="warranty" class="store-nav-link px-3.5 py-2 rounded-lg text-gray-700 hover:text-[#D32F2F] hover:bg-gray-50">Tra cứu bảo hành</button></li>
            <li><button onclick="CustomerService.navigate('news')" data-nav="news" class="store-nav-link px-3.5 py-2 rounded-lg text-gray-700 hover:text-[#D32F2F] hover:bg-gray-50">Tin tức & Tư vấn</button></li>
            <li><button onclick="CustomerService.navigate('contact')" data-nav="contact" class="store-nav-link px-3.5 py-2 rounded-lg text-gray-700 hover:text-[#D32F2F] hover:bg-gray-50">Giới thiệu & Liên hệ</button></li>
          </ul>
        </div>
      </nav>
    </header>

    <!-- NỘI DUNG CHÍNH TRANG KHÁCH HÀNG -->
    <main id="store-main-content" class="flex-1 max-w-7xl w-full mx-auto px-4 py-6"></main>

    <!-- Footer Trang Khách Hàng -->
    <footer class="bg-[#222222] text-gray-300 mt-14 border-t-4 border-[#D32F2F]">
      <div class="max-w-7xl mx-auto px-4 py-10 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 text-sm">
        <div>
          <div class="flex items-center gap-2.5 mb-4">
            <div class="w-9 h-9 rounded-lg bg-[#D32F2F] text-white flex items-center justify-center font-bold">
              <i class="fa-solid fa-bolt"></i>
            </div>
            <span class="text-base font-black text-white">ĐIỆN GIA DỤNG TIẾN THỊNH</span>
          </div>
          <p class="text-gray-400 text-xs leading-relaxed mb-3">
            Nhà phân phối ủy quyền thiết bị điện lạnh, điện gia dụng chính hãng đa thương hiệu. Phục vụ tận tâm khách hàng tiêu dùng, hệ thống đại lý, cửa hàng điện máy và nhà thầu dự án toàn quốc.
          </p>
          <div class="bg-neutral-800 border border-neutral-700 rounded-xl p-3 text-[11px] text-amber-300 leading-relaxed">
            <i class="fa-solid fa-circle-info mr-1"></i> <strong>Giới hạn bản Demo:</strong> Toàn bộ dữ liệu chạy trên LocalStorage trình duyệt. Vận hành thực tế triển khai trên máy chủ Backend, CSDL bảo mật, xác thực API & chứng chỉ HTTPS.
          </div>
        </div>

        <div>
          <h4 class="text-white font-bold uppercase tracking-wider text-xs mb-4">Thông Tin Tổng Kho</h4>
          <ul class="space-y-2.5 text-xs text-gray-300">
            <li><i class="fa-solid fa-location-dot text-[#D32F2F] w-4"></i> <span id="footer-address">Số 188 Đường Giải Phóng, Quận Hoàng Mai, Hà Nội</span></li>
            <li><i class="fa-solid fa-phone text-[#D32F2F] w-4"></i> Hotline: <strong id="footer-hotline" class="text-white">1900 6868</strong></li>
            <li><i class="fa-solid fa-envelope text-[#D32F2F] w-4"></i> Email: <span id="footer-email">cskh@tienthinhgiadung.vn</span></li>
            <li><i class="fa-solid fa-clock text-[#D32F2F] w-4"></i> Giờ làm việc: <span id="footer-hours">07:30 - 21:00 (Thứ 2 - Chủ Nhật)</span></li>
          </ul>
        </div>

        <div>
          <h4 class="text-white font-bold uppercase tracking-wider text-xs mb-4">Ngành Hàng Phân Phối</h4>
          <ul class="space-y-2 text-xs text-gray-400">
            <li><a href="javascript:void(0)" onclick="ProductService.filterByCategory('CAT01')" class="hover:text-white transition">Tủ lạnh & Tủ đông</a></li>
            <li><a href="javascript:void(0)" onclick="ProductService.filterByCategory('CAT02')" class="hover:text-white transition">Máy giặt & Máy sấy</a></li>
            <li><a href="javascript:void(0)" onclick="ProductService.filterByCategory('CAT03')" class="hover:text-white transition">Điều hòa & Quạt điện</a></li>
            <li><a href="javascript:void(0)" onclick="ProductService.filterByCategory('CAT04')" class="hover:text-white transition">Bếp từ, Bếp điện & Nồi cơm điện</a></li>
            <li><a href="javascript:void(0)" onclick="ProductService.filterByCategory('CAT06')" class="hover:text-white transition">Máy lọc nước & Máy lọc không khí</a></li>
          </ul>
        </div>

        <div>
          <h4 class="text-white font-bold uppercase tracking-wider text-xs mb-4">Chính Sách & Dịch Vụ</h4>
          <ul class="space-y-2 text-xs text-gray-400">
            <li><a href="javascript:void(0)" onclick="CustomerService.navigate('warranty')" class="hover:text-white transition">Tra cứu & Yêu cầu bảo hành điện tử</a></li>
            <li><a href="javascript:void(0)" onclick="CustomerService.navigate('wholesale')" class="hover:text-white transition">Đăng ký Đại lý & Báo giá sỉ B2B</a></li>
            <li><a href="javascript:void(0)" onclick="CustomerService.openPolicyModal('shipping')" class="hover:text-white transition">Chính sách giao hàng & lắp đặt</a></li>
            <li><a href="javascript:void(0)" onclick="CustomerService.openPolicyModal('return')" class="hover:text-white transition">Chính sách đổi trả 30 ngày</a></li>
            <li><a href="javascript:void(0)" onclick="CustomerService.openPolicyModal('privacy')" class="hover:text-white transition">Điều khoản sử dụng & Bảo mật</a></li>
            <li><a href="javascript:void(0)" onclick="CustomerService.openOrderLookupModal()" class="text-red-400 hover:text-red-300 font-bold transition"><i class="fa-solid fa-magnifying-glass mr-1"></i>Tra cứu đơn hàng trực tuyến</a></li>
          </ul>
        </div>
      </div>
      <div class="bg-[#181818] py-4 px-4 text-center text-xs text-gray-500 border-t border-neutral-800">
        © 2026 Nhà Phân Phối Điện Gia Dụng Tiến Thịnh. Kiến trúc mô-đun tích hợp index.html & admin.html.
      </div>
    </footer>
  </div>

  <!-- ===================================================================== -->
  <!-- PHẦN 2: TRANG QUẢN TRỊ ADMIN (admin.html)                             -->
  <!-- ===================================================================== -->
  <div id="app-admin" class="hidden flex-1 flex flex-col bg-gray-100">
    <!-- Màn hình đăng nhập Admin -->
    <div id="admin-login-screen" class="flex-1 flex items-center justify-center p-4">
      <div class="bg-white rounded-2xl shadow-xl border border-gray-200 max-w-lg w-full overflow-hidden">
        <div class="bg-gradient-to-r from-[#B71C1C] to-[#D32F2F] p-6 text-white text-center">
          <div class="w-14 h-14 rounded-2xl bg-white/15 backdrop-blur flex items-center justify-center mx-auto mb-3 text-2xl">
            <i class="fa-solid fa-user-shield"></i>
          </div>
          <h1 class="text-xl font-black">QUẢN TRỊ HỆ THỐNG TIẾN THỊNH</h1>
          <p class="text-xs text-red-100 mt-1">Đăng nhập theo vai trò để kiểm thử phân quyền nghiệp vụ</p>
        </div>

        <form onsubmit="AdminService.handleLogin(event)" class="p-6 space-y-4">
          <div class="bg-amber-50 border border-amber-200 rounded-xl p-3 text-xs text-amber-800">
            <strong><i class="fa-solid fa-shield-halved mr-1"></i>Bảo mật Frontend Demo:</strong> Không lưu mật khẩu dạng văn bản rõ trong LocalStorage. Chọn nhanh một trong 5 tài khoản nhân sự bên dưới để kiểm thử phân quyền thực thi trên toàn bộ Admin.
          </div>

          <div>
            <label class="block text-xs font-bold text-gray-700 mb-1.5">Chọn tài khoản demo theo vai trò phân quyền:</label>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
              <button type="button" onclick="AdminService.fillDemoRole('admin@tienthinh.vn')" class="text-left p-2.5 rounded-xl border border-gray-200 hover:border-[#D32F2F] hover:bg-red-50/40 text-xs transition">
                <div class="font-bold text-[#D32F2F]">1. Admin (Toàn quyền)</div>
                <div class="text-[11px] text-gray-500">admin@tienthinh.vn</div>
              </button>
              <button type="button" onclick="AdminService.fillDemoRole('ha.sales@tienthinh.vn')" class="text-left p-2.5 rounded-xl border border-gray-200 hover:border-[#D32F2F] hover:bg-red-50/40 text-xs transition">
                <div class="font-bold text-gray-800">2. Quản lý bán hàng</div>
                <div class="text-[11px] text-gray-500">Đơn hàng, Báo giá, Đại lý, KH</div>
              </button>
              <button type="button" onclick="AdminService.fillDemoRole('kho@tienthinh.vn')" class="text-left p-2.5 rounded-xl border border-gray-200 hover:border-[#D32F2F] hover:bg-red-50/40 text-xs transition">
                <div class="font-bold text-gray-800">3. Nhân viên kho</div>
                <div class="text-[11px] text-gray-500">Kho hàng, Nhập/Xuất, NCC</div>
              </button>
              <button type="button" onclick="AdminService.fillDemoRole('baohanh@tienthinh.vn')" class="text-left p-2.5 rounded-xl border border-gray-200 hover:border-[#D32F2F] hover:bg-red-50/40 text-xs transition">
                <div class="font-bold text-gray-800">4. Nhân viên bảo hành</div>
                <div class="text-[11px] text-gray-500">Bảo hành, Liên hệ CSKH</div>
              </button>
              <button type="button" onclick="AdminService.fillDemoRole('noidung@tienthinh.vn')" class="sm:col-span-2 text-left p-2.5 rounded-xl border border-gray-200 hover:border-[#D32F2F] hover:bg-red-50/40 text-xs transition">
                <div class="font-bold text-gray-800">5. Nhân viên nội dung</div>
                <div class="text-[11px] text-gray-500">Sản phẩm, Danh mục, Thương hiệu, Banner & Tin tức</div>
              </button>
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-bold text-gray-700 mb-1">Email đăng nhập <span class="text-red-600">*</span></label>
              <input id="admin-login-user" type="email" value="admin@tienthinh.vn" required
                class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl focus:outline-none focus:border-[#D32F2F]" />
            </div>
            <div>
              <label class="block text-xs font-bold text-gray-700 mb-1">Mã xác thực Demo <span class="text-red-600">*</span></label>
              <input id="admin-login-pass" type="password" value="Demo@123" required
                class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl focus:outline-none focus:border-[#D32F2F]" />
            </div>
          </div>

          <div id="admin-login-error" class="hidden text-xs text-red-600 bg-red-50 border border-red-200 p-2.5 rounded-xl"></div>

          <button type="submit" class="w-full py-3 bg-[#D32F2F] hover:bg-[#B71C1C] text-white font-extrabold rounded-xl shadow transition text-sm">
            <i class="fa-solid fa-right-to-bracket mr-1.5"></i> Đăng nhập vào Bảng điều khiển
          </button>

          <button type="button" onclick="AppRouter.switchMode('store')" class="w-full py-2 text-xs text-gray-600 hover:text-[#D32F2F] font-semibold">
            ← Quay lại Trang Khách Hàng (index.html)
          </button>
        </form>
      </div>
    </div>

    <!-- Giao diện Workspace Admin sau khi đăng nhập -->
    <div id="admin-workspace" class="hidden flex-1 flex min-h-0">
      <!-- Sidebar 18 phân hệ Admin -->
      <aside class="w-64 bg-[#1F242B] text-gray-300 flex-shrink-0 flex-col hidden lg:flex">
        <div class="p-4 border-b border-gray-700 flex items-center gap-3">
          <div class="w-9 h-9 rounded-lg bg-[#D32F2F] text-white flex items-center justify-center font-bold">
            <i class="fa-solid fa-bolt"></i>
          </div>
          <div>
            <div class="text-sm font-black text-white leading-tight">TIẾN THỊNH ADMIN</div>
            <div class="text-[11px] text-gray-400">Hệ thống quản trị ERP</div>
          </div>
        </div>

        <div id="admin-sidebar-menu" class="flex-1 overflow-y-auto scrollbar-thin p-2.5 space-y-0.5 text-xs font-medium">
          <!-- Render động theo quyền của nhân viên đăng nhập -->
        </div>
      </aside>

      <!-- Khu vực làm việc bên phải -->
      <div class="flex-1 flex flex-col min-w-0">
        <!-- Header Admin -->
        <header class="bg-white border-b border-gray-200 px-4 py-3 flex items-center justify-between gap-3">
          <div class="flex items-center gap-3">
            <button onclick="document.getElementById('admin-mobile-drawer').classList.toggle('hidden')" class="lg:hidden p-2 rounded-lg border border-gray-200 text-gray-700">
              <i class="fa-solid fa-bars"></i>
            </button>
            <div>
              <h2 id="admin-page-title" class="text-base sm:text-lg font-extrabold text-gray-800">Dashboard Tổng quan</h2>
              <p id="admin-page-desc" class="text-xs text-gray-500 hidden sm:block">Theo dõi hoạt động phân phối, đơn hàng và tồn kho</p>
            </div>
          </div>

          <div class="flex items-center gap-2 sm:gap-3">
            <button onclick="AppRouter.switchMode('store')" class="px-3 py-1.5 rounded-lg border border-gray-300 hover:border-[#D32F2F] text-xs font-bold text-gray-700 hover:text-[#D32F2F] transition">
              <i class="fa-solid fa-arrow-up-right-from-square mr-1"></i> <span class="hidden sm:inline">Trang Khách</span>
            </button>
            <div class="flex items-center gap-2 bg-gray-100 px-3 py-1.5 rounded-lg text-xs">
              <i class="fa-solid fa-circle-user text-[#D32F2F] text-sm"></i>
              <span id="admin-current-user" class="font-bold text-gray-800">Admin</span>
            </div>
            <button onclick="AdminService.handleLogout()" class="px-3 py-1.5 rounded-lg bg-red-50 hover:bg-red-100 text-[#D32F2F] text-xs font-bold transition">
              <i class="fa-solid fa-power-off mr-1"></i> <span class="hidden sm:inline">Đăng xuất</span>
            </button>
          </div>
        </header>

        <!-- Menu mobile cho Admin -->
        <div id="admin-mobile-drawer" class="hidden lg:hidden bg-[#1F242B] text-white p-3 border-b border-gray-700 max-h-72 overflow-y-auto"></div>

        <!-- Nội dung chính Admin -->
        <main id="admin-main-content" class="flex-1 p-4 sm:p-6 overflow-y-auto"></main>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- DRAWER GIỎ HÀNG & MODAL ĐA NĂNG                                       -->
  <!-- ===================================================================== -->
  <div id="cart-drawer" class="fixed inset-0 z-50 hidden">
    <div onclick="CartService.closeDrawer()" class="absolute inset-0 bg-black/50 backdrop-blur-xs"></div>
    <div class="absolute right-0 top-0 bottom-0 w-full max-w-md bg-white shadow-2xl flex flex-col">
      <div class="p-4 bg-[#D32F2F] text-white flex items-center justify-between">
        <h3 class="font-extrabold text-base flex items-center gap-2"><i class="fa-solid fa-cart-shopping"></i> Giỏ Hàng Tiến Thịnh</h3>
        <button onclick="CartService.closeDrawer()" class="w-8 h-8 rounded-lg hover:bg-white/20 flex items-center justify-center"><i class="fa-solid fa-xmark"></i></button>
      </div>
      <div id="cart-drawer-body" class="flex-1 overflow-y-auto p-4 space-y-3 scrollbar-thin"></div>
      <div id="cart-drawer-footer" class="p-4 border-t border-gray-200 bg-gray-50"></div>
    </div>
  </div>

  <div id="universal-modal" class="fixed inset-0 z-50 hidden overflow-y-auto">
    <div onclick="UIHelper.closeModal()" class="fixed inset-0 bg-black/60 backdrop-blur-xs"></div>
    <div class="relative min-h-screen flex items-center justify-center p-4">
      <div id="universal-modal-box" class="relative bg-white rounded-2xl shadow-2xl max-w-3xl w-full overflow-hidden border border-gray-200">
        <div class="px-5 py-4 border-b border-gray-200 flex items-center justify-between bg-gray-50">
          <h3 id="universal-modal-title" class="font-extrabold text-base sm:text-lg text-gray-800">Tiêu đề</h3>
          <button onclick="UIHelper.closeModal()" class="w-8 h-8 rounded-lg hover:bg-gray-200 text-gray-600 flex items-center justify-center">
            <i class="fa-solid fa-xmark"></i>
          </button>
        </div>
        <div id="universal-modal-body" class="p-5 max-h-[84vh] overflow-y-auto scrollbar-thin"></div>
      </div>
    </div>
  </div>

  <script>
    // =========================================================================
    // MÔ-ĐUN 1: UIHelper & AuditLogger (TIỆN ÍCH GIAO DIỆN & NHẬT KÝ HỆ THỐNG)
    // =========================================================================
    const UIHelper = {
      formatVND(amount) {
        if (amount === null || amount === undefined || isNaN(amount)) return 'Liên hệ';
        return Number(amount).toLocaleString('vi-VN') + 'đ';
      },
      genId(prefix) {
        const rand = Math.floor(100 + Math.random() * 900);
        const sec = String(Date.now()).slice(-4);
        return `${prefix}2026${sec}${rand}`.slice(0, 13);
      },
      now() {
        const d = new Date();
        const pad = (n) => String(n).padStart(2, '0');
        return `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())} ${pad(d.getHours())}:${pad(d.getMinutes())}`;
      },
      today() {
        return this.now().slice(0, 10);
      },
      toast(message, type = 'success') {
        const container = document.getElementById('toast-container');
        const el = document.createElement('div');
        const styles = {
          success: 'bg-emerald-600 text-white border-emerald-700',
          error: 'bg-red-600 text-white border-red-700',
          info: 'bg-slate-800 text-white border-slate-900',
          warning: 'bg-amber-500 text-gray-900 border-amber-600'
        };
        const icons = {
          success: 'fa-circle-check',
          error: 'fa-circle-exclamation',
          info: 'fa-circle-info',
          warning: 'fa-triangle-exclamation'
        };
        el.className = `pointer-events-auto flex items-center gap-2.5 px-4 py-3 rounded-xl shadow-lg border text-xs sm:text-sm font-semibold transition duration-300 ${styles[type] || styles.info}`;
        el.innerHTML = `<i class="fa-solid ${icons[type] || icons.info} text-base"></i><span class="flex-1">${message}</span>`;
        container.appendChild(el);
        setTimeout(() => {
          el.style.opacity = '0';
          el.style.transform = 'translateY(8px)';
          setTimeout(() => el.remove(), 300);
        }, 3500);
      },
      openModal(title, htmlContent, maxWidthClass = 'max-w-3xl') {
        const box = document.getElementById('universal-modal-box');
        box.className = `relative bg-white rounded-2xl shadow-2xl ${maxWidthClass} w-full overflow-hidden border border-gray-200`;
        document.getElementById('universal-modal-title').innerHTML = title;
        document.getElementById('universal-modal-body').innerHTML = htmlContent;
        document.getElementById('universal-modal').classList.remove('hidden');
      },
      closeModal() {
        document.getElementById('universal-modal').classList.add('hidden');
      },
      escapeHTML(str) {
        if (!str) return '';
        return String(str).replace(/[&<>"']/g, m => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[m]));
      },
      renderProductSVG(p, sizeClass = 'w-24 h-24') {
        // Tạo hình minh họa SVG sắc nét theo từng ngành hàng & màu thương hiệu
        return `
          <div class="${sizeClass} rounded-2xl flex items-center justify-center text-white shadow-md relative overflow-hidden" style="background: linear-gradient(135deg, ${p.imgColor}, #111827);">
            <svg viewBox="0 0 64 64" class="w-3/5 h-3/5 opacity-20 absolute -right-2 -bottom-2" fill="currentColor">
              <circle cx="32" cy="32" r="28" />
            </svg>
            <i class="fa-solid ${p.icon || 'fa-plug'} text-3xl sm:text-4xl relative z-10"></i>
          </div>
        `;
      }
    };

    const AuditLogger = {
      log(actor, moduleName, actionDetail) {
        DB.auditLogs = DB.auditLogs || [];
        DB.auditLogs.unshift({
          id: UIHelper.genId('LOG'),
          time: UIHelper.now(),
          actor: actor || 'Hệ thống',
          module: moduleName,
          detail: actionDetail
        });
        if (DB.auditLogs.length > 100) DB.auditLogs.pop();
      }
    };

    // =========================================================================
    // MÔ-ĐUN 2: StorageEngine (DỮ LIỆU KHỞI TẠO PHONG PHÚ & ĐỒNG BỘ LOCALSTORAGE)
    // =========================================================================
    const StorageEngine = {
      KEY: 'TIENTHINH_ENTERPRISE_DB_V2',

      getDefaultData() {
        return {
          settings: {
            storeName: 'Nhà Phân Phối Điện Gia Dụng Tiến Thịnh',
            hotline: '1900 6868',
            email: 'cskh@tienthinhgiadung.vn',
            address: 'Số 188 Đường Giải Phóng, Quận Hoàng Mai, Hà Nội',
            hours: '07:30 - 21:00 (Thứ 2 - Chủ Nhật)',
            notice: 'Chiết khấu đại lý lên tới 25% • Giao hàng & lắp đặt miễn phí nội thành đơn từ 2.000.000đ',
            bankInfo: 'Ngân hàng Vietcombank - CN Hà Nội | STK: 0011009988776 | Chủ TK: CONG TY TNHH PHAN PHOI DIEN GIA DUNG TIEN THINH',
            policyShipping: 'Giao hàng siêu tốc 2-4h tại nội thành Hà Nội & TP.HCM. Hỗ trợ giao chành xe, xe tải liên tỉnh cho đại lý và công trình trên 63 tỉnh thành.',
            policyReturn: 'Đổi mới 1-1 trong vòng 30 ngày đầu tiên nếu phát sinh lỗi kỹ thuật từ nhà sản xuất (sản phẩm còn nguyên thùng, đầy đủ phụ kiện và phiếu bảo hành).',
            policyWarranty: '100% sản phẩm phân phối tại Tiến Thịnh là hàng chính hãng mới 100%, kích hoạt bảo hành điện tử toàn quốc tại trung tâm bảo hành ủy quyền của hãng.',
            policyPrivacy: 'Tiến Thịnh cam kết bảo mật tuyệt đối thông tin cá nhân, thông tin doanh nghiệp và lịch sử giao dịch của khách hàng & đối tác đại lý.'
          },
          categories: [
            { id: 'CAT01', name: 'Tủ lạnh & Tủ đông', parentId: null, icon: 'fa-snowflake', desc: 'Tủ lạnh Inverter, Side by Side, Multidoor, tủ đông trưng bày & bảo quản', order: 1, active: true },
            { id: 'CAT02', name: 'Máy giặt & Máy sấy', parentId: null, icon: 'fa-shirt', desc: 'Máy giặt cửa trước AI DD, máy giặt cửa trên, máy sấy bơm nhiệt Heatpump', order: 2, active: true },
            { id: 'CAT03', name: 'Điều hòa & Quạt điện', parentId: null, icon: 'fa-wind', desc: 'Điều hòa 1 chiều, 2 chiều Inverter tiết kiệm điện, quạt điều hòa hơi nước', order: 3, active: true },
            { id: 'CAT04', name: 'Bếp từ, Bếp điện & Nồi cơm', parentId: null, icon: 'fa-fire-burner', desc: 'Bếp từ đôi, bếp điện từ lắp âm, nồi cơm điện cao tần IH', order: 4, active: true },
            { id: 'CAT05', name: 'Lò vi sóng & Máy hút bụi', parentId: null, icon: 'fa-broom', desc: 'Lò vi sóng điện tử có nướng, robot hút bụi lau nhà thông minh', order: 5, active: true },
            { id: 'CAT06', name: 'Máy lọc nước & Lọc không khí', parentId: null, icon: 'fa-droplet', desc: 'Máy lọc nước RO Hydrogen nóng lạnh, máy lọc không khí bù ẩm HEPA', order: 6, active: true },
            { id: 'CAT07', name: 'Thiết bị gia dụng khác', parentId: null, icon: 'fa-blender', desc: 'Nồi chiên không dầu, ấm đun siêu tốc, máy xay ép, bàn là hơi nước', order: 7, active: true }
          ],
          brands: [
            { id: 'BR01', name: 'Panasonic', country: 'Nhật Bản', website: 'https://panasonic.com/vn', desc: 'Tập đoàn điện tử & điện gia dụng hàng đầu Nhật Bản', active: true },
            { id: 'BR02', name: 'Daikin', country: 'Nhật Bản', website: 'https://daikin.com.vn', desc: 'Chuyên gia điều hòa không khí thương mại và dân dụng', active: true },
            { id: 'BR03', name: 'LG', country: 'Hàn Quốc', website: 'https://lg.com/vn', desc: 'Công nghệ giặt sấy AI DD và điện lạnh thông minh ThinQ', active: true },
            { id: 'BR04', name: 'Samsung', country: 'Hàn Quốc', website: 'https://samsung.com/vn', desc: 'Thiết bị gia dụng Bespoke sang trọng, tiết kiệm năng lượng', active: true },
            { id: 'BR05', name: 'Electrolux', country: 'Thụy Điển', website: 'https://electrolux.vn', desc: 'Thiết bị chăm sóc quần áo và nhà bếp chuẩn Bắc Âu', active: true },
            { id: 'BR06', name: 'Toshiba', country: 'Nhật Bản', website: 'https://toshiba-lifestyle.com/vn', desc: 'Nồi cơm cao tần và điện lạnh bền bỉ Nhật Bản', active: true },
            { id: 'BR07', name: 'Sharp', country: 'Nhật Bản', website: 'https://vn.sharp', desc: 'Công nghệ diệt khuẩn Plasmacluster Ion độc quyền', active: true },
            { id: 'BR08', name: 'Kangaroo', country: 'Việt Nam', website: 'https://kangaroo.vn', desc: 'Tập đoàn gia dụng và máy lọc nước Hydrogen hàng đầu Việt Nam', active: true },
            { id: 'BR09', name: 'Sunhouse', country: 'Việt Nam', website: 'https://sunhouse.com.vn', desc: 'Thương hiệu thiết bị nhà bếp quốc dân Việt Nam', active: true },
            { id: 'BR10', name: 'Bosch', country: 'Đức', website: 'https://bosch-home.com.vn', desc: 'Thiết bị bếp từ, máy rửa bát cao cấp nhập khẩu châu Âu', active: true },
            { id: 'BR11', name: 'Philips', country: 'Hà Lan', website: 'https://philips.com.vn', desc: 'Gia dụng nhà bếp, nồi chiên không dầu Rapid Air và chăm sóc nhà cửa', active: true },
            { id: 'BR12', name: 'Mitsubishi Electric', country: 'Nhật Bản', website: 'https://mitsubishi-electric.vn', desc: 'Tủ lạnh và điều hòa siêu bền, vận hành êm ái', active: true }
          ],
          products: [
            {
              id: 'SP001', code: 'TT-TL-001', name: 'Tủ lạnh Panasonic Inverter 325 Lít NR-BC361VGMV',
              catId: 'CAT01', brandId: 'BR01', model: 'NR-BC361VGMV',
              costPrice: 11200000, retailPrice: 14500000, dealerPrice: 12200000, promoPrice: 13290000,
              stock: 22, lowStockAlert: 5, warrantyMonths: 24, status: 'active', featured: true,
              origin: 'Việt Nam', power: 'Dung tích 325 Lít • Công suất ~95W', dimensions: '601 x 656 x 1785 mm', weight: '61 kg',
              specs: 'Ngăn đông mềm chuẩn -3°C Prime Fresh+, Công nghệ diệt khuẩn Blue Ag+, Cảm biến Econavi tiết kiệm điện.',
              desc: 'Tủ lạnh ngăn đá dưới mặt gương đen sang trọng, bảo quản thịt cá tươi ngon suốt 7 ngày không cần rã đông.',
              seoTitle: 'Tủ lạnh Panasonic Inverter 325L NR-BC361VGMV Chính Hãng', seoSlug: 'tu-lanh-panasonic-nr-bc361vgmv',
              imgColor: '#1E3A8A', icon: 'fa-snowflake'
            },
            {
              id: 'SP002', code: 'TT-TL-002', name: 'Tủ lạnh Samsung Bespoke Inverter 488 Lít RF48A4000B4/SV',
              catId: 'CAT01', brandId: 'BR04', model: 'RF48A4000B4/SV',
              costPrice: 15800000, retailPrice: 21490000, dealerPrice: 17200000, promoPrice: 18490000,
              stock: 11, lowStockAlert: 4, warrantyMonths: 24, status: 'active', featured: true,
              origin: 'Trung Quốc', power: 'Dung tích 488 Lít • 2 dàn lạnh độc lập', dimensions: '833 x 740 x 1793 mm', weight: '99 kg',
              specs: 'Thiết kế Multidoor 4 cánh mặt thép không gỉ, Công nghệ Twin Cooling Plus giữ ẩm 70%, Làm lạnh nhanh Power Cool.',
              desc: 'Tủ lạnh 4 cửa dung tích lớn phù hợp gia đình đông thành viên, ngăn lạnh rộng rãi dễ sắp xếp thực phẩm.',
              seoTitle: 'Tủ lạnh Samsung 4 cánh 488L RF48A4000B4/SV', seoSlug: 'tu-lanh-samsung-rf48a4000b4',
              imgColor: '#1F2937', icon: 'fa-snowflake'
            },
            {
              id: 'SP003', code: 'TT-TL-003', name: 'Tủ đông Sanaky / Mitsubishi Inverter 280 Lít VH-2899W3',
              catId: 'CAT01', brandId: 'BR12', model: 'MF-U14D-G1',
              costPrice: 6900000, retailPrice: 8900000, dealerPrice: 7450000, promoPrice: null,
              stock: 15, lowStockAlert: 4, warrantyMonths: 24, status: 'active', featured: false,
              origin: 'Nhật Bản', power: 'Dung tích 144 Lít (Tủ đông đứng 5 ngăn)', dimensions: '480 x 586 x 1291 mm', weight: '37 kg',
              specs: 'Tủ đông đứng thiết kế 5 ngăn riêng biệt chống lẫn mùi, Cấp đông nhanh, Vận hành siêu êm 22dB.',
              desc: 'Giải pháp trữ đông gọn gàng cho căn hộ chung cư và cửa hàng thực phẩm sạch.',
              seoTitle: 'Tủ đông đứng Mitsubishi Electric MF-U14D-G1', seoSlug: 'tu-dong-mitsubishi-mf-u14d',
              imgColor: '#0F172A', icon: 'fa-icicles'
            },
            {
              id: 'SP004', code: 'TT-MG-004', name: 'Máy giặt LG AI DD Inverter 10 kg FV1410S4P',
              catId: 'CAT02', brandId: 'BR03', model: 'FV1410S4P',
              costPrice: 8400000, retailPrice: 11490000, dealerPrice: 9200000, promoPrice: 9990000,
              stock: 19, lowStockAlert: 5, warrantyMonths: 24, status: 'active', featured: true,
              origin: 'Việt Nam', power: 'Khối lượng giặt 10 kg • 2000W', dimensions: '600 x 565 x 850 mm', weight: '66 kg',
              specs: 'Động cơ truyền động trực tiếp AI DD bảo vệ sợi vải 18%, Giặt hơi nước Steam diệt 99.9% vi khuẩn, Điều khiển từ xa ThinQ.',
              desc: 'Máy giặt lồng ngang màu xám bạc sang trọng, vận hành êm ái và bền bỉ vượt trội.',
              seoTitle: 'Máy giặt LG Inverter 10kg FV1410S4P', seoSlug: 'may-giat-lg-fv1410s4p',
              imgColor: '#374151', icon: 'fa-shirt'
            },
            {
              id: 'SP005', code: 'TT-MS-005', name: 'Máy sấy bơm nhiệt Electrolux 9 kg EDH903R7WC',
              catId: 'CAT02', brandId: 'BR05', model: 'EDH903R7WC',
              costPrice: 14200000, retailPrice: 18990000, dealerPrice: 15500000, promoPrice: 16890000,
              stock: 8, lowStockAlert: 3, warrantyMonths: 24, status: 'active', featured: false,
              origin: 'Ba Lan', power: 'Khối lượng sấy 9 kg • Công nghệ Heatpump 800W', dimensions: '596 x 662 x 850 mm', weight: '49 kg',
              specs: 'Công nghệ sấy bơm nhiệt giảm 50% điện năng, Cảm biến 3DSense sấy khô đồng đều áo phao, Chống nhăn ColourCare.',
              desc: 'Máy sấy quần áo cao cấp chuẩn châu Âu giúp quần áo mềm mại, bền màu quanh năm.',
              seoTitle: 'Máy sấy bơm nhiệt Electrolux 9kg EDH903R7WC', seoSlug: 'may-say-electrolux-edh903r7wc',
              imgColor: '#334155', icon: 'fa-sun'
            },
            {
              id: 'SP006', code: 'TT-DH-006', name: 'Điều hòa Daikin Inverter 1 HP ATKF25YVMV',
              catId: 'CAT03', brandId: 'BR02', model: 'ATKF25YVMV',
              costPrice: 8100000, retailPrice: 10650000, dealerPrice: 8800000, promoPrice: 9490000,
              stock: 32, lowStockAlert: 8, warrantyMonths: 12, status: 'active', featured: true,
              origin: 'Việt Nam', power: '9.200 BTU (1 HP) • Gas R32', dimensions: '770 x 285 x 226 mm (Dàn lạnh)', weight: '8 kg',
              specs: 'Phin lọc Enzyme Blue kết hợp PM2.5, Công nghệ Streamer diệt khuẩn, Luồng gió Coanda tránh thổi trực tiếp vào người.',
              desc: 'Điều hòa 1 chiều Inverter thế hệ mới làm lạnh nhanh, lọc khí sạch và siêu tiết kiệm điện.',
              seoTitle: 'Điều hòa Daikin Inverter 1HP ATKF25YVMV', seoSlug: 'dieu-hoa-daikin-atkf25yvmv',
              imgColor: '#0284C7', icon: 'fa-wind'
            },
            {
              id: 'SP007', code: 'TT-DH-007', name: 'Điều hòa Panasonic Inverter 1.5 HP CU/CS-PU12AKH-8',
              catId: 'CAT03', brandId: 'BR01', model: 'CS-PU12AKH-8',
              costPrice: 10300000, retailPrice: 13490000, dealerPrice: 11100000, promoPrice: 11990000,
              stock: 20, lowStockAlert: 5, warrantyMonths: 12, status: 'active', featured: false,
              origin: 'Malaysia', power: '11.900 BTU (1.5 HP) • Gas R32', dimensions: '779 x 290 x 209 mm', weight: '8.5 kg',
              specs: 'Công nghệ lọc khí Nanoe-G loại bỏ 99% bụi mịn PM2.5, Chế độ ECO tích hợp A.I, Làm lạnh nhanh Powerful.',
              desc: 'Lựa chọn tối ưu cho phòng 15-20m², vận hành êm ái và thanh lọc không khí suốt 24 giờ.',
              seoTitle: 'Điều hòa Panasonic 1.5HP CS-PU12AKH-8', seoSlug: 'dieu-hoa-panasonic-pu12akh8',
              imgColor: '#0369A1', icon: 'fa-wind'
            },
            {
              id: 'SP008', code: 'TT-QD-008', name: 'Quạt điều hòa làm mát không khí Sunhouse SHD7727',
              catId: 'CAT03', brandId: 'BR09', model: 'SHD7727',
              costPrice: 2850000, retailPrice: 4290000, dealerPrice: 3250000, promoPrice: 3590000,
              stock: 16, lowStockAlert: 5, warrantyMonths: 24, status: 'active', featured: false,
              origin: 'Trung Quốc', power: '150W • Bình nước 40 Lít', dimensions: '500 x 360 x 1060 mm', weight: '13.5 kg',
              specs: 'Lưu lượng gió 3000 m³/h cho phòng 25-30m², Bảng điều khiển cảm ứng + Remote, Tạo ion âm lọc không khí.',
              desc: 'Làm mát không gian mở hiệu quả, tiết kiệm điện năng hơn nhiều lần so với máy lạnh.',
              seoTitle: 'Quạt điều hòa Sunhouse SHD7727 40 Lít', seoSlug: 'quat-dieu-hoa-sunhouse-shd7727',
              imgColor: '#0EA5E9', icon: 'fa-fan'
            },
            {
              id: 'SP009', code: 'TT-BT-009', name: 'Bếp từ đôi Bosch PPI82560MS Series 8 Lắp Âm',
              catId: 'CAT04', brandId: 'BR10', model: 'PPI82560MS',
              costPrice: 10800000, retailPrice: 15200000, dealerPrice: 11900000, promoPrice: 12990000,
              stock: 9, lowStockAlert: 3, warrantyMonths: 24, status: 'active', featured: true,
              origin: 'Trung Quốc (Tiêu chuẩn Đức)', power: 'Tổng công suất 3500W • 9 mức gia nhiệt', dimensions: '780 x 450 x 59 mm', weight: '11 kg',
              specs: 'Mặt kính Schott Ceran vát cạnh sang trọng, Chức năng gia nhiệt nhanh PowerBoost, Cảnh báo nhiệt dư 2 cấp độ.',
              desc: 'Bếp từ đôi cao cấp thương hiệu Đức, điều khiển cảm ứng DirectSelect siêu nhạy.',
              seoTitle: 'Bếp từ đôi Bosch PPI82560MS Chính Hãng', seoSlug: 'bep-tu-doi-bosch-ppi82560ms',
              imgColor: '#B91C1C', icon: 'fa-fire-burner'
            },
            {
              id: 'SP010', code: 'TT-BT-010', name: 'Bếp từ đôi Sunhouse Mama MMB9208DIH',
              catId: 'CAT04', brandId: 'BR09', model: 'MMB9208DIH',
              costPrice: 4200000, retailPrice: 6800000, dealerPrice: 4850000, promoPrice: 5490000,
              stock: 28, lowStockAlert: 8, warrantyMonths: 36, status: 'active', featured: false,
              origin: 'Việt Nam', power: 'Tổng công suất 3600W', dimensions: '730 x 430 x 85 mm', weight: '8.5 kg',
              specs: 'Mặt kính Schott Ceran chịu sốc nhiệt 800°C, Công nghệ Inverter đun liu riu ổn định, Khóa trẻ em an toàn.',
              desc: 'Bếp từ đôi quốc dân bảo hành tới 36 tháng tại nhà, phù hợp mọi gian bếp Việt.',
              seoTitle: 'Bếp từ đôi Sunhouse Mama MMB9208DIH', seoSlug: 'bep-tu-sunhouse-mmb9208dih',
              imgColor: '#DC2626', icon: 'fa-fire-burner'
            },
            {
              id: 'SP011', code: 'TT-NC-011', name: 'Nồi cơm điện cao tần Toshiba 1.8 Lít RC-18IX1PV',
              catId: 'CAT04', brandId: 'BR06', model: 'RC-18IX1PV',
              costPrice: 2300000, retailPrice: 3450000, dealerPrice: 2600000, promoPrice: 2990000,
              stock: 24, lowStockAlert: 6, warrantyMonths: 12, status: 'active', featured: false,
              origin: 'Thái Lan', power: '1300W • Dung tích 1.8 Lít', dimensions: '280 x 352 x 249 mm', weight: '4.4 kg',
              specs: 'Công nghệ nấu cao tần IH gia nhiệt 360 độ, Lòng nồi dày 3mm phủ chống dính than Binchotan Nhật Bản.',
              desc: 'Hạt cơm chín đều từ trong ra ngoài, dẻo thơm và giữ ấm lên tới 24 giờ.',
              seoTitle: 'Nồi cơm điện cao tần Toshiba RC-18IX1PV', seoSlug: 'noi-com-cao-tan-toshiba-rc18ix1pv',
              imgColor: '#991B1B', icon: 'fa-bowl-rice'
            },
            {
              id: 'SP012', code: 'TT-LV-012', name: 'Lò vi sóng có nướng Electrolux 23 Lít EMG23D22B',
              catId: 'CAT05', brandId: 'BR05', model: 'EMG23D22B',
              costPrice: 2150000, retailPrice: 3190000, dealerPrice: 2450000, promoPrice: 2750000,
              stock: 4, lowStockAlert: 5, warrantyMonths: 24, status: 'active', featured: false,
              origin: 'Trung Quốc', power: 'Vi sóng 800W / Nướng 1000W', dimensions: '485 x 383 x 293 mm', weight: '13.2 kg',
              specs: 'Khoang lò thép phủ sơn chống dính dễ vệ sinh, 8 thực đơn nấu tự động, Chức năng rã đông theo trọng lượng.',
              desc: 'Lò vi sóng điện tử kết hợp nướng tiện lợi, kiểu dáng đen tối giản hiện đại.',
              seoTitle: 'Lò vi sóng có nướng Electrolux EMG23D22B', seoSlug: 'lo-vi-song-electrolux-emg23d22b',
              imgColor: '#4B5563', icon: 'fa-fire'
            },
            {
              id: 'SP013', code: 'TT-HB-013', name: 'Máy hút bụi không dây Philips SpeedPro FC6723',
              catId: 'CAT05', brandId: 'BR11', model: 'FC6723/01',
              costPrice: 3800000, retailPrice: 5490000, dealerPrice: 4300000, promoPrice: 4690000,
              stock: 13, lowStockAlert: 4, warrantyMonths: 24, status: 'active', featured: false,
              origin: 'Trung Quốc', power: 'Pin Li-ion 18V • Thời gian dùng 30 phút', dimensions: '250 x 170 x 1150 mm', weight: '2.1 kg',
              specs: 'Đầu hút xoay 180 độ thu gom bụi sát mép tường, Công nghệ PowerCyclone 7 duy trì lực hút mạnh, Động cơ PowerBlade.',
              desc: 'Máy hút bụi cầm tay không dây gọn nhẹ, làm sạch nhanh sàn nhà, sofa và nội thất ô tô.',
              seoTitle: 'Máy hút bụi không dây Philips FC6723', seoSlug: 'may-hut-bui-philips-fc6723',
              imgColor: '#4338CA', icon: 'fa-broom'
            },
            {
              id: 'SP014', code: 'TT-LN-014', name: 'Máy lọc nước RO Hydrogen Kangaroo KG10A15 10 Lõi',
              catId: 'CAT06', brandId: 'BR08', model: 'KG10A15',
              costPrice: 5300000, retailPrice: 7990000, dealerPrice: 6050000, promoPrice: 6690000,
              stock: 17, lowStockAlert: 5, warrantyMonths: 24, status: 'active', featured: true,
              origin: 'Việt Nam', power: '10 lõi lọc • Công suất lọc 18 Lít/giờ', dimensions: '320 x 400 x 990 mm', weight: '25 kg',
              specs: '3 chế độ nước Nóng - Lạnh - Hydrogen, Màng RO Vortex Hàn Quốc giảm 75% nước thải, Tạo nước kiềm tính chống oxy hóa.',
              desc: 'Tủ đứng tràn viền sang trọng, cung cấp nguồn nước tinh khiết giàu khoáng chất cho cả gia đình.',
              seoTitle: 'Máy lọc nước Kangaroo Hydrogen KG10A15', seoSlug: 'may-loc-nuoc-kangaroo-kg10a15',
              imgColor: '#0D9488', icon: 'fa-droplet'
            },
            {
              id: 'SP015', code: 'TT-LK-015', name: 'Máy lọc không khí tạo ẩm Sharp KC-G40EV-W',
              catId: 'CAT06', brandId: 'BR07', model: 'KC-G40EV-W',
              costPrice: 4400000, retailPrice: 6290000, dealerPrice: 4950000, promoPrice: 5290000,
              stock: 3, lowStockAlert: 5, warrantyMonths: 12, status: 'active', featured: false,
              origin: 'Thái Lan', power: '24W Inverter • Diện tích phòng 28m²', dimensions: '345 x 262 x 631 mm', weight: '9.2 kg',
              specs: 'Plasmacluster Ion mật độ cao 7000 ion/cm³, Màng lọc HEPA tuổi thọ 10 năm lọc 99.97% bụi PM2.5, Cảm biến 6 thông số.',
              desc: 'Lọc sạch bụi mịn, khử mùi hôi và bù ẩm tự nhiên bảo vệ hệ hô hấp trẻ nhỏ và người lớn tuổi.',
              seoTitle: 'Máy lọc không khí Sharp KC-G40EV-W', seoSlug: 'may-loc-khong-khi-sharp-kcg40evw',
              imgColor: '#059669', icon: 'fa-leaf'
            },
            {
              id: 'SP016', code: 'TT-NC-016', name: 'Nồi chiên không dầu Philips XXL HD9650/91 7.3 Lít',
              catId: 'CAT07', brandId: 'BR11', model: 'HD9650/91',
              costPrice: 4600000, retailPrice: 6990000, dealerPrice: 5250000, promoPrice: 5690000,
              stock: 14, lowStockAlert: 4, warrantyMonths: 24, status: 'active', featured: false,
              origin: 'Thổ Nhĩ Kỳ', power: '2225W • Dung tích giỏ 7.3 Lít (1.4 kg)', dimensions: '433 x 321 x 315 mm', weight: '8.1 kg',
              specs: 'Công nghệ Twin TurboStar loại bỏ 90% lượng mỡ thừa, Màn hình điện tử 5 chế độ cài đặt sẵn, Chức năng giữ ấm 30 phút.',
              desc: 'Chiên nướng nguyên con gà 1.4kg giòn rụm bên ngoài, mềm ngọt bên trong không cần lật trở.',
              seoTitle: 'Nồi chiên không dầu Philips XXL HD9650/91', seoSlug: 'noi-chien-khong-dau-philips-hd9650',
              imgColor: '#7C3AED', icon: 'fa-utensils'
            }
          ],
          orders: [
            {
              id: 'DH2026001', createdAt: '2026-12-01 09:30',
              customerName: 'Nguyễn Minh Quân', phone: '0912345678', email: 'quan.nguyen@gmail.com',
              city: 'Hà Nội', district: 'Cầu Giấy', ward: 'Dịch Vọng', address: 'Số 45 Phố Duy Tân',
              note: 'Giao giờ hành chính, gọi trước 15 phút',
              items: [
                { productId: 'SP001', code: 'TT-TL-001', name: 'Tủ lạnh Panasonic Inverter 325 Lít NR-BC361VGMV', model: 'NR-BC361VGMV', price: 13290000, qty: 1, warrantyMonths: 24 }
              ],
              subtotal: 13290000, discount: 0, shippingFee: 0, total: 13290000,
              paymentMethod: 'COD', paymentStatus: 'Đã thu tiền COD',
              status: 'Hoàn thành', staff: 'Lê Thu Hà',
              history: [
                { time: '2026-12-01 09:30', status: 'Chờ xác nhận', note: 'Khách đặt hàng trên website' },
                { time: '2026-12-01 10:15', status: 'Chuẩn bị hàng', note: 'Xác nhận đơn và xuất kho' },
                { time: '2026-12-01 15:40', status: 'Hoàn thành', note: 'Đã giao và nghiệm thu tại nhà khách' }
              ]
            },
            {
              id: 'DH2026002', createdAt: '2026-12-02 14:15',
              customerName: 'Trần Thị Mai Anh', phone: '0987654321', email: 'maianh.tran@gmail.com',
              city: 'Hà Nội', district: 'Hai Bà Trưng', ward: 'Bách Khoa', address: '102 Lê Thanh Nghị',
              note: 'Lắp đặt tận nơi giúp mình',
              items: [
                { productId: 'SP006', code: 'TT-DH-006', name: 'Điều hòa Daikin Inverter 1 HP ATKF25YVMV', model: 'ATKF25YVMV', price: 9490000, qty: 2, warrantyMonths: 12 }
              ],
              subtotal: 18980000, discount: 500000, shippingFee: 0, total: 18480000,
              paymentMethod: 'Chuyển khoản ngân hàng', paymentStatus: 'Đã xác nhận CK',
              status: 'Hoàn thành', staff: 'Lê Thu Hà',
              history: [
                { time: '2026-12-02 14:15', status: 'Chờ xác nhận', note: 'Khách đặt hàng trực tuyến' },
                { time: '2026-12-02 17:00', status: 'Hoàn thành', note: 'Hoàn tất giao lắp 2 bộ điều hòa' }
              ]
            },
            {
              id: 'DH2026003', createdAt: '2026-12-03 11:05',
              customerName: 'Phạm Quốc Tuấn', phone: '0903445566', email: 'tuan.pham@viettel.com.vn',
              city: 'Hà Nội', district: 'Nam Từ Liêm', ward: 'Mỹ Đình 1', address: 'Tòa nhà Sông Đà, Phạm Hùng',
              note: 'Xuất hóa đơn VAT cho công ty',
              items: [
                { productId: 'SP004', code: 'TT-MG-004', name: 'Máy giặt LG AI DD Inverter 10 kg FV1410S4P', model: 'FV1410S4P', price: 9990000, qty: 1, warrantyMonths: 24 },
                { productId: 'SP016', code: 'TT-NC-016', name: 'Nồi chiên không dầu Philips XXL HD9650/91 7.3 Lít', model: 'HD9650/91', price: 5690000, qty: 1, warrantyMonths: 24 }
              ],
              subtotal: 15680000, discount: 1500000, shippingFee: 0, total: 14180000,
              paymentMethod: 'Chuyển khoản ngân hàng', paymentStatus: 'Đã xác nhận CK',
              status: 'Đang giao', staff: 'Lê Thu Hà',
              history: [
                { time: '2026-12-03 11:05', status: 'Chờ xác nhận', note: 'Khách đặt đơn kèm mã TIENTHINH10' },
                { time: '2026-12-04 08:30', status: 'Đang giao', note: 'Xe tải Tiến Thịnh đang giao khu vực Mỹ Đình' }
              ]
            },
            {
              id: 'DH2026004', createdAt: '2026-12-04 16:20',
              customerName: 'Đặng Thu Thảo', phone: '0978112233', email: 'thuthao.dang@gmail.com',
              city: 'Hà Nội', district: 'Đống Đa', ward: 'Láng Hạ', address: '88 Láng Hạ',
              note: 'Giao buổi sáng trước 11h',
              items: [
                { productId: 'SP014', code: 'TT-LN-014', name: 'Máy lọc nước RO Hydrogen Kangaroo KG10A15 10 Lõi', model: 'KG10A15', price: 6690000, qty: 1, warrantyMonths: 24 }
              ],
              subtotal: 6690000, discount: 0, shippingFee: 0, total: 6690000,
              paymentMethod: 'COD', paymentStatus: 'Chưa thanh toán',
              status: 'Chuẩn bị hàng', staff: 'Lê Thu Hà',
              history: [
                { time: '2026-12-04 16:20', status: 'Chờ xác nhận', note: 'Khách đặt hàng trên website' },
                { time: '2026-12-05 08:00', status: 'Chuẩn bị hàng', note: 'Kho đang đóng gói và kiểm tra phụ kiện' }
              ]
            },
            {
              id: 'DH2026005', createdAt: '2026-12-05 08:15',
              customerName: 'Hoàng Văn Bình', phone: '0934998877', email: 'binh.hoang@gmail.com',
              city: 'Bắc Ninh', district: 'TP. Từ Sơn', ward: 'Đông Ngàn', address: 'Khu phố Minh Khai',
              note: 'Gửi xe tải ghép chuyến Từ Sơn',
              items: [
                { productId: 'SP009', code: 'TT-BT-009', name: 'Bếp từ đôi Bosch PPI82560MS Series 8 Lắp Âm', model: 'PPI82560MS', price: 12990000, qty: 1, warrantyMonths: 24 }
              ],
              subtotal: 12990000, discount: 0, shippingFee: 0, total: 12990000,
              paymentMethod: 'Chuyển khoản ngân hàng', paymentStatus: 'Chờ xác nhận thanh toán',
              status: 'Chờ xác nhận', staff: 'Chưa phân công',
              history: [
                { time: '2026-12-05 08:15', status: 'Chờ xác nhận', note: 'Đơn hàng mới tiếp nhận từ website' }
              ]
            },
            {
              id: 'DH2026006', createdAt: '2026-12-02 19:00',
              customerName: 'Ngô Minh Đức', phone: '0911223344', email: 'duc.ngo@gmail.com',
              city: 'Hà Nội', district: 'Thanh Xuân', ward: 'Nhân Chính', address: '54 Lê Văn Lương',
              note: '',
              items: [
                { productId: 'SP012', code: 'TT-LV-012', name: 'Lò vi sóng có nướng Electrolux 23 Lít EMG23D22B', model: 'EMG23D22B', price: 2750000, qty: 1, warrantyMonths: 24 }
              ],
              subtotal: 2750000, discount: 0, shippingFee: 0, total: 2750000,
              paymentMethod: 'COD', paymentStatus: 'Chưa thanh toán',
              status: 'Đã hủy', staff: 'Lê Thu Hà',
              history: [
                { time: '2026-12-02 19:00', status: 'Chờ xác nhận', note: 'Khách đặt đơn' },
                { time: '2026-12-03 09:00', status: 'Đã hủy', note: 'Khách báo đổi sang mẫu lò dung tích lớn hơn' }
              ]
            }
          ],
          customers: [
            { id: 'KH001', name: 'Nguyễn Minh Quân', phone: '0912345678', email: 'quan.nguyen@gmail.com', address: 'Số 45 Phố Duy Tân, Cầu Giấy, Hà Nội', type: 'Khách lẻ', companyName: '', taxCode: '', createdAt: '2026-10-15', status: 'Hoạt động', note: 'Khách thân thiết' },
            { id: 'KH002', name: 'Trần Thị Mai Anh', phone: '0987654321', email: 'maianh.tran@gmail.com', address: '102 Lê Thanh Nghị, Hai Bà Trưng, Hà Nội', type: 'Khách lẻ', companyName: '', taxCode: '', createdAt: '2026-11-02', status: 'Hoạt động', note: '' },
            { id: 'KH003', name: 'Vũ Văn Thành', phone: '0915889900', email: 'thanhcong.hy@gmail.com', address: 'Khu 3, Văn Lâm, Hưng Yên', type: 'Đại lý', companyName: 'Siêu Thị Điện Máy Thành Công', taxCode: '0900876543', createdAt: '2026-09-10', status: 'Hoạt động', note: 'Đại lý cấp 1 khu vực Hưng Yên' },
            { id: 'KH004', name: 'Phạm Hoàng Nam', phone: '0904112233', email: 'dienmayhoangnam@gmail.com', address: 'Đường Ngô Gia Tự, TP. Bắc Ninh', type: 'Cửa hàng', companyName: 'Cửa hàng Điện Máy Hoàng Nam', taxCode: '2300987654', createdAt: '2026-11-20', status: 'Hoạt động', note: '' },
            { id: 'KH005', name: 'Lê Hoàng Long', phone: '0936554433', email: 'long.le@vinaconex-mep.vn', address: 'Khuất Duy Tiến, Thanh Xuân, Hà Nội', type: 'Nhà thầu', companyName: 'Công ty Cơ Điện Lạnh Vinaconex MEP', taxCode: '0107788990', createdAt: '2026-11-28', status: 'Hoạt động', note: 'Nhà thầu điều hòa dự án văn phòng' }
          ],
          dealers: [
            { id: 'DL001', companyName: 'Siêu Thị Điện Máy Thành Công', repName: 'Vũ Văn Thành', phone: '0915889900', email: 'thanhcong.hy@gmail.com', address: 'Văn Lâm, Hưng Yên', taxCode: '0900876543', scale: 'Showroom 280m²', interestGroup: 'Tủ lạnh, Máy giặt, Điều hòa', expectedVolume: '200 - 300 triệu/tháng', status: 'Đã duyệt', priceTier: 'Đại lý Cấp 1 (CK 15%)', staff: 'Lê Thu Hà' },
            { id: 'DL002', companyName: 'Cửa hàng Điện Máy Hoàng Nam', repName: 'Phạm Hoàng Nam', phone: '0904112233', email: 'dienmayhoangnam@gmail.com', address: 'TP. Bắc Ninh, Bắc Ninh', taxCode: '2300987654', scale: 'Cửa hàng 120m²', interestGroup: 'Điều hòa Daikin & Gia dụng bếp', expectedVolume: '80 - 120 triệu/tháng', status: 'Chờ duyệt', priceTier: 'Chưa gán nhóm giá', staff: 'Chưa phân công' },
            { id: 'DL003', companyName: 'Công ty Cơ Điện Lạnh Vinaconex MEP', repName: 'Lê Hoàng Long', phone: '0936554433', email: 'long.le@vinaconex-mep.vn', address: 'Thanh Xuân, Hà Nội', taxCode: '0107788990', scale: 'Nhà thầu công trình', interestGroup: 'Điều hòa & Máy lọc nước công sở', expectedVolume: '500 triệu/quý', status: 'Đã duyệt', priceTier: 'Đối tác Dự án (CK 18%)', staff: 'Nguyễn Tiến Thịnh' },
            { id: 'DL004', companyName: 'Trung Tâm Điện Máy Phú Thọ', repName: 'Nguyễn Thị Lan', phone: '0966223344', email: 'dienmayphutho@gmail.com', address: 'TP. Việt Trì, Phú Thọ', taxCode: '2600554433', scale: 'Showroom 200m²', interestGroup: 'Đa ngành hàng', expectedVolume: '150 triệu/tháng', status: 'Yêu cầu bổ sung', priceTier: 'Chưa gán nhóm giá', staff: 'Lê Thu Hà' }
          ],
          quotes: [
            {
              id: 'BG2026001', createdAt: '2026-12-03 16:40',
              contactName: 'Phạm Hoàng Nam', companyName: 'Cửa hàng Điện Máy Hoàng Nam',
              phone: '0904112233', email: 'dienmayhoangnam@gmail.com', address: 'TP. Bắc Ninh, Tỉnh Bắc Ninh',
              taxCode: '2300987654', customerType: 'Đại lý',
              productInterest: 'Điều hòa Daikin ATKF25YVMV (15 bộ) & Tủ lạnh Panasonic NR-BC361VGMV (5 chiếc)',
              expectedQty: 20, frequency: 'Hàng tháng',
              note: 'Cần báo giá nhập lô đầu khai trương cửa hàng, hỗ trợ vận chuyển về TP. Bắc Ninh.',
              status: 'Mới tiếp nhận',
              lineItems: [
                { name: 'Điều hòa Daikin Inverter 1 HP ATKF25YVMV', qty: 15, unitPrice: 8700000 },
                { name: 'Tủ lạnh Panasonic Inverter 325 Lít NR-BC361VGMV', qty: 5, unitPrice: 12100000 }
              ],
              discountAmount: 2000000, shippingFee: 0, validUntil: '2026-12-15',
              quotedTotal: 189000000, discountNote: 'Áp dụng giá sỉ đại lý + chiết khấu thêm 2 triệu đơn đầu.', staff: 'Lê Thu Hà'
            },
            {
              id: 'BG2026002', createdAt: '2026-12-04 10:20',
              contactName: 'Lê Hoàng Long', companyName: 'Công ty Cơ Điện Lạnh Vinaconex MEP',
              phone: '0936554433', email: 'long.le@vinaconex-mep.vn', address: 'Thanh Xuân, Hà Nội',
              taxCode: '0107788990', customerType: 'Nhà thầu',
              productInterest: 'Điều hòa Panasonic 1.5 HP CS-PU12AKH-8 (12 bộ) & Máy lọc nước Kangaroo KG10A15 (4 cây)',
              expectedQty: 16, frequency: 'Theo tiến độ dự án',
              note: 'Cần đầy đủ CO/CQ và hóa đơn VAT 10%.',
              status: 'Đã gửi khách',
              lineItems: [
                { name: 'Điều hòa Panasonic Inverter 1.5 HP CS-PU12AKH-8', qty: 12, unitPrice: 10950000 },
                { name: 'Máy lọc nước RO Hydrogen Kangaroo KG10A15', qty: 4, unitPrice: 5950000 }
              ],
              discountAmount: 1200000, shippingFee: 0, validUntil: '2026-12-20',
              quotedTotal: 154000000, discountNote: 'Miễn phí giao chân công trình tại Hà Nội, thanh toán 50% khi đặt hàng.', staff: 'Lê Thu Hà'
            }
          ],
          warranties: [
            {
              id: 'BH2026001', createdAt: '2026-12-03 11:00',
              customerName: 'Trần Thị Mai Anh', phone: '0987654321', email: 'maianh.tran@gmail.com',
              orderId: 'DH2026002', productName: 'Điều hòa Daikin Inverter 1 HP ATKF25YVMV', model: 'ATKF25YVMV', serial: 'DK202688991',
              purchaseDate: '2026-12-02', issueDesc: 'Màn hình hiển thị trên điều khiển từ xa bị mờ nét, bấm nút hẹn giờ không ăn.',
              address: '102 Lê Thanh Nghị, Hai Bà Trưng, Hà Nội', preferredTime: 'Chiều 14:00 - 17:00',
              status: 'Đang kiểm tra', staff: 'Đỗ Kỹ Thuật', resultNote: 'Đã tiếp nhận phiếu, kỹ thuật viên mang điều khiển mới qua đổi trực tiếp cho khách.'
            },
            {
              id: 'BH2026002', createdAt: '2026-12-04 15:30',
              customerName: 'Nguyễn Minh Quân', phone: '0912345678', email: 'quan.nguyen@gmail.com',
              orderId: 'DH2026001', productName: 'Tủ lạnh Panasonic Inverter 325 Lít NR-BC361VGMV', model: 'NR-BC361VGMV', serial: 'PN202655442',
              purchaseDate: '2026-12-01', issueDesc: 'Nhờ kỹ thuật hướng dẫn chỉnh nhiệt độ ngăn đông mềm Prime Fresh+.',
              address: 'Số 45 Phố Duy Tân, Cầu Giấy, Hà Nội', preferredTime: 'Sáng 9:00 - 11:00',
              status: 'Hoàn tất', staff: 'Đỗ Kỹ Thuật', resultNote: 'Đã gọi video và kỹ thuật hướng dẫn cài đặt nhiệt độ chuẩn -3°C. Tủ hoạt động bình thường.'
            }
          ],
          inventoryLogs: [
            { id: 'NK2026001', type: 'Nhập kho', date: '2026-11-28 08:30', productId: 'SP001', productName: 'Tủ lạnh Panasonic Inverter 325 Lít NR-BC361VGMV', qtyChange: 25, unitCost: 11200000, afterStock: 25, partner: 'Công ty TNHH Panasonic Việt Nam', staff: 'Trần Văn Kho', note: 'Nhập lô hàng đầu tháng 12' },
            { id: 'NK2026002', type: 'Nhập kho', date: '2026-11-29 14:00', productId: 'SP006', productName: 'Điều hòa Daikin Inverter 1 HP ATKF25YVMV', qtyChange: 35, unitCost: 8100000, afterStock: 35, partner: 'Công ty CP Điều Hòa Daikin Việt Nam', staff: 'Trần Văn Kho', note: 'Nhập bổ sung kho tổng' },
            { id: 'XK2026001', type: 'Xuất kho', date: '2026-12-01 10:15', productId: 'SP001', productName: 'Tủ lạnh Panasonic Inverter 325 Lít NR-BC361VGMV', qtyChange: -1, unitCost: 11200000, afterStock: 22, partner: 'Đơn hàng DH2026001', staff: 'Trần Văn Kho', note: 'Xuất bán lẻ giao Cầu Giấy' },
            { id: 'XK2026002', type: 'Xuất kho', date: '2026-12-02 15:00', productId: 'SP006', productName: 'Điều hòa Daikin Inverter 1 HP ATKF25YVMV', qtyChange: -2, unitCost: 8100000, afterStock: 32, partner: 'Đơn hàng DH2026002', staff: 'Trần Văn Kho', note: 'Xuất lắp đặt đơn DH2026002' }
          ],
          suppliers: [
            { id: 'NCC01', name: 'Công ty TNHH Panasonic Việt Nam', contact: 'Ms. Nguyễn Lan Anh', phone: '02439998888', email: 'b2b@vn.panasonic.com', address: 'KCN Thăng Long, Đông Anh, Hà Nội', taxCode: '0101234567', brands: 'Panasonic', paymentTerm: 'Công nợ 30 ngày', debt: 65000000, note: 'Nhà cung cấp chiến lược' },
            { id: 'NCC02', name: 'Công ty CP Điều Hòa Daikin Việt Nam', contact: 'Mr. Trần Quốc Bảo', phone: '02437776666', email: 'dealer@daikin.com.vn', address: 'Quận Thanh Xuân, Hà Nội', taxCode: '0309876543', brands: 'Daikin', paymentTerm: 'Thanh toán gối đầu 15 ngày', debt: 42000000, note: '' },
            { id: 'NCC03', name: 'Công ty TNHH LG Electronics Việt Nam', contact: 'Mr. Phạm Minh Khôi', phone: '02438885555', email: 'partner@lge.com', address: 'KCN Tràng Duệ, Hải Phòng', taxCode: '0201122334', brands: 'LG', paymentTerm: 'Công nợ 30 ngày', debt: 38000000, note: '' },
            { id: 'NCC04', name: 'Tập đoàn Sunhouse Việt Nam', contact: 'Ms. Lê Thùy Dương', phone: '02435554444', email: 'phanphoi@sunhouse.com.vn', address: 'Quận Nam Từ Liêm, Hà Nội', taxCode: '0104567890', brands: 'Sunhouse', paymentTerm: 'Chiết khấu thanh toán ngay 2%', debt: 0, note: '' }
          ],
          staff: [
            { id: 'NV01', name: 'Nguyễn Tiến Thịnh', username: 'admin', email: 'admin@tienthinh.vn', phone: '0901000111', position: 'Giám đốc Điều hành', role: 'Admin', status: 'Hoạt động' },
            { id: 'NV02', name: 'Lê Thu Hà', username: 'ha.sales', email: 'ha.sales@tienthinh.vn', phone: '0901000222', position: 'Trưởng phòng Kinh doanh', role: 'Quản lý bán hàng', status: 'Hoạt động' },
            { id: 'NV03', name: 'Trần Văn Kho', username: 'kho.tt', email: 'kho@tienthinh.vn', phone: '0901000333', position: 'Thủ kho Tổng kho', role: 'Nhân viên kho', status: 'Hoạt động' },
            { id: 'NV04', name: 'Đỗ Kỹ Thuật', username: 'baohanh.tt', email: 'baohanh@tienthinh.vn', phone: '0901000444', position: 'Trưởng bộ phận Bảo hành', role: 'Nhân viên bảo hành', status: 'Hoạt động' },
            { id: 'NV05', name: 'Vũ Mai Phương', username: 'noidung.tt', email: 'noidung@tienthinh.vn', phone: '0901000555', position: 'Chuyên viên Sản phẩm & Nội dung', role: 'Nhân viên nội dung', status: 'Hoạt động' }
          ],
          promos: [
            { id: 'KM01', code: 'TIENTHINH10', name: 'Giảm 10% mừng khai trương kho mới', type: 'percent', value: 10, minOrder: 3000000, maxDiscount: 1500000, usedCount: 18, limitCount: 100, startDate: '2026-12-01', endDate: '2026-12-31', active: true },
            { id: 'KM02', code: 'GIAM500K', name: 'Ưu đãi đơn hàng điện lạnh từ 10 triệu', type: 'fixed', value: 500000, minOrder: 10000000, maxDiscount: 500000, usedCount: 9, limitCount: 50, startDate: '2026-12-01', endDate: '2026-12-31', active: true },
            { id: 'KM03', code: 'DAILYVIP', name: 'Chiết khấu 15% đơn hàng đối tác B2B', type: 'percent', value: 15, minOrder: 15000000, maxDiscount: 3000000, usedCount: 4, limitCount: 30, startDate: '2026-12-01', endDate: '2026-12-31', active: true },
            { id: 'KM04', code: 'TET2027', name: 'Ưu đãi mua sắm Tết An Khang 800K', type: 'fixed', value: 800000, minOrder: 12000000, maxDiscount: 800000, usedCount: 2, limitCount: 80, startDate: '2026-12-01', endDate: '2027-01-30', active: true }
          ],
          banners: [
            { id: 'BN01', title: 'TỔNG KHO PHÂN PHỐI ĐIỆN GIA DỤNG CHÍNH HÃNG 2026', subtitle: 'Đa thương hiệu Panasonic, Daikin, LG, Samsung, Bosch • Chiết khấu đại lý tới 25% • Giao lắp siêu tốc toàn quốc', link: 'products', order: 1, active: true },
            { id: 'BN02', title: 'CHÍNH SÁCH HỢP TÁC ĐẠI LÝ & DỰ ÁN B2B TIẾN THỊNH', subtitle: 'Nguồn hàng sẵn kho số lượng lớn • Hỗ trợ công nợ, trưng bày showroom & đầy đủ chứng từ CO/CQ, VAT', link: 'wholesale', order: 2, active: true }
          ],
          news: [
            { id: 'TIN01', title: 'Bảng chính sách chiết khấu Đại lý Điện gia dụng Quý IV/2026', category: 'Chính sách Đại lý', author: 'Phòng Kinh Doanh', date: '2026-12-01', status: 'Đã đăng', summary: 'Tiến Thịnh công bố mức chiết khấu lên tới 25% cùng gói hỗ trợ biển bảng, kệ trưng bày dành cho cửa hàng điện máy mới mở trên toàn quốc.' },
            { id: 'TIN02', title: 'So sánh công nghệ ngăn đông mềm trên tủ lạnh Panasonic và Samsung', category: 'Tư vấn tiêu dùng', author: 'Vũ Mai Phương', date: '2026-11-28', status: 'Đã đăng', summary: 'Phân tích chi tiết ngăn đông mềm chuẩn -3°C Prime Fresh+ giúp bảo quản thực phẩm tươi sống không cần rã đông mà vẫn giữ trọn dinh dưỡng.' },
            { id: 'TIN03', title: 'Hướng dẫn tính công suất điều hòa (BTU) chuẩn theo diện tích phòng', category: 'Kinh nghiệm điện máy', author: 'Đỗ Kỹ Thuật', date: '2026-11-22', status: 'Đã đăng', summary: 'Chọn đúng công suất 9.000 BTU, 12.000 BTU hay 18.000 BTU giúp điều hòa làm lạnh nhanh, bền máy nén và tiết kiệm 30% hóa đơn tiền điện.' },
            { id: 'TIN04', title: 'Nước Hydrogen là gì? Lợi ích thực tế của máy lọc nước RO Hydrogen', category: 'Sức khỏe & Gia đình', author: 'Vũ Mai Phương', date: '2026-11-18', status: 'Đã đăng', summary: 'Tìm hiểu cơ chế tạo nước kiềm giàu Hydrogen hoạt hóa giúp trung hòa gốc tự do và bổ sung vi khoáng thiết yếu cho cơ thể.' }
          ],
          contacts: [
            { id: 'LH2026001', createdAt: '2026-12-04 09:45', name: 'Lê Hoàng Long', phone: '0936554433', email: 'long.le@vinaconex-mep.vn', topic: 'Mua dự án / Số lượng lớn', content: 'Công ty mình cần tư vấn 15 bộ điều hòa 12.000 BTU và 4 cây lọc nước cho văn phòng mới tại Mỹ Đình.', preferredTime: 'Sáng 9h-11h', status: 'Mới', staff: 'Chưa phân công', note: '' },
            { id: 'LH2026002', createdAt: '2026-12-03 16:10', name: 'Trần Văn Hùng', phone: '0945667788', email: 'hung.tran@gmail.com', topic: 'Tư vấn mua lẻ sản phẩm', content: 'Nhờ tư vấn giúp mình mẫu bếp từ đôi lắp âm tầm giá 5-6 triệu bảo hành dài.', preferredTime: 'Sau 17h chiều', status: 'Đã phản hồi', staff: 'Lê Thu Hà', note: 'Đã tư vấn mẫu Sunhouse Mama MMB9208DIH bảo hành 36 tháng.' }
          ],
          auditLogs: [
            { id: 'LOG2026001', time: '2026-12-05 08:00', actor: 'Nguyễn Tiến Thịnh (Admin)', module: 'Hệ thống', detail: 'Khởi tạo cơ sở dữ liệu mẫu Nhà Phân Phối Điện Gia Dụng Tiến Thịnh' }
          ]
        };
      },

      load() {
        try {
          const raw = localStorage.getItem(this.KEY);
          if (!raw) {
            const init = this.getDefaultData();
            localStorage.setItem(this.KEY, JSON.stringify(init));
            return init;
          }
          return JSON.parse(raw);
        } catch (e) {
          console.error('Lỗi đọc LocalStorage:', e);
          return this.getDefaultData();
        }
      },

      save() {
        try {
          localStorage.setItem(this.KEY, JSON.stringify(DB));
          AppRouter.syncSettingsUI();
          AdminService.updateBadges();
        } catch (e) {
          UIHelper.toast('Lỗi lưu trữ vào LocalStorage trình duyệt!', 'error');
        }
      },

      exportJSON() {
        const blob = new Blob([JSON.stringify(DB, null, 2)], { type: 'application/json' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = `tien-thinh-backup-${UIHelper.today()}.json`;
        a.click();
        URL.revokeObjectURL(url);
        UIHelper.toast('Đã xuất tệp sao lưu dữ liệu JSON!', 'success');
      },

      importJSON(event) {
        const file = event.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = (e) => {
          try {
            const parsed = JSON.parse(e.target.result);
            if (!parsed.products || !parsed.orders || !parsed.settings) {
              throw new Error('Cấu trúc tệp không hợp lệ');
            }
            DB = parsed;
            this.save();
            AppRouter.refreshCurrentView();
            UIHelper.toast('Khôi phục dữ liệu từ tệp JSON thành công!', 'success');
          } catch (err) {
            UIHelper.toast('Tệp JSON không hợp lệ hoặc bị hỏng!', 'error');
          }
          event.target.value = '';
        };
        reader.readAsText(file);
      },

      confirmReset() {
        UIHelper.openModal('Xác Nhận Đặt Lại Dữ Liệu Gốc', `
          <div class="text-xs space-y-4">
            <p class="text-gray-700">Thao tác này sẽ xóa toàn bộ thay đổi hiện tại trên LocalStorage và khôi phục lại bộ dữ liệu mẫu ban đầu của Tiến Thịnh. Bạn chắc chắn muốn tiếp tục?</p>
            <div class="flex justify-end gap-2">
              <button onclick="UIHelper.closeModal()" class="px-4 py-2 border border-gray-300 rounded-xl font-bold">Hủy</button>
              <button onclick="StorageEngine.executeReset()" class="px-4 py-2 bg-[#D32F2F] text-white rounded-xl font-bold">Đặt lại dữ liệu gốc</button>
            </div>
          </div>
        `, 'max-w-sm');
      },

      executeReset() {
        localStorage.removeItem(this.KEY);
        DB = this.load();
        this.save();
        UIHelper.closeModal();
        AppRouter.refreshCurrentView();
        UIHelper.toast('Đã khôi phục toàn bộ dữ liệu gốc ban đầu!', 'info');
      }
    };

    let DB = StorageEngine.load();

    // =========================================================================
    // MÔ-ĐUN 3: AppRouter (ĐIỀU PHỐI 2 TRANG INDEX.HTML & ADMIN.HTML)
    // =========================================================================
    const AppRouter = {
      mode: 'store', // 'store' | 'admin'
      switchMode(mode) {
        this.mode = mode;
        const storeEl = document.getElementById('app-store');
        const adminEl = document.getElementById('app-admin');
        const btnStore = document.getElementById('btn-switch-store');
        const btnAdmin = document.getElementById('btn-switch-admin');

        if (mode === 'store') {
          storeEl.classList.remove('hidden');
          adminEl.classList.add('hidden');
          btnStore.className = 'px-3 py-1.5 rounded-lg font-bold text-xs transition flex items-center gap-1.5 bg-[#D32F2F] text-white shadow';
          btnAdmin.className = 'px-3 py-1.5 rounded-lg font-bold text-xs transition flex items-center gap-1.5 bg-neutral-700 hover:bg-neutral-600 text-neutral-200';
          CustomerService.renderCurrentView();
        } else {
          storeEl.classList.add('hidden');
          adminEl.classList.remove('hidden');
          btnAdmin.className = 'px-3 py-1.5 rounded-lg font-bold text-xs transition flex items-center gap-1.5 bg-[#D32F2F] text-white shadow';
          btnStore.className = 'px-3 py-1.5 rounded-lg font-bold text-xs transition flex items-center gap-1.5 bg-neutral-700 hover:bg-neutral-600 text-neutral-200';
          AdminService.renderShell();
        }
        window.scrollTo({ top: 0, behavior: 'smooth' });
      },

      refreshCurrentView() {
        if (this.mode === 'store') CustomerService.renderCurrentView();
        else AdminService.renderShell();
      },

      syncSettingsUI() {
        const s = DB.settings;
        const setT = (id, v) => { const el = document.getElementById(id); if (el) el.textContent = v; };
        setT('store-top-hotline', s.hotline);
        setT('store-top-hours', s.hours);
        const nEl = document.getElementById('store-top-notice');
        if (nEl) nEl.innerHTML = `<i class="fa-solid fa-tags mr-1"></i>${UIHelper.escapeHTML(s.notice)}`;
        setT('footer-address', s.address);
        setT('footer-hotline', s.hotline);
        setT('footer-email', s.email);
        setT('footer-hours', s.hours);
      }
    };

    // =========================================================================
    // MÔ-ĐUN 4: ProductService (HIỂN THỊ, LỌC, PHÂN TRANG & CHI TIẾT SẢN PHẨM)
    // =========================================================================
    const ProductService = {
      filters: {
        search: '',
        catId: 'ALL',
        brandId: 'ALL',
        priceRange: 'ALL',
        stockStatus: 'ALL',
        sortBy: 'newest',
        page: 1,
        perPage: 8
      },

      getCategoryName(catId) {
        const c = DB.categories.find(x => x.id === catId);
        return c ? c.name : 'Khác';
      },

      getBrandName(brandId) {
        const b = DB.brands.find(x => x.id === brandId);
        return b ? b.name : 'Chính hãng';
      },

      filterByCategory(catId) {
        this.filters.catId = catId;
        this.filters.brandId = 'ALL';
        this.filters.page = 1;
        CustomerService.navigate('products');
      },

      filterByBrand(brandId) {
        this.filters.brandId = brandId;
        this.filters.catId = 'ALL';
        this.filters.page = 1;
        CustomerService.navigate('products');
      },

      updateFilter(key, value) {
        this.filters[key] = value;
        if (key !== 'page') this.filters.page = 1;
        CustomerService.renderCurrentView();
      },

      resetFilters() {
        this.filters = { search: '', catId: 'ALL', brandId: 'ALL', priceRange: 'ALL', stockStatus: 'ALL', sortBy: 'newest', page: 1, perPage: 8 };
        const inp = document.getElementById('header-search-input');
        if (inp) inp.value = '';
        CustomerService.renderCurrentView();
      },

      handleQuickSearchSubmit(e) {
        e.preventDefault();
        document.getElementById('realtime-search-dropdown').classList.add('hidden');
        this.filters.search = document.getElementById('header-search-input').value.trim();
        this.filters.page = 1;
        CustomerService.navigate('products');
      },

      handleRealtimeSearch(val) {
        const dropdown = document.getElementById('realtime-search-dropdown');
        const q = (val || '').trim().toLowerCase();
        if (!q) {
          dropdown.classList.add('hidden');
          return;
        }
        const matches = DB.products.filter(p =>
          p.status === 'active' && (
            p.name.toLowerCase().includes(q) ||
            p.code.toLowerCase().includes(q) ||
            p.model.toLowerCase().includes(q) ||
            this.getBrandName(p.brandId).toLowerCase().includes(q)
          )
        ).slice(0, 5);

        if (matches.length === 0) {
          dropdown.innerHTML = `<div class="p-4 text-xs text-gray-500 text-center">Không tìm thấy sản phẩm khớp với "<strong>${UIHelper.escapeHTML(val)}</strong>"</div>`;
        } else {
          dropdown.innerHTML = matches.map(p => {
            const finalPrice = (p.promoPrice && p.promoPrice < p.retailPrice) ? p.promoPrice : p.retailPrice;
            return `
              <div onclick="document.getElementById('realtime-search-dropdown').classList.add('hidden'); ProductService.openDetailModal('${p.id}')"
                class="p-3 hover:bg-red-50/60 cursor-pointer flex items-center gap-3 transition">
                <div class="w-10 h-10 rounded-lg flex items-center justify-center text-white flex-shrink-0" style="background-color: ${p.imgColor};">
                  <i class="fa-solid ${p.icon || 'fa-plug'}"></i>
                </div>
                <div class="flex-1 min-w-0">
                  <div class="text-xs font-bold text-gray-800 truncate">${UIHelper.escapeHTML(p.name)}</div>
                  <div class="text-[11px] text-gray-500">Mã: ${p.code} • Model: ${p.model} • ${this.getBrandName(p.brandId)}</div>
                </div>
                <div class="text-xs font-extrabold text-[#D32F2F] whitespace-nowrap">${UIHelper.formatVND(finalPrice)}</div>
              </div>
            `;
          }).join('') + `
            <div onclick="document.getElementById('realtime-search-dropdown').classList.add('hidden'); ProductService.filters.search='${UIHelper.escapeHTML(val)}'; CustomerService.navigate('products')"
              class="p-2.5 bg-gray-50 text-center text-xs font-bold text-[#D32F2F] cursor-pointer hover:bg-gray-100">
              Xem tất cả kết quả cho "${UIHelper.escapeHTML(val)}" →
            </div>
          `;
        }
        dropdown.classList.remove('hidden');
      },

      // Thẻ sản phẩm khách hàng: Tuyệt đối KHÔNG hiển thị costPrice (giá nhập)
      renderCard(p) {
        const brandName = this.getBrandName(p.brandId);
        const hasPromo = p.promoPrice && p.promoPrice < p.retailPrice;
        const discountPct = hasPromo ? Math.round(((p.retailPrice - p.promoPrice) / p.retailPrice) * 100) : 0;
        const inStock = p.stock > 0 && p.status === 'active';

        return `
          <div class="bg-white rounded-2xl border border-gray-200 hover:border-[#D32F2F]/60 hover:shadow-xl transition duration-200 flex flex-col overflow-hidden group">
            <div onclick="ProductService.openDetailModal('${p.id}')" class="relative h-48 flex flex-col items-center justify-center p-4 cursor-pointer overflow-hidden" style="background: linear-gradient(135deg, ${p.imgColor}12, ${p.imgColor}28);">
              ${hasPromo ? `<span class="absolute top-3 left-3 bg-[#D32F2F] text-white text-[11px] font-black px-2.5 py-1 rounded-full shadow">-${discountPct}%</span>` : ''}
              <span class="absolute top-3 right-3 bg-white/95 text-gray-800 text-[10px] font-extrabold px-2.5 py-0.5 rounded-md border border-gray-200 shadow-2xs">${UIHelper.escapeHTML(brandName)}</span>
              <div class="group-hover:scale-110 transition duration-300">
                ${UIHelper.renderProductSVG(p, 'w-20 h-20')}
              </div>
              <span class="mt-3 text-[11px] font-mono font-semibold text-gray-700 bg-white/90 px-2.5 py-0.5 rounded-md border border-gray-200/70">Model: ${UIHelper.escapeHTML(p.model)}</span>
            </div>

            <div class="p-4 flex-1 flex flex-col">
              <div class="flex items-center justify-between text-[11px] text-gray-500 mb-1.5">
                <span>Mã: <strong class="text-gray-700">${UIHelper.escapeHTML(p.code)}</strong></span>
                <span class="text-gray-600"><i class="fa-solid fa-shield-halved text-[#D32F2F] mr-0.5"></i>BH ${p.warrantyMonths} tháng</span>
              </div>

              <h3 onclick="ProductService.openDetailModal('${p.id}')" class="font-bold text-sm text-gray-800 hover:text-[#D32F2F] cursor-pointer line-clamp-2 mb-2.5 min-h-[40px] leading-snug">
                ${UIHelper.escapeHTML(p.name)}
              </h3>

              <div class="mt-auto pt-2.5 border-t border-gray-100">
                <div class="flex items-baseline gap-2 flex-wrap">
                  <span class="text-base sm:text-lg font-black text-[#D32F2F]">${UIHelper.formatVND(hasPromo ? p.promoPrice : p.retailPrice)}</span>
                  ${hasPromo ? `<span class="text-xs text-gray-400 line-through">${UIHelper.formatVND(p.retailPrice)}</span>` : ''}
                </div>

                <div class="flex items-center justify-between mt-1.5 mb-3 text-xs">
                  ${inStock
                    ? `<span class="text-emerald-600 font-semibold"><i class="fa-solid fa-circle-check mr-1"></i>Còn hàng (${p.stock})</span>`
                    : `<span class="text-red-600 font-semibold"><i class="fa-solid fa-circle-xmark mr-1"></i>Tạm hết hàng</span>`
                  }
                  <button onclick="ProductService.openDetailModal('${p.id}')" class="text-gray-500 hover:text-[#D32F2F] underline text-[11px] font-medium">Chi tiết</button>
                </div>

                <div class="grid grid-cols-2 gap-2">
                  <button onclick="CartService.add('${p.id}', 1)" ${!inStock ? 'disabled' : ''}
                    class="py-2 px-2 rounded-xl text-xs font-bold transition flex items-center justify-center gap-1 ${inStock ? 'bg-[#D32F2F] hover:bg-[#B71C1C] text-white shadow-xs' : 'bg-gray-200 text-gray-400 cursor-not-allowed'}">
                    <i class="fa-solid fa-cart-plus"></i> Thêm giỏ
                  </button>
                  <button onclick="CustomerService.requestWholesaleQuote('${UIHelper.escapeHTML(p.name)} (${UIHelper.escapeHTML(p.model)})')"
                    class="py-2 px-2 rounded-xl text-xs font-bold border border-gray-300 hover:border-[#D32F2F] text-gray-700 hover:text-[#D32F2F] transition flex items-center justify-center gap-1">
                    <i class="fa-solid fa-file-invoice"></i> Báo giá sỉ
                  </button>
                </div>
              </div>
            </div>
          </div>
        `;
      },

      openDetailModal(productId, activeSlide = 0) {
        const p = DB.products.find(x => x.id === productId);
        if (!p) return;
        const hasPromo = p.promoPrice && p.promoPrice < p.retailPrice;
        const inStock = p.stock > 0 && p.status === 'active';
        const slides = [
          { label: 'Góc chính diện', icon: p.icon || 'fa-plug', bg: p.imgColor },
          { label: 'Chi tiết công nghệ', icon: 'fa-microchip', bg: '#1F2937' },
          { label: 'Tem chính hãng & Bảo hành', icon: 'fa-award', bg: '#B71C1C' }
        ];
        const currentSlide = slides[activeSlide] || slides[0];

        const html = `
          <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div>
              <div class="h-64 rounded-2xl flex flex-col items-center justify-center p-6 border border-gray-200 transition" style="background: linear-gradient(135deg, ${currentSlide.bg}15, ${currentSlide.bg}35);">
                ${UIHelper.renderProductSVG({ ...p, icon: currentSlide.icon, imgColor: currentSlide.bg }, 'w-28 h-28')}
                <div class="mt-4 text-xs font-bold text-gray-700 bg-white px-3.5 py-1 rounded-full shadow-2xs border border-gray-200">
                  ${currentSlide.label} • Model: ${UIHelper.escapeHTML(p.model)}
                </div>
              </div>

              <!-- Thư viện 3 góc ảnh chuyển đổi -->
              <div class="grid grid-cols-3 gap-2.5 mt-3">
                ${slides.map((s, idx) => `
                  <button type="button" onclick="ProductService.openDetailModal('${p.id}', ${idx})"
                    class="p-2 rounded-xl border text-center text-[11px] font-semibold transition ${idx === activeSlide ? 'border-[#D32F2F] bg-red-50 text-[#D32F2F]' : 'border-gray-200 bg-gray-50 text-gray-600 hover:border-gray-300'}">
                    <i class="fa-solid ${s.icon} block text-sm mb-1"></i>${s.label}
                  </button>
                `).join('')}
              </div>

              <div class="grid grid-cols-3 gap-2 mt-3">
                <div class="p-2.5 rounded-xl bg-gray-50 border border-gray-200 text-center text-xs">
                  <div class="text-gray-400 text-[10px]">Thương hiệu</div>
                  <div class="font-bold text-gray-800">${UIHelper.escapeHTML(this.getBrandName(p.brandId))}</div>
                </div>
                <div class="p-2.5 rounded-xl bg-gray-50 border border-gray-200 text-center text-xs">
                  <div class="text-gray-400 text-[10px]">Xuất xứ</div>
                  <div class="font-bold text-gray-800">${UIHelper.escapeHTML(p.origin || 'Chính hãng')}</div>
                </div>
                <div class="p-2.5 rounded-xl bg-gray-50 border border-gray-200 text-center text-xs">
                  <div class="text-gray-400 text-[10px]">Bảo hành</div>
                  <div class="font-bold text-[#D32F2F]">${p.warrantyMonths} tháng</div>
                </div>
              </div>
            </div>

            <div class="flex flex-col">
              <div class="text-xs text-gray-500 mb-1">Ngành hàng: <strong class="text-gray-700">${UIHelper.escapeHTML(this.getCategoryName(p.catId))}</strong> • Mã SP: <span class="font-mono font-bold">${UIHelper.escapeHTML(p.code)}</span></div>
              <h2 class="text-lg sm:text-xl font-black text-gray-900 mb-3 leading-snug">${UIHelper.escapeHTML(p.name)}</h2>

              <div class="bg-red-50/80 border border-red-100 rounded-xl p-3.5 mb-4">
                <div class="flex items-baseline gap-3">
                  <span class="text-2xl font-black text-[#D32F2F]">${UIHelper.formatVND(hasPromo ? p.promoPrice : p.retailPrice)}</span>
                  ${hasPromo ? `<span class="text-sm text-gray-400 line-through">${UIHelper.formatVND(p.retailPrice)}</span>` : ''}
                </div>
                <div class="text-xs mt-1 flex items-center justify-between">
                  <span>Tình trạng kho: ${inStock ? `<strong class="text-emerald-600">Còn ${p.stock} sản phẩm sẵn kho</strong>` : `<strong class="text-red-600">Tạm hết hàng</strong>`}</span>
                  <span class="text-[11px] text-gray-500">Đã bao gồm VAT</span>
                </div>
              </div>

              <!-- Bảng thông số kỹ thuật -->
              <div class="border border-gray-200 rounded-xl overflow-hidden text-xs mb-4">
                <table class="w-full text-left">
                  <tbody class="divide-y divide-gray-100">
                    <tr class="bg-gray-50"><td class="p-2.5 font-bold text-gray-600 w-1/3">Công suất / Dung tích</td><td class="p-2.5 text-gray-800">${UIHelper.escapeHTML(p.power || 'Theo thông số hãng')}</td></tr>
                    <tr><td class="p-2.5 font-bold text-gray-600">Kích thước</td><td class="p-2.5 text-gray-800">${UIHelper.escapeHTML(p.dimensions || 'Đang cập nhật')}</td></tr>
                    <tr class="bg-gray-50"><td class="p-2.5 font-bold text-gray-600">Trọng lượng</td><td class="p-2.5 text-gray-800">${UIHelper.escapeHTML(p.weight || 'Đang cập nhật')}</td></tr>
                    <tr><td class="p-2.5 font-bold text-gray-600">Công nghệ nổi bật</td><td class="p-2.5 text-gray-800">${UIHelper.escapeHTML(p.specs)}</td></tr>
                  </tbody>
                </table>
              </div>

              <p class="text-xs text-gray-600 mb-4 leading-relaxed">${UIHelper.escapeHTML(p.desc)}</p>

              <div class="flex items-center gap-3 mb-4">
                <label class="text-xs font-bold text-gray-700">Số lượng cần mua:</label>
                <input id="detail-buy-qty" type="number" min="1" max="${Math.max(1, p.stock)}" value="1"
                  class="w-20 px-3 py-1.5 border border-gray-300 rounded-xl text-sm font-extrabold text-center" />
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-3 gap-2 mt-auto">
                <button onclick="ProductService.handleDetailBuy('${p.id}', false)" ${!inStock ? 'disabled' : ''}
                  class="py-2.5 px-3 rounded-xl font-bold text-xs border-2 border-[#D32F2F] text-[#D32F2F] hover:bg-red-50 transition disabled:opacity-50">
                  <i class="fa-solid fa-cart-plus mr-1"></i> Thêm vào giỏ
                </button>
                <button onclick="ProductService.handleDetailBuy('${p.id}', true)" ${!inStock ? 'disabled' : ''}
                  class="py-2.5 px-3 rounded-xl font-bold text-xs bg-[#D32F2F] hover:bg-[#B71C1C] text-white shadow transition disabled:opacity-50">
                  <i class="fa-solid fa-bolt mr-1"></i> Mua ngay
                </button>
                <button onclick="UIHelper.closeModal(); CustomerService.requestWholesaleQuote('${UIHelper.escapeHTML(p.name)} (${UIHelper.escapeHTML(p.model)})')"
                  class="py-2.5 px-3 rounded-xl font-bold text-xs bg-gray-900 hover:bg-black text-white transition">
                  <i class="fa-solid fa-headset mr-1"></i> Tư vấn / Báo giá
                </button>
              </div>
            </div>
          </div>
        `;
        UIHelper.openModal('Thông Tin Chi Tiết Sản Phẩm', html, 'max-w-4xl');
      },

      handleDetailBuy(productId, buyNow) {
        const qtyInput = document.getElementById('detail-buy-qty');
        const qty = Math.max(1, parseInt(qtyInput ? qtyInput.value : 1, 10) || 1);
        const ok = CartService.add(productId, qty);
        if (ok) {
          UIHelper.closeModal();
          if (buyNow) {
            CartService.closeDrawer();
            CustomerService.navigate('checkout');
          }
        }
      }
    };

    // =========================================================================
    // MÔ-ĐUN 5: CartService (GIỎ HÀNG, VOUCHER, ĐẶT HÀNG & TRỪ KHO)
    // =========================================================================
    const CartService = {
      items: JSON.parse(localStorage.getItem('TT_CART_V2') || '[]'),
      appliedPromo: null,

      save() {
        localStorage.setItem('TT_CART_V2', JSON.stringify(this.items));
        this.updateBadge();
      },

      updateBadge() {
        const count = this.items.reduce((s, i) => s + i.qty, 0);
        const el = document.getElementById('cart-badge-count');
        if (el) el.textContent = count;
      },

      add(productId, qty = 1) {
        const p = DB.products.find(x => x.id === productId);
        if (!p || p.status !== 'active' || p.stock <= 0) {
          UIHelper.toast('Sản phẩm hiện tạm hết hàng hoặc ngừng kinh doanh!', 'error');
          return false;
        }
        const existing = this.items.find(x => x.productId === productId);
        const currentQty = existing ? existing.qty : 0;
        if (currentQty + qty > p.stock) {
          UIHelper.toast(`Số lượng vượt quá tồn kho hiện tại (${p.stock} sản phẩm)!`, 'warning');
          return false;
        }
        if (existing) existing.qty += qty;
        else this.items.push({ productId: p.id, qty });
        this.save();
        UIHelper.toast(`Đã thêm "${p.name}" vào giỏ hàng!`, 'success');
        return true;
      },

      updateQty(productId, delta) {
        const item = this.items.find(x => x.productId === productId);
        const p = DB.products.find(x => x.id === productId);
        if (!item || !p) return;
        const next = item.qty + delta;
        if (next < 1) {
          UIHelper.toast('Số lượng tối thiểu là 1 sản phẩm.', 'info');
          return;
        }
        if (next > p.stock) {
          UIHelper.toast(`Tồn kho chỉ còn tối đa ${p.stock} sản phẩm!`, 'warning');
          return;
        }
        item.qty = next;
        this.save();
        this.renderDrawer();
      },

      remove(productId) {
        this.items = this.items.filter(x => x.productId !== productId);
        this.save();
        this.renderDrawer();
        if (CustomerService.currentView === 'checkout') CustomerService.renderCurrentView();
      },

      calculateTotals() {
        let subtotal = 0;
        const detailedItems = [];
        this.items.forEach(ci => {
          const p = DB.products.find(x => x.id === ci.productId);
          if (p && p.status === 'active') {
            const unitPrice = (p.promoPrice && p.promoPrice < p.retailPrice) ? p.promoPrice : p.retailPrice;
            const lineTotal = unitPrice * ci.qty;
            subtotal += lineTotal;
            detailedItems.push({ ...p, qty: ci.qty, unitPrice, lineTotal });
          }
        });

        let discount = 0;
        if (this.appliedPromo) {
          const pr = this.appliedPromo;
          if (subtotal >= pr.minOrder) {
            discount = pr.type === 'percent'
              ? Math.min(Math.round((subtotal * pr.value) / 100), pr.maxDiscount || Infinity)
              : pr.value;
          }
        }

        const shippingFee = subtotal === 0 ? 0 : (subtotal >= 2000000 ? 0 : 50000);
        const total = Math.max(0, subtotal - discount + shippingFee);
        return { detailedItems, subtotal, discount, shippingFee, total };
      },

      applyPromo() {
        const inp = document.getElementById('cart-promo-input');
        const code = (inp ? inp.value : '').trim().toUpperCase();
        if (!code) {
          UIHelper.toast('Vui lòng nhập mã giảm giá!', 'warning');
          return;
        }
        const promo = DB.promos.find(x => x.code.toUpperCase() === code && x.active && x.usedCount < x.limitCount);
        if (!promo) {
          UIHelper.toast('Mã giảm giá không tồn tại, đã hết lượt hoặc hết hạn!', 'error');
          return;
        }
        const { subtotal } = this.calculateTotals();
        if (subtotal < promo.minOrder) {
          UIHelper.toast(`Mã ${promo.code} áp dụng cho đơn tối thiểu ${UIHelper.formatVND(promo.minOrder)}!`, 'warning');
          return;
        }
        this.appliedPromo = promo;
        UIHelper.toast(`Đã áp dụng mã giảm giá ${promo.code}!`, 'success');
        this.renderDrawer();
      },

      openDrawer() {
        this.renderDrawer();
        document.getElementById('cart-drawer').classList.remove('hidden');
      },

      closeDrawer() {
        document.getElementById('cart-drawer').classList.add('hidden');
      },

      renderDrawer() {
        const body = document.getElementById('cart-drawer-body');
        const footer = document.getElementById('cart-drawer-footer');
        const { detailedItems, subtotal, discount, shippingFee, total } = this.calculateTotals();

        if (detailedItems.length === 0) {
          body.innerHTML = `
            <div class="text-center py-16">
              <i class="fa-solid fa-cart-arrow-down text-5xl text-gray-300 mb-3"></i>
              <p class="text-sm font-bold text-gray-600">Giỏ hàng của bạn đang trống</p>
              <p class="text-xs text-gray-400 mt-1">Hãy khám phá hàng trăm thiết bị điện gia dụng chính hãng.</p>
              <button onclick="CartService.closeDrawer(); CustomerService.navigate('products')" class="mt-4 px-5 py-2.5 bg-[#D32F2F] text-white rounded-xl text-xs font-bold">
                Tiếp tục mua hàng
              </button>
            </div>
          `;
          footer.innerHTML = '';
          return;
        }

        body.innerHTML = detailedItems.map(item => `
          <div class="flex gap-3 p-3 rounded-xl border border-gray-200 bg-white">
            <div class="w-16 h-16 rounded-xl flex items-center justify-center text-white text-xl flex-shrink-0" style="background-color: ${item.imgColor};">
              <i class="fa-solid ${item.icon || 'fa-plug'}"></i>
            </div>
            <div class="flex-1 min-w-0">
              <div class="text-xs font-bold text-gray-800 line-clamp-2">${UIHelper.escapeHTML(item.name)}</div>
              <div class="text-[11px] text-gray-500 mt-0.5">Model: ${UIHelper.escapeHTML(item.model)} • ${UIHelper.formatVND(item.unitPrice)}</div>
              <div class="flex items-center justify-between mt-2">
                <div class="inline-flex items-center border border-gray-300 rounded-lg overflow-hidden">
                  <button onclick="CartService.updateQty('${item.id}', -1)" class="px-2.5 py-1 bg-gray-100 hover:bg-gray-200 text-xs font-bold">-</button>
                  <span class="px-3 py-1 text-xs font-extrabold">${item.qty}</span>
                  <button onclick="CartService.updateQty('${item.id}', 1)" class="px-2.5 py-1 bg-gray-100 hover:bg-gray-200 text-xs font-bold">+</button>
                </div>
                <span class="text-xs font-black text-[#D32F2F]">${UIHelper.formatVND(item.lineTotal)}</span>
                <button onclick="CartService.remove('${item.id}')" class="text-gray-400 hover:text-red-600 text-xs p-1"><i class="fa-solid fa-trash"></i></button>
              </div>
            </div>
          </div>
        `).join('');

        footer.innerHTML = `
          <div class="flex gap-2 mb-3">
            <input id="cart-promo-input" type="text" value="${this.appliedPromo ? this.appliedPromo.code : ''}" placeholder="Mã KM: TIENTHINH10, GIAM500K..."
              class="flex-1 px-3 py-2 text-xs border border-gray-300 rounded-xl bg-white uppercase" />
            <button onclick="CartService.applyPromo()" class="px-3.5 py-2 bg-gray-900 text-white text-xs font-bold rounded-xl">Áp dụng</button>
          </div>
          <div class="space-y-1.5 text-xs mb-3">
            <div class="flex justify-between text-gray-600"><span>Tạm tính:</span><span class="font-semibold">${UIHelper.formatVND(subtotal)}</span></div>
            <div class="flex justify-between text-emerald-600"><span>Giảm giá:</span><span class="font-semibold">-${UIHelper.formatVND(discount)}</span></div>
            <div class="flex justify-between text-gray-600"><span>Phí vận chuyển:</span><span class="font-semibold">${shippingFee === 0 ? 'Miễn phí' : UIHelper.formatVND(shippingFee)}</span></div>
            <div class="flex justify-between text-sm font-black text-gray-900 pt-2 border-t border-gray-200">
              <span>Tổng thanh toán:</span><span class="text-[#D32F2F]">${UIHelper.formatVND(total)}</span>
            </div>
          </div>
          <div class="grid grid-cols-2 gap-2">
            <button onclick="CartService.closeDrawer()" class="py-2.5 rounded-xl border border-gray-300 text-xs font-bold text-gray-700 hover:bg-gray-100">
              Tiếp tục mua hàng
            </button>
            <button onclick="CartService.closeDrawer(); CustomerService.navigate('checkout')" class="py-2.5 rounded-xl bg-[#D32F2F] hover:bg-[#B71C1C] text-white text-xs font-extrabold shadow">
              Tiến hành đặt hàng
            </button>
          </div>
        `;
      },

      submitCheckout(e) {
        e.preventDefault();
        const { detailedItems, subtotal, discount, shippingFee, total } = this.calculateTotals();
        if (detailedItems.length === 0) return;

        // Kiểm tra tồn kho lần cuối trước khi tạo đơn
        for (const item of detailedItems) {
          const prod = DB.products.find(x => x.id === item.id);
          if (!prod || prod.stock < item.qty) {
            UIHelper.toast(`Sản phẩm "${item.name}" không đủ số lượng tồn kho!`, 'error');
            return;
          }
        }

        const orderId = UIHelper.genId('DH');
        const paymentMethod = document.querySelector('input[name="co-payment"]:checked').value;
        const newOrder = {
          id: orderId,
          createdAt: UIHelper.now(),
          customerName: document.getElementById('co-name').value.trim(),
          phone: document.getElementById('co-phone').value.trim(),
          email: document.getElementById('co-email').value.trim(),
          city: document.getElementById('co-city').value.trim(),
          district: document.getElementById('co-district').value.trim(),
          ward: document.getElementById('co-ward').value.trim(),
          address: document.getElementById('co-address').value.trim(),
          note: document.getElementById('co-note').value.trim(),
          items: detailedItems.map(i => ({
            productId: i.id, code: i.code, name: i.name, model: i.model,
            price: i.unitPrice, qty: i.qty, warrantyMonths: i.warrantyMonths
          })),
          subtotal, discount, shippingFee, total,
          paymentMethod,
          paymentStatus: 'Chờ xác nhận thanh toán',
          status: 'Chờ xác nhận',
          staff: 'Chưa phân công',
          history: [{ time: UIHelper.now(), status: 'Chờ xác nhận', note: 'Khách hàng đặt đơn trên website index.html' }]
        };

        if (this.appliedPromo) {
          const pr = DB.promos.find(x => x.id === this.appliedPromo.id);
          if (pr) pr.usedCount += 1;
        }

        DB.orders.unshift(newOrder);
        if (!DB.customers.some(c => c.phone === newOrder.phone)) {
          DB.customers.unshift({
            id: 'KH' + String(DB.customers.length + 1).padStart(3, '0'),
            name: newOrder.customerName,
            phone: newOrder.phone,
            email: newOrder.email,
            address: `${newOrder.address}, ${newOrder.ward}, ${newOrder.district}, ${newOrder.city}`,
            type: 'Khách lẻ',
            companyName: '',
            taxCode: '',
            createdAt: UIHelper.today(),
            status: 'Hoạt động',
            note: 'Tạo tự động khi đặt đơn hàng'
          });
        }

        AuditLogger.log(newOrder.customerName, 'Đơn hàng Website', `Đặt đơn hàng mới ${newOrder.id} trị giá ${UIHelper.formatVND(newOrder.total)}`);
        StorageEngine.save();

        this.items = [];
        this.appliedPromo = null;
        this.save();

        UIHelper.openModal('Tiếp Nhận Đơn Hàng Thành Công', `
          <div class="text-center space-y-3">
            <div class="w-16 h-16 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center text-3xl mx-auto">
              <i class="fa-solid fa-check"></i>
            </div>
            <h4 class="text-lg font-black text-gray-900">Đơn hàng của bạn đã được tiếp nhận!</h4>
            <p class="text-xs text-gray-600">Lưu ý: Hệ thống chỉ xác nhận thanh toán thành công sau khi đối soát thực tế. Bạn có thể tra cứu trạng thái đơn bằng mã bên dưới.</p>
            <div class="bg-gray-50 border border-gray-200 rounded-xl p-4 text-left text-xs space-y-1.5">
              <div><strong>Mã đơn hàng:</strong> <span class="text-[#D32F2F] font-black text-sm">${newOrder.id}</span></div>
              <div><strong>Người nhận:</strong> ${UIHelper.escapeHTML(newOrder.customerName)} (${UIHelper.escapeHTML(newOrder.phone)})</div>
              <div><strong>Địa chỉ:</strong> ${UIHelper.escapeHTML(newOrder.address)}, ${UIHelper.escapeHTML(newOrder.ward)}, ${UIHelper.escapeHTML(newOrder.district)}, ${UIHelper.escapeHTML(newOrder.city)}</div>
              <div><strong>Tổng thanh toán:</strong> <strong class="text-gray-900">${UIHelper.formatVND(newOrder.total)}</strong> (${newOrder.paymentMethod})</div>
              <div><strong>Trạng thái:</strong> <span class="bg-amber-100 text-amber-800 px-2 py-0.5 rounded font-bold">${newOrder.status}</span></div>
            </div>
            <div class="flex flex-wrap justify-center gap-2 pt-2">
              <button onclick="UIHelper.closeModal(); CustomerService.navigate('home')" class="px-4 py-2 bg-gray-800 text-white rounded-xl text-xs font-bold">Về trang chủ</button>
              <button onclick="UIHelper.closeModal(); AppRouter.switchMode('admin'); AdminService.navigate('orders')" class="px-4 py-2 bg-[#D32F2F] text-white rounded-xl text-xs font-bold">
                Xử lý đơn này tại Admin →
              </button>
            </div>
          </div>
        `, 'max-w-lg');
        CustomerService.navigate('home');
      }
    };

    // =========================================================================
    // MÔ-ĐUN 6: CustomerService (TOÀN BỘ GIAO DIỆN & NGHIỆP VỤ KHÁCH HÀNG)
    // =========================================================================
    const CustomerService = {
      currentView: 'home', // 'home' | 'products' | 'brands' | 'promo' | 'wholesale' | 'warranty' | 'news' | 'contact' | 'checkout'
      wholesaleTab: 'quote', // 'quote' | 'dealer'
      prefillQuoteProduct: '',
      user: JSON.parse(localStorage.getItem('TT_CUSTOMER_USER_V2') || 'null'),

      navigate(view) {
        this.currentView = view;
        document.querySelectorAll('.store-nav-link').forEach(btn => {
          if (btn.dataset.nav === view) {
            btn.className = 'store-nav-link px-3.5 py-2 rounded-lg text-[#D32F2F] bg-red-50 font-bold';
          } else {
            btn.className = 'store-nav-link px-3.5 py-2 rounded-lg text-gray-700 hover:text-[#D32F2F] hover:bg-gray-50';
          }
        });
        this.renderCurrentView();
        window.scrollTo({ top: 0, behavior: 'smooth' });
      },

      requestWholesaleQuote(productLabel) {
        this.prefillQuoteProduct = productLabel;
        this.wholesaleTab = 'quote';
        this.navigate('wholesale');
      },

      updateAccountHeaderUI() {
        const lbl = document.getElementById('header-account-label');
        if (lbl) lbl.textContent = this.user ? this.user.name : 'Đăng nhập / ĐK';
      },

      renderCurrentView() {
        const main = document.getElementById('store-main-content');
        const v = this.currentView;

        if (v === 'home') this.renderHome(main);
        else if (v === 'products' || v === 'promo') this.renderCatalog(main, v === 'promo');
        else if (v === 'brands') this.renderBrands(main);
        else if (v === 'wholesale') this.renderWholesale(main);
        else if (v === 'warranty') this.renderWarranty(main);
        else if (v === 'news') this.renderNews(main);
        else if (v === 'contact') this.renderContact(main);
        else if (v === 'checkout') this.renderCheckout(main);
      },

      renderHome(main) {
        const activeProducts = DB.products.filter(p => p.status === 'active');
        const featured = activeProducts.filter(p => p.featured).slice(0, 8);
        const promo = activeProducts.filter(p => p.promoPrice && p.promoPrice < p.retailPrice).slice(0, 4);
        const banner = DB.banners.find(b => b.active) || DB.banners[0];

        main.innerHTML = `
          <!-- Banner Hero -->
          <section class="relative rounded-3xl overflow-hidden bg-gradient-to-r from-[#B71C1C] via-[#D32F2F] to-[#8E0000] text-white p-6 sm:p-10 lg:p-12 shadow-lg mb-8">
            <div class="max-w-2xl relative z-10">
              <span class="inline-flex items-center gap-1.5 bg-white/15 backdrop-blur border border-white/25 text-xs font-bold px-3.5 py-1 rounded-full mb-3">
                <i class="fa-solid fa-award"></i> NHÀ PHÂN PHỐI CHÍNH HÃNG ĐA THƯƠNG HIỆU
              </span>
              <h1 class="text-2xl sm:text-4xl font-black leading-tight mb-3">
                ${UIHelper.escapeHTML(banner ? banner.title : 'ĐIỆN GIA DỤNG TIẾN THỊNH')}
              </h1>
              <p class="text-sm sm:text-base text-red-100 mb-6 leading-relaxed">
                ${UIHelper.escapeHTML(banner ? banner.subtitle : 'Phân phối sỉ & lẻ thiết bị điện lạnh, gia dụng chính hãng toàn quốc.')}
              </p>
              <div class="flex flex-wrap gap-3">
                <button onclick="CustomerService.navigate('products')" class="px-6 py-3 rounded-xl bg-white text-[#D32F2F] hover:bg-gray-100 font-extrabold text-sm shadow-md transition">
                  <i class="fa-solid fa-grid-2 mr-1.5"></i> Khám Phá Sản Phẩm
                </button>
                <button onclick="CustomerService.navigate('wholesale')" class="px-6 py-3 rounded-xl bg-neutral-900/85 hover:bg-neutral-900 text-white border border-white/20 font-bold text-sm transition">
                  <i class="fa-solid fa-handshake mr-1.5"></i> Đăng Ký Đại Lý / Báo Giá Sỉ
                </button>
              </div>
            </div>
            <div class="hidden lg:flex absolute right-12 top-1/2 -translate-y-1/2 w-64 h-64 rounded-full bg-white/10 items-center justify-center">
              <i class="fa-solid fa-house-signal text-8xl text-white/85"></i>
            </div>
          </section>

          <!-- 3 Khối cam kết phân phối -->
          <section class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-9">
            <div class="bg-white p-5 rounded-2xl border border-gray-200 flex items-center gap-4 shadow-2xs">
              <div class="w-12 h-12 rounded-2xl bg-red-50 text-[#D32F2F] flex items-center justify-center text-xl flex-shrink-0"><i class="fa-solid fa-certificate"></i></div>
              <div>
                <h3 class="font-extrabold text-sm text-gray-900">100% Chính Hãng Nguyên Đai</h3>
                <p class="text-xs text-gray-500 mt-0.5">Đầy đủ hóa đơn VAT, chứng nhận CO/CQ & bảo hành điện tử.</p>
              </div>
            </div>
            <div class="bg-white p-5 rounded-2xl border border-gray-200 flex items-center gap-4 shadow-2xs">
              <div class="w-12 h-12 rounded-2xl bg-red-50 text-[#D32F2F] flex items-center justify-center text-xl flex-shrink-0"><i class="fa-solid fa-hand-holding-dollar"></i></div>
              <div>
                <h3 class="font-extrabold text-sm text-gray-900">Chính Sách Giá Sỉ Tận Kho</h3>
                <p class="text-xs text-gray-500 mt-0.5">Chiết khấu bậc thang tới 25% cho đại lý, cửa hàng & dự án.</p>
              </div>
            </div>
            <div class="bg-white p-5 rounded-2xl border border-gray-200 flex items-center gap-4 shadow-2xs">
              <div class="w-12 h-12 rounded-2xl bg-red-50 text-[#D32F2F] flex items-center justify-center text-xl flex-shrink-0"><i class="fa-solid fa-truck-fast"></i></div>
              <div>
                <h3 class="font-extrabold text-sm text-gray-900">Giao Lắp Siêu Tốc Toàn Quốc</h3>
                <p class="text-xs text-gray-500 mt-0.5">Miễn phí giao nội thành đơn từ 2 triệu, hỗ trợ chành xe 63 tỉnh.</p>
              </div>
            </div>
          </section>

          <!-- 7 Danh mục sản phẩm -->
          <section class="mb-10">
            <div class="flex items-center justify-between mb-4">
              <h2 class="text-lg sm:text-xl font-black text-gray-900 flex items-center gap-2">
                <span class="w-1.5 h-6 bg-[#D32F2F] rounded-full"></span> Danh Mục Ngành Hàng
              </h2>
              <button onclick="CustomerService.navigate('products')" class="text-xs font-bold text-[#D32F2F] hover:underline">Xem tất cả →</button>
            </div>
            <div class="grid grid-cols-2 sm:grid-cols-4 lg:grid-cols-7 gap-3">
              ${DB.categories.filter(c => c.active).map(cat => `
                <button onclick="ProductService.filterByCategory('${cat.id}')" class="bg-white hover:bg-red-50/70 border border-gray-200 hover:border-[#D32F2F] rounded-2xl p-4 text-center transition group shadow-2xs">
                  <div class="w-12 h-12 mx-auto rounded-xl bg-red-50 group-hover:bg-[#D32F2F] text-[#D32F2F] group-hover:text-white flex items-center justify-center text-xl mb-2.5 transition">
                    <i class="fa-solid ${cat.icon}"></i>
                  </div>
                  <div class="text-xs font-bold text-gray-800 group-hover:text-[#D32F2F] leading-snug">${UIHelper.escapeHTML(cat.name)}</div>
                </button>
              `).join('')}
            </div>
          </section>

          <!-- Sản phẩm khuyến mãi nổi bật -->
          <section class="mb-10 bg-red-50/80 border border-red-100 rounded-3xl p-5 sm:p-7">
            <div class="flex items-center justify-between mb-4">
              <h2 class="text-lg sm:text-xl font-black text-[#B71C1C] flex items-center gap-2">
                <i class="fa-solid fa-fire text-[#D32F2F]"></i> Khuyến Mãi Giá Sốc Hôm Nay
              </h2>
              <button onclick="CustomerService.navigate('promo')" class="text-xs font-bold text-[#D32F2F] hover:underline">Xem tất cả ưu đãi →</button>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
              ${promo.map(p => ProductService.renderCard(p)).join('')}
            </div>
          </section>

          <!-- Sản phẩm phân phối nổi bật -->
          <section class="mb-10">
            <div class="flex items-center justify-between mb-4">
              <h2 class="text-lg sm:text-xl font-black text-gray-900 flex items-center gap-2">
                <span class="w-1.5 h-6 bg-[#D32F2F] rounded-full"></span> Sản Phẩm Phân Phối Nổi Bật
              </h2>
              <button onclick="CustomerService.navigate('products')" class="text-xs font-bold text-[#D32F2F] hover:underline">Xem toàn bộ danh mục →</button>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
              ${featured.map(p => ProductService.renderCard(p)).join('')}
            </div>
          </section>

          <!-- Thương hiệu đối tác -->
          <section class="bg-white rounded-3xl border border-gray-200 p-6">
            <div class="flex items-center justify-between mb-4">
              <h2 class="text-base sm:text-lg font-black text-gray-900">Thương Hiệu Đối Tác Chính Hãng</h2>
              <button onclick="CustomerService.navigate('brands')" class="text-xs font-bold text-[#D32F2F] hover:underline">Xem chi tiết hãng →</button>
            </div>
            <div class="grid grid-cols-2 sm:grid-cols-4 lg:grid-cols-6 gap-3">
              ${DB.brands.filter(b => b.active).map(b => `
                <button onclick="ProductService.filterByBrand('${b.id}')" class="p-3 rounded-xl border border-gray-200 hover:border-[#D32F2F] hover:bg-red-50/40 text-center transition">
                  <div class="font-black text-sm text-gray-800 hover:text-[#D32F2F]">${UIHelper.escapeHTML(b.name)}</div>
                  <div class="text-[10px] text-gray-400 mt-0.5">${UIHelper.escapeHTML(b.country)}</div>
                </button>
              `).join('')}
            </div>
          </section>
        `;
      },

      renderCatalog(main, onlyPromo) {
        const f = ProductService.filters;
        let list = DB.products.filter(p => p.status === 'active');
        if (onlyPromo) list = list.filter(p => p.promoPrice && p.promoPrice < p.retailPrice);

        if (f.search) {
          const q = f.search.toLowerCase();
          list = list.filter(p =>
            p.name.toLowerCase().includes(q) ||
            p.code.toLowerCase().includes(q) ||
            p.model.toLowerCase().includes(q) ||
            ProductService.getBrandName(p.brandId).toLowerCase().includes(q)
          );
        }
        if (f.catId !== 'ALL') list = list.filter(p => p.catId === f.catId);
        if (f.brandId !== 'ALL') list = list.filter(p => p.brandId === f.brandId);
        if (f.stockStatus === 'IN') list = list.filter(p => p.stock > 0);
        if (f.stockStatus === 'OUT') list = list.filter(p => p.stock <= 0);
        if (f.stockStatus === 'PROMO') list = list.filter(p => p.promoPrice && p.promoPrice < p.retailPrice);

        if (f.priceRange !== 'ALL') {
          list = list.filter(p => {
            const price = p.promoPrice || p.retailPrice;
            if (f.priceRange === 'UNDER5') return price < 5000000;
            if (f.priceRange === '5TO10') return price >= 5000000 && price <= 10000000;
            if (f.priceRange === '10TO20') return price > 10000000 && price <= 20000000;
            if (f.priceRange === 'OVER20') return price > 20000000;
            return true;
          });
        }

        if (f.sortBy === 'price_asc') list.sort((a, b) => (a.promoPrice || a.retailPrice) - (b.promoPrice || b.retailPrice));
        if (f.sortBy === 'price_desc') list.sort((a, b) => (b.promoPrice || b.retailPrice) - (a.promoPrice || a.retailPrice));
        if (f.sortBy === 'name_asc') list.sort((a, b) => a.name.localeCompare(b.name));

        const totalItems = list.length;
        const totalPages = Math.max(1, Math.ceil(totalItems / f.perPage));
        const currentPage = Math.min(Math.max(1, f.page), totalPages);
        const startIdx = (currentPage - 1) * f.perPage;
        const paginated = list.slice(startIdx, startIdx + f.perPage);

        main.innerHTML = `
          <div class="flex flex-wrap items-center justify-between gap-2 mb-5">
            <div>
              <h1 class="text-xl sm:text-2xl font-black text-gray-900">
                ${onlyPromo ? 'Chương Trình Khuyến Mãi Giá Sốc' : 'Danh Mục Sản Phẩm Điện Gia Dụng'}
              </h1>
              <p class="text-xs text-gray-500 mt-0.5">Tìm thấy <strong>${totalItems}</strong> sản phẩm chính hãng</p>
            </div>
            <button onclick="ProductService.resetFilters()" class="text-xs font-bold text-[#D32F2F] hover:underline">
              <i class="fa-solid fa-filter-circle-xmark mr-1"></i>Đặt lại bộ lọc
            </button>
          </div>

          <!-- Bộ lọc nâng cao -->
          <div class="bg-white p-4 rounded-2xl border border-gray-200 shadow-2xs mb-6 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-6 gap-3 text-xs">
            <input type="text" value="${UIHelper.escapeHTML(f.search)}" oninput="ProductService.updateFilter('search', this.value)"
              placeholder="Tên, mã SP, model..." class="px-3 py-2.5 border border-gray-300 rounded-xl focus:outline-none focus:border-[#D32F2F]" />

            <select onchange="ProductService.updateFilter('catId', this.value)" class="px-3 py-2.5 border border-gray-300 rounded-xl bg-white">
              <option value="ALL">Tất cả 7 danh mục</option>
              ${DB.categories.filter(c => c.active).map(c => `<option value="${c.id}" ${f.catId === c.id ? 'selected' : ''}>${UIHelper.escapeHTML(c.name)}</option>`).join('')}
            </select>

            <select onchange="ProductService.updateFilter('brandId', this.value)" class="px-3 py-2.5 border border-gray-300 rounded-xl bg-white">
              <option value="ALL">Tất cả thương hiệu</option>
              ${DB.brands.filter(b => b.active).map(b => `<option value="${b.id}" ${f.brandId === b.id ? 'selected' : ''}>${UIHelper.escapeHTML(b.name)}</option>`).join('')}
            </select>

            <select onchange="ProductService.updateFilter('priceRange', this.value)" class="px-3 py-2.5 border border-gray-300 rounded-xl bg-white">
              <option value="ALL" ${f.priceRange === 'ALL' ? 'selected' : ''}>Mọi khoảng giá</option>
              <option value="UNDER5" ${f.priceRange === 'UNDER5' ? 'selected' : ''}>Dưới 5 triệu</option>
              <option value="5TO10" ${f.priceRange === '5TO10' ? 'selected' : ''}>Từ 5 - 10 triệu</option>
              <option value="10TO20" ${f.priceRange === '10TO20' ? 'selected' : ''}>Từ 10 - 20 triệu</option>
              <option value="OVER20" ${f.priceRange === 'OVER20' ? 'selected' : ''}>Trên 20 triệu</option>
            </select>

            <select onchange="ProductService.updateFilter('stockStatus', this.value)" class="px-3 py-2.5 border border-gray-300 rounded-xl bg-white">
              <option value="ALL" ${f.stockStatus === 'ALL' ? 'selected' : ''}>Tất cả tình trạng</option>
              <option value="IN" ${f.stockStatus === 'IN' ? 'selected' : ''}>Còn hàng sẵn kho</option>
              <option value="OUT" ${f.stockStatus === 'OUT' ? 'selected' : ''}>Tạm hết hàng</option>
              <option value="PROMO" ${f.stockStatus === 'PROMO' ? 'selected' : ''}>Đang giảm giá</option>
            </select>

            <select onchange="ProductService.updateFilter('sortBy', this.value)" class="px-3 py-2.5 border border-gray-300 rounded-xl bg-white font-bold">
              <option value="newest" ${f.sortBy === 'newest' ? 'selected' : ''}>Sắp xếp: Mới nhất</option>
              <option value="price_asc" ${f.sortBy === 'price_asc' ? 'selected' : ''}>Giá: Thấp → Cao</option>
              <option value="price_desc" ${f.sortBy === 'price_desc' ? 'selected' : ''}>Giá: Cao → Thấp</option>
              <option value="name_asc" ${f.sortBy === 'name_asc' ? 'selected' : ''}>Tên: A → Z</option>
            </select>
          </div>

          ${paginated.length > 0 ? `
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
              ${paginated.map(p => ProductService.renderCard(p)).join('')}
            </div>

            <!-- Phân trang -->
            ${totalPages > 1 ? `
              <div class="mt-8 flex items-center justify-center gap-2">
                <button onclick="ProductService.updateFilter('page', ${currentPage - 1})" ${currentPage <= 1 ? 'disabled' : ''}
                  class="px-3.5 py-2 rounded-xl border border-gray-300 bg-white text-xs font-bold disabled:opacity-40">← Trước</button>
                ${Array.from({ length: totalPages }, (_, i) => i + 1).map(pg => `
                  <button onclick="ProductService.updateFilter('page', ${pg})"
                    class="w-9 h-9 rounded-xl text-xs font-extrabold transition ${pg === currentPage ? 'bg-[#D32F2F] text-white shadow' : 'bg-white border border-gray-300 text-gray-700 hover:border-[#D32F2F]'}">
                    ${pg}
                  </button>
                `).join('')}
                <button onclick="ProductService.updateFilter('page', ${currentPage + 1})" ${currentPage >= totalPages ? 'disabled' : ''}
                  class="px-3.5 py-2 rounded-xl border border-gray-300 bg-white text-xs font-bold disabled:opacity-40">Sau →</button>
              </div>
            ` : ''}
          ` : `
            <div class="bg-white rounded-2xl border border-gray-200 p-12 text-center">
              <i class="fa-solid fa-box-open text-4xl text-gray-300 mb-3"></i>
              <p class="text-gray-700 font-bold">Không tìm thấy sản phẩm phù hợp với tiêu chí lọc.</p>
              <button onclick="ProductService.resetFilters()" class="mt-3 px-5 py-2 bg-[#D32F2F] text-white rounded-xl text-xs font-bold">Xóa toàn bộ bộ lọc</button>
            </div>
          `}
        `;
      },

      renderBrands(main) {
        main.innerHTML = `
          <div class="mb-6">
            <h1 class="text-2xl font-black text-gray-900">Thương Hiệu Điện Gia Dụng Phân Phối</h1>
            <p class="text-xs sm:text-sm text-gray-500 mt-1">Tiến Thịnh là đối tác phân phối chính hãng của 12 tập đoàn điện máy hàng đầu thế giới.</p>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
            ${DB.brands.filter(b => b.active).map(b => {
              const count = DB.products.filter(p => p.brandId === b.id && p.status === 'active').length;
              return `
                <div class="bg-white rounded-2xl border border-gray-200 p-5 hover:border-[#D32F2F] hover:shadow-lg transition flex flex-col">
                  <div class="flex items-center justify-between mb-3">
                    <div class="flex items-center gap-2.5">
                      <div class="w-10 h-10 rounded-xl bg-red-50 text-[#D32F2F] font-black flex items-center justify-center text-sm">${b.name.slice(0, 2).toUpperCase()}</div>
                      <div>
                        <h3 class="font-black text-base text-gray-900">${UIHelper.escapeHTML(b.name)}</h3>
                        <span class="text-[11px] text-gray-500">${UIHelper.escapeHTML(b.country)}</span>
                      </div>
                    </div>
                  </div>
                  <p class="text-xs text-gray-600 flex-1 mb-4 leading-relaxed">${UIHelper.escapeHTML(b.desc)}</p>
                  <div class="flex items-center justify-between pt-3 border-t border-gray-100 text-xs">
                    <span class="text-gray-500 font-semibold">${count} sản phẩm sẵn kho</span>
                    <button onclick="ProductService.filterByBrand('${b.id}')" class="font-extrabold text-[#D32F2F] hover:underline">Xem sản phẩm →</button>
                  </div>
                </div>
              `;
            }).join('')}
          </div>
        `;
      },

      renderWholesale(main) {
        const isQuote = this.wholesaleTab === 'quote';
        main.innerHTML = `
          <div class="max-w-4xl mx-auto">
            <div class="bg-gradient-to-r from-neutral-900 to-neutral-800 text-white rounded-3xl p-6 sm:p-8 mb-6 shadow-md">
              <span class="bg-[#D32F2F] text-white text-xs font-bold px-3 py-1 rounded-full">KÊNH PHÂN PHỐI B2B & ĐẠI LÝ</span>
              <h1 class="text-2xl sm:text-3xl font-black mt-3">Hợp Tác Đại Lý & Báo Giá Sỉ Dự Án</h1>
              <p class="text-xs sm:text-sm text-gray-300 mt-2">Hưởng chính sách chiết khấu bậc thang tới 25%, hỗ trợ vận chuyển tận kho đại lý, công nợ linh hoạt và đầy đủ chứng từ VAT, CO/CQ.</p>
            </div>

            <!-- Tabs chuyển đổi 2 Form -->
            <div class="flex gap-2 mb-5">
              <button onclick="CustomerService.wholesaleTab='quote'; CustomerService.renderCurrentView()"
                class="flex-1 py-3 px-4 rounded-2xl font-extrabold text-xs sm:text-sm transition border ${isQuote ? 'bg-[#D32F2F] text-white border-[#D32F2F] shadow' : 'bg-white text-gray-700 border-gray-200 hover:border-[#D32F2F]'}">
                <i class="fa-solid fa-file-invoice-dollar mr-1.5"></i> (A) Form Yêu Cầu Báo Giá Sỉ / Dự Án
              </button>
              <button onclick="CustomerService.wholesaleTab='dealer'; CustomerService.renderCurrentView()"
                class="flex-1 py-3 px-4 rounded-2xl font-extrabold text-xs sm:text-sm transition border ${!isQuote ? 'bg-[#D32F2F] text-white border-[#D32F2F] shadow' : 'bg-white text-gray-700 border-gray-200 hover:border-[#D32F2F]'}">
                <i class="fa-solid fa-handshake mr-1.5"></i> (B) Form Đăng Ký Mở Đại Lý Phân Phối
              </button>
            </div>

            ${isQuote ? `
              <form onsubmit="CustomerService.submitWholesaleForm(event, 'quote')" class="bg-white rounded-2xl border border-gray-200 p-6 sm:p-8 shadow-2xs space-y-4 text-xs">
                <h2 class="text-base font-black text-gray-900 border-b border-gray-100 pb-2.5">Yêu Cầu Lập Bảng Báo Giá Sỉ Nhanh</h2>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div>
                    <label class="block font-bold text-gray-700 mb-1">Họ tên người liên hệ <span class="text-red-600">*</span></label>
                    <input id="ws-contact" type="text" required class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" placeholder="Nguyễn Văn A" />
                  </div>
                  <div>
                    <label class="block font-bold text-gray-700 mb-1">Tên cửa hàng / Doanh nghiệp <span class="text-red-600">*</span></label>
                    <input id="ws-company" type="text" required class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" placeholder="Công ty / Cửa hàng Điện máy..." />
                  </div>
                  <div>
                    <label class="block font-bold text-gray-700 mb-1">Số điện thoại <span class="text-red-600">*</span></label>
                    <input id="ws-phone" type="tel" required pattern="[0-9]{9,11}" class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" placeholder="0912345678" />
                  </div>
                  <div>
                    <label class="block font-bold text-gray-700 mb-1">Email nhận file báo giá <span class="text-red-600">*</span></label>
                    <input id="ws-email" type="email" required class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" placeholder="baogia@doanhnghiep.vn" />
                  </div>
                  <div>
                    <label class="block font-bold text-gray-700 mb-1">Loại khách hàng <span class="text-red-600">*</span></label>
                    <select id="ws-type" class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl bg-white">
                      <option value="Đại lý">Đại lý phân phối</option>
                      <option value="Cửa hàng">Cửa hàng bán lẻ</option>
                      <option value="Doanh nghiệp">Doanh nghiệp mua sử dụng</option>
                      <option value="Nhà thầu">Nhà thầu dự án / Công trình</option>
                    </select>
                  </div>
                  <div>
                    <label class="block font-bold text-gray-700 mb-1">Mã số thuế (nếu có)</label>
                    <input id="ws-tax" type="text" class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" placeholder="0101234567" />
                  </div>
                </div>
                <div>
                  <label class="block font-bold text-gray-700 mb-1">Địa chỉ nhận hàng / Công trình <span class="text-red-600">*</span></label>
                  <input id="ws-address" type="text" required class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" placeholder="Số nhà, đường, quận/huyện, tỉnh/thành phố" />
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                  <div>
                    <label class="block font-bold text-gray-700 mb-1">Sản phẩm / Model quan tâm <span class="text-red-600">*</span></label>
                    <input id="ws-product" type="text" required value="${UIHelper.escapeHTML(this.prefillQuoteProduct)}" class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" placeholder="VD: Điều hòa Daikin, Tủ lạnh..." />
                  </div>
                  <div>
                    <label class="block font-bold text-gray-700 mb-1">Tổng số lượng dự kiến <span class="text-red-600">*</span></label>
                    <input id="ws-qty" type="number" min="1" value="10" required class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" />
                  </div>
                  <div>
                    <label class="block font-bold text-gray-700 mb-1">Tần suất nhập hàng</label>
                    <select id="ws-freq" class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl bg-white">
                      <option value="Mua 1 lần theo đơn">Mua 1 lần theo đơn</option>
                      <option value="Hàng tuần">Hàng tuần</option>
                      <option value="Hàng tháng" selected>Hàng tháng</option>
                      <option value="Theo tiến độ dự án">Theo tiến độ dự án</option>
                    </select>
                  </div>
                </div>
                <div>
                  <label class="block font-bold text-gray-700 mb-1">Nội dung yêu cầu chi tiết & Đính kèm danh mục (nếu có)</label>
                  <textarea id="ws-note" rows="3" class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" placeholder="Ghi rõ danh sách các model cần báo giá, yêu cầu VAT, vận chuyển..."></textarea>
                </div>
                <div class="flex justify-end">
                  <button type="submit" class="px-6 py-3 rounded-xl bg-[#D32F2F] hover:bg-[#B71C1C] text-white font-extrabold text-sm shadow">
                    <i class="fa-solid fa-paper-plane mr-1.5"></i> Gửi Yêu Cầu Báo Giá Sỉ
                  </button>
                </div>
              </form>
            ` : `
              <form onsubmit="CustomerService.submitWholesaleForm(event, 'dealer')" class="bg-white rounded-2xl border border-gray-200 p-6 sm:p-8 shadow-2xs space-y-4 text-xs">
                <h2 class="text-base font-black text-gray-900 border-b border-gray-100 pb-2.5">Hồ Sơ Đăng Ký Đại Lý Phân Phối Chính Thức</h2>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div>
                    <label class="block font-bold text-gray-700 mb-1">Tên cửa hàng / Doanh nghiệp <span class="text-red-600">*</span></label>
                    <input id="dl-company" type="text" required class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" placeholder="Siêu thị Điện máy..." />
                  </div>
                  <div>
                    <label class="block font-bold text-gray-700 mb-1">Người đại diện pháp luật / Quản lý <span class="text-red-600">*</span></label>
                    <input id="dl-rep" type="text" required class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" />
                  </div>
                  <div>
                    <label class="block font-bold text-gray-700 mb-1">Số điện thoại liên hệ <span class="text-red-600">*</span></label>
                    <input id="dl-phone" type="tel" required pattern="[0-9]{9,11}" class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" />
                  </div>
                  <div>
                    <label class="block font-bold text-gray-700 mb-1">Email doanh nghiệp <span class="text-red-600">*</span></label>
                    <input id="dl-email" type="email" required class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" />
                  </div>
                  <div>
                    <label class="block font-bold text-gray-700 mb-1">Mã số thuế <span class="text-red-600">*</span></label>
                    <input id="dl-tax" type="text" required class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" />
                  </div>
                  <div>
                    <label class="block font-bold text-gray-700 mb-1">Quy mô mặt bằng kinh doanh <span class="text-red-600">*</span></label>
                    <input id="dl-scale" type="text" required class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" placeholder="VD: Showroom 150m² mặt đường lớn" />
                  </div>
                </div>
                <div>
                  <label class="block font-bold text-gray-700 mb-1">Địa chỉ điểm bán / Kho hàng <span class="text-red-600">*</span></label>
                  <input id="dl-address" type="text" required class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" />
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div>
                    <label class="block font-bold text-gray-700 mb-1">Nhóm ngành hàng quan tâm <span class="text-red-600">*</span></label>
                    <input id="dl-group" type="text" required class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" placeholder="Tủ lạnh, Điều hòa, Gia dụng bếp..." />
                  </div>
                  <div>
                    <label class="block font-bold text-gray-700 mb-1">Sản lượng nhập dự kiến / tháng <span class="text-red-600">*</span></label>
                    <input id="dl-volume" type="text" required class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" placeholder="VD: 150 - 200 triệu/tháng" />
                  </div>
                </div>
                <div>
                  <label class="block font-bold text-gray-700 mb-1">Tệp hồ sơ GPKD / Ảnh mặt bằng (tùy chọn)</label>
                  <input type="file" class="w-full px-3 py-2 text-xs border border-gray-300 rounded-xl bg-gray-50" />
                </div>
                <div class="flex justify-end">
                  <button type="submit" class="px-6 py-3 rounded-xl bg-[#D32F2F] hover:bg-[#B71C1C] text-white font-extrabold text-sm shadow">
                    <i class="fa-solid fa-file-signature mr-1.5"></i> Gửi Hồ Sơ Đăng Ký Đại Lý
                  </button>
                </div>
              </form>
            `}
          </div>
        `;
      },

      submitWholesaleForm(e, formType) {
        e.preventDefault();
        if (formType === 'quote') {
          const qId = UIHelper.genId('BG');
          const newQuote = {
            id: qId,
            createdAt: UIHelper.now(),
            contactName: document.getElementById('ws-contact').value.trim(),
            companyName: document.getElementById('ws-company').value.trim(),
            phone: document.getElementById('ws-phone').value.trim(),
            email: document.getElementById('ws-email').value.trim(),
            address: document.getElementById('ws-address').value.trim(),
            taxCode: document.getElementById('ws-tax').value.trim(),
            customerType: document.getElementById('ws-type').value,
            productInterest: document.getElementById('ws-product').value.trim(),
            expectedQty: Number(document.getElementById('ws-qty').value) || 1,
            frequency: document.getElementById('ws-freq').value,
            note: document.getElementById('ws-note').value.trim(),
            status: 'Mới tiếp nhận',
            lineItems: [{ name: document.getElementById('ws-product').value.trim(), qty: Number(document.getElementById('ws-qty').value) || 1, unitPrice: 0 }],
            discountAmount: 0,
            shippingFee: 0,
            validUntil: '2026-12-31',
            quotedTotal: 0,
            discountNote: '',
            staff: 'Chưa phân công'
          };
          DB.quotes.unshift(newQuote);
          AuditLogger.log(newQuote.companyName, 'Báo giá sỉ', `Gửi yêu cầu báo giá ${qId}`);
          StorageEngine.save();
          this.prefillQuoteProduct = '';

          UIHelper.openModal('Đã Gửi Yêu Cầu Báo Giá Thành Công', `
            <div class="text-center space-y-3 text-xs">
              <div class="w-14 h-14 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center text-2xl mx-auto"><i class="fa-solid fa-file-circle-check"></i></div>
              <h4 class="font-black text-base text-gray-900">Mã yêu cầu báo giá: <span class="text-[#D32F2F]">${qId}</span></h4>
              <p class="text-gray-600">Yêu cầu đã được chuyển sang phòng kinh doanh B2B trong trang quản trị Admin để lập báo giá chiết khấu.</p>
              <button onclick="UIHelper.closeModal(); AppRouter.switchMode('admin'); AdminService.navigate('quotes')" class="px-4 py-2 bg-[#D32F2F] text-white rounded-xl font-bold">
                Xem & Lập báo giá tại Admin →
              </button>
            </div>
          `, 'max-w-md');
          e.target.reset();
        } else {
          const dId = 'DL' + String(DB.dealers.length + 1).padStart(3, '0');
          const newDealer = {
            id: dId,
            companyName: document.getElementById('dl-company').value.trim(),
            repName: document.getElementById('dl-rep').value.trim(),
            phone: document.getElementById('dl-phone').value.trim(),
            email: document.getElementById('dl-email').value.trim(),
            address: document.getElementById('dl-address').value.trim(),
            taxCode: document.getElementById('dl-tax').value.trim(),
            scale: document.getElementById('dl-scale').value.trim(),
            interestGroup: document.getElementById('dl-group').value.trim(),
            expectedVolume: document.getElementById('dl-volume').value.trim(),
            status: 'Chờ duyệt',
            priceTier: 'Chưa gán nhóm giá',
            staff: 'Chưa phân công'
          };
          DB.dealers.unshift(newDealer);
          AuditLogger.log(newDealer.companyName, 'Đăng ký Đại lý', `Nộp hồ sơ đăng ký đại lý ${dId}`);
          StorageEngine.save();

          UIHelper.openModal('Tiếp Nhận Hồ Sơ Đại Lý Thành Công', `
            <div class="text-center space-y-3 text-xs">
              <div class="w-14 h-14 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center text-2xl mx-auto"><i class="fa-solid fa-handshake"></i></div>
              <h4 class="font-black text-base text-gray-900">Mã hồ sơ đại lý: <span class="text-[#D32F2F]">${dId}</span></h4>
              <p class="text-gray-600">Hồ sơ đăng ký đại lý của quý đối tác đã được chuyển tới Ban quản trị Tiến Thịnh để thẩm định và gán nhóm chiết khấu.</p>
              <button onclick="UIHelper.closeModal(); AppRouter.switchMode('admin'); AdminService.navigate('dealers')" class="px-4 py-2 bg-[#D32F2F] text-white rounded-xl font-bold">
                Duyệt hồ sơ tại Admin →
              </button>
            </div>
          `, 'max-w-md');
          e.target.reset();
        }
      },

      renderWarranty(main) {
        main.innerHTML = `
          <div class="max-w-5xl mx-auto">
            <div class="mb-6">
              <h1 class="text-2xl font-black text-gray-900">Tra Cứu & Yêu Cầu Bảo Hành Điện Tử</h1>
              <p class="text-xs sm:text-sm text-gray-500 mt-1">Xác minh thời hạn bảo hành chính hãng hoặc gửi phiếu yêu cầu kỹ thuật trực tuyến.</p>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
              <!-- Form 10: Tra cứu bảo hành -->
              <div class="bg-white rounded-2xl border border-gray-200 p-6 shadow-2xs">
                <h2 class="text-base font-black text-[#D32F2F] mb-1"><i class="fa-solid fa-magnifying-glass mr-1.5"></i>1. Tra Cứu Bảo Hành & Tiến Độ Sửa Chữa</h2>
                <p class="text-xs text-gray-500 mb-4">Nhập đúng Mã đơn hàng (hoặc Mã phiếu BH) và Số điện thoại mua hàng để xác minh.</p>

                <form onsubmit="CustomerService.lookupWarranty(event)" class="space-y-3.5 text-xs">
                  <div>
                    <label class="block font-bold text-gray-700 mb-1">Mã đơn hàng / Mã phiếu bảo hành <span class="text-red-600">*</span></label>
                    <input id="wl-code" type="text" required class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" placeholder="VD: DH2026001 hoặc BH2026001" />
                  </div>
                  <div>
                    <label class="block font-bold text-gray-700 mb-1">Số điện thoại mua hàng <span class="text-red-600">*</span></label>
                    <input id="wl-phone" type="tel" required class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" placeholder="VD: 0912345678" />
                  </div>
                  <div>
                    <label class="block font-bold text-gray-700 mb-1">Số Serial sản phẩm (tùy chọn)</label>
                    <input id="wl-serial" type="text" class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" placeholder="VD: DK202688991" />
                  </div>
                  <button type="submit" class="w-full py-3 bg-neutral-900 hover:bg-black text-white font-extrabold rounded-xl text-sm transition">
                    Tra Cứu Thông Tin Bảo Hành
                  </button>
                </form>

                <div id="warranty-lookup-result" class="mt-4"></div>
              </div>

              <!-- Form 11: Gửi yêu cầu bảo hành -->
              <div class="bg-white rounded-2xl border border-gray-200 p-6 shadow-2xs">
                <h2 class="text-base font-black text-[#D32F2F] mb-1"><i class="fa-solid fa-screwdriver-wrench mr-1.5"></i>2. Gửi Yêu Cầu Bảo Hành Trực Tuyến</h2>
                <p class="text-xs text-gray-500 mb-4">Tạo phiếu yêu cầu bảo hành gửi trực tiếp tới Trung tâm Kỹ thuật Tiến Thịnh.</p>

                <form onsubmit="CustomerService.submitWarranty(event)" class="space-y-3 text-xs">
                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                      <label class="block font-bold text-gray-700 mb-1">Họ tên khách hàng <span class="text-red-600">*</span></label>
                      <input id="wr-name" type="text" required class="w-full px-3 py-2 text-sm border border-gray-300 rounded-xl" />
                    </div>
                    <div>
                      <label class="block font-bold text-gray-700 mb-1">Số điện thoại <span class="text-red-600">*</span></label>
                      <input id="wr-phone" type="tel" required pattern="[0-9]{9,11}" class="w-full px-3 py-2 text-sm border border-gray-300 rounded-xl" />
                    </div>
                  </div>
                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                      <label class="block font-bold text-gray-700 mb-1">Mã đơn hàng <span class="text-red-600">*</span></label>
                      <input id="wr-order" type="text" required class="w-full px-3 py-2 text-sm border border-gray-300 rounded-xl" placeholder="DH2026..." />
                    </div>
                    <div>
                      <label class="block font-bold text-gray-700 mb-1">Ngày mua hàng</label>
                      <input id="wr-date" type="date" class="w-full px-3 py-2 text-sm border border-gray-300 rounded-xl" />
                    </div>
                  </div>
                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                      <label class="block font-bold text-gray-700 mb-1">Tên sản phẩm / Model <span class="text-red-600">*</span></label>
                      <input id="wr-product" type="text" required class="w-full px-3 py-2 text-sm border border-gray-300 rounded-xl" />
                    </div>
                    <div>
                      <label class="block font-bold text-gray-700 mb-1">Số Serial máy</label>
                      <input id="wr-serial" type="text" class="w-full px-3 py-2 text-sm border border-gray-300 rounded-xl" />
                    </div>
                  </div>
                  <div>
                    <label class="block font-bold text-gray-700 mb-1">Mô tả chi tiết hiện tượng lỗi <span class="text-red-600">*</span></label>
                    <textarea id="wr-issue" rows="2" required class="w-full px-3 py-2 text-sm border border-gray-300 rounded-xl" placeholder="Mô tả lỗi gặp phải, mã lỗi hiển thị (nếu có)..."></textarea>
                  </div>
                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                      <label class="block font-bold text-gray-700 mb-1">Địa chỉ kiểm tra <span class="text-red-600">*</span></label>
                      <input id="wr-address" type="text" required class="w-full px-3 py-2 text-sm border border-gray-300 rounded-xl" />
                    </div>
                    <div>
                      <label class="block font-bold text-gray-700 mb-1">Thời gian thuận tiện liên hệ</label>
                      <input id="wr-time" type="text" class="w-full px-3 py-2 text-sm border border-gray-300 rounded-xl" placeholder="VD: Sáng 9h-11h" />
                    </div>
                  </div>
                  <button type="submit" class="w-full py-3 bg-[#D32F2F] hover:bg-[#B71C1C] text-white font-extrabold rounded-xl text-sm shadow transition">
                    Gửi Yêu Cầu Bảo Hành
                  </button>
                </form>
              </div>
            </div>
          </div>
        `;
      },

      lookupWarranty(e) {
        e.preventDefault();
        const code = document.getElementById('wl-code').value.trim().toUpperCase();
        const phone = document.getElementById('wl-phone').value.trim();
        const serial = document.getElementById('wl-serial').value.trim().toUpperCase();
        const box = document.getElementById('warranty-lookup-result');

        const wReq = DB.warranties.find(w =>
          (w.id.toUpperCase() === code || w.orderId.toUpperCase() === code || (serial && w.serial.toUpperCase() === serial)) &&
          w.phone === phone
        );
        if (wReq) {
          box.innerHTML = `
            <div class="p-4 rounded-xl bg-blue-50 border border-blue-200 text-xs space-y-1.5">
              <div class="flex justify-between items-center">
                <strong class="text-sm text-blue-900">Phiếu Bảo Hành: ${wReq.id}</strong>
                <span class="bg-blue-600 text-white px-2.5 py-0.5 rounded-full font-bold">${wReq.status}</span>
              </div>
              <div><strong>Sản phẩm:</strong> ${UIHelper.escapeHTML(wReq.productName)} (${UIHelper.escapeHTML(wReq.model)})</div>
              <div><strong>Serial:</strong> ${UIHelper.escapeHTML(wReq.serial || 'Chưa cập nhật')} • <strong>Ngày mua:</strong> ${wReq.purchaseDate || 'Theo đơn'}</div>
              <div><strong>Kết quả xử lý kỹ thuật:</strong> ${UIHelper.escapeHTML(wReq.resultNote || 'Kỹ thuật viên đang kiểm tra hồ sơ')}</div>
            </div>
          `;
          return;
        }

        const ord = DB.orders.find(o => o.id.toUpperCase() === code && o.phone === phone);
        if (ord) {
          box.innerHTML = `
            <div class="p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-xs space-y-2">
              <div class="font-extrabold text-emerald-900">Bảo Hành Điện Tử Chính Hãng - Đơn ${ord.id}</div>
              <div><strong>Khách hàng:</strong> ${UIHelper.escapeHTML(ord.customerName)} • <strong>Ngày mua:</strong> ${ord.createdAt.slice(0, 10)}</div>
              ${ord.items.map(it => `
                <div class="p-2.5 bg-white rounded-lg border border-emerald-100">
                  <div class="font-bold text-gray-800">${UIHelper.escapeHTML(it.name)}</div>
                  <div class="text-gray-600 mt-0.5">Thời hạn bảo hành: <strong class="text-[#D32F2F]">${it.warrantyMonths || 24} tháng</strong> kể từ ngày mua (${ord.createdAt.slice(0, 10)}).</div>
                </div>
              `).join('')}
            </div>
          `;
          return;
        }

        box.innerHTML = `<div class="p-3.5 rounded-xl bg-red-50 border border-red-200 text-xs text-red-700 font-medium">Không tìm thấy dữ liệu khớp với Mã đơn/Phiếu BH và Số điện thoại đã nhập. Vui lòng kiểm tra lại!</div>`;
      },

      submitWarranty(e) {
        e.preventDefault();
        const wId = UIHelper.genId('BH');
        const newW = {
          id: wId,
          createdAt: UIHelper.now(),
          customerName: document.getElementById('wr-name').value.trim(),
          phone: document.getElementById('wr-phone').value.trim(),
          email: '',
          orderId: document.getElementById('wr-order').value.trim().toUpperCase(),
          productName: document.getElementById('wr-product').value.trim(),
          model: document.getElementById('wr-product').value.trim(),
          serial: document.getElementById('wr-serial').value.trim().toUpperCase(),
          purchaseDate: document.getElementById('wr-date').value,
          issueDesc: document.getElementById('wr-issue').value.trim(),
          address: document.getElementById('wr-address').value.trim(),
          preferredTime: document.getElementById('wr-time').value.trim() || 'Giờ hành chính',
          status: 'Mới tiếp nhận',
          staff: 'Chưa phân công',
          resultNote: ''
        };
        DB.warranties.unshift(newW);
        AuditLogger.log(newW.customerName, 'Bảo hành Website', `Tạo phiếu bảo hành ${wId} cho đơn ${newW.orderId}`);
        StorageEngine.save();

        UIHelper.openModal('Đã Tạo Phiếu Yêu Cầu Bảo Hành', `
          <div class="text-center space-y-3 text-xs">
            <div class="w-14 h-14 rounded-full bg-blue-100 text-blue-600 flex items-center justify-center text-2xl mx-auto"><i class="fa-solid fa-screwdriver-wrench"></i></div>
            <h4 class="font-black text-base text-gray-900">Mã phiếu bảo hành: <span class="text-[#D32F2F]">${wId}</span></h4>
            <p class="text-gray-600">Bạn có thể dùng mã <strong>${wId}</strong> và SĐT <strong>${newW.phone}</strong> để tra cứu tiến độ xử lý bất cứ lúc nào.</p>
            <button onclick="UIHelper.closeModal(); AppRouter.switchMode('admin'); AdminService.navigate('warranties')" class="px-4 py-2 bg-[#D32F2F] text-white rounded-xl font-bold">
              Xử lý phiếu này tại Admin →
            </button>
          </div>
        `, 'max-w-md');
        e.target.reset();
      },

      renderNews(main) {
        main.innerHTML = `
          <div class="max-w-5xl mx-auto">
            <div class="mb-6">
              <h1 class="text-2xl font-black text-gray-900">Tin Tức, Tư Vấn & Chính Sách Phân Phối</h1>
              <p class="text-xs sm:text-sm text-gray-500 mt-1">Cập nhật thông tin khuyến mãi, bảng chiết khấu đại lý và cẩm nang chọn mua thiết bị điện gia dụng.</p>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
              ${DB.news.filter(n => n.status === 'Đã đăng').map(n => `
                <article class="bg-white rounded-2xl border border-gray-200 p-6 hover:border-[#D32F2F] transition flex flex-col">
                  <div class="flex items-center gap-2 text-xs text-gray-500 mb-2">
                    <span class="bg-red-50 text-[#D32F2F] font-bold px-2.5 py-0.5 rounded-full">${UIHelper.escapeHTML(n.category)}</span>
                    <span>${n.date}</span> • <span>${UIHelper.escapeHTML(n.author)}</span>
                  </div>
                  <h2 class="font-extrabold text-base sm:text-lg text-gray-900 mb-2">${UIHelper.escapeHTML(n.title)}</h2>
                  <p class="text-xs text-gray-600 leading-relaxed flex-1">${UIHelper.escapeHTML(n.summary)}</p>
                </article>
              `).join('')}
            </div>
          </div>
        `;
      },

      renderContact(main) {
        main.innerHTML = `
          <div class="max-w-5xl mx-auto space-y-6">
            <div class="bg-white rounded-2xl border border-gray-200 p-6 sm:p-8">
              <h1 class="text-2xl font-black text-[#D32F2F] mb-2">Giới Thiệu Nhà Phân Phối Điện Gia Dụng Tiến Thịnh</h1>
              <p class="text-xs sm:text-sm text-gray-700 leading-relaxed">
                Với hệ thống tổng kho quy mô lớn và mạng lưới đối tác rộng khắp, <strong>Điện Gia Dụng Tiến Thịnh</strong> cam kết cung cấp nguồn hàng điện tử, điện lạnh, thiết bị nhà bếp chính hãng 100% với mức giá cạnh tranh nhất thị trường cho cả khách mua lẻ, đại lý và nhà thầu công trình.
              </p>
              <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mt-5 text-xs">
                <div class="p-4 rounded-xl bg-gray-50 border border-gray-200">
                  <div class="font-extrabold text-gray-900 mb-1"><i class="fa-solid fa-truck text-[#D32F2F] mr-1.5"></i>Chính Sách Giao Hàng</div>
                  <p class="text-gray-600 leading-relaxed">${UIHelper.escapeHTML(DB.settings.policyShipping)}</p>
                </div>
                <div class="p-4 rounded-xl bg-gray-50 border border-gray-200">
                  <div class="font-extrabold text-gray-900 mb-1"><i class="fa-solid fa-rotate-left text-[#D32F2F] mr-1.5"></i>Chính Sách Đổi Trả</div>
                  <p class="text-gray-600 leading-relaxed">${UIHelper.escapeHTML(DB.settings.policyReturn)}</p>
                </div>
                <div class="p-4 rounded-xl bg-gray-50 border border-gray-200">
                  <div class="font-extrabold text-gray-900 mb-1"><i class="fa-solid fa-shield-halved text-[#D32F2F] mr-1.5"></i>Chính Sách Bảo Hành</div>
                  <p class="text-gray-600 leading-relaxed">${UIHelper.escapeHTML(DB.settings.policyWarranty)}</p>
                </div>
              </div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-5 gap-6">
              <div class="md:col-span-2 bg-white rounded-2xl border border-gray-200 p-6 space-y-3.5 text-xs h-fit">
                <h2 class="text-base font-black text-gray-900">Thông Tin Liên Hệ Tổng Kho</h2>
                <p><i class="fa-solid fa-location-dot text-[#D32F2F] w-5"></i><strong>Địa chỉ:</strong> ${UIHelper.escapeHTML(DB.settings.address)}</p>
                <p><i class="fa-solid fa-phone text-[#D32F2F] w-5"></i><strong>Hotline:</strong> ${UIHelper.escapeHTML(DB.settings.hotline)}</p>
                <p><i class="fa-solid fa-envelope text-[#D32F2F] w-5"></i><strong>Email:</strong> ${UIHelper.escapeHTML(DB.settings.email)}</p>
                <p><i class="fa-solid fa-clock text-[#D32F2F] w-5"></i><strong>Giờ làm việc:</strong> ${UIHelper.escapeHTML(DB.settings.hours)}</p>
                <div class="p-3 rounded-xl bg-red-50 border border-red-100 text-gray-700">
                  <strong>Tài khoản ngân hàng chính thức:</strong>
                  <p class="mt-1 text-gray-600">${UIHelper.escapeHTML(DB.settings.bankInfo)}</p>
                </div>
              </div>

              <div class="md:col-span-3 bg-white rounded-2xl border border-gray-200 p-6">
                <h2 class="text-base font-black text-gray-900 mb-1">Form Gửi Yêu Cầu Tư Vấn / CSKH</h2>
                <p class="text-xs text-gray-500 mb-4">Yêu cầu của bạn sẽ được gửi thẳng tới bộ phận Chăm sóc Khách hàng Tiến Thịnh.</p>
                <form onsubmit="CustomerService.submitContact(event)" class="space-y-3 text-xs">
                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                      <label class="block font-bold text-gray-700 mb-1">Họ và tên <span class="text-red-600">*</span></label>
                      <input id="ct-name" type="text" required class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" />
                    </div>
                    <div>
                      <label class="block font-bold text-gray-700 mb-1">Số điện thoại <span class="text-red-600">*</span></label>
                      <input id="ct-phone" type="tel" required pattern="[0-9]{9,11}" class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" />
                    </div>
                  </div>
                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                      <label class="block font-bold text-gray-700 mb-1">Email</label>
                      <input id="ct-email" type="email" class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" />
                    </div>
                    <div>
                      <label class="block font-bold text-gray-700 mb-1">Chủ đề cần hỗ trợ</label>
                      <select id="ct-topic" class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl bg-white">
                        <option value="Tư vấn mua lẻ sản phẩm">Tư vấn mua lẻ sản phẩm</option>
                        <option value="Hợp tác đại lý / Mua sỉ">Hợp tác đại lý / Mua sỉ</option>
                        <option value="Mua dự án / Số lượng lớn">Mua dự án / Số lượng lớn</option>
                        <option value="Hỗ trợ đơn hàng / Giao vận">Hỗ trợ đơn hàng / Giao vận</option>
                      </select>
                    </div>
                  </div>
                  <div>
                    <label class="block font-bold text-gray-700 mb-1">Thời gian thuận tiện liên hệ</label>
                    <input id="ct-time" type="text" class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" placeholder="VD: Trong giờ hành chính hoặc buổi tối 18h-20h" />
                  </div>
                  <div>
                    <label class="block font-bold text-gray-700 mb-1">Nội dung chi tiết <span class="text-red-600">*</span></label>
                    <textarea id="ct-content" rows="3" required class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" placeholder="Nhập sản phẩm hoặc vấn đề bạn cần tư vấn..."></textarea>
                  </div>
                  <button type="submit" class="px-6 py-3 bg-[#D32F2F] hover:bg-[#B71C1C] text-white font-extrabold rounded-xl text-sm shadow transition">
                    Gửi Yêu Cầu Tư Vấn
                  </button>
                </form>
              </div>
            </div>
          </div>
        `;
      },

      submitContact(e) {
        e.preventDefault();
        const cId = UIHelper.genId('LH');
        const newC = {
          id: cId,
          createdAt: UIHelper.now(),
          name: document.getElementById('ct-name').value.trim(),
          phone: document.getElementById('ct-phone').value.trim(),
          email: document.getElementById('ct-email').value.trim(),
          topic: document.getElementById('ct-topic').value,
          preferredTime: document.getElementById('ct-time').value.trim(),
          content: document.getElementById('ct-content').value.trim(),
          status: 'Mới',
          staff: 'Chưa phân công',
          note: ''
        };
        DB.contacts.unshift(newC);
        AuditLogger.log(newC.name, 'Liên hệ CSKH', `Gửi yêu cầu tư vấn ${cId}`);
        StorageEngine.save();
        UIHelper.toast(`Đã gửi yêu cầu liên hệ (${cId}). CSKH Tiến Thịnh sẽ phản hồi sớm!`, 'success');
        e.target.reset();
      },

      renderCheckout(main) {
        const { detailedItems, subtotal, discount, shippingFee, total } = CartService.calculateTotals();
        if (detailedItems.length === 0) {
          main.innerHTML = `
            <div class="bg-white rounded-2xl border border-gray-200 p-12 text-center max-w-lg mx-auto">
              <i class="fa-solid fa-bag-shopping text-4xl text-gray-300 mb-3"></i>
              <h2 class="text-lg font-extrabold text-gray-800">Giỏ hàng chưa có sản phẩm để thanh toán</h2>
              <button onclick="CustomerService.navigate('products')" class="mt-4 px-5 py-2.5 bg-[#D32F2F] text-white rounded-xl text-xs font-bold">Quay lại chọn sản phẩm</button>
            </div>
          `;
          return;
        }

        const u = this.user || {};
        main.innerHTML = `
          <div class="max-w-5xl mx-auto">
            <h1 class="text-2xl font-black text-gray-900 mb-5">Đặt Hàng & Thanh Toán</h1>
            <form onsubmit="CartService.submitCheckout(event)" class="grid grid-cols-1 lg:grid-cols-12 gap-6">
              <div class="lg:col-span-7 bg-white rounded-2xl border border-gray-200 p-6 space-y-4">
                <h2 class="text-base font-black text-gray-800 border-b border-gray-100 pb-2.5">1. Thông Tin Người Nhận Hàng</h2>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5 text-xs">
                  <div>
                    <label class="block font-bold text-gray-700 mb-1">Họ và tên người nhận <span class="text-red-600">*</span></label>
                    <input id="co-name" type="text" required value="${UIHelper.escapeHTML(u.name || '')}" class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" />
                  </div>
                  <div>
                    <label class="block font-bold text-gray-700 mb-1">Số điện thoại <span class="text-red-600">*</span></label>
                    <input id="co-phone" type="tel" required pattern="[0-9]{9,11}" value="${UIHelper.escapeHTML(u.phone || '')}" class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" />
                  </div>
                </div>
                <div class="text-xs">
                  <label class="block font-bold text-gray-700 mb-1">Email nhận xác nhận đơn</label>
                  <input id="co-email" type="email" value="${UIHelper.escapeHTML(u.email || '')}" class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" />
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 text-xs">
                  <div>
                    <label class="block font-bold text-gray-700 mb-1">Tỉnh / Thành phố <span class="text-red-600">*</span></label>
                    <input id="co-city" type="text" required value="Hà Nội" class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" />
                  </div>
                  <div>
                    <label class="block font-bold text-gray-700 mb-1">Quận / Huyện <span class="text-red-600">*</span></label>
                    <input id="co-district" type="text" required class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" placeholder="Quận Hoàng Mai" />
                  </div>
                  <div>
                    <label class="block font-bold text-gray-700 mb-1">Phường / Xã <span class="text-red-600">*</span></label>
                    <input id="co-ward" type="text" required class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" placeholder="Phường Giáp Bát" />
                  </div>
                </div>
                <div class="text-xs">
                  <label class="block font-bold text-gray-700 mb-1">Địa chỉ chi tiết <span class="text-red-600">*</span></label>
                  <input id="co-address" type="text" required value="${UIHelper.escapeHTML(u.address || '')}" class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-xl" placeholder="Số nhà, ngõ, tên đường..." />
                </div>
                <div class="text-xs">
                  <label class="block font-bold text-gray-700 mb-1">Ghi chú giao hàng / lắp đặt</label>
                  <textarea id="co-note" rows="2" class="w-full px-3.5 py-2 text-sm border border-gray-300 rounded-xl" placeholder="VD: Giao giờ hành chính, hỗ trợ lắp đặt..."></textarea>
                </div>

                <h2 class="text-base font-black text-gray-800 border-b border-gray-100 pb-2.5 pt-2">2. Phương Thức Thanh Toán</h2>
                <div class="space-y-2.5 text-xs">
                  <label class="flex items-start gap-3 p-3.5 rounded-xl border border-gray-200 cursor-pointer hover:border-[#D32F2F]">
                    <input type="radio" name="co-payment" value="COD" checked onchange="document.getElementById('co-bank-details').classList.add('hidden')" class="mt-0.5 accent-[#D32F2F]" />
                    <div>
                      <div class="font-bold text-gray-800">Thanh toán tiền mặt khi nhận hàng (COD)</div>
                      <div class="text-gray-500 mt-0.5">Kiểm tra ngoại quan hàng nguyên đai nguyên kiện trước khi thanh toán.</div>
                    </div>
                  </label>
                  <label class="flex items-start gap-3 p-3.5 rounded-xl border border-gray-200 cursor-pointer hover:border-[#D32F2F]">
                    <input type="radio" name="co-payment" value="Chuyển khoản ngân hàng" onchange="document.getElementById('co-bank-details').classList.remove('hidden')" class="mt-0.5 accent-[#D32F2F]" />
                    <div class="flex-1">
                      <div class="font-bold text-gray-800">Chuyển khoản ngân hàng theo thông tin chính thức</div>
                      <div id="co-bank-details" class="hidden mt-2 p-3 rounded-xl bg-red-50 border border-red-100 text-gray-700">
                        ${UIHelper.escapeHTML(DB.settings.bankInfo)}<br/>
                        <span class="text-[11px] text-[#D32F2F] font-bold">* Hệ thống chỉ cập nhật trạng thái đã thanh toán sau khi kế toán xác nhận giao dịch thực tế.</span>
                      </div>
                    </div>
                  </label>
                </div>
              </div>

              <div class="lg:col-span-5 bg-white rounded-2xl border border-gray-200 p-6 h-fit space-y-4">
                <h2 class="text-base font-black text-gray-800 border-b border-gray-100 pb-2.5">Tóm Tắt Đơn Hàng (${detailedItems.length} sản phẩm)</h2>
                <div class="space-y-3 max-h-64 overflow-y-auto scrollbar-thin">
                  ${detailedItems.map(i => `
                    <div class="flex justify-between gap-2 text-xs border-b border-gray-100 pb-2">
                      <div>
                        <div class="font-bold text-gray-800">${UIHelper.escapeHTML(i.name)}</div>
                        <div class="text-gray-500">SL: ${i.qty} x ${UIHelper.formatVND(i.unitPrice)}</div>
                      </div>
                      <div class="font-extrabold text-gray-900 whitespace-nowrap">${UIHelper.formatVND(i.lineTotal)}</div>
                    </div>
                  `).join('')}
                </div>

                <div class="space-y-2 text-xs pt-2">
                  <div class="flex justify-between text-gray-600"><span>Tạm tính:</span><span>${UIHelper.formatVND(subtotal)}</span></div>
                  <div class="flex justify-between text-emerald-600"><span>Giảm giá:</span><span>-${UIHelper.formatVND(discount)}</span></div>
                  <div class="flex justify-between text-gray-600"><span>Phí vận chuyển:</span><span>${shippingFee === 0 ? 'Miễn phí' : UIHelper.formatVND(shippingFee)}</span></div>
                  <div class="flex justify-between text-base font-black text-gray-900 pt-2 border-t border-gray-200">
                    <span>Tổng thanh toán:</span><span class="text-[#D32F2F]">${UIHelper.formatVND(total)}</span>
                  </div>
                </div>

                <button type="submit" class="w-full py-3.5 rounded-xl bg-[#D32F2F] hover:bg-[#B71C1C] text-white font-extrabold text-sm shadow-lg transition">
                  Xác Nhận Đặt Hàng
                </button>
              </div>
            </form>
          </div>
        `;
      },

      openAuthModal() {
        if (this.user) {
          const myOrders = DB.orders.filter(o => o.phone === this.user.phone || (this.user.email && o.email === this.user.email));
          UIHelper.openModal('Hồ Sơ Tài Khoản Khách Hàng', `
            <div class="space-y-4 text-xs">
              <div class="p-4 rounded-xl bg-red-50 border border-red-100 flex items-center justify-between">
                <div>
                  <div class="font-black text-base text-gray-900">${UIHelper.escapeHTML(this.user.name)}</div>
                  <div class="text-gray-600">${UIHelper.escapeHTML(this.user.phone)} • ${UIHelper.escapeHTML(this.user.email || 'Chưa cập nhật email')}</div>
                </div>
                <button onclick="CustomerService.logout()" class="px-3.5 py-2 bg-white border border-gray-300 rounded-xl font-bold text-[#D32F2F]">Đăng xuất</button>
              </div>
              <h4 class="font-extrabold text-sm text-gray-800">Lịch sử đơn hàng của bạn (${myOrders.length})</h4>
              ${myOrders.length > 0 ? myOrders.map(o => `
                <div class="p-3 rounded-xl border border-gray-200 flex justify-between items-center">
                  <div>
                    <div class="font-extrabold text-[#D32F2F]">${o.id} <span class="text-gray-400 font-normal">(${o.createdAt})</span></div>
                    <div class="text-gray-700 mt-0.5">Tổng thanh toán: <strong>${UIHelper.formatVND(o.total)}</strong></div>
                  </div>
                  <span class="px-2.5 py-1 rounded-full bg-amber-100 text-amber-800 font-bold">${o.status}</span>
                </div>
              `).join('') : '<p class="text-gray-500">Bạn chưa có đơn hàng nào trên hệ thống.</p>'}
            </div>
          `, 'max-w-lg');
          return;
        }

        UIHelper.openModal('Đăng Nhập / Đăng Ký Khách Hàng', `
          <div class="grid grid-cols-1 md:grid-cols-2 gap-6 text-xs">
            <form onsubmit="CustomerService.login(event)" class="space-y-3 border-b md:border-b-0 md:border-r border-gray-200 pb-4 md:pb-0 md:pr-5">
              <h4 class="font-black text-sm text-gray-900">Đăng Nhập Tài Khoản</h4>
              <div>
                <label class="block font-bold mb-1">Số điện thoại hoặc Email <span class="text-red-600">*</span></label>
                <input id="cust-login-id" type="text" required class="w-full px-3 py-2.5 border border-gray-300 rounded-xl" placeholder="VD: 0912345678" />
              </div>
              <div>
                <label class="block font-bold mb-1">Mật khẩu <span class="text-red-600">*</span></label>
                <input id="cust-login-pass" type="password" required class="w-full px-3 py-2.5 border border-gray-300 rounded-xl" placeholder="••••••••" />
              </div>
              <button type="submit" class="w-full py-2.5 bg-[#D32F2F] text-white font-extrabold rounded-xl">Đăng Nhập</button>
            </form>

            <form onsubmit="CustomerService.register(event)" class="space-y-2.5">
              <h4 class="font-black text-sm text-gray-900">Đăng Ký Thành Viên Mới</h4>
              <div>
                <label class="block font-bold mb-1">Họ và tên <span class="text-red-600">*</span></label>
                <input id="cust-reg-name" type="text" required class="w-full px-3 py-2 border border-gray-300 rounded-xl" />
              </div>
              <div class="grid grid-cols-2 gap-2">
                <div>
                  <label class="block font-bold mb-1">Số điện thoại <span class="text-red-600">*</span></label>
                  <input id="cust-reg-phone" type="tel" required pattern="[0-9]{9,11}" class="w-full px-3 py-2 border border-gray-300 rounded-xl" />
                </div>
                <div>
                  <label class="block font-bold mb-1">Email <span class="text-red-600">*</span></label>
                  <input id="cust-reg-email" type="email" required class="w-full px-3 py-2 border border-gray-300 rounded-xl" />
                </div>
              </div>
              <div class="grid grid-cols-2 gap-2">
                <div>
                  <label class="block font-bold mb-1">Mật khẩu <span class="text-red-600">*</span></label>
                  <input id="cust-reg-pass" type="password" minlength="6" required class="w-full px-3 py-2 border border-gray-300 rounded-xl" />
                </div>
                <div>
                  <label class="block font-bold mb-1">Nhập lại MK <span class="text-red-600">*</span></label>
                  <input id="cust-reg-pass2" type="password" minlength="6" required class="w-full px-3 py-2 border border-gray-300 rounded-xl" />
                </div>
              </div>
              <label class="flex items-center gap-2 text-[11px] text-gray-600">
                <input type="checkbox" required class="accent-[#D32F2F]" /> Tôi đồng ý điều khoản & chính sách bảo mật Tiến Thịnh.
              </label>
              <button type="submit" class="w-full py-2.5 bg-gray-900 text-white font-extrabold rounded-xl">Đăng Ký Tài Khoản</button>
            </form>
          </div>
        `, 'max-w-2xl');
      },

      login(e) {
        e.preventDefault();
        const id = document.getElementById('cust-login-id').value.trim();
        const found = DB.customers.find(c => c.phone === id || c.email === id);
        const userObj = found || { name: 'Khách hàng Thành viên', phone: id, email: id.includes('@') ? id : '' };
        this.user = userObj;
        localStorage.setItem('TT_CUSTOMER_USER_V2', JSON.stringify(userObj));
        this.updateAccountHeaderUI();
        UIHelper.closeModal();
        UIHelper.toast(`Xin chào ${userObj.name}!`, 'success');
      },

      register(e) {
        e.preventDefault();
        const p1 = document.getElementById('cust-reg-pass').value;
        const p2 = document.getElementById('cust-reg-pass2').value;
        if (p1 !== p2) {
          UIHelper.toast('Mật khẩu nhập lại không trùng khớp!', 'error');
          return;
        }
        const userObj = {
          id: 'KH' + String(DB.customers.length + 1).padStart(3, '0'),
          name: document.getElementById('cust-reg-name').value.trim(),
          phone: document.getElementById('cust-reg-phone').value.trim(),
          email: document.getElementById('cust-reg-email').value.trim(),
          address: '',
          type: 'Khách lẻ',
          companyName: '',
          taxCode: '',
          createdAt: UIHelper.today(),
          status: 'Hoạt động',
          note: 'Đăng ký trực tuyến'
        };
        DB.customers.unshift(userObj);
        StorageEngine.save();
        this.user = userObj;
        localStorage.setItem('TT_CUSTOMER_USER_V2', JSON.stringify(userObj));
        this.updateAccountHeaderUI();
        UIHelper.closeModal();
        UIHelper.toast('Đăng ký tài khoản thành công!', 'success');
      },

      logout() {
        this.user = null;
        localStorage.removeItem('TT_CUSTOMER_USER_V2');
        this.updateAccountHeaderUI();
        UIHelper.closeModal();
        UIHelper.toast('Đã đăng xuất tài khoản khách hàng.', 'info');
      },

      openOrderLookupModal() {
        UIHelper.openModal('Tra Cứu Trạng Thái Đơn Hàng', `
          <form onsubmit="CustomerService.lookupOrder(event)" class="space-y-3 text-xs">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block font-bold mb-1">Mã đơn hàng <span class="text-red-600">*</span></label>
                <input id="ol-id" type="text" required class="w-full px-3 py-2.5 border border-gray-300 rounded-xl" placeholder="VD: DH2026003" />
              </div>
              <div>
                <label class="block font-bold mb-1">Số điện thoại đặt hàng <span class="text-red-600">*</span></label>
                <input id="ol-phone" type="tel" required class="w-full px-3 py-2.5 border border-gray-300 rounded-xl" placeholder="VD: 0903445566" />
              </div>
            </div>
            <button type="submit" class="px-5 py-2.5 bg-[#D32F2F] text-white font-bold rounded-xl">Tra Cứu Đơn Hàng</button>
            <div id="ol-result" class="pt-2"></div>
          </form>
        `, 'max-w-lg');
      },

      lookupOrder(e) {
        e.preventDefault();
        const id = document.getElementById('ol-id').value.trim().toUpperCase();
        const phone = document.getElementById('ol-phone').value.trim();
        const ord = DB.orders.find(o => o.id.toUpperCase() === id && o.phone === phone);
        const box = document.getElementById('ol-result');
        if (!ord) {
          box.innerHTML = `<div class="p-3 rounded-xl bg-red-50 text-red-700 border border-red-200 font-medium">Không tìm thấy đơn hàng khớp với mã và số điện thoại đã nhập.</div>`;
          return;
        }
        box.innerHTML = `
          <div class="p-4 rounded-xl bg-gray-50 border border-gray-200 space-y-2">
            <div class="flex justify-between items-center">
              <strong class="text-sm text-[#D32F2F]">${ord.id}</strong>
              <span class="px-2.5 py-0.5 rounded-full bg-amber-100 text-amber-800 font-bold">${ord.status}</span>
            </div>
            <div><strong>Người nhận:</strong> ${UIHelper.escapeHTML(ord.customerName)} • ${UIHelper.escapeHTML(ord.address)}, ${UIHelper.escapeHTML(ord.district)}, ${UIHelper.escapeHTML(ord.city)}</div>
            <div><strong>Tổng thanh toán:</strong> ${UIHelper.formatVND(ord.total)} (${ord.paymentMethod} - ${ord.paymentStatus})</div>
            <div class="pt-2 border-t border-gray-200">
              <strong>Nhật ký trạng thái đơn hàng:</strong>
              <ul class="mt-1 space-y-1 text-[11px] text-gray-600">
                ${(ord.history || []).map(h => `<li>• <strong>${h.time}</strong>: [${h.status}] ${UIHelper.escapeHTML(h.note)}</li>`).join('')}
              </ul>
            </div>
          </div>
        `;
      },

      openPolicyModal(type) {
        const titles = {
          shipping: 'Chính Sách Giao Hàng & Lắp Đặt Toàn Quốc',
          return: 'Chính Sách Đổi Trả Sản Phẩm 30 Ngày',
          privacy: 'Điều Khoản Sử Dụng & Chính Sách Bảo Mật'
        };
        const contents = {
          shipping: DB.settings.policyShipping,
          return: DB.settings.policyReturn,
          privacy: DB.settings.policyPrivacy
        };
        UIHelper.openModal(titles[type] || 'Chính sách Tiến Thịnh', `
          <div class="text-xs text-gray-700 space-y-3 leading-relaxed">
            <p>${UIHelper.escapeHTML(contents[type])}</p>
            <div class="p-3 rounded-xl bg-gray-50 border border-gray-200">
              <strong>Tổng đài hỗ trợ khách hàng & đại lý:</strong> ${UIHelper.escapeHTML(DB.settings.hotline)} • Email: ${UIHelper.escapeHTML(DB.settings.email)}
            </div>
          </div>
        `, 'max-w-lg');
      }
    };

    // =========================================================================
    // MÔ-ĐUN 7: AdminService & ReportService (QUẢN TRỊ 18 PHÂN HỆ & PHÂN QUYỀN)
    // =========================================================================
    const AdminService = {
      loggedIn: sessionStorage.getItem('TT_ADMIN_LOGGED_V2') === '1',
      currentUser: JSON.parse(sessionStorage.getItem('TT_ADMIN_USER_V2') || 'null'),
      currentView: 'dashboard',
      productFilter: { search: '', status: 'ALL', page: 1, perPage: 8 },
      orderStatusFilter: 'ALL',

      // Ma trận phân quyền thực thi theo 5 vai trò
      ROLE_PERMISSIONS: {
        'Admin': ['dashboard', 'products', 'categories', 'brands', 'orders', 'customers', 'dealers', 'quotes', 'inventory', 'stock_in', 'stock_out', 'warranties', 'suppliers', 'staff', 'promos', 'cms', 'contacts', 'reports', 'settings'],
        'Quản lý bán hàng': ['dashboard', 'orders', 'customers', 'dealers', 'quotes', 'promos', 'contacts', 'reports'],
        'Nhân viên kho': ['dashboard', 'inventory', 'stock_in', 'stock_out', 'suppliers', 'reports'],
        'Nhân viên bảo hành': ['dashboard', 'warranties', 'contacts', 'orders'],
        'Nhân viên nội dung': ['dashboard', 'products', 'categories', 'brands', 'cms']
      },

      MENU_ITEMS: [
        { group: 'Tổng quan', id: 'dashboard', icon: 'fa-chart-pie', label: 'Dashboard' },
        { group: 'Hàng hóa & Kho', id: 'products', icon: 'fa-box-open', label: 'Sản phẩm' },
        { group: 'Hàng hóa & Kho', id: 'categories', icon: 'fa-folder-tree', label: 'Danh mục' },
        { group: 'Hàng hóa & Kho', id: 'brands', icon: 'fa-award', label: 'Thương hiệu' },
        { group: 'Hàng hóa & Kho', id: 'inventory', icon: 'fa-warehouse', label: 'Kho hàng & Kiểm kê' },
        { group: 'Hàng hóa & Kho', id: 'stock_in', icon: 'fa-arrow-right-to-bracket', label: 'Phiếu nhập kho' },
        { group: 'Hàng hóa & Kho', id: 'stock_out', icon: 'fa-arrow-right-from-bracket', label: 'Phiếu xuất kho' },
        { group: 'Hàng hóa & Kho', id: 'suppliers', icon: 'fa-truck-field', label: 'Nhà cung cấp' },
        { group: 'Kinh doanh & B2B', id: 'orders', icon: 'fa-receipt', label: 'Đơn hàng', badgeKey: 'orders' },
        { group: 'Kinh doanh & B2B', id: 'quotes', icon: 'fa-file-invoice-dollar', label: 'Yêu cầu báo giá', badgeKey: 'quotes' },
        { group: 'Kinh doanh & B2B', id: 'dealers', icon: 'fa-handshake', label: 'Đại lý phân phối' },
        { group: 'Kinh doanh & B2B', id: 'customers', icon: 'fa-users', label: 'Khách hàng' },
        { group: 'Kinh doanh & B2B', id: 'promos', icon: 'fa-tags', label: 'Khuyến mãi' },
        { group: 'Hậu mãi & Nội dung', id: 'warranties', icon: 'fa-screwdriver-wrench', label: 'Bảo hành', badgeKey: 'warranties' },
        { group: 'Hậu mãi & Nội dung', id: 'contacts', icon: 'fa-headset', label: 'Liên hệ khách hàng' },
        { group: 'Hậu mãi & Nội dung', id: 'cms', icon: 'fa-newspaper', label: 'Banner & Tin tức' },
        { group: 'Hệ thống', id: 'staff', icon: 'fa-users-gear', label: 'Nhân viên & Phân quyền' },
        { group: 'Hệ thống', id: 'reports', icon: 'fa-chart-line', label: 'Báo cáo thống kê' },
        { group: 'Hệ thống', id: 'settings', icon: 'fa-gear', label: 'Cài đặt & Audit Log' }
      ],

      canAccess(moduleId) {
        if (!this.currentUser) return false;
        const allowed = this.ROLE_PERMISSIONS[this.currentUser.role] || [];
        return allowed.includes(moduleId);
      },

      fillDemoRole(email) {
        document.getElementById('admin-login-user').value = email;
        document.getElementById('admin-login-pass').value = 'Demo@123';
      },

      handleLogin(e) {
        e.preventDefault();
        const email = document.getElementById('admin-login-user').value.trim().toLowerCase();
        const pass = document.getElementById('admin-login-pass').value;
        const errBox = document.getElementById('admin-login-error');

        const staffMember = DB.staff.find(s => s.email.toLowerCase() === email && s.status === 'Hoạt động');
        if (staffMember && pass === 'Demo@123') {
          this.loggedIn = true;
          this.currentUser = staffMember;
          sessionStorage.setItem('TT_ADMIN_LOGGED_V2', '1');
          sessionStorage.setItem('TT_ADMIN_USER_V2', JSON.stringify(staffMember));
          errBox.classList.add('hidden');
          AuditLogger.log(`${staffMember.name} (${staffMember.role})`, 'Đăng nhập', 'Đăng nhập vào hệ thống quản trị');
          StorageEngine.save();
          this.renderShell();
          UIHelper.toast(`Đăng nhập thành công với vai trò ${staffMember.role}!`, 'success');
        } else {
          errBox.textContent = 'Tài khoản không tồn tại, đã bị khóa hoặc sai mã xác thực Demo (Demo@123)!';
          errBox.classList.remove('hidden');
        }
      },

      handleLogout() {
        if (this.currentUser) {
          AuditLogger.log(this.currentUser.name, 'Đăng xuất', 'Đăng xuất khỏi hệ thống quản trị');
          StorageEngine.save();
        }
        this.loggedIn = false;
        this.currentUser = null;
        sessionStorage.removeItem('TT_ADMIN_LOGGED_V2');
        sessionStorage.removeItem('TT_ADMIN_USER_V2');
        this.renderShell();
        UIHelper.toast('Đã đăng xuất khỏi khu vực quản trị.', 'info');
      },

      updateBadges() {
        const counts = {
          orders: DB.orders.filter(o => o.status === 'Chờ xác nhận').length,
          quotes: DB.quotes.filter(q => q.status === 'Mới tiếp nhận').length,
          warranties: DB.warranties.filter(w => w.status === 'Mới tiếp nhận').length
        };
        Object.keys(counts).forEach(k => {
          const el = document.getElementById(`admin-badge-${k}`);
          if (el) el.textContent = counts[k];
        });
      },

      renderSidebarMenu() {
        const sidebarEl = document.getElementById('admin-sidebar-menu');
        const mobileEl = document.getElementById('admin-mobile-drawer');
        let lastGroup = '';
        let desktopHTML = '';
        let mobileHTML = '<div class="grid grid-cols-2 sm:grid-cols-3 gap-1.5 text-xs">';

        this.MENU_ITEMS.forEach(item => {
          const permitted = this.canAccess(item.id);
          if (item.group !== lastGroup) {
            lastGroup = item.group;
            desktopHTML += `<div class="pt-2.5 pb-1 px-3 text-[10px] font-bold uppercase tracking-wider text-gray-500">${item.group}</div>`;
          }

          if (permitted) {
            const isActive = this.currentView === item.id;
            const badgeHTML = item.badgeKey
              ? `<span id="admin-badge-${item.badgeKey}" class="bg-[#D32F2F] text-white text-[10px] font-bold px-1.5 py-0.5 rounded-full">0</span>`
              : '';
            desktopHTML += `
              <button onclick="AdminService.navigate('${item.id}')"
                class="w-full flex items-center justify-between px-3 py-2 rounded-lg transition ${isActive ? 'bg-[#D32F2F] text-white font-bold shadow-xs' : 'hover:bg-gray-800 text-gray-300'}">
                <span class="truncate"><i class="fa-solid ${item.icon} w-4 mr-1.5"></i>${item.label}</span>
                ${badgeHTML}
              </button>
            `;
            mobileHTML += `<button onclick="AdminService.navigate('${item.id}'); document.getElementById('admin-mobile-drawer').classList.add('hidden')" class="p-2 rounded bg-gray-800 text-left truncate">${item.label}</button>`;
          } else {
            desktopHTML += `
              <div title="Vai trò ${this.currentUser.role} không có quyền truy cập mục này"
                class="w-full flex items-center justify-between px-3 py-2 rounded-lg text-gray-600 cursor-not-allowed opacity-50">
                <span class="truncate"><i class="fa-solid ${item.icon} w-4 mr-1.5"></i>${item.label}</span>
                <i class="fa-solid fa-lock text-[10px]"></i>
              </div>
            `;
          }
        });

        mobileHTML += '</div>';
        if (sidebarEl) sidebarEl.innerHTML = desktopHTML;
        if (mobileEl) mobileEl.innerHTML = mobileHTML;
        this.updateBadges();
      },

      renderShell() {
        const loginScreen = document.getElementById('admin-login-screen');
        const workspace = document.getElementById('admin-workspace');

        if (!this.loggedIn || !this.currentUser) {
          loginScreen.classList.remove('hidden');
          workspace.classList.add('hidden');
          return;
        }

        loginScreen.classList.add('hidden');
        workspace.classList.remove('hidden');
        document.getElementById('admin-current-user').textContent = `${this.currentUser.name} • ${this.currentUser.role}`;
        if (!this.canAccess(this.currentView)) this.currentView = 'dashboard';
        this.navigate(this.currentView);
      },

      navigate(view) {
        if (!this.canAccess(view)) {
          UIHelper.toast(`Vai trò "${this.currentUser.role}" không được cấp quyền truy cập phân hệ này!`, 'error');
          return;
        }
        this.currentView = view;
        this.renderSidebarMenu();

        const meta = {
          dashboard: ['Dashboard Tổng quan', 'Số liệu kinh doanh, đơn hàng và cảnh báo tồn kho thời gian thực'],
          products: ['Quản lý Sản phẩm', 'Quản lý danh mục hàng hóa, giá nhập nội bộ, giá bán lẻ, giá đại lý & SEO'],
          categories: ['Quản lý Danh mục', 'Cấu trúc 7 ngành hàng phân phối điện gia dụng'],
          brands: ['Quản lý Thương hiệu', 'Danh sách các hãng điện tử, điện lạnh đối tác chính hãng'],
          inventory: ['Kho hàng & Kiểm kê', 'Giám sát tồn kho thực tế, cảnh báo sắp hết hàng và điều chỉnh kiểm kê'],
          stock_in: ['Phiếu Nhập Kho', 'Lập phiếu nhập hàng từ nhà cung cấp và tự động tăng tồn kho'],
          stock_out: ['Phiếu Xuất Kho', 'Quản lý phiếu xuất bán lẻ, xuất đại lý, xuất bảo hành và nội bộ'],
          suppliers: ['Quản lý Nhà cung cấp', 'Thông tin đối tác cung ứng, điều khoản thanh toán và công nợ'],
          orders: ['Quản lý Đơn hàng', 'Tiếp nhận, xử lý quy trình giao vận, trừ/hoàn kho và in phiếu giao hàng'],
          quotes: ['Quản lý Yêu cầu Báo giá Sỉ', 'Lập bảng báo giá chi tiết nhiều dòng sản phẩm cho đại lý & nhà thầu'],
          dealers: ['Quản lý Đại lý Phân phối', 'Thẩm định hồ sơ mở đại lý và gán nhóm chiết khấu'],
          customers: ['Quản lý Khách hàng', 'Danh bạ khách mua lẻ, đại lý, doanh nghiệp và lịch sử giao dịch'],
          promos: ['Quản lý Khuyến mãi & Voucher', 'Thiết lập mã giảm giá theo phần trăm hoặc tiền mặt'],
          warranties: ['Quản lý Bảo hành Điện tử', 'Tiếp nhận, phân công kỹ thuật và cập nhật kết quả bảo hành'],
          contacts: ['Liên hệ & Chăm sóc Khách hàng', 'Xử lý các yêu cầu tư vấn từ trang liên hệ'],
          cms: ['Banner & Tin tức', 'Quản lý nội dung banner trang chủ và bài viết tư vấn'],
          staff: ['Nhân viên & Phân quyền', 'Quản lý nhân sự nội bộ và kiểm soát 5 vai trò phân quyền'],
          reports: ['Báo cáo Thống kê', 'Phân tích doanh thu, tồn kho và xuất báo cáo định dạng CSV'],
          settings: ['Cài đặt Website & Audit Log', 'Cấu hình thông tin cửa hàng và xem nhật ký thao tác hệ thống']
        };

        const [title, desc] = meta[view] || ['Quản trị', ''];
        document.getElementById('admin-page-title').textContent = title;
        document.getElementById('admin-page-desc').textContent = desc;

        const main = document.getElementById('admin-main-content');
        this.renderViewContent(view, main);
      },

      renderViewContent(view, main) {
        if (view === 'dashboard') this.renderDashboard(main);
        else if (view === 'products') this.renderProducts(main);
        else if (view === 'categories') this.renderCategories(main);
        else if (view === 'brands') this.renderBrandsAdmin(main);
        else if (view === 'inventory') this.renderInventory(main);
        else if (view === 'stock_in') this.renderStockTickets(main, 'Nhập kho');
        else if (view === 'stock_out') this.renderStockTickets(main, 'Xuất kho');
        else if (view === 'suppliers') this.renderSuppliers(main);
        else if (view === 'orders') this.renderOrders(main);
        else if (view === 'quotes') this.renderQuotes(main);
        else if (view === 'dealers') this.renderDealers(main);
        else if (view === 'customers') this.renderCustomers(main);
        else if (view === 'promos') this.renderPromos(main);
        else if (view === 'warranties') this.renderWarranties(main);
        else if (view === 'contacts') this.renderContacts(main);
        else if (view === 'cms') this.renderCMS(main);
        else if (view === 'staff') this.renderStaff(main);
        else if (view === 'reports') ReportService.renderReports(main);
        else if (view === 'settings') this.renderSettings(main);
      },

      renderDashboard(main) {
        const validOrders = DB.orders.filter(o => o.status !== 'Đã hủy');
        const totalRevenue = validOrders.reduce((s, o) => s + o.total, 0);
        const pendingOrders = DB.orders.filter(o => o.status === 'Chờ xác nhận').length;
        const shippingOrders = DB.orders.filter(o => o.status === 'Đang giao').length;
        const doneOrders = DB.orders.filter(o => o.status === 'Hoàn thành').length;
        const lowStock = DB.products.filter(p => p.stock <= p.lowStockAlert);

        main.innerHTML = `
          <div class="bg-amber-50 border border-amber-200 rounded-xl p-3 mb-5 text-xs text-amber-900 flex flex-wrap items-center justify-between gap-2">
            <span><i class="fa-solid fa-circle-info mr-1.5 text-amber-600"></i><strong>Dữ liệu Demo LocalStorage:</strong> Số liệu KPI tự động cập nhật khi có đơn hàng, báo giá hoặc phiếu bảo hành mới từ trang khách hàng.</span>
            <span class="font-bold">Vai trò hiện tại: <span class="text-[#D32F2F]">${this.currentUser.role}</span></span>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 mb-6">
            <div class="bg-white p-5 rounded-2xl border border-gray-200 shadow-2xs">
              <div class="flex items-center justify-between text-xs text-gray-500 font-semibold">
                <span>Doanh thu ghi nhận</span><i class="fa-solid fa-sack-dollar text-[#D32F2F] text-base"></i>
              </div>
              <div class="text-2xl font-black text-[#D32F2F] mt-1.5">${UIHelper.formatVND(totalRevenue)}</div>
              <div class="text-[11px] text-gray-500 mt-1">Từ ${validOrders.length} đơn hàng hợp lệ</div>
            </div>

            <div class="bg-white p-5 rounded-2xl border border-gray-200 shadow-2xs">
              <div class="flex items-center justify-between text-xs text-gray-500 font-semibold">
                <span>Tiến độ đơn hàng</span><i class="fa-solid fa-truck-ramp-box text-amber-500 text-base"></i>
              </div>
              <div class="text-2xl font-black text-gray-900 mt-1.5">${DB.orders.length} đơn</div>
              <div class="text-[11px] text-gray-600 mt-1">Chờ XN: <strong>${pendingOrders}</strong> • Giao: <strong>${shippingOrders}</strong> • Xong: <strong>${doneOrders}</strong></div>
            </div>

            <div class="bg-white p-5 rounded-2xl border border-gray-200 shadow-2xs">
              <div class="flex items-center justify-between text-xs text-gray-500 font-semibold">
                <span>Cảnh báo tồn kho thấp</span><i class="fa-solid fa-triangle-exclamation text-rose-600 text-base"></i>
              </div>
              <div class="text-2xl font-black text-rose-600 mt-1.5">${lowStock.length} mã SP</div>
              <div class="text-[11px] text-gray-500 mt-1">Trên tổng ${DB.products.length} sản phẩm hệ thống</div>
            </div>

            <div class="bg-white p-5 rounded-2xl border border-gray-200 shadow-2xs">
              <div class="flex items-center justify-between text-xs text-gray-500 font-semibold">
                <span>Hồ sơ B2B & Bảo hành</span><i class="fa-solid fa-clipboard-list text-blue-600 text-base"></i>
              </div>
              <div class="text-2xl font-black text-blue-700 mt-1.5">${DB.quotes.length + DB.warranties.length} phiếu</div>
              <div class="text-[11px] text-gray-500 mt-1">Báo giá: ${DB.quotes.length} • Bảo hành: ${DB.warranties.length}</div>
            </div>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
            <div class="lg:col-span-2 bg-white p-5 rounded-2xl border border-gray-200">
              <h3 class="font-extrabold text-sm text-gray-800 mb-4">Cơ Cấu Tồn Kho & Giá Trị Theo Ngành Hàng</h3>
              <div class="space-y-3.5 text-xs">
                ${DB.categories.map(cat => {
                  const catProds = DB.products.filter(p => p.catId === cat.id);
                  const stockSum = catProds.reduce((s, p) => s + p.stock, 0);
                  const pct = Math.min(100, Math.round((stockSum / 60) * 100));
                  return `
                    <div>
                      <div class="flex justify-between mb-1">
                        <span class="font-bold text-gray-700">${UIHelper.escapeHTML(cat.name)} (${catProds.length} mã)</span>
                        <span class="font-extrabold text-gray-900">Tồn: ${stockSum} sản phẩm</span>
                      </div>
                      <div class="w-full h-2.5 bg-gray-100 rounded-full overflow-hidden">
                        <div class="h-full bg-gradient-to-r from-[#D32F2F] to-[#B71C1C] rounded-full" style="width: ${pct}%"></div>
                      </div>
                    </div>
                  `;
                }).join('')}
              </div>
            </div>

            <div class="bg-white p-5 rounded-2xl border border-gray-200">
              <div class="flex items-center justify-between mb-3">
                <h3 class="font-extrabold text-sm text-gray-800">Sản Phẩm Sắp Hết Hàng</h3>
                ${this.canAccess('stock_in') ? `<button onclick="AdminService.navigate('stock_in')" class="text-xs text-[#D32F2F] font-bold hover:underline">+ Nhập kho</button>` : ''}
              </div>
              <div class="space-y-2.5 text-xs">
                ${lowStock.length > 0 ? lowStock.map(p => `
                  <div class="p-3 rounded-xl bg-red-50 border border-red-100 flex justify-between items-center gap-2">
                    <div class="min-w-0">
                      <div class="font-bold text-gray-800 truncate">${UIHelper.escapeHTML(p.name)}</div>
                      <div class="text-[11px] text-gray-500">Mã: ${p.code} • Ngưỡng cảnh báo: ${p.lowStockAlert}</div>
                    </div>
                    <span class="px-2.5 py-1 rounded-lg bg-[#D32F2F] text-white font-black whitespace-nowrap">Còn ${p.stock}</span>
                  </div>
                `).join('') : '<p class="text-gray-500">Tất cả mặt hàng đều vượt ngưỡng an toàn.</p>'}
              </div>
            </div>
          </div>
        `;
      },

      renderProducts(main) {
        const f = this.productFilter;
        let list = [...DB.products];
        if (f.search) {
          const q = f.search.toLowerCase();
          list = list.filter(p => p.name.toLowerCase().includes(q) || p.code.toLowerCase().includes(q) || p.model.toLowerCase().includes(q));
        }
        if (f.status !== 'ALL') list = list.filter(p => p.status === f.status);

        const totalPages = Math.max(1, Math.ceil(list.length / f.perPage));
        const page = Math.min(Math.max(1, f.page), totalPages);
        const sliced = list.slice((page - 1) * f.perPage, page * f.perPage);

        main.innerHTML = `
          <div class="bg-white rounded-2xl border border-gray-200 p-5">
            <div class="flex flex-wrap items-center justify-between gap-3 mb-4">
              <div class="flex flex-wrap gap-2">
                <input type="text" value="${UIHelper.escapeHTML(f.search)}" oninput="AdminService.productFilter.search=this.value; AdminService.productFilter.page=1; AdminService.navigate('products')"
                  placeholder="Tìm mã SP, tên, model..." class="px-3.5 py-2 text-xs border border-gray-300 rounded-xl w-64" />
                <select onchange="AdminService.productFilter.status=this.value; AdminService.productFilter.page=1; AdminService.navigate('products')"
                  class="px-3 py-2 text-xs border border-gray-300 rounded-xl bg-white">
                  <option value="ALL" ${f.status === 'ALL' ? 'selected' : ''}>Tất cả trạng thái</option>
                  <option value="active" ${f.status === 'active' ? 'selected' : ''}>Đang bán</option>
                  <option value="inactive" ${f.status === 'inactive' ? 'selected' : ''}>Ngừng bán / Ẩn</option>
                </select>
              </div>
              <button onclick="AdminService.openProductFormModal()" class="px-4 py-2.5 bg-[#D32F2F] hover:bg-[#B71C1C] text-white text-xs font-extrabold rounded-xl shadow">
                <i class="fa-solid fa-plus mr-1"></i> Thêm Sản Phẩm Mới
              </button>
            </div>

            <div class="overflow-x-auto">
              <table class="w-full text-left border-collapse text-xs">
                <thead>
                  <tr class="bg-gray-50 border-b border-gray-200 text-gray-600 uppercase text-[11px]">
                    <th class="py-3 px-3">Mã / Model</th>
                    <th class="py-3 px-3">Tên sản phẩm</th>
                    <th class="py-3 px-3">Hãng / Ngành</th>
                    <th class="py-3 px-3">Giá nhập (Nội bộ)</th>
                    <th class="py-3 px-3">Giá đại lý</th>
                    <th class="py-3 px-3">Giá bán lẻ / KM</th>
                    <th class="py-3 px-3">Tồn</th>
                    <th class="py-3 px-3">Trạng thái</th>
                    <th class="py-3 px-3 text-right">Thao tác</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-gray-100">
                  ${sliced.map(p => `
                    <tr class="hover:bg-gray-50">
                      <td class="py-3 px-3 font-mono font-bold">${UIHelper.escapeHTML(p.code)}<div class="text-[11px] font-normal text-gray-400">${UIHelper.escapeHTML(p.model)}</div></td>
                      <td class="py-3 px-3 font-bold text-gray-800 max-w-xs">${UIHelper.escapeHTML(p.name)}</td>
                      <td class="py-3 px-3">${UIHelper.escapeHTML(ProductService.getBrandName(p.brandId))}<div class="text-[11px] text-gray-400">${UIHelper.escapeHTML(ProductService.getCategoryName(p.catId))}</div></td>
                      <td class="py-3 px-3 font-semibold text-gray-600">${UIHelper.formatVND(p.costPrice)}</td>
                      <td class="py-3 px-3 font-semibold text-blue-700">${UIHelper.formatVND(p.dealerPrice)}</td>
                      <td class="py-3 px-3">
                        <div class="font-extrabold text-[#D32F2F]">${UIHelper.formatVND(p.promoPrice || p.retailPrice)}</div>
                        ${p.promoPrice ? `<div class="text-[11px] text-gray-400 line-through">${UIHelper.formatVND(p.retailPrice)}</div>` : ''}
                      </td>
                      <td class="py-3 px-3 font-black ${p.stock <= p.lowStockAlert ? 'text-red-600' : 'text-gray-800'}">${p.stock}</td>
                      <td class="py-3 px-3">
                        <span class="px-2 py-0.5 rounded-full font-bold text-[11px] ${p.status === 'active' ? 'bg-emerald-100 text-emerald-700' : 'bg-gray-200 text-gray-600'}">
                          ${p.status === 'active' ? 'Đang bán' : 'Ngừng bán'}
                        </span>
                      </td>
                      <td class="py-3 px-3 text-right space-x-1 whitespace-nowrap">
                        <button onclick="AdminService.openProductFormModal('${p.id}')" class="px-2.5 py-1 bg-blue-50 text-blue-700 rounded-lg font-bold">Sửa</button>
                        <button onclick="AdminService.toggleProductStatus('${p.id}')" class="px-2.5 py-1 bg-amber-50 text-amber-700 rounded-lg font-bold">${p.status === 'active' ? 'Ẩn' : 'Bán'}</button>
                        <button onclick="AdminService.confirmDeleteProduct('${p.id}')" class="px-2.5 py-1 bg-red-50 text-red-600 rounded-lg font-bold">Xóa</button>
                      </td>
                    </tr>
                  `).join('')}
                </tbody>
              </table>
            </div>

            ${totalPages > 1 ? `
              <div class="mt-4 flex items-center justify-between text-xs">
                <span class="text-gray-500">Trang ${page} / ${totalPages} (Tổng ${list.length} sản phẩm)</span>
                <div class="flex gap-1.5">
                  <button onclick="AdminService.productFilter.page=${page - 1}; AdminService.navigate('products')" ${page <= 1 ? 'disabled' : ''} class="px-3 py-1.5 border rounded-lg disabled:opacity-40">←</button>
                  <button onclick="AdminService.productFilter.page=${page + 1}; AdminService.navigate('products')" ${page >= totalPages ? 'disabled' : ''} class="px-3 py-1.5 border rounded-lg disabled:opacity-40">→</button>
                </div>
              </div>
            ` : ''}
          </div>
        `;
      },

      openProductFormModal(productId = null) {
        const p = productId ? DB.products.find(x => x.id === productId) : null;
        UIHelper.openModal(p ? `Cập Nhật Sản Phẩm: ${p.code}` : 'Thêm Sản Phẩm Phân Phối Mới', `
          <form onsubmit="AdminService.saveProduct(event, '${productId || ''}')" class="space-y-3 text-xs">
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
              <div>
                <label class="block font-bold mb-1">Mã sản phẩm <span class="text-red-600">*</span></label>
                <input id="pf-code" type="text" required value="${p ? UIHelper.escapeHTML(p.code) : 'TT-NEW-' + String(DB.products.length + 1).padStart(3, '0')}" class="w-full px-3 py-2 border rounded-xl font-mono" />
              </div>
              <div>
                <label class="block font-bold mb-1">Model hãng <span class="text-red-600">*</span></label>
                <input id="pf-model" type="text" required value="${p ? UIHelper.escapeHTML(p.model) : ''}" class="w-full px-3 py-2 border rounded-xl" />
              </div>
              <div>
                <label class="block font-bold mb-1">Bảo hành (tháng) <span class="text-red-600">*</span></label>
                <input id="pf-warranty" type="number" min="1" required value="${p ? p.warrantyMonths : 24}" class="w-full px-3 py-2 border rounded-xl" />
              </div>
            </div>

            <div>
              <label class="block font-bold mb-1">Tên sản phẩm đầy đủ <span class="text-red-600">*</span></label>
              <input id="pf-name" type="text" required value="${p ? UIHelper.escapeHTML(p.name) : ''}" class="w-full px-3 py-2 border rounded-xl" />
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
              <div>
                <label class="block font-bold mb-1">Danh mục <span class="text-red-600">*</span></label>
                <select id="pf-cat" class="w-full px-3 py-2 border rounded-xl bg-white">
                  ${DB.categories.map(c => `<option value="${c.id}" ${p && p.catId === c.id ? 'selected' : ''}>${UIHelper.escapeHTML(c.name)}</option>`).join('')}
                </select>
              </div>
              <div>
                <label class="block font-bold mb-1">Thương hiệu <span class="text-red-600">*</span></label>
                <select id="pf-brand" class="w-full px-3 py-2 border rounded-xl bg-white">
                  ${DB.brands.map(b => `<option value="${b.id}" ${p && p.brandId === b.id ? 'selected' : ''}>${UIHelper.escapeHTML(b.name)}</option>`).join('')}
                </select>
              </div>
              <div>
                <label class="block font-bold mb-1">Xuất xứ</label>
                <input id="pf-origin" type="text" value="${p ? UIHelper.escapeHTML(p.origin || 'Việt Nam') : 'Việt Nam'}" class="w-full px-3 py-2 border rounded-xl" />
              </div>
            </div>

            <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 bg-gray-50 p-3 rounded-xl border border-gray-200">
              <div>
                <label class="block font-bold mb-1 text-gray-600">Giá nhập (Nội bộ) <span class="text-red-600">*</span></label>
                <input id="pf-cost" type="number" min="0" required value="${p ? p.costPrice : 5000000}" class="w-full px-3 py-2 border rounded-xl bg-white" />
              </div>
              <div>
                <label class="block font-bold mb-1 text-blue-700">Giá đại lý <span class="text-red-600">*</span></label>
                <input id="pf-dealer" type="number" min="0" required value="${p ? p.dealerPrice : 5800000}" class="w-full px-3 py-2 border rounded-xl bg-white" />
              </div>
              <div>
                <label class="block font-bold mb-1 text-gray-800">Giá bán lẻ <span class="text-red-600">*</span></label>
                <input id="pf-retail" type="number" min="0" required value="${p ? p.retailPrice : 6900000}" class="w-full px-3 py-2 border rounded-xl bg-white" />
              </div>
              <div>
                <label class="block font-bold mb-1 text-[#D32F2F]">Giá khuyến mãi</label>
                <input id="pf-promo" type="number" min="0" value="${p && p.promoPrice ? p.promoPrice : ''}" placeholder="Bỏ trống nếu không KM" class="w-full px-3 py-2 border rounded-xl bg-white" />
              </div>
            </div>

            <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
              <div>
                <label class="block font-bold mb-1">Tồn kho hiện tại <span class="text-red-600">*</span></label>
                <input id="pf-stock" type="number" min="0" required value="${p ? p.stock : 15}" class="w-full px-3 py-2 border rounded-xl" />
              </div>
              <div>
                <label class="block font-bold mb-1">Ngưỡng cảnh báo hết</label>
                <input id="pf-alert" type="number" min="1" value="${p ? p.lowStockAlert : 5}" class="w-full px-3 py-2 border rounded-xl" />
              </div>
              <div>
                <label class="block font-bold mb-1">Công suất / Dung tích</label>
                <input id="pf-power" type="text" value="${p ? UIHelper.escapeHTML(p.power || '') : ''}" class="w-full px-3 py-2 border rounded-xl" />
              </div>
              <div>
                <label class="block font-bold mb-1">Trạng thái kinh doanh</label>
                <select id="pf-status" class="w-full px-3 py-2 border rounded-xl bg-white">
                  <option value="active" ${!p || p.status === 'active' ? 'selected' : ''}>Đang bán</option>
                  <option value="inactive" ${p && p.status === 'inactive' ? 'selected' : ''}>Ngừng bán / Ẩn</option>
                </select>
              </div>
            </div>

            <div>
              <label class="block font-bold mb-1">Thông số kỹ thuật nổi bật</label>
              <input id="pf-specs" type="text" value="${p ? UIHelper.escapeHTML(p.specs) : ''}" class="w-full px-3 py-2 border rounded-xl" />
            </div>
            <div>
              <label class="block font-bold mb-1">Mô tả sản phẩm</label>
              <textarea id="pf-desc" rows="2" class="w-full px-3 py-2 border rounded-xl">${p ? UIHelper.escapeHTML(p.desc) : ''}</textarea>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block font-bold mb-1">SEO Title</label>
                <input id="pf-seotitle" type="text" value="${p ? UIHelper.escapeHTML(p.seoTitle || '') : ''}" class="w-full px-3 py-2 border rounded-xl" />
              </div>
              <div>
                <label class="block font-bold mb-1">SEO Slug URL</label>
                <input id="pf-seoslug" type="text" value="${p ? UIHelper.escapeHTML(p.seoSlug || '') : ''}" class="w-full px-3 py-2 border rounded-xl" />
              </div>
            </div>

            <div class="flex justify-end gap-2 pt-2">
              <button type="button" onclick="UIHelper.closeModal()" class="px-4 py-2 border rounded-xl font-bold">Hủy</button>
              <button type="submit" class="px-5 py-2 bg-[#D32F2F] text-white rounded-xl font-extrabold">Lưu Sản Phẩm</button>
            </div>
          </form>
        `, 'max-w-3xl');
      },

      saveProduct(e, existingId) {
        e.preventDefault();
        const promoVal = document.getElementById('pf-promo').value;
        const payload = {
          code: document.getElementById('pf-code').value.trim(),
          model: document.getElementById('pf-model').value.trim(),
          name: document.getElementById('pf-name').value.trim(),
          catId: document.getElementById('pf-cat').value,
          brandId: document.getElementById('pf-brand').value,
          origin: document.getElementById('pf-origin').value.trim(),
          costPrice: Number(document.getElementById('pf-cost').value) || 0,
          dealerPrice: Number(document.getElementById('pf-dealer').value) || 0,
          retailPrice: Number(document.getElementById('pf-retail').value) || 0,
          promoPrice: promoVal ? Number(promoVal) : null,
          stock: Number(document.getElementById('pf-stock').value) || 0,
          lowStockAlert: Number(document.getElementById('pf-alert').value) || 5,
          warrantyMonths: Number(document.getElementById('pf-warranty').value) || 24,
          power: document.getElementById('pf-power').value.trim(),
          status: document.getElementById('pf-status').value,
          specs: document.getElementById('pf-specs').value.trim(),
          desc: document.getElementById('pf-desc').value.trim(),
          seoTitle: document.getElementById('pf-seotitle').value.trim(),
          seoSlug: document.getElementById('pf-seoslug').value.trim()
        };

        if (existingId) {
          const idx = DB.products.findIndex(x => x.id === existingId);
          if (idx !== -1) DB.products[idx] = { ...DB.products[idx], ...payload };
          AuditLogger.log(this.currentUser.name, 'Sản phẩm', `Cập nhật sản phẩm ${payload.code}`);
          UIHelper.toast('Đã cập nhật thông tin sản phẩm!', 'success');
        } else {
          DB.products.unshift({
            id: 'SP' + String(DB.products.length + 1).padStart(3, '0'),
            featured: true,
            dimensions: 'Tiêu chuẩn hãng',
            weight: 'Tiêu chuẩn hãng',
            imgColor: '#B91C1C',
            icon: 'fa-plug',
            ...payload
          });
          AuditLogger.log(this.currentUser.name, 'Sản phẩm', `Thêm mới sản phẩm ${payload.code}`);
          UIHelper.toast('Đã thêm sản phẩm mới vào danh mục!', 'success');
        }
        StorageEngine.save();
        UIHelper.closeModal();
        this.navigate('products');
      },

      toggleProductStatus(productId) {
        const p = DB.products.find(x => x.id === productId);
        if (!p) return;
        p.status = p.status === 'active' ? 'inactive' : 'active';
        AuditLogger.log(this.currentUser.name, 'Sản phẩm', `Đổi trạng thái ${p.code} sang ${p.status}`);
        StorageEngine.save();
        this.navigate('products');
        UIHelper.toast(`Đã chuyển trạng thái "${p.code}" thành ${p.status === 'active' ? 'Đang bán' : 'Ngừng bán'}.`, 'info');
      },

      confirmDeleteProduct(productId) {
        const p = DB.products.find(x => x.id === productId);
        if (!p) return;
        UIHelper.openModal('Xác Nhận Xóa Sản Phẩm', `
          <div class="text-xs space-y-4">
            <p>Bạn có chắc chắn muốn xóa sản phẩm <strong>${UIHelper.escapeHTML(p.name)} (${p.code})</strong> khỏi hệ thống không?</p>
            <div class="flex justify-end gap-2">
              <button onclick="UIHelper.closeModal()" class="px-4 py-2 border rounded-xl font-bold">Hủy</button>
              <button onclick="AdminService.deleteProduct('${p.id}')" class="px-4 py-2 bg-[#D32F2F] text-white rounded-xl font-bold">Xác nhận xóa</button>
            </div>
          </div>
        `, 'max-w-sm');
      },

      deleteProduct(productId) {
        const p = DB.products.find(x => x.id === productId);
        DB.products = DB.products.filter(x => x.id !== productId);
        AuditLogger.log(this.currentUser.name, 'Sản phẩm', `Xóa sản phẩm ${p ? p.code : productId}`);
        StorageEngine.save();
        UIHelper.closeModal();
        this.navigate('products');
        UIHelper.toast('Đã xóa sản phẩm khỏi hệ thống.', 'info');
      },

      renderCategories(main) {
        main.innerHTML = `
          <div class="bg-white rounded-2xl border border-gray-200 p-5">
            <div class="flex justify-between items-center mb-4">
              <h3 class="font-extrabold text-sm">Danh Mục Ngành Hàng (${DB.categories.length})</h3>
              <button onclick="AdminService.openCategoryModal()" class="px-4 py-2 bg-[#D32F2F] text-white rounded-xl text-xs font-bold">+ Thêm danh mục</button>
            </div>
            <table class="w-full text-left border-collapse text-xs">
              <thead><tr class="bg-gray-50 border-b text-gray-600"><th class="p-3">Mã</th><th class="p-3">Tên danh mục</th><th class="p-3">Mô tả</th><th class="p-3">Số SP</th><th class="p-3">Trạng thái</th><th class="p-3 text-right">Thao tác</th></tr></thead>
              <tbody class="divide-y">
                ${DB.categories.map(c => `
                  <tr>
                    <td class="p-3 font-mono font-bold">${c.id}</td>
                    <td class="p-3 font-bold"><i class="fa-solid ${c.icon} text-[#D32F2F] mr-1.5"></i>${UIHelper.escapeHTML(c.name)}</td>
                    <td class="p-3 text-gray-600">${UIHelper.escapeHTML(c.desc)}</td>
                    <td class="p-3 font-bold">${DB.products.filter(p => p.catId === c.id).length}</td>
                    <td class="p-3"><span class="px-2 py-0.5 rounded-full text-[11px] font-bold ${c.active ? 'bg-emerald-100 text-emerald-700' : 'bg-gray-200 text-gray-600'}">${c.active ? 'Hiển thị' : 'Tạm ẩn'}</span></td>
                    <td class="p-3 text-right"><button onclick="AdminService.toggleCategory('${c.id}')" class="px-2.5 py-1 bg-amber-50 text-amber-700 rounded-lg font-bold">${c.active ? 'Ẩn' : 'Hiện'}</button></td>
                  </tr>
                `).join('')}
              </tbody>
            </table>
          </div>
        `;
      },

      openCategoryModal() {
        UIHelper.openModal('Thêm Danh Mục Mới', `
          <form onsubmit="AdminService.saveCategory(event)" class="space-y-3 text-xs">
            <div><label class="block font-bold mb-1">Tên danh mục <span class="text-red-600">*</span></label><input id="cat-name" required class="w-full px-3 py-2 border rounded-xl" /></div>
            <div><label class="block font-bold mb-1">Mô tả ngắn</label><input id="cat-desc" class="w-full px-3 py-2 border rounded-xl" /></div>
            <button type="submit" class="px-5 py-2 bg-[#D32F2F] text-white rounded-xl font-bold">Lưu danh mục</button>
          </form>
        `, 'max-w-md');
      },

      saveCategory(e) {
        e.preventDefault();
        DB.categories.push({
          id: 'CAT0' + (DB.categories.length + 1),
          name: document.getElementById('cat-name').value.trim(),
          parentId: null,
          icon: 'fa-plug',
          desc: document.getElementById('cat-desc').value.trim(),
          order: DB.categories.length + 1,
          active: true
        });
        StorageEngine.save();
        UIHelper.closeModal();
        this.navigate('categories');
        UIHelper.toast('Đã thêm danh mục mới!', 'success');
      },

      toggleCategory(catId) {
        const c = DB.categories.find(x => x.id === catId);
        if (c) { c.active = !c.active; StorageEngine.save(); this.navigate('categories'); }
      },

      renderBrandsAdmin(main) {
        main.innerHTML = `
          <div class="bg-white rounded-2xl border border-gray-200 p-5">
            <div class="flex justify-between items-center mb-4">
              <h3 class="font-extrabold text-sm">Danh Sách Thương Hiệu Phân Phối (${DB.brands.length})</h3>
              <button onclick="AdminService.openBrandModal()" class="px-4 py-2 bg-[#D32F2F] text-white rounded-xl text-xs font-bold">+ Thêm thương hiệu</button>
            </div>
            <table class="w-full text-left border-collapse text-xs">
              <thead><tr class="bg-gray-50 border-b text-gray-600"><th class="p-3">Mã</th><th class="p-3">Thương hiệu</th><th class="p-3">Xuất xứ</th><th class="p-3">Mô tả</th><th class="p-3">Trạng thái</th><th class="p-3 text-right">Thao tác</th></tr></thead>
              <tbody class="divide-y">
                ${DB.brands.map(b => `
                  <tr>
                    <td class="p-3 font-mono font-bold">${b.id}</td>
                    <td class="p-3 font-extrabold text-gray-900">${UIHelper.escapeHTML(b.name)}</td>
                    <td class="p-3">${UIHelper.escapeHTML(b.country)}</td>
                    <td class="p-3 text-gray-600">${UIHelper.escapeHTML(b.desc)}</td>
                    <td class="p-3"><span class="px-2 py-0.5 rounded-full text-[11px] font-bold ${b.active ? 'bg-emerald-100 text-emerald-700' : 'bg-gray-200 text-gray-600'}">${b.active ? 'Hợp tác' : 'Tạm ngưng'}</span></td>
                    <td class="p-3 text-right"><button onclick="AdminService.toggleBrand('${b.id}')" class="px-2.5 py-1 bg-amber-50 text-amber-700 rounded-lg font-bold">${b.active ? 'Tạm ẩn' : 'Kích hoạt'}</button></td>
                  </tr>
                `).join('')}
              </tbody>
            </table>
          </div>
        `;
      },

      openBrandModal() {
        UIHelper.openModal('Thêm Thương Hiệu Đối Tác', `
          <form onsubmit="AdminService.saveBrand(event)" class="space-y-3 text-xs">
            <div><label class="block font-bold mb-1">Tên thương hiệu <span class="text-red-600">*</span></label><input id="br-name" required class="w-full px-3 py-2 border rounded-xl" /></div>
            <div><label class="block font-bold mb-1">Quốc gia / Xuất xứ</label><input id="br-country" value="Nhật Bản" class="w-full px-3 py-2 border rounded-xl" /></div>
            <div><label class="block font-bold mb-1">Mô tả</label><input id="br-desc" class="w-full px-3 py-2 border rounded-xl" /></div>
            <button type="submit" class="px-5 py-2 bg-[#D32F2F] text-white rounded-xl font-bold">Lưu thương hiệu</button>
          </form>
        `, 'max-w-md');
      },

      saveBrand(e) {
        e.preventDefault();
        DB.brands.push({
          id: 'BR' + String(DB.brands.length + 1).padStart(2, '0'),
          name: document.getElementById('br-name').value.trim(),
          country: document.getElementById('br-country').value.trim(),
          website: '',
          desc: document.getElementById('br-desc').value.trim(),
          active: true
        });
        StorageEngine.save();
        UIHelper.closeModal();
        this.navigate('brands');
        UIHelper.toast('Đã thêm thương hiệu mới!', 'success');
      },

      toggleBrand(brandId) {
        const b = DB.brands.find(x => x.id === brandId);
        if (b) { b.active = !b.active; StorageEngine.save(); this.navigate('brands'); }
      },

      renderInventory(main) {
        const totalUnits = DB.products.reduce((s, p) => s + p.stock, 0);
        const totalCostVal = DB.products.reduce((s, p) => s + p.stock * p.costPrice, 0);
        const lowCount = DB.products.filter(p => p.stock <= p.lowStockAlert).length;

        main.innerHTML = `
          <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-5">
            <div class="bg-white p-4 rounded-2xl border border-gray-200"><div class="text-xs text-gray-500">Tổng số lượng tồn kho</div><div class="text-2xl font-black text-gray-900 mt-1">${totalUnits} sản phẩm</div></div>
            <div class="bg-white p-4 rounded-2xl border border-gray-200"><div class="text-xs text-gray-500">Tổng giá trị tồn kho (Giá nhập)</div><div class="text-2xl font-black text-[#D32F2F] mt-1">${UIHelper.formatVND(totalCostVal)}</div></div>
            <div class="bg-white p-4 rounded-2xl border border-gray-200"><div class="text-xs text-gray-500">Mã hàng dưới ngưỡng cảnh báo</div><div class="text-2xl font-black text-amber-600 mt-1">${lowCount} mã SP</div></div>
          </div>

          <div class="bg-white rounded-2xl border border-gray-200 p-5">
            <div class="flex flex-wrap justify-between items-center gap-2 mb-4">
              <h3 class="font-extrabold text-sm">Bảng Tồn Kho Chi Tiết & Kiểm Kê</h3>
              <div class="flex gap-2">
                <button onclick="AdminService.openStockTicketModal('Nhập kho')" class="px-3.5 py-2 bg-emerald-600 text-white rounded-xl text-xs font-bold">+ Lập phiếu nhập kho</button>
                <button onclick="AdminService.openStockAdjustModal()" class="px-3.5 py-2 bg-gray-900 text-white rounded-xl text-xs font-bold"><i class="fa-solid fa-sliders mr-1"></i>Điều chỉnh kiểm kê</button>
              </div>
            </div>
            <div class="overflow-x-auto">
              <table class="w-full text-left border-collapse text-xs">
                <thead><tr class="bg-gray-50 border-b text-gray-600"><th class="p-3">Mã SP</th><th class="p-3">Sản phẩm</th><th class="p-3">Model</th><th class="p-3">Tồn thực tế</th><th class="p-3">Ngưỡng báo</th><th class="p-3">Giá trị tồn (Giá nhập)</th><th class="p-3">Cảnh báo</th></tr></thead>
                <tbody class="divide-y">
                  ${DB.products.map(p => `
                    <tr>
                      <td class="p-3 font-mono font-bold">${p.code}</td>
                      <td class="p-3 font-bold">${UIHelper.escapeHTML(p.name)}</td>
                      <td class="p-3">${UIHelper.escapeHTML(p.model)}</td>
                      <td class="p-3 font-black text-sm ${p.stock <= p.lowStockAlert ? 'text-red-600' : 'text-emerald-700'}">${p.stock}</td>
                      <td class="p-3 text-gray-500">${p.lowStockAlert}</td>
                      <td class="p-3 font-semibold">${UIHelper.formatVND(p.stock * p.costPrice)}</td>
                      <td class="p-3">${p.stock <= p.lowStockAlert ? '<span class="px-2 py-0.5 rounded-full bg-red-100 text-red-700 font-bold">Sắp hết hàng</span>' : '<span class="px-2 py-0.5 rounded-full bg-emerald-100 text-emerald-700 font-bold">An toàn</span>'}</td>
                    </tr>
                  `).join('')}
                </tbody>
              </table>
            </div>
          </div>
        `;
      },

      openStockAdjustModal() {
        UIHelper.openModal('Điều Chỉnh Tồn Kho Kiểm Kê', `
          <form onsubmit="AdminService.saveStockAdjust(event)" class="space-y-3 text-xs">
            <div>
              <label class="block font-bold mb-1">Chọn sản phẩm cần điều chỉnh <span class="text-red-600">*</span></label>
              <select id="adj-prod" class="w-full px-3 py-2 border rounded-xl bg-white">
                ${DB.products.map(p => `<option value="${p.id}">[${p.code}] ${UIHelper.escapeHTML(p.name)} (Tồn hiện tại: ${p.stock})</option>`).join('')}
              </select>
            </div>
            <div>
              <label class="block font-bold mb-1">Số lượng tồn thực tế sau kiểm kê <span class="text-red-600">*</span></label>
              <input id="adj-newstock" type="number" min="0" required class="w-full px-3 py-2 border rounded-xl" />
            </div>
            <div>
              <label class="block font-bold mb-1">Lý do điều chỉnh bắt buộc <span class="text-red-600">*</span></label>
              <input id="adj-reason" type="text" required placeholder="VD: Kiểm kê định kỳ tháng 12, phát hiện 1 máy móp vỏ chuyển hàng trưng bày..." class="w-full px-3 py-2 border rounded-xl" />
            </div>
            <button type="submit" class="px-5 py-2.5 bg-[#D32F2F] text-white rounded-xl font-bold">Xác nhận điều chỉnh kho</button>
          </form>
        `, 'max-w-md');
      },

      saveStockAdjust(e) {
        e.preventDefault();
        const pid = document.getElementById('adj-prod').value;
        const newStock = Number(document.getElementById('adj-newstock').value);
        const reason = document.getElementById('adj-reason').value.trim();
        const prod = DB.products.find(x => x.id === pid);
        if (!prod) return;
        const diff = newStock - prod.stock;
        prod.stock = newStock;
        DB.inventoryLogs.unshift({
          id: UIHelper.genId('KK'),
          type: 'Điều chỉnh kiểm kê',
          date: UIHelper.now(),
          productId: prod.id,
          productName: prod.name,
          qtyChange: diff,
          unitCost: prod.costPrice,
          afterStock: prod.stock,
          partner: 'Kiểm kê nội bộ',
          staff: this.currentUser.name,
          note: reason
        });
        AuditLogger.log(this.currentUser.name, 'Kho hàng', `Điều chỉnh tồn ${prod.code} (${diff >= 0 ? '+' : ''}${diff}): ${reason}`);
        StorageEngine.save();
        UIHelper.closeModal();
        this.navigate('inventory');
        UIHelper.toast('Đã cập nhật tồn kho và ghi nhận lịch sử kiểm kê!', 'success');
      },

      renderStockTickets(main, ticketType) {
        const logs = DB.inventoryLogs.filter(l => l.type === ticketType || (ticketType === 'Xuất kho' && l.type === 'Điều chỉnh kiểm kê'));
        main.innerHTML = `
          <div class="bg-white rounded-2xl border border-gray-200 p-5">
            <div class="flex justify-between items-center mb-4">
              <h3 class="font-extrabold text-sm">Danh Sách Phiếu ${ticketType} (${logs.length})</h3>
              <button onclick="AdminService.openStockTicketModal('${ticketType}')" class="px-4 py-2 bg-[#D32F2F] text-white rounded-xl text-xs font-extrabold">
                <i class="fa-solid fa-plus mr-1"></i> Lập Phiếu ${ticketType}
              </button>
            </div>
            <div class="overflow-x-auto">
              <table class="w-full text-left border-collapse text-xs">
                <thead><tr class="bg-gray-50 border-b text-gray-600"><th class="p-3">Mã phiếu</th><th class="p-3">Ngày lập</th><th class="p-3">Sản phẩm</th><th class="p-3">SL biến động</th><th class="p-3">Tồn sau GD</th><th class="p-3">Đối tác / Lý do</th><th class="p-3">Người lập</th></tr></thead>
                <tbody class="divide-y">
                  ${logs.map(l => `
                    <tr>
                      <td class="p-3 font-mono font-bold text-[#D32F2F]">${l.id}</td>
                      <td class="p-3">${l.date}</td>
                      <td class="p-3 font-bold">${UIHelper.escapeHTML(l.productName)}</td>
                      <td class="p-3 font-black ${l.qtyChange >= 0 ? 'text-emerald-600' : 'text-red-600'}">${l.qtyChange >= 0 ? '+' + l.qtyChange : l.qtyChange}</td>
                      <td class="p-3 font-bold">${l.afterStock}</td>
                      <td class="p-3">${UIHelper.escapeHTML(l.partner)}<div class="text-[11px] text-gray-400">${UIHelper.escapeHTML(l.note)}</div></td>
                      <td class="p-3">${UIHelper.escapeHTML(l.staff)}</td>
                    </tr>
                  `).join('')}
                </tbody>
              </table>
            </div>
          </div>
        `;
      },

      openStockTicketModal(ticketType) {
        const isIn = ticketType === 'Nhập kho';
        UIHelper.openModal(`Lập Phiếu ${ticketType} Mới`, `
          <form onsubmit="AdminService.saveStockTicket(event, '${ticketType}')" class="space-y-3 text-xs">
            <div>
              <label class="block font-bold mb-1">Chọn sản phẩm <span class="text-red-600">*</span></label>
              <select id="st-prod" class="w-full px-3 py-2 border rounded-xl bg-white">
                ${DB.products.map(p => `<option value="${p.id}">[${p.code}] ${UIHelper.escapeHTML(p.name)} (Tồn: ${p.stock})</option>`).join('')}
              </select>
            </div>
            <div class="grid grid-cols-2 gap-3">
              <div>
                <label class="block font-bold mb-1">Số lượng ${isIn ? 'nhập' : 'xuất'} <span class="text-red-600">*</span></label>
                <input id="st-qty" type="number" min="1" value="5" required class="w-full px-3 py-2 border rounded-xl" />
              </div>
              <div>
                <label class="block font-bold mb-1">${isIn ? 'Nhà cung cấp' : 'Lý do / Khách nhận'} <span class="text-red-600">*</span></label>
                ${isIn ? `
                  <select id="st-partner" class="w-full px-3 py-2 border rounded-xl bg-white">
                    ${DB.suppliers.map(s => `<option value="${UIHelper.escapeHTML(s.name)}">${UIHelper.escapeHTML(s.name)}</option>`).join('')}
                  </select>
                ` : `<input id="st-partner" type="text" required placeholder="Xuất giao đại lý / Bảo hành..." class="w-full px-3 py-2 border rounded-xl" />`}
              </div>
            </div>
            <div>
              <label class="block font-bold mb-1">Ghi chú phiếu</label>
              <input id="st-note" type="text" class="w-full px-3 py-2 border rounded-xl" />
            </div>
            <button type="submit" class="px-5 py-2.5 bg-[#D32F2F] text-white rounded-xl font-bold">Xác nhận & Cập nhật tồn kho</button>
          </form>
        `, 'max-w-md');
      },

      saveStockTicket(e, ticketType) {
        e.preventDefault();
        const isIn = ticketType === 'Nhập kho';
        const pid = document.getElementById('st-prod').value;
        const qty = Number(document.getElementById('st-qty').value);
        const partner = document.getElementById('st-partner').value.trim();
        const note = document.getElementById('st-note').value.trim();
        const prod = DB.products.find(x => x.id === pid);
        if (!prod) return;

        if (!isIn && prod.stock < qty) {
          UIHelper.toast(`Không thể xuất ${qty} sản phẩm vì tồn kho chỉ còn ${prod.stock}!`, 'error');
          return;
        }
        prod.stock += isIn ? qty : -qty;
        const codePrefix = isIn ? 'NK' : 'XK';
        DB.inventoryLogs.unshift({
          id: UIHelper.genId(codePrefix),
          type: ticketType,
          date: UIHelper.now(),
          productId: prod.id,
          productName: prod.name,
          qtyChange: isIn ? qty : -qty,
          unitCost: prod.costPrice,
          afterStock: prod.stock,
          partner,
          staff: this.currentUser.name,
          note
        });
        AuditLogger.log(this.currentUser.name, ticketType, `Lập phiếu ${ticketType} ${prod.code} SL: ${qty}`);
        StorageEngine.save();
        UIHelper.closeModal();
        this.navigate(isIn ? 'stock_in' : 'stock_out');
        UIHelper.toast(`Đã lập phiếu ${ticketType} và cập nhật tồn kho tự động!`, 'success');
      },

      renderSuppliers(main) {
        main.innerHTML = `
          <div class="bg-white rounded-2xl border border-gray-200 p-5">
            <div class="flex justify-between items-center mb-4">
              <h3 class="font-extrabold text-sm">Danh Sách Nhà Cung Cấp (${DB.suppliers.length})</h3>
              <button onclick="AdminService.openSupplierModal()" class="px-4 py-2 bg-[#D32F2F] text-white rounded-xl text-xs font-bold">+ Thêm nhà cung cấp</button>
            </div>
            <div class="overflow-x-auto">
              <table class="w-full text-left border-collapse text-xs">
                <thead><tr class="bg-gray-50 border-b text-gray-600"><th class="p-3">Mã NCC</th><th class="p-3">Tên Nhà Cung Cấp</th><th class="p-3">Liên hệ</th><th class="p-3">MST</th><th class="p-3">Điều khoản TT</th><th class="p-3">Công nợ hiện tại</th></tr></thead>
                <tbody class="divide-y">
                  ${DB.suppliers.map(s => `
                    <tr>
                      <td class="p-3 font-mono font-bold">${s.id}</td>
                      <td class="p-3 font-bold">${UIHelper.escapeHTML(s.name)}</td>
                      <td class="p-3">${UIHelper.escapeHTML(s.contact)}<div class="text-[11px] text-gray-500">${s.phone}</div></td>
                      <td class="p-3 font-mono">${s.taxCode}</td>
                      <td class="p-3">${UIHelper.escapeHTML(s.paymentTerm)}</td>
                      <td class="p-3 font-extrabold ${s.debt > 0 ? 'text-[#D32F2F]' : 'text-emerald-600'}">${UIHelper.formatVND(s.debt)}</td>
                    </tr>
                  `).join('')}
                </tbody>
              </table>
            </div>
          </div>
        `;
      },

      openSupplierModal() {
        UIHelper.openModal('Thêm Nhà Cung Cấp Mới', `
          <form onsubmit="AdminService.saveSupplier(event)" class="space-y-3 text-xs">
            <div><label class="block font-bold mb-1">Tên công ty / Nhà cung cấp <span class="text-red-600">*</span></label><input id="sup-name" required class="w-full px-3 py-2 border rounded-xl" /></div>
            <div class="grid grid-cols-2 gap-2">
              <div><label class="block font-bold mb-1">Người phụ trách</label><input id="sup-contact" class="w-full px-3 py-2 border rounded-xl" /></div>
              <div><label class="block font-bold mb-1">Số điện thoại <span class="text-red-600">*</span></label><input id="sup-phone" required class="w-full px-3 py-2 border rounded-xl" /></div>
            </div>
            <div class="grid grid-cols-2 gap-2">
              <div><label class="block font-bold mb-1">Mã số thuế</label><input id="sup-tax" class="w-full px-3 py-2 border rounded-xl" /></div>
              <div><label class="block font-bold mb-1">Điều khoản thanh toán</label><input id="sup-term" value="Công nợ 30 ngày" class="w-full px-3 py-2 border rounded-xl" /></div>
            </div>
            <button type="submit" class="px-5 py-2 bg-[#D32F2F] text-white rounded-xl font-bold">Lưu nhà cung cấp</button>
          </form>
        `, 'max-w-md');
      },

      saveSupplier(e) {
        e.preventDefault();
        DB.suppliers.push({
          id: 'NCC0' + (DB.suppliers.length + 1),
          name: document.getElementById('sup-name').value.trim(),
          contact: document.getElementById('sup-contact').value.trim(),
          phone: document.getElementById('sup-phone').value.trim(),
          email: '',
          address: '',
          taxCode: document.getElementById('sup-tax').value.trim(),
          brands: 'Đa thương hiệu',
          paymentTerm: document.getElementById('sup-term').value.trim(),
          debt: 0,
          note: ''
        });
        StorageEngine.save();
        UIHelper.closeModal();
        this.navigate('suppliers');
        UIHelper.toast('Đã thêm nhà cung cấp mới!', 'success');
      },

      renderOrders(main) {
        const statuses = ['ALL', 'Chờ xác nhận', 'Chuẩn bị hàng', 'Đang giao', 'Hoàn thành', 'Đã hủy'];
        const filtered = this.orderStatusFilter === 'ALL' ? DB.orders : DB.orders.filter(o => o.status === this.orderStatusFilter);

        main.innerHTML = `
          <div class="bg-white rounded-2xl border border-gray-200 p-5">
            <div class="flex flex-wrap gap-1.5 mb-4">
              ${statuses.map(st => `
                <button onclick="AdminService.orderStatusFilter='${st}'; AdminService.navigate('orders')"
                  class="px-3 py-1.5 rounded-xl text-xs font-bold border transition ${this.orderStatusFilter === st ? 'bg-[#D32F2F] text-white border-[#D32F2F]' : 'bg-gray-50 text-gray-700 border-gray-200 hover:border-[#D32F2F]'}">
                  ${st === 'ALL' ? 'Tất cả (' + DB.orders.length + ')' : st}
                </button>
              `).join('')}
            </div>

            <div class="overflow-x-auto">
              <table class="w-full text-left border-collapse text-xs">
                <thead><tr class="bg-gray-50 border-b text-gray-600"><th class="p-3">Mã đơn</th><th class="p-3">Ngày đặt</th><th class="p-3">Khách hàng</th><th class="p-3">Tổng tiền</th><th class="p-3">Thanh toán</th><th class="p-3">Trạng thái</th><th class="p-3 text-right">Xử lý</th></tr></thead>
                <tbody class="divide-y">
                  ${filtered.map(o => `
                    <tr class="hover:bg-gray-50">
                      <td class="p-3 font-mono font-extrabold text-[#D32F2F]">${o.id}</td>
                      <td class="p-3">${o.createdAt}</td>
                      <td class="p-3 font-bold">${UIHelper.escapeHTML(o.customerName)}<div class="text-[11px] font-normal text-gray-500">${o.phone} • ${UIHelper.escapeHTML(o.city)}</div></td>
                      <td class="p-3 font-black">${UIHelper.formatVND(o.total)}</td>
                      <td class="p-3">${o.paymentMethod}<div class="text-[11px] text-gray-500">${o.paymentStatus}</div></td>
                      <td class="p-3"><span class="px-2.5 py-0.5 rounded-full font-bold text-[11px] ${o.status === 'Hoàn thành' ? 'bg-emerald-100 text-emerald-700' : o.status === 'Đã hủy' ? 'bg-red-100 text-red-700' : 'bg-amber-100 text-amber-800'}">${o.status}</span></td>
                      <td class="p-3 text-right space-x-1 whitespace-nowrap">
                        <button onclick="AdminService.openOrderDetailModal('${o.id}')" class="px-3 py-1.5 bg-gray-900 text-white rounded-lg font-bold">Chi tiết / Xử lý</button>
                      </td>
                    </tr>
                  `).join('')}
                </tbody>
              </table>
            </div>
          </div>
        `;
      },

      openOrderDetailModal(orderId) {
        const o = DB.orders.find(x => x.id === orderId);
        if (!o) return;
        UIHelper.openModal(`Xử Lý Đơn Hàng: ${o.id}`, `
          <div class="space-y-4 text-xs">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 bg-gray-50 p-3.5 rounded-xl border border-gray-200">
              <div><strong>Người nhận:</strong> ${UIHelper.escapeHTML(o.customerName)} (${o.phone})</div>
              <div><strong>Ngày đặt:</strong> ${o.createdAt}</div>
              <div class="sm:col-span-2"><strong>Địa chỉ giao:</strong> ${UIHelper.escapeHTML(o.address)}, ${UIHelper.escapeHTML(o.ward)}, ${UIHelper.escapeHTML(o.district)}, ${UIHelper.escapeHTML(o.city)}</div>
              <div><strong>Thanh toán:</strong> ${o.paymentMethod} (${o.paymentStatus})</div>
              <div><strong>Ghi chú khách:</strong> ${UIHelper.escapeHTML(o.note || 'Không có')}</div>
            </div>

            <table class="w-full text-left border-collapse border border-gray-200">
              <thead><tr class="bg-gray-100"><th class="p-2">Mã</th><th class="p-2">Sản phẩm</th><th class="p-2">SL</th><th class="p-2">Đơn giá</th><th class="p-2">Thành tiền</th></tr></thead>
              <tbody class="divide-y">
                ${o.items.map(it => `<tr><td class="p-2 font-mono">${it.code}</td><td class="p-2 font-bold">${UIHelper.escapeHTML(it.name)}</td><td class="p-2">${it.qty}</td><td class="p-2">${UIHelper.formatVND(it.price)}</td><td class="p-2 font-bold">${UIHelper.formatVND(it.price * it.qty)}</td></tr>`).join('')}
              </tbody>
            </table>

            <div class="flex flex-wrap items-center justify-between gap-2 bg-red-50 p-3.5 rounded-xl border border-red-100">
              <div><strong>Tổng thanh toán:</strong> <span class="text-base font-black text-[#D32F2F]">${UIHelper.formatVND(o.total)}</span></div>
              <div class="flex flex-wrap gap-2 items-center">
                <select id="ord-next-status" class="px-3 py-1.5 border border-gray-300 rounded-xl bg-white font-bold">
                  ${['Chờ xác nhận', 'Chuẩn bị hàng', 'Đang giao', 'Hoàn thành', 'Đã hủy'].map(st => `<option value="${st}" ${o.status === st ? 'selected' : ''}>${st}</option>`).join('')}
                </select>
                <input id="ord-status-note" type="text" placeholder="Ghi chú / Lý do hủy..." class="px-3 py-1.5 border border-gray-300 rounded-xl bg-white" />
                <button onclick="AdminService.updateOrderStatus('${o.id}')" class="px-4 py-1.5 bg-[#D32F2F] text-white rounded-xl font-bold">Cập nhật trạng thái</button>
                <button onclick="window.print()" class="px-3 py-1.5 bg-gray-800 text-white rounded-xl font-bold"><i class="fa-solid fa-print"></i> In phiếu</button>
              </div>
            </div>

            <div>
              <strong class="block mb-1.5">Lịch sử xử lý đơn hàng:</strong>
              <ul class="space-y-1 text-[11px] text-gray-600 bg-gray-50 p-3 rounded-xl border">
                ${(o.history || []).map(h => `<li>• <strong>${h.time}</strong> — [${h.status}]: ${UIHelper.escapeHTML(h.note)}</li>`).join('')}
              </ul>
            </div>
          </div>
        `, 'max-w-3xl');
      },

      updateOrderStatus(orderId) {
        const o = DB.orders.find(x => x.id === orderId);
        if (!o) return;
        const nextStatus = document.getElementById('ord-next-status').value;
        const note = document.getElementById('ord-status-note').value.trim();

        if (nextStatus === 'Đã hủy' && !note) {
          UIHelper.toast('Bắt buộc nhập lý do khi hủy đơn hàng!', 'warning');
          return;
        }

        const prevStatus = o.status;
        // Tự động trừ kho khi chuyển sang Chuẩn bị hàng / Đang giao / Hoàn thành từ Chờ xác nhận
        const deductedStates = ['Chuẩn bị hàng', 'Đang giao', 'Hoàn thành'];
        if (prevStatus === 'Chờ xác nhận' && deductedStates.includes(nextStatus)) {
          o.items.forEach(it => {
            const p = DB.products.find(x => x.id === it.productId);
            if (p) {
              p.stock = Math.max(0, p.stock - it.qty);
              DB.inventoryLogs.unshift({
                id: UIHelper.genId('XK'),
                type: 'Xuất kho',
                date: UIHelper.now(),
                productId: p.id,
                productName: p.name,
                qtyChange: -it.qty,
                unitCost: p.costPrice,
                afterStock: p.stock,
                partner: `Đơn hàng ${o.id}`,
                staff: this.currentUser.name,
                note: `Tự động xuất kho theo đơn ${o.id}`
              });
            }
          });
        }
        // Hoàn kho nếu hủy đơn đã trừ kho trước đó
        if (deductedStates.includes(prevStatus) && nextStatus === 'Đã hủy') {
          o.items.forEach(it => {
            const p = DB.products.find(x => x.id === it.productId);
            if (p) p.stock += it.qty;
          });
        }

        if (nextStatus === 'Hoàn thành') o.paymentStatus = 'Đã thanh toán đầy đủ';
        o.status = nextStatus;
        o.staff = this.currentUser.name;
        o.history = o.history || [];
        o.history.push({ time: UIHelper.now(), status: nextStatus, note: note || `Cập nhật bởi ${this.currentUser.name}` });

        AuditLogger.log(this.currentUser.name, 'Đơn hàng', `Cập nhật đơn ${o.id} từ "${prevStatus}" sang "${nextStatus}"`);
        StorageEngine.save();
        UIHelper.closeModal();
        this.navigate('orders');
        UIHelper.toast(`Đã cập nhật đơn ${o.id} sang "${nextStatus}"!`, 'success');
      },

      renderQuotes(main) {
        main.innerHTML = `
          <div class="bg-white rounded-2xl border border-gray-200 p-5">
            <h3 class="font-extrabold text-sm mb-4">Danh Sách Yêu Cầu Báo Giá Sỉ & Dự Án (${DB.quotes.length})</h3>
            <div class="overflow-x-auto">
              <table class="w-full text-left border-collapse text-xs">
                <thead><tr class="bg-gray-50 border-b text-gray-600"><th class="p-3">Mã BG</th><th class="p-3">Khách hàng / DN</th><th class="p-3">Sản phẩm quan tâm</th><th class="p-3">Tổng báo giá</th><th class="p-3">Trạng thái</th><th class="p-3 text-right">Thao tác</th></tr></thead>
                <tbody class="divide-y">
                  ${DB.quotes.map(q => `
                    <tr>
                      <td class="p-3 font-mono font-extrabold text-[#D32F2F]">${q.id}<div class="text-[11px] font-normal text-gray-400">${q.createdAt}</div></td>
                      <td class="p-3 font-bold">${UIHelper.escapeHTML(q.companyName)}<div class="text-[11px] font-normal text-gray-500">${UIHelper.escapeHTML(q.contactName)} • ${q.phone}</div></td>
                      <td class="p-3 max-w-xs">${UIHelper.escapeHTML(q.productInterest)}</td>
                      <td class="p-3 font-black text-emerald-700">${q.quotedTotal > 0 ? UIHelper.formatVND(q.quotedTotal) : 'Chưa lập giá'}</td>
                      <td class="p-3"><span class="px-2.5 py-0.5 rounded-full font-bold text-[11px] bg-blue-100 text-blue-800">${q.status}</span></td>
                      <td class="p-3 text-right"><button onclick="AdminService.openQuoteBuilderModal('${q.id}')" class="px-3 py-1.5 bg-[#D32F2F] text-white rounded-lg font-bold">Lập / Xem báo giá</button></td>
                    </tr>
                  `).join('')}
                </tbody>
              </table>
            </div>
          </div>
        `;
      },

      openQuoteBuilderModal(quoteId) {
        const q = DB.quotes.find(x => x.id === quoteId);
        if (!q) return;
        const lines = (q.lineItems && q.lineItems.length > 0) ? q.lineItems : [{ name: q.productInterest, qty: q.expectedQty || 1, unitPrice: 0 }];

        UIHelper.openModal(`Lập Bảng Báo Giá Chi Tiết: ${q.id}`, `
          <form onsubmit="AdminService.saveQuoteProposal(event, '${q.id}')" class="space-y-4 text-xs">
            <div class="bg-gray-50 p-3.5 rounded-xl border border-gray-200 grid grid-cols-1 sm:grid-cols-2 gap-2">
              <div><strong>Đối tác:</strong> ${UIHelper.escapeHTML(q.companyName)} (${q.customerType})</div>
              <div><strong>Liên hệ:</strong> ${UIHelper.escapeHTML(q.contactName)} - ${q.phone}</div>
              <div class="sm:col-span-2"><strong>Yêu cầu gốc:</strong> ${UIHelper.escapeHTML(q.productInterest)} • Ghi chú: ${UIHelper.escapeHTML(q.note || 'Không')}</div>
            </div>

            <div class="space-y-2">
              <div class="flex justify-between items-center">
                <strong>Bảng hạng mục báo giá chiết khấu:</strong>
                <button type="button" onclick="AdminService.addQuoteLineRow()" class="px-2.5 py-1 bg-gray-800 text-white rounded-lg font-bold">+ Thêm dòng SP</button>
              </div>
              <div id="qb-lines-container" class="space-y-2">
                ${lines.map(ln => `
                  <div class="grid grid-cols-12 gap-2 qb-row">
                    <input type="text" required value="${UIHelper.escapeHTML(ln.name)}" placeholder="Tên sản phẩm / Model" class="col-span-6 px-3 py-2 border rounded-xl qb-name" />
                    <input type="number" min="1" required value="${ln.qty}" placeholder="SL" class="col-span-2 px-3 py-2 border rounded-xl qb-qty" />
                    <input type="number" min="0" required value="${ln.unitPrice}" placeholder="Đơn giá sỉ (VNĐ)" class="col-span-4 px-3 py-2 border rounded-xl qb-price" />
                  </div>
                `).join('')}
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
              <div>
                <label class="block font-bold mb-1">Chiết khấu thêm (VNĐ)</label>
                <input id="qb-discount" type="number" min="0" value="${q.discountAmount || 0}" class="w-full px-3 py-2 border rounded-xl" />
              </div>
              <div>
                <label class="block font-bold mb-1">Phí vận chuyển (VNĐ)</label>
                <input id="qb-ship" type="number" min="0" value="${q.shippingFee || 0}" class="w-full px-3 py-2 border rounded-xl" />
              </div>
              <div>
                <label class="block font-bold mb-1">Trạng thái báo giá</label>
                <select id="qb-status" class="w-full px-3 py-2 border rounded-xl bg-white font-bold">
                  ${['Mới tiếp nhận', 'Đang lập báo giá', 'Đã gửi khách', 'Khách đồng ý', 'Từ chối'].map(st => `<option value="${st}" ${q.status === st ? 'selected' : ''}>${st}</option>`).join('')}
                </select>
              </div>
            </div>

            <div>
              <label class="block font-bold mb-1">Điều khoản thanh toán, VAT & Hiệu lực báo giá</label>
              <input id="qb-note" type="text" value="${UIHelper.escapeHTML(q.discountNote || 'Giá đã bao gồm VAT 10%, miễn phí vận chuyển nội thành.')}" class="w-full px-3 py-2 border rounded-xl" />
            </div>

            <div class="flex justify-end gap-2">
              <button type="button" onclick="window.print()" class="px-4 py-2 border rounded-xl font-bold"><i class="fa-solid fa-print mr-1"></i>In phiếu báo giá</button>
              <button type="submit" class="px-5 py-2 bg-[#D32F2F] text-white rounded-xl font-extrabold">Lưu & Cập nhật Báo Giá</button>
            </div>
          </form>
        `, 'max-w-3xl');
      },

      addQuoteLineRow() {
        const container = document.getElementById('qb-lines-container');
        const div = document.createElement('div');
        div.className = 'grid grid-cols-12 gap-2 qb-row';
        div.innerHTML = `
          <input type="text" required placeholder="Tên sản phẩm / Model" class="col-span-6 px-3 py-2 border rounded-xl qb-name" />
          <input type="number" min="1" value="1" required placeholder="SL" class="col-span-2 px-3 py-2 border rounded-xl qb-qty" />
          <input type="number" min="0" value="0" required placeholder="Đơn giá sỉ (VNĐ)" class="col-span-4 px-3 py-2 border rounded-xl qb-price" />
        `;
        container.appendChild(div);
      },

      saveQuoteProposal(e, quoteId) {
        e.preventDefault();
        const q = DB.quotes.find(x => x.id === quoteId);
        if (!q) return;
        const rows = document.querySelectorAll('.qb-row');
        const items = [];
        let sub = 0;
        rows.forEach(r => {
          const name = r.querySelector('.qb-name').value.trim();
          const qty = Number(r.querySelector('.qb-qty').value) || 1;
          const unitPrice = Number(r.querySelector('.qb-price').value) || 0;
          if (name) {
            items.push({ name, qty, unitPrice });
            sub += qty * unitPrice;
          }
        });
        const disc = Number(document.getElementById('qb-discount').value) || 0;
        const ship = Number(document.getElementById('qb-ship').value) || 0;
        q.lineItems = items;
        q.discountAmount = disc;
        q.shippingFee = ship;
        q.quotedTotal = Math.max(0, sub - disc + ship);
        q.status = document.getElementById('qb-status').value;
        q.discountNote = document.getElementById('qb-note').value.trim();
        q.staff = this.currentUser.name;

        AuditLogger.log(this.currentUser.name, 'Báo giá sỉ', `Cập nhật báo giá ${q.id} tổng tiền ${UIHelper.formatVND(q.quotedTotal)}`);
        StorageEngine.save();
        UIHelper.closeModal();
        this.navigate('quotes');
        UIHelper.toast(`Đã lưu bảng báo giá ${q.id} (${UIHelper.formatVND(q.quotedTotal)})!`, 'success');
      },

      renderDealers(main) {
        main.innerHTML = `
          <div class="bg-white rounded-2xl border border-gray-200 p-5">
            <h3 class="font-extrabold text-sm mb-4">Hồ Sơ Đại Lý & Đối Tác Phân Phối (${DB.dealers.length})</h3>
            <div class="overflow-x-auto">
              <table class="w-full text-left border-collapse text-xs">
                <thead><tr class="bg-gray-50 border-b text-gray-600"><th class="p-3">Mã ĐL</th><th class="p-3">Đơn vị / Đại diện</th><th class="p-3">MST / Quy mô</th><th class="p-3">Nhóm giá áp dụng</th><th class="p-3">Trạng thái</th><th class="p-3 text-right">Thẩm định</th></tr></thead>
                <tbody class="divide-y">
                  ${DB.dealers.map(d => `
                    <tr>
                      <td class="p-3 font-mono font-bold">${d.id}</td>
                      <td class="p-3 font-bold">${UIHelper.escapeHTML(d.companyName)}<div class="text-[11px] font-normal text-gray-500">${UIHelper.escapeHTML(d.repName)} • ${d.phone}</div></td>
                      <td class="p-3">${d.taxCode}<div class="text-[11px] text-gray-500">${UIHelper.escapeHTML(d.scale)}</div></td>
                      <td class="p-3 font-bold text-blue-700">${UIHelper.escapeHTML(d.priceTier)}</td>
                      <td class="p-3"><span class="px-2.5 py-0.5 rounded-full font-bold text-[11px] ${d.status === 'Đã duyệt' ? 'bg-emerald-100 text-emerald-700' : 'bg-amber-100 text-amber-800'}">${d.status}</span></td>
                      <td class="p-3 text-right space-x-1 whitespace-nowrap">
                        <button onclick="AdminService.approveDealer('${d.id}', 'Đã duyệt', 'Đại lý Cấp 1 (CK 15%)')" class="px-2.5 py-1 bg-emerald-600 text-white rounded-lg font-bold">Duyệt Cấp 1</button>
                        <button onclick="AdminService.approveDealer('${d.id}', 'Yêu cầu bổ sung', 'Chờ bổ sung GPKD')" class="px-2.5 py-1 bg-amber-100 text-amber-800 rounded-lg font-bold">Bổ sung</button>
                      </td>
                    </tr>
                  `).join('')}
                </tbody>
              </table>
            </div>
          </div>
        `;
      },

      approveDealer(dealerId, status, tier) {
        const d = DB.dealers.find(x => x.id === dealerId);
        if (!d) return;
        d.status = status;
        d.priceTier = tier;
        d.staff = this.currentUser.name;
        AuditLogger.log(this.currentUser.name, 'Đại lý', `Cập nhật hồ sơ đại lý ${d.id}: ${status}`);
        StorageEngine.save();
        this.navigate('dealers');
        UIHelper.toast(`Đã cập nhật trạng thái đại lý ${d.companyName}!`, 'success');
      },

      renderCustomers(main) {
        main.innerHTML = `
          <div class="bg-white rounded-2xl border border-gray-200 p-5">
            <h3 class="font-extrabold text-sm mb-4">Danh Bạ Khách Hàng Hệ Thống (${DB.customers.length})</h3>
            <div class="overflow-x-auto">
              <table class="w-full text-left border-collapse text-xs">
                <thead><tr class="bg-gray-50 border-b text-gray-600"><th class="p-3">Mã KH</th><th class="p-3">Họ tên / Doanh nghiệp</th><th class="p-3">Liên hệ</th><th class="p-3">Phân nhóm</th><th class="p-3">Địa chỉ</th><th class="p-3">Số đơn hàng</th></tr></thead>
                <tbody class="divide-y">
                  ${DB.customers.map(c => {
                    const orderCount = DB.orders.filter(o => o.phone === c.phone).length;
                    return `
                      <tr>
                        <td class="p-3 font-mono font-bold">${c.id}</td>
                        <td class="p-3 font-bold">${UIHelper.escapeHTML(c.name)}${c.companyName ? `<div class="text-[11px] text-blue-700">${UIHelper.escapeHTML(c.companyName)}</div>` : ''}</td>
                        <td class="p-3">${c.phone}<div class="text-[11px] text-gray-400">${UIHelper.escapeHTML(c.email)}</div></td>
                        <td class="p-3"><span class="px-2 py-0.5 rounded-full bg-gray-100 font-bold">${c.type}</span></td>
                        <td class="p-3 text-gray-600">${UIHelper.escapeHTML(c.address)}</td>
                        <td class="p-3 font-extrabold text-[#D32F2F]">${orderCount} đơn</td>
                      </tr>
                    `;
                  }).join('')}
                </tbody>
              </table>
            </div>
          </div>
        `;
      },

      renderPromos(main) {
        main.innerHTML = `
          <div class="bg-white rounded-2xl border border-gray-200 p-5">
            <div class="flex justify-between items-center mb-4">
              <h3 class="font-extrabold text-sm">Mã Khuyến Mãi & Chiết Khấu (${DB.promos.length})</h3>
              <button onclick="AdminService.openPromoModal()" class="px-4 py-2 bg-[#D32F2F] text-white rounded-xl text-xs font-bold">+ Tạo mã khuyến mãi</button>
            </div>
            <table class="w-full text-left border-collapse text-xs">
              <thead><tr class="bg-gray-50 border-b text-gray-600"><th class="p-3">Mã Code</th><th class="p-3">Tên chương trình</th><th class="p-3">Mức giảm</th><th class="p-3">Đơn tối thiểu</th><th class="p-3">Lượt dùng</th><th class="p-3">Trạng thái</th><th class="p-3 text-right">Thao tác</th></tr></thead>
              <tbody class="divide-y">
                ${DB.promos.map(p => `
                  <tr>
                    <td class="p-3 font-mono font-black text-[#D32F2F]">${p.code}</td>
                    <td class="p-3 font-bold">${UIHelper.escapeHTML(p.name)}</td>
                    <td class="p-3 font-extrabold">${p.type === 'percent' ? p.value + '%' : UIHelper.formatVND(p.value)}</td>
                    <td class="p-3">${UIHelper.formatVND(p.minOrder)}</td>
                    <td class="p-3">${p.usedCount} / ${p.limitCount}</td>
                    <td class="p-3"><span class="px-2 py-0.5 rounded-full text-[11px] font-bold ${p.active ? 'bg-emerald-100 text-emerald-700' : 'bg-gray-200 text-gray-600'}">${p.active ? 'Hoạt động' : 'Tạm dừng'}</span></td>
                    <td class="p-3 text-right"><button onclick="AdminService.togglePromo('${p.id}')" class="px-2.5 py-1 bg-amber-50 text-amber-700 rounded-lg font-bold">${p.active ? 'Tạm dừng' : 'Kích hoạt'}</button></td>
                  </tr>
                `).join('')}
              </tbody>
            </table>
          </div>
        `;
      },

      openPromoModal() {
        UIHelper.openModal('Tạo Mã Khuyến Mãi Mới', `
          <form onsubmit="AdminService.savePromo(event)" class="space-y-3 text-xs">
            <div class="grid grid-cols-2 gap-3">
              <div><label class="block font-bold mb-1">Mã Code <span class="text-red-600">*</span></label><input id="pm-code" required class="w-full px-3 py-2 border rounded-xl uppercase font-mono" /></div>
              <div><label class="block font-bold mb-1">Loại giảm</label><select id="pm-type" class="w-full px-3 py-2 border rounded-xl bg-white"><option value="percent">Theo phần trăm (%)</option><option value="fixed">Số tiền cố định (VNĐ)</option></select></div>
            </div>
            <div><label class="block font-bold mb-1">Tên chương trình <span class="text-red-600">*</span></label><input id="pm-name" required class="w-full px-3 py-2 border rounded-xl" /></div>
            <div class="grid grid-cols-2 gap-3">
              <div><label class="block font-bold mb-1">Giá trị giảm (% hoặc VNĐ) <span class="text-red-600">*</span></label><input id="pm-val" type="number" min="1" required class="w-full px-3 py-2 border rounded-xl" /></div>
              <div><label class="block font-bold mb-1">Đơn tối thiểu (VNĐ)</label><input id="pm-min" type="number" min="0" value="2000000" class="w-full px-3 py-2 border rounded-xl" /></div>
            </div>
            <button type="submit" class="px-5 py-2 bg-[#D32F2F] text-white rounded-xl font-bold">Lưu mã khuyến mãi</button>
          </form>
        `, 'max-w-md');
      },

      savePromo(e) {
        e.preventDefault();
        const type = document.getElementById('pm-type').value;
        const val = Number(document.getElementById('pm-val').value);
        DB.promos.unshift({
          id: 'KM0' + (DB.promos.length + 1),
          code: document.getElementById('pm-code').value.trim().toUpperCase(),
          name: document.getElementById('pm-name').value.trim(),
          type,
          value: val,
          minOrder: Number(document.getElementById('pm-min').value) || 0,
          maxDiscount: type === 'percent' ? 2000000 : val,
          usedCount: 0,
          limitCount: 100,
          startDate: UIHelper.today(),
          endDate: '2027-03-31',
          active: true
        });
        StorageEngine.save();
        UIHelper.closeModal();
        this.navigate('promos');
        UIHelper.toast('Đã tạo mã khuyến mãi mới!', 'success');
      },

      togglePromo(promoId) {
        const p = DB.promos.find(x => x.id === promoId);
        if (p) { p.active = !p.active; StorageEngine.save(); this.navigate('promos'); }
      },

      renderWarranties(main) {
        main.innerHTML = `
          <div class="bg-white rounded-2xl border border-gray-200 p-5">
            <h3 class="font-extrabold text-sm mb-4">Danh Sách Phiếu Bảo Hành Điện Tử (${DB.warranties.length})</h3>
            <div class="overflow-x-auto">
              <table class="w-full text-left border-collapse text-xs">
                <thead><tr class="bg-gray-50 border-b text-gray-600"><th class="p-3">Mã BH / Đơn</th><th class="p-3">Khách hàng</th><th class="p-3">Sản phẩm / Serial</th><th class="p-3">Mô tả lỗi</th><th class="p-3">Trạng thái</th><th class="p-3 text-right">Cập nhật</th></tr></thead>
                <tbody class="divide-y">
                  ${DB.warranties.map(w => `
                    <tr>
                      <td class="p-3 font-mono font-extrabold text-[#D32F2F]">${w.id}<div class="text-[11px] text-gray-500">Đơn: ${w.orderId}</div></td>
                      <td class="p-3 font-bold">${UIHelper.escapeHTML(w.customerName)}<div class="text-[11px] font-normal text-gray-500">${w.phone}</div></td>
                      <td class="p-3 font-bold">${UIHelper.escapeHTML(w.productName)}<div class="text-[11px] font-mono text-gray-500">SN: ${UIHelper.escapeHTML(w.serial || 'N/A')}</div></td>
                      <td class="p-3 max-w-xs">${UIHelper.escapeHTML(w.issueDesc)}</td>
                      <td class="p-3"><span class="px-2.5 py-0.5 rounded-full font-bold text-[11px] bg-blue-100 text-blue-800">${w.status}</span></td>
                      <td class="p-3 text-right"><button onclick="AdminService.openWarrantyModal('${w.id}')" class="px-3 py-1.5 bg-gray-900 text-white rounded-lg font-bold">Xử lý</button></td>
                    </tr>
                  `).join('')}
                </tbody>
              </table>
            </div>
          </div>
        `;
      },

      openWarrantyModal(wId) {
        const w = DB.warranties.find(x => x.id === wId);
        if (!w) return;
        UIHelper.openModal(`Xử Lý Phiếu Bảo Hành: ${w.id}`, `
          <form onsubmit="AdminService.saveWarrantyUpdate(event, '${w.id}')" class="space-y-3 text-xs">
            <div class="bg-gray-50 p-3 rounded-xl border">
              <strong>Khách hàng:</strong> ${UIHelper.escapeHTML(w.customerName)} (${w.phone}) • <strong>Địa chỉ:</strong> ${UIHelper.escapeHTML(w.address)}<br/>
              <strong>Lỗi khách báo:</strong> ${UIHelper.escapeHTML(w.issueDesc)}
            </div>
            <div>
              <label class="block font-bold mb-1">Trạng thái quy trình bảo hành</label>
              <select id="wr-up-status" class="w-full px-3 py-2 border rounded-xl bg-white font-bold">
                ${['Mới tiếp nhận', 'Đang kiểm tra', 'Chờ linh kiện', 'Đang xử lý', 'Hoàn tất', 'Từ chối bảo hành'].map(st => `<option value="${st}" ${w.status === st ? 'selected' : ''}>${st}</option>`).join('')}
              </select>
            </div>
            <div>
              <label class="block font-bold mb-1">Kết quả kiểm tra kỹ thuật & Phương án xử lý <span class="text-red-600">*</span></label>
              <textarea id="wr-up-note" rows="3" required class="w-full px-3 py-2 border rounded-xl">${UIHelper.escapeHTML(w.resultNote || '')}</textarea>
            </div>
            <button type="submit" class="px-5 py-2 bg-[#D32F2F] text-white rounded-xl font-bold">Lưu kết quả bảo hành</button>
          </form>
        `, 'max-w-lg');
      },

      saveWarrantyUpdate(e, wId) {
        e.preventDefault();
        const w = DB.warranties.find(x => x.id === wId);
        if (!w) return;
        w.status = document.getElementById('wr-up-status').value;
        w.resultNote = document.getElementById('wr-up-note').value.trim();
        w.staff = this.currentUser.name;
        AuditLogger.log(this.currentUser.name, 'Bảo hành', `Cập nhật phiếu ${w.id} sang "${w.status}"`);
        StorageEngine.save();
        UIHelper.closeModal();
        this.navigate('warranties');
        UIHelper.toast(`Đã cập nhật phiếu bảo hành ${w.id}!`, 'success');
      },

      renderContacts(main) {
        main.innerHTML = `
          <div class="bg-white rounded-2xl border border-gray-200 p-5">
            <h3 class="font-extrabold text-sm mb-4">Yêu Cầu Liên Hệ & Tư Vấn Khách Hàng (${DB.contacts.length})</h3>
            <div class="space-y-3">
              ${DB.contacts.map(c => `
                <div class="p-4 rounded-xl border border-gray-200 flex flex-wrap justify-between items-center gap-3 text-xs">
                  <div>
                    <div class="font-extrabold text-gray-900">${UIHelper.escapeHTML(c.name)} • <span class="text-[#D32F2F]">${c.phone}</span> <span class="text-gray-400 font-normal">(${c.createdAt})</span></div>
                    <div class="text-gray-600 mt-1"><strong>Chủ đề:</strong> ${UIHelper.escapeHTML(c.topic)} — ${UIHelper.escapeHTML(c.content)}</div>
                  </div>
                  <div class="flex items-center gap-2">
                    <span class="px-2.5 py-1 rounded-full font-bold ${c.status === 'Đã phản hồi' ? 'bg-emerald-100 text-emerald-700' : 'bg-amber-100 text-amber-800'}">${c.status}</span>
                    <button onclick="AdminService.markContactDone('${c.id}')" class="px-3 py-1.5 bg-gray-900 text-white rounded-lg font-bold">Đánh dấu đã phản hồi</button>
                  </div>
                </div>
              `).join('')}
            </div>
          </div>
        `;
      },

      markContactDone(cId) {
        const c = DB.contacts.find(x => x.id === cId);
        if (c) { c.status = 'Đã phản hồi'; c.staff = this.currentUser.name; StorageEngine.save(); this.navigate('contacts'); UIHelper.toast('Đã cập nhật trạng thái liên hệ!', 'success'); }
      },

      renderCMS(main) {
        main.innerHTML = `
          <div class="space-y-6">
            <div class="bg-white rounded-2xl border border-gray-200 p-5">
              <div class="flex justify-between items-center mb-3">
                <h3 class="font-extrabold text-sm">Banner Trang Chủ (${DB.banners.length})</h3>
              </div>
              <div class="space-y-2.5 text-xs">
                ${DB.banners.map(b => `
                  <div class="p-3.5 rounded-xl border border-gray-200 flex justify-between items-center gap-3">
                    <div>
                      <div class="font-extrabold text-gray-900">${UIHelper.escapeHTML(b.title)}</div>
                      <div class="text-gray-500 mt-0.5">${UIHelper.escapeHTML(b.subtitle)}</div>
                    </div>
                    <button onclick="AdminService.toggleBanner('${b.id}')" class="px-3 py-1.5 rounded-lg font-bold ${b.active ? 'bg-emerald-100 text-emerald-700' : 'bg-gray-200 text-gray-600'}">${b.active ? 'Đang hiển thị' : 'Đang ẩn'}</button>
                  </div>
                `).join('')}
              </div>
            </div>

            <div class="bg-white rounded-2xl border border-gray-200 p-5">
              <div class="flex justify-between items-center mb-3">
                <h3 class="font-extrabold text-sm">Bài Viết Tin Tức & Tư Vấn (${DB.news.length})</h3>
                <button onclick="AdminService.openNewsModal()" class="px-4 py-2 bg-[#D32F2F] text-white rounded-xl text-xs font-bold">+ Đăng bài viết mới</button>
              </div>
              <div class="space-y-2.5 text-xs">
                ${DB.news.map(n => `
                  <div class="p-3.5 rounded-xl border border-gray-200 flex justify-between items-center gap-3">
                    <div>
                      <div class="font-extrabold text-gray-900">${UIHelper.escapeHTML(n.title)}</div>
                      <div class="text-gray-500 mt-0.5">${n.category} • ${n.date} • ${UIHelper.escapeHTML(n.author)}</div>
                    </div>
                    <span class="px-2.5 py-0.5 rounded-full bg-emerald-100 text-emerald-700 font-bold">${n.status}</span>
                  </div>
                `).join('')}
              </div>
            </div>
          </div>
        `;
      },

      toggleBanner(bId) {
        const b = DB.banners.find(x => x.id === bId);
        if (b) { b.active = !b.active; StorageEngine.save(); this.navigate('cms'); }
      },

      openNewsModal() {
        UIHelper.openModal('Đăng Bài Viết Tin Tức / Tư Vấn', `
          <form onsubmit="AdminService.saveNews(event)" class="space-y-3 text-xs">
            <div><label class="block font-bold mb-1">Tiêu đề bài viết <span class="text-red-600">*</span></label><input id="nw-title" required class="w-full px-3 py-2 border rounded-xl" /></div>
            <div><label class="block font-bold mb-1">Chuyên mục</label><input id="nw-cat" value="Tư vấn tiêu dùng" class="w-full px-3 py-2 border rounded-xl" /></div>
            <div><label class="block font-bold mb-1">Tóm tắt nội dung <span class="text-red-600">*</span></label><textarea id="nw-sum" rows="3" required class="w-full px-3 py-2 border rounded-xl"></textarea></div>
            <button type="submit" class="px-5 py-2 bg-[#D32F2F] text-white rounded-xl font-bold">Xuất bản bài viết</button>
          </form>
        `, 'max-w-lg');
      },

      saveNews(e) {
        e.preventDefault();
        DB.news.unshift({
          id: 'TIN0' + (DB.news.length + 1),
          title: document.getElementById('nw-title').value.trim(),
          category: document.getElementById('nw-cat').value.trim(),
          author: this.currentUser.name,
          date: UIHelper.today(),
          status: 'Đã đăng',
          summary: document.getElementById('nw-sum').value.trim()
        });
        StorageEngine.save();
        UIHelper.closeModal();
        this.navigate('cms');
        UIHelper.toast('Đã xuất bản bài viết lên trang Tin tức!', 'success');
      },

      renderStaff(main) {
        main.innerHTML = `
          <div class="bg-white rounded-2xl border border-gray-200 p-5">
            <h3 class="font-extrabold text-sm mb-4">Quản Lý Nhân Viên & Phân Quyền 5 Vai Trò (${DB.staff.length})</h3>
            <div class="overflow-x-auto">
              <table class="w-full text-left border-collapse text-xs">
                <thead><tr class="bg-gray-50 border-b text-gray-600"><th class="p-3">Mã NV</th><th class="p-3">Họ tên</th><th class="p-3">Email đăng nhập</th><th class="p-3">Chức danh</th><th class="p-3">Vai trò phân quyền</th><th class="p-3">Trạng thái</th></tr></thead>
                <tbody class="divide-y">
                  ${DB.staff.map(s => `
                    <tr>
                      <td class="p-3 font-mono font-bold">${s.id}</td>
                      <td class="p-3 font-bold">${UIHelper.escapeHTML(s.name)}</td>
                      <td class="p-3 font-mono">${s.email}</td>
                      <td class="p-3">${UIHelper.escapeHTML(s.position)}</td>
                      <td class="p-3">
                        <select onchange="AdminService.changeStaffRole('${s.id}', this.value)" class="px-2.5 py-1 border rounded-lg bg-white font-bold text-[#D32F2F]">
                          ${Object.keys(this.ROLE_PERMISSIONS).map(r => `<option value="${r}" ${s.role === r ? 'selected' : ''}>${r}</option>`).join('')}
                        </select>
                      </td>
                      <td class="p-3"><span class="px-2 py-0.5 rounded-full bg-emerald-100 text-emerald-700 font-bold">${s.status}</span></td>
                    </tr>
                  `).join('')}
                </tbody>
              </table>
            </div>
          </div>
        `;
      },

      changeStaffRole(staffId, newRole) {
        const s = DB.staff.find(x => x.id === staffId);
        if (!s) return;
        s.role = newRole;
        if (this.currentUser.id === s.id) {
          this.currentUser.role = newRole;
          sessionStorage.setItem('TT_ADMIN_USER_V2', JSON.stringify(this.currentUser));
        }
        AuditLogger.log(this.currentUser.name, 'Phân quyền', `Đổi vai trò của ${s.name} thành ${newRole}`);
        StorageEngine.save();
        this.renderSidebarMenu();
        UIHelper.toast(`Đã cập nhật vai trò của ${s.name} sang ${newRole}!`, 'success');
      },

      renderSettings(main) {
        const s = DB.settings;
        main.innerHTML = `
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
            <form onsubmit="AdminService.saveSettings(event)" class="bg-white rounded-2xl border border-gray-200 p-5 space-y-3 text-xs">
              <h3 class="font-extrabold text-sm border-b pb-2">Cấu Hình Thông Tin Website Tiến Thịnh</h3>
              <div><label class="block font-bold mb-1">Tên nhà phân phối</label><input id="set-name" value="${UIHelper.escapeHTML(s.storeName)}" class="w-full px-3 py-2 border rounded-xl" /></div>
              <div class="grid grid-cols-2 gap-3">
                <div><label class="block font-bold mb-1">Hotline</label><input id="set-hotline" value="${UIHelper.escapeHTML(s.hotline)}" class="w-full px-3 py-2 border rounded-xl" /></div>
                <div><label class="block font-bold mb-1">Email CSKH</label><input id="set-email" value="${UIHelper.escapeHTML(s.email)}" class="w-full px-3 py-2 border rounded-xl" /></div>
              </div>
              <div><label class="block font-bold mb-1">Địa chỉ tổng kho</label><input id="set-address" value="${UIHelper.escapeHTML(s.address)}" class="w-full px-3 py-2 border rounded-xl" /></div>
              <div><label class="block font-bold mb-1">Thông báo chạy thanh Topbar</label><input id="set-notice" value="${UIHelper.escapeHTML(s.notice)}" class="w-full px-3 py-2 border rounded-xl" /></div>
              <div><label class="block font-bold mb-1">Thông tin tài khoản ngân hàng</label><input id="set-bank" value="${UIHelper.escapeHTML(s.bankInfo)}" class="w-full px-3 py-2 border rounded-xl" /></div>
              <button type="submit" class="px-5 py-2.5 bg-[#D32F2F] text-white rounded-xl font-extrabold">Lưu cấu hình & Đồng bộ ngay</button>
            </form>

            <div class="bg-white rounded-2xl border border-gray-200 p-5 flex flex-col">
              <h3 class="font-extrabold text-sm border-b pb-2 mb-3">Nhật Ký Thao Tác Hệ Thống (Audit Log)</h3>
              <div class="space-y-2 max-h-96 overflow-y-auto scrollbar-thin text-xs">
                ${(DB.auditLogs || []).map(l => `
                  <div class="p-2.5 rounded-xl bg-gray-50 border border-gray-100">
                    <div class="flex justify-between text-[11px] text-gray-500">
                      <strong class="text-gray-800">${UIHelper.escapeHTML(l.actor)}</strong>
                      <span>${l.time}</span>
                    </div>
                    <div class="text-gray-700 mt-0.5"><span class="text-[#D32F2F] font-bold">[${UIHelper.escapeHTML(l.module)}]</span> ${UIHelper.escapeHTML(l.detail)}</div>
                  </div>
                `).join('')}
              </div>
            </div>
          </div>
        `;
      },

      saveSettings(e) {
        e.preventDefault();
        DB.settings.storeName = document.getElementById('set-name').value.trim();
        DB.settings.hotline = document.getElementById('set-hotline').value.trim();
        DB.settings.email = document.getElementById('set-email').value.trim();
        DB.settings.address = document.getElementById('set-address').value.trim();
        DB.settings.notice = document.getElementById('set-notice').value.trim();
        DB.settings.bankInfo = document.getElementById('set-bank').value.trim();
        AuditLogger.log(this.currentUser.name, 'Cài đặt', 'Cập nhật cấu hình thông tin website');
        StorageEngine.save();
        UIHelper.toast('Đã lưu cài đặt và đồng bộ sang Trang Khách Hàng!', 'success');
      }
    };

    // =========================================================================
    // MÔ-ĐUN 8: ReportService (BÁO CÁO THỐNG KÊ & XUẤT TỆP CSV)
    // =========================================================================
    const ReportService = {
      renderReports(main) {
        const validOrders = DB.orders.filter(o => o.status !== 'Đã hủy');
        const revenue = validOrders.reduce((s, o) => s + o.total, 0);
        const inventoryCost = DB.products.reduce((s, p) => s + p.stock * p.costPrice, 0);

        main.innerHTML = `
          <div class="space-y-6">
            <div class="bg-white rounded-2xl border border-gray-200 p-5 flex flex-wrap items-center justify-between gap-3">
              <div>
                <h3 class="font-extrabold text-base text-gray-900">Báo Cáo Tổng Hợp & Xuất Dữ Liệu CSV</h3>
                <p class="text-xs text-gray-500">Xuất dữ liệu đơn hàng hoặc danh mục tồn kho dưới dạng tệp CSV mở trực tiếp bằng Excel.</p>
              </div>
              <div class="flex flex-wrap gap-2">
                <button onclick="ReportService.exportOrdersCSV()" class="px-4 py-2.5 bg-emerald-600 hover:bg-emerald-700 text-white rounded-xl text-xs font-extrabold shadow">
                  <i class="fa-solid fa-file-csv mr-1.5"></i> Xuất CSV Đơn Hàng
                </button>
                <button onclick="ReportService.exportInventoryCSV()" class="px-4 py-2.5 bg-[#D32F2F] hover:bg-[#B71C1C] text-white rounded-xl text-xs font-extrabold shadow">
                  <i class="fa-solid fa-file-csv mr-1.5"></i> Xuất CSV Tồn Kho
                </button>
              </div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
              <div class="bg-white p-5 rounded-2xl border border-gray-200">
                <div class="text-xs text-gray-500">Tổng doanh thu đơn hợp lệ</div>
                <div class="text-2xl font-black text-[#D32F2F] mt-1">${UIHelper.formatVND(revenue)}</div>
              </div>
              <div class="bg-white p-5 rounded-2xl border border-gray-200">
                <div class="text-xs text-gray-500">Giá trị vốn tồn kho hiện tại</div>
                <div class="text-2xl font-black text-gray-900 mt-1">${UIHelper.formatVND(inventoryCost)}</div>
              </div>
              <div class="bg-white p-5 rounded-2xl border border-gray-200">
                <div class="text-xs text-gray-500">Tổng giá trị báo giá sỉ đã lập</div>
                <div class="text-2xl font-black text-blue-700 mt-1">${UIHelper.formatVND(DB.quotes.reduce((s, q) => s + (q.quotedTotal || 0), 0))}</div>
              </div>
            </div>
          </div>
        `;
      },

      downloadCSV(filename, rows) {
        const csvContent = '\uFEFF' + rows.map(r => r.map(cell => `"${String(cell ?? '').replace(/"/g, '""')}"`).join(',')).join('\n');
        const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = filename;
        a.click();
        URL.revokeObjectURL(url);
        UIHelper.toast(`Đã tải xuống tệp ${filename}!`, 'success');
      },

      exportOrdersCSV() {
        const header = ['Mã Đơn', 'Ngày Đặt', 'Khách Hàng', 'SĐT', 'Thành Phố', 'Tổng Tiền (VNĐ)', 'Thanh Toán', 'Trạng Thái'];
        const rows = DB.orders.map(o => [o.id, o.createdAt, o.customerName, o.phone, o.city, o.total, o.paymentMethod, o.status]);
        this.downloadCSV(`bao-cao-don-hang-${UIHelper.today()}.csv`, [header, ...rows]);
      },

      exportInventoryCSV() {
        const header = ['Mã SP', 'Model', 'Tên Sản Phẩm', 'Thương Hiệu', 'Giá Nhập', 'Giá Đại Lý', 'Giá Bán Lẻ', 'Tồn Kho', 'Trạng Thái'];
        const rows = DB.products.map(p => [p.code, p.model, p.name, ProductService.getBrandName(p.brandId), p.costPrice, p.dealerPrice, p.retailPrice, p.stock, p.status]);
        this.downloadCSV(`bao-cao-ton-kho-${UIHelper.today()}.csv`, [header, ...rows]);
      }
    };

    // =========================================================================
    // KHỞI CHẠY ỨNG DỤNG KHI TẢI TRANG
    // =========================================================================
    window.addEventListener('DOMContentLoaded', () => {
      AppRouter.syncSettingsUI();
      CartService.updateBadge();
      CustomerService.updateAccountHeaderUI();
      AppRouter.switchMode('store');

      // Đóng dropdown gợi ý tìm kiếm khi click ra ngoài
      document.addEventListener('click', (e) => {
        const inp = document.getElementById('header-search-input');
        const drop = document.getElementById('realtime-search-dropdown');
        if (inp && drop && !inp.contains(e.target) && !drop.contains(e.target)) {
          drop.classList.add('hidden');
        }
      });
    });
  </script>
</body>
</html>
