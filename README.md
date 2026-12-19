<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#2439a5">
  <title>Demo thành viên VIP</title>
  <style>
    :root{--blue:#293dbb;--green:#118b39;--orange:#f07816;--bg:#f5f6fb;--text:#202435;--muted:#778095;--card:#fff;--line:#e8eaf1;--shadow:0 8px 24px rgba(31,43,90,.08)}
    *{box-sizing:border-box}
    body{margin:0;background:var(--bg);color:var(--text);font-family:Arial,Helvetica,sans-serif}
    button,input,select{font:inherit}
    button{cursor:pointer}
    .app{max-width:480px;min-height:100vh;margin:0 auto;background:#fff;position:relative;padding-bottom:86px;box-shadow:0 0 35px #19224a12}
    .page{display:none;min-height:100vh;padding-bottom:95px;background:#f8f9fd}
    .page.active{display:block}
    .top{
      position:relative;
      isolation:isolate;
      overflow:hidden;
      padding:20px 17px 25px;
      color:#fff;
      background:#202f8e;
      border-radius:0 0 24px 24px;
    }
    .top-slideshow{
      position:absolute;
      inset:0;
      z-index:-1;
      overflow:hidden;
      border-radius:inherit;
      pointer-events:none;
    }
    .top-slide{
      position:absolute;
      inset:-8%;
      opacity:0;
      background-position:center;
      background-size:cover;
      background-repeat:no-repeat;
      animation:vipSlideFade 30s infinite, vipSlidePan 12s ease-in-out infinite alternate;
      will-change:opacity,transform;
    }
    .top-slide:nth-child(1){
      background-image:linear-gradient(rgba(15,30,100,.52),rgba(15,30,100,.52)),url("global-shipping__002.png");
      animation-delay:0s,0s;
    }
    .top-slide:nth-child(2){
      background-image:linear-gradient(rgba(15,30,100,.52),rgba(15,30,100,.52)),url("ecommerce-6.webp");
      animation-delay:-6s,0s;
    }
    .top-slide:nth-child(3){
      background-image:linear-gradient(rgba(15,30,100,.52),rgba(15,30,100,.52)),url("hình ảnh (1).jfif");
      animation-delay:-12s,0s;
    }
    .top-slide:nth-child(4){
      background-image:linear-gradient(rgba(15,30,100,.52),rgba(15,30,100,.52)),url("hình ảnh (2).jfif");
      animation-delay:-18s,0s;
    }
    .top-slide:nth-child(5){
      background-image:linear-gradient(rgba(15,30,100,.52),rgba(15,30,100,.52)),url("images.jfif");
      animation-delay:-24s,0s;
    }
    @keyframes vipSlideFade{
      0%,16%{opacity:1}
      20%,96%{opacity:0}
      100%{opacity:1}
    }
    @keyframes vipSlidePan{
      from{transform:translateX(-2%) scale(1.08)}
      to{transform:translateX(2%) scale(1.08)}
    }
    @media(prefers-reduced-motion:reduce){
      .top-slide{animation:none;opacity:0}
      .top-slide:first-child{opacity:1}
    }
    .topline{display:flex;align-items:center;justify-content:space-between;gap:12px}
    .brand{font-size:18px;font-weight:800;letter-spacing:.4px}
    .demo-tag{font-size:10px;background:#ffffff25;border:1px solid #ffffff55;padding:6px 9px;border-radius:30px}
    .welcome{margin-top:25px;font-size:14px;opacity:.9}
    .balance{font-size:28px;font-weight:800;margin-top:7px}
    .quick{display:grid;grid-template-columns:repeat(4,1fr);gap:9px;margin-top:22px}
    .quick button{border:0;border-radius:14px;background:#ffffffed;color:#25378f;padding:12px 3px 10px;font-size:12px;font-weight:700;min-height:79px}
    .quick .ico{display:block;font-size:25px;margin-bottom:7px}
    .content{padding:20px 15px}
    .section-title{font-size:18px;font-weight:800;margin:2px 0 5px}
    .sub{color:var(--muted);font-size:12px;line-height:1.5;margin:0 0 17px}
    .notice{background:#fff7e8;border:1px solid #ffe1ac;color:#8c5912;border-radius:12px;padding:11px 12px;font-size:12px;line-height:1.5;margin-bottom:17px}
    .vip-list{display:grid;gap:12px}
    .vip{border-radius:17px;color:white;padding:17px;min-height:125px;display:flex;align-items:center;gap:12px;position:relative;box-shadow:var(--shadow)}
    .vip:nth-child(1){background:linear-gradient(120deg,#617bc2,#2b407f)}
    .vip:nth-child(2){background:linear-gradient(120deg,#888dd4,#5d62a6)}
    .vip:nth-child(3){background:linear-gradient(120deg,#ff8c39,#df4e12)}
    .vip:nth-child(4){background:linear-gradient(120deg,#25aaa0,#087a73)}
    .vip:nth-child(5){background:linear-gradient(120deg,#a76ad6,#663a9a)}
    .vip:nth-child(6){background:linear-gradient(120deg,#d6a43d,#95610b)}
    .vip-icon{font-size:43px;width:58px;text-align:center;flex:none}
    .vip-info{min-width:0;padding-right:55px}
    .vip-info h3{font-size:18px;font-weight:700;margin:0 0 8px}
    .vip-info p{font-size:12px;margin:4px 0;line-height:1.4;opacity:.96}
    .vip-action{position:absolute;right:13px;top:15px;background:#ffffff24;border:1px solid #ffffff66;color:#fff;border-radius:20px;padding:7px 9px;font-size:11px}
    .header{padding:17px 18px;background:var(--green);color:white;font-weight:800;font-size:17px;display:flex;gap:12px;align-items:center}
    .back{border:0;background:transparent;color:white;font-size:25px;padding:0 4px}
    .panel{margin:16px;background:#fff;border-radius:17px;padding:18px;box-shadow:var(--shadow)}
    .wallet-amount{font-size:27px;color:#e04436;font-weight:800;margin-top:7px}
    .muted{color:var(--muted);font-size:12px}
    .field-label{display:block;font-size:13px;font-weight:700;margin:18px 0 8px}
    input,select{width:100%;border:1px solid #dce0e9;border-radius:10px;padding:13px;background:#fff;outline:none}
    input:focus,select:focus{border-color:#6478dc;box-shadow:0 0 0 3px #6478dc18}
    .amount-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:9px;margin-top:11px}
    .amount-grid button{background:#fff;border:1px solid #dce0e9;border-radius:9px;padding:12px;font-weight:700;color:#3f4b6b}
    .amount-grid button.selected{border:2px solid var(--orange);color:var(--orange);padding:11px}
    .primary{width:100%;border:0;background:linear-gradient(90deg,#f7a43d,#e56a12);color:white;border-radius:11px;padding:14px;font-weight:800;margin-top:20px}
    .green-btn{background:var(--green)}
    .message{font-size:12px;color:#a65b10;line-height:1.5;margin-top:12px;min-height:16px}
    .task-hero{margin:16px;border-radius:18px;padding:23px 20px;color:#fff;background:linear-gradient(135deg,#65b76b,#078c3a);box-shadow:var(--shadow)}
    .task-hero h1{font-size:31px;margin:0 0 10px}
    .task-hero p{font-size:13px;line-height:1.5;margin:0}
    .stats{display:grid;grid-template-columns:repeat(3,1fr);gap:7px;text-align:center;margin-top:36px}
    .stats strong{display:block;font-size:26px;margin-bottom:6px}
    .stats span{font-size:11px;line-height:1.4}
    .details{display:grid;grid-template-columns:1fr 1fr;gap:14px 10px;margin:0 16px;background:white;border-radius:15px;padding:17px;box-shadow:var(--shadow)}
    .details strong{display:block;font-size:17px;margin-bottom:5px}
    .details span{font-size:11px;color:var(--muted)}
    .item{padding:15px 0;border-bottom:1px solid var(--line);display:flex;justify-content:space-between;gap:10px;align-items:center}
    .item:last-child{border-bottom:0}
    .item strong{font-size:13px}.item small{display:block;color:var(--muted);font-size:11px;margin-top:5px}
    .status{font-size:10px;border-radius:20px;background:#e9f7ee;color:#168145;padding:6px 9px;white-space:nowrap}
    .profile-head{background:linear-gradient(120deg,#3567b3,#16458f);padding:25px 18px;color:white}
    .profile-head strong{font-size:24px}.profile-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:10px;margin:15px}
    .profile-link{border:0;text-align:left;background:#fff;border-radius:12px;padding:17px 13px;box-shadow:var(--shadow);font-weight:700;color:#34416a;font-size:13px}
    .profile-link span{display:block;font-size:22px;margin-bottom:9px}
    .bottom{position:fixed;bottom:0;left:50%;transform:translateX(-50%);width:100%;max-width:480px;height:76px;background:#118b39;display:grid;grid-template-columns:repeat(5,1fr);align-items:center;color:white;z-index:10;box-shadow:0 -5px 18px #00000012}
    .nav-btn{border:0;background:none;color:#e4f5e8;font-size:10px;font-weight:700;height:100%;display:flex;flex-direction:column;justify-content:center;align-items:center;gap:5px}
    .nav-btn span{font-size:23px}.nav-btn.active{color:#fff;background:#ffffff18}
    .admin-top{background:#171e36;color:#fff;padding:22px 18px}
    .admin-top h1{font-size:21px;margin:0 0 5px}.admin-top p{font-size:12px;color:#c5cbe0;margin:0}
    .admin-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:15px}
    .metric{background:#fff;border-radius:14px;padding:16px;box-shadow:var(--shadow)}
    .metric span{font-size:11px;color:var(--muted)}.metric strong{display:block;font-size:23px;margin-top:8px}
    .admin-table{margin:15px;background:white;border-radius:14px;padding:15px;box-shadow:var(--shadow);overflow:hidden}
    .admin-table h3{font-size:15px;margin:0 0 8px}
    .admin-table .item{font-size:12px}
    .admin-nav{display:flex;gap:8px;padding:14px 15px 0;flex-wrap:wrap}
    .admin-nav button{border:1px solid #dce0e9;border-radius:20px;background:#fff;padding:8px 12px;font-size:11px}
    .admin-nav button.active{background:#273aa2;color:#fff;border-color:#273aa2}
    .footer-note{text-align:center;color:#9aa1b2;font-size:10px;padding:18px}

    .auth-wrap{min-height:100vh;padding:28px 18px;display:flex;align-items:center;justify-content:center;background:linear-gradient(145deg,#172b75,#293dbb 55%,#118b39)}
    .auth-card{width:100%;max-width:390px;background:#fff;border-radius:22px;padding:25px 21px;box-shadow:0 18px 50px #07143b55}
    .auth-brand{text-align:center;color:#293dbb;font-size:20px;font-weight:900;letter-spacing:.5px;margin-bottom:7px}
    .auth-sub{text-align:center;color:#778095;font-size:12px;line-height:1.5;margin:0 0 18px}
    .auth-tabs{display:grid;grid-template-columns:1fr 1fr;gap:7px;background:#f0f2f8;padding:5px;border-radius:12px;margin-bottom:17px}
    .auth-tabs button{border:0;border-radius:9px;padding:10px;background:transparent;color:#68718a;font-weight:700}
    .auth-tabs button.active{background:#293dbb;color:#fff;box-shadow:0 3px 9px #293dbb33}
    .auth-form .field-label{margin:13px 0 7px}
    .auth-form .primary{margin-top:17px}
    .auth-message{font-size:12px;line-height:1.5;margin-top:12px;min-height:18px;color:#b45309}
    .auth-foot{text-align:center;color:#8991a4;font-size:10px;line-height:1.5;margin:15px 0 0}
    .logout-btn{width:100%;border:1px solid #f0caca;background:#fff5f5;color:#b42318;border-radius:11px;padding:13px;font-weight:800;margin-top:12px}

    @media(min-width:700px){body{padding:22px 0}.app{border-radius:22px;overflow:hidden;min-height:calc(100vh - 44px)}.bottom{bottom:22px;border-radius:0 0 22px 22px}}
  </style>
</head>
<body>
<div class="app">
  <!-- ĐĂNG NHẬP / ĐĂNG KÝ -->
  <section class="page active" id="auth">
    <div class="auth-wrap">
      <div class="auth-card">
        <div class="auth-brand">◆ MEMBER CENTER</div>
        <p class="auth-sub">Cổng thành viên VIP · Bản minh họa</p>
        <div class="auth-tabs">
          <button type="button" id="loginTab" class="active" onclick="switchAuth('login')">Đăng nhập</button>
          <button type="button" id="registerTab" onclick="switchAuth('register')">Đăng ký</button>
        </div>
        <form class="auth-form" id="loginForm" onsubmit="loginDemo(event)">
          <label class="field-label" for="loginEmail">Email</label>
          <input id="loginEmail" type="email" autocomplete="username" placeholder="Nhập email đã đăng ký" required>
          <label class="field-label" for="loginPassword">Mật khẩu</label>
          <input id="loginPassword" type="password" autocomplete="current-password" placeholder="Nhập mật khẩu" required>
          <button class="primary" type="submit">ĐĂNG NHẬP</button>
        </form>
        <form class="auth-form" id="registerForm" style="display:none" onsubmit="registerDemo(event)">
          <label class="field-label" for="registerName">Tên hiển thị</label>
          <input id="registerName" type="text" autocomplete="name" maxlength="60" placeholder="Nhập tên của bạn" required>
          <label class="field-label" for="registerEmail">Email</label>
          <input id="registerEmail" type="email" autocomplete="email" placeholder="Nhập email" required>
          <label class="field-label" for="registerPassword">Mật khẩu (ít nhất 8 ký tự)</label>
          <input id="registerPassword" type="password" autocomplete="new-password" minlength="8" placeholder="Tạo mật khẩu" required>
          <label class="field-label" for="registerConfirm">Xác nhận mật khẩu</label>
          <input id="registerConfirm" type="password" autocomplete="new-password" minlength="8" placeholder="Nhập lại mật khẩu" required>
          <button class="primary green-btn" type="submit">TẠO TÀI KHOẢN</button>
        </form>
        <div class="auth-message" id="authMessage" role="status" aria-live="polite"></div>
        <p class="auth-foot">Đây là chức năng minh họa chạy trên trình duyệt. Không dùng mật khẩu quan trọng hoặc thông tin tài khoản thật.</p>
      </div>
    </div>
  </section>

  <!-- TRANG CHỦ -->
  <section class="page" id="home">
    <div class="top">
      <div class="top-slideshow" aria-hidden="true">
        <div class="top-slide"></div>
        <div class="top-slide"></div>
        <div class="top-slide"></div>
        <div class="top-slide"></div>
        <div class="top-slide"></div>
      </div>
      <div class="topline"><div class="brand">◆ MEMBER CENTER</div><div class="demo-tag">BẢN DEMO</div></div>
      <div class="welcome" id="welcomeName">Xin chào, thành viên</div>
      <div class="balance" id="homeBalance">0 VNĐ</div>
      <div class="quick">
        <button onclick="showPage('wallet')"><span class="ico">💳</span>Ví demo</button>
        <button onclick="showPage('wallet')"><span class="ico">➕</span>Tạo yêu cầu</button>
        <button onclick="showPage('history')"><span class="ico">📋</span>Lịch sử</button>
        <button onclick="showPage('profile')"><span class="ico">👤</span>Cá nhân</button>
      </div>
    </div>
    <div class="content">
      <div class="notice"><strong>Chế độ minh họa:</strong> Các cấp thành viên, số tiền và phần thưởng dưới đây chỉ là dữ liệu mẫu. Không nạp tiền hoặc chuyển tiền vào website này.</div>
      <div class="section-title">Các cấp thành viên</div>
      <p class="sub">Chọn một thẻ để xem màn hình nhiệm vụ mô phỏng.</p>
      <div class="vip-list" id="vipList"></div>
      <div class="footer-note">Website giao diện demo · Không có giao dịch thật</div>
    </div>
  </section>

  <!-- NHIỆM VỤ -->
  <section class="page" id="task">
    <div class="header"><button class="back" onclick="showPage('home')">‹</button>NHIỆM VỤ THÀNH VIÊN</div>
    <div class="panel"><div class="muted">Quỹ tài khoản (dữ liệu mẫu)</div><div class="wallet-amount" id="taskBalance">0 VNĐ</div></div>
    <div class="task-hero">
      <h1 id="taskTitle">VIP 1</h1>
      <p id="taskDescription">Phần thưởng mô phỏng · Nhiệm vụ mẫu trong ngày</p>
      <div class="stats"><div><strong id="completed">00</strong><span>Hoàn tất<br>trong ngày</span></div><div><strong id="total">15</strong><span>Tổng nhiệm vụ</span></div><div><strong id="pending">15</strong><span>Còn lại</span></div></div>
    </div>
    <div class="details"><div><strong>0 VNĐ</strong><span>Thưởng demo</span></div><div><strong>0 VNĐ</strong><span>Khoản tạm giữ demo</span></div><div><strong id="orderCount">15</strong><span>Số nhiệm vụ</span></div><div><strong>0 VNĐ</strong><span>Số dư demo</span></div></div>
    <div class="content"><button class="primary green-btn" onclick="demoMessage('Đây chỉ là màn hình nhiệm vụ minh họa. Chưa có hệ thống đơn hàng thật.')">XEM NHIỆM VỤ DEMO</button><div class="message" id="taskMessage"></div></div>
  </section>

  <!-- VÍ DEMO -->
  <section class="page" id="wallet">
    <div class="header"><button class="back" onclick="showPage('home')">‹</button>THÔNG TIN VÍ DEMO</div>
    <div class="panel"><div class="muted">SỐ DƯ MẪU</div><div class="wallet-amount" id="walletBalance">0 VNĐ</div><p class="sub" style="margin:8px 0 0">Số dư chỉ để minh họa giao diện, không đại diện tiền thật.</p></div>
    <div class="panel">
      <div class="section-title">Tạo yêu cầu mô phỏng</div>
      <label class="field-label" for="amount">Số tiền hiển thị (VNĐ)</label>
      <input id="amount" inputmode="numeric" placeholder="Nhập số tiền mẫu">
      <div class="amount-grid" id="presets"></div>
      <button class="primary" onclick="createDemoRequest()">TẠO YÊU CẦU DEMO</button>
      <div class="message" id="walletMessage"></div>
      <div class="notice" style="margin:14px 0 0">Không nhập số tài khoản, mật khẩu, mã OTP hoặc thông tin thẻ. Nút này chỉ thêm một dòng dữ liệu demo vào lịch sử trên trình duyệt.</div>
    </div>
  </section>

  <!-- LỊCH SỬ -->
  <section class="page" id="history">
    <div class="header"><button class="back" onclick="showPage('home')">‹</button>LỊCH SỬ DEMO</div>
    <div class="panel"><div class="section-title">Yêu cầu gần đây</div><div id="historyList"><p class="sub">Chưa có yêu cầu demo nào.</p></div></div>
  </section>

  <!-- CÁ NHÂN -->
  <section class="page" id="profile">
    <div class="profile-head"><div class="muted" style="color:#d8e2ff">TÀI KHOẢN DEMO</div><strong id="profileName">Thành viên mẫu</strong><p id="profileEmail" style="font-size:12px;margin:7px 0 0">Cấp độ hiện tại: VIP 2 (minh họa)</p></div>
    <div class="profile-grid">
      <button class="profile-link" onclick="showPage('wallet')"><span>💳</span>Ví demo</button>
      <button class="profile-link" onclick="showPage('history')"><span>🧾</span>Lịch sử demo</button>
      <button class="profile-link" onclick="demoMessage('Đây là mục thông tin minh họa, chưa kết nối dữ liệu cá nhân.')"><span>👤</span>Thông tin tài khoản</button>
      <button class="profile-link" onclick="demoMessage('Mã giới thiệu mẫu: DEMO-0001')"><span>🔑</span>Mã giới thiệu demo</button>
      <button class="profile-link" onclick="showPage('admin')"><span>🛠️</span>Khu vực quản trị demo</button>
      <button class="profile-link" onclick="demoMessage('Đây là bản demo độc lập, chưa có hỗ trợ trực tuyến.')"><span>☎️</span>Trợ giúp</button>
    </div>
    <div class="content"><div class="notice">Tài khoản chỉ dùng để minh họa trên trình duyệt hiện tại; chưa có máy chủ xác thực.</div><button class="logout-btn" type="button" onclick="logoutDemo()">ĐĂNG XUẤT</button></div>
  </section>

  <!-- QUẢN TRỊ DEMO -->
  <section class="page" id="admin">
    <div class="admin-top"><div class="topline"><h1>ADMIN DASHBOARD</h1><span class="demo-tag">DEMO ONLY</span></div><p>Bảng điều khiển minh họa · Dữ liệu giả lập trên trang</p></div>
    <div class="admin-nav"><button class="active" onclick="adminTab(this,'overview')">Tổng quan</button><button onclick="adminTab(this,'members')">Thành viên</button><button onclick="adminTab(this,'requests')">Yêu cầu demo</button></div>
    <div id="admin-overview">
      <div class="admin-grid"><div class="metric"><span>Thành viên mẫu</span><strong>128</strong></div><div class="metric"><span>Nhiệm vụ demo</span><strong>64</strong></div><div class="metric"><span>Yêu cầu demo</span><strong id="adminRequestCount">0</strong></div><div class="metric"><span>Giao dịch thật</span><strong>0</strong></div></div>
      <div class="admin-table"><h3>Hoạt động gần đây</h3><div class="item"><div><strong>Tài khoản DEMO-001</strong><small>Đăng nhập mô phỏng</small></div><span class="status">Mẫu</span></div><div class="item"><div><strong>Tài khoản DEMO-002</strong><small>Hoàn thành nhiệm vụ mẫu</small></div><span class="status">Mẫu</span></div></div>
    </div>
    <div id="admin-members" style="display:none"><div class="admin-table"><h3>Danh sách thành viên mẫu</h3><div class="item"><div><strong>DEMO-001 · Nguyễn An</strong><small>Cấp độ VIP 1</small></div><span class="status">Demo</span></div><div class="item"><div><strong>DEMO-002 · Trần Bình</strong><small>Cấp độ VIP 2</small></div><span class="status">Demo</span></div><div class="item"><div><strong>DEMO-003 · Lê Minh</strong><small>Cấp độ VIP 3</small></div><span class="status">Demo</span></div></div></div>
    <div id="admin-requests" style="display:none"><div class="admin-table"><h3>Yêu cầu do bạn tạo trên trình duyệt</h3><div id="adminRequestList"><p class="sub">Chưa có dữ liệu.</p></div></div></div>
    <div class="content"><button class="primary green-btn" onclick="showPage('home')">QUAY LẠI TRANG KHÁCH HÀNG</button><div class="notice" style="margin-top:13px">Admin này chỉ trình bày giao diện. Không có quyền quản lý người dùng thật, duyệt/rút tiền hoặc thay đổi số dư.</div></div>
  </section>

  <nav class="bottom" id="bottomNav" style="display:none">
    <button class="nav-btn active" data-page="home" onclick="showPage('home')"><span>⌂</span>TRANG CHỦ</button>
    <button class="nav-btn" data-page="history" onclick="showPage('history')"><span>▤</span>LỊCH SỬ</button>
    <button class="nav-btn" data-page="task" onclick="showPage('task')"><span>✓</span>NHIỆM VỤ</button>
    <button class="nav-btn" data-page="wallet" onclick="showPage('wallet')"><span>▣</span>VÍ DEMO</button>
    <button class="nav-btn" data-page="profile" onclick="showPage('profile')"><span>♙</span>CÁ NHÂN</button>
  </nav>
</div>
<script>
  // DỮ LIỆU MẪU - KHÔNG PHẢI GIAO DỊCH HOẶC LỢI NHUẬN THẬT
  const vipData = [
    {name:'VIP 1',price:'500.000',rate:'1% (mẫu)',orders:15},
    {name:'VIP 2',price:'7.500.000',rate:'2% (mẫu)',orders:20},
    {name:'VIP 3',price:'12.500.000',rate:'7% (mẫu)',orders:25},
    {name:'VIP 4',price:'Đang cập nhật',rate:'Đang cập nhật',orders:null},
    {name:'VIP 5',price:'Đang cập nhật',rate:'Đang cập nhật',orders:null},
    {name:'VIP 6',price:'Đang cập nhật',rate:'8% (mẫu)',orders:49}
  ];
  let demoRequests = [];
  let currentVip = 1;
  const money = n => Number(n).toLocaleString('vi-VN') + ' VNĐ';

  // XÁC THỰC DEMO: tài khoản lưu trên trình duyệt này, không phải hệ thống đăng nhập production.
  const DEMO_ACCOUNT_KEY = 'vipDemoAccountV1';
  const DEMO_SESSION_KEY = 'vipDemoSessionV1';
  const encoder = new TextEncoder();
  function switchAuth(mode){
    const isLogin = mode === 'login';
    document.getElementById('loginForm').style.display = isLogin ? 'block' : 'none';
    document.getElementById('registerForm').style.display = isLogin ? 'none' : 'block';
    document.getElementById('loginTab').classList.toggle('active',isLogin);
    document.getElementById('registerTab').classList.toggle('active',!isLogin);
    document.getElementById('authMessage').textContent = '';
  }
  async function deriveDemoHash(password,salt){
    const key = await crypto.subtle.importKey('raw',encoder.encode(password),'PBKDF2',false,['deriveBits']);
    const bits = await crypto.subtle.deriveBits({name:'PBKDF2',salt,iterations:150000,hash:'SHA-256'},key,256);
    return Array.from(new Uint8Array(bits)).map(x=>x.toString(16).padStart(2,'0')).join('');
  }
  function bytesToBase64(bytes){return btoa(String.fromCharCode(...bytes));}
  function base64ToBytes(value){return Uint8Array.from(atob(value),c=>c.charCodeAt(0));}
  async function registerDemo(event){
    event.preventDefault();
    const name=document.getElementById('registerName').value.trim();
    const email=document.getElementById('registerEmail').value.trim().toLowerCase();
    const password=document.getElementById('registerPassword').value;
    const confirm=document.getElementById('registerConfirm').value;
    const msg=document.getElementById('authMessage');
    if(name.length<2){msg.textContent='Tên hiển thị cần ít nhất 2 ký tự.';return;}
    if(password.length<8){msg.textContent='Mật khẩu cần ít nhất 8 ký tự.';return;}
    if(password!==confirm){msg.textContent='Mật khẩu xác nhận chưa khớp.';return;}
    if(!crypto?.subtle){msg.textContent='Trình duyệt không hỗ trợ chức năng mã hóa cần thiết. Hãy mở website qua HTTPS.';return;}
    try{
      if(localStorage.getItem(DEMO_ACCOUNT_KEY)){msg.textContent='Trình duyệt này đã có tài khoản demo. Hãy đăng nhập.';switchAuth('login');document.getElementById('loginEmail').value=email;return;}
      const salt=crypto.getRandomValues(new Uint8Array(16));
      const passwordHash=await deriveDemoHash(password,salt);
      localStorage.setItem(DEMO_ACCOUNT_KEY,JSON.stringify({name,email,salt:bytesToBase64(salt),passwordHash}));
      sessionStorage.setItem(DEMO_SESSION_KEY,'1');
      document.getElementById('profileName').textContent=name;
      document.getElementById('profileEmail').textContent=email+' · Cấp độ VIP 2 (minh họa)';
      document.getElementById('welcomeName').textContent='Xin chào, '+name;
      document.getElementById('registerForm').reset();
      document.getElementById('bottomNav').style.display='grid';
      showPage('home');
    }catch(error){msg.textContent='Không thể tạo tài khoản demo trên trình duyệt này.';}
  }
  async function loginDemo(event){
    event.preventDefault();
    const email=document.getElementById('loginEmail').value.trim().toLowerCase();
    const password=document.getElementById('loginPassword').value;
    const msg=document.getElementById('authMessage');
    const raw=localStorage.getItem(DEMO_ACCOUNT_KEY);
    if(!raw){msg.textContent='Chưa có tài khoản trên trình duyệt này. Hãy chọn Đăng ký.';return;}
    try{
      const account=JSON.parse(raw);
      const hash=await deriveDemoHash(password,base64ToBytes(account.salt));
      if(email!==account.email||hash!==account.passwordHash){msg.textContent='Email hoặc mật khẩu không chính xác.';return;}
      sessionStorage.setItem(DEMO_SESSION_KEY,'1');
      document.getElementById('profileName').textContent=account.name;
      document.getElementById('profileEmail').textContent=account.email+' · Cấp độ VIP 2 (minh họa)';
      document.getElementById('welcomeName').textContent='Xin chào, '+account.name;
      document.getElementById('loginForm').reset();
      document.getElementById('bottomNav').style.display='grid';
      showPage('home');
    }catch(error){msg.textContent='Không thể đăng nhập. Vui lòng thử lại.';}
  }
  function logoutDemo(){
    sessionStorage.removeItem(DEMO_SESSION_KEY);
    document.getElementById('bottomNav').style.display='none';
    switchAuth('login');
    showPage('auth');
  }
  function restoreDemoSession(){
    if(sessionStorage.getItem(DEMO_SESSION_KEY)==='1'){
      try{
        const account=JSON.parse(localStorage.getItem(DEMO_ACCOUNT_KEY)||'null');
        if(account){
          document.getElementById('profileName').textContent=account.name;
          document.getElementById('profileEmail').textContent=account.email+' · Cấp độ VIP 2 (minh họa)';
          document.getElementById('welcomeName').textContent='Xin chào, '+account.name;
          document.getElementById('bottomNav').style.display='grid';
          showPage('home');
        }
      }catch(error){sessionStorage.removeItem(DEMO_SESSION_KEY);}
    }
  }

  const vipList = document.getElementById('vipList');
  vipData.forEach((v,i)=>{
    const card=document.createElement('div');
    card.className='vip';
    card.innerHTML=`<div class="vip-icon">🏅</div><div class="vip-info"><h3>${v.name}</h3><p>Mức hiển thị: ${v.price}</p><p>Thưởng minh họa: ${v.rate}</p><p>${v.orders===null?'Số nhiệm vụ đang cập nhật':v.orders+' nhiệm vụ mẫu'}</p></div><button class="vip-action" type="button">Xem demo ›</button>`;
    card.addEventListener('click',()=>showTask(i+1));
    vipList.appendChild(card);
  });

  function showPage(id){
    document.querySelectorAll('.page').forEach(p=>p.classList.toggle('active',p.id===id));
    document.querySelectorAll('.nav-btn').forEach(b=>b.classList.toggle('active',b.dataset.page===id));
    document.getElementById('bottomNav').style.display=id==='admin'?'none':'grid';
    window.scrollTo({top:0,behavior:'smooth'});
  }
  function showTask(level){
    currentVip=level;
    const v=vipData[level-1];
    document.getElementById('taskTitle').textContent=v.name;
    document.getElementById('taskDescription').textContent='Thưởng minh họa: '+v.rate+' · '+(v.orders===null?'Nhiệm vụ đang cập nhật':v.orders+' nhiệm vụ mẫu trong ngày');
    document.getElementById('completed').textContent='00';
    document.getElementById('total').textContent=v.orders??'—';
    document.getElementById('pending').textContent=v.orders??'—';
    document.getElementById('orderCount').textContent=v.orders??'—';
    document.getElementById('taskMessage').textContent='';
    showPage('task');
  }
  function demoMessage(message){
    const target=document.getElementById('taskMessage');
    target.textContent=message;
    if(!document.getElementById('task').classList.contains('active')) alert(message);
  }
  const amount=document.getElementById('amount');
  const presets=document.getElementById('presets');
  [100000,200000,300000,500000,1000000,3000000].forEach(value=>{
    const b=document.createElement('button');
    b.type='button';b.textContent=value.toLocaleString('vi-VN');
    b.addEventListener('click',()=>{
      amount.value=value.toLocaleString('vi-VN');
      presets.querySelectorAll('button').forEach(x=>x.classList.remove('selected'));
      b.classList.add('selected');
    });
    presets.appendChild(b);
  });
  amount.addEventListener('input',()=>{
    const digits=amount.value.replace(/\D/g,'');
    amount.value=digits?Number(digits).toLocaleString('vi-VN'):'';
    presets.querySelectorAll('button').forEach(x=>x.classList.remove('selected'));
  });
  function createDemoRequest(){
    const value=Number(amount.value.replace(/\D/g,''));
    const msg=document.getElementById('walletMessage');
    if(!Number.isSafeInteger(value)||value<=0){msg.textContent='Vui lòng nhập số tiền mẫu hợp lệ.';return;}
    const request={id:'DEMO-'+String(demoRequests.length+1).padStart(3,'0'),amount:value,time:new Date().toLocaleString('vi-VN'),status:'Chỉ là dữ liệu demo'};
    demoRequests.unshift(request);
    msg.textContent='Đã thêm yêu cầu mô phỏng vào lịch sử trên trình duyệt. Không có khoản tiền nào được chuyển.';
    amount.value='';
    presets.querySelectorAll('button').forEach(x=>x.classList.remove('selected'));
    renderHistory();
  }
  function renderHistory(){
    const markup=demoRequests.length?demoRequests.map(r=>`<div class="item"><div><strong>${r.id}</strong><small>${r.time}</small><small>${r.status}</small></div><div style="font-weight:700;font-size:12px">${money(r.amount)}</div></div>`).join(''):'<p class="sub">Chưa có yêu cầu demo nào.</p>';
    document.getElementById('historyList').innerHTML=markup;
    document.getElementById('adminRequestList').innerHTML=markup;
    document.getElementById('adminRequestCount').textContent=demoRequests.length;
  }
  function adminTab(button,tab){
    document.querySelectorAll('.admin-nav button').forEach(b=>b.classList.remove('active'));
    button.classList.add('active');
    ['overview','members','requests'].forEach(name=>document.getElementById('admin-'+name).style.display=name===tab?'block':'none');
  }
  renderHistory();
  restoreDemoSession();
</script>
</body>
</html>

<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#2439a5">
  <title>Demo thành viên VIP</title>
  <style>
    :root{--blue:#293dbb;--green:#118b39;--orange:#f07816;--bg:#f5f6fb;--text:#202435;--muted:#778095;--card:#fff;--line:#e8eaf1;--shadow:0 8px 24px rgba(31,43,90,.08)}
    *{box-sizing:border-box}
    body{margin:0;background:var(--bg);color:var(--text);font-family:Arial,Helvetica,sans-serif}
    button,input,select{font:inherit}
    button{cursor:pointer}
    .app{max-width:480px;min-height:100vh;margin:0 auto;background:#fff;position:relative;padding-bottom:86px;box-shadow:0 0 35px #19224a12}
    .page{display:none;min-height:100vh;padding-bottom:95px;background:#f8f9fd}
    .page.active{display:block}
    .top{
      position:relative;
      isolation:isolate;
      overflow:hidden;
      padding:20px 17px 25px;
      color:#fff;
      background:#202f8e;
      border-radius:0 0 24px 24px;
    }
    .top-slideshow{
      position:absolute;
      inset:0;
      z-index:-1;
      overflow:hidden;
      border-radius:inherit;
      pointer-events:none;
    }
    .top-slide{
      position:absolute;
      inset:-8%;
      opacity:0;
      background-position:center;
      background-size:cover;
      background-repeat:no-repeat;
      animation:vipSlideFade 30s infinite, vipSlidePan 12s ease-in-out infinite alternate;
      will-change:opacity,transform;
    }
    .top-slide:nth-child(1){
      background-image:linear-gradient(rgba(15,30,100,.52),rgba(15,30,100,.52)),url("global-shipping__002.png");
      animation-delay:0s,0s;
    }
    .top-slide:nth-child(2){
      background-image:linear-gradient(rgba(15,30,100,.52),rgba(15,30,100,.52)),url("ecommerce-6.webp");
      animation-delay:-6s,0s;
    }
    .top-slide:nth-child(3){
      background-image:linear-gradient(rgba(15,30,100,.52),rgba(15,30,100,.52)),url("hình ảnh (1).jfif");
      animation-delay:-12s,0s;
    }
    .top-slide:nth-child(4){
      background-image:linear-gradient(rgba(15,30,100,.52),rgba(15,30,100,.52)),url("hình ảnh (2).jfif");
      animation-delay:-18s,0s;
    }
    .top-slide:nth-child(5){
      background-image:linear-gradient(rgba(15,30,100,.52),rgba(15,30,100,.52)),url("images.jfif");
      animation-delay:-24s,0s;
    }
    @keyframes vipSlideFade{
      0%,16%{opacity:1}
      20%,96%{opacity:0}
      100%{opacity:1}
    }
    @keyframes vipSlidePan{
      from{transform:translateX(-2%) scale(1.08)}
      to{transform:translateX(2%) scale(1.08)}
    }
    @media(prefers-reduced-motion:reduce){
      .top-slide{animation:none;opacity:0}
      .top-slide:first-child{opacity:1}
    }
    .topline{display:flex;align-items:center;justify-content:space-between;gap:12px}
    .brand{font-size:18px;font-weight:800;letter-spacing:.4px}
    .demo-tag{font-size:10px;background:#ffffff25;border:1px solid #ffffff55;padding:6px 9px;border-radius:30px}
    .welcome{margin-top:25px;font-size:14px;opacity:.9}
    .balance{font-size:28px;font-weight:800;margin-top:7px}
    .quick{display:grid;grid-template-columns:repeat(4,1fr);gap:9px;margin-top:22px}
    .quick button{border:0;border-radius:14px;background:#ffffffed;color:#25378f;padding:12px 3px 10px;font-size:12px;font-weight:700;min-height:79px}
    .quick .ico{display:block;font-size:25px;margin-bottom:7px}
    .content{padding:20px 15px}
    .section-title{font-size:18px;font-weight:800;margin:2px 0 5px}
    .sub{color:var(--muted);font-size:12px;line-height:1.5;margin:0 0 17px}
    .notice{background:#fff7e8;border:1px solid #ffe1ac;color:#8c5912;border-radius:12px;padding:11px 12px;font-size:12px;line-height:1.5;margin-bottom:17px}
    .vip-list{display:grid;gap:12px}
    .vip{border-radius:17px;color:white;padding:17px;min-height:125px;display:flex;align-items:center;gap:12px;position:relative;box-shadow:var(--shadow)}
    .vip:nth-child(1){background:linear-gradient(120deg,#617bc2,#2b407f)}
    .vip:nth-child(2){background:linear-gradient(120deg,#888dd4,#5d62a6)}
    .vip:nth-child(3){background:linear-gradient(120deg,#ff8c39,#df4e12)}
    .vip:nth-child(4){background:linear-gradient(120deg,#25aaa0,#087a73)}
    .vip:nth-child(5){background:linear-gradient(120deg,#a76ad6,#663a9a)}
    .vip:nth-child(6){background:linear-gradient(120deg,#d6a43d,#95610b)}
    .vip-icon{font-size:43px;width:58px;text-align:center;flex:none}
    .vip-info{min-width:0;padding-right:55px}
    .vip-info h3{font-size:18px;font-weight:700;margin:0 0 8px}
    .vip-info p{font-size:12px;margin:4px 0;line-height:1.4;opacity:.96}
    .vip-action{position:absolute;right:13px;top:15px;background:#ffffff24;border:1px solid #ffffff66;color:#fff;border-radius:20px;padding:7px 9px;font-size:11px}
    .header{padding:17px 18px;background:var(--green);color:white;font-weight:800;font-size:17px;display:flex;gap:12px;align-items:center}
    .back{border:0;background:transparent;color:white;font-size:25px;padding:0 4px}
    .panel{margin:16px;background:#fff;border-radius:17px;padding:18px;box-shadow:var(--shadow)}
    .wallet-amount{font-size:27px;color:#e04436;font-weight:800;margin-top:7px}
    .muted{color:var(--muted);font-size:12px}
    .field-label{display:block;font-size:13px;font-weight:700;margin:18px 0 8px}
    input,select{width:100%;border:1px solid #dce0e9;border-radius:10px;padding:13px;background:#fff;outline:none}
    input:focus,select:focus{border-color:#6478dc;box-shadow:0 0 0 3px #6478dc18}
    .amount-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:9px;margin-top:11px}
    .amount-grid button{background:#fff;border:1px solid #dce0e9;border-radius:9px;padding:12px;font-weight:700;color:#3f4b6b}
    .amount-grid button.selected{border:2px solid var(--orange);color:var(--orange);padding:11px}
    .primary{width:100%;border:0;background:linear-gradient(90deg,#f7a43d,#e56a12);color:white;border-radius:11px;padding:14px;font-weight:800;margin-top:20px}
    .green-btn{background:var(--green)}
    .message{font-size:12px;color:#a65b10;line-height:1.5;margin-top:12px;min-height:16px}
    .task-hero{margin:16px;border-radius:18px;padding:23px 20px;color:#fff;background:linear-gradient(135deg,#65b76b,#078c3a);box-shadow:var(--shadow)}
    .task-hero h1{font-size:31px;margin:0 0 10px}
    .task-hero p{font-size:13px;line-height:1.5;margin:0}
    .stats{display:grid;grid-template-columns:repeat(3,1fr);gap:7px;text-align:center;margin-top:36px}
    .stats strong{display:block;font-size:26px;margin-bottom:6px}
    .stats span{font-size:11px;line-height:1.4}
    .details{display:grid;grid-template-columns:1fr 1fr;gap:14px 10px;margin:0 16px;background:white;border-radius:15px;padding:17px;box-shadow:var(--shadow)}
    .details strong{display:block;font-size:17px;margin-bottom:5px}
    .details span{font-size:11px;color:var(--muted)}
    .item{padding:15px 0;border-bottom:1px solid var(--line);display:flex;justify-content:space-between;gap:10px;align-items:center}
    .item:last-child{border-bottom:0}
    .item strong{font-size:13px}.item small{display:block;color:var(--muted);font-size:11px;margin-top:5px}
    .status{font-size:10px;border-radius:20px;background:#e9f7ee;color:#168145;padding:6px 9px;white-space:nowrap}
    .profile-head{background:linear-gradient(120deg,#3567b3,#16458f);padding:25px 18px;color:white}
    .profile-head strong{font-size:24px}.profile-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:10px;margin:15px}
    .profile-link{border:0;text-align:left;background:#fff;border-radius:12px;padding:17px 13px;box-shadow:var(--shadow);font-weight:700;color:#34416a;font-size:13px}
    .profile-link span{display:block;font-size:22px;margin-bottom:9px}
    .bottom{position:fixed;bottom:0;left:50%;transform:translateX(-50%);width:100%;max-width:480px;height:76px;background:#118b39;display:grid;grid-template-columns:repeat(5,1fr);align-items:center;color:white;z-index:10;box-shadow:0 -5px 18px #00000012}
    .nav-btn{border:0;background:none;color:#e4f5e8;font-size:10px;font-weight:700;height:100%;display:flex;flex-direction:column;justify-content:center;align-items:center;gap:5px}
    .nav-btn span{font-size:23px}.nav-btn.active{color:#fff;background:#ffffff18}
    .admin-top{background:#171e36;color:#fff;padding:22px 18px}
    .admin-top h1{font-size:21px;margin:0 0 5px}.admin-top p{font-size:12px;color:#c5cbe0;margin:0}
    .admin-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:15px}
    .metric{background:#fff;border-radius:14px;padding:16px;box-shadow:var(--shadow)}
    .metric span{font-size:11px;color:var(--muted)}.metric strong{display:block;font-size:23px;margin-top:8px}
    .admin-table{margin:15px;background:white;border-radius:14px;padding:15px;box-shadow:var(--shadow);overflow:hidden}
    .admin-table h3{font-size:15px;margin:0 0 8px}
    .admin-table .item{font-size:12px}
    .admin-nav{display:flex;gap:8px;padding:14px 15px 0;flex-wrap:wrap}
    .admin-nav button{border:1px solid #dce0e9;border-radius:20px;background:#fff;padding:8px 12px;font-size:11px}
    .admin-nav button.active{background:#273aa2;color:#fff;border-color:#273aa2}
    .footer-note{text-align:center;color:#9aa1b2;font-size:10px;padding:18px}
    @media(min-width:700px){body{padding:22px 0}.app{border-radius:22px;overflow:hidden;min-height:calc(100vh - 44px)}.bottom{bottom:22px;border-radius:0 0 22px 22px}}
  </style>
</head>
<body>
<div class="app">
  <!-- TRANG CHỦ -->
  <section class="page active" id="home">
    <div class="top">
      <div class="top-slideshow" aria-hidden="true">
        <div class="top-slide"></div>
        <div class="top-slide"></div>
        <div class="top-slide"></div>
        <div class="top-slide"></div>
        <div class="top-slide"></div>
      </div>
      <div class="topline"><div class="brand">◆ MEMBER CENTER</div><div class="demo-tag">BẢN DEMO</div></div>
      <div class="welcome">Xin chào, thành viên</div>
      <div class="balance" id="homeBalance">0 VNĐ</div>
      <div class="quick">
        <button onclick="showPage('wallet')"><span class="ico">💳</span>Ví demo</button>
        <button onclick="showPage('wallet')"><span class="ico">➕</span>Tạo yêu cầu</button>
        <button onclick="showPage('history')"><span class="ico">📋</span>Lịch sử</button>
        <button onclick="showPage('profile')"><span class="ico">👤</span>Cá nhân</button>
      </div>
    </div>
    <div class="content">
      <div class="notice"><strong>Chế độ minh họa:</strong> Các cấp thành viên, số tiền và phần thưởng dưới đây chỉ là dữ liệu mẫu. Không nạp tiền hoặc chuyển tiền vào website này.</div>
      <div class="section-title">Các cấp thành viên</div>
      <p class="sub">Chọn một thẻ để xem màn hình nhiệm vụ mô phỏng.</p>
      <div class="vip-list" id="vipList"></div>
      <div class="footer-note">Website giao diện demo · Không có giao dịch thật</div>
    </div>
  </section>

  <!-- NHIỆM VỤ -->
  <section class="page" id="task">
    <div class="header"><button class="back" onclick="showPage('home')">‹</button>NHIỆM VỤ THÀNH VIÊN</div>
    <div class="panel"><div class="muted">Quỹ tài khoản (dữ liệu mẫu)</div><div class="wallet-amount" id="taskBalance">0 VNĐ</div></div>
    <div class="task-hero">
      <h1 id="taskTitle">VIP 1</h1>
      <p id="taskDescription">Phần thưởng mô phỏng · Nhiệm vụ mẫu trong ngày</p>
      <div class="stats"><div><strong id="completed">00</strong><span>Hoàn tất<br>trong ngày</span></div><div><strong id="total">15</strong><span>Tổng nhiệm vụ</span></div><div><strong id="pending">15</strong><span>Còn lại</span></div></div>
    </div>
    <div class="details"><div><strong>0 VNĐ</strong><span>Thưởng demo</span></div><div><strong>0 VNĐ</strong><span>Khoản tạm giữ demo</span></div><div><strong id="orderCount">15</strong><span>Số nhiệm vụ</span></div><div><strong>0 VNĐ</strong><span>Số dư demo</span></div></div>
    <div class="content"><button class="primary green-btn" onclick="demoMessage('Đây chỉ là màn hình nhiệm vụ minh họa. Chưa có hệ thống đơn hàng thật.')">XEM NHIỆM VỤ DEMO</button><div class="message" id="taskMessage"></div></div>
  </section>

  <!-- VÍ DEMO -->
  <section class="page" id="wallet">
    <div class="header"><button class="back" onclick="showPage('home')">‹</button>THÔNG TIN VÍ DEMO</div>
    <div class="panel"><div class="muted">SỐ DƯ MẪU</div><div class="wallet-amount" id="walletBalance">0 VNĐ</div><p class="sub" style="margin:8px 0 0">Số dư chỉ để minh họa giao diện, không đại diện tiền thật.</p></div>
    <div class="panel">
      <div class="section-title">Tạo yêu cầu mô phỏng</div>
      <label class="field-label" for="amount">Số tiền hiển thị (VNĐ)</label>
      <input id="amount" inputmode="numeric" placeholder="Nhập số tiền mẫu">
      <div class="amount-grid" id="presets"></div>
      <button class="primary" onclick="createDemoRequest()">TẠO YÊU CẦU DEMO</button>
      <div class="message" id="walletMessage"></div>
      <div class="notice" style="margin:14px 0 0">Không nhập số tài khoản, mật khẩu, mã OTP hoặc thông tin thẻ. Nút này chỉ thêm một dòng dữ liệu demo vào lịch sử trên trình duyệt.</div>
    </div>
  </section>

  <!-- LỊCH SỬ -->
  <section class="page" id="history">
    <div class="header"><button class="back" onclick="showPage('home')">‹</button>LỊCH SỬ DEMO</div>
    <div class="panel"><div class="section-title">Yêu cầu gần đây</div><div id="historyList"><p class="sub">Chưa có yêu cầu demo nào.</p></div></div>
  </section>

  <!-- CÁ NHÂN -->
  <section class="page" id="profile">
    <div class="profile-head"><div class="muted" style="color:#d8e2ff">TÀI KHOẢN DEMO</div><strong>Thành viên mẫu</strong><p style="font-size:12px;margin-bottom:0">Cấp độ hiện tại: VIP 2 (minh họa)</p></div>
    <div class="profile-grid">
      <button class="profile-link" onclick="showPage('wallet')"><span>💳</span>Ví demo</button>
      <button class="profile-link" onclick="showPage('history')"><span>🧾</span>Lịch sử demo</button>
      <button class="profile-link" onclick="demoMessage('Đây là mục thông tin minh họa, chưa kết nối dữ liệu cá nhân.')"><span>👤</span>Thông tin tài khoản</button>
      <button class="profile-link" onclick="demoMessage('Mã giới thiệu mẫu: DEMO-0001')"><span>🔑</span>Mã giới thiệu demo</button>
      <button class="profile-link" onclick="showPage('admin')"><span>🛠️</span>Khu vực quản trị demo</button>
      <button class="profile-link" onclick="demoMessage('Đây là bản demo độc lập, chưa có hỗ trợ trực tuyến.')"><span>☎️</span>Trợ giúp</button>
    </div>
    <div class="content"><div class="notice">Không có đăng nhập thật, không thu thập thông tin định danh và không kết nối ngân hàng.</div></div>
  </section>

  <!-- QUẢN TRỊ DEMO -->
  <section class="page" id="admin">
    <div class="admin-top"><div class="topline"><h1>ADMIN DASHBOARD</h1><span class="demo-tag">DEMO ONLY</span></div><p>Bảng điều khiển minh họa · Dữ liệu giả lập trên trang</p></div>
    <div class="admin-nav"><button class="active" onclick="adminTab(this,'overview')">Tổng quan</button><button onclick="adminTab(this,'members')">Thành viên</button><button onclick="adminTab(this,'requests')">Yêu cầu demo</button></div>
    <div id="admin-overview">
      <div class="admin-grid"><div class="metric"><span>Thành viên mẫu</span><strong>128</strong></div><div class="metric"><span>Nhiệm vụ demo</span><strong>64</strong></div><div class="metric"><span>Yêu cầu demo</span><strong id="adminRequestCount">0</strong></div><div class="metric"><span>Giao dịch thật</span><strong>0</strong></div></div>
      <div class="admin-table"><h3>Hoạt động gần đây</h3><div class="item"><div><strong>Tài khoản DEMO-001</strong><small>Đăng nhập mô phỏng</small></div><span class="status">Mẫu</span></div><div class="item"><div><strong>Tài khoản DEMO-002</strong><small>Hoàn thành nhiệm vụ mẫu</small></div><span class="status">Mẫu</span></div></div>
    </div>
    <div id="admin-members" style="display:none"><div class="admin-table"><h3>Danh sách thành viên mẫu</h3><div class="item"><div><strong>DEMO-001 · Nguyễn An</strong><small>Cấp độ VIP 1</small></div><span class="status">Demo</span></div><div class="item"><div><strong>DEMO-002 · Trần Bình</strong><small>Cấp độ VIP 2</small></div><span class="status">Demo</span></div><div class="item"><div><strong>DEMO-003 · Lê Minh</strong><small>Cấp độ VIP 3</small></div><span class="status">Demo</span></div></div></div>
    <div id="admin-requests" style="display:none"><div class="admin-table"><h3>Yêu cầu do bạn tạo trên trình duyệt</h3><div id="adminRequestList"><p class="sub">Chưa có dữ liệu.</p></div></div></div>
    <div class="content"><button class="primary green-btn" onclick="showPage('home')">QUAY LẠI TRANG KHÁCH HÀNG</button><div class="notice" style="margin-top:13px">Admin này chỉ trình bày giao diện. Không có quyền quản lý người dùng thật, duyệt/rút tiền hoặc thay đổi số dư.</div></div>
  </section>

  <nav class="bottom" id="bottomNav">
    <button class="nav-btn active" data-page="home" onclick="showPage('home')"><span>⌂</span>TRANG CHỦ</button>
    <button class="nav-btn" data-page="history" onclick="showPage('history')"><span>▤</span>LỊCH SỬ</button>
    <button class="nav-btn" data-page="task" onclick="showPage('task')"><span>✓</span>NHIỆM VỤ</button>
    <button class="nav-btn" data-page="wallet" onclick="showPage('wallet')"><span>▣</span>VÍ DEMO</button>
    <button class="nav-btn" data-page="profile" onclick="showPage('profile')"><span>♙</span>CÁ NHÂN</button>
  </nav>
</div>
<script>
  // DỮ LIỆU MẪU - KHÔNG PHẢI GIAO DỊCH HOẶC LỢI NHUẬN THẬT
  const vipData = [
    {name:'VIP 1',price:'500.000',rate:'1% (mẫu)',orders:15},
    {name:'VIP 2',price:'7.500.000',rate:'2% (mẫu)',orders:20},
    {name:'VIP 3',price:'12.500.000',rate:'7% (mẫu)',orders:25},
    {name:'VIP 4',price:'Đang cập nhật',rate:'Đang cập nhật',orders:null},
    {name:'VIP 5',price:'Đang cập nhật',rate:'Đang cập nhật',orders:null},
    {name:'VIP 6',price:'Đang cập nhật',rate:'8% (mẫu)',orders:49}
  ];
  let demoRequests = [];
  let currentVip = 1;
  const money = n => Number(n).toLocaleString('vi-VN') + ' VNĐ';

  const vipList = document.getElementById('vipList');
  vipData.forEach((v,i)=>{
    const card=document.createElement('div');
    card.className='vip';
    card.innerHTML=`<div class="vip-icon">🏅</div><div class="vip-info"><h3>${v.name}</h3><p>Mức hiển thị: ${v.price}</p><p>Thưởng minh họa: ${v.rate}</p><p>${v.orders===null?'Số nhiệm vụ đang cập nhật':v.orders+' nhiệm vụ mẫu'}</p></div><button class="vip-action" type="button">Xem demo ›</button>`;
    card.addEventListener('click',()=>showTask(i+1));
    vipList.appendChild(card);
  });

  function showPage(id){
    document.querySelectorAll('.page').forEach(p=>p.classList.toggle('active',p.id===id));
    document.querySelectorAll('.nav-btn').forEach(b=>b.classList.toggle('active',b.dataset.page===id));
    document.getElementById('bottomNav').style.display=id==='admin'?'none':'grid';
    window.scrollTo({top:0,behavior:'smooth'});
  }
  function showTask(level){
    currentVip=level;
    const v=vipData[level-1];
    document.getElementById('taskTitle').textContent=v.name;
    document.getElementById('taskDescription').textContent='Thưởng minh họa: '+v.rate+' · '+(v.orders===null?'Nhiệm vụ đang cập nhật':v.orders+' nhiệm vụ mẫu trong ngày');
    document.getElementById('completed').textContent='00';
    document.getElementById('total').textContent=v.orders??'—';
    document.getElementById('pending').textContent=v.orders??'—';
    document.getElementById('orderCount').textContent=v.orders??'—';
    document.getElementById('taskMessage').textContent='';
    showPage('task');
  }
  function demoMessage(message){
    const target=document.getElementById('taskMessage');
    target.textContent=message;
    if(!document.getElementById('task').classList.contains('active')) alert(message);
  }
  const amount=document.getElementById('amount');
  const presets=document.getElementById('presets');
  [100000,200000,300000,500000,1000000,3000000].forEach(value=>{
    const b=document.createElement('button');
    b.type='button';b.textContent=value.toLocaleString('vi-VN');
    b.addEventListener('click',()=>{
      amount.value=value.toLocaleString('vi-VN');
      presets.querySelectorAll('button').forEach(x=>x.classList.remove('selected'));
      b.classList.add('selected');
    });
    presets.appendChild(b);
  });
  amount.addEventListener('input',()=>{
    const digits=amount.value.replace(/\D/g,'');
    amount.value=digits?Number(digits).toLocaleString('vi-VN'):'';
    presets.querySelectorAll('button').forEach(x=>x.classList.remove('selected'));
  });
  function createDemoRequest(){
    const value=Number(amount.value.replace(/\D/g,''));
    const msg=document.getElementById('walletMessage');
    if(!Number.isSafeInteger(value)||value<=0){msg.textContent='Vui lòng nhập số tiền mẫu hợp lệ.';return;}
    const request={id:'DEMO-'+String(demoRequests.length+1).padStart(3,'0'),amount:value,time:new Date().toLocaleString('vi-VN'),status:'Chỉ là dữ liệu demo'};
    demoRequests.unshift(request);
    msg.textContent='Đã thêm yêu cầu mô phỏng vào lịch sử trên trình duyệt. Không có khoản tiền nào được chuyển.';
    amount.value='';
    presets.querySelectorAll('button').forEach(x=>x.classList.remove('selected'));
    renderHistory();
  }
  function renderHistory(){
    const markup=demoRequests.length?demoRequests.map(r=>`<div class="item"><div><strong>${r.id}</strong><small>${r.time}</small><small>${r.status}</small></div><div style="font-weight:700;font-size:12px">${money(r.amount)}</div></div>`).join(''):'<p class="sub">Chưa có yêu cầu demo nào.</p>';
    document.getElementById('historyList').innerHTML=markup;
    document.getElementById('adminRequestList').innerHTML=markup;
    document.getElementById('adminRequestCount').textContent=demoRequests.length;
  }
  function adminTab(button,tab){
    document.querySelectorAll('.admin-nav button').forEach(b=>b.classList.remove('active'));
    button.classList.add('active');
    ['overview','members','requests'].forEach(name=>document.getElementById('admin-'+name).style.display=name===tab?'block':'none');
  }
  renderHistory();
</script>
</body>
</html>
BỔ SUNG 2 CHỨC NĂNG: BẮT ĐẦU SĂN ĐƠN + XÁC NHẬN GỬI ĐƠN
=========================================================
Bản này chỉ chạy DEMO trên trình duyệt: dùng đơn mẫu, không gửi dữ liệu ra website khác,
không trừ tiền và không thực hiện thanh toán.

CÁCH CHÈN
1. Trong <style>, thêm MỤC A trước </style>.
2. Trong <!-- NHIỆM VỤ -->, thay dòng nút XEM NHIỆM VỤ DEMO hiện tại bằng MỤC B.
3. Trong <script>, dán MỤC C ngay sau hàm showTask(level){...}.
4. Lưu file và tải lại trang bằng Ctrl + F5.

MỤC A — CSS
------------
.order-box{margin:16px;background:#fff;border-radius:15px;padding:16px;box-shadow:var(--shadow)}
.order-info{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin:12px 0}
.order-info div{background:#f5f7fc;border-radius:10px;padding:11px}
.order-info small{display:block;color:var(--muted);font-size:11px;margin-bottom:5px}
.order-info strong{font-size:14px;overflow-wrap:anywhere}
.order-actions{display:grid;grid-template-columns:1fr 1fr;gap:9px}
.order-actions button{border:0;border-radius:10px;padding:13px 8px;font-weight:800}
.order-start{background:#118b39;color:#fff}
.order-stop{background:#eef0f6;color:#3d4660}
.order-send{width:100%;border:0;border-radius:10px;padding:14px;background:#e56a12;color:#fff;font-weight:800;margin-top:12px}
.order-send:disabled{opacity:.5}
.order-status{font-size:12px;padding:10px;border-radius:9px;background:#f0f3fa;color:#48536d;margin-top:10px}
.order-history{margin-top:12px;font-size:12px;line-height:1.7;color:#59647c;overflow-wrap:anywhere}

MỤC B — HTML thay cho nút XEM NHIỆM VỤ DEMO
-------------------------------------------
<div class="order-box">
  <div class="section-title">Săn đơn hàng</div>
  <p class="sub">Đơn hàng minh họa để thử chức năng. Không có giao dịch thật.</p>
  <div class="order-info">
    <div><small>Mã đơn</small><strong id="huntOrderId">Chưa có đơn</strong></div>
    <div><small>Giá trị đơn</small><strong id="huntOrderPrice">—</strong></div>
    <div><small>Tên đơn</small><strong id="huntOrderName">Chưa tìm thấy</strong></div>
    <div><small>Trạng thái</small><strong id="huntOrderState">Đang chờ</strong></div>
  </div>
  <div class="order-actions">
    <button class="order-start" id="startHuntBtn" type="button" onclick="startHunting()">BẮT ĐẦU SĂN ĐƠN</button>
    <button class="order-stop" type="button" onclick="stopHunting()">DỪNG SĂN ĐƠN</button>
  </div>
  <button class="order-send" id="confirmSendBtn" type="button" onclick="confirmSendDemo()" disabled>XÁC NHẬN GỬI ĐƠN</button>
  <div class="order-status" id="huntMessage" role="status" aria-live="polite">Nhấn “BẮT ĐẦU SĂN ĐƠN” để tìm đơn mẫu.</div>
  <div class="order-history" id="huntHistory">Chưa có lịch sử gửi đơn.</div>
</div>
<div class="message" id="taskMessage"></div>

MỤC C — JAVASCRIPT
------------------
const demoOrderPool = [
  {id:'DEMO-DH001',name:'Đơn hàng mẫu A',price:12500000},
  {id:'DEMO-DH002',name:'Đơn hàng mẫu B',price:7500000},
  {id:'DEMO-DH003',name:'Đơn hàng mẫu C',price:500000}
];
let huntIndex = 0;
let currentHuntOrder = null;
let huntLog = [];

function updateHuntView(){
  const order = currentHuntOrder;
  document.getElementById('huntOrderId').textContent = order ? order.id : 'Chưa có đơn';
  document.getElementById('huntOrderName').textContent = order ? order.name : 'Chưa tìm thấy';
  document.getElementById('huntOrderPrice').textContent = order
    ? Number(order.price).toLocaleString('vi-VN') + ' VNĐ' : '—';
  document.getElementById('huntOrderState').textContent = order ? order.status : 'Đang chờ';
  document.getElementById('confirmSendBtn').disabled =
    !order || order.status !== 'Chờ xác nhận';
}

function startHunting(){
  const next = demoOrderPool[huntIndex % demoOrderPool.length];
  huntIndex++;
  currentHuntOrder = {...next,status:'Chờ xác nhận'};
  document.getElementById('huntMessage').textContent =
    'Đã tìm thấy đơn mẫu. Hãy kiểm tra mã đơn và giá trị trước khi xác nhận.';
  updateHuntView();
}

function stopHunting(){
  document.getElementById('huntMessage').textContent =
    'Đã dừng tìm đơn. Không có đơn nào được gửi.';
}

function confirmSendDemo(){
  if(!currentHuntOrder || currentHuntOrder.status !== 'Chờ xác nhận'){
    alert('Chưa có đơn hợp lệ đang chờ xác nhận.');
    return;
  }
  const order = currentHuntOrder;
  const question =
    'XÁC NHẬN GỬI ĐƠN DEMO?\\n\\n' +
    'Mã đơn: ' + order.id + '\\n' +
    'Tên đơn: ' + order.name + '\\n' +
    'Giá trị hiển thị: ' + Number(order.price).toLocaleString('vi-VN') +
    ' VNĐ\\n\\nĐây chỉ là thao tác mô phỏng, không gửi dữ liệu ra website khác.';
  if(!window.confirm(question)) return;

  order.status = 'Đã gửi (DEMO)';
  huntLog.unshift(new Date().toLocaleString('vi-VN') + ' — ' + order.id + ' — Đã gửi (DEMO)');
  document.getElementById('huntMessage').textContent =
    'Hoàn tất thao tác demo. Không có tiền hoặc dữ liệu nào được chuyển.';
  document.getElementById('huntHistory').textContent = huntLog.join(' | ');
  updateHuntView();
}# Automatically run the correct version of helm every time

This script will read the version of the Helm server you are running. It will then download a new version of `helm` if needed and run your command with new `helm`. I named it `h` since most everyone appears to alias `helm` to `h` anyway.

![So Simple](https://media.giphy.com/media/l4pTosVr0iHCJ11hm/giphy.gif)

## Getting Started

Download the file to somewhere in your path. Any time you would call `helm ...`, call `h ...` instead.

`curl -OL https://raw.githubusercontent.com/jakepearson/h/master/h && chmod +x h`
