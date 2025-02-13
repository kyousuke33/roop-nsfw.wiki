<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📖 HƯỚNG DẪN CÀI ĐẶT VÀ SỬ DỤNG</h1>
<h2>🚀 Giới thiệu</h2>
<p>ROOP Ultimate là một công cụ AI mạnh mẽ giúp thay thế khuôn mặt trong video và hình ảnh một cách nhanh chóng. Bạn chỉ cần một ảnh nguồn của khuôn mặt mong muốn, không cần dataset hay huấn luyện!</p>
<hr>
<h2>🛠 Cài đặt ROOP</h2>
<h3>1️⃣ <strong>Cài đặt nhanh trên Google Colab</strong></h3>
<h4>🔹 <strong>Bước 1</strong>: Mở Colab và chạy lệnh sau để thiết lập môi trường:</h4>
<pre><code class="language-bash">!git clone https://github.com/kyousuke33/roop-nsfw.git
%cd roop-nsfw
!pip install -r requirements.txt
</code></pre>
<h4>🔹 <strong>Bước 2</strong>: Chạy ROOP bằng lệnh</h4>
<pre><code class="language-bash">python run.py -s face.jpg -t input.mp4 -o output.mp4 --frame-processor face_swapper --keep-fps
</code></pre>
<hr>
<h3>2️⃣ <strong>Cài đặt trên máy tính cá nhân (Windows/Linux/MacOS)</strong></h3>
<h4>🔹 <strong>Bước 1</strong>: Clone dự án từ GitHub:</h4>
<pre><code class="language-bash">git clone https://github.com/kyousuke33/roop-nsfw.git
cd roop-nsfw
</code></pre>
<h4>🔹 <strong>Bước 2</strong>: Cài đặt thư viện cần thiết:</h4>
<pre><code class="language-bash">pip install -r requirements.txt
</code></pre>
<h4>🔹 <strong>Bước 3</strong>: Chạy chương trình:</h4>
<pre><code class="language-bash">python run.py -s face.jpg -t input.mp4 -o output.mp4 --frame-processor face_swapper --keep-fps
</code></pre>
<hr>
<h2>⚙️ Tham số quan trọng</h2>

Tham số | Chức năng
-- | --
-s, --source | Chọn ảnh khuôn mặt để thay thế (JPG, PNG).
-t, --target | Chọn ảnh hoặc video đầu vào.
-o, --output | Chọn file hoặc thư mục đầu ra.
--frame-processor | Bộ xử lý frame (face_swapper, face_enhancer).
--keep-fps | Giữ nguyên FPS của video đầu vào.
--keep-frames | Lưu các frame tạm thời để debug.
--many-faces | Xử lý tất cả khuôn mặt trong ảnh/video.
--resume-frame | (Mới) Tiếp tục từ frame đã xử lý trước khi bị gián đoạn.
--output-video-encoder | Bộ mã hóa video (libx264, libx265, h264_nvenc).
--execution-provider | Chạy trên CPU hoặc CUDA (nếu có GPU).
--execution-threads | Số luồng CPU/GPU sử dụng.


<hr>
<h2>📜 Giấy Phép &amp; Điều Khoản</h2>
<ul>
<li><strong>ROOP Ultimate</strong> sử dụng nhiều thư viện và mô hình AI khác nhau.</li>
<li>Một số thành phần có giấy phép riêng, vui lòng kiểm tra trước khi sử dụng.</li>
</ul>
<hr>
<h2>💬 Liên Hệ &amp; Góp Ý</h2>
<p>Nếu bạn có bất kỳ câu hỏi hoặc góp ý nào, hãy mở Issue trên GitHub hoặc tham gia cộng đồng để cùng phát triển! 🚀</p>
<p>🌟 <strong>Đừng quên Star ⭐ repo để giúp dự án phát triển hơn!</strong></p></body></html><!--EndFragment-->
</body>
</html>