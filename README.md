[新建文本文档.html](https://github.com/user-attachments/files/24263332/default.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>管理员可控抽奖转盘</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Microsoft YaHei', sans-serif;
        }

        body {
            background-color: #f5f5f5;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 20px;
        }

        .container {
            max-width: 700px;
            width: 100%;
            background: white;
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            margin-bottom: 20px;
        }

        h1 {
            text-align: center;
            color: #333;
            margin-bottom: 20px;
        }

        /* 管理员验证区域 */
        .admin-auth {
            text-align: center;
            margin-bottom: 20px;
            padding: 15px;
            border: 1px solid #eee;
            border-radius: 10px;
        }

        .admin-auth input {
            padding: 8px 12px;
            border: 1px solid #ddd;
            border-radius: 5px;
            margin-right: 10px;
            width: 200px;
        }

        /* 编辑区域样式 */
        .edit-section {
            margin-bottom: 30px;
            padding: 20px;
            border: 1px solid #eee;
            border-radius: 10px;
            display: none; /* 默认隐藏编辑区 */
        }

        .edit-section.show {
            display: block; /* 管理员验证通过后显示 */
        }

        .edit-section h2 {
            color: #444;
            margin-bottom: 15px;
            font-size: 18px;
        }

        .item-editor {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin-bottom: 15px;
            justify-content: center;
        }

        .item-input {
            flex: 1;
            min-width: 100px;
            padding: 8px 12px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 14px;
        }

        .admin-actions {
            display: flex;
            gap: 10px;
            justify-content: center;
            margin-top: 10px;
        }

        .btn {
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 14px;
            transition: all 0.3s;
        }

        .btn-primary {
            background-color: #007bff;
            color: white;
        }

        .btn-primary:hover {
            background-color: #0056b3;
        }

        .btn-danger {
            background-color: #dc3545;
            color: white;
        }

        .btn-danger:hover {
            background-color: #c82333;
        }

        .btn-disabled {
            background-color: #6c757d;
            color: white;
            cursor: not-allowed;
        }

        /* 转盘区域样式 */
        .wheel-section {
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .wheel-container {
            position: relative;
            width: 400px;
            height: 400px;
            margin-bottom: 20px;
        }

        .wheel {
            width: 100%;
            height: 100%;
            border-radius: 50%;
            position: relative;
            overflow: hidden;
            border: 8px solid #fff;
            box-shadow: 0 0 20px rgba(0,0,0,0.2);
            transition: transform 5s cubic-bezier(0.2, 0.8, 0.2, 1);
        }

        .wheel-item {
            position: absolute;
            width: 50%;
            height: 50%;
            transform-origin: bottom right;
            display: flex;
            justify-content: center;
            align-items: center;
            font-weight: bold;
            font-size: 16px;
            color: white;
            clip-path: polygon(0 0, 100% 0, 100% 100%);
        }

        .wheel-pointer {
            position: absolute;
            top: -10px;
            left: 50%;
            transform: translateX(-50%);
            width: 0;
            height: 0;
            border-left: 20px solid transparent;
            border-right: 20px solid transparent;
            border-bottom: 40px solid #ff4757;
            z-index: 10;
            pointer-events: none;
        }

        #result {
            font-size: 20px;
            font-weight: bold;
            color: #ff4757;
            margin-top: 10px;
            min-height: 30px;
            text-align: center;
        }

        .auth-tip, .reset-tip {
            color: #ff4757;
            font-size: 14px;
            margin-top: 5px;
            display: none;
            text-align: center;
        }

        .reset-tip.success {
            color: #28a745;
        }

        /* 响应式适配 */
        @media (max-width: 450px) {
            .wheel-container {
                width: 300px;
                height: 300px;
            }
            
            .wheel-item {
                font-size: 14px;
            }

            .item-editor, .admin-actions {
                flex-direction: column;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>管理员可控抽奖转盘</h1>
        
        <!-- 管理员验证区域 -->
        <div class="admin-auth">
            <h3>管理员编辑验证</h3>
            <input type="password" id="adminPwd" placeholder="请输入管理员密码">
            <button class="btn btn-primary" id="authBtn">验证身份</button>
            <div class="auth-tip" id="authTip">密码错误，请重试！</div>
        </div>

        <!-- 编辑区域 (默认隐藏) -->
        <div class="edit-section" id="editSection">
            <h2>编辑转盘内容（5项）</h2>
            <div class="item-editor">
                <input type="text" class="item-input" placeholder="奖品1" value="一等奖">
                <input type="text" class="item-input" placeholder="奖品2" value="二等奖">
                <input type="text" class="item-input" placeholder="奖品3" value="三等奖">
                <input type="text" class="item-input" placeholder="奖品4" value="四等奖">
                <input type="text" class="item-input" placeholder="奖品5" value="谢谢参与">
            </div>
            <div class="admin-actions">
                <button class="btn btn-primary" id="updateWheel">更新转盘内容</button>
                <button class="btn btn-danger" id="resetWheel">重置抽奖状态</button>
            </div>
            <div class="reset-tip" id="resetTip">重置成功！所有用户可重新抽奖</div>
        </div>

        <!-- 转盘区域 -->
        <div class="wheel-section">
            <div class="wheel-container">
                <div class="wheel-pointer"></div>
                <div class="wheel" id="wheel"></div>
            </div>
            <button class="btn btn-primary" id="startWheel">开始抽奖</button>
            <div id="result"></div>
        </div>
    </div>

    <script>
        // 全局变量
        const wheel = document.getElementById('wheel');
        const startBtn = document.getElementById('startWheel');
        const updateBtn = document.getElementById('updateWheel');
        const resetBtn = document.getElementById('resetWheel');
        const resultText = document.getElementById('result');
        const itemInputs = document.querySelectorAll('.item-input');
        const authBtn = document.getElementById('authBtn');
        const adminPwdInput = document.getElementById('adminPwd');
        const editSection = document.getElementById('editSection');
        const authTip = document.getElementById('authTip');
        const resetTip = document.getElementById('resetTip');
        
        // 管理员密码（可自行修改）
        const ADMIN_PASSWORD = 'admin123';
        // 默认奖品列表（5项）
        let prizes = ['一等奖', '二等奖', '三等奖', '四等奖', '谢谢参与'];
        // 颜色列表（5种对应5个扇区）
        const colors = ['#FF6B6B', '#4ECDC4', '#45B7D1', '#96CEB4', '#FFEAA7'];
        // 检查是否已抽奖
        let hasDrawn = localStorage.getItem('hasDrawn') === 'true';

        // 初始化
        window.onload = function() {
            // 检查是否已抽奖，禁用按钮
            updateDrawState();
            renderWheel();
        };

        // 更新抽奖状态显示
        function updateDrawState() {
            if (hasDrawn) {
                startBtn.disabled = true;
                startBtn.classList.replace('btn-primary', 'btn-disabled');
                resultText.textContent = '你已经抽过奖了，每人只能抽一次哦！';
            } else {
                startBtn.disabled = false;
                startBtn.classList.replace('btn-disabled', 'btn-primary');
                resultText.textContent = '';
            }
        }

        // 管理员身份验证
        authBtn.addEventListener('click', function() {
            const inputPwd = adminPwdInput.value.trim();
            if (inputPwd === ADMIN_PASSWORD) {
                // 验证通过，显示编辑区
                editSection.classList.add('show');
                authTip.style.display = 'none';
                adminPwdInput.disabled = true;
                authBtn.disabled = true;
                authBtn.classList.replace('btn-primary', 'btn-disabled');
            } else {
                // 密码错误，显示提示
                authTip.style.display = 'block';
                // 3秒后隐藏提示
                setTimeout(() => {
                    authTip.style.display = 'none';
                }, 3000);
            }
        });

        // 渲染转盘
        function renderWheel() {
            // 清空转盘
            wheel.innerHTML = '';
            // 过滤空值
            const validPrizes = prizes.filter(prize => prize.trim() !== '');
            // 确保至少有1个有效奖品
            if (validPrizes.length === 0) {
                validPrizes.push('默认奖品');
            }
            const sliceAngle = 360 / validPrizes.length;

            // 创建转盘扇区
            validPrizes.forEach((prize, index) => {
                const item = document.createElement('div');
                item.className = 'wheel-item';
                item.style.backgroundColor = colors[index % colors.length];
                item.style.transform = `rotate(${index * sliceAngle}deg)`;
                // 旋转文字使其正向显示
                item.innerHTML = `<div style="transform: rotate(${sliceAngle/2}deg) translate(-20%, -10%); width: 80px; text-align: center;">${prize}</div>`;
                wheel.appendChild(item);
            });
        }

        // 更新转盘内容
        updateBtn.addEventListener('click', function() {
            // 获取5个输入框的值
            prizes = Array.from(itemInputs).map(input => input.value.trim());
            // 重新渲染转盘
            renderWheel();
            resultText.textContent = '转盘内容已更新！';
            // 2秒后清空提示
            setTimeout(() => {
                resultText.textContent = '';
            }, 2000);
        });

        // 重置抽奖状态（管理员专属）
        resetBtn.addEventListener('click', function() {
            // 确认重置
            if (confirm('确定要重置所有用户的抽奖状态吗？重置后所有人可重新抽奖！')) {
                // 清除本地存储的抽奖记录
                localStorage.removeItem('hasDrawn');
                hasDrawn = false;
                // 更新页面状态
                updateDrawState();
                // 显示重置成功提示
                resetTip.style.display = 'block';
                resetTip.classList.add('success');
                // 3秒后隐藏提示
                setTimeout(() => {
                    resetTip.style.display = 'none';
                    resetTip.classList.remove('success');
                }, 3000);
            }
        });

        // 抽奖逻辑
        startBtn.addEventListener('click', function() {
            if (hasDrawn) return;

            // 禁用按钮
            startBtn.disabled = true;
            startBtn.classList.replace('btn-primary', 'btn-disabled');
            
            // 过滤有效奖品
            const validPrizes = prizes.filter(prize => prize.trim() !== '');
            if (validPrizes.length === 0) {
                resultText.textContent = '转盘内容未配置，请联系管理员！';
                startBtn.disabled = false;
                startBtn.classList.replace('btn-disabled', 'btn-primary');
                return;
            }

            // 随机生成旋转角度 (多转几圈 + 随机角度)
            const randomAngle = 360 * 10 + Math.floor(Math.random() * 360);
            wheel.style.transform = `rotate(${randomAngle}deg)`;

            // 计算中奖奖品
            const sliceAngle = 360 / validPrizes.length;
            // 计算指针指向的扇区
            const pointerAngle = 360 - (randomAngle % 360);
            const winningIndex = Math.floor(pointerAngle / sliceAngle) % validPrizes.length;
            const winningPrize = validPrizes[winningIndex];

            // 抽奖结束后显示结果
            setTimeout(() => {
                resultText.textContent = `恭喜你抽到了：${winningPrize}！`;
                // 标记已抽奖
                localStorage.setItem('hasDrawn', 'true');
                hasDrawn = true;
            }, 5000);
        });
    </script>
</body>
</html>
