<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HS Generator ML Ultra - Zain Developer</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&family=Orbitron:wght@500;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #7c3aed;
            --primary-dark: #5b21b6;
            --secondary: #06b6d4;
            --dark: #0f172a;
            --darker: #020617;
            --light: #f8fafc;
            --glass: rgba(255, 255, 255, 0.05);
            --glass-border: rgba(255, 255, 255, 0.1);
            --neon-glow: 0 0 15px rgba(124, 58, 237, 0.5);
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            font-family: 'Poppins', sans-serif;
            background: radial-gradient(circle at top, #1e1b4b 0%, var(--darker) 100%);
            color: var(--light);
            min-height: 100vh;
            padding: 20px;
        }

        .container { max-width: 900px; margin: 0 auto; }

        header { text-align: center; margin-bottom: 40px; }
        .logo-text { font-family: 'Orbitron', sans-serif; font-size: 2rem; background: linear-gradient(to right, #a78bfa, #22d3ee); -webkit-background-clip: text; color: transparent; }

        .glass-card {
            background: var(--glass);
            backdrop-filter: blur(12px);
            border: 1px solid var(--glass-border);
            border-radius: 24px;
            padding: 30px;
            box-shadow: 0 20px 50px rgba(0,0,0,0.3);
        }

        .input-section { margin-bottom: 25px; }
        label { display: block; margin-bottom: 8px; font-size: 0.9rem; color: #94a3b8; }
        input[type="text"] {
            width: 100%; padding: 12px; background: rgba(0,0,0,0.3); border: 1px solid var(--glass-border);
            border-radius: 12px; color: white; outline: none; transition: 0.3s;
        }
        input[type="text"]:focus { border-color: var(--primary); box-shadow: var(--neon-glow); }

        .upload-area {
            border: 2px dashed rgba(124, 58, 237, 0.4); border-radius: 16px;
            padding: 40px; text-align: center; cursor: pointer; transition: 0.3s; position: relative;
        }
        .upload-area:hover { background: rgba(124, 58, 237, 0.05); border-color: var(--primary); }
        
        #imagePreview { max-width: 100%; border-radius: 12px; display: none; margin-top: 20px; }

        .controls { display: grid; grid-template-columns: 1fr 1fr; gap: 15px; margin-top: 25px; }
        .btn {
            padding: 14px; border-radius: 12px; border: none; font-weight: 600; cursor: pointer;
            display: flex; align-items: center; justify-content: center; gap: 8px; transition: 0.3s;
        }
        .btn-primary { background: linear-gradient(135deg, var(--primary), var(--primary-dark)); color: white; }
        .btn-secondary { background: rgba(255,255,255,0.1); color: white; }
        .btn:hover:not(:disabled) { transform: translateY(-3px); filter: brightness(1.2); }
        .btn:disabled { opacity: 0.5; cursor: not-allowed; }

        #resultSection { display: none; margin-top: 30px; text-align: center; }
        .result-img { width: 100%; border-radius: 16px; border: 2px solid var(--primary); box-shadow: var(--neon-glow); }

        .notification {
            position: fixed; top: 20px; right: 20px; padding: 15px 25px; border-radius: 10px;
            background: var(--primary); color: white; transform: translateX(200%); transition: 0.5s; z-index: 1000;
        }
        .notification.show { transform: translateX(0); }
    </style>
</head>
<body>

<div id="notification" class="notification">Berhasil!</div>

<div class="container">
    <header>
        <h1 class="logo-text">HS GENERATOR ML</h1>
        <p style="color: #94a3b8;">Create Professional Hero Showcase in Seconds</p>
    </header>

    <main class="glass-card">
        <div class="input-section">
            <label><i class="fas fa-user"></i> NAMA IN-GAME (IGN)</label>
            <input type="text" id="ignInput" placeholder="Contoh: Zain PRO">
        </div>

        <div class="upload-area" id="dropZone">
            <i class="fas fa-cloud-upload-alt" style="font-size: 3rem; color: var(--primary); margin-bottom: 15px;"></i>
            <p>Klik atau Seret Screenshot Ke Sini</p>
            <input type="file" id="fileInput" accept="image/*" style="position:absolute; width:100%; height:100%; opacity:0; cursor:pointer;">
            <img id="imagePreview" alt="Preview">
        </div>

        <div class="controls">
            <button class="btn btn-primary" id="generateBtn" disabled><i class="fas fa-magic"></i> GENERATE HD</button>
            <button class="btn btn-secondary" id="resetBtn"><i class="fas fa-redo"></i> RESET</button>
        </div>

        <div id="resultSection">
            <h3 style="margin: 20px 0;"><i class="fas fa-check-circle"></i> HASIL SHOWCASE</h3>
            <canvas id="mainCanvas" style="display: none;"></canvas>
            <img id="finalImg" class="result-img">
            <div class="controls">
                <button class="btn btn-primary" id="downloadBtn"><i class="fas fa-download"></i> DOWNLOAD</button>
                <button class="btn btn-secondary" id="shareBtn"><i class="fas fa-share-alt"></i> SHARE</button>
            </div>
        </div>
    </main>

    <footer style="text-align:center; margin-top:40px; color:#64748b; font-size:0.8rem;">
        &copy; 2024 HS Generator ML - Developed by Zain Developer
    </footer>
</div>



<script>
    const ignInput = document.getElementById('ignInput');
    const fileInput = document.getElementById('fileInput');
    const imagePreview = document.getElementById('imagePreview');
    const generateBtn = document.getElementById('generateBtn');
    const resultSection = document.getElementById('resultSection');
    const canvas = document.getElementById('mainCanvas');
    const finalImg = document.getElementById('finalImg');
    const notification = document.getElementById('notification');

    let originalImage = null;

    // Handle File Select
    fileInput.addEventListener('change', function(e) {
        const file = e.target.files[0];
        if (file) {
            const reader = new FileReader();
            reader.onload = function(event) {
                originalImage = new Image();
                originalImage.src = event.target.result;
                originalImage.onload = () => {
                    imagePreview.src = event.target.result;
                    imagePreview.style.display = 'block';
                    generateBtn.disabled = false;
                }
            }
            reader.readAsDataURL(file);
        }
    });

    // Generate Process
    generateBtn.addEventListener('click', () => {
        const ctx = canvas.getContext('2d');
        const ign = ignInput.value.toUpperCase() || 'PLAYER';
        
        // Set Resolution
        canvas.width = 1280;
        canvas.height = 720;

        // 1. Draw Original Image with HD Filter
        ctx.filter = 'saturate(1.3) contrast(1.1) brightness(1.05)';
        ctx.drawImage(originalImage, 0, 0, canvas.width, canvas.height);
        ctx.filter = 'none';

        // 2. Add Vignette
        const grad = ctx.createRadialGradient(canvas.width/2, canvas.height/2, 0, canvas.width/2, canvas.height/2, canvas.width);
        grad.addColorStop(0, 'transparent');
        grad.addColorStop(1, 'rgba(0,0,0,0.7)');
        ctx.fillStyle = grad;
        ctx.fillRect(0,0, canvas.width, canvas.height);

        // 3. Add Custom Badge
        ctx.fillStyle = 'rgba(124, 58, 237, 0.85)';
        ctx.beginPath();
        ctx.roundRect(50, 50, 350, 80, 15);
        ctx.fill();

        ctx.fillStyle = 'white';
        ctx.font = 'bold 32px Poppins';
        ctx.fillText(ign, 75, 95);
        ctx.font = '16px Poppins';
        ctx.fillStyle = 'rgba(255,255,255,0.7)';
        ctx.fillText('HS SHOWCASE • ZAIN DEVELOPER', 75, 118);

        // 4. Final Watermark
        ctx.font = '14px Orbitron';
        ctx.fillStyle = 'rgba(255,255,255,0.3)';
        ctx.textAlign = 'right';
        ctx.fillText('GENERATED BY ZAIN DEVELOPER', canvas.width - 30, canvas.height - 30);

        // Show Result
        const dataUrl = canvas.toDataURL('image/jpeg', 0.9);
        finalImg.src = dataUrl;
        resultSection.style.display = 'block';
        resultSection.scrollIntoView({behavior: 'smooth'});
        showNotify("HS Berhasil di-Generate!");
    });

    // Download
    document.getElementById('downloadBtn').addEventListener('click', () => {
        const link = document.createElement('a');
        link.download = `HS-Zain-${Date.now()}.jpg`;
        link.href = finalImg.src;
        link.click();
    });

    // Share
    document.getElementById('shareBtn').addEventListener('click', async () => {
        const blob = await (await fetch(finalImg.src)).blob();
        const file = new File([blob], 'hs-zain.jpg', {type: 'image/jpeg'});
        if (navigator.share) {
            navigator.share({ files: [file], title: 'My HS Showcase' });
        } else {
            showNotify("Browser tidak mendukung share. Gunakan Download.");
        }
    });

    function showNotify(msg) {
        notification.textContent = msg;
        notification.classList.add('show');
        setTimeout(() => notification.classList.remove('show'), 3000);
    }

    document.getElementById('resetBtn').addEventListener('click', () => location.reload());
</script>
</body>
</html>


