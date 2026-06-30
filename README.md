<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>白桃流光 ⋆˚✿˖° 𐙚 - bạch đào lưu quang</title>
    <style>
        /* CSS phong cách Pastel dễ thương, bong bóng giống trang mẫu */
        :root {
            --bg-color: #fff5f5;
            --main-pink: #ffb7b7;
            --text-color: #5d4037;
            --card-bg: #ffffff;
        }
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            margin: 0;
            padding: 0;
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        .container {
            width: 100%;
            max-width: 800px;
            padding: 20px;
            box-sizing: border-box;
        }
        /* Header & Avatar */
        .header {
            text-align: center;
            background: var(--card-bg);
            padding: 30px;
            border-radius: 25px;
            box-shadow: 0 8px 20px rgba(255, 183, 183, 0.3);
            margin-bottom: 25px;
            border: 2px dashed var(--main-pink);
        }
        .avatar {
            width: 100px;
            height: 100px;
            border-radius: 50%;
            border: 4px solid var(--main-pink);
            background: #ffe3e3;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            font-size: 40px;
        }
        .nav-buttons {
            display: flex;
            justify-content: center;
            gap: 10px;
            margin-top: 15px;
        }
        .btn {
            background-color: var(--main-pink);
            color: white;
            border: none;
            padding: 8px 15px;
            border-radius: 20px;
            cursor: pointer;
            font-weight: bold;
            transition: 0.3s;
        }
        .btn:hover {
            transform: scale(1.05);
            background-color: #ff9e9e;
        }
        /* Bộ lọc truyện */
        .filter-bar {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
            background: var(--card-bg);
            padding: 10px 20px;
            border-radius: 15px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.05);
        }
        .filter-btn {
            background: none;
            border: none;
            color: var(--text-color);
            cursor: pointer;
            padding: 5px 10px;
            font-weight: bold;
        }
        .filter-btn.active {
            color: #ff6b6b;
            border-bottom: 2px solid #ff6b6b;
        }
        /* Danh sách truyện Grid */
        .story-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
            gap: 20px;
            width: 100%;
        }
        .story-card {
            background: var(--card-bg);
            border-radius: 20px;
            padding: 15px;
            text-align: center;
            box-shadow: 0 6px 15px rgba(0,0,0,0.05);
            transition: 0.3s;
            border: 1px solid #ffe3e3;
            text-decoration: none;
            color: inherit;
        }
        .story-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(255, 183, 183, 0.4);
        }
        .story-icon {
            font-size: 35px;
            margin-bottom: 10px;
        }
        .story-title {
            font-weight: bold;
            font-size: 1.1em;
            margin-bottom: 5px;
        }
        .story-chap {
            font-size: 0.85em;
            color: #888;
            background: #fff0f0;
            padding: 3px 10px;
            border-radius: 10px;
            display: inline-block;
        }
        .status-tag {
            font-size: 0.75em;
            color: white;
            background: #ff6b6b;
            padding: 2px 8px;
            border-radius: 5px;
            margin-left: 5px;
        }
        /* Khung bình luận giống mẫu */
        .comment-section {
            background: var(--card-bg);
            border-radius: 25px;
            padding: 25px;
            box-shadow: 0 8px 20px rgba(0,0,0,0.05);
            margin-top: 30px;
            border: 1px solid #ffe3e3;
        }
        .comment-input, .name-input {
            width: 100%;
            border: 2px solid #ffe3e3;
            border-radius: 12px;
            padding: 10px;
            box-sizing: border-box;
            margin-bottom: 10px;
            outline: none;
        }
        .name-input { max-width: 200px; }
        .comment-input { height: 80px; resize: none; }
        .stickers, .avatars {
            margin-bottom: 10px;
            display: flex;
            gap: 5px;
            flex-wrap: wrap;
        }
        .sticker, .avatar-opt {
            cursor: pointer;
            font-size: 20px;
            padding: 3px;
            border-radius: 5px;
            transition: 0.2s;
        }
        .sticker:hover, .avatar-opt:hover { background: #ffe3e3; }
        .comment-list {
            margin-top: 20px;
            border-top: 1px dashed #ffe3e3;
            padding-top: 15px;
        }
        .comment-item {
            display: flex;
            gap: 10px;
            margin-bottom: 15px;
            background: #fffafb;
            padding: 10px;
            border-radius: 12px;
        }
        /* Cửa sổ Popup Đăng Nhập */
        .modal {
            display: none;
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.4);
            justify-content: center;
            align-items: center;
            z-index: 999;
        }
        .modal-content {
            background: white;
            padding: 30px;
            border-radius: 20px;
            width: 90%;
            max-width: 350px;
            text-align: center;
            position: relative;
        }
        .close-btn {
            position: absolute;
            top: 10px; right: 15px;
            font-size: 20px; cursor: pointer;
        }
        footer {
            margin-top: 40px; margin-bottom: 20px; color: #aaa; font-size: 0.85em;
        }
    </style>
</head>
<body>

<div class="container">
    <!-- KHU VỰC HEADER -->
    <div class="header">
        <div class="avatar">🌸</div>
        <h2>白桃流光 ⋆˚✿˖° 𐙚</h2>
        <p style="margin: 5px 0; font-style: italic;">bạch đào lưu quang</p>
        <p style="font-size: 0.9em; color: #9e7a7a;">Vườn đào ươm trồng theo sở thích cá nhân 🍑</p>
        
        <div class="nav-buttons">
            <button class="btn" onclick="openModal('loginModal')">Đăng Nhập ✕</button>
            <button class="btn" onclick="alert('Tính năng quản trị riêng của chủ vườn!')">Bảng Quản Trị 🍑</button>
        </div>
    </div>

    <!-- THANH LỌC TRUYỆN -->
    <div class="filter-bar">
        <button class="filter-btn active" onclick="filterStories('all')">Tất cả</button>
        <button class="filter-btn" onclick="filterStories('ongoing')">Đặt gạch 🧱</button>
        <button class="filter-btn" onclick="filterStories('completed')">Hoàn thành 🎉</button>
    </div>

    <!-- DANH SÁCH TRUYỆN (Thay đổi link href="tên-file.html" tương ứng) -->
    <div class="story-grid" id="storyGrid">
        <a href="gio-mua-dem-qua.html" class="story-card" data-status="completed">
            <div class="story-icon">🍑</div>
            <div class="story-title">Gió Mưa Đêm Qua</div>
            <span class="story-chap">Chương 40 - hết</span>
            <span class="status-tag" style="background:#4caf50;">Hoàn</span>
        </a>

        <a href="ban-doi-dinh-menh.html" class="story-card" data-status="completed">
            <div class="story-icon">🍑</div>
            <div class="story-title">Bạn Đời Định Mệnh</div>
            <span class="story-chap">Chương 28 - hết</span>
            <span class="status-tag" style="background:#4caf50;">Hoàn</span>
        </a>

        <a href="chu-chu-dang-thuong.html" class="story-card" data-status="ongoing">
            <div class="story-icon">🧱</div>
            <div class="story-title">Chu Chu Không Đáng Thương</div>
            <span class="story-chap">Chương 19...</span>
            <span class="status-tag" style="background:#ff9800;">Đang ra</span>
        </a>
    </div>

    <!-- KHU VỰC BÌNH LUẬN -->
    <div class="comment-section">
        <h3>💬 Góc Thảo Luận & Góp Ý</h3>
        <input type="text" id="commenterName" class="name-input" placeholder="Tên của bạn...">
        
        <div class="avatars">
            <span>Chọn icon đại diện:</span>
            <span class="avatar-opt" onclick="setAvatar('🐱')">🐱</span>
            <span class="avatar-opt" onclick="setAvatar('🐰')">🐰</span>
            <span class="avatar-opt" onclick="setAvatar('🦊')">🦊</span>
            <span class="avatar-opt" onclick="setAvatar('🍑')">🍑</span>
        </div>

        <textarea id="commentContent" class="comment-input" placeholder="Viết bình luận của bạn tại đây..."></textarea>
        
        <div class="stickers">
            <span>Chèn nhãn dán nhanh:</span>
            <span class="sticker" onclick="insertSticker('🍑')">🍑</span>
            <span class="sticker" onclick="insertSticker('🌸')">🌸</span>
            <span class="sticker" onclick="insertSticker('✨')">✨</span>
            <span class="sticker" onclick="insertSticker('(｡♥‿♥｡)')">(｡♥‿♥｡)</span>
            <span class="sticker" onclick="insertSticker('₍ᐢ. ̫ .ᐢ₎')">₍ᐢ. ̫ .ᐢ₎</span>
        </div>

        <button class="btn" style="width: 100%; margin-top: 5px;" onclick="addComment()">Gửi bình luận 🍑</button>

        <div class="comment-list" id="commentList">
            <!-- Bình luận mẫu -->
            <div class="comment-item">
                <div style="font-size: 24px;">🐱</div>
                <div>
                    <strong style="color:#ff6b6b">Khách hái đào ẩn danh</strong>
                    <div style="margin-top:4px;">Truyện của nhà mình edit mượt lắm luôn ạ 🌸🍑</div>
                </div>
            </div>
        </div>
    </div>
</div>

<!-- POPUP ĐĂNG NHẬP -->
<div class="modal" id="loginModal">
    <div class="modal-content">
        <span class="close-btn" onclick="closeModal('loginModal')">✕</span>
        <h3>Vào vườn đào hái quả 🍑</h3>
        <input type="email" class="name-input" placeholder="Địa chỉ Gmail..." style="max-width:100%;"><br>
        <input type="password" class="name-input" placeholder="Mật khẩu..." style="max-width:100%;"><br>
        <button class="btn" style="width:100%; margin-top:100" onclick="alert('Đăng nhập thành công!')">Đăng Nhập Vườn Đào</button>
    </div>
</div>

<footer>白桃流光 phong cách thiết kế giống mẫu © 2026</footer>

<!-- JAVASCRIPT XỬ LÝ LOGIC TRANG -->
<script>
    // Bộ lọc hiển thị truyện
    function filterStories(status) {
        let cards = document.querySelectorAll('.story-card');
        let buttons = document.querySelectorAll('.filter-btn');
        
        buttons.forEach(btn => btn.classList.remove('active'));
        event.target.classList.add('active');

        cards.forEach(card => {
            if (status === 'all' || card.getAttribute('data-status') === status) {
                card.style.display = 'block';
            } else {
                card.style.display = 'none';
            }
        });
    }

    // Đóng mở Popup Đăng Nhập
    function openModal(id) { document.getElementById(id).style.display = 'flex'; }
    function closeModal(id) { document.getElementById(id).style.display = 'none'; }

    // Xử lý sticker và avatar bình luận
    let selectedAvatar = '🍑';
    function setAvatar(emoji) {
        selectedAvatar = emoji;
        alert('Đã chọn icon đại diện: ' + emoji);
    }
    function insertSticker(sticker) {
        document.getElementById('commentContent').value += sticker;
    }

    // Thêm bình luận động (Lưu tạm thời trên trình duyệt)
    function addComment() {
        let name = document.getElementById('commenterName').value || 'Khách hái đào';
        let content = document.getElementById('commentContent').value;
        if(!content) return alert('Vui lòng nhập nội dung!');

        let list = document.getElementById('commentList');
        let item = document.createElement('div');
        item.className = 'comment-item';
        item.innerHTML = `
            <div style="font-size: 24px;">${selectedAvatar}</div>
            <div>
                <strong style="color:#ff6b6b">${name}</strong>
                <div style="margin-top:4px;">${content}</div>
            </div>
        `;
        list.insertBefore(item, list.firstChild);
        document.getElementById('commentContent').value = '';
    }
</script>
</body>
</html>
