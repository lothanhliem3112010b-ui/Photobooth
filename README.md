<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Photobooth 8/3 - 10A1</title>
    <style>
        :root {
            --pink-light: #ffc0cb;
            --pink-dark: #ff69b4;
            --white: #ffffff;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #ffe4e1;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 20px;
            color: #d81b60;
        }

        h1 { margin-bottom: 10px; }

        #container {
            position: relative;
            width: 100%;
            max-width: 500px;
            border: 10px solid var(--white);
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 10px 20px rgba(0,0,0,0.1);
        }

        video {
            width: 100%;
            display: block;
            transform: scaleX(-1); /* Mirror effect */
        }

        #countdown {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            font-size: 80px;
            font-weight: bold;
            color: var(--white);
            text-shadow: 2px 2px 10px rgba(0,0,0,0.5);
            display: none;
        }

        .controls {
            margin-top: 20px;
            display: flex;
            gap: 10px;
        }

        button {
            padding: 12px 25px;
            font-size: 16px;
            cursor: pointer;
            border: none;
            border-radius: 25px;
            background-color: var(--pink-dark);
            color: white;
            transition: 0.3s;
            font-weight: bold;
        }

        button:hover { background-color: #c2185b; }
        button:disabled { background-color: #ccc; cursor: not-allowed; }

        /* Canvas ẩn dùng để xử lý ảnh */
        canvas { display: none; }

        #result-preview {
            margin-top: 20px;
            width: 200px; /* Nhỏ gọn để xem trước */
            border: 5px solid white;
            display: none;
        }
    </style>
</head>
<body>

    <h1>🌸 Happy Women's Day 8/3 🌸</h1>
    <h3 style="margin-top: 0;">Lớp 10A1</h3>

    <div id="container">
        <video id="webcam" autoplay playsinline></video>
        <div id="countdown">3</div>
    </div>

    <div class="controls">
        <button id="snap">Bắt đầu chụp (4 ảnh)</button>
        <button id="download" style="display: none; background-color: #4CAF50;">Tải ảnh photobooth</button>
    </div>

    <img id="result-preview" alt="Preview">

    <canvas id="canvas"></canvas>

    <script>
        const video = document.getElementById('webcam');
        const canvas = document.getElementById('canvas');
        const snapBtn = document.getElementById('snap');
        const downloadBtn = document.getElementById('download');
        const countdownDisplay = document.getElementById('countdown');
        const preview = document.getElementById('result-preview');
        
        let capturedImages = [];
        const ctx = canvas.getContext('2d');

        // Mở camera
        async function setupCamera() {
            try {
                const stream = await navigator.mediaDevices.getUserMedia({ video: true, audio: false });
                video.srcObject = stream;
            } catch (err) {
                alert("Không thể truy cập camera. Vui lòng cho phép quyền truy cập!");
            }
        }

        setupCamera();

        snapBtn.addEventListener('click', async () => {
            capturedImages = [];
            snapBtn.disabled = true;
            downloadBtn.style.display = 'none';
            preview.style.display = 'none';

            for (let i = 0; i < 4; i++) {
                await startCountdown(3);
                captureImage();
            }

            drawPhotobooth();
            snapBtn.disabled = false;
            downloadBtn.style.display = 'inline-block';
        });

        function startCountdown(seconds) {
            return new Promise((resolve) => {
                let counter = seconds;
                countdownDisplay.style.display = 'block';
                countdownDisplay.innerText = counter;

                let interval = setInterval(() => {
                    counter--;
                    if (counter > 0) {
                        countdownDisplay.innerText = counter;
                    } else {
                        clearInterval(interval);
                        countdownDisplay.style.display = 'none';
                        resolve();
                    }
                }, 1000);
            });
        }

        function captureImage() {
            // Thiết lập kích thước canvas tạm thời cho 1 tấm ảnh
            canvas.width = video.videoWidth;
            canvas.height = video.videoHeight;
            
            // Vẽ ảnh từ video (lật gương)
            ctx.translate(canvas.width, 0);
            ctx.scale(-1, 1);
            ctx.drawImage(video, 0, 0, canvas.width, canvas.height);
            
            capturedImages.push(canvas.toDataURL('image/png'));
        }

        function drawPhotobooth() {
            const imgWidth = 600; 
            const imgHeight = 450;
            const padding = 40;
            const gap = 20;
            const footerHeight = 120;

            // Tính toán kích thước khung dọc
            canvas.width = imgWidth + (padding * 2);
            canvas.height = (imgHeight * 4) + (gap * 3) + (padding * 2) + footerHeight;

            // Vẽ nền hồng
            ctx.fillStyle = "#ffc0cb"; // Màu hồng nền photobooth
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            // Vẽ 4 ảnh
            capturedImages.forEach((src, index) => {
                const img = new Image();
                img.src = src;
                img.onload = () => {
                    const yPos = padding + (index * (imgHeight + gap));
                    ctx.drawImage(img, padding, yPos, imgWidth, imgHeight);

                    // Nếu là ảnh cuối, vẽ chữ
                    if (index === 3) {
                        drawText();
                    }
                };
            });
        }

        function drawText() {
            ctx.fillStyle = "#d81b60";
            ctx.textAlign = "center";
            
            // Vẽ chữ 8/3
            ctx.font = "bold 50px Arial";
            ctx.fillText("Happy Women's Day 8/3", canvas.width / 2, canvas.height - 70);
            
            // Vẽ chữ 10A1
            ctx.font = "italic 40px Arial";
            ctx.fillText("Lớp 10A1 - Forever Love", canvas.width / 2, canvas.height - 25);

            // Hiển thị preview
            preview.src = canvas.toDataURL('image/png');
            preview.style.display = 'block';
        }

        downloadBtn.addEventListener('click', () => {
            const link = document.createElement('a');
            link.download = 'photobooth-10A1-8-3.png';
            link.href = canvas.toDataURL();
            link.click();
        });
    </script>
</body>
</html>
