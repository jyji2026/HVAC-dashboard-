<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>重复滚屏播放 · 公告板</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            background: #0b1a2f;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
            padding: 1rem;
        }
        .scroll-container {
            width: 100%;
            max-width: 820px;
            background: linear-gradient(145deg, #1a2f4a, #0f1f33);
            border-radius: 2.5rem;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.7), inset 0 0 0 1px rgba(255, 255, 255, 0.06);
            padding: 2rem 1.5rem;
            transition: all 0.2s;
        }
        /* 视窗 — 裁切滚动内容 */
        .scroll-viewport {
            overflow: hidden;
            border-radius: 1.8rem;
            background: #0d1e30;
            box-shadow: inset 0 8px 12px rgba(0,0,0,0.6);
            padding: 0.25rem 0;
        }
        .scroll-track {
            display: flex;
            flex-direction: column;
            gap: 0;
            animation: scrollUp 18s linear infinite;
            will-change: transform;
        }
        /* 每个条目 – 干净卡片 */
        .scroll-item {
            flex-shrink: 0;
            padding: 1.6rem 2rem;
            background: rgba(22, 44, 68, 0.6);
            backdrop-filter: blur(2px);
            border-bottom: 1px solid rgba(255, 255, 255, 0.04);
            color: #eaf2fb;
            font-size: 1.5rem;
            font-weight: 500;
            letter-spacing: 0.02em;
            line-height: 1.5;
            display: flex;
            align-items: center;
            gap: 0.75rem;
            transition: background 0.15s;
            border-left: 4px solid transparent;
        }
        .scroll-item:first-child {
            border-top: 1px solid rgba(255, 255, 255, 0.04);
        }
        .scroll-item:nth-child(odd) {
            background: rgba(30, 55, 82, 0.5);
        }
        .scroll-item:nth-child(even) {
            background: rgba(16, 35, 55, 0.7);
        }
        /* 小图标点缀 */
        .scroll-item::before {
            content: "▹";
            color: #5f9eff;
            font-size: 1.8rem;
            line-height: 1;
            opacity: 0.7;
            margin-right: 0.2rem;
            flex-shrink: 0;
        }
        .scroll-item:last-child {
            border-bottom: 1px solid rgba(255, 255, 255, 0.04);
        }
        /* 关键帧：滚动 6 条内容，每条高度 ≈ 5.2rem (padding+内容) 
           实际使用百分比更稳健，但用 px 可精确控制 */
        @keyframes scrollUp {
            0% {
                transform: translateY(0);
            }
            100% {
                transform: translateY(-100%);
            }
        }
        /* 为了让滚动无缝，使用双倍列表 (克隆) */
        .scroll-track.double {
            animation: scrollUp 22s linear infinite;
        }
        /* 控制面板 – 极简 */
        .control-bar {
            display: flex;
            justify-content: center;
            gap: 1.2rem;
            margin-top: 1.8rem;
            flex-wrap: wrap;
        }
        .ctrl-btn {
            background: rgba(255, 255, 255, 0.04);
            backdrop-filter: blur(4px);
            border: 1px solid rgba(255, 255, 255, 0.08);
            color: #d3e2f5;
            padding: 0.6rem 1.6rem;
            border-radius: 3rem;
            font-size: 1rem;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.25s;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.3);
            letter-spacing: 0.03em;
            display: inline-flex;
            align-items: center;
            gap: 0.4rem;
        }
        .ctrl-btn:hover {
            background: rgba(70, 130, 200, 0.3);
            border-color: #5f9eff;
            color: white;
            transform: scale(1.02);
            box-shadow: 0 6px 14px rgba(0, 20, 50, 0.6);
        }
        .ctrl-btn:active {
            transform: scale(0.96);
        }
        .ctrl-btn.stop {
            background: rgba(200, 70, 70, 0.15);
            border-color: rgba(255, 100, 100, 0.3);
        }
        .ctrl-btn.stop:hover {
            background: rgba(200, 70, 70, 0.3);
            border-color: #ff7a7a;
        }
        .status-badge {
            color: #8ab0e0;
            font-size: 0.85rem;
            background: rgba(0, 0, 0, 0.3);
            padding: 0.25rem 1rem;
            border-radius: 20px;
            border: 1px solid rgba(255,255,255,0.03);
            backdrop-filter: blur(2px);
            margin-left: 0.5rem;
        }
        .footer-note {
            text-align: center;
            margin-top: 1.2rem;
            color: #4a6e92;
            font-size: 0.8rem;
            letter-spacing: 0.05em;
            opacity: 0.7;
        }
        /* 响应式 */
        @media (max-width: 600px) {
            .scroll-container {
                padding: 1rem 0.8rem;
                border-radius: 1.8rem;
            }
            .scroll-item {
                font-size: 1.1rem;
                padding: 1.2rem 1.2rem;
            }
            .scroll-item::before {
                font-size: 1.4rem;
            }
            .ctrl-btn {
                padding: 0.4rem 1.2rem;
                font-size: 0.9rem;
            }
        }
        @media (max-width: 420px) {
            .scroll-item {
                font-size: 1rem;
                padding: 1rem 0.8rem;
            }
            .control-bar {
                gap: 0.6rem;
            }
        }
    </style>
</head>
<body>
    <div class="scroll-container">
        <div class="scroll-viewport" id="viewport">
            <!-- 滚动轨道：内容会由 JS 动态克隆以实现无缝无限 -->
            <div class="scroll-track" id="track">
                <!-- 原始 6 条消息 —— 全部硬编码，可随意修改文本 -->
                <div class="scroll-item">🌟 欢迎来到滚动公告板</div>
                <div class="scroll-item">📢 系统通知：服务器维护中</div>
                <div class="scroll-item">🎯 今日目标：完成项目演示</div>
                <div class="scroll-item">⚡ 重复滚屏 · 无缝循环</div>
                <div class="scroll-item">💡 点击按钮控制播放/暂停</div>
                <div class="scroll-item">🔁 内容可自由编辑</div>
                <!-- 注意：JS 会在初始化时克隆这 6 条，拼成 12 条 -->
            </div>
        </div>

        <!-- 控制区域 -->
        <div class="control-bar">
            <button class="ctrl-btn" id="playBtn" title="继续滚动">▶ 播放</button>
            <button class="ctrl-btn stop" id="pauseBtn" title="暂停滚动">⏸️ 暂停</button>
            <button class="ctrl-btn" id="resetBtn" title="重置到顶部">⟳ 重置</button>
            <span class="status-badge" id="statusBadge">● 滚动中</span>
        </div>
        <div class="footer-note">✦ 双倍列表 · 无限循环 ✦</div>
    </div>

    <script>
        (function() {
            "use strict";

            // --- DOM 引用 ---
            const track = document.getElementById('track');
            const viewport = document.getElementById('viewport');
            const playBtn = document.getElementById('playBtn');
            const pauseBtn = document.getElementById('pauseBtn');
            const resetBtn = document.getElementById('resetBtn');
            const statusBadge = document.getElementById('statusBadge');

            // --- 状态 ---
            let isPaused = false;          // 暂停标志
            let animationFrame = null;     // requestAnimationFrame id
            let startTime = 0;             // 用于暂停/恢复的时间戳
            let pausedAt = 0;              // 暂停时已累计的偏移 (px)
            let currentOffset = 0;          // 当前 translateY 偏移 (px)

            // --- 配置 ---
            const ITEM_HEIGHT = 82;          // 每条高度 (px) ≈ 1.6rem*2 + 内容行高 + border，基于实际渲染微调 
            // 但实际高度由内容撑开，我们用动态测量！更准确。
            // 将在 init 时测量真实单条高度

            // --- 克隆列表实现无缝循环 ---
            function buildDoubleTrack() {
                const originalItems = track.querySelectorAll('.scroll-item');
                if (originalItems.length === 0) return;

                // 清空轨道但保留原始节点? 我们直接清空再重建，保留克隆副本
                // 更好的做法：保留原始，克隆一份追加
                const fragment = document.createDocumentFragment();
                // 复制所有原始节点 (深克隆)
                originalItems.forEach(item => {
                    const clone = item.cloneNode(true);
                    fragment.appendChild(clone);
                });
                // 将克隆的 6 条追加到轨道末尾
                track.appendChild(fragment);
                // 此时 track 内有 12 条 (原始6 + 克隆6)
                // 再额外克隆一次？为了彻底无缝，通常需要双倍，但6+6已经可以形成视觉无缝
                // 但若滚动完原始6条后，克隆6条补上，然后瞬间跳转，需设置关键帧: 滚动100%就是6条高度
                // 但由于我们动态测量高度，并且使用transform，我们用js控制动画循环更稳健
                // 改为使用 animation 方式：我们直接调整 animation 的百分比？但简单起见用 requestAnimationFrame 驱动
                // 重构：采用 JS 驱动滚动，实现精确暂停/恢复
            }

            // --- 测量单条高度 (px) ---
            function getSingleItemHeight() {
                const firstItem = track.querySelector('.scroll-item');
                if (!firstItem) return 80; // fallback
                // 获取包含 margin 的高度 (但 margin 为0)
                const rect = firstItem.getBoundingClientRect();
                // 注意：由于 track 在视口中，直接获取高度即可
                return rect.height;
            }

            // --- 滚动更新 (基于 requestAnimationFrame) ---
            let itemHeight = 80;        // 会在初始化测量
            const totalItems = 6;       // 原始条目数 (克隆后总共 12)
            let totalHeight = 0;        // 6条总高度

            function updateScroll(timestamp) {
                if (isPaused) {
                    // 暂停时保持 currentOffset 不变，但继续请求帧以便恢复
                    animationFrame = requestAnimationFrame(updateScroll);
                    return;
                }

                // 初始化时间基准
                if (startTime === 0) {
                    startTime = timestamp;
                }

                // 计算经过时间 (秒) - 使用累加偏移，但为了支持暂停恢复，使用时间差
                // 但由于暂停/恢复，使用基于时间差累计 + 保存的偏移量
                if (!isPaused) {
                    // 从上次记录的时间到现在经过的毫秒
                    if (lastTimestamp === 0) {
                        lastTimestamp = timestamp;
                    }
                    const delta = timestamp - lastTimestamp;
                    // 速度: 每毫秒移动 0.06px  ( ≈ 60px/s ) 平滑
                    const speed = 0.06; // px per ms
                    currentOffset += delta * speed;
                    lastTimestamp = timestamp;
                }

                // 取模实现循环 (总高度 = itemHeight * totalItems)
                const maxOffset = itemHeight * totalItems;
                if (currentOffset >= maxOffset) {
                    currentOffset = currentOffset % maxOffset;
                }

                // 应用 transform
                track.style.transform = `translateY(-${currentOffset}px)`;

                // 继续下一帧
                animationFrame = requestAnimationFrame(updateScroll);
            }

            let lastTimestamp = 0;       // 用于计算 delta

            // --- 控制函数 ---
            function pauseScroll() {
                if (isPaused) return;
                isPaused = true;
                // 取消当前动画帧，但保留 currentOffset
                if (animationFrame) {
                    cancelAnimationFrame(animationFrame);
                    animationFrame = null;
                }
                // 更新状态显示
                statusBadge.textContent = '⏸️ 已暂停';
                statusBadge.style.color = '#f0b37a';
                // 重置时间戳，防止恢复时跳跃
                startTime = 0;
                lastTimestamp = 0;
                // 停止帧循环 (但会由 play 重新启动)
            }

            function playScroll() {
                if (!isPaused) return;
                isPaused = false;
                // 重置时间基准，避免跳跃
                startTime = 0;
                lastTimestamp = 0;
                // 重新启动动画循环
                if (animationFrame) {
                    cancelAnimationFrame(animationFrame);
                }
                animationFrame = requestAnimationFrame(updateScroll);
                statusBadge.textContent = '● 滚动中';
                statusBadge.style.color = '#8ab0e0';
            }

            function resetScroll() {
                // 重置偏移到0
                currentOffset = 0;
                track.style.transform = `translateY(0px)`;
                // 如果处于暂停状态，重置后保持暂停，但位置归零
                if (isPaused) {
                    // 保持暂停，但将偏移归零
                    // 如果暂停，需要重置时间戳
                    startTime = 0;
                    lastTimestamp = 0;
                    // 更新显示
                    statusBadge.textContent = '⏸️ 已暂停 (重置)';
                } else {
                    // 如果正在播放，重置时间基准防止跳跃
                    startTime = 0;
                    lastTimestamp = 0;
                    // 保持播放状态
                    statusBadge.textContent = '● 滚动中';
                }
                // 如果动画循环未启动，但处于播放状态，需要启动
                if (!isPaused && !animationFrame) {
                    animationFrame = requestAnimationFrame(updateScroll);
                }
            }

            // --- 初始化 ---
            function init() {
                // 先克隆一份实现无缝 (已经硬编码原始6条)
                // 但为了更稳健，先清空再填充克隆?
                // 但 track 里已经有原始6条了，我们直接克隆追加
                const originalItems = track.querySelectorAll('.scroll-item');
                if (originalItems.length === 0) {
                    // 万一没有，填充默认
                    const defaults = [
                        '🌟 欢迎来到滚动公告板',
                        '📢 系统通知：服务器维护中',
                        '🎯 今日目标：完成项目演示',
                        '⚡ 重复滚屏 · 无缝循环',
                        '💡 点击按钮控制播放/暂停',
                        '🔁 内容可自由编辑'
                    ];
                    defaults.forEach(text => {
                        const div = document.createElement('div');
                        div.className = 'scroll-item';
                        div.textContent = text;
                        track.appendChild(div);
                    });
                }
                // 克隆追加 6 条 (深克隆)
                const items = track.querySelectorAll('.scroll-item');
                const fragment = document.createDocumentFragment();
                items.forEach(item => {
                    const clone = item.cloneNode(true);
                    fragment.appendChild(clone);
                });
                track.appendChild(fragment);

                // 测量真实单条高度 (取第一条)
                itemHeight = getSingleItemHeight();
                // 重新获取总条目数 (现在为12)
                const totalItemsNow = track.querySelectorAll('.scroll-item').length;
                // 但我们的 totalItems 逻辑基于原始6条，但克隆后原始+克隆 = 12
                // 但我们限制取模为 6 * itemHeight
                // 因为克隆只是用来补位，实际循环高度为 6条高度
                // 但为了更准确，用动态测量第一条高度
                totalHeight = itemHeight * 6; // 6条原始

                // 状态显示
                statusBadge.textContent = '● 滚动中';

                // 开始动画
                if (animationFrame) cancelAnimationFrame(animationFrame);
                isPaused = false;
                startTime = 0;
                lastTimestamp = 0;
                currentOffset = 0;
                animationFrame = requestAnimationFrame(updateScroll);

                // 绑定按钮事件
                playBtn.addEventListener('click', playScroll);
                pauseBtn.addEventListener('click', pauseScroll);
                resetBtn.addEventListener('click', resetScroll);

                // 窗口大小变化重新测量高度 (防抖)
                let resizeTimer;
                window.addEventListener('resize', function() {
                    clearTimeout(resizeTimer);
                    resizeTimer = setTimeout(() => {
                        const newHeight = getSingleItemHeight();
                        if (Math.abs(newHeight - itemHeight) > 2) {
                            itemHeight = newHeight;
                            // 重置偏移防止超出
                            currentOffset = currentOffset % (itemHeight * 6);
                        }
                    }, 200);
                });
            }

            // 启动一切
            init();
        })();
    </script>
</body>
</html>
