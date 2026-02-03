<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <title>AI Phone</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <!-- 锁屏界面 -->
    <div class="lock-screen" id="lockScreen">
        <div class="lock-wallpaper" id="lockWallpaper"></div>
        <div class="lock-content">
            <div class="lock-time" id="lockTime">15:22</div>
            <div class="lock-date" id="lockDate">1月19日 星期三</div>
            <div class="lock-hint">向上滑动解锁</div>
        </div>
    </div>

    <!-- 手机容器 -->
    <div class="phone-container" id="phoneContainer">
        
        <!-- 全局壁纸背景层 -->
        <div class="global-wallpaper" id="globalWallpaper"></div>
        
        <!-- 页面滑动区域 -->
        <div class="pages-viewport" id="pagesViewport">
            <div class="pages-track" id="pagesTrack">
                
                <!-- ===== 第一页：主屏幕 ===== -->
                <section class="page page-1" data-page="0" id="page1">
                    <div class="page-bg" id="page1Bg"></div>
                    <div class="page-content">
                        
                        <!-- 大时间天气卡片 -->
                        <div class="glass-card time-weather-card">
                            <div class="time-left">
                                <div class="today-label">Today is</div>
                                <div class="weekday-en" id="weekdayEn">Wednesday</div>
                                <div class="weekday-cn" id="weekdayCn">星期三</div>
                                <div class="weather-info">
                                    <span class="weather-desc" id="weatherDesc">获取中...</span>
                                    <span class="weather-temp">Temperature <span id="tempValue">--</span>°C</span>
                                </div>
                            </div>
                            <div class="time-right">
                                <div class="time-display" id="timeDisplay">15:22</div>
                                <div class="date-display" id="dateDisplay">January19</div>
                            </div>
                        </div>

                        <!-- 小组件区域 -->
                        <div class="widgets-row">
                            <!-- 左侧大图卡片 -->
                            <div class="widget-large glass-card" id="widget1Container">
                                <div class="widget-title" id="widget1Title" contenteditable="true">Mountains humble.</div>
                                <div class="widget-image-container">
                                    <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" id="widget1Image" class="widget-image">
                                </div>
                            </div>

                            <!-- 右侧 2x2 应用网格 -->
                            <div class="apps-grid-small">
                                <div class="app-item" data-app="wechat" onclick="openWechat(event)">
                                    <div class="app-icon-wrapper" id="appIcon-wechat">
                                        <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" class="app-custom-icon" id="appIconImg-wechat">
                                    </div>
                                    <span class="app-name">微信</span>
                                </div>
                                <div class="app-item" data-app="worldbook" onclick="openModal('worldbookModal', event)">
                                    <div class="app-icon-wrapper" id="appIcon-worldbook">
                                        <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" class="app-custom-icon" id="appIconImg-worldbook">
                                    </div>
                                    <span class="app-name">世界书</span>
                                </div>
                                <div class="app-item" data-app="api" onclick="openModal('apiSettingsModal', event)">
                                    <div class="app-icon-wrapper" id="appIcon-api">
                                        <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" class="app-custom-icon" id="appIconImg-api">
                                    </div>
                                    <span class="app-name">API</span>
                                </div>
                                <div class="app-item" data-app="appearance" onclick="openModal('appearanceModal', event)">
                                    <div class="app-icon-wrapper" id="appIcon-appearance">
                                        <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" class="app-custom-icon" id="appIconImg-appearance">
                                    </div>
                                    <span class="app-name">外观</span>
                                </div>
                            </div>
                        </div>

                        <!-- 拍立得 + 胶囊组件 -->
                        <div class="polaroid-capsule-row">
                            <!-- 左侧拍立得 -->
                            <div class="polaroid-wrapper">
                                <div class="polaroid-stack">
                                    <div class="polaroid-item polaroid-back" id="polaroid1Container">
                                        <div class="polaroid-photo">
                                            <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" id="polaroid1" class="polaroid-img">
                                        </div>
                                        <div class="polaroid-label">First Choice</div>
                                    </div>
                                    <div class="polaroid-item polaroid-front" id="polaroid2Container">
                                        <div class="polaroid-photo">
                                            <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" id="polaroid2" class="polaroid-img">
                                        </div>
                                        <div class="polaroid-label">Daily record</div>
                                    </div>
                                </div>
                            </div>

                            <!-- 右侧胶囊组件 -->
                            <div class="capsule-widgets">
                                <div class="capsule-item">
                                    <div class="capsule-text" id="capsuleText1" contenteditable="true">Cat radio station</div>
                                    <div class="capsule-circle" id="capsuleAvatar1Container">
                                        <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" id="capsuleAvatar1" class="capsule-avatar-img">
                                    </div>
                                </div>
                                <div class="capsule-item capsule-reverse">
                                    <div class="capsule-circle" id="capsuleAvatar2Container">
                                        <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" id="capsuleAvatar2" class="capsule-avatar-img">
                                    </div>
                                    <div class="capsule-text" id="capsuleText2" contenteditable="true">Custom Text Here</div>
                                </div>
                            </div>
                        </div>

                        <!-- 音乐播放器小组件 -->
                        <div class="music-player-widget" onclick="openModal('clockModal', event)">
                            <div class="music-left">
                                <div class="music-title" id="musicTitle" contenteditable="true">Sunflower</div>
                                <div class="music-artist" id="musicArtist" contenteditable="true">- Post Malone</div>
                                <div class="lyrics-container">
                                    <div class="lyric-line" id="lyric1" contenteditable="true">Ooh, ooh, ooh, ohh (ooh)</div>
                                    <div class="lyric-line active" id="lyric2" contenteditable="true">Needless to say, I keep a check</div>
                                    <div class="lyric-line" id="lyric3" contenteditable="true">She was all bad-bad, nevertheless</div>
                                </div>
                                <div class="music-controls">
                                    <button class="music-btn"><svg viewBox="0 0 24 24" width="16" height="16" fill="currentColor"><path d="M6 6h2v12H6zm3.5 6l8.5 6V6z"/></svg></button>
                                    <button class="music-btn"><svg viewBox="0 0 24 24" width="16" height="16" fill="currentColor"><path d="M6 6h2v12H6zm3.5 6l8.5 6V6z"/></svg></button>
                                    <button class="music-btn play-btn" id="playPauseBtn" onclick="togglePlayPause(event)">
                                        <svg viewBox="0 0 24 24" width="18" height="18" fill="currentColor" id="pauseIcon"><path d="M6 19h4V5H6v14zm8-14v14h4V5h-4z"/></svg>
                                        <svg viewBox="0 0 24 24" width="18" height="18" fill="currentColor" id="playIcon" style="display:none"><path d="M8 5v14l11-7z"/></svg>
                                    </button>
                                    <button class="music-btn"><svg viewBox="0 0 24 24" width="16" height="16" fill="currentColor"><path d="M6 18l8.5-6L6 6v12zM16 6v12h2V6h-2z"/></svg></button>
                                    <button class="music-btn"><svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"/></svg></button>
                                </div>
                            </div>
                            <div class="music-right">
                                <div class="vinyl-record" id="vinylRecord">
                                    <div class="vinyl-center" id="albumCoverContainer">
                                        <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" id="albumCover" class="album-cover-img">
                                    </div>
                                </div>
                                <div class="vinyl-arm"></div>
                            </div>
                        </div>

                    </div>
                </section>

                <!-- ===== 第二页：小组件页 ===== -->
                <section class="page page-2" data-page="1" id="page2">
                    <div class="page-bg" id="page2Bg"></div>
                    <div class="page-content">
                        
                        <!-- 顶部信息卡 -->
                        <div class="info-card-top">
                            <div class="info-header">
                                <span class="back-arrow">‹</span>
                                <span class="info-title" id="infoCardTitle" contenteditable="true">"make a wish to ling"</span>
                                <div class="info-icons">
                                    <span class="icon-home">⌂</span>
                                    <span class="icon-more">···</span>
                                </div>
                            </div>
                            <div class="info-stats-row">
                                <span class="heart-icon">♡</span>
                                <span class="stat-text" id="statText1" contenteditable="true">계속...</span>
                                <span class="stat-percent" id="statPercent" contenteditable="true">95%</span>
                            </div>
                            <div class="info-images-row">
                                <div class="info-image-item" id="infoImg1Container">
                                    <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" id="infoImg1" class="info-image">
                                </div>
                                <div class="info-image-item" id="infoImg2Container">
                                    <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" id="infoImg2" class="info-image">
                                </div>
                                <div class="info-image-item" id="infoImg3Container">
                                    <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" id="infoImg3" class="info-image">
                                </div>
                            </div>
                            <div class="info-profile-row">
                                <div class="info-avatar-wrap" id="infoAvatarContainer">
                                    <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" id="infoAvatar" class="info-avatar-img">
                                    <div class="camera-badge">
                                        <svg viewBox="0 0 24 24" fill="currentColor" width="12" height="12">
                                            <path d="M12 15.2a3.2 3.2 0 1 0 0-6.4 3.2 3.2 0 0 0 0 6.4z"/>
                                            <path d="M9 2L7.17 4H4c-1.1 0-2 .9-2 2v12c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2h-3.17L15 2H9z"/>
                                        </svg>
                                    </div>
                                </div>
                                <div class="info-meta">
                                    <div class="info-time-text">
                                        <span id="infoTime">16:10</span>
                                        <span id="infoLabel1" contenteditable="true">: 百葉窗割裂的晨光</span>
                                    </div>
                                    <div class="info-sub-text" id="infoLabel2" contenteditable="true">かすかなかぜがとおる！</div>
                                    <div class="info-date-text" id="infoDateText" contenteditable="true">30 /09 /2025</div>
                                </div>
                                <div class="info-image-icon">
                                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                                        <rect x="3" y="3" width="18" height="18" rx="2"/>
                                        <circle cx="8.5" cy="8.5" r="1.5"/>
                                        <path d="M21 15l-5-5L5 21"/>
                                    </svg>
                                </div>
                            </div>
                            <div class="info-bottom-bar">
                                <div class="countdown-badge">
                                    <span class="paw-icon">🐾</span>
                                    <span id="countdownText" contenteditable="true">134일 남았습니다</span>
                                </div>
                                <div class="social-icons">
                                    <span>@</span>
                                    <span>💬</span>
                                    <span>♡</span>
                                </div>
                            </div>
                        </div>

                        <!-- 日历诗句卡片 -->
                        <div class="glass-card calendar-poem-card" onclick="openModal('calendarModal', event)">
                            <div class="poem-left">
                                <div class="poem-text" id="poemText">在冬天我要做一个毛茸茸的人，穿着厚毛衣和大棉袄，戴长围巾和小手套，不算计不思考。</div>
                                <div class="poem-author" id="poemAuthor">尹丽川</div>
                                <div class="poem-source" id="poemSource">《怎样过一个冬天》</div>
                            </div>
                            <div class="calendar-right">
                                <div class="calendar-month-en" id="calMonthEn">January</div>
                                <div class="calendar-day-large" id="calDayLarge">19</div>
                            </div>
                        </div>

                        <!-- 4个应用 -->
                        <div class="apps-row-4">
                            <div class="app-item-simple" data-app="jjwxc" onclick="handleAppClick('晋江', event)">
                                <div class="app-icon-wrapper" id="appIcon-jjwxc">
                                    <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" class="app-custom-icon" id="appIconImg-jjwxc">
                                </div>
                                <span class="app-name">晋江</span>
                            </div>
                            <div class="app-item-simple" data-app="taobao" onclick="handleAppClick('淘宝', event)">
                                <div class="app-icon-wrapper" id="appIcon-taobao">
                                    <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" class="app-custom-icon" id="appIconImg-taobao">
                                </div>
                                <span class="app-name">淘宝</span>
                            </div>
                            <div class="app-item-simple" data-app="alipay" onclick="handleAppClick('支付宝', event)">
                                <div class="app-icon-wrapper" id="appIcon-alipay">
                                    <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" class="app-custom-icon" id="appIconImg-alipay">
                                </div>
                                <span class="app-name">支付宝</span>
                            </div>
                            <div class="app-item-simple" data-app="font" onclick="handleAppClick('字体', event)">
                                <div class="app-icon-wrapper" id="appIcon-font">
                                    <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" class="app-custom-icon" id="appIconImg-font">
                                </div>
                                <span class="app-name">字体</span>
                            </div>
                        </div>

                    </div>
                </section>

                <!-- ===== 第三页：工具页 ===== -->
                <section class="page page-3" data-page="2" id="page3">
                    <div class="page-bg" id="page3Bg"></div>
                    <div class="page-content">
                        
                        <!-- 上方工具网格 2x3 -->
                        <div class="tools-grid-top">
                            <div class="tool-item" data-app="couple" onclick="handleAppClick('情侣空间', event)">
                                <div class="app-icon-wrapper" id="appIcon-couple">
                                    <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" class="app-custom-icon" id="appIconImg-couple">
                                </div>
                                <span>情侣空间</span>
                            </div>
                            <div class="tool-item" data-app="monitor" onclick="handleAppClick('监控', event)">
                                <div class="app-icon-wrapper" id="appIcon-monitor">
                                    <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" class="app-custom-icon" id="appIconImg-monitor">
                                </div>
                                <span>监控</span>
                            </div>
                            <div class="tool-item" data-app="bottle" onclick="handleAppClick('漂流瓶', event)">
                                <div class="app-icon-wrapper" id="appIcon-bottle">
                                    <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" class="app-custom-icon" id="appIconImg-bottle">
                                </div>
                                <span>漂流瓶</span>
                            </div>
                            <div class="tool-item" data-app="treehole" onclick="handleAppClick('树洞', event)">
                                <div class="app-icon-wrapper" id="appIcon-treehole">
                                    <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" class="app-custom-icon" id="appIconImg-treehole">
                                </div>
                                <span>树洞</span>
                            </div>
                            <div class="tool-item" data-app="games" onclick="handleAppClick('小游戏', event)">
                                <div class="app-icon-wrapper" id="appIcon-games">
                                    <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" class="app-custom-icon" id="appIconImg-games">
                                </div>
                                <span>小游戏</span>
                            </div>
                            <div class="tool-item" data-app="findphone" onclick="handleAppClick('查手机', event)">
                                <div class="app-icon-wrapper" id="appIcon-findphone">
                                    <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" class="app-custom-icon" id="appIconImg-findphone">
                                </div>
                                <span>查手机</span>
                            </div>
                        </div>

                        <!-- 拍立得 + 4个应用 -->
                        <div class="polaroid-apps-row">
                            <div class="polaroid-single" id="polaroid3dContainer">
                                <div class="polaroid-tape-decor"></div>
                                <div class="polaroid-photo-area">
                                    <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" id="polaroid3d" class="polaroid-photo-img">
                                </div>
                                <div class="polaroid-caption-text" id="polaroid3dCaption" contenteditable="true">memories</div>
                            </div>

                            <div class="apps-grid-2x2">
                                <div class="app-item-simple" data-app="weibo" onclick="handleAppClick('微博', event)">
                                    <div class="app-icon-wrapper" id="appIcon-weibo">
                                        <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" class="app-custom-icon" id="appIconImg-weibo">
                                    </div>
                                    <span>微博</span>
                                </div>
                                <div class="app-item-simple" data-app="render" onclick="handleAppClick('渲染器', event)">
                                    <div class="app-icon-wrapper" id="appIcon-render">
                                        <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" class="app-custom-icon" id="appIconImg-render">
                                    </div>
                                    <span>渲染器</span>
                                </div>
                                <div class="app-item-simple" data-app="x" onclick="handleAppClick('X社交', event)">
                                    <div class="app-icon-wrapper" id="appIcon-x">
                                        <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" class="app-custom-icon" id="appIconImg-x">
                                    </div>
                                    <span>X</span>
                                </div>
                                <div class="app-item-simple" data-app="circle" onclick="handleAppClick('圈子', event)">
                                    <div class="app-icon-wrapper" id="appIcon-circle">
                                        <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" class="app-custom-icon" id="appIconImg-circle">
                                    </div>
                                    <span>圈子</span>
                                </div>
                            </div>
                        </div>

                        <!-- 横屏动态壁纸组件 -->
                        <div class="dynamic-wallpaper-widget" id="dynamicWallpaperContainer">
                            <div class="dynamic-wallpaper-container">
                                <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" id="dynamicWallpaper" class="dynamic-wallpaper-img">
                            </div>
                            <div class="dynamic-wallpaper-label" id="dynamicWallpaperLabel" contenteditable="true">Dynamic Moment</div>
                        </div>

                    </div>
                </section>

            </div>
        </div>

        <!-- 底部 Dock -->
        <div class="dock-container">
            <div class="dock-glass-bar">
                <div class="dock-app-item" onclick="handleAppClick('短信', event)">
                    <div class="dock-app-icon" id="dockIcon-message">
                        <svg viewBox="0 0 24 24" fill="currentColor">
                            <path d="M20 2H4c-1.1 0-2 .9-2 2v18l4-4h14c1.1 0 2-.9 2-2V4c0-1.1-.9-2-2-2z"/>
                        </svg>
                    </div>
                    <span class="dock-app-name">短信</span>
                </div>
                <div class="dock-app-item" onclick="openModal('albumModal', event)">
                    <div class="dock-app-icon" id="dockIcon-album">
                        <svg viewBox="0 0 24 24" fill="currentColor">
                            <path d="M21 19V5c0-1.1-.9-2-2-2H5c-1.1 0-2 .9-2 2v14c0 1.1.9 2 2 2h14c1.1 0 2-.9 2-2zM8.5 13.5l2.5 3.01L14.5 12l4.5 6H5l3.5-4.5z"/>
                        </svg>
                    </div>
                    <span class="dock-app-name">相册</span>
                </div>
                <div class="dock-app-item" onclick="handleAppClick('论坛', event)">
                    <div class="dock-app-icon" id="dockIcon-forum">
                        <svg viewBox="0 0 24 24" fill="currentColor">
                            <path d="M21 6h-2v9H6v2c0 .55.45 1 1 1h11l4 4V7c0-.55-.45-1-1-1zm-4 6V3c0-.55-.45-1-1-1H3c-.55 0-1 .45-1 1v14l4-4h10c.55 0 1-.45 1-1z"/>
                        </svg>
                    </div>
                    <span class="dock-app-name">论坛</span>
                </div>
            </div>
        </div>

    </div>

    <!-- ===== 模态框 ===== -->

    <!-- API 设置 -->
    <div class="modal" id="apiSettingsModal">
        <div class="modal-overlay" onclick="closeModal('apiSettingsModal', event)"></div>
        <div class="modal-content glass-modal">
            <div class="modal-header">
                <h3>API Settings</h3>
                <button class="modal-close" onclick="closeModal('apiSettingsModal', event)">×</button>
            </div>
            <div class="modal-body">
                <div class="form-group">
                    <label>Saved Configurations</label>
                    <div class="saved-configs-list" id="savedConfigsList"></div>
                </div>
                <div class="form-group">
                    <label>API Key</label>
                    <div class="input-with-btn">
                        <input type="password" id="apiKeyInput" placeholder="sk-...">
                        <button class="icon-btn" onclick="togglePassword('apiKeyInput', event)">◉</button>
                    </div>
                </div>
                <div class="form-group">
                    <label>Base URL</label>
                    <input type="text" id="apiBaseUrl" placeholder="https://api.openai.com/v1">
                </div>
                <div class="form-group">
                    <label>Model</label>
                    <div class="input-with-btn">
                        <input type="text" id="modelInput" placeholder="gpt-4o / claude-3-5-sonnet...">
                        <button class="icon-btn" onclick="fetchModels(event)">↻</button>
                    </div>
                    <div class="models-dropdown" id="modelsDropdown"></div>
                </div>
                <div class="form-group">
                    <label>Temperature: <span id="tempDisplay">0.7</span></label>
                    <input type="range" id="temperatureRange" min="0" max="2" step="0.1" value="0.7">
                </div>
                <div class="form-group">
                    <label>Configuration Name</label>
                    <input type="text" id="configNameInput" placeholder="e.g. OpenAI Main">
                </div>
                <div class="form-actions">
                    <button class="btn secondary" onclick="testApiConnection(event)">Test</button>
                    <button class="btn secondary" onclick="saveApiConfigAs(event)">Save As</button>
                    <button class="btn primary" onclick="saveApiSettings(event)">Save</button>
                </div>
                <div class="api-status" id="apiStatus"></div>
            </div>
        </div>
    </div>

    <!-- 外观设置 - 手机屏幕优化版 -->
    <div class="modal appearance-modal-wrapper" id="appearanceModal">
        <div class="modal-overlay" onclick="closeModal('appearanceModal', event)"></div>
        <div class="appearance-modal-container">
            <div class="modal-header">
                <h3>外观设置</h3>
                <button class="modal-close" onclick="closeModal('appearanceModal', event)">×</button>
            </div>
            <div class="appearance-modal-body">
                <!-- 可折叠的已保存主题 -->
                <div class="appearance-section">
                    <div class="appearance-section-header" onclick="toggleSavedThemesPanel(event)">
                        <span>已保存主题</span>
                        <span class="toggle-icon" id="savedThemesToggleIcon">▼</span>
                    </div>
                    <div class="appearance-section-panel" id="savedThemesPanel">
                        <div class="saved-themes-list" id="savedThemesList"></div>
                        <div class="save-theme-row">
                            <input type="text" id="themeNameInput" placeholder="主题名称...">
                            <button class="btn-compact" onclick="saveThemeAs(event)">保存</button>
                        </div>
                    </div>
                </div>

                <div class="appearance-section">
                    <div class="appearance-section-title">壁纸设置</div>
                    <div class="wallpaper-grid-compact">
                        <div class="wallpaper-item-compact" onclick="openImageEditModal('lock', '锁屏壁纸', event)">
                            <div class="wallpaper-thumb" id="wpPreviewLock"><span>锁屏</span></div>
                            <span class="wallpaper-name">锁屏</span>
                        </div>
                        <div class="wallpaper-item-compact" onclick="openImageEditModal('global', '全局壁纸', event)">
                            <div class="wallpaper-thumb" id="wpPreviewGlobal"><span>全局</span></div>
                            <span class="wallpaper-name">全局</span>
                        </div>
                        <div class="wallpaper-item-compact" onclick="openImageEditModal('page1', '第一页', event)">
                            <div class="wallpaper-thumb" id="wpPreview1"><span>P1</span></div>
                            <span class="wallpaper-name">第一页</span>
                        </div>
                        <div class="wallpaper-item-compact" onclick="openImageEditModal('page2', '第二页', event)">
                            <div class="wallpaper-thumb" id="wpPreview2"><span>P2</span></div>
                            <span class="wallpaper-name">第二页</span>
                        </div>
                        <div class="wallpaper-item-compact" onclick="openImageEditModal('page3', '第三页', event)">
                            <div class="wallpaper-thumb" id="wpPreview3"><span>P3</span></div>
                            <span class="wallpaper-name">第三页</span>
                        </div>
                    </div>
                </div>

                <div class="appearance-section">
                    <div class="appearance-section-title">应用图标</div>
                    <div class="app-icons-grid-compact" id="appIconsGrid"></div>
                </div>

                <div class="appearance-section">
                    <div class="appearance-section-title">小组件图片</div>
                    <div class="widget-images-grid-compact" id="widgetImagesGrid"></div>
                </div>

                <div class="appearance-actions">
                    <button class="btn secondary" onclick="resetAppearance(event)">重置全部</button>
                    <button class="btn primary" onclick="saveAppearance(event)">应用</button>
                </div>
            </div>
        </div>
    </div>

    <!-- 图片编辑模态框 -->
    <div class="modal" id="imageEditModal">
        <div class="modal-overlay" onclick="closeModal('imageEditModal', event)"></div>
        <div class="modal-content glass-modal small">
            <div class="modal-header">
                <h3>编辑: <span id="editingImageName"></span></h3>
                <button class="modal-close" onclick="closeModal('imageEditModal', event)">×</button>
            </div>
            <div class="modal-body">
                <div class="current-image-preview" id="currentImagePreview"></div>
                <div class="form-group">
                    <label>从设备上传</label>
                    <button class="btn secondary full-width" onclick="triggerImageUpload()">选择文件</button>
                    <input type="file" id="imageUploadInput" accept="image/*" hidden>
                </div>
                <div class="divider-text">或</div>
                <div class="form-group">
                    <label>输入图片URL</label>
                    <input type="text" id="imageUrlInput" placeholder="https://...">
                </div>
                <div class="form-actions">
                    <button class="btn secondary" onclick="clearCurrentImage(event)">清除</button>
                    <button class="btn primary" onclick="saveImageFromUrl(event)">应用</button>
                </div>
            </div>
        </div>
    </div>

    <!-- 日历详情 -->
    <div class="modal" id="calendarModal">
        <div class="modal-overlay" onclick="closeModal('calendarModal', event)"></div>
        <div class="modal-content glass-modal large">
            <div class="modal-header">
                <h3>Calendar</h3>
                <button class="modal-close" onclick="closeModal('calendarModal', event)">×</button>
            </div>
            <div class="modal-body">
                <div class="calendar-nav-row">
                    <button class="nav-btn" onclick="prevMonth(event)">‹</button>
                    <span class="calendar-month-title" id="calendarMonthTitle">2025年1月</span>
                    <button class="nav-btn" onclick="nextMonth(event)">›</button>
                </div>
                <div class="calendar-weekdays">
                    <span>日</span><span>一</span><span>二</span><span>三</span><span>四</span><span>五</span><span>六</span>
                </div>
                <div class="calendar-days" id="calendarDays"></div>

                <div class="todo-section">
                    <h4>To-do - <span id="selectedDateLabel">Select date</span></h4>
                    <div class="todo-list" id="todoList"></div>
                    <div class="add-todo-form">
                        <input type="text" id="newTodoText" placeholder="Add todo...">
                        <input type="time" id="newTodoTime">
                        <button class="btn primary" onclick="addTodo(event)">Add</button>
                    </div>
                </div>

                <div class="special-dates-section">
                    <h4>Special Dates</h4>
                    <div class="special-list" id="specialDatesList"></div>
                    <div class="add-special-form">
                        <input type="date" id="newSpecialDate">
                        <input type="text" id="newSpecialText" placeholder="Name">
                        <button class="btn primary" onclick="addSpecialDate(event)">Add</button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- 世界书 -->
    <div class="modal" id="worldbookModal">
        <div class="modal-overlay" onclick="closeModal('worldbookModal', event)"></div>
        <div class="modal-content glass-modal large">
            <div class="modal-header">
                <h3>World Book</h3>
                <button class="modal-close" onclick="closeModal('worldbookModal', event)">×</button>
            </div>
            <div class="modal-body">
                <p class="hint-text">Define AI character background</p>
                <div class="worldbook-list" id="worldbookList"></div>
                <div class="add-entry-form">
                    <input type="text" id="entryKeyword" placeholder="Keyword">
                    <textarea id="entryContent" placeholder="Content..." rows="3"></textarea>
                    <button class="btn primary" onclick="addWorldbookEntry(event)">Add</button>
                </div>
            </div>
        </div>
    </div>

    <!-- 相册 -->
    <div class="modal" id="albumModal">
        <div class="modal-overlay" onclick="closeModal('albumModal', event)"></div>
        <div class="modal-content glass-modal large">
            <div class="modal-header">
                <h3>Album</h3>
                <button class="modal-close" onclick="closeModal('albumModal', event)">×</button>
            </div>
            <div class="modal-body">
                <div class="album-categories" id="albumCategories">
                    <span class="category-tag active" data-category="all">All</span>
                </div>
                <div class="add-category-row">
                    <input type="text" id="newCategoryInput" placeholder="New category...">
                    <button class="btn-small" onclick="addCategory(event)">+</button>
                </div>
                <div class="album-grid" id="albumGrid"></div>
                <div class="album-upload-row">
                    <select id="uploadCategorySelect">
                        <option value="default">Default</option>
                    </select>
                    <button class="btn primary" onclick="document.getElementById('albumUpload').click()">Upload</button>
                </div>
                <input type="file" id="albumUpload" accept="image/*" multiple hidden>
            </div>
        </div>
    </div>

    <!-- 时钟/闹钟 Modal -->
    <div class="modal" id="clockModal">
        <div class="modal-overlay" onclick="closeModal('clockModal', event)"></div>
        <div class="modal-content glass-modal large">
            <div class="modal-header">
                <h3>Goals & Alarms</h3>
                <button class="modal-close" onclick="closeModal('clockModal', event)">×</button>
            </div>
            <div class="modal-body">
                <div class="clock-display">
                    <div class="clock-time" id="clockTime">00:00:00</div>
                    <div class="clock-date" id="clockDate">2025年1月19日</div>
                </div>

                <div class="alarms-section">
                    <h4>My Goals</h4>
                    <div class="alarms-list" id="alarmsList"></div>
                </div>

                <div class="add-alarm-form">
                    <input type="text" id="newAlarmGoal" placeholder="Goal name...">
                    <input type="time" id="newAlarmTime">
                    <button class="btn primary" onclick="addAlarm(event)">Add Goal</button>
                </div>

                <!-- 可折叠的铃声选择区域 -->
                <div class="ringtone-section">
                    <div class="ringtone-header" onclick="toggleRingtonePanel(event)">
                        <h4>🔔 Ringtones</h4>
                        <span class="ringtone-toggle-icon" id="ringtoneToggleIcon">▼</span>
                    </div>
                    <div class="ringtone-panel" id="ringtonePanel">
                        <p class="ringtone-hint">Select a ringtone for your alarms</p>
                        <div class="ringtones-list" id="ringtonesList"></div>
                        
                        <div class="add-ringtone-section">
                            <p class="add-ringtone-title">Add Custom Ringtone</p>
                            <div class="add-ringtone-form">
                                <input type="text" id="newRingtoneName" placeholder="Ringtone name...">
                                <input type="text" id="newRingtoneUrl" placeholder="Audio URL (mp3/wav)...">
                                <div class="ringtone-btn-row">
                                    <button class="btn secondary" onclick="document.getElementById('ringtoneFileInput').click()">📁 Upload Local</button>
                                    <button class="btn secondary" onclick="addRingtoneFromUrl(event)">🔗 Add URL</button>
                                </div>
                                <input type="file" id="ringtoneFileInput" accept="audio/*" hidden>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

<!-- 微信 App -->
<div class="modal wechat-modal" id="wechatModal">
    <div class="modal-overlay"></div>
    <div class="wechat-app-container">
        
        <!-- Tab 1: 消息列表 -->
        <div class="wechat-screen" id="wechatChatList">
            <div class="wechat-header">
                <h3 onclick="closeWechatToHome()">微信</h3>
                <div class="wechat-header-btns">
                    <button class="icon-btn-wechat" onclick="wechatSearch()">
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="11" cy="11" r="8"/><path d="M21 21l-4.35-4.35"/></svg>
                    </button>
                    <button class="icon-btn-wechat" onclick="wechatAdd()">
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>
                    </button>
                </div>
            </div>
            <div class="wechat-chat-list" id="wechatChatListContent"></div>
            <div class="wechat-bottom-nav">
                <div class="nav-item active" onclick="switchWechatTab('chatList')">
                    <svg viewBox="0 0 24 24" fill="currentColor"><path d="M20 2H4c-1.1 0-2 .9-2 2v18l4-4h14c1.1 0 2-.9 2-2V4c0-1.1-.9-2-2-2z"/></svg>
                    <span>消息</span>
                </div>
                <div class="nav-item" onclick="switchWechatTab('contacts')">
                    <svg viewBox="0 0 24 24" fill="currentColor"><path d="M16 11c1.66 0 3-1.34 3-3s-1.34-3-3-3-3 1.34-3 3 1.34 3 3 3zm-8 0c1.66 0 3-1.34 3-3S9.66 5 8 5 5 6.34 5 8s1.34 3 3 3zm0 2c-2.33 0-7 1.17-7 3.5V19h14v-2.5c0-2.33-4.67-3.5-7-3.5zm8 0c-.29 0-.62.02-.97.05 1.16.84 1.97 1.97 1.97 3.45V19h6v-2.5c0-2.33-4.67-3.5-7-3.5z"/></svg>
                    <span>通讯录</span>
                </div>
                <div class="nav-item" onclick="switchWechatTab('moments')">
                    <svg viewBox="0 0 24 24" fill="currentColor"><circle cx="12" cy="12" r="3.2"/><path d="M9 2L7.17 4H4c-1.1 0-2 .9-2 2v12c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2h-3.17L15 2H9z"/></svg>
                    <span>动态</span>
                </div>
                <div class="nav-item" onclick="switchWechatTab('me')">
                    <svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z"/></svg>
                    <span>我</span>
                </div>
            </div>
        </div>

        <!-- Tab 2: 通讯录 -->
        <div class="wechat-screen" id="wechatContacts" style="display:none;">
            <div class="wechat-header">
                <h3>通讯录</h3>
                <button class="icon-btn-wechat" onclick="openCreateChar()">
                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>
                </button>
            </div>
            <div class="wechat-contacts-list" id="wechatContactsContent"></div>
            <div class="wechat-bottom-nav">
                <div class="nav-item" onclick="switchWechatTab('chatList')">
                    <svg viewBox="0 0 24 24" fill="currentColor"><path d="M20 2H4c-1.1 0-2 .9-2 2v18l4-4h14c1.1 0 2-.9 2-2V4c0-1.1-.9-2-2-2z"/></svg>
                    <span>消息</span>
                </div>
                <div class="nav-item active" onclick="switchWechatTab('contacts')">
                    <svg viewBox="0 0 24 24" fill="currentColor"><path d="M16 11c1.66 0 3-1.34 3-3s-1.34-3-3-3-3 1.34-3 3 1.34 3 3 3zm-8 0c1.66 0 3-1.34 3-3S9.66 5 8 5 5 6.34 5 8s1.34 3 3 3zm0 2c-2.33 0-7 1.17-7 3.5V19h14v-2.5c0-2.33-4.67-3.5-7-3.5zm8 0c-.29 0-.62.02-.97.05 1.16.84 1.97 1.97 1.97 3.45V19h6v-2.5c0-2.33-4.67-3.5-7-3.5z"/></svg>
                    <span>通讯录</span>
                </div>
                <div class="nav-item" onclick="switchWechatTab('moments')">
                    <svg viewBox="0 0 24 24" fill="currentColor"><circle cx="12" cy="12" r="3.2"/><path d="M9 2L7.17 4H4c-1.1 0-2 .9-2 2v12c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2h-3.17L15 2H9z"/></svg>
                    <span>动态</span>
                </div>
                <div class="nav-item" onclick="switchWechatTab('me')">
                    <svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z"/></svg>
                    <span>我</span>
                </div>
            </div>
        </div>

        <!-- Tab 3: 动态 -->
        <div class="wechat-screen" id="wechatMoments" style="display:none;">
            <div class="wechat-header">
                <h3>朋友圈</h3>
            </div>
            <div class="wechat-placeholder">
                <p>动态功能开发中...</p>
            </div>
            <div class="wechat-bottom-nav">
                <div class="nav-item" onclick="switchWechatTab('chatList')">
                    <svg viewBox="0 0 24 24" fill="currentColor"><path d="M20 2H4c-1.1 0-2 .9-2 2v18l4-4h14c1.1 0 2-.9 2-2V4c0-1.1-.9-2-2-2z"/></svg>
                    <span>消息</span>
                </div>
                <div class="nav-item" onclick="switchWechatTab('contacts')">
                    <svg viewBox="0 0 24 24" fill="currentColor"><path d="M16 11c1.66 0 3-1.34 3-3s-1.34-3-3-3-3 1.34-3 3 1.34 3 3 3zm-8 0c1.66 0 3-1.34 3-3S9.66 5 8 5 5 6.34 5 8s1.34 3 3 3zm0 2c-2.33 0-7 1.17-7 3.5V19h14v-2.5c0-2.33-4.67-3.5-7-3.5zm8 0c-.29 0-.62.02-.97.05 1.16.84 1.97 1.97 1.97 3.45V19h6v-2.5c0-2.33-4.67-3.5-7-3.5z"/></svg>
                    <span>通讯录</span>
                </div>
                <div class="nav-item active" onclick="switchWechatTab('moments')">
                    <svg viewBox="0 0 24 24" fill="currentColor"><circle cx="12" cy="12" r="3.2"/><path d="M9 2L7.17 4H4c-1.1 0-2 .9-2 2v12c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2h-3.17L15 2H9z"/></svg>
                    <span>动态</span>
                </div>
                <div class="nav-item" onclick="switchWechatTab('me')">
                    <svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z"/></svg>
                    <span>我</span>
                </div>
            </div>
        </div>

        <!-- Tab 4: 我 -->
        <div class="wechat-screen" id="wechatMe" style="display:none;">
            <div class="wechat-header">
                <h3>我</h3>
            </div>
            <div class="wechat-me-content">
                <div class="me-profile-card">
                    <div class="me-avatar">
                        <img src="https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg" alt="" id="meAvatarImg">
                    </div>
                    <div class="me-info">
                        <div class="me-name" id="meName">User</div>
                        <div class="me-id">微信号：user_001</div>
                    </div>
                    <button class="me-qr-btn">
                        <svg viewBox="0 0 24 24" fill="currentColor" width="20" height="20">
                            <path d="M3 11h8V3H3v8zm2-6h4v4H5V5zM3 21h8v-8H3v8zm2-6h4v4H5v-4zM13 3v8h8V3h-8zm6 6h-4V5h4v4zM13 13h2v2h-2v-2zM15 15h2v2h-2v-2zM13 17h2v2h-2v-2zM17 13h2v2h-2v-2zM19 15h2v2h-2v-2zM17 17h2v2h-2v-2zM19 19h2v2h-2v-2z"/>
                        </svg>
                    </button>
                </div>
                
                <div class="me-menu-list">
                    <div class="me-menu-item" onclick="openFavorites()">
                        <div class="me-menu-icon">⭐</div>
                        <span>收藏</span>
                        <div class="me-menu-badge" id="favoritesCount" style="display:none;">0</div>
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="me-menu-arrow">
                            <polyline points="9 18 15 12 9 6"/>
                        </svg>
                    </div>
                    <div class="me-menu-item">
                        <div class="me-menu-icon">📷</div>
                        <span>朋友圈</span>
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="me-menu-arrow">
                            <polyline points="9 18 15 12 9 6"/>
                        </svg>
                    </div>
                    <div class="me-menu-item">
                        <div class="me-menu-icon">💳</div>
                        <span>卡包</span>
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="me-menu-arrow">
                            <polyline points="9 18 15 12 9 6"/>
                        </svg>
                    </div>
                    <div class="me-menu-item">
                        <div class="me-menu-icon">😊</div>
                        <span>表情</span>
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="me-menu-arrow">
                            <polyline points="9 18 15 12 9 6"/>
                        </svg>
                    </div>
                </div>
                
                <div class="me-menu-list">
                    <div class="me-menu-item">
                        <div class="me-menu-icon">⚙️</div>
                        <span>设置</span>
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="me-menu-arrow">
                            <polyline points="9 18 15 12 9 6"/>
                        </svg>
                    </div>
                </div>
            </div>
            <div class="wechat-bottom-nav">
                <div class="nav-item" onclick="switchWechatTab('chatList')">
                    <svg viewBox="0 0 24 24" fill="currentColor"><path d="M20 2H4c-1.1 0-2 .9-2 2v18l4-4h14c1.1 0 2-.9 2-2V4c0-1.1-.9-2-2-2z"/></svg>
                    <span>消息</span>
                </div>
                <div class="nav-item" onclick="switchWechatTab('contacts')">
                    <svg viewBox="0 0 24 24" fill="currentColor"><path d="M16 11c1.66 0 3-1.34 3-3s-1.34-3-3-3-3 1.34-3 3 1.34 3 3 3zm-8 0c1.66 0 3-1.34 3-3S9.66 5 8 5 5 6.34 5 8s1.34 3 3 3zm0 2c-2.33 0-7 1.17-7 3.5V19h14v-2.5c0-2.33-4.67-3.5-7-3.5zm8 0c-.29 0-.62.02-.97.05 1.16.84 1.97 1.97 1.97 3.45V19h6v-2.5c0-2.33-4.67-3.5-7-3.5z"/></svg>
                    <span>通讯录</span>
                </div>
                <div class="nav-item" onclick="switchWechatTab('moments')">
                    <svg viewBox="0 0 24 24" fill="currentColor"><circle cx="12" cy="12" r="3.2"/><path d="M9 2L7.17 4H4c-1.1 0-2 .9-2 2v12c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2h-3.17L15 2H9z"/></svg>
                    <span>动态</span>
                </div>
                <div class="nav-item active" onclick="switchWechatTab('me')">
                    <svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z"/></svg>
                    <span>我</span>
                </div>
            </div>
        </div>

        <!-- 私聊界面 -->
        <div class="wechat-screen wechat-chat-screen" id="wechatChatScreen" style="display:none;">
            <div class="wechat-chat-header">
                <button class="back-btn" onclick="backToWechatList()">
                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="15 18 9 12 15 6"/></svg>
                </button>
                <div class="chat-header-info">
                    <div class="chat-header-name" id="chatHeaderName">联系人</div>
                    <div class="chat-header-status" id="chatHeaderStatus">在线</div>
                </div>
                <button class="more-btn" onclick="openChatSettings()">
                    <svg viewBox="0 0 24 24" fill="currentColor"><circle cx="12" cy="5" r="2"/><circle cx="12" cy="12" r="2"/><circle cx="12" cy="19" r="2"/></svg>
                </button>
            </div>
            <div class="wechat-messages-area" id="wechatMessagesArea"></div>
            
            <!-- 引用消息预览 -->
            <div class="quote-preview" id="quotePreview" style="display:none;">
                <div class="quote-content">
                    <div class="quote-author" id="quoteAuthor"></div>
                    <div class="quote-text" id="quoteText"></div>
                    <button class="quote-cancel" onclick="cancelQuote()">×</button>
                </div>
            </div>
            
            <!-- 多选工具栏 -->
            <div class="multiselect-toolbar" id="multiselectToolbar" style="display:none;">
                <div class="multiselect-actions">
                    <button class="multiselect-btn" onclick="cancelMultiselect()">取消</button>
                    <span class="multiselect-count" id="multiselectCount">已选择 0 条</span>
                    <button class="multiselect-btn" onclick="deleteSelectedMessages()">删除</button>
                    <button class="multiselect-btn" onclick="favoriteSelectedMessages()">收藏</button>
                </div>
            </div>
            
                        <!-- 输入区域 -->
            <div class="wechat-input-area" id="wechatInputArea">
                <button class="input-tool-btn" onclick="toggleChatMenu()">
                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="7" height="7"/><rect x="14" y="3" width="7" height="7"/><rect x="14" y="14" width="7" height="7"/><rect x="3" y="14" width="7" height="7"/></svg>
                </button>
                <input type="text" class="chat-input" id="chatInput" placeholder="请输入消息..." />
                <button class="input-tool-btn" onclick="triggerAIResponse()">
                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="10"/><path d="M8 14s1.5 2 4 2 4-2 4-2M9 9h.01M15 9h.01"/></svg>
                </button>
                <button class="send-btn-wechat" onclick="sendWechatMessage()">
                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="22" y1="2" x2="11" y2="13"/><polygon points="22 2 15 22 11 13 2 9 22 2"/></svg>
                </button>
            </div>
            
            <!-- 聊天菜单 -->
            <div class="chat-menu-panel" id="chatMenuPanel" style="display:none;">
                <div class="chat-menu-grid">
                    <div class="chat-menu-item" onclick="chatMenuAction('photo')">
                        <div class="menu-icon">图</div>
                        <span>照片</span>
                    </div>
                    <div class="chat-menu-item" onclick="chatMenuAction('transfer')">
                        <div class="menu-icon">转</div>
                        <span>转账</span>
                    </div>
                    <div class="chat-menu-item" onclick="chatMenuAction('location')">
                        <div class="menu-icon">位</div>
                        <span>位置</span>
                    </div>
                    <div class="chat-menu-item" onclick="chatMenuAction('advance')">
                        <div class="menu-icon">推</div>
                        <span>推进</span>
                    </div>
                    <div class="chat-menu-item" onclick="chatMenuAction('multiselect')">
                        <div class="menu-icon">选</div>
                        <span>多选</span>
                    </div>
                    <div class="chat-menu-item" onclick="chatMenuAction('regen')">
                        <div class="menu-icon">重</div>
                        <span>重置</span>
                    </div>
                    <div class="chat-menu-item" onclick="openScheduleCalendar()">
                        <div class="menu-icon">📅</div>
                        <span>日程</span>
                    </div>
                </div>
            </div>
        </div>

        <!-- 创建角色弹窗 -->
        <div class="char-create-modal" id="charCreateModal" style="display:none;">
            <div class="char-create-content">
                <div class="modal-header-simple">
                    <h3 id="charModalTitle">创建角色</h3>
                    <button onclick="closeCreateChar()">×</button>
                </div>
                <div class="char-create-body">
                    <div class="form-item">
                        <label>头像URL</label>
                        <input type="text" id="charAvatar" placeholder="https://...">
                    </div>
                    <div class="form-item">
                        <label>昵称</label>
                        <input type="text" id="charNickname" placeholder="角色昵称">
                    </div>
                    <div class="form-item">
                        <label>备注</label>
                        <input type="text" id="charRemark" placeholder="备注名（可选）">
                    </div>
                    <div class="form-item">
                        <label>角色人设 (Char Prompt)</label>
                        <textarea id="charPrompt" rows="5" placeholder="描述角色性格、背景、说话风格...&#10;例如：你是一个冷静的大学生，话少但关心朋友..."></textarea>
                    </div>
                    <div class="form-item">
                        <label>温度 (Temperature)</label>
                        <input type="range" id="charTemp" min="0" max="2" step="0.1" value="0.9">
                        <span id="charTempValue">0.9</span>
                    </div>
                    <div class="form-actions-simple">
                        <button class="btn secondary" onclick="closeCreateChar()">取消</button>
                        <button class="btn primary" id="charSaveBtn" onclick="saveChar()">保存</button>
                    </div>
                </div>
            </div>
        </div>

        <!-- 聊天设置弹窗 -->
        <div class="chat-settings-modal" id="chatSettingsModal" style="display:none;">
            <div class="chat-settings-content">
                <div class="modal-header-simple">
                    <h3>聊天设置</h3>
                    <button onclick="closeChatSettings()">×</button>
                </div>
                <div class="chat-settings-body">
                    <div class="settings-item" onclick="changeChatBg()">
                        <span>更换聊天背景</span>
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="9 18 15 12 9 6"/></svg>
                    </div>
                    <div class="settings-item" onclick="editCharInfo()">
                        <span>编辑角色信息</span>
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="9 18 15 12 9 6"/></svg>
                    </div>
                    <div class="settings-item" onclick="editUserProfile()">
                        <span>编辑User人设</span>
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="9 18 15 12 9 6"/></svg>
                    </div>
                    <div class="settings-item" onclick="editContextSettings()">
                        <span>上下文设置</span>
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="9 18 15 12 9 6"/></svg>
                    </div>
                    <div class="settings-item" onclick="editWeatherSettings()">
                        <span>天气设置</span>
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="9 18 15 12 9 6"/></svg>
                    </div>
                    <div class="settings-item" onclick="clearChatHistory()">
                        <span>清空聊天记录</span>
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="9 18 15 12 9 6"/></svg>
                    </div>
                    <div class="settings-item" onclick="exportChatHistory()">
                        <span>导出聊天记录</span>
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="9 18 15 12 9 6"/></svg>
                    </div>
                </div>
            </div>
        </div>

        <!-- User人设编辑弹窗 -->
        <div class="char-create-modal" id="userProfileModal" style="display:none;">
            <div class="char-create-content">
                <div class="modal-header-simple">
                    <h3>User人设</h3>
                    <button onclick="closeUserProfile()">×</button>
                </div>
                <div class="char-create-body">
                    <div class="form-item">
                        <label>User头像URL</label>
                        <input type="text" id="userAvatar" placeholder="https://...">
                        <button class="btn secondary" onclick="document.getElementById('userAvatarUpload').click()" style="margin-top:8px;width:100%;">上传头像</button>
                        <input type="file" id="userAvatarUpload" accept="image/*" hidden>
                    </div>
                    <div class="form-item">
                        <label>User名称</label>
                        <input type="text" id="userName" placeholder="你的名字">
                    </div>
                    <div class="form-item">
                        <label>User人设描述</label>
                        <textarea id="userPrompt" rows="6" placeholder="描述你的身份、性格、背景...&#10;例如：我是一名大学生，性格温和，喜欢读书..."></textarea>
                    </div>
                    <div class="form-actions-simple">
                        <button class="btn secondary" onclick="closeUserProfile()">取消</button>
                        <button class="btn primary" onclick="saveUserProfile()">保存</button>
                    </div>
                </div>
            </div>
        </div>

        <!-- 上下文设置弹窗 -->
        <div class="char-create-modal" id="contextSettingsModal" style="display:none;">
            <div class="char-create-content">
                <div class="modal-header-simple">
                    <h3>上下文设置</h3>
                    <button onclick="closeContextSettings()">×</button>
                </div>
                <div class="char-create-body">
                    <div class="form-item">
                        <label>记忆条数</label>
                        <input type="number" id="contextCount" min="1" value="20" placeholder="例如：200">
                        <p style="font-size:11px;color:#999;margin-top:5px;">AI能够读取的上下文消息数量</p>
                    </div>
                    <div class="form-item">
                        <label>当前Token统计</label>
                        <div style="background:#f5f5f5;padding:12px;border-radius:8px;font-size:13px;">
                            <div style="margin-bottom:8px;">
                                <span style="color:#666;">本次对话：</span>
                                <span id="currentTokens" style="font-weight:600;color:#000;">0</span> tokens
                            </div>
                            <div style="margin-bottom:8px;">
                                <span style="color:#666;">系统提示词：</span>
                                <span id="systemTokens" style="font-weight:600;color:#000;">0</span> tokens
                            </div>
                            <div>
                                <span style="color:#666;">总计：</span>
                                <span id="totalTokens" style="font-weight:600;color:#07c160;">0</span> tokens
                            </div>
                        </div>
                    </div>
                    <div class="form-actions-simple">
                        <button class="btn secondary" onclick="closeContextSettings()">取消</button>
                        <button class="btn primary" onclick="saveContextSettings()">保存</button>
                    </div>
                </div>
            </div>
        </div>

        <!-- 天气设置弹窗 -->
        <div class="char-create-modal" id="weatherSettingsModal" style="display:none;">
            <div class="char-create-content">
                <div class="modal-header-simple">
                    <h3>天气设置</h3>
                    <button onclick="closeWeatherSettings()">×</button>
                </div>
                <div class="char-create-body">
                    <div class="form-item">
                        <label>启用天气读取</label>
                        <div style="display:flex;align-items:center;gap:10px;">
                            <input type="checkbox" id="enableWeather" style="width:auto;">
                            <span style="font-size:13px;color:#666;">AI可以读取实时天气信息</span>
                        </div>
                    </div>
                    <div class="form-item">
                        <label>User所在地（城市拼音）</label>
                        <input type="text" id="userLocation" placeholder="例如：beijing">
                    </div>
                    <div class="form-item">
                        <label>Char所在地（城市拼音）</label>
                        <input type="text" id="charLocation" placeholder="例如：shanghai">
                    </div>
                    <div class="form-item">
                        <label>当前天气信息</label>
                        <div style="background:#f5f5f5;padding:12px;border-radius:8px;font-size:13px;color:#666;">
                            <div id="weatherInfo">点击"刷新"获取天气</div>
                        </div>
                        <button class="btn secondary" onclick="refreshWeather()" style="margin-top:8px;width:100%;">刷新天气</button>
                    </div>
                    <div class="form-actions-simple">
                        <button class="btn secondary" onclick="closeWeatherSettings()">取消</button>
                        <button class="btn primary" onclick="saveWeatherSettings()">保存</button>
                    </div>
                </div>
            </div>
        </div>

        <!-- 收藏页面 -->
        <div class="favorites-modal" id="favoritesModal" style="display:none;">
            <div class="favorites-header">
                <button class="back-btn" onclick="closeFavorites()">
                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                        <polyline points="15 18 9 12 15 6"/>
                    </svg>
                </button>
                <h3>我的收藏</h3>
                <button class="more-btn">
                    <svg viewBox="0 0 24 24" fill="currentColor">
                        <circle cx="12" cy="5" r="2"/>
                        <circle cx="12" cy="12" r="2"/>
                        <circle cx="12" cy="19" r="2"/>
                    </svg>
                </button>
            </div>
            <div class="favorites-list" id="favoritesList"></div>
        </div>

        <!-- 编辑消息弹窗 -->
        <div class="edit-message-modal" id="editMessageModal" style="display:none;">
            <div class="edit-modal-overlay" onclick="closeEditMessage()"></div>
            <div class="edit-modal-content">
                <div class="edit-modal-header">
                    <h3>编辑消息</h3>
                    <button onclick="closeEditMessage()">×</button>
                </div>
                <div class="edit-modal-body">
                    <textarea id="editMessageInput" placeholder="输入新内容..."></textarea>
                </div>
                <div class="edit-modal-actions">
                    <button class="btn secondary" onclick="closeEditMessage()">取消</button>
                    <button class="btn primary" onclick="saveEditedMessage()">保存</button>
                </div>
            </div>
        </div>

        <!-- 消息操作菜单 -->
        <div class="message-action-menu" id="messageActionMenu" style="display:none;"></div>

        <!-- 日程表日历页面 -->
        <div class="schedule-calendar-modal" id="scheduleCalendarModal" style="display:none;">
            <div class="schedule-calendar-header">
                <button class="back-btn" onclick="closeScheduleCalendar()">
                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                        <polyline points="15 18 9 12 15 6"/>
                    </svg>
                </button>
                <h3 id="scheduleCalendarTitle">日程表</h3>
                <button class="schedule-regen-btn" onclick="regenBigEvents()">
                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                        <path d="M21.5 2v6h-6M2.5 22v-6h6M2 11.5a10 10 0 0 1 18.8-4.3M22 12.5a10 10 0 0 1-18.8 4.2"/>
                    </svg>
                </button>
            </div>
            
            <div class="big-events-section">
                <div class="big-events-header">
                    <h4>周期性大事件</h4>
                    <button class="add-event-btn" onclick="addCustomBigEvent()">+ 自定义</button>
                </div>
                <div class="big-events-list" id="bigEventsList"></div>
            </div>
            
            <div class="calendar-nav">
                <button onclick="prevCalendarMonth()">‹</button>
                <span id="calendarMonthDisplay">2026年2月</span>
                <button onclick="nextCalendarMonth()">›</button>
            </div>
            
            <div class="calendar-weekdays">
                <span>日</span><span>一</span><span>二</span><span>三</span><span>四</span><span>五</span><span>六</span>
            </div>
            
            <div class="calendar-days-grid" id="calendarDaysGrid"></div>
        </div>

        <!-- 每日行程页面 -->
        <div class="daily-schedule-modal" id="dailyScheduleModal" style="display:none;">
            <div class="daily-schedule-header">
                <button class="back-btn" onclick="backToCalendar()">
                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                        <polyline points="15 18 9 12 15 6"/>
                    </svg>
                </button>
                <div class="daily-header-info">
                    <h3 id="dailyScheduleDate">2月3日</h3>
                    <p id="dailyScheduleWeekday">星期一</p>
                </div>
                <div class="daily-schedule-actions">
                    <button class="icon-btn-small" onclick="regenDailySchedule()">
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                            <path d="M21.5 2v6h-6M2.5 22v-6h6M2 11.5a10 10 0 0 1 18.8-4.3M22 12.5a10 10 0 0 1-18.8 4.2"/>
                        </svg>
                    </button>
                    <button class="icon-btn-small" onclick="editDailySchedule()">
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                                                        <path d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7"/>
                            <path d="M18.5 2.5a2.121 2.121 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z"/>
                        </svg>
                    </button>
                </div>
            </div>
            
            <div class="daily-schedule-content" id="dailyScheduleContent"></div>
        </div>

        <!-- 自定义大事件弹窗 -->
        <div class="custom-event-modal" id="customEventModal" style="display:none;">
            <div class="edit-modal-overlay" onclick="closeCustomEventModal()"></div>
            <div class="edit-modal-content">
                <div class="edit-modal-header">
                    <h3>自定义周期事件</h3>
                    <button onclick="closeCustomEventModal()">×</button>
                </div>
                <div class="edit-modal-body">
                    <div class="form-item">
                        <label>事件名称</label>
                        <input type="text" id="customEventName" placeholder="例如：寒假">
                    </div>
                    <div class="form-item">
                        <label>开始日期</label>
                        <input type="date" id="customEventStart">
                    </div>
                    <div class="form-item">
                        <label>结束日期</label>
                        <input type="date" id="customEventEnd">
                    </div>
                    <div class="form-item">
                        <label>事件描述</label>
                        <textarea id="customEventDesc" rows="3" placeholder="描述这个周期内的主要活动..."></textarea>
                    </div>
                </div>
                <div class="edit-modal-actions">
                    <button class="btn secondary" onclick="closeCustomEventModal()">取消</button>
                    <button class="btn primary" onclick="saveCustomEvent()">保存</button>
                </div>
            </div>
        </div>

    </div>
</div>

<!-- 消息通知弹窗 -->
<div class="message-notification" id="messageNotification" style="display:none;">
    <div class="notification-content" onclick="openNotificationChat()">
        <div class="notification-avatar">
            <img id="notifAvatar" src="" alt="">
        </div>
        <div class="notification-info">
            <div class="notification-name" id="notifName">联系人</div>
            <div class="notification-text" id="notifText">新消息</div>
        </div>
    </div>
</div>   

    <!-- Alarm Sound Alert -->
    <div class="alarm-alert" id="alarmAlert">
        <div class="alarm-alert-content">
            <div class="alarm-icon">
                <svg viewBox="0 0 24 24" width="60" height="60" fill="currentColor">
                    <path d="M12 22c1.1 0 2-.9 2-2h-4c0 1.1.89 2 2 2zm6-6v-5c0-3.07-1.64-5.64-4.5-6.32V4c0-.83-.67-1.5-1.5-1.5s-1.5.67-1.5 1.5v.68C7.63 5.36 6 7.92 6 11v5l-2 2v1h16v-1l-2-2z"/>
                </svg>
            </div>
            <div class="alarm-goal-text" id="alarmGoalText">Goal Achieved!</div>
            <button class="btn primary" onclick="dismissAlarm()">Dismiss</button>
        </div>
    </div>

    <audio id="alarmAudio" loop></audio>
    <audio id="previewAudio"></audio>
    <div class="toast" id="toast"></div>

    <script src="script.js"></script>

    /* ===== Variables ===== */
:root {
    --primary: #888888;
    --primary-dark: #666666;
    --accent: #666666;
    --secondary: #999999;
    
    --glass-bg: rgba(255, 255, 255, 0.06);
    --glass-bg-hover: rgba(255, 255, 255, 0.1);
    --glass-border: rgba(255, 255, 255, 0.12);
    --glass-blur: blur(20px) saturate(180%);
    
    --text-primary: rgba(255, 255, 255, 0.95);
    --text-secondary: rgba(255, 255, 255, 0.7);
    --text-muted: rgba(255, 255, 255, 0.4);
    
    --safe-bottom: env(safe-area-inset-bottom, 20px);
    --radius-lg: 20px;
    --radius-md: 14px;
    --radius-sm: 10px;
    --radius-xs: 6px;
    
    --ease: cubic-bezier(0.4, 0, 0.2, 1);
    
    /* Phone dimensions */
    --phone-width: 430px;
    --phone-height: 932px;
}

/* ===== Reset ===== */
*, *::before, *::after {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    -webkit-tap-highlight-color: transparent;
}

html, body {
    width: 100%;
    height: 100%;
    overflow: hidden;
    font-family: -apple-system, BlinkMacSystemFont, 'SF Pro Display', 'PingFang SC', 'Helvetica Neue', sans-serif;
    -webkit-font-smoothing: antialiased;
    background: #0a0a0a;
}

body {
    color: var(--text-primary);
    display: flex;
    justify-content: center;
    align-items: center;
}

/* ===== Phone Container ===== */
.phone-container {
    width: 100%;
    height: 100%;
    max-width: var(--phone-width);
    max-height: var(--phone-height);
    display: flex;
    flex-direction: column;
    position: relative;
    overflow: hidden;
    background: #000;
}

@media (min-width: 500px) {
    .phone-container {
        border-radius: 45px;
        box-shadow: 0 0 0 10px #1a1a1a, 0 30px 60px rgba(0,0,0,0.5);
    }
}

/* ===== Global Wallpaper ===== */
.global-wallpaper {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-size: cover;
    background-position: center;
    z-index: 0;
    pointer-events: none;
}

/* ===== Lock Screen ===== */
.lock-screen {
    position: fixed;
    top: 0;
    left: 50%;
    transform: translateX(-50%);
    width: 100%;
    max-width: var(--phone-width);
    height: 100%;
    max-height: var(--phone-height);
    z-index: 9999;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    transition: transform 0.5s var(--ease), opacity 0.5s var(--ease);
    overflow: hidden;
}

@media (min-width: 500px) {
    .lock-screen {
        border-radius: 45px;
        top: 50%;
        transform: translate(-50%, -50%);
    }
    
    .lock-screen.unlocked {
        transform: translate(-50%, -150%);
    }
}

.lock-screen.unlocked {
    transform: translateX(-50%) translateY(-100%);
    opacity: 0;
    pointer-events: none;
}

.lock-wallpaper {
    position: absolute;
    inset: 0;
    background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
    background-size: cover;
    background-position: center;
    z-index: 0;
}

.lock-content {
    position: relative;
    z-index: 1;
    text-align: center;
    color: white;
}

.lock-time {
    font-size: 72px;
    font-weight: 200;
    letter-spacing: -2px;
    text-shadow: 0 4px 20px rgba(0,0,0,0.3);
}

.lock-date {
    font-size: 18px;
    color: rgba(255,255,255,0.8);
    margin-top: 8px;
}

.lock-hint {
    position: absolute;
    bottom: -120px;
    left: 50%;
    transform: translateX(-50%);
    font-size: 14px;
    color: rgba(255,255,255,0.5);
    animation: bounce 2s infinite;
}

@keyframes bounce {
    0%, 100% { transform: translateX(-50%) translateY(0); }
    50% { transform: translateX(-50%) translateY(-10px); }
}

/* ===== Pages ===== */
.pages-viewport {
    flex: 1;
    overflow: hidden;
    position: relative;
    z-index: 1;
}

.pages-track {
    display: flex;
    height: 100%;
    transition: transform 0.4s var(--ease);
    will-change: transform;
}

.page {
    min-width: 100%;
    height: 100%;
    overflow: hidden;
    position: relative;
    display: flex;
    flex-direction: column;
}

.page-bg {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-size: cover;
    background-position: center;
    z-index: 0;
    pointer-events: none;
    opacity: 0;
    transition: opacity 0.3s ease;
}

/* ===== 第一页布局调整 ===== */
.page-1 .page-content {
    padding: 16px 14px;
    padding-bottom: 8px;
    padding-top: 20px;
    flex: 1;
    display: flex;
    flex-direction: column;
    gap: 14px;
    position: relative;
    z-index: 1;
    overflow: hidden;
}

/* ===== 第二页布局调整 ===== */
.page-2 .page-content {
    padding: 16px 14px;
    padding-bottom: 8px;
    padding-top: 24px;
    flex: 1;
    display: flex;
    flex-direction: column;
    gap: 16px;
    position: relative;
    z-index: 1;
    overflow: hidden;
}

/* ===== 第三页布局调整 ===== */
.page-3 .page-content {
    padding: 16px 14px;
    padding-bottom: 100px;
    padding-top: 20px;
    flex: 1;
    display: flex;
    flex-direction: column;
    gap: 14px;
    position: relative;
    z-index: 1;
    overflow-y: auto;
    overflow-x: hidden;
}

/* ===== Glass Card ===== */
.glass-card {
    background: var(--glass-bg);
    backdrop-filter: var(--glass-blur);
    -webkit-backdrop-filter: var(--glass-blur);
    border-radius: var(--radius-lg);
    border: 1px solid var(--glass-border);
    position: relative;
    overflow: hidden;
    transition: transform 0.3s var(--ease);
}

.glass-card:active {
    transform: scale(0.98);
}

/* ===== Time Weather Card ===== */
.time-weather-card {
    padding: 16px 18px;
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    flex-shrink: 0;
}

.time-left {
    display: flex;
    flex-direction: column;
    gap: 2px;
    flex-shrink: 0;
}

.today-label {
    font-size: 12px;
    color: var(--text-muted);
    letter-spacing: 1px;
}

.weekday-en {
    font-size: 26px;
    font-weight: 500;
    color: var(--text-primary);
    line-height: 1.1;
}

.weekday-cn {
    font-size: 12px;
    color: var(--text-secondary);
    margin-bottom: 6px;
}

.weather-info {
    display: flex;
    flex-direction: column;
    gap: 2px;
}

.weather-desc, .weather-temp {
    font-size: 11px;
    color: var(--text-muted);
}

.time-right {
    text-align: right;
    flex-shrink: 0;
}

.time-display {
    font-size: 54px;
    font-weight: 200;
    color: var(--text-primary);
    line-height: 1;
    letter-spacing: -2px;
}

.date-display {
    font-size: 14px;
    color: var(--text-secondary);
    margin-top: 4px;
}

/* ===== Widgets Row ===== */
.widgets-row {
    display: flex;
    gap: 10px;
}

.widget-large {
    flex: 1.2;
    padding: 10px;
    display: flex;
    flex-direction: column;
}

.widget-title {
    font-size: 12px;
    color: var(--text-secondary);
    margin-bottom: 6px;
    outline: none;
}

.widget-image-container {
    flex: 1;
    min-height: 100px;
    border-radius: var(--radius-sm);
    overflow: hidden;
    position: relative;
    background: rgba(0,0,0,0.2);
}

.widget-image {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
}

/* ===== Apps Grid Small ===== */
.apps-grid-small {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 6px;
    flex: 1;
}

.app-item {
    padding: 8px 4px;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 6px;
    cursor: pointer;
}

.app-icon-wrapper {
    width: 54px;
    height: 54px;
    border-radius: var(--radius-md);
    overflow: hidden;
    position: relative;
}

.app-custom-icon {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.app-name {
    font-size: 11px;
    color: var(--text-secondary);
    text-align: center;
}

/* ===== Polaroid + Capsule Row ===== */
.polaroid-capsule-row {
    display: flex;
    gap: 12px;
    align-items: flex-start;
}

.polaroid-wrapper {
    flex-shrink: 0;
}

.polaroid-stack {
    position: relative;
    width: 120px;
    height: 140px;
}

.polaroid-item {
    position: absolute;
    width: 95px;
    background: white;
    padding: 5px 5px 22px 5px;
    border-radius: 2px;
    box-shadow: 0 4px 15px rgba(0,0,0,0.4);
    cursor: pointer;
    transition: transform 0.3s var(--ease);
}

.polaroid-back {
    top: 10px;
    left: 0;
    transform: rotate(-8deg);
    z-index: 1;
}

.polaroid-front {
    top: 0;
    left: 25px;
    transform: rotate(5deg);
    z-index: 2;
}

.polaroid-item:hover {
    transform: rotate(0deg) scale(1.05);
    z-index: 10;
}

.polaroid-photo {
    width: 100%;
    height: 75px;
    background: #f0f0f0;
    overflow: hidden;
    position: relative;
}

.polaroid-img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.polaroid-label {
    position: absolute;
    bottom: 5px;
    left: 5px;
    font-size: 8px;
    color: #333;
}

/* ===== Capsule Widgets ===== */
.capsule-widgets {
    flex: 1;
    display: flex;
    flex-direction: column;
    gap: 8px;
}

.capsule-item {
    display: flex;
    align-items: center;
    gap: 8px;
    background: rgba(255,255,255,0.08);
    backdrop-filter: blur(10px);
    border-radius: 30px;
    padding: 6px 14px 6px 6px;
}

.capsule-item:not(.capsule-reverse) {
    flex-direction: row;
    padding: 6px 6px 6px 14px;
}

.capsule-item:not(.capsule-reverse) .capsule-text {
    order: 1;
}

.capsule-item:not(.capsule-reverse) .capsule-circle {
    order: 2;
}

.capsule-item.capsule-reverse {
    flex-direction: row;
    padding: 6px 14px 6px 6px;
}

.capsule-circle {
    width: 40px;
    height: 40px;
    border-radius: 50%;
    background: rgba(255,255,255,0.1);
    border: 2px solid rgba(255,255,255,0.2);
    overflow: hidden;
    position: relative;
    cursor: pointer;
    flex-shrink: 0;
}

.capsule-avatar-img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.capsule-text {
    flex: 1;
    font-size: 12px;
    color: var(--text-primary);
    outline: none;
}

/* ===== Music Player Widget ===== */
.music-player-widget {
    display: flex;
    background: rgba(255, 255, 255, 0.08);
    backdrop-filter: blur(20px);
    -webkit-backdrop-filter: blur(20px);
    border-radius: var(--radius-lg);
    border: 1px solid var(--glass-border);
    padding: 12px;
    gap: 12px;
    cursor: pointer;
    transition: transform 0.3s var(--ease);
}

.music-player-widget:active {
    transform: scale(0.98);
}

.music-left {
    flex: 1;
    display: flex;
    flex-direction: column;
    justify-content: center;
}

.music-title {
    font-size: 15px;
    font-weight: 600;
    color: var(--text-primary);
    outline: none;
}

.music-artist {
    font-size: 10px;
    color: var(--text-muted);
    margin-bottom: 6px;
    outline: none;
}

.lyrics-container {
    display: flex;
    flex-direction: column;
    gap: 2px;
    margin-bottom: 10px;
}

.lyric-line {
    font-size: 10px;
    color: var(--text-muted);
    outline: none;
    transition: all 0.3s ease;
}

.lyric-line.active {
    font-size: 11px;
    color: var(--text-primary);
    font-weight: 500;
}

.music-controls {
    display: flex;
    gap: 10px;
    align-items: center;
}

.music-btn {
    width: 26px;
    height: 26px;
    border: none;
    background: none;
    color: var(--text-secondary);
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.2s;
}

.music-btn:hover {
    color: var(--text-primary);
}

.music-btn.play-btn {
    width: 32px;
    height: 32px;
    background: var(--text-primary);
    color: #000;
    border-radius: 50%;
}

.music-right {
    position: relative;
    width: 90px;
    height: 90px;
}

.vinyl-record {
    width: 90px;
    height: 90px;
    background: linear-gradient(135deg, #222 0%, #111 50%, #222 100%);
    border-radius: 50%;
    position: relative;
    box-shadow: 0 4px 20px rgba(0,0,0,0.5);
    animation: spin 4s linear infinite;
}

.vinyl-record.paused {
    animation-play-state: paused;
}

@keyframes spin {
    from { transform: rotate(0deg); }
    to { transform: rotate(360deg); }
}

.vinyl-record::before {
    content: '';
    position: absolute;
    top: 10%;
    left: 10%;
    right: 10%;
    bottom: 10%;
    background: repeating-radial-gradient(
        circle at center,
        transparent 0px,
        transparent 2px,
        rgba(255,255,255,0.05) 2px,
        rgba(255,255,255,0.05) 4px
    );
    border-radius: 50%;
}

.vinyl-center {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    width: 36px;
    height: 36px;
    background: #333;
    border-radius: 50%;
    overflow: hidden;
    cursor: pointer;
    z-index: 2;
}

.album-cover-img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.vinyl-arm {
    position: absolute;
    top: -5px;
    right: -10px;
    width: 35px;
    height: 5px;
    background: linear-gradient(to right, #888, #666);
    border-radius: 3px;
    transform-origin: right center;
    transform: rotate(25deg);
}

.vinyl-arm::after {
    content: '';
    position: absolute;
    left: -4px;
    top: -2px;
    width: 9px;
    height: 9px;
    background: #999;
    border-radius: 50%;
}

/* ===== Page 2 - Info Card ===== */
.info-card-top {
    background: rgba(255,255,255,0.08);
    backdrop-filter: blur(15px);
    border-radius: var(--radius-lg);
    padding: 12px;
    display: flex;
    flex-direction: column;
    gap: 8px;
}

.info-header {
    display: flex;
    align-items: center;
    gap: 8px;
}

.back-arrow {
    font-size: 18px;
    color: var(--text-secondary);
}

.info-title {
    flex: 1;
    font-size: 13px;
    color: var(--text-primary);
    outline: none;
}

.info-icons {
    display: flex;
    gap: 8px;
    color: var(--text-secondary);
}

.info-stats-row {
    display: flex;
    align-items: center;
    gap: 8px;
}

.heart-icon {
    font-size: 14px;
    color: var(--text-secondary);
}

.stat-text {
    flex: 1;
    font-size: 12px;
    color: var(--text-secondary);
    outline: none;
}

.stat-percent {
    font-size: 13px;
    color: var(--text-primary);
    outline: none;
}

.info-images-row {
    display: flex;
    gap: 6px;
}

.info-image-item {
    flex: 1;
    aspect-ratio: 1;
    border-radius: var(--radius-sm);
    overflow: hidden;
    position: relative;
    cursor: pointer;
    background: rgba(255,255,255,0.05);
}

.info-image {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.info-profile-row {
    display: flex;
    align-items: center;
    gap: 10px;
}

.info-avatar-wrap {
    width: 46px;
    height: 46px;
    border-radius: 50%;
    overflow: hidden;
    position: relative;
    cursor: pointer;
    background: rgba(255,255,255,0.1);
    border: 2px solid rgba(255,255,255,0.2);
    flex-shrink: 0;
}

.info-avatar-img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.camera-badge {
    position: absolute;
    bottom: -2px;
    right: -2px;
    width: 16px;
    height: 16px;
    background: var(--accent);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    color: white;
}

.info-meta {
    flex: 1;
}

.info-time-text {
    font-size: 11px;
    color: var(--text-secondary);
}

.info-sub-text {
    font-size: 12px;
    color: var(--text-primary);
    outline: none;
}

.info-date-text {
    font-size: 10px;
    color: var(--text-muted);
    outline: none;
}

.info-image-icon {
    width: 22px;
    color: var(--text-muted);
}

.info-image-icon svg {
    width: 100%;
    height: auto;
}

.info-bottom-bar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding-top: 8px;
    border-top: 1px solid rgba(255,255,255,0.1);
}

.countdown-badge {
    display: flex;
    align-items: center;
    gap: 5px;
    font-size: 11px;
    color: var(--text-secondary);
}

.paw-icon {
    font-size: 12px;
}

.social-icons {
    display: flex;
    gap: 12px;
    font-size: 14px;
    color: var(--text-secondary);
}

/* ===== Calendar Poem Card ===== */
.calendar-poem-card {
    padding: 16px;
    display: flex;
    gap: 14px;
    cursor: pointer;
    min-height: 140px;
}

.poem-left {
    flex: 1;
    display: flex;
    flex-direction: column;
    justify-content: center;
}

.poem-text {
    font-size: 12px;
    color: var(--text-primary);
    line-height: 1.7;
    margin-bottom: 8px;
}

.poem-author {
    font-size: 11px;
    color: var(--text-secondary);
    margin-top: 4px;
}

.poem-source {
    font-size: 10px;
    color: var(--text-muted);
}

.calendar-right {
    text-align: right;
    flex-shrink: 0;
    display: flex;
    flex-direction: column;
    justify-content: center;
}

.calendar-month-en {
    font-size: 11px;
    color: var(--text-secondary);
}

.calendar-day-large {
    font-size: 44px;
    font-weight: 200;
    color: var(--text-primary);
    line-height: 1;
}

/* ===== Apps Row 4 ===== */
.apps-row-4 {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 8px;
}

.app-item-simple {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 6px;
    cursor: pointer;
    padding: 8px 2px;
}

.app-item-simple .app-icon-wrapper {
    width: 54px;
    height: 54px;
}

/* ===== Page 3 - Tools Grid ===== */
.tools-grid-top {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 8px;
    flex-shrink: 0;
}

.tool-item {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 6px;
    cursor: pointer;
    padding: 10px 2px;
}

.tool-item .app-icon-wrapper {
    width: 54px;
    height: 54px;
}

.tool-item span {
    font-size: 11px;
    color: var(--text-secondary);
}

/* ===== Polaroid + Apps Row ===== */
.polaroid-apps-row {
    display: flex;
    gap: 14px;
    align-items: flex-start;
    flex-shrink: 0;
}

.polaroid-single {
    width: 130px;
    background: #1a1a1a;
    padding: 8px 8px 28px 8px;
    border-radius: 2px;
    position: relative;
    box-shadow: 0 6px 20px rgba(0,0,0,0.5);
    cursor: pointer;
    transform: rotate(-3deg);
    transition: transform 0.3s var(--ease);
    flex-shrink: 0;
}

.polaroid-single:hover {
    transform: rotate(0deg) scale(1.03);
}

.polaroid-tape-decor {
    position: absolute;
    top: -8px;
    left: 50%;
    transform: translateX(-50%);
    width: 40px;
    height: 14px;
    background: rgba(255, 235, 200, 0.7);
}

.polaroid-photo-area {
    width: 100%;
    height: 115px;
    background: #2a2a2a;
    overflow: hidden;
    position: relative;
}

.polaroid-photo-img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.polaroid-caption-text {
    position: absolute;
    bottom: 6px;
    left: 8px;
    right: 8px;
    font-size: 10px;
    color: #777;
    font-style: italic;
    outline: none;
}

.apps-grid-2x2 {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 8px;
    flex: 1;
}

.apps-grid-2x2 .app-item-simple {
    padding: 10px 4px;
}

.apps-grid-2x2 .app-icon-wrapper {
    width: 54px;
    height: 54px;
}

/* ===== Dynamic Wallpaper Widget ===== */
.dynamic-wallpaper-widget {
    display: flex;
    flex-direction: column;
    gap: 6px;
    cursor: pointer;
    flex-shrink: 0;
    margin-top: 10px;
}

.dynamic-wallpaper-container {
    width: 100%;
    aspect-ratio: 16/9;
    border-radius: var(--radius-md);
    overflow: hidden;
    position: relative;
    background: rgba(255,255,255,0.05);
}

.dynamic-wallpaper-img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.dynamic-wallpaper-label {
    text-align: center;
    font-size: 11px;
    color: var(--text-secondary);
    outline: none;
}

/* ===== Dock Container ===== */
.dock-container {
    position: absolute;
    bottom: 0;
    left: 0;
    right: 0;
    z-index: 10;
    padding: 16px 24px;
    padding-bottom: calc(var(--safe-bottom) + 16px);
    display: flex;
    justify-content: center;
    pointer-events: none;
}

.dock-glass-bar {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 36px;
    padding: 12px 36px;
    background: rgba(255, 255, 255, 0.12);
    backdrop-filter: blur(40px) saturate(180%);
    -webkit-backdrop-filter: blur(40px) saturate(180%);
    border-radius: 28px;
    border: 1px solid rgba(255, 255, 255, 0.18);
    box-shadow: 
        0 8px 32px rgba(0, 0, 0, 0.25),
        inset 0 1px 0 rgba(255, 255, 255, 0.25),
        inset 0 -1px 0 rgba(0, 0, 0, 0.1);
    pointer-events: auto;
}

.dock-app-item {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 4px;
    cursor: pointer;
    transition: transform 0.2s var(--ease);
}

.dock-app-item:active {
    transform: scale(0.9);
}

.dock-app-icon {
    width: 50px;
    height: 50px;
    background: rgba(255, 255, 255, 0.15);
    backdrop-filter: blur(10px);
    -webkit-backdrop-filter: blur(10px);
    border-radius: 14px;
    border: 1px solid rgba(255, 255, 255, 0.2);
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.2s var(--ease);
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
}

.dock-app-icon:hover {
    background: rgba(255, 255, 255, 0.25);
    transform: translateY(-2px);
}

.dock-app-icon svg {
    width: 24px;
    height: 24px;
    opacity: 0.9;
}

.dock-app-name {
    font-size: 10px;
    color: rgba(255, 255, 255, 0.85);
    text-shadow: 0 1px 3px rgba(0, 0, 0, 0.5);
}

/* ===== Modal Base ===== */
.modal {
    position: fixed;
    inset: 0;
    display: none;
    justify-content: center;
    align-items: center;
    z-index: 1000;
    padding: 20px;
}

.modal.active {
    display: flex;
}

.modal-overlay {
    position: absolute;
    inset: 0;
    background: rgba(0,0,0,0.8);
    backdrop-filter: blur(8px);
}

.modal-content {
    position: relative;
    width: 100%;
    max-width: 360px;
    max-height: 80vh;
    overflow-y: auto;
    animation: slideUp 0.4s var(--ease);
}

.modal-content.large {
    max-width: 400px;
}

.modal-content.small {
    max-width: 320px;
}

@keyframes slideUp {
    from { opacity: 0; transform: translateY(30px) scale(0.95); }
    to { opacity: 1; transform: translateY(0) scale(1); }
}

.glass-modal {
    background: rgba(20, 20, 20, 0.98);
    backdrop-filter: var(--glass-blur);
    border-radius: var(--radius-lg);
    border: 1px solid var(--glass-border);
}

.modal-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 16px 18px;
    border-bottom: 1px solid var(--glass-border);
    position: sticky;
    top: 0;
    background: rgba(20, 20, 20, 0.98);
    z-index: 10;
}

.modal-header h3 {
    font-size: 16px;
    font-weight: 500;
}

.modal-close {
    width: 30px;
    height: 30px;
    border: none;
    background: rgba(255,255,255,0.1);
    color: var(--text-secondary);
    border-radius: 50%;
    font-size: 18px;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
}

.modal-close:hover {
    background: rgba(255,100,100,0.3);
    color: #ff6b6b;
}

.modal-body {
    padding: 18px;
}

.modal-body.scrollable {
    max-height: calc(100vh - 80px);
    overflow-y: auto;
}

/* ===== 外观设置模态框 - 手机屏幕适配 ===== */
.appearance-modal-wrapper {
    padding: 0;
}

.appearance-modal-wrapper .modal-overlay {
    background: rgba(0, 0, 0, 0.95);
}

.appearance-modal-container {
    position: relative;
    width: 100%;
    max-width: var(--phone-width);
    height: 100%;
    max-height: var(--phone-height);
    background: rgba(15, 15, 15, 0.98);
    backdrop-filter: blur(20px);
    display: flex;
    flex-direction: column;
    overflow: hidden;
    animation: slideUp 0.4s var(--ease);
}

@media (min-width: 500px) {
    .appearance-modal-container {
        border-radius: 24px;
        height: auto;
        max-height: 90vh;
    }
}

.appearance-modal-container .modal-header {
    flex-shrink: 0;
    padding: 14px 16px;
    background: rgba(15, 15, 15, 0.98);
    border-bottom: 1px solid rgba(255,255,255,0.08);
}

.appearance-modal-container .modal-header h3 {
    font-size: 15px;
}

.appearance-modal-body {
    flex: 1;
    overflow-y: auto;
    overflow-x: hidden;
    padding: 12px;
    padding-bottom: 80px;
}

/* ===== Appearance Sections ===== */
.appearance-section {
    margin-bottom: 16px;
}

.appearance-section-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 10px 0;
    cursor: pointer;
    border-bottom: 1px solid rgba(255,255,255,0.08);
    user-select: none;
}

.appearance-section-header span {
    font-size: 13px;
    color: var(--text-primary);
    font-weight: 500;
}

.toggle-icon {
    font-size: 10px;
    color: var(--text-muted);
    transition: transform 0.3s ease;
}

.toggle-icon.expanded {
    transform: rotate(180deg);
}

.appearance-section-panel {
    max-height: 0;
    overflow: hidden;
    transition: max-height 0.3s ease;
}

.appearance-section-panel.expanded {
    max-height: 300px;
    padding-top: 10px;
}

.appearance-section-title {
    font-size: 13px;
    color: var(--text-primary);
    font-weight: 500;
    margin-bottom: 10px;
    padding-bottom: 6px;
    border-bottom: 1px solid rgba(255,255,255,0.08);
}

/* ===== Saved Themes List ===== */
.saved-themes-list {
    max-height: 150px;
    overflow-y: auto;
    margin-bottom: 8px;
}

.saved-theme-item {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 8px 10px;
    background: rgba(255,255,255,0.04);
    border-radius: 6px;
    margin-bottom: 4px;
    cursor: pointer;
    transition: background 0.2s;
}

.saved-theme-item:hover {
    background: rgba(255,255,255,0.08);
}

.saved-theme-item .theme-name {
    flex: 1;
    font-size: 12px;
    color: var(--text-primary);
}

.saved-theme-item .theme-delete {
    width: 20px;
    height: 20px;
    border: none;
    background: none;
    color: var(--text-muted);
    cursor: pointer;
    font-size: 14px;
    padding: 0;
    display: flex;
    align-items: center;
    justify-content: center;
}

.saved-theme-item .theme-delete:hover {
    color: #f88;
}

.save-theme-row {
    display: flex;
    gap: 6px;
}

.save-theme-row input {
    flex: 1;
    padding: 8px 10px;
    background: rgba(255,255,255,0.06);
    border: 1px solid rgba(255,255,255,0.1);
    border-radius: 6px;
    color: var(--text-primary);
    font-size: 12px;
    outline: none;
}

.btn-compact {
    padding: 8px 14px;
    background: rgba(255,255,255,0.1);
    border: none;
    border-radius: 6px;
    color: var(--text-primary);
    font-size: 12px;
    cursor: pointer;
    white-space: nowrap;
}

.btn-compact:hover {
    background: rgba(255,255,255,0.15);
}

/* ===== Wallpaper Grid Compact ===== */
.wallpaper-grid-compact {
    display: flex;
    gap: 8px;
    overflow-x: auto;
    padding-bottom: 6px;
    -webkit-overflow-scrolling: touch;
}

.wallpaper-grid-compact::-webkit-scrollbar {
    height: 3px;
}

.wallpaper-grid-compact::-webkit-scrollbar-thumb {
    background: rgba(255,255,255,0.2);
    border-radius: 2px;
}

.wallpaper-item-compact {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 4px;
    cursor: pointer;
    flex-shrink: 0;
}

.wallpaper-thumb {
    width: 50px;
    height: 80px;
    background: linear-gradient(135deg, #222, #111);
    border-radius: 8px;
    border: 1px solid rgba(255,255,255,0.1);
    display: flex;
    align-items: center;
    justify-content: center;
    overflow: hidden;
    background-size: cover;
    background-position: center;
    transition: border-color 0.2s, transform 0.2s;
}

.wallpaper-thumb span {
    font-size: 9px;
    color: var(--text-muted);
}

.wallpaper-item-compact:active .wallpaper-thumb {
    transform: scale(0.95);
    border-color: var(--accent);
}

.wallpaper-name {
    font-size: 9px;
    color: var(--text-muted);
    text-align: center;
}

/* ===== App Icons Grid Compact ===== */
.app-icons-grid-compact {
    display: grid;
    grid-template-columns: repeat(6, 1fr);
    gap: 6px;
}

.app-icon-edit-item {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 3px;
    cursor: pointer;
    padding: 4px 2px;
    border-radius: 6px;
    transition: background 0.2s;
}

.app-icon-edit-item:active {
    background: rgba(255,255,255,0.08);
}

.app-icon-edit-item .icon-preview {
    width: 40px;
    height: 40px;
    border-radius: 10px;
    background: #222;
    overflow: hidden;
}

.app-icon-edit-item .icon-preview img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.app-icon-edit-item span {
    font-size: 9px;
    color: var(--text-muted);
    text-align: center;
    max-width: 100%;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
    line-height: 1.1;
}

/* ===== Widget Images Grid Compact ===== */
.widget-images-grid-compact {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
    gap: 6px;
}

.widget-image-edit-item {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 3px;
    cursor: pointer;
    padding: 4px 2px;
    border-radius: 6px;
    transition: background 0.2s;
}

.widget-image-edit-item:active {
    background: rgba(255,255,255,0.08);
}

.widget-image-edit-item .widget-preview {
    width: 44px;
    height: 44px;
    border-radius: 8px;
    background: #222;
    overflow: hidden;
}

.widget-image-edit-item .widget-preview img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.widget-image-edit-item span {
    font-size: 9px;
    color: var(--text-muted);
    text-align: center;
    max-width: 100%;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
    line-height: 1.1;
}

/* ===== Appearance Actions ===== */
.appearance-actions {
    display: flex;
    gap: 10px;
    margin-top: 16px;
    padding-top: 12px;
    border-top: 1px solid rgba(255,255,255,0.08);
}

.appearance-actions .btn {
    flex: 1;
    padding: 12px;
    font-size: 13px;
}

/* ===== Form ===== */
.form-group {
    margin-bottom: 14px;
}

.form-group label {
    display: block;
    font-size: 12px;
    color: var(--text-secondary);
    margin-bottom: 6px;
}

.form-group input,
.form-group select,
.form-group textarea {
    width: 100%;
    padding: 10px 12px;
    background: rgba(255,255,255,0.08);
    border: 1px solid var(--glass-border);
    border-radius: var(--radius-xs);
    color: var(--text-primary);
    font-size: 13px;
    outline: none;
}

.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
    border-color: var(--accent);
}

.form-group input::placeholder,
.form-group textarea::placeholder {
    color: var(--text-muted);
}

.form-group input[type="range"] {
    padding: 0;
    background: transparent;
    border: none;
    height: 6px;
}

.input-with-btn {
    display: flex;
    gap: 6px;
}

.input-with-btn input,
.input-with-btn select {
    flex: 1;
}

.icon-btn {
    width: 42px;
    height: 42px;
    border: none;
    background: rgba(255,255,255,0.1);
    border-radius: var(--radius-xs);
    font-size: 16px;
    cursor: pointer;
    flex-shrink: 0;
    color: var(--text-secondary);
}

/* ===== Models Dropdown ===== */
.models-dropdown {
    max-height: 150px;
    overflow-y: auto;
    background: rgba(30,30,30,0.95);
    border: 1px solid var(--glass-border);
    border-radius: var(--radius-xs);
    margin-top: 4px;
    display: none;
}

.models-dropdown.show {
    display: block;
}

.model-option {
    padding: 8px 12px;
    font-size: 12px;
    color: var(--text-secondary);
    cursor: pointer;
    transition: background 0.2s;
}

.model-option:hover {
    background: rgba(255,255,255,0.1);
    color: var(--text-primary);
}

.form-actions {
    display: flex;
    gap: 10px;
    margin-top: 18px;
    flex-wrap: wrap;
}

.btn {
    padding: 10px 18px;
    border: none;
    border-radius: var(--radius-xs);
    font-size: 13px;
    font-weight: 500;
    cursor: pointer;
    flex: 1;
    transition: all 0.2s var(--ease);
}

.btn.full-width {
    width: 100%;
}

.btn.primary {
    background: linear-gradient(135deg, #666, #444);
    color: white;
}

.btn.secondary {
    background: rgba(255,255,255,0.12);
    color: var(--text-primary);
}

.btn:hover {
    transform: translateY(-2px);
}

.api-status {
    margin-top: 14px;
    padding: 10px;
    border-radius: var(--radius-xs);
    text-align: center;
    font-size: 12px;
    display: none;
}

.api-status.success {
    display: block;
    background: rgba(100, 200, 100, 0.2);
    color: #8f8;
}

.api-status.error {
    display: block;
    background: rgba(255, 100, 100, 0.2);
    color: #f88;
}

.api-status.loading {
    display: block;
    background: rgba(100, 100, 255, 0.2);
    color: #88f;
}

/* ===== Saved Configs ===== */
.saved-configs-list {
    max-height: 120px;
    overflow-y: auto;
    margin-bottom: 10px;
}

.saved-config-item {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 8px 10px;
    background: rgba(255,255,255,0.05);
    border-radius: var(--radius-xs);
    margin-bottom: 6px;
    cursor: pointer;
    transition: background 0.2s;
}

.saved-config-item:hover {
    background: rgba(255,255,255,0.1);
}

.saved-config-item .config-name {
    flex: 1;
    font-size: 12px;
    color: var(--text-primary);
}

.saved-config-item .config-delete {
    width: 20px;
    height: 20px;
    border: none;
    background: none;
    color: var(--text-muted);
    cursor: pointer;
    font-size: 14px;
}

.saved-config-item .config-delete:hover {
    color: #f88;
}

/* ===== Divider ===== */
.divider-text {
    text-align: center;
    color: var(--text-muted);
    font-size: 11px;
    margin: 14px 0;
    position: relative;
}

.divider-text::before,
.divider-text::after {
    content: '';
    position: absolute;
    top: 50%;
    width: 40%;
    height: 1px;
    background: var(--glass-border);
}

.divider-text::before {
    left: 0;
}

.divider-text::after {
    right: 0;
}

.hint-text {
    font-size: 11px;
    color: var(--text-muted);
    margin-bottom: 10px;
}

/* ===== Current Image Preview ===== */
.current-image-preview {
    width: 100%;
    height: 120px;
    background: rgba(255,255,255,0.05);
    border-radius: var(--radius-sm);
    margin-bottom: 14px;
    display: flex;
    align-items: center;
    justify-content: center;
    overflow: hidden;
}

.current-image-preview img {
    max-width: 100%;
    max-height: 100%;
    object-fit: contain;
}

.current-image-preview .no-image {
    color: var(--text-muted);
    font-size: 12px;
}

/* ===== Calendar styles ===== */
.calendar-nav-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 14px;
}

.calendar-month-title {
    font-size: 15px;
    font-weight: 500;
}

.nav-btn {
    width: 30px;
    height: 30px;
    border: none;
    background: rgba(255,255,255,0.1);
    color: var(--text-primary);
    border-radius: 50%;
    font-size: 16px;
    cursor: pointer;
}

.calendar-weekdays {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    text-align: center;
    margin-bottom: 6px;
}

.calendar-weekdays span {
    font-size: 10px;
    color: var(--text-muted);
    padding: 4px 0;
}

.calendar-days {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    gap: 3px;
    margin-bottom: 16px;
}

.calendar-day {
    aspect-ratio: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 12px;
    color: var(--text-secondary);
    border-radius: var(--radius-xs);
    cursor: pointer;
    position: relative;
}

.calendar-day:hover {
    background: rgba(255,255,255,0.1);
}

.calendar-day.today {
    background: var(--accent);
    color: white;
    font-weight: 600;
}

.calendar-day.selected {
    border: 2px solid var(--accent);
}

.calendar-day.other-month {
    opacity: 0.3;
}

.calendar-day.has-event::after {
    content: '';
    position: absolute;
    bottom: 2px;
    width: 4px;
    height: 4px;
    background: var(--accent);
    border-radius: 50%;
}

.todo-section, .special-dates-section {
    margin-top: 16px;
    padding-top: 14px;
    border-top: 1px solid var(--glass-border);
}

.todo-section h4, .special-dates-section h4 {
    font-size: 13px;
    margin-bottom: 10px;
}

.todo-list, .special-list {
    max-height: 120px;
    overflow-y: auto;
    margin-bottom: 10px;
}

.todo-item, .special-item {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 8px;
    background: rgba(255,255,255,0.05);
    border-radius: var(--radius-xs);
    margin-bottom: 6px;
}

.todo-check {
    width: 18px;
    height: 18px;
    border: 2px solid var(--glass-border);
    border-radius: 50%;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
}

.todo-check.done {
    background: var(--accent);
    border-color: var(--accent);
}

.todo-check.done::after {
    content: '✓';
    color: white;
    font-size: 10px;
}

.todo-text, .special-text {
    flex: 1;
    font-size: 12px;
}

.todo-item.completed .todo-text {
    text-decoration: line-through;
    opacity: 0.5;
}

.todo-time {
    font-size: 10px;
    color: var(--text-muted);
}

.todo-delete, .special-delete {
    width: 22px;
    height: 22px;
    border: none;
    background: none;
    color: var(--text-muted);
    cursor: pointer;
    font-size: 14px;
}

.add-todo-form, .add-special-form, .add-entry-form {
    display: flex;
    gap: 6px;
    flex-wrap: wrap;
}

.add-todo-form input[type="text"],
.add-special-form input[type="text"],
.add-entry-form input[type="text"] {
    flex: 1;
    min-width: 100px;
    padding: 8px 10px;
    background: rgba(255,255,255,0.08);
    border: 1px solid var(--glass-border);
    border-radius: var(--radius-xs);
    color: var(--text-primary);
    font-size: 12px;
    outline: none;
}

.add-todo-form input[type="time"],
.add-special-form input[type="date"] {
    width: 90px;
    padding: 8px 10px;
    background: rgba(255,255,255,0.08);
    border: 1px solid var(--glass-border);
    border-radius: var(--radius-xs);
    color: var(--text-primary);
    font-size: 12px;
    outline: none;
}

.add-entry-form {
    flex-direction: column;
}

.add-entry-form textarea {
    resize: vertical;
    padding: 8px 10px;
    background: rgba(255,255,255,0.08);
    border: 1px solid var(--glass-border);
    border-radius: var(--radius-xs);
    color: var(--text-primary);
    font-size: 12px;
    outline: none;
}

/* ===== Clock Modal ===== */
.clock-display {
    text-align: center;
    padding: 20px 0;
    margin-bottom: 20px;
    background: rgba(255,255,255,0.05);
    border-radius: var(--radius-md);
}

.clock-time {
    font-size: 48px;
    font-weight: 200;
    color: var(--text-primary);
    letter-spacing: 2px;
}

.clock-date {
    font-size: 14px;
    color: var(--text-secondary);
    margin-top: 8px;
}

.alarms-section {
    margin-bottom: 20px;
}

.alarms-section h4 {
    font-size: 13px;
    color: var(--text-primary);
    margin-bottom: 10px;
}

.alarms-list {
    max-height: 150px;
    overflow-y: auto;
}

.alarm-item {
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 12px;
    background: rgba(255,255,255,0.05);
    border-radius: var(--radius-sm);
    margin-bottom: 8px;
}

.alarm-time {
    font-size: 20px;
    font-weight: 500;
    color: var(--text-primary);
}

.alarm-info {
    flex: 1;
    display: flex;
    flex-direction: column;
    gap: 2px;
}

.alarm-goal {
    font-size: 12px;
    color: var(--text-secondary);
}

.alarm-ringtone-name {
    font-size: 10px;
    color: var(--text-muted);
}

.alarm-toggle {
    width: 44px;
    height: 24px;
    background: rgba(255,255,255,0.1);
    border-radius: 12px;
    cursor: pointer;
    position: relative;
    transition: background 0.3s;
}

.alarm-toggle.active {
    background: var(--accent);
}

.alarm-toggle::after {
    content: '';
    position: absolute;
    top: 2px;
    left: 2px;
    width: 20px;
    height: 20px;
    background: white;
    border-radius: 50%;
    transition: left 0.3s;
}

.alarm-toggle.active::after {
    left: 22px;
}

.alarm-delete {
    width: 24px;
    height: 24px;
    border: none;
    background: none;
    color: var(--text-muted);
    cursor: pointer;
    font-size: 16px;
}

.alarm-delete:hover {
    color: #f88;
}

.add-alarm-form {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-bottom: 20px;
}

.add-alarm-form input {
    flex: 1;
    min-width: 80px;
    padding: 10px;
    background: rgba(255,255,255,0.08);
    border: 1px solid var(--glass-border);
    border-radius: var(--radius-xs);
    color: var(--text-primary);
    font-size: 12px;
    outline: none;
}

/* ===== 可折叠铃声区域 ===== */
.ringtone-section {
    border-top: 1px solid var(--glass-border);
    margin-top: 10px;
}

.ringtone-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 14px 0;
    cursor: pointer;
    user-select: none;
}

.ringtone-header h4 {
    font-size: 14px;
    color: var(--text-primary);
    margin: 0;
}

.ringtone-toggle-icon {
    font-size: 12px;
    color: var(--text-secondary);
    transition: transform 0.3s ease;
}

.ringtone-toggle-icon.expanded {
    transform: rotate(180deg);
}

.ringtone-panel {
    max-height: 0;
    overflow: hidden;
    transition: max-height 0.3s ease, padding 0.3s ease;
}

.ringtone-panel.expanded {
    max-height: 500px;
    padding-bottom: 10px;
}

.ringtone-hint {
    font-size: 11px;
    color: var(--text-muted);
    margin-bottom: 12px;
}

.ringtones-list {
    display: flex;
    flex-direction: column;
    gap: 8px;
    margin-bottom: 16px;
}

.ringtone-item {
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 12px;
    background: rgba(255,255,255,0.05);
    border-radius: var(--radius-sm);
    border: 2px solid transparent;
    cursor: pointer;
    transition: all 0.2s ease;
}

.ringtone-item:hover {
    background: rgba(255,255,255,0.08);
}

.ringtone-item.selected {
    border-color: var(--accent);
    background: rgba(255,255,255,0.1);
}

.ringtone-icon {
    width: 36px;
    height: 36px;
    background: rgba(255,255,255,0.1);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 16px;
    flex-shrink: 0;
}

.ringtone-info {
    flex: 1;
    display: flex;
    flex-direction: column;
    gap: 2px;
    min-width: 0;
}

.ringtone-name {
    font-size: 13px;
    color: var(--text-primary);
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
}

.ringtone-type {
    font-size: 10px;
    color: var(--text-muted);
}

.ringtone-play-btn {
    width: 32px;
    height: 32px;
    border: none;
    background: rgba(255,255,255,0.1);
    border-radius: 50%;
    color: var(--text-primary);
    cursor: pointer;
    font-size: 14px;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.2s ease;
    flex-shrink: 0;
}

.ringtone-play-btn:hover {
    background: rgba(255,255,255,0.2);
    transform: scale(1.05);
}

.ringtone-play-btn.playing {
    background: var(--accent);
    color: white;
    animation: pulse-glow 1s ease-in-out infinite;
}

.ringtone-play-btn.loading {
    background: rgba(255,255,255,0.2);
    pointer-events: none;
}

@keyframes pulse-glow {
    0%, 100% { box-shadow: 0 0 0 0 rgba(102, 102, 102, 0.4); }
    50% { box-shadow: 0 0 0 8px rgba(102, 102, 102, 0); }
}

.ringtone-delete-btn {
    width: 28px;
    height: 28px;
    border: none;
    background: none;
    color: var(--text-muted);
    cursor: pointer;
    font-size: 16px;
    display: flex;
    align-items: center;
    justify-content: center;
    opacity: 0;
    transition: opacity 0.2s;
    flex-shrink: 0;
}

.ringtone-item:hover .ringtone-delete-btn {
    opacity: 1;
}

.ringtone-delete-btn:hover {
    color: #f88;
}

.add-ringtone-section {
    border-top: 1px solid rgba(255,255,255,0.1);
    padding-top: 14px;
}

.add-ringtone-title {
    font-size: 12px;
    color: var(--text-secondary);
    margin-bottom: 10px;
}

.add-ringtone-form {
    display: flex;
    flex-direction: column;
    gap: 8px;
}

.add-ringtone-form input {
    width: 100%;
    padding: 10px 12px;
    background: rgba(255,255,255,0.08);
    border: 1px solid var(--glass-border);
    border-radius: var(--radius-xs);
    color: var(--text-primary);
    font-size: 12px;
    outline: none;
}

.add-ringtone-form input:focus {
    border-color: var(--accent);
}

.ringtone-btn-row {
    display: flex;
    gap: 8px;
}

.ringtone-btn-row .btn {
    flex: 1;
    padding: 10px 12px;
    font-size: 12px;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 4px;
}

/* ===== Alarm Alert ===== */
.alarm-alert {
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,0.9);
    display: none;
    justify-content: center;
    align-items: center;
    z-index: 2000;
}

.alarm-alert.active {
    display: flex;
}

.alarm-alert-content {
    background: rgba(30,30,30,0.95);
    backdrop-filter: blur(20px);
    border-radius: var(--radius-lg);
    padding: 40px;
    text-align: center;
    animation: pulse 1s ease-in-out infinite;
}

@keyframes pulse {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.05); }
}

.alarm-icon {
    font-size: 60px;
    margin-bottom: 20px;
    color: var(--text-primary);
}

.alarm-goal-text {
    font-size: 18px;
    color: var(--text-primary);
    margin-bottom: 24px;
}

/* ===== Worldbook ===== */
.worldbook-list {
    max-height: 250px;
    overflow-y: auto;
    margin-bottom: 14px;
}

.worldbook-entry {
    background: rgba(255,255,255,0.05);
    border-radius: var(--radius-sm);
    padding: 12px;
    margin-bottom: 8px;
}

.worldbook-entry .keyword {
    font-size: 13px;
    font-weight: 500;
    color: var(--text-primary);
    margin-bottom: 6px;
}

.worldbook-entry .content {
    font-size: 11px;
    color: var(--text-secondary);
    line-height: 1.5;
}

.worldbook-entry .actions {
    display: flex;
    justify-content: flex-end;
    gap: 8px;
    margin-top: 8px;
}

.worldbook-entry .actions button {
    padding: 4px 10px;
    border: none;
    border-radius: var(--radius-xs);
    font-size: 11px;
    cursor: pointer;
    background: rgba(255,100,100,0.2);
    color: #f88;
}

/* ===== Wechat Modal ===== */
.wechat-modal .modal-overlay {
    background: #000;
}

.wechat-container {
    position: absolute;
    inset: 0;
    display: flex;
    flex-direction: column;
    background: linear-gradient(180deg, #1a1a1a 0%, #111 100%);
}

.wechat-header {
    display: flex;
    align-items: center;
    padding: 12px 16px;
    background: rgba(0,0,0,0.5);
    border-bottom: 1px solid var(--glass-border);
    gap: 12px;
}

.wechat-back {
    width: 32px;
    height: 32px;
    border: none;
    background: none;
    color: var(--text-primary);
    cursor: pointer;
}

.wechat-back svg {
    width: 24px;
    height: 24px;
}

.wechat-contact-info {
    flex: 1;
    display: flex;
    align-items: center;
    gap: 10px;
}

.wechat-avatar {
    width: 36px;
    height: 36px;
    border-radius: 50%;
    overflow: hidden;
    position: relative;
    cursor: pointer;
    background: rgba(255,255,255,0.1);
}

.wechat-avatar img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.wechat-name {
    font-size: 15px;
    color: var(--text-primary);
    outline: none;
}

.wechat-menu {
    width: 32px;
    height: 32px;
    border: none;
    background: none;
    color: var(--text-primary);
    font-size: 16px;
    cursor: pointer;
}

.wechat-messages {
    flex: 1;
    padding: 16px;
    overflow-y: auto;
    display: flex;
    flex-direction: column;
    gap: 12px;
}

.msg-date {
    text-align: center;
    font-size: 11px;
    color: var(--text-muted);
    padding: 8px 0;
}

.chat-msg {
    max-width: 75%;
    display: flex;
    flex-direction: column;
    gap: 4px;
}

.chat-msg.sent {
    align-self: flex-end;
}

.chat-msg.received {
    align-self: flex-start;
}

.msg-bubble {
    padding: 10px 14px;
    border-radius: 16px;
    font-size: 14px;
    line-height: 1.5;
}

.chat-msg.sent .msg-bubble {
    background: linear-gradient(135deg, #666, #444);
    color: white;
    border-bottom-right-radius: 4px;
}

.chat-msg.received .msg-bubble {
    background: rgba(255,255,255,0.1);
    color: var(--text-primary);
    border-bottom-left-radius: 4px;
}

.msg-time {
    font-size: 10px;
    color: var(--text-muted);
}

.chat-msg.sent .msg-time {
    text-align: right;
}

.wechat-input-bar {
    display: flex;
    align-items: center;
    padding: 10px 12px;
    padding-bottom: calc(var(--safe-bottom) + 10px);
    background: rgba(0,0,0,0.5);
    border-top: 1px solid var(--glass-border);
    gap: 8px;
}

.wechat-input-bar .input-btn {
    width: 36px;
    height: 36px;
    border: none;
    background: none;
    color: var(--text-secondary);
    font-size: 18px;
    cursor: pointer;
}

.wechat-input-bar input {
    flex: 1;
    padding: 10px 14px;
    background: rgba(255,255,255,0.08);
    border: none;
    border-radius: 20px;
    color: var(--text-primary);
    font-size: 14px;
    outline: none;
}

.send-btn {
    padding: 8px 16px;
    background: linear-gradient(135deg, #666, #444);
    border: none;
    border-radius: 20px;
    color: white;
    font-size: 13px;
    font-weight: 500;
    cursor: pointer;
}

/* ===== Album Modal ===== */
.album-categories {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-bottom: 10px;
}

.category-tag {
    padding: 6px 14px;
    background: rgba(255,255,255,0.08);
    border-radius: 20px;
    font-size: 12px;
    color: var(--text-secondary);
    cursor: pointer;
}

.category-tag.active {
    background: var(--accent);
    color: white;
}

.add-category-row {
    display: flex;
    gap: 8px;
    margin-bottom: 14px;
}

.add-category-row input {
    flex: 1;
    padding: 8px 12px;
    background: rgba(255,255,255,0.08);
    border: 1px solid var(--glass-border);
    border-radius: var(--radius-xs);
    color: var(--text-primary);
    font-size: 12px;
    outline: none;
}

.btn-small {
    width: 36px;
    height: 36px;
    border: none;
    background: var(--accent);
    color: white;
    border-radius: var(--radius-xs);
    font-size: 18px;
    cursor: pointer;
}

.album-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 6px;
    max-height: 250px;
    overflow-y: auto;
    margin-bottom: 14px;
}

.album-item {
    aspect-ratio: 1;
    border-radius: var(--radius-xs);
    overflow: hidden;
    position: relative;
}

.album-item img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    cursor: pointer;
}

.album-item .delete-btn {
    position: absolute;
    top: 4px;
    right: 4px;
    width: 20px;
    height: 20px;
    border: none;
    background: rgba(0,0,0,0.7);
    color: white;
    border-radius: 50%;
    font-size: 14px;
    cursor: pointer;
    opacity: 0;
    transition: opacity 0.2s;
}

.album-item:hover .delete-btn {
    opacity: 1;
}

.album-empty {
    grid-column: 1 / -1;
    text-align: center;
    padding: 30px;
    color: var(--text-muted);
    font-size: 13px;
}

.album-upload-row {
    display: flex;
    gap: 10px;
}

.album-upload-row select {
    flex: 1;
    padding: 10px 12px;
    background: rgba(255,255,255,0.08);
    border: 1px solid var(--glass-border);
    border-radius: var(--radius-xs);
    color: var(--text-primary);
    font-size: 13px;
}

/* ===== Toast ===== */
.toast {
    position: fixed;
    bottom: 100px;
    left: 50%;
    transform: translateX(-50%) translateY(20px);
    padding: 12px 24px;
    background: rgba(0,0,0,0.9);
    backdrop-filter: blur(10px);
    border-radius: 30px;
    color: white;
    font-size: 13px;
    opacity: 0;
    pointer-events: none;
    transition: all 0.3s var(--ease);
    z-index: 3000;
}

.toast.show {
    opacity: 1;
    transform: translateX(-50%) translateY(0);
}

/* ===== Scrollbar ===== */
::-webkit-scrollbar {
    width: 4px;
}

::-webkit-scrollbar-track {
    background: transparent;
}

::-webkit-scrollbar-thumb {
    background: rgba(255,255,255,0.2);
    border-radius: 2px;
}

/* ===== Responsive ===== */
@media (max-width: 430px) {
    .modal {
        padding: 0;
    }
    
    .modal-content {
        max-width: 100%;
        max-height: 100%;
        height: 100%;
        border-radius: 0;
    }
    
    .modal-content.large,
    .modal-content.small {
        max-width: 100%;
    }
    
    .glass-modal {
        border-radius: 0;
    }
    
    .appearance-modal-container {
        border-radius: 0;
        max-height: 100%;
        height: 100%;
    }
}

@media (max-width: 380px) {
    .time-display {
        font-size: 42px;
    }
    
    .weekday-en {
        font-size: 22px;
    }
    
    .calendar-day-large {
        font-size: 40px;
    }
    
    .lock-time {
        font-size: 56px;
    }
    
    .app-icons-grid-compact {
        grid-template-columns: repeat(5, 1fr);
    }
    
    .widget-images-grid-compact {
        grid-template-columns: repeat(4, 1fr);
    }
    
    .dock-glass-bar {
        padding: 10px 24px;
        gap: 28px;
    }
    
    .dock-app-icon {
        width: 44px;
        height: 44px;
    }
    
    .app-icon-wrapper {
        width: 48px;
        height: 48px;
    }
    
    .tool-item .app-icon-wrapper,
    .apps-grid-2x2 .app-icon-wrapper {
        width: 48px;
        height: 48px;
    }
    
    .page-3 .page-content {
        padding-bottom: 90px;
    }
}

@media (max-width: 340px) {
    .app-icons-grid-compact {
        grid-template-columns: repeat(4, 1fr);
    }
    
    .widget-images-grid-compact {
        grid-template-columns: repeat(3, 1fr);
    }
}
/* ===== WeChat App Styles ===== */
.wechat-modal .modal-overlay {
    background: #000;
}

.wechat-app-container {
    position: fixed;
    top: 0;
    left: 50%;
    transform: translateX(-50%);
    width: 100%;
    max-width: 430px;
    height: 100%;
    max-height: 932px;
    background: #f0f0f0;
    display: flex;
    flex-direction: column;
    overflow: hidden;
    z-index: 10000;
}

@media (min-width: 500px) {
    .wechat-app-container {
        top: 50%;
        transform: translate(-50%, -50%);
        border-radius: 24px;
    }
}

.wechat-screen {
    position: absolute;
    inset: 0;
    display: flex;
    flex-direction: column;
    background: #f0f0f0;
}

.wechat-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 12px 16px;
    background: #ededed;
    border-bottom: 1px solid #d0d0d0;
    flex-shrink: 0;
}

.wechat-header h3 {
    font-size: 17px;
    font-weight: 500;
    color: #000;
    margin: 0;
    cursor: pointer;
}

.wechat-header-btns {
    display: flex;
    gap: 12px;
}

.icon-btn-wechat {
    width: 28px;
    height: 28px;
    border: none;
    background: none;
    cursor: pointer;
    padding: 0;
    display: flex;
    align-items: center;
    justify-content: center;
}

.icon-btn-wechat svg {
    width: 22px;
    height: 22px;
    color: #000;
}

/* Chat List */
.wechat-chat-list {
    flex: 1;
    overflow-y: auto;
    background: #fff;
}

.chat-list-item {
    display: flex;
    align-items: center;
    padding: 12px 16px;
    border-bottom: 1px solid #e5e5e5;
    cursor: pointer;
    transition: background 0.2s;
    position: relative;
}

.chat-list-item:active {
    background: #e8e8e8;
}

.chat-item-avatar {
    width: 48px;
    height: 48px;
    border-radius: 6px;
    overflow: hidden;
    background: #ccc;
    flex-shrink: 0;
    margin-right: 12px;
}

.chat-item-avatar img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.chat-item-content {
    flex: 1;
    min-width: 0;
    display: flex;
    flex-direction: column;
    gap: 4px;
}

.chat-item-top {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.chat-item-name {
    font-size: 16px;
    font-weight: 500;
    color: #000;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
}

.chat-item-time {
    font-size: 12px;
    color: #999;
    flex-shrink: 0;
    margin-left: 8px;
}

.chat-item-preview {
    font-size: 14px;
    color: #999;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
}

.chat-item-badge {
    position: absolute;
    top: 12px;
    right: 16px;
    min-width: 18px;
    height: 18px;
    background: #ff3b30;
    border-radius: 9px;
    color: #fff;
    font-size: 12px;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 0 5px;
}

/* Contacts */
.wechat-contacts-list {
    flex: 1;
    overflow-y: auto;
    background: #fff;
}

.contact-group-header {
    padding: 8px 16px;
    background: #f0f0f0;
    font-size: 14px;
    font-weight: 500;
    color: #666;
    position: sticky;
    top: 0;
    z-index: 1;
}

.contact-item {
    display: flex;
    align-items: center;
    padding: 12px 16px;
    border-bottom: 1px solid #e5e5e5;
    cursor: pointer;
    transition: background 0.2s;
}

.contact-item:active {
    background: #e8e8e8;
}

.contact-item-avatar {
    width: 42px;
    height: 42px;
    border-radius: 6px;
    overflow: hidden;
    background: #ccc;
    flex-shrink: 0;
    margin-right: 12px;
}

.contact-item-avatar img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.contact-item-name {
    font-size: 16px;
    color: #000;
}

/* Bottom Navigation */
.wechat-bottom-nav {
    display: flex;
    background: #f7f7f7;
    border-top: 1px solid #d0d0d0;
    padding: 6px 0 calc(env(safe-area-inset-bottom, 0px) + 6px);
    flex-shrink: 0;
}

.wechat-bottom-nav .nav-item {
    flex: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 4px;
    cursor: pointer;
    padding: 4px 0;
    transition: all 0.2s;
}

.wechat-bottom-nav .nav-item svg {
    width: 24px;
    height: 24px;
    color: #999;
}

.wechat-bottom-nav .nav-item span {
    font-size: 11px;
    color: #999;
}

.wechat-bottom-nav .nav-item.active svg {
    color: #07c160;
}

.wechat-bottom-nav .nav-item.active span {
    color: #07c160;
}

/* Placeholder */
.wechat-placeholder {
    flex: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    color: #999;
    font-size: 14px;
    text-align: center;
}

/* Chat Screen */
.wechat-chat-screen {
    background: #f5f5f5;
}

.wechat-chat-header {
    display: flex;
    align-items: center;
    padding: 10px 16px;
    background: #ededed;
    border-bottom: 1px solid #d0d0d0;
    flex-shrink: 0;
    gap: 12px;
}

.back-btn, .more-btn {
    width: 32px;
    height: 32px;
    border: none;
    background: none;
    cursor: pointer;
    padding: 0;
    display: flex;
    align-items: center;
    justify-content: center;
}

.back-btn svg, .more-btn svg {
    width: 24px;
    height: 24px;
    color: #000;
}

.chat-header-info {
    flex: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
}

.chat-header-name {
    font-size: 16px;
    font-weight: 500;
    color: #000;
}

.chat-header-status {
    font-size: 12px;
    color: #999;
    margin-top: 2px;
}

.chat-header-status.typing {
    color: #07c160;
}

/* Messages Area */
.wechat-messages-area {
    flex: 1;
    overflow-y: auto;
    padding: 16px;
    display: flex;
    flex-direction: column;
    gap: 8px;
    background-size: cover;
    background-position: center;
}

.message-wrapper {
    display: flex;
    gap: 8px;
    max-width: 75%;
    align-items: flex-end;
}

.message-wrapper.sent {
    align-self: flex-end;
    flex-direction: row-reverse;
}

.message-wrapper.received {
    align-self: flex-start;
}

.message-avatar {
    width: 38px;
    height: 38px;
    border-radius: 4px;
    overflow: hidden;
    background: #ccc;
    flex-shrink: 0;
}

.message-avatar img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.message-bubble {
    padding: 10px 14px;
    border-radius: 6px;
    font-size: 15px;
    line-height: 1.5;
    word-wrap: break-word;
    position: relative;
    max-width: 100%;
}

.message-wrapper.sent .message-bubble {
    background: #95ec69;
    color: #000;
    border-top-right-radius: 2px;
}

.message-wrapper.received .message-bubble {
    background: #fff;
    color: #000;
    border-top-left-radius: 2px;
}

.message-time {
    font-size: 11px;
    color: #999;
    text-align: center;
    margin: 8px 0;
}

/* Input Area */
.wechat-input-area {
    display: flex;
    align-items: center;
    padding: 10px 12px;
    padding-bottom: calc(env(safe-area-inset-bottom, 0px) + 10px);
    background: #f5f5f5;
    border-top: 1px solid #d0d0d0;
    gap: 8px;
    flex-shrink: 0;
}

.input-tool-btn {
    width: 32px;
    height: 32px;
    border: none;
    background: none;
    cursor: pointer;
    padding: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
}

.input-tool-btn svg {
    width: 24px;
    height: 24px;
    color: #666;
}

.chat-input {
    flex: 1;
    padding: 8px 12px;
    border: 1px solid #d0d0d0;
    border-radius: 6px;
    font-size: 15px;
    background: #fff;
    outline: none;
    color: #000;
}

.send-btn-wechat {
    width: 32px;
    height: 32px;
    border: none;
    background: #07c160;
    border-radius: 6px;
    cursor: pointer;
    padding: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
}

.send-btn-wechat svg {
    width: 18px;
    height: 18px;
    color: #fff;
}

/* Chat Menu Panel */
.chat-menu-panel {
    background: #f5f5f5;
    border-top: 1px solid #d0d0d0;
    padding: 16px;
    padding-bottom: calc(env(safe-area-inset-bottom, 0px) + 16px);
}

.chat-menu-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 16px;
}

.chat-menu-item {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 8px;
    cursor: pointer;
}

.menu-icon {
    width: 54px;
    height: 54px;
    background: #fff;
    border-radius: 8px;
    border: 1px solid #e0e0e0;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 18px;
    font-weight: 500;
    color: #333;
}

.chat-menu-item span {
    font-size: 12px;
    color: #666;
}

/* Character Create Modal */
.char-create-modal {
    position: absolute;
    inset: 0;
    background: rgba(0, 0, 0, 0.5);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 100;
}

.char-create-content {
    width: 90%;
    max-width: 360px;
    max-height: 80vh;
    background: #fff;
    border-radius: 12px;
    overflow: hidden;
    display: flex;
    flex-direction: column;
}

.modal-header-simple {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 14px 16px;
    border-bottom: 1px solid #e0e0e0;
}

.modal-header-simple h3 {
    font-size: 16px;
    font-weight: 500;
    color: #000;
    margin: 0;
}

.modal-header-simple button {
    width: 28px;
    height: 28px;
    border: none;
    background: none;
    font-size: 24px;
    color: #999;
    cursor: pointer;
    padding: 0;
    display: flex;
    align-items: center;
    justify-content: center;
}

.char-create-body {
    padding: 16px;
    overflow-y: auto;
    flex: 1;
}

.form-item {
    margin-bottom: 16px;
}

.form-item label {
    display: block;
    font-size: 14px;
    color: #333;
    margin-bottom: 6px;
    font-weight: 500;
}

.form-item input[type="text"],
.form-item textarea {
    width: 100%;
    padding: 10px 12px;
    border: 1px solid #d0d0d0;
    border-radius: 6px;
    font-size: 14px;
    background: #fff;
    outline: none;
    color: #000;
}

.form-item textarea {
    resize: vertical;
    font-family: inherit;
}

.form-item input[type="range"] {
    width: calc(100% - 50px);
}

.form-item #charTempValue {
    margin-left: 8px;
    font-size: 14px;
    color: #666;
}

.form-actions-simple {
    display: flex;
    gap: 12px;
    margin-top: 20px;
}

.form-actions-simple .btn {
    flex: 1;
    padding: 12px;
    border: none;
    border-radius: 6px;
    font-size: 15px;
    font-weight: 500;
    cursor: pointer;
}

.form-actions-simple .btn.primary {
    background: #07c160;
    color: #fff;
}

.form-actions-simple .btn.secondary {
    background: #f0f0f0;
    color: #000;
}

/* Chat Settings Modal */
.chat-settings-modal {
    position: absolute;
    inset: 0;
    background: rgba(0, 0, 0, 0.5);
    display: flex;
    align-items: flex-end;
    z-index: 100;
}

.chat-settings-content {
    width: 100%;
    max-height: 70vh;
    background: #fff;
    border-radius: 12px 12px 0 0;
    overflow: hidden;
    display: flex;
    flex-direction: column;
    animation: slideUpModal 0.3s ease;
}

@keyframes slideUpModal {
    from { transform: translateY(100%); }
    to { transform: translateY(0); }
}

.chat-settings-body {
    padding: 8px 0;
    overflow-y: auto;
    flex: 1;
}

.settings-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 14px 16px;
    border-bottom: 1px solid #e5e5e5;
    cursor: pointer;
    transition: background 0.2s;
}

.settings-item:active {
    background: #f0f0f0;
}

.settings-item span {
    font-size: 15px;
    color: #000;
}

.settings-item svg {
    width: 18px;
    height: 18px;
    color: #999;
}

/* Long Press Menu */
.message-long-press-menu {
    position: fixed;
    background: rgba(40, 40, 40, 0.95);
    border-radius: 8px;
    padding: 8px;
    display: none;
    flex-direction: column;
    gap: 2px;
    z-index: 1000;
    min-width: 120px;
}

.message-long-press-menu.active {
    display: flex;
}

.menu-option {
    padding: 10px 16px;
    color: #fff;
    font-size: 14px;
    cursor: pointer;
    border-radius: 4px;
    transition: background 0.2s;
    text-align: center;
}

.menu-option:active {
    background: rgba(255, 255, 255, 0.2);
}

/* Typing Indicator */
.typing-indicator {
    display: flex;
    gap: 4px;
    padding: 12px 14px;
}

.typing-dot {
    width: 8px;
    height: 8px;
    background: #999;
    border-radius: 50%;
    animation: typingBounce 1.4s infinite;
}

.typing-dot:nth-child(2) {
    animation-delay: 0.2s;
}

.typing-dot:nth-child(3) {
    animation-delay: 0.4s;
}

@keyframes typingBounce {
    0%, 60%, 100% { transform: translateY(0); }
    30% { transform: translateY(-10px); }
}
/* ===== 消息通知弹窗样式 ===== */
.message-notification {
    position: fixed;
    top: 20px;
    left: 50%;
    transform: translateX(-50%);
    width: 90%;
    max-width: 360px;
    background: rgba(255, 255, 255, 0.98);
    backdrop-filter: blur(20px);
    border-radius: 16px;
    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
    padding: 12px 16px;
    z-index: 10001;
    animation: slideDown 0.3s ease;
    cursor: pointer;
}

@keyframes slideDown {
    from {
        opacity: 0;
        transform: translateX(-50%) translateY(-20px);
    }
    to {
        opacity: 1;
        transform: translateX(-50%) translateY(0);
    }
}

.notification-content {
    display: flex;
    align-items: center;
    gap: 12px;
}

.notification-avatar {
    width: 44px;
    height: 44px;
    border-radius: 8px;
    overflow: hidden;
    background: #ccc;
    flex-shrink: 0;
}

.notification-avatar img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.notification-info {
    flex: 1;
    min-width: 0;
}

.notification-name {
    font-size: 15px;
    font-weight: 600;
    color: #000;
    margin-bottom: 4px;
}

.notification-text {
    font-size: 13px;
    color: #666;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
}

/* ===== 增强聊天设置样式 ===== */
.chat-settings-body .settings-item {
    padding: 16px;
}
/* ===== 引用消息预览样式 ===== */
.quote-preview {
    padding: 8px 12px;
    background: #f0f0f0;
    border-top: 1px solid #d0d0d0;
}

.quote-content {
    display: flex;
    align-items: center;
    gap: 10px;
    background: #fff;
    padding: 8px 12px;
    border-radius: 8px;
    border-left: 3px solid #07c160;
}

.quote-text {
    flex: 1;
    font-size: 13px;
    color: #666;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
}

.quote-cancel {
    width: 24px;
    height: 24px;
    border: none;
    background: none;
    color: #999;
    font-size: 20px;
    cursor: pointer;
    flex-shrink: 0;
}

/* ===== 消息引用标识 ===== */
.message-quote {
    background: rgba(0, 0, 0, 0.05);
    padding: 6px 10px;
    border-radius: 6px;
    margin-bottom: 6px;
    font-size: 12px;
    color: #666;
    border-left: 2px solid #07c160;
}

/* ===== 消息通知弹窗样式 ===== */
.message-notification {
    position: fixed;
    top: 20px;
    left: 50%;
    transform: translateX(-50%);
    width: 90%;
    max-width: 360px;
    background: rgba(255, 255, 255, 0.98);
    backdrop-filter: blur(20px);
    border-radius: 16px;
    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
    padding: 12px 16px;
    z-index: 10001;
    animation: slideDown 0.3s ease;
    cursor: pointer;
}

@keyframes slideDown {
    from {
        opacity: 0;
        transform: translateX(-50%) translateY(-20px);
    }
    to {
        opacity: 1;
        transform: translateX(-50%) translateY(0);
    }
}

.notification-content {
    display: flex;
    align-items: center;
    gap: 12px;
}

.notification-avatar {
    width: 44px;
    height: 44px;
    border-radius: 8px;
    overflow: hidden;
    background: #ccc;
    flex-shrink: 0;
}

.notification-avatar img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.notification-info {
    flex: 1;
    min-width: 0;
}

.notification-name {
    font-size: 15px;
    font-weight: 600;
    color: #000;
    margin-bottom: 4px;
}

.notification-text {
    font-size: 13px;
    color: #666;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
}

/* ===== 增强聊天设置样式 ===== */
.chat-settings-body .settings-item {
    padding: 16px;
}

/* ===== 时间间隔提示样式 ===== */
.time-gap-hint {
    text-align: center;
    font-size: 11px;
    color: #999;
    padding: 6px 0;
    margin: 4px 0;
}
/* ===== 多选工具栏 ===== */
.multiselect-toolbar {
    position: absolute;
    bottom: 0;
    left: 0;
    right: 0;
    background: #f5f5f5;
    border-top: 1px solid #d0d0d0;
    padding: 10px 16px;
    padding-bottom: calc(env(safe-area-inset-bottom, 0px) + 10px);
    z-index: 10;
}

.multiselect-actions {
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.multiselect-btn {
    padding: 8px 16px;
    border: none;
    background: #fff;
    border-radius: 6px;
    font-size: 14px;
    color: #000;
    cursor: pointer;
    border: 1px solid #d0d0d0;
}

.multiselect-count {
    font-size: 14px;
    color: #666;
}

.message-checkbox {
    width: 20px;
    height: 20px;
    border: 2px solid #d0d0d0;
    border-radius: 50%;
    margin-right: 10px;
    display: none;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
}

.multiselect-mode .message-checkbox {
    display: flex;
}

.message-checkbox.checked {
    background: #07c160;
    border-color: #07c160;
}

.message-checkbox.checked::after {
    content: '✓';
    color: #fff;
    font-size: 14px;
}

/* ===== 消息操作菜单 ===== */
.message-action-menu {
    position: fixed;
    background: rgba(40, 40, 40, 0.98);
       border-radius: 10px;
    padding: 6px;
    z-index: 1000;
    min-width: 120px;
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
}

.message-action-menu .menu-option {
    padding: 12px 16px;
    color: #fff;
    font-size: 15px;
    cursor: pointer;
    border-radius: 6px;
    text-align: center;
    transition: background 0.2s;
}

.message-action-menu .menu-option:active {
    background: rgba(255, 255, 255, 0.2);
}

/* ===== 撤回消息样式 ===== */
.message-recalled {
    text-align: center;
    padding: 8px 0;
    color: #999;
    font-size: 13px;
}

.message-recalled-text {
    background: rgba(0, 0, 0, 0.05);
    padding: 4px 12px;
    border-radius: 4px;
    display: inline-block;
}

/* ===== "我"页面样式 ===== */
.wechat-me-content {
    flex: 1;
    overflow-y: auto;
    background: #ededed;
}

.me-profile-card {
    background: #fff;
    padding: 20px 16px;
    display: flex;
    align-items: center;
    gap: 16px;
    margin-bottom: 10px;
}

.me-avatar {
    width: 64px;
    height: 64px;
    border-radius: 8px;
    overflow: hidden;
    background: #ccc;
}

.me-avatar img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.me-info {
    flex: 1;
}

.me-name {
    font-size: 20px;
    font-weight: 500;
    color: #000;
    margin-bottom: 8px;
}

.me-id {
    font-size: 14px;
    color: #999;
}

.me-qr-btn {
    width: 40px;
    height: 40px;
    border: none;
    background: none;
    cursor: pointer;
}

.me-menu-list {
    background: #fff;
    margin-bottom: 10px;
}

.me-menu-item {
    display: flex;
    align-items: center;
    padding: 14px 16px;
    border-bottom: 1px solid #e5e5e5;
    cursor: pointer;
    transition: background 0.2s;
}

.me-menu-item:last-child {
    border-bottom: none;
}

.me-menu-item:active {
    background: #f0f0f0;
}

.me-menu-icon {
    font-size: 24px;
    margin-right: 16px;
}

.me-menu-item > span {
    flex: 1;
    font-size: 16px;
    color: #000;
}

.me-menu-badge {
    background: #ff3b30;
    color: #fff;
    font-size: 12px;
    padding: 2px 8px;
    border-radius: 10px;
    min-width: 20px;
    text-align: center;
    margin-right: 8px;
}

.me-menu-arrow {
    width: 18px;
    height: 18px;
    color: #c0c0c0;
}

/* ===== 收藏页面 ===== */
.favorites-modal {
    position: absolute;
    inset: 0;
    background: #fff;
    z-index: 200;
    display: flex;
    flex-direction: column;
}

.favorites-header {
    display: flex;
    align-items: center;
    padding: 10px 16px;
    background: #ededed;
    border-bottom: 1px solid #d0d0d0;
}

.favorites-header h3 {
    flex: 1;
    text-align: center;
    font-size: 17px;
    font-weight: 500;
    margin: 0;
}

.favorites-list {
    flex: 1;
    overflow-y: auto;
    padding: 10px 16px;
}

.favorite-item {
    background: #f5f5f5;
    padding: 12px;
    border-radius: 8px;
    margin-bottom: 10px;
}

.favorite-item-header {
    display: flex;
    align-items: center;
    margin-bottom: 8px;
    font-size: 12px;
    color: #999;
}

.favorite-item-avatar {
    width: 24px;
    height: 24px;
    border-radius: 4px;
    overflow: hidden;
    margin-right: 8px;
}

.favorite-item-avatar img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.favorite-item-content {
    font-size: 15px;
    color: #000;
    line-height: 1.5;
}

.favorite-item-time {
    font-size: 11px;
    color: #999;
    margin-top: 6px;
}

/* ===== 编辑消息弹窗 ===== */
.edit-message-modal {
    position: fixed;
    inset: 0;
    z-index: 1500;
    display: flex;
    align-items: center;
    justify-content: center;
}

.edit-modal-overlay {
    position: absolute;
    inset: 0;
    background: rgba(0, 0, 0, 0.5);
}

.edit-modal-content {
    position: relative;
    width: 90%;
    max-width: 400px;
    background: #fff;
    border-radius: 12px;
    overflow: hidden;
}

.edit-modal-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 14px 16px;
    border-bottom: 1px solid #e0e0e0;
}

.edit-modal-header h3 {
    font-size: 16px;
    font-weight: 500;
    margin: 0;
}

.edit-modal-header button {
    width: 28px;
    height: 28px;
    border: none;
    background: none;
    font-size: 24px;
    color: #999;
    cursor: pointer;
}

.edit-modal-body {
    padding: 16px;
}

.edit-modal-body textarea {
    width: 100%;
    min-height: 120px;
    padding: 12px;
    border: 1px solid #d0d0d0;
    border-radius: 8px;
    font-size: 15px;
    resize: vertical;
    font-family: inherit;
}

.edit-modal-actions {
    display: flex;
    gap: 12px;
    padding: 16px;
    border-top: 1px solid #e0e0e0;
}

.edit-modal-actions .btn {
    flex: 1;
    padding: 12px;
    border: none;
    border-radius: 6px;
    font-size: 15px;
    font-weight: 500;
    cursor: pointer;
}

.edit-modal-actions .btn.secondary {
    background: #f0f0f0;
    color: #000;
}

.edit-modal-actions .btn.primary {
    background: #07c160;
    color: #fff;
}

/* ===== 消息编辑标记 ===== */
.message-edited {
    font-size: 11px;
    color: #999;
    margin-left: 6px;
}

/* ===== 多选工具栏 ===== */
.multiselect-toolbar {
    position: absolute;
    bottom: 0;
    left: 0;
    right: 0;
    background: #f5f5f5;
    border-top: 1px solid #d0d0d0;
    padding: 10px 16px;
    padding-bottom: calc(env(safe-area-inset-bottom, 0px) + 10px);
    z-index: 10;
}

.multiselect-actions {
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.multiselect-btn {
    padding: 8px 16px;
    border: none;
    background: #fff;
    border-radius: 6px;
    font-size: 14px;
    color: #000;
    cursor: pointer;
    border: 1px solid #d0d0d0;
}

.multiselect-count {
    font-size: 14px;
    color: #666;
}

.message-checkbox {
    width: 20px;
    height: 20px;
    border: 2px solid #d0d0d0;
    border-radius: 50%;
    margin-right: 10px;
    display: none;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
}

.multiselect-mode .message-checkbox {
    display: flex;
}

.message-checkbox.checked {
    background: #07c160;
    border-color: #07c160;
}

.message-checkbox.checked::after {
    content: '✓';
    color: #fff;
    font-size: 14px;
}

/* ===== 消息操作菜单 ===== */
.message-action-menu {
    position: fixed;
    background: rgba(40, 40, 40, 0.98);
    border-radius: 10px;
    padding: 6px;
    z-index: 2000;
    min-width: 120px;
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
}

.message-action-menu .menu-option {
    padding: 12px 16px;
    color: #fff;
    font-size: 15px;
    cursor: pointer;
    border-radius: 6px;
    text-align: center;
    transition: background 0.2s;
}

.message-action-menu .menu-option:active {
    background: rgba(255, 255, 255, 0.2);
}

/* ===== 撤回消息样式 ===== */
.message-recalled {
    text-align: center;
    padding: 8px 0;
    color: #999;
    font-size: 13px;
}

.message-recalled-text {
    background: rgba(0, 0, 0, 0.05);
    padding: 4px 12px;
    border-radius: 4px;
    display: inline-block;
}

/* ===== 引用消息样式优化 ===== */
.quote-preview {
    padding: 8px 12px;
    background: #f0f0f0;
    border-top: 1px solid #d0d0d0;
}

.quote-content {
    display: flex;
    flex-direction: column;
    gap: 4px;
    background: #fff;
    padding: 8px 12px;
    border-radius: 8px;
    border-left: 3px solid #07c160;
    position: relative;
}

.quote-author {
    font-size: 12px;
    color: #07c160;
    font-weight: 500;
}

.quote-text {
    font-size: 13px;
    color: #666;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
}

.quote-cancel {
    position: absolute;
    top: 8px;
    right: 8px;
    width: 24px;
    height: 24px;
    border: none;
    background: none;
    color: #999;
    font-size: 20px;
    cursor: pointer;
    flex-shrink: 0;
}

.message-quote {
    background: rgba(0, 0, 0, 0.05);
    padding: 6px 10px;
    border-radius: 6px;
    margin-bottom: 6px;
    font-size: 12px;
    color: #666;
    border-left: 2px solid #07c160;
}

.message-quote-author {
    color: #07c160;
    font-weight: 500;
    margin-bottom: 2px;
}

/* ===== "我"页面样式 ===== */
.wechat-me-content {
    flex: 1;
    overflow-y: auto;
    background: #ededed;
}

.me-profile-card {
    background: #fff;
    padding: 20px 16px;
    display: flex;
    align-items: center;
    gap: 16px;
    margin-bottom: 10px;
}

.me-avatar {
    width: 64px;
    height: 64px;
    border-radius: 8px;
    overflow: hidden;
    background: #ccc;
}

.me-avatar img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.me-info {
    flex: 1;
}

.me-name {
    font-size: 20px;
    font-weight: 500;
    color: #000;
    margin-bottom: 8px;
}

.me-id {
    font-size: 14px;
    color: #999;
}

.me-qr-btn {
    width: 40px;
    height: 40px;
    border: none;
    background: none;
    cursor: pointer;
}

.me-menu-list {
    background: #fff;
    margin-bottom: 10px;
}

.me-menu-item {
    display: flex;
    align-items: center;
    padding: 14px 16px;
    border-bottom: 1px solid #e5e5e5;
    cursor: pointer;
    transition: background 0.2s;
}

.me-menu-item:last-child {
    border-bottom: none;
}

.me-menu-item:active {
    background: #f0f0f0;
}

.me-menu-icon {
    font-size: 24px;
    margin-right: 16px;
}

.me-menu-item > span {
    flex: 1;
    font-size: 16px;
    color: #000;
}

.me-menu-badge {
    background: #ff3b30;
    color: #fff;
    font-size: 12px;
    padding: 2px 8px;
    border-radius: 10px;
    min-width: 20px;
    text-align: center;
    margin-right: 8px;
}

.me-menu-arrow {
    width: 18px;
    height: 18px;
    color: #c0c0c0;
}

/* ===== 收藏页面 ===== */
.favorites-modal {
    position: absolute;
    inset: 0;
    background: #fff;
    z-index: 200;
    display: flex;
    flex-direction: column;
}

.favorites-header {
    display: flex;
    align-items: center;
    padding: 10px 16px;
    background: #ededed;
    border-bottom: 1px solid #d0d0d0;
}

.favorites-header h3 {
    flex: 1;
    text-align: center;
    font-size: 17px;
    font-weight: 500;
    margin: 0;
}

.favorites-list {
    flex: 1;
    overflow-y: auto;
    padding: 10px 16px;
}

.favorite-item {
    background: #f5f5f5;
    padding: 12px;
    border-radius: 8px;
    margin-bottom: 10px;
}

.favorite-item-header {
    display: flex;
    align-items: center;
    margin-bottom: 8px;
    font-size: 12px;
    color: #999;
}

.favorite-item-avatar {
    width: 24px;
    height: 24px;
    border-radius: 4px;
    overflow: hidden;
    margin-right: 8px;
}

.favorite-item-avatar img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.favorite-item-content {
    font-size: 15px;
    color: #000;
    line-height: 1.5;
}

.favorite-item-time {
    font-size: 11px;
    color: #999;
    margin-top: 6px;
}

/* ===== 编辑消息弹窗 ===== */
.edit-message-modal {
    position: fixed;
    inset: 0;
    z-index: 1500;
    display: flex;
    align-items: center;
    justify-content: center;
}

.edit-modal-overlay {
    position: absolute;
    inset: 0;
    background: rgba(0, 0, 0, 0.5);
}

.edit-modal-content {
    position: relative;
    width: 90%;
    max-width: 400px;
    background: #fff;
    border-radius: 12px;
    overflow: hidden;
}

.edit-modal-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 14px 16px;
    border-bottom: 1px solid #e0e0e0;
}

.edit-modal-header h3 {
    font-size: 16px;
    font-weight: 500;
    margin: 0;
}

.edit-modal-header button {
    width: 28px;
    height: 28px;
    border: none;
    background: none;
    font-size: 24px;
    color: #999;
    cursor: pointer;
}

.edit-modal-body {
    padding: 16px;
}

.edit-modal-body textarea {
    width: 100%;
    min-height: 120px;
    padding: 12px;
    border: 1px solid #d0d0d0;
    border-radius: 8px;
    font-size: 15px;
    resize: vertical;
    font-family: inherit;
}

.edit-modal-actions {
    display: flex;
    gap: 12px;
    padding: 16px;
    border-top: 1px solid #e0e0e0;
}

.edit-modal-actions .btn {
    flex: 1;
    padding: 12px;
    border: none;
    border-radius: 6px;
    font-size: 15px;
    font-weight: 500;
    cursor: pointer;
}

.edit-modal-actions .btn.secondary {
    background: #f0f0f0;
    color: #000;
}

.edit-modal-actions .btn.primary {
    background: #07c160;
    color: #fff;
}

/* ===== 日程表日历页面 ===== */
.schedule-calendar-modal {
    position: absolute;
    inset: 0;
    background: linear-gradient(135deg, #fef5f0 0%, #f0f5fe 100%);
    z-index: 300;
    display: flex;
    flex-direction: column;
    overflow: hidden;
}

.schedule-calendar-header {
    display: flex;
    align-items: center;
    padding: 12px 16px;
    background: rgba(255, 255, 255, 0.95);
    backdrop-filter: blur(10px);
    border-bottom: 1px solid rgba(0, 0, 0, 0.05);
}

.schedule-calendar-header h3 {
    flex: 1;
    text-align: center;
    font-size: 17px;
    font-weight: 500;
    margin: 0;
    color: #333;
}

.schedule-regen-btn {
    width: 32px;
    height: 32px;
    border: none;
    background: none;
    cursor: pointer;
    padding: 0;
    display: flex;
    align-items: center;
    justify-content: center;
}

.schedule-regen-btn svg {
    width: 20px;
    height: 20px;
    color: #666;
}

.big-events-section {
    background: rgba(255, 255, 255, 0.9);
    margin: 12px;
    padding: 12px;
    border-radius: 12px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
}

.big-events-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 10px;
}

.big-events-header h4 {
    font-size: 14px;
    color: #333;
    margin: 0;
}

.add-event-btn {
    padding: 4px 12px;
    border: 1px solid #07c160;
    background: #fff;
    color: #07c160;
    border-radius: 12px;
    font-size: 12px;
    cursor: pointer;
}

.big-events-list {
    display: flex;
    flex-direction: column;
    gap: 8px;
}

.big-event-item {
    background: linear-gradient(135deg, #fff8f0 0%, #f0f8ff 100%);
    padding: 10px 12px;
    border-radius: 8px;
    border-left: 3px solid #07c160;
}

.big-event-name {
    font-size: 14px;
    font-weight: 500;
    color: #333;
    margin-bottom: 4px;
}

.big-event-period {
    font-size: 11px;
    color: #999;
    margin-bottom: 4px;
}

.big-event-desc {
    font-size: 12px;
    color: #666;
    line-height: 1.4;
}

.calendar-nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 12px 16px;
}

.calendar-nav button {
    width: 32px;
    height: 32px;
    border: none;
    background: rgba(255, 255, 255, 0.9);
    border-radius: 50%;
    font-size: 18px;
    cursor: pointer;
    color: #666;
}

.calendar-nav span {
    font-size: 15px;
    font-weight: 500;
    color: #333;
}

.calendar-weekdays {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    text-align: center;
    padding: 0 16px;
    margin-bottom: 8px;
}

.calendar-weekdays span {
    font-size: 12px;
    color: #999;
    padding: 4px 0;
}

.calendar-days-grid {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    gap: 4px;
    padding: 0 16px 16px;
    overflow-y: auto;
}

.calendar-day-cell {
    aspect-ratio: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    background: rgba(255, 255, 255, 0.9);
    border-radius: 8px;
    cursor: pointer;
    position: relative;
    transition: all 0.2s;
}

.calendar-day-cell:active {
    transform: scale(0.95);
}

.calendar-day-cell.today {
        background: linear-gradient(135deg, #07c160 0%, #06ad51 100%);
    color: #fff;
    font-weight: 600;
}

.calendar-day-cell.other-month {
    opacity: 0.3;
}

.calendar-day-cell.has-schedule::after {
    content: '';
    position: absolute;
    bottom: 4px;
    width: 4px;
    height: 4px;
    background: #ff6b6b;
    border-radius: 50%;
}

.calendar-day-number {
    font-size: 14px;
    color: inherit;
}

/* ===== 每日行程页面 ===== */
.daily-schedule-modal {
    position: absolute;
    inset: 0;
    background: linear-gradient(135deg, #fef9f5 0%, #f5f9fe 100%);
    z-index: 400;
    display: flex;
    flex-direction: column;
    overflow: hidden;
}

.daily-schedule-header {
    display: flex;
    align-items: center;
    padding: 12px 16px;
    background: rgba(255, 255, 255, 0.95);
    backdrop-filter: blur(10px);
    border-bottom: 1px solid rgba(0, 0, 0, 0.05);
}

.daily-header-info {
    flex: 1;
    text-align: center;
}

.daily-header-info h3 {
    font-size: 18px;
    font-weight: 600;
    color: #333;
    margin: 0 0 2px 0;
}

.daily-header-info p {
    font-size: 12px;
    color: #999;
    margin: 0;
}

.daily-schedule-actions {
    display: flex;
    gap: 8px;
}

.icon-btn-small {
    width: 32px;
    height: 32px;
    border: none;
    background: rgba(7, 193, 96, 0.1);
    border-radius: 50%;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
}

.icon-btn-small svg {
    width: 18px;
    height: 18px;
    color: #07c160;
}

.daily-schedule-content {
    flex: 1;
    overflow-y: auto;
    padding: 16px;
}

.schedule-timeline {
    position: relative;
    padding-left: 60px;
}

.schedule-timeline::before {
    content: '';
    position: absolute;
    left: 30px;
    top: 0;
    bottom: 0;
    width: 2px;
    background: linear-gradient(180deg, #07c160 0%, #ffa07a 100%);
    border-radius: 2px;
}

.schedule-item {
    position: relative;
    margin-bottom: 20px;
    animation: fadeInUp 0.4s ease;
}

@keyframes fadeInUp {
    from {
        opacity: 0;
        transform: translateY(10px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.schedule-time {
    position: absolute;
    left: -60px;
    top: 0;
    font-size: 13px;
    font-weight: 500;
    color: #666;
    width: 50px;
    text-align: right;
}

.schedule-dot {
    position: absolute;
    left: -34px;
    top: 2px;
    width: 10px;
    height: 10px;
    background: #07c160;
    border-radius: 50%;
    border: 2px solid #fff;
    box-shadow: 0 0 0 2px rgba(7, 193, 96, 0.2);
}

.schedule-card {
    background: rgba(255, 255, 255, 0.95);
    padding: 14px;
    border-radius: 12px;
    box-shadow: 0 2px 12px rgba(0, 0, 0, 0.08);
    border-left: 3px solid #07c160;
}

.schedule-title {
    font-size: 15px;
    font-weight: 500;
    color: #333;
    margin-bottom: 6px;
}

.schedule-desc {
    font-size: 13px;
    color: #666;
    line-height: 1.5;
}

.schedule-tag {
    display: inline-block;
    padding: 2px 8px;
    background: rgba(7, 193, 96, 0.1);
    color: #07c160;
    border-radius: 10px;
    font-size: 11px;
    margin-top: 6px;
}

.schedule-empty {
    text-align: center;
    padding: 40px 20px;
    color: #999;
}

.schedule-empty-icon {
    font-size: 48px;
    margin-bottom: 12px;
}

/* ===== 自定义事件弹窗 ===== */
.custom-event-modal {
    position: fixed;
    inset: 0;
    z-index: 1600;
    display: flex;
    align-items: center;
    justify-content: center;
}

.custom-event-modal .form-item {
    margin-bottom: 14px;
}

.custom-event-modal .form-item label {
    display: block;
    font-size: 14px;
    color: #333;
    margin-bottom: 6px;
    font-weight: 500;
}

.custom-event-modal .form-item input[type="text"],
.custom-event-modal .form-item input[type="date"],
.custom-event-modal .form-item textarea {
    width: 100%;
    padding: 10px 12px;
    border: 1px solid #d0d0d0;
    border-radius: 6px;
    font-size: 14px;
    background: #fff;
    outline: none;
    color: #000;
}

.custom-event-modal .form-item textarea {
    resize: vertical;
    font-family: inherit;
}

/**
 * AI Phone v8.9 - Fixed Appearance Modal for Phone Screen
 */

// ===== Global State =====
const App = {
    currentPage: 0,
    totalPages: 3,
    touchStartX: 0,
    touchStartY: 0,
    touchEndX: 0,
    touchEndY: 0,
    isDragging: false,
    dragStartTime: 0,
    trackOffset: 0,
    calendarDate: new Date(),
    selectedDate: null,
    currentAlbumCategory: 'all',
    isPlaying: true,
    isLocked: true,
    
    currentPlayingRingtone: null,
    selectedRingtoneId: 'gentle-morning',
    ringtonePanelExpanded: false,
    previewAudioElement: null,
    
    editingImageType: null,
    editingImageId: null,
    
    defaultPlaceholder: 'https://i.postimg.cc/tJdnWrfh/Screenshot-20260119-101721-com-xingin-xhs.jpg',
    
    widgetImagesList: [
        { id: 'widget1Image', name: '大图卡片' },
        { id: 'polaroid1', name: '拍立得1' },
        { id: 'polaroid2', name: '拍立得2' },
        { id: 'capsuleAvatar1', name: '胶囊1' },
        { id: 'capsuleAvatar2', name: '胶囊2' },
        { id: 'albumCover', name: '唱片' },
        { id: 'infoImg1', name: '信息1' },
        { id: 'infoImg2', name: '信息2' },
        { id: 'infoImg3', name: '信息3' },
        { id: 'infoAvatar', name: '头像' },
        { id: 'polaroid3d', name: '拍立得3' },
        { id: 'dynamicWallpaper', name: '横屏' },
        { id: 'wechatAvatar', name: '微信' }
    ],
    
    appIconsList: [
        { id: 'wechat', name: '微信' },
        { id: 'worldbook', name: '世界书' },
        { id: 'api', name: 'API' },
        { id: 'appearance', name: '外观' },
        { id: 'jjwxc', name: '晋江' },
        { id: 'taobao', name: '淘宝' },
        { id: 'alipay', name: '支付宝' },
        { id: 'font', name: '字体' },
        { id: 'couple', name: '情侣' },
        { id: 'monitor', name: '监控' },
        { id: 'bottle', name: '漂流瓶' },
        { id: 'treehole', name: '树洞' },
        { id: 'games', name: '游戏' },
        { id: 'findphone', name: '查手机' },
        { id: 'weibo', name: '微博' },
        { id: 'render', name: '渲染' },
        { id: 'x', name: 'X' },
        { id: 'circle', name: '圈子' }
    ],
    
    poems: {
        spring: [
            { text: '春天从这美丽的花园里走来，就像那爱的精灵无所不在。', author: '雪莱', source: '《西风颂》' },
            { text: '人生得意须尽欢，莫使金樽空对月。', author: '李白', source: '《将进酒》' },
            { text: '你站在桥上看风景，看风景的人在楼上看你。', author: '卞之琳', source: '《断章》' }
        ],
        summer: [
            { text: '夏天的飞鸟，飞到我的窗前唱歌，又飞去了。', author: '泰戈尔', source: '《飞鸟集》' },
            { text: '当你为错过太阳而哭泣的时候，你也要再错过群星了。', author: '泰戈尔', source: '《飞鸟集》' }
        ],
        autumn: [
            { text: '人生如逆旅，我亦是行人。', author: '苏轼', source: '《临江仙》' },
            { text: '我们曾如此渴望命运的波澜，到最后才发现，人生最曼妙的风景，竟是内心的淡定与从容。', author: '杨绛', source: '《一百岁感言》' }
        ],
        winter: [
            { text: '在冬天我要做一个毛茸茸的人，穿着厚毛衣和大棉袄，戴长围巾和小手套，不算计不思考。', author: '尹丽川', source: '《怎样过一个冬天》' },
            { text: '我想和你一起生活在某个小镇，共享无尽的黄昏和绵绵不绝的钟声。', author: '茨维塔耶娃', source: '《我想和你一起生活》' }
        ]
    },
    
    defaultRingtones: [
        { id: 'gentle-morning', name: 'Gentle Morning', type: 'System', url: 'https://assets.mixkit.co/active_storage/sfx/2869/2869-preview.mp3' },
        { id: 'soft-chime', name: 'Soft Chime', type: 'System', url: 'https://assets.mixkit.co/active_storage/sfx/2870/2870-preview.mp3' },
        { id: 'bell-notification', name: 'Bell Notification', type: 'System', url: 'https://assets.mixkit.co/active_storage/sfx/2868/2868-preview.mp3' }
    ],
    
    data: {
        wallpapers: { global: '', page1: '', page2: '', page3: '', lock: '' },
        widgetImages: {},
        appIcons: {},
        settings: {
            apiKey: '',
            apiBaseUrl: 'https://api.openai.com/v1',
            model: 'gpt-4o',
            temperature: 0.7,
            availableModels: []
        },
        savedApiConfigs: [],
        savedThemes: [],
        todos: {},
        specialDates: {},
        worldbook: [],
        chatHistory: [],
        albumImages: [],
        albumCategories: ['Default'],
        customTexts: {},
        weather: null,
        alarms: [],
        customRingtones: [],
        selectedRingtoneId: 'gentle-morning'
    }
};

// ===== Init =====
document.addEventListener('DOMContentLoaded', () => {
    loadData();
    initLockScreen();
    initClock();
    initSwipeNavigation();
    initContentEditable();
    initSliders();
    initImageUploadInput();
    initAlbumUpload();
    initRingtoneUpload();
    applyAllData();
    renderCalendar();
    fetchRealWeather();
    initAlarmChecker();
    updateClockModal();
    updateDailyPoem();
    
    App.previewAudioElement = new Audio();
    App.previewAudioElement.addEventListener('ended', () => {
        App.currentPlayingRingtone = null;
        renderRingtonesList();
    });
    App.previewAudioElement.addEventListener('error', () => {
        App.currentPlayingRingtone = null;
        renderRingtonesList();
    });
    
    setInterval(updateClockModal, 1000);
    setInterval(updateLockTime, 1000);
    
    console.log('%c AI Phone v8.9 - Compact Appearance Modal', 'color: #888; font-size: 14px;');
});

// ===== Ringtone Upload =====
function initRingtoneUpload() {
    const input = document.getElementById('ringtoneFileInput');
    if (input) input.addEventListener('change', handleRingtoneFileUpload);
}

function handleRingtoneFileUpload(event) {
    const file = event.target.files[0];
    if (!file) return;
    
    if (!file.type.startsWith('audio/')) {
        showToast('请选择音频文件');
        return;
    }
    
    if (file.size > 5 * 1024 * 1024) {
        showToast('文件太大 (最大5MB)');
        return;
    }
    
    const nameInput = document.getElementById('newRingtoneName');
    let name = nameInput ? nameInput.value.trim() : '';
    if (!name) name = file.name.replace(/\.[^/.]+$/, '');
    
    showToast('正在加载音频...');
    
    const reader = new FileReader();
    reader.onload = (e) => {
        App.data.customRingtones.push({
            id: 'local_' + Date.now(),
            name: name,
            type: 'Local',
            url: e.target.result
        });
        saveData();
        renderRingtonesList();
        if (nameInput) nameInput.value = '';
        document.getElementById('newRingtoneUrl').value = '';
        showToast('铃声已添加: ' + name);
    };
    reader.onerror = () => showToast('读取文件失败');
    reader.readAsDataURL(file);
    event.target.value = '';
}

function addRingtoneFromUrl(event) {
    if (event) event.stopPropagation();
    
    const nameInput = document.getElementById('newRingtoneName');
    const urlInput = document.getElementById('newRingtoneUrl');
    const name = nameInput ? nameInput.value.trim() : '';
    const url = urlInput ? urlInput.value.trim() : '';
    
    if (!url) { showToast('请输入音频URL'); return; }
    if (!url.startsWith('http://') && !url.startsWith('https://')) { showToast('请输入有效的URL'); return; }
    
    const ringtoneName = name || 'Custom ' + (App.data.customRingtones.length + 1);
    
    App.data.customRingtones.push({
        id: 'url_' + Date.now(),
        name: ringtoneName,
        type: 'URL',
        url: url
    });
    
    saveData();
    renderRingtonesList();
    if (nameInput) nameInput.value = '';
    if (urlInput) urlInput.value = '';
    showToast('铃声已添加: ' + ringtoneName);
}

// ===== Daily Poem =====
function updateDailyPoem() {
    const now = new Date();
    const month = now.getMonth() + 1;
    const dayOfYear = getDayOfYear(now);
    
    let season;
    if (month >= 3 && month <= 5) season = 'spring';
    else if (month >= 6 && month <= 8) season = 'summer';
    else if (month >= 9 && month <= 11) season = 'autumn';
    else season = 'winter';
    
    const seasonPoems = App.poems[season];
    const poem = seasonPoems[dayOfYear % seasonPoems.length];
    
    const poemText = document.getElementById('poemText');
    const poemAuthor = document.getElementById('poemAuthor');
    const poemSource = document.getElementById('poemSource');
    
    if (poemText) poemText.textContent = poem.text;
    if (poemAuthor) poemAuthor.textContent = poem.author;
    if (poemSource) poemSource.textContent = poem.source;
}

function getDayOfYear(date) {
    const start = new Date(date.getFullYear(), 0, 0);
    return Math.floor((date - start) / (1000 * 60 * 60 * 24));
}

// ===== Lock Screen =====
function initLockScreen() {
    const lockScreen = document.getElementById('lockScreen');
    if (!lockScreen) return;
    
    let startY = 0;
    lockScreen.addEventListener('touchstart', (e) => { startY = e.touches[0].clientY; }, { passive: true });
    lockScreen.addEventListener('touchend', (e) => {
        if (startY - e.changedTouches[0].clientY > 80) unlockScreen();
    });
    lockScreen.addEventListener('click', () => unlockScreen());
}

function unlockScreen() {
    const lockScreen = document.getElementById('lockScreen');
    if (lockScreen) {
        lockScreen.classList.add('unlocked');
        App.isLocked = false;
    }
}

function updateLockTime() {
    const now = new Date();
    const lockTime = document.getElementById('lockTime');
    const lockDate = document.getElementById('lockDate');
    
    if (lockTime) lockTime.textContent = `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`;
    if (lockDate) {
        const weekdays = ['星期日', '星期一', '星期二', '星期三', '星期四', '星期五', '星期六'];
        lockDate.textContent = `${now.getMonth() + 1}月${now.getDate()}日 ${weekdays[now.getDay()]}`;
    }
}

// ===== Data Storage =====
function loadData() {
    try {
        const saved = localStorage.getItem('aiPhoneV8');
        if (saved) App.data = deepMerge(App.data, JSON.parse(saved));
        App.selectedRingtoneId = App.data.selectedRingtoneId || 'gentle-morning';
    } catch (e) { console.error('Load failed:', e); }
}

function saveData() {
    try {
        localStorage.setItem('aiPhoneV8', JSON.stringify(App.data));
    } catch (e) {
        console.error('Save failed:', e);
        showToast('存储失败 - 数据太大');
    }
}

function deepMerge(target, source) {
    const output = { ...target };
    for (const key in source) {
        if (source[key] && typeof source[key] === 'object' && !Array.isArray(source[key])) {
            output[key] = deepMerge(target[key] || {}, source[key]);
        } else {
            output[key] = source[key];
        }
    }
    return output;
}

// ===== Weather =====
async function fetchRealWeather() {
    try {
        if (navigator.geolocation) {
            navigator.geolocation.getCurrentPosition(
                async (pos) => await getWeatherByCoords(pos.coords.latitude, pos.coords.longitude),
                async () => await getWeatherByIP(),
                { timeout: 5000 }
            );
        } else {
            await getWeatherByIP();
        }
    } catch (e) { document.getElementById('weatherDesc').textContent = '获取失败'; }
}

async function getWeatherByCoords(lat, lon) {
    try {
        const response = await fetch(`https://api.open-meteo.com/v1/forecast?latitude=${lat}&longitude=${lon}&current_weather=true&timezone=auto`);
        const data = await response.json();
        if (data.current_weather) {
            const temp = Math.round(data.current_weather.temperature);
            const weatherDesc = getWeatherDescription(data.current_weather.weathercode);
            document.getElementById('weatherDesc').textContent = weatherDesc;
            document.getElementById('tempValue').textContent = temp;
            App.data.weather = { desc: weatherDesc, temp };
            saveData();
        }
    } catch (e) { console.error('Weather API error:', e); }
}

async function getWeatherByIP() {
    try {
        const ipResponse = await fetch('https://ipapi.co/json/');
        const ipData = await ipResponse.json();
        if (ipData.latitude && ipData.longitude) await getWeatherByCoords(ipData.latitude, ipData.longitude);
    } catch (e) { console.error('IP location failed:', e); }
}

function getWeatherDescription(code) {
    const weatherCodes = { 0: '晴朗', 1: '大部晴朗', 2: '局部多云', 3: '阴天', 45: '雾', 48: '雾凇', 51: '小毛毛雨', 53: '毛毛雨', 55: '大毛毛雨', 61: '小雨', 63: '中雨', 65: '大雨', 71: '小雪', 73: '中雪', 75: '大雪', 80: '小阵雨', 81: '阵雨', 82: '大阵雨', 95: '雷暴', 96: '雷暴伴冰雹' };
    return weatherCodes[code] || '未知';
}

// ===== Clock =====
function initClock() {
    updateClock();
    setInterval(updateClock, 1000);
}

function updateClock() {
    const now = new Date();
    const hours = String(now.getHours()).padStart(2, '0');
    const minutes = String(now.getMinutes()).padStart(2, '0');
    
    const timeEl = document.getElementById('timeDisplay');
    if (timeEl) timeEl.textContent = `${hours}:${minutes}`;
    
    const weekdays = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'];
    const weekdaysCn = ['星期日', '星期一', '星期二', '星期三', '星期四', '星期五', '星期六'];
    const months = ['January', 'February', 'March', 'April', 'May', 'June', 'July', 'August', 'September', 'October', 'November', 'December'];
    
    const weekdayEnEl = document.getElementById('weekdayEn');
    const weekdayCnEl = document.getElementById('weekdayCn');
    const dateEl = document.getElementById('dateDisplay');
    
    if (weekdayEnEl) weekdayEnEl.textContent = weekdays[now.getDay()];
    if (weekdayCnEl) weekdayCnEl.textContent = weekdaysCn[now.getDay()];
    if (dateEl) dateEl.textContent = `${months[now.getMonth()]}${now.getDate()}`;
    
    const calMonthEn = document.getElementById('calMonthEn');
    const calDayLarge = document.getElementById('calDayLarge');
    if (calMonthEn) calMonthEn.textContent = months[now.getMonth()];
    if (calDayLarge) calDayLarge.textContent = now.getDate();
    
    const infoTime = document.getElementById('infoTime');
    if (infoTime) infoTime.textContent = `${hours}:${minutes}`;
}

function updateClockModal() {
    const now = new Date();
    const clockTime = document.getElementById('clockTime');
    const clockDate = document.getElementById('clockDate');
    if (clockTime) clockTime.textContent = `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}:${String(now.getSeconds()).padStart(2, '0')}`;
    if (clockDate) clockDate.textContent = `${now.getFullYear()}年${now.getMonth() + 1}月${now.getDate()}日`;
}

// ===== Swipe Navigation =====
function initSwipeNavigation() {
    const viewport = document.getElementById('pagesViewport');
    const track = document.getElementById('pagesTrack');
    if (!viewport || !track) return;
    
    let viewportWidth = viewport.offsetWidth;
    window.addEventListener('resize', () => {
        viewportWidth = viewport.offsetWidth;
        goToPage(App.currentPage, false);
    });
    
    viewport.addEventListener('touchstart', (e) => {
        handleDragStart(e.touches[0].clientX, e.touches[0].clientY);
        track.style.transition = 'none';
    }, { passive: true });
    
    viewport.addEventListener('touchmove', (e) => {
        if (!App.isDragging) return;
        handleDragMove(e.touches[0].clientX, e.touches[0].clientY, viewportWidth, track);
    }, { passive: true });
    
    viewport.addEventListener('touchend', (e) => {
        if (!App.isDragging) return;
        handleDragEnd(e.changedTouches[0].clientX, viewportWidth, track);
    });
    
    viewport.addEventListener('mousedown', (e) => {
        e.preventDefault();
        handleDragStart(e.clientX, e.clientY);
        track.style.transition = 'none';
        viewport.style.cursor = 'grabbing';
    });
    
    viewport.addEventListener('mousemove', (e) => {
        if (!App.isDragging) return;
        e.preventDefault();
        handleDragMove(e.clientX, e.clientY, viewportWidth, track);
    });
    
    viewport.addEventListener('mouseup', (e) => {
        if (!App.isDragging) return;
        handleDragEnd(e.clientX, viewportWidth, track);
        viewport.style.cursor = 'grab';
    });
    
    viewport.addEventListener('mouseleave', (e) => {
        if (!App.isDragging) return;
        handleDragEnd(e.clientX, viewportWidth, track);
        viewport.style.cursor = 'grab';
    });
    
    viewport.style.cursor = 'grab';
}

function handleDragStart(clientX, clientY) {
    App.touchStartX = clientX;
    App.touchStartY = clientY;
    App.isDragging = true;
    App.dragStartTime = Date.now();
}

function handleDragMove(clientX, clientY, viewportWidth, track) {
    const diffX = clientX - App.touchStartX;
    const diffY = clientY - App.touchStartY;
    
    if (Math.abs(diffX) > Math.abs(diffY)) {
        const baseOffset = -App.currentPage * viewportWidth;
        let newOffset = baseOffset + diffX;
        if (newOffset > 0) newOffset = newOffset * 0.3;
        else if (newOffset < -(App.totalPages - 1) * viewportWidth) {
            newOffset = -(App.totalPages - 1) * viewportWidth + (newOffset + (App.totalPages - 1) * viewportWidth) * 0.3;
        }
        track.style.transform = `translateX(${newOffset}px)`;
        App.trackOffset = newOffset;
    }
}

function handleDragEnd(clientX, viewportWidth, track) {
    App.isDragging = false;
    const diffX = clientX - App.touchStartX;
    const duration = Date.now() - App.dragStartTime;
    const velocity = Math.abs(diffX) / duration;
    
    track.style.transition = 'transform 0.4s cubic-bezier(0.4, 0, 0.2, 1)';
    
    const threshold = viewportWidth * 0.2;
    let newPage = App.currentPage;
    
    if (diffX < -threshold || (diffX < 0 && velocity > 0.5)) newPage = Math.min(App.currentPage + 1, App.totalPages - 1);
    else if (diffX > threshold || (diffX > 0 && velocity > 0.5)) newPage = Math.max(App.currentPage - 1, 0);
    
    goToPage(newPage, true);
    App.touchStartX = 0;
    App.touchStartY = 0;
}

function goToPage(pageIndex, animate = true) {
    App.currentPage = pageIndex;
    const track = document.getElementById('pagesTrack');
    const viewport = document.getElementById('pagesViewport');
    if (track && viewport) {
        const viewportWidth = viewport.offsetWidth;
        track.style.transition = animate ? 'transform 0.4s cubic-bezier(0.4, 0, 0.2, 1)' : 'none';
        track.style.transform = `translateX(-${pageIndex * viewportWidth}px)`;
    }
}

// ===== Content Editable =====
function initContentEditable() {
    document.querySelectorAll('[contenteditable="true"]').forEach(el => {
        el.addEventListener('blur', () => {
            if (el.id) {
                App.data.customTexts[el.id] = el.textContent;
                saveData();
            }
        });
        el.addEventListener('keydown', (e) => { if (e.key === 'Enter') { e.preventDefault(); el.blur(); } });
        el.addEventListener('click', (e) => e.stopPropagation());
        el.addEventListener('mousedown', (e) => e.stopPropagation());
    });
}

// ===== Sliders =====
function initSliders() {
    const tempRange = document.getElementById('temperatureRange');
    const tempDisplay = document.getElementById('tempDisplay');
    if (tempRange && tempDisplay) {
        tempRange.addEventListener('input', () => { tempDisplay.textContent = tempRange.value; });
    }
}

// ===== Image Edit Modal =====
function initImageUploadInput() {
    const input = document.getElementById('imageUploadInput');
    if (input) input.addEventListener('change', handleImageUpload);
}

function openImageEditModal(imageId, imageName, event) {
    if (event) { event.stopPropagation(); event.preventDefault(); }
    
    if (['lock', 'global', 'page1', 'page2', 'page3'].includes(imageId)) App.editingImageType = 'wallpaper';
    else if (App.appIconsList.find(a => a.id === imageId)) App.editingImageType = 'appIcon';
    else App.editingImageType = 'widget';
    
    App.editingImageId = imageId;
    
    const nameEl = document.getElementById('editingImageName');
    if (nameEl) nameEl.textContent = imageName;
    
    const preview = document.getElementById('currentImagePreview');
    if (preview) {
        let currentSrc = '';
        if (App.editingImageType === 'wallpaper') currentSrc = App.data.wallpapers[imageId];
        else if (App.editingImageType === 'appIcon') currentSrc = App.data.appIcons[imageId];
        else currentSrc = App.data.widgetImages[imageId];
        
        preview.innerHTML = currentSrc ? `<img src="${currentSrc}" alt="">` : `<span class="no-image">未设置图片</span>`;
    }
    
    const urlInput = document.getElementById('imageUrlInput');
    if (urlInput) urlInput.value = '';
    
    openModal('imageEditModal');
}

function triggerImageUpload() {
    document.getElementById('imageUploadInput')?.click();
}

function handleImageUpload(event) {
    const file = event.target.files[0];
    if (!file || !App.editingImageId) return;
    
    const reader = new FileReader();
    reader.onload = (e) => {
        saveImageData(e.target.result);
        closeModal('imageEditModal');
        showToast('图片已更新');
    };
    reader.readAsDataURL(file);
    event.target.value = '';
}

function saveImageFromUrl(event) {
    if (event) event.stopPropagation();
    const urlInput = document.getElementById('imageUrlInput');
    const url = urlInput ? urlInput.value.trim() : '';
    if (!url || !App.editingImageId) { showToast('请输入URL'); return; }
    saveImageData(url);
    closeModal('imageEditModal');
    showToast('图片已更新');
}

function saveImageData(src) {
    if (App.editingImageType === 'wallpaper') {
        App.data.wallpapers[App.editingImageId] = src;
        applyWallpapers();
        updateWallpaperPreviews();
    } else if (App.editingImageType === 'appIcon') {
        App.data.appIcons[App.editingImageId] = src;
        applyAppIcon(App.editingImageId, src);
    } else {
        App.data.widgetImages[App.editingImageId] = src;
        applyWidgetImage(App.editingImageId, src);
    }
    saveData();
    
    if (document.getElementById('appearanceModal').classList.contains('active')) {
        renderAppIconsGrid();
        renderWidgetImagesGrid();
    }
}

function clearCurrentImage(event) {
    if (event) event.stopPropagation();
    
    if (App.editingImageType === 'wallpaper') {
        App.data.wallpapers[App.editingImageId] = '';
        applyWallpapers();
        updateWallpaperPreviews();
    } else if (App.editingImageType === 'appIcon') {
        App.data.appIcons[App.editingImageId] = '';
        applyAppIcon(App.editingImageId, App.defaultPlaceholder);
    } else {
        App.data.widgetImages[App.editingImageId] = '';
        applyWidgetImage(App.editingImageId, App.defaultPlaceholder);
    }
    
    saveData();
    closeModal('imageEditModal');
    showToast('图片已清除');
}

// ===== Apply Functions =====
function applyWidgetImage(imageId, src) {
    const img = document.getElementById(imageId);
    if (img) img.src = src || App.defaultPlaceholder;
}

function applyAppIcon(appId, src) {
    const img = document.getElementById(`appIconImg-${appId}`);
    if (img) img.src = src || App.defaultPlaceholder;
}

function applyWallpapers() {
    const { global, page1, page2, page3, lock } = App.data.wallpapers;
    
    const lockWallpaper = document.getElementById('lockWallpaper');
    if (lockWallpaper) lockWallpaper.style.backgroundImage = lock ? `url(${lock})` : '';
    
    const globalWallpaper = document.getElementById('globalWallpaper');
    if (globalWallpaper) globalWallpaper.style.backgroundImage = global ? `url(${global})` : '';
    
    ['page1', 'page2', 'page3'].forEach((key) => {
        const bg = document.getElementById(`${key}Bg`);
        const wp = App.data.wallpapers[key];
        if (bg) {
            bg.style.backgroundImage = wp ? `url(${wp})` : '';
            bg.style.opacity = wp ? '1' : '0';
        }
    });
}

function updateWallpaperPreviews() {
    const { global, page1, page2, page3, lock } = App.data.wallpapers;
    const previews = {
        'wpPreviewLock': { src: lock, label: '锁屏' },
        'wpPreviewGlobal': { src: global, label: '全局' },
        'wpPreview1': { src: page1, label: 'P1' },
        'wpPreview2': { src: page2, label: 'P2' },
        'wpPreview3': { src: page3, label: 'P3' }
    };
    
    Object.entries(previews).forEach(([id, { src, label }]) => {
        const el = document.getElementById(id);
        if (el) {
            el.style.backgroundImage = src ? `url(${src})` : '';
            el.innerHTML = src ? '' : `<span>${label}</span>`;
        }
    });
}

// ===== Appearance Modal Grids =====
function renderAppIconsGrid() {
    const grid = document.getElementById('appIconsGrid');
    if (!grid) return;
    
    grid.innerHTML = App.appIconsList.map(app => `
        <div class="app-icon-edit-item" onclick="openImageEditModal('${app.id}', '${app.name}', event)">
            <div class="icon-preview">
                <img src="${App.data.appIcons[app.id] || App.defaultPlaceholder}" alt="">
            </div>
            <span>${app.name}</span>
        </div>
    `).join('');
}

function renderWidgetImagesGrid() {
    const grid = document.getElementById('widgetImagesGrid');
    if (!grid) return;
    
    grid.innerHTML = App.widgetImagesList.map(widget => `
        <div class="widget-image-edit-item" onclick="openImageEditModal('${widget.id}', '${widget.name}', event)">
            <div class="widget-preview">
                <img src="${App.data.widgetImages[widget.id] || App.defaultPlaceholder}" alt="">
            </div>
            <span>${widget.name}</span>
        </div>
    `).join('');
}

// ===== Toggle Saved Themes Panel =====
function toggleSavedThemesPanel(event) {
    if (event) event.stopPropagation();
    const panel = document.getElementById('savedThemesPanel');
    const icon = document.getElementById('savedThemesToggleIcon');
    if (panel && icon) {
        const isExpanded = panel.classList.contains('expanded');
        panel.classList.toggle('expanded', !isExpanded);
        icon.classList.toggle('expanded', !isExpanded);
    }
}

// ===== Theme Save/Load =====
function saveThemeAs(event) {
    if (event) event.stopPropagation();
    const nameInput = document.getElementById('themeNameInput');
    const name = nameInput ? nameInput.value.trim() : '';
    if (!name) { showToast('请输入主题名称'); return; }
    
    App.data.savedThemes.push({
        id: Date.now(),
        name: name,
        wallpapers: { ...App.data.wallpapers },
        widgetImages: { ...App.data.widgetImages },
        appIcons: { ...App.data.appIcons }
    });
    
    saveData();
    renderSavedThemes();
    if (nameInput) nameInput.value = '';
    showToast('主题已保存: ' + name);
}

function loadTheme(id) {
    const theme = App.data.savedThemes.find(t => t.id === id);
    if (!theme) return;
    
    App.data.wallpapers = { ...theme.wallpapers };
    App.data.widgetImages = { ...theme.widgetImages };
    App.data.appIcons = { ...theme.appIcons };
    
    applyAllData();
    saveData();
    showToast('主题已加载: ' + theme.name);
}

function deleteTheme(id, event) {
    if (event) event.stopPropagation();
    App.data.savedThemes = App.data.savedThemes.filter(t => t.id !== id);
    saveData();
    renderSavedThemes();
    showToast('主题已删除');
}

function renderSavedThemes() {
    const list = document.getElementById('savedThemesList');
    if (!list) return;
    
    if (!App.data.savedThemes || App.data.savedThemes.length === 0) {
        list.innerHTML = '<div style="text-align:center;color:var(--text-muted);padding:10px;font-size:11px;">暂无保存的主题</div>';
        return;
    }
    
    list.innerHTML = App.data.savedThemes.map(theme => `
        <div class="saved-theme-item" onclick="loadTheme(${theme.id})">
            <span class="theme-name">${theme.name}</span>
            <button class="theme-delete" onclick="deleteTheme(${theme.id}, event)">×</button>
        </div>
    `).join('');
}

// ===== API Settings =====
async function fetchModels(event) {
    if (event) event.stopPropagation();
    const apiKey = document.getElementById('apiKeyInput')?.value;
    const baseUrl = document.getElementById('apiBaseUrl')?.value || 'https://api.openai.com/v1';
    if (!apiKey) { showToast('请先输入API Key'); return; }
    
    const status = document.getElementById('apiStatus');
    if (status) { status.className = 'api-status loading'; status.textContent = '正在获取模型列表...'; }
    
    try {
        const response = await fetch(`${baseUrl}/models`, { headers: { 'Authorization': `Bearer ${apiKey}` } });
        const data = await response.json();
        
        if (data.data) {
            const models = data.data.map(m => m.id).sort();
            App.data.settings.availableModels = models;
            
            const dropdown = document.getElementById('modelsDropdown');
            if (dropdown) {
                dropdown.innerHTML = models.map(m => `<div class="model-option" onclick="selectModel('${m}')">${m}</div>`).join('');
                dropdown.classList.add('show');
            }
            if (status) { status.className = 'api-status success'; status.textContent = `找到 ${models.length} 个模型`; }
        } else throw new Error(data.error?.message || '获取模型失败');
    } catch (e) {
        if (status) { status.className = 'api-status error'; status.textContent = e.message; }
    }
}

function selectModel(modelName) {
    const input = document.getElementById('modelInput');
    if (input) input.value = modelName;
    document.getElementById('modelsDropdown')?.classList.remove('show');
}

async function testApiConnection(event) {
    if (event) event.stopPropagation();
    const apiKey = document.getElementById('apiKeyInput')?.value;
    const baseUrl = document.getElementById('apiBaseUrl')?.value || 'https://api.openai.com/v1';
    if (!apiKey) { showToast('请输入API Key'); return; }
    
    const status = document.getElementById('apiStatus');
    if (status) { status.className = 'api-status loading'; status.textContent = '正在测试连接...'; }
    
    try {
        const response = await fetch(`${baseUrl}/models`, { headers: { 'Authorization': `Bearer ${apiKey}` } });
        if (response.ok) { if (status) { status.className = 'api-status success'; status.textContent = '连接成功!'; } }
        else throw new Error('认证失败');
    } catch (e) { if (status) { status.className = 'api-status error'; status.textContent = e.message; } }
}

function saveApiSettings(event) {
    if (event) event.stopPropagation();
    App.data.settings.apiKey = document.getElementById('apiKeyInput')?.value || '';
    App.data.settings.apiBaseUrl = document.getElementById('apiBaseUrl')?.value || 'https://api.openai.com/v1';
    App.data.settings.model = document.getElementById('modelInput')?.value || 'gpt-4o';
    App.data.settings.temperature = parseFloat(document.getElementById('temperatureRange')?.value) || 0.7;
    saveData();
    showToast('API设置已保存');
    closeModal('apiSettingsModal');
}

function saveApiConfigAs(event) {
    if (event) event.stopPropagation();
    const nameInput = document.getElementById('configNameInput');
    const name = nameInput ? nameInput.value.trim() : '';
    if (!name) { showToast('请输入配置名称'); return; }
    
    App.data.savedApiConfigs.push({
        id: Date.now(),
        name: name,
        apiKey: document.getElementById('apiKeyInput')?.value || '',
        apiBaseUrl: document.getElementById('apiBaseUrl')?.value || 'https://api.openai.com/v1',
        model: document.getElementById('modelInput')?.value || 'gpt-4o',
        temperature: parseFloat(document.getElementById('temperatureRange')?.value) || 0.7
    });
    
    saveData();
    renderSavedConfigs();
    if (nameInput) nameInput.value = '';
    showToast('配置已保存: ' + name);
}

function loadApiConfig(id) {
    const config = App.data.savedApiConfigs.find(c => c.id === id);
    if (!config) return;
    document.getElementById('apiKeyInput').value = config.apiKey || '';
    document.getElementById('apiBaseUrl').value = config.apiBaseUrl || 'https://api.openai.com/v1';
    document.getElementById('modelInput').value = config.model || 'gpt-4o';
    document.getElementById('temperatureRange').value = config.temperature || 0.7;
    document.getElementById('tempDisplay').textContent = config.temperature || 0.7;
    showToast('已加载: ' + config.name);
}

function deleteApiConfig(id, event) {
    if (event) event.stopPropagation();
    App.data.savedApiConfigs = App.data.savedApiConfigs.filter(c => c.id !== id);
    saveData();
    renderSavedConfigs();
    showToast('配置已删除');
}

function renderSavedConfigs() {
    const list = document.getElementById('savedConfigsList');
    if (!list) return;
    
    if (!App.data.savedApiConfigs || App.data.savedApiConfigs.length === 0) {
        list.innerHTML = '<div style="text-align:center;color:var(--text-muted);padding:10px;font-size:11px;">暂无保存的配置</div>';
        return;
    }
    
    list.innerHTML = App.data.savedApiConfigs.map(config => `
        <div class="saved-config-item" onclick="loadApiConfig(${config.id})">
            <span class="config-name">${config.name}</span>
            <button class="config-delete" onclick="deleteApiConfig(${config.id}, event)">×</button>
        </div>
    `).join('');
}

function togglePassword(inputId, event) {
    if (event) event.stopPropagation();
    const input = document.getElementById(inputId);
    if (input) input.type = input.type === 'password' ? 'text' : 'password';
}

// ===== Appearance =====
function saveAppearance(event) {
    if (event) event.stopPropagation();
    saveData();
    showToast('外观设置已保存');
    closeModal('appearanceModal');
}

function resetAppearance(event) {
    if (event) event.stopPropagation();
    App.data.wallpapers = { global: '', page1: '', page2: '', page3: '', lock: '' };
    App.data.appIcons = {};
    App.data.widgetImages = {};
    applyAllData();
    saveData();
    renderAppIconsGrid();
    renderWidgetImagesGrid();
    updateWallpaperPreviews();
    showToast('外观已重置');
}

// ===== Music Player =====
function togglePlayPause(event) {
    if (event) { event.stopPropagation(); event.preventDefault(); }
    App.isPlaying = !App.isPlaying;
    const pauseIcon = document.getElementById('pauseIcon');
    const playIcon = document.getElementById('playIcon');
    const vinyl = document.getElementById('vinylRecord');
    if (pauseIcon && playIcon) {
        pauseIcon.style.display = App.isPlaying ? 'block' : 'none';
        playIcon.style.display = App.isPlaying ? 'none' : 'block';
    }
    if (vinyl) vinyl.classList.toggle('paused', !App.isPlaying);
}

// ===== Alarms =====
function initAlarmChecker() { setInterval(checkAlarms, 1000); }

function checkAlarms() {
    const now = new Date();
    const currentTime = `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`;
    
    App.data.alarms.forEach(alarm => {
        if (alarm.enabled && alarm.time === currentTime && !alarm.triggered) triggerAlarm(alarm);
        if (alarm.time !== currentTime) alarm.triggered = false;
    });
}

function triggerAlarm(alarm) {
    alarm.triggered = true;
    saveData();
    
    const alertEl = document.getElementById('alarmAlert');
    const goalText = document.getElementById('alarmGoalText');
    const audio = document.getElementById('alarmAudio');
    
    if (goalText) goalText.textContent = alarm.goal || '时间到!';
    if (alertEl) alertEl.classList.add('active');
    
    if (audio) {
        const allRingtones = getAllRingtones();
        const ringtone = allRingtones.find(r => r.id === alarm.ringtoneId) || allRingtones[0];
        if (ringtone) { audio.src = ringtone.url; audio.play().catch(() => {}); }
    }
}

function dismissAlarm() {
    document.getElementById('alarmAlert')?.classList.remove('active');
    const audio = document.getElementById('alarmAudio');
    if (audio) { audio.pause(); audio.currentTime = 0; }
}

function addAlarm(event) {
    if (event) event.stopPropagation();
    const goalInput = document.getElementById('newAlarmGoal');
    const timeInput = document.getElementById('newAlarmTime');
    const goal = goalInput ? goalInput.value.trim() : '';
    const time = timeInput ? timeInput.value : '';
    if (!time) { showToast('请设置时间'); return; }
    
    App.data.alarms.push({ id: Date.now(), goal: goal || '目标', time, ringtoneId: App.selectedRingtoneId, enabled: true, triggered: false });
    saveData();
    renderAlarmsList();
    if (goalInput) goalInput.value = '';
    if (timeInput) timeInput.value = '';
    showToast('闹钟已添加');
}

function toggleAlarm(id) {
    const alarm = App.data.alarms.find(a => a.id === id);
    if (alarm) { alarm.enabled = !alarm.enabled; saveData(); renderAlarmsList(); }
}

function deleteAlarm(id, event) {
    if (event) event.stopPropagation();
    App.data.alarms = App.data.alarms.filter(a => a.id !== id);
    saveData();
    renderAlarmsList();
    showToast('闹钟已删除');
}

function renderAlarmsList() {
    const list = document.getElementById('alarmsList');
    if (!list) return;
    
    if (App.data.alarms.length === 0) {
        list.innerHTML = '<div style="text-align:center;color:var(--text-muted);padding:20px;">暂无闹钟</div>';
        return;
    }
    
    const allRingtones = getAllRingtones();
    list.innerHTML = App.data.alarms.map(alarm => {
        const ringtone = allRingtones.find(r => r.id === alarm.ringtoneId) || allRingtones[0];
        return `
            <div class="alarm-item">
                <div class="alarm-time">${alarm.time}</div>
                <div class="alarm-info">
                    <div class="alarm-goal">${alarm.goal}</div>
                    <div class="alarm-ringtone-name">🔔 ${ringtone ? ringtone.name : 'Default'}</div>
                </div>
                <div class="alarm-toggle ${alarm.enabled ? 'active' : ''}" onclick="toggleAlarm(${alarm.id})"></div>
                <button class="alarm-delete" onclick="deleteAlarm(${alarm.id}, event)">×</button>
            </div>
        `;
    }).join('');
}

// ===== Ringtones =====
function getAllRingtones() { return [...App.defaultRingtones, ...(App.data.customRingtones || [])]; }

function toggleRingtonePanel(event) {
    if (event) event.stopPropagation();
    App.ringtonePanelExpanded = !App.ringtonePanelExpanded;
    document.getElementById('ringtonePanel')?.classList.toggle('expanded', App.ringtonePanelExpanded);
    document.getElementById('ringtoneToggleIcon')?.classList.toggle('expanded', App.ringtonePanelExpanded);
}

function selectRingtone(id, event) {
    if (event) event.stopPropagation();
    App.selectedRingtoneId = id;
    App.data.selectedRingtoneId = id;
    saveData();
    renderRingtonesList();
    showToast('铃声已选择');
}

function toggleRingtonePlay(id, event) {
    if (event) event.stopPropagation();
    const ringtone = getAllRingtones().find(r => r.id === id);
    if (!ringtone) { showToast('铃声未找到'); return; }
    
    if (App.currentPlayingRingtone === id) { stopRingtonePreview(); return; }
    
    stopRingtonePreview();
    App.currentPlayingRingtone = id;
    renderRingtonesList();
    
    const audio = new Audio();
    App.previewAudioElement = audio;
    audio.addEventListener('ended', () => { App.currentPlayingRingtone = null; renderRingtonesList(); });
    audio.addEventListener('error', () => { showToast('无法播放'); App.currentPlayingRingtone = null; renderRingtonesList(); });
    audio.addEventListener('canplaythrough', () => { audio.play().catch(() => { App.currentPlayingRingtone = null; renderRingtonesList(); }); });
    audio.src = ringtone.url;
    audio.load();
}

function stopRingtonePreview() {
    if (App.previewAudioElement) { App.previewAudioElement.pause(); App.previewAudioElement.currentTime = 0; App.previewAudioElement.src = ''; }
    App.currentPlayingRingtone = null;
    renderRingtonesList();
}

function deleteRingtone(id, event) {
    if (event) event.stopPropagation();
    if (App.defaultRingtones.some(r => r.id === id)) { showToast('无法删除系统铃声'); return; }
    if (App.currentPlayingRingtone === id) stopRingtonePreview();
    if (App.selectedRingtoneId === id) { App.selectedRingtoneId = 'gentle-morning'; App.data.selectedRingtoneId = 'gentle-morning'; }
    App.data.customRingtones = App.data.customRingtones.filter(r => r.id !== id);
    saveData();
    renderRingtonesList();
    showToast('铃声已删除');
}

function renderRingtonesList() {
    const list = document.getElementById('ringtonesList');
    if (!list) return;
    
    list.innerHTML = getAllRingtones().map(r => {
        const isPlaying = App.currentPlayingRingtone === r.id;
        const isSelected = App.selectedRingtoneId === r.id;
        const isCustom = r.type === 'Local' || r.type === 'URL';
        
        let typeLabel = r.type === 'Local' ? '📁 本地' : r.type === 'URL' ? '🔗 URL' : '⚙️ 系统';
        
        return `
            <div class="ringtone-item ${isSelected ? 'selected' : ''}" onclick="selectRingtone('${r.id}', event)">
                <div class="ringtone-icon">${isSelected ? '✓' : '🔔'}</div>
                <div class="ringtone-info">
                    <div class="ringtone-name">${escapeHtml(r.name)}</div>
                    <div class="ringtone-type">${typeLabel}</div>
                </div>
                <button class="ringtone-play-btn ${isPlaying ? 'playing' : ''}" onclick="toggleRingtonePlay('${r.id}', event)">${isPlaying ? '⏸' : '▶'}</button>
                ${isCustom ? `<button class="ringtone-delete-btn" onclick="deleteRingtone('${r.id}', event)">×</button>` : ''}
            </div>
        `;
    }).join('');
}

function escapeHtml(text) {
    const div = document.createElement('div');
    div.textContent = text;
    return div.innerHTML;
}

// ===== Album =====
function initAlbumUpload() {
    document.getElementById('albumUpload')?.addEventListener('change', handleAlbumUpload);
}

function handleAlbumUpload(event) {
    const files = event.target.files;
    if (!files.length) return;
    const category = document.getElementById('uploadCategorySelect')?.value || 'Default';
    
    Array.from(files).forEach(file => {
        const reader = new FileReader();
        reader.onload = (e) => {
            App.data.albumImages.push({ id: Date.now() + Math.random(), src: e.target.result, category });
            saveData();
            renderAlbum();
        };
        reader.readAsDataURL(file);
    });
    event.target.value = '';
}

function renderAlbum() {
    const grid = document.getElementById('albumGrid');
    const categoriesContainer = document.getElementById('albumCategories');
    const categorySelect = document.getElementById('uploadCategorySelect');
    if (!grid) return;
    
    if (categoriesContainer) {
        categoriesContainer.innerHTML = ['all', ...App.data.albumCategories].map(cat => 
            `<span class="category-tag ${cat === App.currentAlbumCategory ? 'active' : ''}" onclick="filterAlbumCategory('${cat}')">${cat === 'all' ? 'All' : cat}</span>`
        ).join('');
    }
    
    if (categorySelect) {
        categorySelect.innerHTML = App.data.albumCategories.map(cat => `<option value="${cat}">${cat}</option>`).join('');
    }
    
    const filtered = App.currentAlbumCategory === 'all' ? App.data.albumImages : App.data.albumImages.filter(img => img.category === App.currentAlbumCategory);
    
    grid.innerHTML = filtered.length === 0 ? '<div class="album-empty">暂无图片</div>' : 
        filtered.map(img => `<div class="album-item"><img src="${img.src}" alt=""><button class="delete-btn" onclick="deleteAlbumImage('${img.id}', event)">×</button></div>`).join('');
}

function filterAlbumCategory(category) { App.currentAlbumCategory = category; renderAlbum(); }

function addCategory(event) {
    if (event) event.stopPropagation();
    const input = document.getElementById('newCategoryInput');
    const name = input ? input.value.trim() : '';
    if (!name) return;
    if (App.data.albumCategories.includes(name)) { showToast('分类已存在'); return; }
    App.data.albumCategories.push(name);
    saveData();
    renderAlbum();
    if (input) input.value = '';
}

function deleteAlbumImage(id, event) {
    if (event) event.stopPropagation();
    App.data.albumImages = App.data.albumImages.filter(img => img.id != id);
    saveData();
    renderAlbum();
}

// ===== Calendar =====
function renderCalendar() {
    const container = document.getElementById('calendarDays');
    const titleEl = document.getElementById('calendarMonthTitle');
    if (!container) return;
    
    const year = App.calendarDate.getFullYear();
    const month = App.calendarDate.getMonth();
    const monthNames = ['1月', '2月', '3月', '4月', '5月', '6月', '7月', '8月', '9月', '10月', '11月', '12月'];
    if (titleEl) titleEl.textContent = `${year}年${monthNames[month]}`;
    
    const firstDay = new Date(year, month, 1);
    const lastDay = new Date(year, month + 1, 0);
    const startDayOfWeek = firstDay.getDay();
    const daysInMonth = lastDay.getDate();
    const today = new Date();
    const isCurrentMonth = today.getFullYear() === year && today.getMonth() === month;
    
    let html = '';
    const prevMonthLastDay = new Date(year, month, 0).getDate();
    for (let i = startDayOfWeek - 1; i >= 0; i--) html += `<div class="calendar-day other-month">${prevMonthLastDay - i}</div>`;
    
    for (let d = 1; d <= daysInMonth; d++) {
        const dateStr = `${year}-${String(month + 1).padStart(2, '0')}-${String(d).padStart(2, '0')}`;
        const hasTodo = App.data.todos[dateStr]?.length > 0;
        const hasSpecial = !!App.data.specialDates[dateStr];
        let classes = 'calendar-day';
        if (isCurrentMonth && d === today.getDate()) classes += ' today';
        if (App.selectedDate === dateStr) classes += ' selected';
        if (hasTodo || hasSpecial) classes += ' has-event';
        html += `<div class="${classes}" onclick="selectDate('${dateStr}')">${d}</div>`;
    }
    
    const remaining = 42 - (startDayOfWeek + daysInMonth);
    for (let d = 1; d <= remaining; d++) html += `<div class="calendar-day other-month">${d}</div>`;
    
    container.innerHTML = html;
}

function prevMonth(event) { if (event) event.stopPropagation(); App.calendarDate.setMonth(App.calendarDate.getMonth() - 1); renderCalendar(); }
function nextMonth(event) { if (event) event.stopPropagation(); App.calendarDate.setMonth(App.calendarDate.getMonth() + 1); renderCalendar(); }

function selectDate(dateStr) {
    App.selectedDate = dateStr;
    document.getElementById('selectedDateLabel').textContent = dateStr;
    renderCalendar();
    renderTodos();
}

function renderTodos() {
    const list = document.getElementById('todoList');
    if (!list || !App.selectedDate) return;
    const todos = App.data.todos[App.selectedDate] || [];
    
    list.innerHTML = todos.length === 0 ? '<div style="text-align:center;color:var(--text-muted);padding:10px;">暂无待办</div>' :
        todos.map((todo, i) => `
            <div class="todo-item ${todo.done ? 'completed' : ''}">
                <div class="todo-check ${todo.done ? 'done' : ''}" onclick="toggleTodo('${App.selectedDate}', ${i})"></div>
                <span class="todo-text">${todo.text}</span>
                <span class="todo-time">${todo.time || ''}</span>
                <button class="todo-delete" onclick="deleteTodo('${App.selectedDate}', ${i})">×</button>
            </div>
        `).join('');
}

function addTodo(event) {
    if (event) event.stopPropagation();
    if (!App.selectedDate) { showToast('请先选择日期'); return; }
    const textInput = document.getElementById('newTodoText');
    const timeInput = document.getElementById('newTodoTime');
    const text = textInput ? textInput.value.trim() : '';
    const time = timeInput ? timeInput.value : '';
    if (!text) return;
    
    if (!App.data.todos[App.selectedDate]) App.data.todos[App.selectedDate] = [];
    App.data.todos[App.selectedDate].push({ text, time, done: false });
    saveData();
    renderTodos();
    renderCalendar();
    if (textInput) textInput.value = '';
    if (timeInput) timeInput.value = '';
}

function toggleTodo(dateStr, index) {
    if (App.data.todos[dateStr]?.[index]) {
        App.data.todos[dateStr][index].done = !App.data.todos[dateStr][index].done;
        saveData();
        renderTodos();
    }
}

function deleteTodo(dateStr, index) {
    if (App.data.todos[dateStr]) {
        App.data.todos[dateStr].splice(index, 1);
        saveData();
        renderTodos();
        renderCalendar();
    }
}

// ===== Special Dates =====
function renderSpecialDates() {
    const list = document.getElementById('specialDatesList');
    if (!list) return;
    const entries = Object.entries(App.data.specialDates);
    
    list.innerHTML = entries.length === 0 ? '<div style="text-align:center;color:var(--text-muted);padding:10px;">暂无特殊日期</div>' :
        entries.map(([date, text]) => `
            <div class="special-item">
                <span class="special-text">${date}: ${text}</span>
                <button class="special-delete" onclick="deleteSpecialDate('${date}')">×</button>
            </div>
        `).join('');
}

function addSpecialDate(event) {
    if (event) event.stopPropagation();
    const dateInput = document.getElementById('newSpecialDate');
    const textInput = document.getElementById('newSpecialText');
    const date = dateInput ? dateInput.value : '';
    const text = textInput ? textInput.value.trim() : '';
    if (!date || !text) return;
    
    App.data.specialDates[date] = text;
    saveData();
    renderSpecialDates();
    renderCalendar();
    if (dateInput) dateInput.value = '';
    if (textInput) textInput.value = '';
}

function deleteSpecialDate(date) {
    delete App.data.specialDates[date];
    saveData();
    renderSpecialDates();
    renderCalendar();
}

// ===== Worldbook =====
function renderWorldbook() {
    const list = document.getElementById('worldbookList');
    if (!list) return;
    
    list.innerHTML = App.data.worldbook.length === 0 ? '<div style="text-align:center;color:var(--text-muted);padding:20px;">暂无条目</div>' :
        App.data.worldbook.map((entry, i) => `
            <div class="worldbook-entry">
                <div class="keyword">${escapeHtml(entry.keyword)}</div>
                <div class="content">${escapeHtml(entry.content)}</div>
                <div class="actions"><button onclick="deleteWorldbookEntry(${i})">删除</button></div>
            </div>
        `).join('');
}

function addWorldbookEntry(event) {
    if (event) event.stopPropagation();
    const keywordInput = document.getElementById('entryKeyword');
    const contentInput = document.getElementById('entryContent');
    const keyword = keywordInput ? keywordInput.value.trim() : '';
    const content = contentInput ? contentInput.value.trim() : '';
    if (!keyword || !content) return;
    
    App.data.worldbook.push({ keyword, content });
    saveData();
    renderWorldbook();
    if (keywordInput) keywordInput.value = '';
    if (contentInput) contentInput.value = '';
    showToast('条目已添加');
}

function deleteWorldbookEntry(index) {
    App.data.worldbook.splice(index, 1);
    saveData();
    renderWorldbook();
}

// ===== Apply All Data =====
function applyAllData() {
    applyWallpapers();
    updateWallpaperPreviews();
    App.widgetImagesList.forEach(w => applyWidgetImage(w.id, App.data.widgetImages[w.id] || App.defaultPlaceholder));
    App.appIconsList.forEach(app => applyAppIcon(app.id, App.data.appIcons[app.id] || App.defaultPlaceholder));
    Object.entries(App.data.customTexts).forEach(([id, text]) => { const el = document.getElementById(id); if (el) el.textContent = text; });
    
    const { apiKey, apiBaseUrl, model, temperature } = App.data.settings;
    if (document.getElementById('apiKeyInput')) document.getElementById('apiKeyInput').value = apiKey || '';
    if (document.getElementById('apiBaseUrl')) document.getElementById('apiBaseUrl').value = apiBaseUrl || 'https://api.openai.com/v1';
    if (document.getElementById('modelInput')) document.getElementById('modelInput').value = model || 'gpt-4o';
    if (document.getElementById('temperatureRange')) document.getElementById('temperatureRange').value = temperature || 0.7;
    if (document.getElementById('tempDisplay')) document.getElementById('tempDisplay').textContent = temperature || 0.7;
    
    if (App.data.weather) {
        if (document.getElementById('weatherDesc')) document.getElementById('weatherDesc').textContent = App.data.weather.desc;
        if (document.getElementById('tempValue')) document.getElementById('tempValue').textContent = App.data.weather.temp;
    }
    
    App.selectedRingtoneId = App.data.selectedRingtoneId || 'gentle-morning';
    updateDailyPoem();
    renderChatHistory();
    renderAlbum();
}

// ===== Modal =====
function openModal(modalId, event) {
    if (event) { event.stopPropagation(); event.preventDefault(); }
    const modal = document.getElementById(modalId);
    if (modal) {
        modal.classList.add('active');
        if (modalId === 'calendarModal') { renderCalendar(); renderSpecialDates(); }
        else if (modalId === 'worldbookModal') renderWorldbook();
        else if (modalId === 'albumModal') renderAlbum();
        else if (modalId === 'clockModal') { renderAlarmsList(); renderRingtonesList(); App.ringtonePanelExpanded = false; document.getElementById('ringtonePanel')?.classList.remove('expanded'); document.getElementById('ringtoneToggleIcon')?.classList.remove('expanded'); }
        else if (modalId === 'apiSettingsModal') renderSavedConfigs();
        else if (modalId === 'appearanceModal') { renderAppIconsGrid(); renderWidgetImagesGrid(); renderSavedThemes(); updateWallpaperPreviews(); }
    }
}

function closeModal(modalId, event) {
    if (event) { event.stopPropagation(); event.preventDefault(); }
    document.getElementById(modalId)?.classList.remove('active');
    document.getElementById('modelsDropdown')?.classList.remove('show');
    if (modalId === 'clockModal') stopRingtonePreview();
}

// ===== Wechat =====
function openWechat(event) {
    if (event) { event.stopPropagation(); event.preventDefault(); }
    document.getElementById('wechatModal')?.classList.add('active');
    renderChatHistory();
}

function renderChatHistory() {
    const container = document.getElementById('wechatMessages');
    if (!container) return;
    
    let html = '<div class="msg-date">Today</div>';
    if (App.data.chatHistory.length === 0) {
        html += `<div class="chat-msg received"><div class="msg-bubble">你好！有什么可以帮助你的吗？</div><div class="msg-time">12:00</div></div>`;
    } else {
        App.data.chatHistory.forEach(msg => {
            html += `<div class="chat-msg ${msg.role === 'user' ? 'sent' : 'received'}"><div class="msg-bubble">${escapeHtml(msg.content)}</div><div class="msg-time">${msg.time || ''}</div></div>`;
        });
    }
    container.innerHTML = html;
    container.scrollTop = container.scrollHeight;
}

async function sendMessage(event) {
    if (event) { event.stopPropagation(); event.preventDefault(); }
    const input = document.getElementById('wechatInput');
    const message = input ? input.value.trim() : '';
    if (!message) return;
    
    const now = new Date();
    const time = `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`;
    
    App.data.chatHistory.push({ role: 'user', content: message, time });
    saveData();
    renderChatHistory();
    if (input) input.value = '';
    
    const apiKey = App.data.settings.apiKey;
    if (!apiKey) { App.data.chatHistory.push({ role: 'assistant', content: '请先配置API Key', time }); saveData(); renderChatHistory(); return; }
    
    const messages = [{ role: 'system', content: buildSystemPrompt() }, ...App.data.chatHistory.map(m => ({ role: m.role, content: m.content }))];
    
    try {
        const response = await fetch(`${App.data.settings.apiBaseUrl || 'https://api.openai.com/v1'}/chat/completions`, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json', 'Authorization': `Bearer ${apiKey}` },
            body: JSON.stringify({ model: App.data.settings.model || 'gpt-4o', messages, temperature: App.data.settings.temperature || 0.7 })
        });
        const data = await response.json();
        if (data.choices?.[0]) { App.data.chatHistory.push({ role: 'assistant', content: data.choices[0].message.content, time }); saveData(); renderChatHistory(); }
        else if (data.error) throw new Error(data.error.message);
    } catch (e) { App.data.chatHistory.push({ role: 'assistant', content: `错误: ${e.message}`, time }); saveData(); renderChatHistory(); }
}

function buildSystemPrompt() {
    let prompt = 'You are a helpful AI assistant. Be friendly and concise.';
    if (App.data.worldbook.length > 0) {
        prompt += '\n\nCharacter Info:\n';
        App.data.worldbook.forEach(entry => { prompt += `- ${entry.keyword}: ${entry.content}\n`; });
    }
    return prompt;
}

// ===== Handle App Click =====
function handleAppClick(appName, event) {
    if (event) { event.stopPropagation(); event.preventDefault(); }
    showToast(`${appName} - 即将推出`);
}

// ===== Toast =====
function showToast(message) {
    const toast = document.getElementById('toast');
    if (toast) {
        toast.textContent = message;
        toast.classList.add('show');
        setTimeout(() => toast.classList.remove('show'), 2500);
    }
}

/* ========================================
   WeChat App Module - Ultimate Fixed Version
   完整修复所有bug + 日程表系统
   ======================================== */

const WeChatApp = {
    currentContactId: null,
    currentTab: 'chatList',
    isTypingMap: {}, // 改为Map，每个角色独立
    longPressTimer: null,
    selectedMessageIndex: null,
    editingMessageIndex: null,
    multiselectMode: false,
    selectedMessages: new Set(),
    quotedMessageContent: null,
    quotedMessageAuthor: null,
    scheduleCalendarDate: new Date(),
    currentScheduleDate: null,
    
    data: {
        contacts: [],
        chats: {},
        chatBackgrounds: {},
        userProfiles: {},
        contextCounts: {},
        weatherSettings: {},
        favorites: [],
        schedules: {}, // contactId -> { bigEvents: [], dailySchedules: {} }
    },
    
    init() {
        this.loadWeChatData();
        
        const tempSlider = document.getElementById('charTemp');
        const tempValue = document.getElementById('charTempValue');
        if (tempSlider && tempValue) {
            tempSlider.addEventListener('input', (e) => {
                tempValue.textContent = e.target.value;
            });
        }
        
        const chatInput = document.getElementById('chatInput');
        if (chatInput) {
            chatInput.addEventListener('keypress', (e) => {
                if (e.key === 'Enter' && !e.shiftKey) {
                    e.preventDefault();
                    sendWechatMessage();
                }
            });
        }
        
        const userAvatarUpload = document.getElementById('userAvatarUpload');
        if (userAvatarUpload) {
            userAvatarUpload.addEventListener('change', (e) => {
                const file = e.target.files[0];
                if (file) {
                    const reader = new FileReader();
                    reader.onload = (ev) => {
                        document.getElementById('userAvatar').value = ev.target.result;
                    };
                    reader.readAsDataURL(file);
                }
            });
        }
        
        // 全局点击关闭菜单
        document.addEventListener('click', (e) => {
            const menu = document.getElementById('messageActionMenu');
            if (menu && menu.style.display === 'block' && !menu.contains(e.target)) {
                menu.style.display = 'none';
            }
        });
    },
    
    loadWeChatData() {
        try {
            const saved = localStorage.getItem('wechat_data_v6');
            if (saved) {
                const parsed = JSON.parse(saved);
                this.data = { ...this.data, ...parsed };
                
                // 确保schedules存在
                if (!this.data.schedules) this.data.schedules = {};
            }
        } catch (e) {
            console.error('Failed to load WeChat data:', e);
        }
        this.updateFavoritesCount();
    },
    
    saveWeChatData() {
        try {
            localStorage.setItem('wechat_data_v6', JSON.stringify(this.data));
            this.updateFavoritesCount();
        } catch (e) {
            console.error('Failed to save WeChat data:', e);
            showToast('存储失败');
        }
    },
    
    updateFavoritesCount() {
        const count = this.data.favorites.length;
        const badge = document.getElementById('favoritesCount');
        if (badge) {
            if (count > 0) {
                badge.textContent = count;
                badge.style.display = 'block';
            } else {
                badge.style.display = 'none';
            }
        }
    },
    
    renderChatList() {
        const container = document.getElementById('wechatChatListContent');
        if (!container) return;
        
        if (this.data.contacts.length === 0) {
            container.innerHTML = '<div class="wechat-placeholder"><p>暂无聊天记录<br>点击右上角添加联系人</p></div>';
            return;
        }
        
        const chatsWithMessages = this.data.contacts
            .filter(c => this.data.chats[c.id] && this.data.chats[c.id].length > 0)
            .sort((a, b) => {
                const aLast = this.data.chats[a.id][this.data.chats[a.id].length - 1];
                const bLast = this.data.chats[b.id][this.data.chats[b.id].length - 1];
                return (bLast?.timestamp || 0) - (aLast?.timestamp || 0);
            });
        
        if (chatsWithMessages.length === 0) {
            container.innerHTML = '<div class="wechat-placeholder"><p>暂无聊天记录<br>点击通讯录开始聊天</p></div>';
            return;
        }
        
        container.innerHTML = chatsWithMessages.map(contact => {
            const messages = this.data.chats[contact.id] || [];
            const lastMsg = messages[messages.length - 1];
            const unreadCount = messages.filter(m => !m.read && m.role === 'assistant').length;
            
            return `
                <div class="chat-list-item" onclick="WeChatApp.openChat('${contact.id}')">
                    <div class="chat-item-avatar">
                        <img src="${contact.avatar || App.defaultPlaceholder}" alt="">
                    </div>
                    <div class="chat-item-content">
                        <div class="chat-item-top">
                            <div class="chat-item-name">${contact.remark || contact.nickname}</div>
                            <div class="chat-item-time">${this.formatTime(lastMsg?.timestamp)}</div>
                        </div>
                        <div class="chat-item-preview">${this.getPreviewText(lastMsg)}</div>
                    </div>
                    ${unreadCount > 0 ? `<div class="chat-item-badge">${unreadCount}</div>` : ''}
                </div>
            `;
        }).join('');
    },
    
    renderContacts() {
        const container = document.getElementById('wechatContactsContent');
        if (!container) return;
        
        if (this.data.contacts.length === 0) {
            container.innerHTML = '<div class="wechat-placeholder"><p>暂无联系人<br>点击右上角添加</p></div>';
            return;
        }
        
        const grouped = {};
        this.data.contacts.forEach(contact => {
            const letter = this.getFirstLetter(contact.nickname);
            if (!grouped[letter]) grouped[letter] = [];
            grouped[letter].push(contact);
        });
        
        const sorted = Object.keys(grouped).sort((a, b) => {
            if (a === '#') return 1;
            if (b === '#') return -1;
            return a.localeCompare(b);
        });
        
        container.innerHTML = sorted.map(letter => `
            <div class="contact-group-header">${letter}</div>
            ${grouped[letter].map(contact => `
                <div class="contact-item" onclick="WeChatApp.openChat('${contact.id}')">
                    <div class="contact-item-avatar">
                        <img src="${contact.avatar || App.defaultPlaceholder}" alt="">
                    </div>
                    <div class="contact-item-name">${contact.remark || contact.nickname}</div>
                </div>
            `).join('')}
        `).join('');
    },
    
    openChat(contactId) {
        this.currentContactId = contactId;
        const contact = this.data.contacts.find(c => c.id === contactId);
        if (!contact) return;
        
        // 初始化数据
        if (!this.data.chats[contactId]) this.data.chats[contactId] = [];
        if (!this.data.userProfiles[contactId]) {
            this.data.userProfiles[contactId] = { avatar: '', name: 'User', prompt: '' };
        }
               if (!this.data.contextCounts[contactId]) this.data.contextCounts[contactId] = 20;
        if (!this.data.weatherSettings[contactId]) {
            this.data.weatherSettings[contactId] = { enableWeather: false, userLocation: '', charLocation: '' };
        }
        if (!this.data.schedules[contactId]) {
            this.data.schedules[contactId] = { bigEvents: [], dailySchedules: {} };
        }
        
        // 标记消息已读
        this.data.chats[contactId].forEach(msg => {
            if (msg.role === 'assistant') msg.read = true;
        });
        this.saveWeChatData();
        
        // 切换界面
        document.getElementById('wechatChatList').style.display = 'none';
        document.getElementById('wechatContacts').style.display = 'none';
        document.getElementById('wechatMoments').style.display = 'none';
        document.getElementById('wechatMe').style.display = 'none';
        document.getElementById('wechatChatScreen').style.display = 'flex';
        
        document.getElementById('chatHeaderName').textContent = contact.remark || contact.nickname;
        document.getElementById('chatHeaderStatus').textContent = contact.status || '在线';
        
        const messagesArea = document.getElementById('wechatMessagesArea');
        if (this.data.chatBackgrounds[contactId]) {
            messagesArea.style.backgroundImage = `url(${this.data.chatBackgrounds[contactId]})`;
        } else {
            messagesArea.style.backgroundImage = '';
            messagesArea.style.background = '#f5f5f5';
        }
        
        this.exitMultiselectMode();
        this.renderMessages();
        
        setTimeout(() => {
            messagesArea.scrollTop = messagesArea.scrollHeight;
        }, 100);
    },
    
    renderMessages() {
        const container = document.getElementById('wechatMessagesArea');
        if (!container || !this.currentContactId) return;
        
        const contact = this.data.contacts.find(c => c.id === this.currentContactId);
        const messages = this.data.chats[this.currentContactId] || [];
        
        if (messages.length === 0) {
            container.innerHTML = '<div class="wechat-placeholder"><p>开始聊天吧</p></div>';
            return;
        }
        
        let html = '';
        messages.forEach((msg, index) => {
            // 撤回的消息
            if (msg.recalled) {
                const recalledBy = msg.role === 'user' ? '你' : (contact.remark || contact.nickname);
                html += `<div class="message-recalled"><span class="message-recalled-text">${recalledBy}撤回了一条消息</span></div>`;
                return;
            }
            
            // 隐藏的系统消息不显示
            if (msg.hidden) return;
            
            // 时间分隔
            if (index === 0 || (msg.timestamp - messages[index - 1].timestamp) > 300000) {
                html += `<div class="message-time">${this.formatFullTime(msg.timestamp)}</div>`;
            }
            
            const isUser = msg.role === 'user';
            const avatar = isUser ? (this.data.userProfiles[this.currentContactId]?.avatar || App.defaultPlaceholder) : (contact.avatar || App.defaultPlaceholder);
            
            // 引用消息显示（微信风格）
            let quoteHtml = '';
            if (msg.quotedMessage) {
                const quoteAuthor = msg.quotedAuthor || (isUser ? (contact.remark || contact.nickname) : 'User');
                quoteHtml = `<div class="message-quote"><div class="message-quote-author">${this.escapeHtml(quoteAuthor)}</div>${this.escapeHtml(msg.quotedMessage)}</div>`;
            }
            
            // 可撤回判断
            const canRecall = isUser && (Date.now() - msg.timestamp) < 120000 && !msg.recalled;
            
            html += `
                <div class="message-wrapper ${isUser ? 'sent' : 'received'}" 
                     data-index="${index}"
                     data-can-recall="${canRecall}"
                     oncontextmenu="WeChatApp.showMessageMenu(event, ${index}); return false;"
                     ontouchstart="WeChatApp.handleTouchStart(event, ${index})"
                     ontouchend="WeChatApp.handleTouchEnd(event)"
                     ontouchmove="WeChatApp.handleTouchMove(event)"
                     onclick="WeChatApp.handleMessageClick(${index}, event)">
                    ${this.multiselectMode ? `<div class="message-checkbox ${this.selectedMessages.has(index) ? 'checked' : ''}" onclick="WeChatApp.toggleMessageSelect(${index}, event)"></div>` : ''}
                    <div class="message-avatar">
                        <img src="${avatar}" alt="">
                    </div>
                    <div class="message-bubble">
                        ${quoteHtml}
                        ${this.escapeHtml(msg.content)}
                    </div>
                </div>
            `;
        });
        
        container.innerHTML = html;
        
        if (this.multiselectMode) {
            container.classList.add('multiselect-mode');
        } else {
            container.classList.remove('multiselect-mode');
        }
    },
    
    handleMessageClick(index, event) {
        if (this.multiselectMode) {
            this.toggleMessageSelect(index, event);
        }
    },
    
    handleTouchStart(event, index) {
        if (this.multiselectMode) return;
        
        this.touchMoved = false;
        this.longPressTarget = { event, index };
        this.longPressTimer = setTimeout(() => {
            if (!this.touchMoved) {
                this.showMessageMenu(event, index);
            }
        }, 500);
    },
    
    handleTouchMove(event) {
        this.touchMoved = true;
        if (this.longPressTimer) {
            clearTimeout(this.longPressTimer);
            this.longPressTimer = null;
        }
    },
    
    handleTouchEnd(event) {
        if (this.longPressTimer) {
            clearTimeout(this.longPressTimer);
            this.longPressTimer = null;
        }
    },
    
    showMessageMenu(event, index) {
        event.preventDefault();
        event.stopPropagation();
        
        if (this.multiselectMode) return;
        
        this.selectedMessageIndex = index;
        const messages = this.data.chats[this.currentContactId];
        const msg = messages[index];
        
        if (!msg || msg.recalled) return;
        
        const isUser = msg.role === 'user';
        const canRecall = isUser && (Date.now() - msg.timestamp) < 120000;
        
        const menu = document.getElementById('messageActionMenu');
        let menuHtml = `<div class="menu-option" onclick="WeChatApp.copyMessageByIndex(${index})">复制</div>`;
        menuHtml += `<div class="menu-option" onclick="WeChatApp.quoteMessageByIndex(${index})">引用</div>`;
        
        if (isUser) {
            menuHtml += `<div class="menu-option" onclick="WeChatApp.editMessageByIndex(${index})">编辑</div>`;
        }
        
        if (canRecall) {
            menuHtml += `<div class="menu-option" onclick="WeChatApp.recallMessageByIndex(${index})">撤回</div>`;
        }
        
        menuHtml += `<div class="menu-option" onclick="WeChatApp.deleteMessageByIndex(${index})">删除</div>`;
        
        menu.innerHTML = menuHtml;
        
        // 计算菜单位置
        const touch = event.touches ? event.touches[0] : event;
        const x = touch.clientX;
        const y = touch.clientY;
        
        menu.style.left = Math.min(x, window.innerWidth - 140) + 'px';
        menu.style.top = Math.max(y - 150, 10) + 'px';
        menu.style.display = 'block';
    },
    
    copyMessageByIndex(index) {
        if (!this.currentContactId) return;
        const messages = this.data.chats[this.currentContactId];
        if (messages[index] && !messages[index].recalled) {
            navigator.clipboard.writeText(messages[index].content)
                .then(() => showToast('已复制'))
                .catch(() => {
                    // 备用方案
                    const textarea = document.createElement('textarea');
                    textarea.value = messages[index].content;
                    document.body.appendChild(textarea);
                    textarea.select();
                    document.execCommand('copy');
                    document.body.removeChild(textarea);
                    showToast('已复制');
                });
        }
        document.getElementById('messageActionMenu').style.display = 'none';
    },
    
    quoteMessageByIndex(index) {
        if (!this.currentContactId) return;
        const messages = this.data.chats[this.currentContactId];
        const contact = this.data.contacts.find(c => c.id === this.currentContactId);
        
        if (messages[index] && !messages[index].recalled) {
            const msg = messages[index];
            this.quotedMessageContent = msg.content;
            this.quotedMessageAuthor = msg.role === 'user' ? 'User' : (contact.remark || contact.nickname);
            
            const quotePreview = document.getElementById('quotePreview');
            const quoteAuthor = document.getElementById('quoteAuthor');
            const quoteText = document.getElementById('quoteText');
            
            if (quoteAuthor) quoteAuthor.textContent = this.quotedMessageAuthor;
            if (quoteText) quoteText.textContent = this.quotedMessageContent.length > 50 ? this.quotedMessageContent.slice(0, 50) + '...' : this.quotedMessageContent;
            if (quotePreview) quotePreview.style.display = 'block';
            
            document.getElementById('chatInput')?.focus();
        }
        document.getElementById('messageActionMenu').style.display = 'none';
    },
    
    editMessageByIndex(index) {
        if (!this.currentContactId) return;
        const messages = this.data.chats[this.currentContactId];
        const msg = messages[index];
        
        if (!msg || msg.recalled || msg.role !== 'user') return;
        
        this.editingMessageIndex = index;
        
        const modal = document.getElementById('editMessageModal');
        const input = document.getElementById('editMessageInput');
        
        if (input) input.value = msg.content;
        if (modal) modal.style.display = 'flex';
        
        setTimeout(() => input?.focus(), 100);
        
        document.getElementById('messageActionMenu').style.display = 'none';
    },
    
    saveEditedMessage() {
        if (!this.currentContactId || this.editingMessageIndex === null) return;
        
        const newContent = document.getElementById('editMessageInput')?.value.trim();
        if (!newContent) {
            showToast('内容不能为空');
            return;
        }
        
        const messages = this.data.chats[this.currentContactId];
        if (messages[this.editingMessageIndex]) {
            messages[this.editingMessageIndex].content = newContent;
            // 不显示已编辑标记，但保留记录
            messages[this.editingMessageIndex].editedTimestamp = Date.now();
            this.saveWeChatData();
            this.renderMessages();
            this.closeEditMessage();
            showToast('消息已编辑');
        }
    },
    
    closeEditMessage() {
        document.getElementById('editMessageModal').style.display = 'none';
        this.editingMessageIndex = null;
    },
    
    recallMessageByIndex(index) {
        if (!this.currentContactId) return;
        const messages = this.data.chats[this.currentContactId];
        const msg = messages[index];
        
        if (!msg || msg.recalled || msg.role !== 'user') return;
        
        const timeDiff = Date.now() - msg.timestamp;
        if (timeDiff > 120000) {
            showToast('超过2分钟，无法撤回');
            document.getElementById('messageActionMenu').style.display = 'none';
            return;
        }
        
        msg.recalled = true;
        msg.recalledAt = Date.now();
        
        // AI添加感知消息（隐藏显示，但AI能读取）
        messages.push({
            role: 'system',
            content: `[系统提示: User刚刚撤回了一条消息，但你不知道撤回的具体内容。你可以根据情况选择是否询问或表达好奇]`,
            timestamp: Date.now(),
            hidden: true
        });
        
        this.saveWeChatData();
        this.renderMessages();
        showToast('已撤回');
        
        document.getElementById('messageActionMenu').style.display = 'none';
    },
    
    deleteMessageByIndex(index) {
        if (!this.currentContactId) return;
        const messages = this.data.chats[this.currentContactId];
        
        if (messages[index]) {
            messages.splice(index, 1);
            this.saveWeChatData();
            this.renderMessages();
            showToast('已删除');
        }
        
        document.getElementById('messageActionMenu').style.display = 'none';
    },
    
    // ===== 多选功能 =====
    enterMultiselectMode() {
        this.multiselectMode = true;
        this.selectedMessages.clear();
        
        document.getElementById('multiselectToolbar').style.display = 'block';
        document.getElementById('wechatInputArea').style.display = 'none';
        document.getElementById('chatMenuPanel').style.display = 'none';
        document.getElementById('quotePreview').style.display = 'none';
        
        this.renderMessages();
        this.updateMultiselectCount();
    },
    
    exitMultiselectMode() {
        this.multiselectMode = false;
        this.selectedMessages.clear();
        
        document.getElementById('multiselectToolbar').style.display = 'none';
        document.getElementById('wechatInputArea').style.display = 'flex';
        
        this.renderMessages();
    },
    
    toggleMessageSelect(index, event) {
        if (event) {
            event.stopPropagation();
        }
        
        if (this.selectedMessages.has(index)) {
            this.selectedMessages.delete(index);
        } else {
            this.selectedMessages.add(index);
        }
        
        this.updateMultiselectCount();
        this.renderMessages();
    },
    
    updateMultiselectCount() {
        const count = this.selectedMessages.size;
        const countEl = document.getElementById('multiselectCount');
        if (countEl) {
            countEl.textContent = `已选择 ${count} 条`;
        }
    },
    
    deleteSelectedMessages() {
        if (this.selectedMessages.size === 0) {
            showToast('请先选择消息');
            return;
        }
        
        if (!confirm(`确定删除选中的 ${this.selectedMessages.size} 条消息吗？`)) {
            return;
        }
        
        const messages = this.data.chats[this.currentContactId];
        const indices = Array.from(this.selectedMessages).sort((a, b) => b - a);
        
        indices.forEach(index => {
            messages.splice(index, 1);
        });
        
        this.saveWeChatData();
        this.exitMultiselectMode();
        showToast('已删除');
    },
    
    favoriteSelectedMessages() {
        if (this.selectedMessages.size === 0) {
            showToast('请先选择消息');
            return;
        }
        
        const contact = this.data.contacts.find(c => c.id === this.currentContactId);
        const messages = this.data.chats[this.currentContactId];
        const indices = Array.from(this.selectedMessages).sort((a, b) => a - b);
        
        let count = 0;
        indices.forEach(index => {
            const msg = messages[index];
            if (msg && !msg.recalled) {
                this.data.favorites.push({
                    id: Date.now() + Math.random(),
                    content: msg.content,
                    contactId: this.currentContactId,
                    contactName: contact.remark || contact.nickname,
                    contactAvatar: contact.avatar,
                    timestamp: Date.now(),
                    originalTimestamp: msg.timestamp
                });
                count++;
            }
        });
        
        this.saveWeChatData();
        this.exitMultiselectMode();
        showToast(`已收藏 ${count} 条消息`);
    },
    
    // ===== 发送消息 =====
    async sendMessage() {
        const input = document.getElementById('chatInput');
        const message = input?.value.trim();
        
        if (!message || !this.currentContactId) return;
        
        const newMsg = {
            role: 'user',
            content: message,
            timestamp: Date.now(),
            read: true
        };
        
        if (this.quotedMessageContent) {
            newMsg.quotedMessage = this.quotedMessageContent;
            newMsg.quotedAuthor = this.quotedMessageAuthor;
            this.quotedMessageContent = null;
            this.quotedMessageAuthor = null;
            document.getElementById('quotePreview').style.display = 'none';
        }
        
        if (!this.data.chats[this.currentContactId]) {
            this.data.chats[this.currentContactId] = [];
        }
        this.data.chats[this.currentContactId].push(newMsg);
        
        this.saveWeChatData();
        this.renderMessages();
        this.renderChatList();
        input.value = '';
        
        const messagesArea = document.getElementById('wechatMessagesArea');
        setTimeout(() => {
            messagesArea.scrollTop = messagesArea.scrollHeight;
        }, 50);
    },
    
    async triggerAIResponse() {
        const targetContactId = this.currentContactId;
        
        if (!targetContactId) return;
        
        // 检查该角色是否正在思考（独立状态）
        if (this.isTypingMap[targetContactId]) {
            showToast('正在思考中，请稍候...');
            return;
        }
        
        const contact = this.data.contacts.find(c => c.id === targetContactId);
        if (!contact) return;
        
        if (!App.data.settings.apiKey) {
            showToast('请先在设置中配置 API Key');
            return;
        }
        
        // 标记该角色正在思考
        this.isTypingMap[targetContactId] = true;
        
        // 只在当前聊天界面显示输入状态
        if (this.currentContactId === targetContactId) {
            const statusEl = document.getElementById('chatHeaderStatus');
            const originalStatus = statusEl?.textContent || '在线';
            
            if (statusEl) {
                statusEl.textContent = '正在输入中...';
                statusEl.classList.add('typing');
            }
            
            const messagesArea = document.getElementById('wechatMessagesArea');
            const typingHtml = `
                <div class="message-wrapper received typing-wrapper">
                    <div class="message-avatar">
                        <img src="${contact.avatar || App.defaultPlaceholder}" alt="">
                    </div>
                    <div class="message-bubble">
                        <div class="typing-indicator">
                            <div class="typing-dot"></div>
                            <div class="typing-dot"></div>
                            <div class="typing-dot"></div>
                        </div>
                    </div>
                </div>
            `;
            messagesArea.insertAdjacentHTML('beforeend', typingHtml);
            messagesArea.scrollTop = messagesArea.scrollHeight;
        }
        
        try {
            const messages = await this.buildMessageHistory(contact, targetContactId);
            
            const response = await fetch(`${App.data.settings.apiBaseUrl}/chat/completions`, {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json',
                    'Authorization': `Bearer ${App.data.settings.apiKey}`
                },
                body: JSON.stringify({
                    model: App.data.settings.model || 'gpt-4o',
                    messages: messages,
                    temperature: contact.temperature || 0.9
                })
            });
            
            if (!response.ok) {
                throw new Error(`API Error: ${response.status}`);
            }
            
            const data = await response.json();
            
            // 移除输入指示器（如果还在当前界面）
            if (this.currentContactId === targetContactId) {
                const messagesArea = document.getElementById('wechatMessagesArea');
                const typingWrapper = messagesArea.querySelector('.typing-wrapper');
                if (typingWrapper) typingWrapper.remove();
            }
            
            if (data.choices && data.choices[0]) {
                const aiReply = data.choices[0].message.content.trim();
                const replies = this.splitIntoMessages(aiReply, contact);
                
                for (let i = 0; i < replies.length; i++) {
                    await this.delay(400 + Math.random() * 800);
                    
                    if (!this.data.chats[targetContactId]) {
                        this.data.chats[targetContactId] = [];
                    }
                    
                    this.data.chats[targetContactId].push({
                        role: 'assistant',
                        content: replies[i],
                        timestamp: Date.now(),
                        read: this.currentContactId === targetContactId
                    });
                    
                    this.saveWeChatData();
                    
                    // 只有在当前聊天界面才渲染
                    if (this.currentContactId === targetContactId) {
                        this.renderMessages();
                        const messagesArea = document.getElementById('wechatMessagesArea');
                        setTimeout(() => {
                            messagesArea.scrollTop = messagesArea.scrollHeight;
                        }, 50);
                    }
                }
                
                this.renderChatList();
                
                // 如果不在当前聊天界面，显示通知
                const chatScreen = document.getElementById('wechatChatScreen');
                if (chatScreen.style.display === 'none' || this.currentContactId !== targetContactId) {
                    this.showNotification(targetContactId, replies[0]);
                }
                
            } else {
                throw new Error(data.error?.message || 'API 返回格式错误');
            }
            
        } catch (error) {
            console.error('AI Response Error:', error);
            
            if (this.currentContactId === targetContactId) {
                const messagesArea = document.getElementById('wechatMessagesArea');
                const typingWrapper = messagesArea.querySelector('.typing-wrapper');
                if (typingWrapper) typingWrapper.remove();
            }
            
            showToast('AI 回复失败: ' + error.message);
        } finally {
            // 解除该角色的思考状态
            this.isTypingMap[targetContactId] = false;
            
            // 恢复状态显示
            if (this.currentContactId === targetContactId) {
                const statusEl = document.getElementById('chatHeaderStatus');
                if (statusEl) {
                    statusEl.textContent = contact.status || '在线';
                    statusEl.classList.remove('typing');
                }
            }
        }
    },
    
    async buildMessageHistory(contact, contactId) {
        const now = new Date();
        const timeStr = `${now.getHours()}:${String(now.getMinutes()).padStart(2, '0')}`;
        const dateStr = `${now.getFullYear()}年${now.getMonth() + 1}月${now.getDate()}日`;
        const weekdays = ['星期日', '星期一', '星期二', '星期三', '星期四', '星期五', '星期六'];
        const weekdayStr = weekdays[now.getDay()];
        
        const month = now.getMonth() + 1;
        let season = '';
        if (month >= 3 && month <= 5) season = '春季';
        else if (month >= 6 && month <= 8) season = '夏季';
        else if (month >= 9 && month <= 11) season = '秋季';
        else season = '冬季';
        
        const hour = now.getHours();
        let timeOfDay = '';
        if (hour >= 5 && hour < 8) timeOfDay = '清晨';
        else if (hour >= 8 && hour < 11) timeOfDay = '上午';
        else if (hour >= 11 && hour < 13) timeOfDay = '中午';
        else if (hour >= 13 && hour < 17) timeOfDay = '下午';
        else if (hour >= 17 && hour < 19) timeOfDay = '傍晚';
        else if (hour >= 19 && hour < 22) timeOfDay = '晚上';
        else timeOfDay = '深夜';
        
        let weatherInfo = '';
        const weatherSettings = this.data.weatherSettings[contactId] || {};
        
        if (weatherSettings.enableWeather) {
            const userWeather = App.data.weather ? `${App.data.weather.desc}，${App.data.weather.temp}°C` : '未知';
            const userLoc = weatherSettings.userLocation || '未知地点';
            const charLoc = weatherSettings.charLocation || '未知地点';
            
            weatherInfo = `
【天气信息】
- User所在地（${userLoc}）：${userWeather}
- Char所在地（${charLoc}）：${userWeather}`;
        }
        
        const userProfile = this.data.userProfiles[contactId] || { name: 'User', prompt: '' };
        const userInfoSection = userProfile.prompt ? `
【User信息】
名称：${userProfile.name || 'User'}
人设：${userProfile.prompt}` : '';
        
        // 获取日程信息
        const scheduleInfo = await this.getScheduleContext(contactId);
        
        const contextCount = this.data.contextCounts[contactId] || 20;
        
        // 分析时间间隔
        const messages = this.data.chats[contactId] || [];
        let timeGapInfo = '';
        
        if (messages.length >= 2) {
            const visibleMessages = messages.filter(m => !m.recalled && !m.hidden);
            const lastUserMsg = visibleMessages.slice().reverse().find(m => m.role === 'user');
            const secondLastMsg = visibleMessages.slice(0, -1).reverse().find(m => m.role === 'assistant' || m.role === 'user');
            
            if (lastUserMsg && secondLastMsg) {
                const gap = lastUserMsg.timestamp - secondLastMsg.timestamp;
                const gapMinutes = Math.floor(gap / 60000);
                
                if (gapMinutes <= 5) {
                    timeGapInfo = `
【对话状态】User在连续对话中（${gapMinutes}分钟内回复），保持对话的连贯性。`;
                } else {
                    const gapHours = Math.floor(gapMinutes / 60);
                    timeGapInfo = `
【重要】User距离上次回复已过去 ${this.formatTimeGapDetailed(gap)}。
这不是连续对话，请注意：
1. 根据时间长短和当前时间（${timeOfDay}）推测User可能在做什么
2. 如果是深夜到早上（8小时以上）：很可能在睡觉
3. 如果是白天数小时：可能在工作/学习/处理事务
4. 如果是1-3小时：可能在忙其他事情
5. 根据上下文和你的人设决定是否询问：
     - 关系亲密且性格外向：可以自然询问"刚才去干嘛了"
   - 关系一般或性格内敛：不要追问，自然继续话题
   - 注意分寸感：即使是情侣，频繁追问也让人反感
6. 如果User可能不开心才不回消息，要有情商地察觉`;
                }
            }
        }
        
        const systemPrompt = `你是 ${contact.nickname}，正在和User进行微信聊天。

【角色人设】
${contact.prompt}
${userInfoSection}

【当前时间环境】
完整日期时间：${dateStr} ${weekdayStr} ${timeStr}
季节：${season}
时段：${timeOfDay}
${weatherInfo}
${scheduleInfo}
${timeGapInfo}

【聊天规则】
1. 你完全是 ${contact.nickname}，拥有独立人格和真实生活
2. 你不知道自己是AI，你就是一个真实的人
3. 根据当前时间、日程安排做出符合常识的反应
4. 像真人微信聊天一样，分成多条短消息发送
5. 每条消息1-40字，自然分段
6. 消息数量：高冷/内向1-2条，正常2-4条，活泼3-6条
7. 可用标点表达情绪：？？ ... ！ 等
8. 严禁使用emoji表情符号
9. 根据日程表，该忙的时候要去忙，该休息要休息
10. 可以主动提及自己的日程，如"我要去上课了""午休时间到了"
11. 如果User的要求让你改变计划，日程会自动更新
12. 你可以根据上下文主动引用之前的消息（用"你刚才说..."这样的表达）
13. 如果User撤回消息，你可以表达好奇但不知道内容

【引用使用建议】
- 当需要回应之前话题时，自然地说"你刚才说的XXX..."
- 不需要特殊格式，用自然语言表达即可
- 适度使用，不要每条都引用

现在请用多条短消息回复（直接输出内容，换行分隔，不要编号）：`;
        
        const recentMessages = messages
            .filter(m => !m.hidden)
            .slice(-contextCount);
        
        const messageHistory = recentMessages.map(msg => {
            if (msg.recalled) return null;
            
            let content = msg.content;
            if (msg.quotedMessage) {
                const author = msg.quotedAuthor || 'TA';
                content = `[引用${author}: ${msg.quotedMessage}]\n${content}`;
            }
            return {
                role: msg.role === 'user' ? 'user' : msg.role === 'system' ? 'system' : 'assistant',
                content: content
            };
        }).filter(m => m !== null);
        
        const fullMessages = [
            { role: 'system', content: systemPrompt },
            ...messageHistory
        ];
        
        this.updateTokenCount(fullMessages);
        
        return fullMessages;
    },
    
    async getScheduleContext(contactId) {
        const schedule = this.data.schedules[contactId];
        if (!schedule) return '';
        
        const now = new Date();
        const today = `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, '0')}-${String(now.getDate()).padStart(2, '0')}`;
        
        let context = '\n【你的日程安排】';
        
        // 大周期事件
        if (schedule.bigEvents && schedule.bigEvents.length > 0) {
            const activeEvents = schedule.bigEvents.filter(evt => {
                return today >= evt.startDate && today <= evt.endDate;
            });
            
            if (activeEvents.length > 0) {
                context += '\n当前周期事件：';
                activeEvents.forEach(evt => {
                    context += `\n- ${evt.name}（${evt.startDate}至${evt.endDate}）：${evt.description}`;
                });
            }
        }
        
        // 今日具体行程
        if (schedule.dailySchedules && schedule.dailySchedules[today]) {
            const todaySchedule = schedule.dailySchedules[today];
            context += `\n今日行程（${today}）：`;
            
            if (todaySchedule.tasks && todaySchedule.tasks.length > 0) {
                todaySchedule.tasks.forEach(task => {
                    context += `\n- ${task.time} ${task.title}${task.desc ? '：' + task.desc : ''}`;
                });
            }
        }
        
        context += '\n注意：根据当前时间和日程，合理安排回复时机。如果正在忙碌可以说明，如果要去做某事可以提前告知。';
        
        return context;
    },
    
    updateTokenCount(messages) {
        let totalTokens = 0;
        let systemTokens = 0;
        let currentTokens = 0;
        
        messages.forEach((msg, index) => {
            const content = msg.content || '';
            const chineseChars = (content.match(/[\u4e00-\u9fa5]/g) || []).length;
            const englishWords = (content.match(/[a-zA-Z]+/g) || []).length;
            const tokens = Math.ceil(chineseChars * 1.5 + englishWords * 1.3);
            
            if (index === 0) {
                systemTokens = tokens;
            } else {
                currentTokens += tokens;
            }
            totalTokens += tokens;
        });
        
        this.lastTokenCount = { systemTokens, currentTokens, totalTokens };
    },
    
    splitIntoMessages(text, contact) {
        text = text.trim().replace(/\n\n+/g, '\n');
        text = text.replace(/第\d+条[：:]/g, '');
        
        let messages = text.split('\n').filter(s => s.trim());
        
        if (messages.length === 1) {
            const temp = [];
            let current = '';
            
            for (let i = 0; i < text.length; i++) {
                current += text[i];
                
                if (['。', '！', '？', '~', '……'].includes(text[i])) {
                    if (current.trim()) {
                        temp.push(current.trim());
                        current = '';
                    }
                } else if (text[i] === '.' && i < text.length - 2 && text[i+1] === '.' && text[i+2] === '.') {
                    current += '..';
                    i += 2;
                    if (current.trim()) {
                        temp.push(current.trim());
                        current = '';
                    }
                }
            }
            
            if (current.trim()) temp.push(current.trim());
            
            if (temp.length > 0) messages = temp;
        }
        
        const finalMessages = [];
        messages.forEach(msg => {
            if (msg.length > 40) {
                const parts = msg.split(/[，、]/);
                parts.forEach(p => {
                    if (p.trim()) finalMessages.push(p.trim());
                });
            } else {
                finalMessages.push(msg);
            }
        });
        
        let maxMessages = 4;
        
        const promptLower = contact.prompt.toLowerCase();
        if (promptLower.includes('高冷') || promptLower.includes('冷淡') || 
            promptLower.includes('内向') || promptLower.includes('话少')) {
            maxMessages = 2;
        } else if (promptLower.includes('活泼') || promptLower.includes('话多') || 
                   promptLower.includes('外向') || promptLower.includes('热情')) {
            maxMessages = 6;
        }
        
        const result = finalMessages.slice(0, Math.min(finalMessages.length, maxMessages));
        
        if (result.length === 0) {
            result.push(text || '...');
        }
        
        return result;
    },
    
    delay(ms) {
        return new Promise(resolve => setTimeout(resolve, ms));
    },
    
    showNotification(contactId, messageText) {
        const contact = this.data.contacts.find(c => c.id === contactId);
        if (!contact) return;
        
        const notif = document.getElementById('messageNotification');
        const avatar = document.getElementById('notifAvatar');
        const name = document.getElementById('notifName');
        const text = document.getElementById('notifText');
        
        if (avatar) avatar.src = contact.avatar || App.defaultPlaceholder;
        if (name) name.textContent = contact.remark || contact.nickname;
        if (text) text.textContent = messageText.length > 30 ? messageText.slice(0, 30) + '...' : messageText;
        
        notif.style.display = 'block';
        notif.dataset.contactId = contactId;
        
        setTimeout(() => {
            notif.style.display = 'none';
        }, 3000);
    },
    
    formatTime(timestamp) {
        if (!timestamp) return '';
        const date = new Date(timestamp);
        const now = new Date();
        const diff = now - date;
        
        if (diff < 60000) return '刚刚';
        if (diff < 3600000) return Math.floor(diff / 60000) + '分钟前';
        
        if (date.toDateString() === now.toDateString()) {
            return `${date.getHours()}:${String(date.getMinutes()).padStart(2, '0')}`;
        }
        
        const yesterday = new Date(now);
        yesterday.setDate(yesterday.getDate() - 1);
        if (date.toDateString() === yesterday.toDateString()) {
            return '昨天';
        }
        
        return `${date.getMonth() + 1}/${date.getDate()}`;
    },
    
    formatFullTime(timestamp) {
        const date = new Date(timestamp);
        const now = new Date();
        
        if (date.toDateString() === now.toDateString()) {
            return `${date.getHours()}:${String(date.getMinutes()).padStart(2, '0')}`;
        }
        
        const yesterday = new Date(now);
        yesterday.setDate(yesterday.getDate() - 1);
        if (date.toDateString() === yesterday.toDateString()) {
            return `昨天 ${date.getHours()}:${String(date.getMinutes()).padStart(2, '0')}`;
        }
        
        return `${date.getMonth() + 1}月${date.getDate()}日 ${date.getHours()}:${String(date.getMinutes()).padStart(2, '0')}`;
    },
    
    formatTimeGapDetailed(milliseconds) {
        const minutes = Math.floor(milliseconds / 60000);
        const hours = Math.floor(minutes / 60);
        const days = Math.floor(hours / 24);
        
        if (days > 0) {
            const remainHours = hours % 24;
            return remainHours > 0 ? `${days}天${remainHours}小时` : `${days}天`;
        }
        if (hours > 0) {
            const remainMinutes = minutes % 60;
            return remainMinutes > 0 ? `${hours}小时${remainMinutes}分钟` : `${hours}小时`;
        }
        return `${minutes}分钟`;
    },
    
    getPreviewText(msg) {
        if (!msg) return '暂无消息';
        if (msg.recalled) return '[撤回了一条消息]';
        return msg.content.length > 20 ? msg.content.slice(0, 20) + '...' : msg.content;
    },
    
    getFirstLetter(text) {
        if (!text) return '#';
        
        const char = text.charAt(0);
        const code = char.charCodeAt(0);
        
        if ((code >= 65 && code <= 90) || (code >= 97 && code <= 122)) {
            return char.toUpperCase();
        }
        
        if (code >= 48 && code <= 57) {
            return '#';
        }
        
        const pinyinMap = {
            '阿': 'A', '艾': 'A', '爱': 'A', '安': 'A', '昂': 'A',
            '八': 'B', '白': 'B', '班': 'B', '包': 'B', '宝': 'B', '北': 'B', '贝': 'B', '本': 'B', '比': 'B', '边': 'B', '冰': 'B', '波': 'B', '伯': 'B',
            '才': 'C', '菜': 'C', '曹': 'C', '常': 'C', '超': 'C', '陈': 'C', '成': 'C', '程': 'C', '迟': 'C', '池': 'C', '崔': 'C', '翠': 'C',
            '大': 'D', '戴': 'D', '丹': 'D', '邓': 'D', '狄': 'D', '丁': 'D', '东': 'D', '董': 'D', '窦': 'D', '杜': 'D', '段': 'D', '端': 'D',
            '范': 'F', '方': 'F', '房': 'F', '费': 'F', '冯': 'F', '凤': 'F', '符': 'F', '付': 'F', '傅': 'F', '富': 'F',
            '高': 'G', '葛': 'G', '耿': 'G', '宫': 'G', '龚': 'G', '古': 'G', '谷': 'G', '关': 'G', '郭': 'G', '顾': 'G',
            '韩': 'H', '杭': 'H', '郝': 'H', '何': 'H', '贺': 'H', '洪': 'H', '侯': 'H', '胡': 'H', '花': 'H', '华': 'H', '黄': 'H', '惠': 'H',
            '贾': 'J', '简': 'J', '江': 'J', '姜': 'J', '蒋': 'J', '焦': 'J', '金': 'J', '靳': 'J', '井': 'J', '景': 'J', '居': 'J',
            '康': 'K', '柯': 'K', '孔': 'K',
            '赖': 'L', '蓝': 'L', '郎': 'L', '雷': 'L', '冷': 'L', '黎': 'L', '李': 'L', '连': 'L', '梁': 'L', '廖': 'L', '林': 'L', '凌': 'L', '刘': 'L', '柳': 'L', '龙': 'L', '卢': 'L', '陆': 'L', '路': 'L', '吕': 'L', '罗': 'L', '骆': 'L',
            '马': 'M', '麦': 'M', '毛': 'M', '梅': 'M', '孟': 'M', '米': 'M', '苗': 'M', '闵': 'M', '明': 'M', '莫': 'M', '穆': 'M',
            '倪': 'N', '聂': 'N', '宁': 'N', '牛': 'N',
            '欧': 'O',
            '潘': 'P', '庞': 'P', '裴': 'P', '彭': 'P', '皮': 'P', '平': 'P', '蒲': 'P',
            '齐': 'Q', '钱': 'Q', '强': 'Q', '乔': 'Q', '秦': 'Q', '邱': 'Q', '屈': 'Q', '曲': 'Q', '全': 'Q',
            '任': 'R', '荣': 'R', '阮': 'R',
            '邵': 'S', '沈': 'S', '盛': 'S', '施': 'S', '石': 'S', '史': 'S', '宋': 'S', '苏': 'S', '孙': 'S',
            '谭': 'T', '汤': 'T', '唐': 'T', '陶': 'T', '田': 'T', '童': 'T',
            '万': 'W', '汪': 'W', '王': 'W', '韦': 'W', '魏': 'W', '温': 'W', '文': 'W', '翁': 'W', '吴': 'W', '伍': 'W', '武': 'W',
            '夏': 'X', '向': 'X', '肖': 'X', '谢': 'X', '辛': 'X', '邢': 'X', '熊': 'X', '徐': 'X', '许': 'X', '薛': 'X',
            '严': 'Y', '颜': 'Y', '杨': 'Y', '叶': 'Y', '易': 'Y', '殷': 'Y', '尹': 'Y', '于': 'Y', '余': 'Y', '俞': 'Y', '袁': 'Y', '岳': 'Y', '云': 'Y',
            '曾': 'Z', '詹': 'Z', '张': 'Z', '章': 'Z', '赵': 'Z', '郑': 'Z', '钟': 'Z', '周': 'Z', '朱': 'Z', '祝': 'Z', '庄': 'Z', '邹': 'Z', '左': 'Z'
        };
        
        if (pinyinMap[char]) {
            return pinyinMap[char];
        }
        
        return '#';
    },
    
    escapeHtml(text) {
        const div = document.createElement('div');
        div.textContent = text;
        return div.innerHTML;
    },
    
    // ===== 日程表功能 =====
    async generateBigEvents(contactId) {
        const contact = this.data.contacts.find(c => c.id === contactId);
        if (!contact || !App.data.settings.apiKey) {
            showToast('请先配置API');
            return;
        }
        
        showToast('正在生成周期事件...');
        
        const now = new Date();
        const currentYear = now.getFullYear();
        const currentMonth = now.getMonth() + 1;
        
        const prompt = `请根据以下角色信息，生成未来6个月内该角色可能经历的周期性大事件（如寒假、考试周、实习期、项目周期等）。

【角色信息】
${contact.prompt}

【当前时间】
${currentYear}年${currentMonth}月

【要求】
1. 生成3-5个周期性大事件
2. 每个事件包含：名称、开始日期、结束日期、描述
3. 事件要符合角色身份和背景
4. 日期格式：YYYY-MM-DD
5. 事件可以有重叠（如边上课边兼职）
6. 直接输出JSON格式，不要其他文字

【输出格式】
[
  {
    "name": "寒假",
    "startDate": "2026-01-15",
    "endDate": "2026-03-01",
    "description": "放寒假，在家休息和学习"
  }
]`;
        
        try {
            const response = await fetch(`${App.data.settings.apiBaseUrl}/chat/completions`, {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json',
                    'Authorization': `Bearer ${App.data.settings.apiKey}`
                },
                body: JSON.stringify({
                    model: App.data.settings.model || 'gpt-4o',
                    messages: [{ role: 'user', content: prompt }],
                    temperature: 0.7
                })
            });
            
            const data = await response.json();
            
            if (data.choices && data.choices[0]) {
                const content = data.choices[0].message.content.trim();
                const jsonMatch = content.match(/$$[\s\S]*$$/);
                
                if (jsonMatch) {
                    const events = JSON.parse(jsonMatch[0]);
                    
                    if (!this.data.schedules[contactId]) {
                        this.data.schedules[contactId] = { bigEvents: [], dailySchedules: {} };
                    }
                    
                    this.data.schedules[contactId].bigEvents = events.map(evt => ({
                        id: Date.now() + Math.random(),
                        name: evt.name,
                        startDate: evt.startDate,
                        endDate: evt.endDate,
                        description: evt.description
                    }));
                    
                    this.saveWeChatData();
                    this.renderBigEvents();
                    showToast('周期事件已生成');
                } else {
                    throw new Error('AI返回格式错误');
                }
            }
        } catch (error) {
            console.error('Generate events error:', error);
            showToast('生成失败：' + error.message);
        }
    },
    
    async generateDailySchedule(contactId, dateStr) {
        const contact = this.data.contacts.find(c => c.id === contactId);
        if (!contact || !App.data.settings.apiKey) {
            showToast('请先配置API');
            return;
        }
        
        showToast('正在生成当日行程...');
        
        const schedule = this.data.schedules[contactId];
        const bigEvents = schedule?.bigEvents || [];
        
        // 找到该日期所在的大事件
        const activeEvents = bigEvents.filter(evt => {
            return dateStr >= evt.startDate && dateStr <= evt.endDate;
        });
        
        const eventContext = activeEvents.length > 0 
            ? `当天处于以下周期事件中：\n${activeEvents.map(e => `- ${e.name}：${e.description}`).join('\n')}`
            : '当天没有特殊周期事件';
        
        // 获取聊天历史上下文
        const recentChats = (this.data.chats[contactId] || [])
            .filter(m => !m.recalled && !m.hidden)
            .slice(-10)
            .map(m => `${m.role === 'user' ? 'User' : contact.nickname}: ${m.content}`)
            .join('\n');
        
        const chatContext = recentChats ? `\n【最近聊天内容】\n${recentChats}` : '';
        
        const date = new Date(dateStr);
        const weekdays = ['星期日', '星期一', '星期二', '星期三', '星期四', '星期五', '星期六'];
        const weekday = weekdays[date.getDay()];
        
        const prompt = `请根据角色信息，为${dateStr}（${weekday}）生成当天的详细行程安排。

【角色信息】
${contact.prompt}

【周期事件背景】
${eventContext}
${chatContext}

【要求】
1. 生成5-10个时间点的行程
2. 每个行程包含：时间(HH:MM)、标题、描述
3. 符合角色身份和作息习惯
4. 考虑周期事件的影响
5. 时间要合理分布（从早到晚）
6. 直接输出JSON格式

【输出格式】
{
  "tasks": [
    {"time": 
    {"time": "07:30", "title": "起床洗漱", "desc": "准备开始新的一天"},
    {"time": "08:00", "title": "早餐", "desc": "简单吃点早餐"}
  ]
}`;
        
        try {
            const response = await fetch(`${App.data.settings.apiBaseUrl}/chat/completions`, {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json',
                    'Authorization': `Bearer ${App.data.settings.apiKey}`
                },
                body: JSON.stringify({
                    model: App.data.settings.model || 'gpt-4o',
                    messages: [{ role: 'user', content: prompt }],
                    temperature: 0.7
                })
            });
            
            const data = await response.json();
            
            if (data.choices && data.choices[0]) {
                const content = data.choices[0].message.content.trim();
                const jsonMatch = content.match(/\{[\s\S]*\}/);
                
                if (jsonMatch) {
                    const scheduleData = JSON.parse(jsonMatch[0]);
                    
                    if (!this.data.schedules[contactId].dailySchedules) {
                        this.data.schedules[contactId].dailySchedules = {};
                    }
                    
                    this.data.schedules[contactId].dailySchedules[dateStr] = scheduleData;
                    
                    this.saveWeChatData();
                    this.renderDailySchedule(dateStr);
                    showToast('行程已生成');
                } else {
                    throw new Error('AI返回格式错误');
                }
            }
        } catch (error) {
            console.error('Generate schedule error:', error);
            showToast('生成失败：' + error.message);
        }
    },
    
    renderBigEvents() {
        const list = document.getElementById('bigEventsList');
        if (!list || !this.currentContactId) return;
        
        const schedule = this.data.schedules[this.currentContactId];
        const bigEvents = schedule?.bigEvents || [];
        
        if (bigEvents.length === 0) {
            list.innerHTML = '<div style="text-align:center;color:#999;padding:20px;font-size:13px;">暂无周期事件<br>点击右上角刷新按钮生成</div>';
            return;
        }
        
        list.innerHTML = bigEvents.map(evt => `
            <div class="big-event-item">
                <div class="big-event-name">${this.escapeHtml(evt.name)}</div>
                <div class="big-event-period">${evt.startDate} ~ ${evt.endDate}</div>
                <div class="big-event-desc">${this.escapeHtml(evt.description)}</div>
            </div>
        `).join('');
    },
    
    renderScheduleCalendar() {
        const grid = document.getElementById('calendarDaysGrid');
        const titleEl = document.getElementById('calendarMonthDisplay');
        if (!grid) return;
        
        const year = this.scheduleCalendarDate.getFullYear();
        const month = this.scheduleCalendarDate.getMonth();
        
        if (titleEl) titleEl.textContent = `${year}年${month + 1}月`;
        
        const firstDay = new Date(year, month, 1);
        const lastDay = new Date(year, month + 1, 0);
        const startDayOfWeek = firstDay.getDay();
        const daysInMonth = lastDay.getDate();
        const today = new Date();
        const isCurrentMonth = today.getFullYear() === year && today.getMonth() === month;
        
        let html = '';
        
        // 上月日期
        const prevMonthLastDay = new Date(year, month, 0).getDate();
        for (let i = startDayOfWeek - 1; i >= 0; i--) {
            html += `<div class="calendar-day-cell other-month"><span class="calendar-day-number">${prevMonthLastDay - i}</span></div>`;
        }
        
        // 本月日期
        const schedule = this.data.schedules[this.currentContactId];
        for (let d = 1; d <= daysInMonth; d++) {
            const dateStr = `${year}-${String(month + 1).padStart(2, '0')}-${String(d).padStart(2, '0')}`;
            const hasSchedule = schedule?.dailySchedules?.[dateStr];
            
            let classes = 'calendar-day-cell';
            if (isCurrentMonth && d === today.getDate()) classes += ' today';
            if (hasSchedule) classes += ' has-schedule';
            
            html += `<div class="${classes}" onclick="WeChatApp.openDailySchedule('${dateStr}')"><span class="calendar-day-number">${d}</span></div>`;
        }
        
        // 下月日期
        const remaining = 42 - (startDayOfWeek + daysInMonth);
        for (let d = 1; d <= remaining; d++) {
            html += `<div class="calendar-day-cell other-month"><span class="calendar-day-number">${d}</span></div>`;
        }
        
        grid.innerHTML = html;
    },
    
    openDailySchedule(dateStr) {
        this.currentScheduleDate = dateStr;
        
        const schedule = this.data.schedules[this.currentContactId];
        
        // 如果没有行程，自动生成
        if (!schedule?.dailySchedules?.[dateStr]) {
            this.generateDailySchedule(this.currentContactId, dateStr);
        }
        
        document.getElementById('scheduleCalendarModal').style.display = 'none';
        document.getElementById('dailyScheduleModal').style.display = 'flex';
        
        this.renderDailySchedule(dateStr);
    },
    
    renderDailySchedule(dateStr) {
        const date = new Date(dateStr);
        const weekdays = ['星期日', '星期一', '星期二', '星期三', '星期四', '星期五', '星期六'];
        
        document.getElementById('dailyScheduleDate').textContent = `${date.getMonth() + 1}月${date.getDate()}日`;
        document.getElementById('dailyScheduleWeekday').textContent = weekdays[date.getDay()];
        
        const content = document.getElementById('dailyScheduleContent');
        if (!content) return;
        
        const schedule = this.data.schedules[this.currentContactId];
        const dailySchedule = schedule?.dailySchedules?.[dateStr];
        
        if (!dailySchedule || !dailySchedule.tasks || dailySchedule.tasks.length === 0) {
            content.innerHTML = `
                <div class="schedule-empty">
                    <div class="schedule-empty-icon">📅</div>
                    <p>暂无行程安排</p>
                    <p style="font-size:12px;color:#ccc;margin-top:8px;">点击右上角刷新按钮生成</p>
                </div>
            `;
            return;
        }
        
        const tasks = dailySchedule.tasks.sort((a, b) => {
            return a.time.localeCompare(b.time);
        });
        
        content.innerHTML = `
            <div class="schedule-timeline">
                ${tasks.map((task, index) => `
                    <div class="schedule-item" style="animation-delay: ${index * 0.1}s">
                        <div class="schedule-time">${task.time}</div>
                        <div class="schedule-dot"></div>
                        <div class="schedule-card">
                            <div class="schedule-title">${this.escapeHtml(task.title)}</div>
                            ${task.desc ? `<div class="schedule-desc">${this.escapeHtml(task.desc)}</div>` : ''}
                        </div>
                    </div>
                `).join('')}
            </div>
        `;
    }
};

/* ========================================
   WeChat Global Functions
   ======================================== */

function switchWechatTab(tab) {
    WeChatApp.currentTab = tab;
    
    document.getElementById('wechatChatList').style.display = 'none';
    document.getElementById('wechatContacts').style.display = 'none';
    document.getElementById('wechatMoments').style.display = 'none';
    document.getElementById('wechatMe').style.display = 'none';
    
    const tabMap = {
        'chatList': 'wechatChatList',
        'contacts': 'wechatContacts',
        'moments': 'wechatMoments',
        'me': 'wechatMe'
    };
    
    const targetScreen = document.getElementById(tabMap[tab]);
    if (targetScreen) {
        targetScreen.style.display = 'flex';
    }
    
    if (tab === 'chatList') {
        WeChatApp.renderChatList();
    } else if (tab === 'contacts') {
        WeChatApp.renderContacts();
    }
}

function openCreateChar() {
    WeChatApp.editingContactId = null;
    
    const modal = document.getElementById('charCreateModal');
    const title = document.getElementById('charModalTitle');
    
    if (title) title.textContent = '创建角色';
    
    document.getElementById('charAvatar').value = '';
    document.getElementById('charNickname').value = '';
    document.getElementById('charRemark').value = '';
    document.getElementById('charPrompt').value = '';
    document.getElementById('charTemp').value = '0.9';
    document.getElementById('charTempValue').textContent = '0.9';
    
    modal.style.display = 'flex';
}

function closeCreateChar() {
    document.getElementById('charCreateModal').style.display = 'none';
    WeChatApp.editingContactId = null;
}

function saveChar() {
    const avatar = document.getElementById('charAvatar').value.trim();
    const nickname = document.getElementById('charNickname').value.trim();
    const remark = document.getElementById('charRemark').value.trim();
    const prompt = document.getElementById('charPrompt').value.trim();
    const temperature = parseFloat(document.getElementById('charTemp').value);
    
    if (!nickname) {
        showToast('请输入昵称');
        return;
    }
    
    if (!prompt) {
        showToast('请输入人设描述');
        return;
    }
    
    if (WeChatApp.editingContactId) {
        const contact = WeChatApp.data.contacts.find(c => c.id === WeChatApp.editingContactId);
        if (contact) {
            contact.avatar = avatar || App.defaultPlaceholder;
            contact.nickname = nickname;
            contact.remark = remark;
            contact.prompt = prompt;
            contact.temperature = temperature;
            
            WeChatApp.saveWeChatData();
            
            if (WeChatApp.currentContactId === WeChatApp.editingContactId) {
                document.getElementById('chatHeaderName').textContent = remark || nickname;
            }
            
            WeChatApp.renderContacts();
            showToast('角色信息已更新');
        }
    } else {
        const newChar = {
            id: 'char_' + Date.now(),
            avatar: avatar || App.defaultPlaceholder,
            nickname: nickname,
            remark: remark,
            prompt: prompt,
            temperature: temperature,
            status: '在线',
            createdAt: Date.now()
        };
        
        WeChatApp.data.contacts.push(newChar);
        WeChatApp.data.chats[newChar.id] = [];
        WeChatApp.saveWeChatData();
        
        WeChatApp.renderContacts();
        showToast('角色创建成功: ' + nickname);
    }
    
    closeCreateChar();
    switchWechatTab('contacts');
}

function backToWechatList() {
    WeChatApp.currentContactId = null;
    WeChatApp.exitMultiselectMode();
    
    document.getElementById('wechatChatScreen').style.display = 'none';
    document.getElementById('chatMenuPanel').style.display = 'none';
    document.getElementById('quotePreview').style.display = 'none';
    
    if (WeChatApp.currentTab === 'chatList') {
        document.getElementById('wechatChatList').style.display = 'flex';
        WeChatApp.renderChatList();
    } else if (WeChatApp.currentTab === 'contacts') {
        document.getElementById('wechatContacts').style.display = 'flex';
        WeChatApp.renderContacts();
    }
}

function sendWechatMessage() {
    WeChatApp.sendMessage();
}

function triggerAIResponse() {
    WeChatApp.triggerAIResponse();
}

function cancelQuote() {
    WeChatApp.quotedMessageContent = null;
    WeChatApp.quotedMessageAuthor = null;
    document.getElementById('quotePreview').style.display = 'none';
}

function toggleChatMenu() {
    const panel = document.getElementById('chatMenuPanel');
    if (!panel) return;
    
    if (panel.style.display === 'none' || !panel.style.display) {
        panel.style.display = 'block';
    } else {
        panel.style.display = 'none';
    }
}

function chatMenuAction(action) {
    toggleChatMenu();
    
    switch(action) {
        case 'photo':
            const photoUrl = prompt('请输入图片URL:');
            if (photoUrl && WeChatApp.currentContactId) {
                WeChatApp.data.chats[WeChatApp.currentContactId].push({
                    role: 'user',
                    content: '[图片]',
                    timestamp: Date.now(),
                    read: true,
                    type: 'image',
                    imageUrl: photoUrl
                });
                WeChatApp.saveWeChatData();
                WeChatApp.renderMessages();
                showToast('图片已发送');
            }
            break;
            
        case 'transfer':
            showToast('转账功能开发中');
            break;
            
        case 'location':
            showToast('位置功能开发中');
            break;
            
        case 'advance':
            if (WeChatApp.currentContactId) {
                WeChatApp.data.chats[WeChatApp.currentContactId].push({
                    role: 'user',
                    content: '（请推进一下剧情发展）',
                    timestamp: Date.now(),
                    read: true
                });
                WeChatApp.saveWeChatData();
                WeChatApp.renderMessages();
                setTimeout(() => triggerAIResponse(), 500);
            }
            break;
            
        case 'multiselect':
            WeChatApp.enterMultiselectMode();
            break;
            
        case 'regen':
            if (WeChatApp.currentContactId) {
                const messages = WeChatApp.data.chats[WeChatApp.currentContactId];
                let deletedCount = 0;
                for (let i = messages.length - 1; i >= 0; i--) {
                    if (messages[i].role === 'assistant') {
                        messages.splice(i, 1);
                        deletedCount++;
                        if (deletedCount >= 6) break;
                    } else {
                        break;
                    }
                }
                
                if (deletedCount > 0) {
                    WeChatApp.saveWeChatData();
                    WeChatApp.renderMessages();
                    setTimeout(() => triggerAIResponse(), 300);
                } else {
                    showToast('没有可重新生成的消息');
                }
            }
            break;
    }
}

function cancelMultiselect() {
    WeChatApp.exitMultiselectMode();
}

function deleteSelectedMessages() {
    WeChatApp.deleteSelectedMessages();
}

function favoriteSelectedMessages() {
    WeChatApp.favoriteSelectedMessages();
}

function openChatSettings() {
    document.getElementById('chatSettingsModal').style.display = 'flex';
}

function closeChatSettings() {
    document.getElementById('chatSettingsModal').style.display = 'none';
}

function changeChatBg() {
    const url = prompt('请输入聊天背景图片URL:');
    if (url && WeChatApp.currentContactId) {
        WeChatApp.data.chatBackgrounds[WeChatApp.currentContactId] = url;
        WeChatApp.saveWeChatData();
        
        const messagesArea = document.getElementById('wechatMessagesArea');
        messagesArea.style.backgroundImage = `url(${url})`;
        
        closeChatSettings();
        showToast('背景已更换');
    }
}

function editCharInfo() {
    if (!WeChatApp.currentContactId) return;
    
    const contact = WeChatApp.data.contacts.find(c => c.id === WeChatApp.currentContactId);
    if (!contact) return;
    
    closeChatSettings();
    
    WeChatApp.editingContactId = WeChatApp.currentContactId;
    
    const modal = document.getElementById('charCreateModal');
    const title = document.getElementById('charModalTitle');
    
    if (title) title.textContent = '编辑角色';
    
    document.getElementById('charAvatar').value = contact.avatar || '';
    document.getElementById('charNickname').value = contact.nickname || '';
    document.getElementById('charRemark').value = contact.remark || '';
    document.getElementById('charPrompt').value = contact.prompt || '';
    document.getElementById('charTemp').value = contact.temperature || 0.9;
    document.getElementById('charTempValue').textContent = contact.temperature || 0.9;
    
    modal.style.display = 'flex';
}

function editUserProfile() {
    if (!WeChatApp.currentContactId) return;
    
    closeChatSettings();
    
    const userProfile = WeChatApp.data.userProfiles[WeChatApp.currentContactId] || {
        avatar: '',
        name: 'User',
        prompt: ''
    };
    
    document.getElementById('userAvatar').value = userProfile.avatar || '';
    document.getElementById('userName').value = userProfile.name || 'User';
    document.getElementById('userPrompt').value = userProfile.prompt || '';
    
    document.getElementById('userProfileModal').style.display = 'flex';
}

function closeUserProfile() {
    document.getElementById('userProfileModal').style.display = 'none';
}

function saveUserProfile() {
    if (!WeChatApp.currentContactId) return;
    
    const avatar = document.getElementById('userAvatar').value.trim();
    const name = document.getElementById('userName').value.trim();
    const prompt = document.getElementById('userPrompt').value.trim();
    
    WeChatApp.data.userProfiles[WeChatApp.currentContactId] = {
        avatar: avatar,
        name: name || 'User',
        prompt: prompt
    };
    
    WeChatApp.saveWeChatData();
    closeUserProfile();
    showToast('User人设已保存');
}

function editContextSettings() {
    if (!WeChatApp.currentContactId) return;
    
    closeChatSettings();
    
    const contextCount = WeChatApp.data.contextCounts[WeChatApp.currentContactId] || 20;
    document.getElementById('contextCount').value = contextCount;
    
    if (WeChatApp.lastTokenCount) {
        document.getElementById('systemTokens').textContent = WeChatApp.lastTokenCount.systemTokens;
        document.getElementById('currentTokens').textContent = WeChatApp.lastTokenCount.currentTokens;
        document.getElementById('totalTokens').textContent = WeChatApp.lastTokenCount.totalTokens;
    } else {
        document.getElementById('systemTokens').textContent = '0';
        document.getElementById('currentTokens').textContent = '0';
        document.getElementById('totalTokens').textContent = '0';
    }
    
    document.getElementById('contextSettingsModal').style.display = 'flex';
}

function closeContextSettings() {
    document.getElementById('contextSettingsModal').style.display = 'none';
}

function saveContextSettings() {
    if (!WeChatApp.currentContactId) return;
    
    const contextCount = parseInt(document.getElementById('contextCount').value) || 20;
    
    if (contextCount < 1) {
        showToast('记忆条数至少为1');
        return;
    }
    
    WeChatApp.data.contextCounts[WeChatApp.currentContactId] = contextCount;
    WeChatApp.saveWeChatData();
    
    closeContextSettings();
    showToast(`已设置记忆条数为 ${contextCount} 条`);
}

function editWeatherSettings() {
    if (!WeChatApp.currentContactId) return;
    
    closeChatSettings();
    
    const weatherSettings = WeChatApp.data.weatherSettings[WeChatApp.currentContactId] || {
        enableWeather: false,
        userLocation: '',
        charLocation: ''
    };
    
    document.getElementById('enableWeather').checked = weatherSettings.enableWeather;
    document.getElementById('userLocation').value = weatherSettings.userLocation || '';
    document.getElementById('charLocation').value = weatherSettings.charLocation || '';
    
    updateWeatherDisplay();
    
    document.getElementById('weatherSettingsModal').style.display = 'flex';
}

function closeWeatherSettings() {
    document.getElementById('weatherSettingsModal').style.display = 'none';
}

function saveWeatherSettings() {
    if (!WeChatApp.currentContactId) return;
    
    const enableWeather = document.getElementById('enableWeather').checked;
    const userLocation = document.getElementById('userLocation').value.trim();
    const charLocation = document.getElementById('charLocation').value.trim();
    
    WeChatApp.data.weatherSettings[WeChatApp.currentContactId] = {
        enableWeather: enableWeather,
        userLocation: userLocation,
        charLocation: charLocation
    };
    
    WeChatApp.saveWeChatData();
    closeWeatherSettings();
    showToast('天气设置已保存');
}

function refreshWeather() {
    if (App.data.weather) {
        updateWeatherDisplay();
        showToast('使用全局天气数据');
    } else {
        showToast('请在主屏幕等待天气加载');
    }
}

function updateWeatherDisplay() {
    const weatherInfo = document.getElementById('weatherInfo');
    if (!weatherInfo) return;
    
    if (App.data.weather) {
        const now = new Date();
        weatherInfo.innerHTML = `
            <div style="margin-bottom:8px;">
                <strong>当前天气：</strong>${App.data.weather.desc}
            </div>
            <div style="margin-bottom:8px;">
                <strong>温度：</strong>${App.data.weather.temp}°C
            </div>
            <div style="color:#999;font-size:11px;">
                更新时间：${now.getHours()}:${String(now.getMinutes()).padStart(2, '0')}
            </div>
        `;
    } else {
        weatherInfo.innerHTML = '<div style="color:#999;">暂无天气数据</div>';
    }
}

function clearChatHistory() {
    if (!WeChatApp.currentContactId) return;
    
    const contact = WeChatApp.data.contacts.find(c => c.id === WeChatApp.currentContactId);
    const contactName = contact ? (contact.remark || contact.nickname) : '该联系人';
    
    if (confirm(`确定要清空与 ${contactName} 的聊天记录吗？此操作不可恢复。`)) {
        WeChatApp.data.chats[WeChatApp.currentContactId] = [];
        WeChatApp.saveWeChatData();
        WeChatApp.renderMessages();
        closeChatSettings();
        showToast('聊天记录已清空');
    }
}

function exportChatHistory() {
    if (!WeChatApp.currentContactId) return;
    
    const contact = WeChatApp.data.contacts.find(c => c.id === WeChatApp.currentContactId);
    const messages = WeChatApp.data.chats[WeChatApp.currentContactId] || [];
    
    if (messages.length === 0) {
        showToast('暂无聊天记录');
        return;
    }
    
    let text = `聊天记录 - ${contact.remark || contact.nickname}\n`;
    text += `导出时间: ${new Date().toLocaleString('zh-CN')}\n`;
    text += '='.repeat(50) + '\n\n';
    
    messages.forEach(msg => {
        if (msg.recalled) {
            const recalledBy = msg.role === 'user' ? '我' : (contact.remark || contact.nickname);
            text += `[${recalledBy}撤回了一条消息]\n\n`;
            return;
        }
        
        if (msg.hidden) return;
        
        const time = new Date(msg.timestamp).toLocaleString('zh-CN');
        const sender = msg.role === 'user' ? '我' : (contact.remark || contact.nickname);
        
        if (msg.quotedMessage) {
            text += `[引用 ${msg.quotedAuthor || 'TA'}: ${msg.quotedMessage}]\n`;
        }
        
        text += `[${time}] ${sender}:\n${msg.content}\n\n`;
    });
    
    text += '='.repeat(50) + '\n';
    text += `共 ${messages.filter(m => !m.hidden).length} 条消息\n`;
    
    const blob = new Blob([text], { type: 'text/plain;charset=utf-8' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = `聊天记录_${contact.nickname}_${Date.now()}.txt`;
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
    URL.revokeObjectURL(url);
    
    closeChatSettings();
    showToast('聊天记录已导出');
}

function wechatSearch() {
    showToast('搜索功能开发中');
}

function wechatAdd() {
    switchWechatTab('contacts');
    setTimeout(() => openCreateChar(), 300);
}

function closeWechatToHome() {
    if (document.getElementById('wechatChatScreen').style.display === 'flex') {
        backToWechatList();
    } else {
        const modal = document.getElementById('wechatModal');
        if (modal) {
            modal.classList.remove('active');
            WeChatApp.currentContactId = null;
            WeChatApp.currentTab = 'chatList';
        }
    }
}

function openNotificationChat() {
    const notif = document.getElementById('messageNotification');
    const contactId = notif.dataset.contactId;
    
    if (contactId) {
        const modal = document.getElementById('wechatModal');
        if (modal && !modal.classList.contains('active')) {
            modal.classList.add('active');
        }
        
        WeChatApp.openChat(contactId);
        notif.style.display = 'none';
    }
}

function openFavorites() {
    document.getElementById('favoritesModal').style.display = 'flex';
    renderFavorites();
}

function closeFavorites() {
    document.getElementById('favoritesModal').style.display = 'none';
}

function renderFavorites() {
    const list = document.getElementById('favoritesList');
    if (!list) return;
    
    if (WeChatApp.data.favorites.length === 0) {
        list.innerHTML = '<div class="wechat-placeholder"><p>暂无收藏</p></div>';
        return;
    }
    
    list.innerHTML = WeChatApp.data.favorites.map(fav => `
        <div class="favorite-item">
            <div class="favorite-item-header">
                <div class="favorite-item-avatar">
                    <img src="${fav.contactAvatar || App.defaultPlaceholder}" alt="">
                </div>
                <span>${fav.contactName}</span>
            </div>
            <div class="favorite-item-content">${WeChatApp.escapeHtml(fav.content)}</div>
            <div class="favorite-item-time">${new Date(fav.timestamp).toLocaleString('zh-CN')}</div>
        </div>
    `).join('');
}

function openWechat(event) {
    if (event) {
        event.stopPropagation();
        event.preventDefault();
    }
    
    const modal = document.getElementById('wechatModal');
    if (modal) {
        modal.classList.add('active');
        
        if (WeChatApp.data.contacts.length === 0 && !localStorage.getItem('wechat_data_v6')) {
            WeChatApp.init();
        }
        
        switchWechatTab('chatList');
    }
}

// ===== 日程表相关函数 =====

function openScheduleCalendar() {
    if (!WeChatApp.currentContactId) return;
    
    toggleChatMenu();
    
    const schedule = WeChatApp.data.schedules[WeChatApp.currentContactId];
    
    // 如果没有大事件，自动生成
    if (!schedule || !schedule.bigEvents || schedule.bigEvents.length === 0) {
        WeChatApp.generateBigEvents(WeChatApp.currentContactId);
    }
    
    const contact = WeChatApp.data.contacts.find(c => c.id === WeChatApp.currentContactId);
    document.getElementById('scheduleCalendarTitle').textContent = `${contact.remark || contact.nickname}的日程`;
    
    WeChatApp.scheduleCalendarDate = new Date();
    
    document.getElementById('scheduleCalendarModal').style.display = 'flex';
    
    WeChatApp.renderBigEvents();
    WeChatApp.renderScheduleCalendar();
}

function closeScheduleCalendar() {
    document.getElementById('scheduleCalendarModal').style.display = 'none';
}

function prevCalendarMonth() {
    WeChatApp.scheduleCalendarDate.setMonth(WeChatApp.scheduleCalendarDate.getMonth() - 1);
    WeChatApp.renderScheduleCalendar();
}

function nextCalendarMonth() {    WeChatApp.scheduleCalendarDate.setMonth(WeChatApp.scheduleCalendarDate.getMonth() + 1);
    WeChatApp.renderScheduleCalendar();
}

function regenBigEvents() {
    if (!WeChatApp.currentContactId) return;
    
    if (confirm('确定要重新生成周期事件吗？这将覆盖现有的周期事件（但不会影响每日行程记录）')) {
        WeChatApp.generateBigEvents(WeChatApp.currentContactId);
    }
}

function addCustomBigEvent() {
    document.getElementById('customEventModal').style.display = 'flex';
    
    // 清空表单
    document.getElementById('customEventName').value = '';
    document.getElementById('customEventStart').value = '';
    document.getElementById('customEventEnd').value = '';
    document.getElementById('customEventDesc').value = '';
}

function closeCustomEventModal() {
    document.getElementById('customEventModal').style.display = 'none';
}

function saveCustomEvent() {
    const name = document.getElementById('customEventName').value.trim();
    const startDate = document.getElementById('customEventStart').value;
    const endDate = document.getElementById('customEventEnd').value;
    const desc = document.getElementById('customEventDesc').value.trim();
    
    if (!name || !startDate || !endDate) {
        showToast('请填写完整信息');
        return;
    }
    
    if (startDate > endDate) {
        showToast('开始日期不能晚于结束日期');
        return;
    }
    
    const contactId = WeChatApp.currentContactId;
    if (!WeChatApp.data.schedules[contactId]) {
        WeChatApp.data.schedules[contactId] = { bigEvents: [], dailySchedules: {} };
    }
    
    WeChatApp.data.schedules[contactId].bigEvents.push({
        id: Date.now() + Math.random(),
        name: name,
        startDate: startDate,
        endDate: endDate,
        description: desc || name
    });
    
    WeChatApp.saveWeChatData();
    WeChatApp.renderBigEvents();
    closeCustomEventModal();
    showToast('周期事件已添加');
}

function backToCalendar() {
    document.getElementById('dailyScheduleModal').style.display = 'none';
    document.getElementById('scheduleCalendarModal').style.display = 'flex';
}

function regenDailySchedule() {
    if (!WeChatApp.currentContactId || !WeChatApp.currentScheduleDate) return;
    
    if (confirm('确定要重新生成当天行程吗？这将覆盖现有行程。')) {
        WeChatApp.generateDailySchedule(WeChatApp.currentContactId, WeChatApp.currentScheduleDate);
    }
}

function editDailySchedule() {
    if (!WeChatApp.currentContactId || !WeChatApp.currentScheduleDate) return;
    
    const schedule = WeChatApp.data.schedules[WeChatApp.currentContactId];
    const dailySchedule = schedule?.dailySchedules?.[WeChatApp.currentScheduleDate];
    
    if (!dailySchedule) {
        showToast('请先生成行程');
        return;
    }
    
    // 简单编辑：弹出JSON编辑框
    const currentJson = JSON.stringify(dailySchedule, null, 2);
    const newJson = prompt('编辑行程JSON（高级功能）：', currentJson);
    
    if (newJson && newJson !== currentJson) {
        try {
            const parsed = JSON.parse(newJson);
            WeChatApp.data.schedules[WeChatApp.currentContactId].dailySchedules[WeChatApp.currentScheduleDate] = parsed;
            WeChatApp.saveWeChatData();
            WeChatApp.renderDailySchedule(WeChatApp.currentScheduleDate);
            showToast('行程已更新');
        } catch (e) {
            showToast('JSON格式错误');
        }
    }
}

// 初始化微信模块
document.addEventListener('DOMContentLoaded', () => {
    WeChatApp.init();
});

    


            

</body>
</html>
