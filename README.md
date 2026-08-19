<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>SAMP-NET CLICKER | PRO PROFILE</title>
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700;800;900&family=Russo+One&display=swap" rel="stylesheet">
<style>
  * { 
    margin: 0; 
    padding: 0; 
    box-sizing: border-box; 
    user-select: none; 
    -webkit-user-select: none; 
    touch-action: manipulation; 
  }
  
  body { 
    background-color: #07090f; 
    color: #ffffff; 
    font-family: 'Montserrat', sans-serif; 
    min-height: 100vh; 
    display: flex; 
    justify-content: center; 
    align-items: center; 
    overflow: hidden; 
    background: radial-gradient(circle at top, #1a233a 0%, #07090f 100%); 
  }

  /* Game Phone Container */
  .game-container { 
    width: 100%; 
    max-width: 440px; 
    height: 100vh; 
    max-height: 900px; 
    background: linear-gradient(180deg, #0d1322 0%, #080b14 100%); 
    border: 1.5px solid rgba(255, 71, 87, 0.25); 
    display: flex; 
    flex-direction: column; 
    justify-content: space-between; 
    padding: 18px 16px 14px 16px; 
    position: relative; 
    box-shadow: 0 25px 80px rgba(0, 0, 0, 0.95), 0 0 40px rgba(255, 71, 87, 0.1); 
    overflow: hidden; 
  }

  @media (min-height: 900px) and (min-width: 450px) {
    .game-container { border-radius: 36px; height: 92vh; }
  }

  /* Header Section */
  .header { display: flex; flex-direction: column; align-items: center; gap: 10px; }

  /* CEO Profile Bar */
  .ceo-profile { 
    display: flex; 
    align-items: center; 
    justify-content: space-between; 
    width: 100%; 
    background: rgba(255, 255, 255, 0.04); 
    border: 1px solid rgba(255, 255, 255, 0.08); 
    border-radius: 18px; 
    padding: 8px 14px; 
    cursor: pointer;
    transition: all 0.2s;
  }
  .ceo-profile:hover { background: rgba(255, 71, 87, 0.05); border-color: rgba(255, 71, 87, 0.3); }

  .ceo-left { display: flex; align-items: center; gap: 12px; }

  .ceo-avatar-main { 
    width: 42px; height: 42px; 
    background: #0f1322; 
    border-radius: 50%; 
    border: 2px solid #ff4f5f;
    box-shadow: 0 0 15px rgba(255, 71, 87, 0.4); 
    overflow: hidden;
    display: flex; align-items: center; justify-content: center;
  }
  .ceo-avatar-main img, .ceo-avatar-main svg { width: 100%; height: 100%; object-fit: cover; }

  .ceo-info h4 { font-size: 14px; font-weight: 800; color: #ffffff; }
  .ceo-info p { font-size: 11px; color: #ff4757; font-weight: 700; }

  .edit-icon { color: #64748b; font-size: 16px; }

  /* Stats Grid */
  .stats-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; width: 100%; }
  .stat-card { background: rgba(255, 255, 255, 0.03); border: 1px solid rgba(255, 255, 255, 0.07); border-radius: 14px; padding: 8px 6px; text-align: center; }
  .stat-title { font-size: 9px; color: #94a3b8; text-transform: uppercase; font-weight: 700; margin-bottom: 3px; }
  .stat-value { font-family: 'Russo One', sans-serif; font-size: 13px; color: #38bdf8; }
  .stat-value.red { color: #ff4757; }

  /* Main Balance */
  .balance-container { display: flex; align-items: center; justify-content: center; gap: 10px; margin: 6px 0; }
  .balance-text { font-family: 'Russo One', sans-serif; font-size: clamp(34px, 8vw, 44px); background: linear-gradient(180deg, #ffffff 0%, #ff4757 80%); -webkit-background-clip: text; -webkit-text-fill-color: transparent; filter: drop-shadow(0 2px 10px rgba(0,0,0,0.6)); letter-spacing: 1px; }

  /* Main Click Area (Logo) */
  .click-area { position: relative; display: flex; flex-direction: column; justify-content: center; align-items: center; flex-grow: 1; margin: 6px 0; }
  .logo-glow { position: absolute; width: 250px; height: 250px; background: radial-gradient(circle, rgba(255, 71, 87, 0.22) 0%, rgba(255, 71, 87, 0.04) 60%, transparent 75%); border-radius: 50%; pointer-events: none; animation: pulseGlow 3s infinite ease-in-out; }
  @keyframes pulseGlow { 0%, 100% { transform: scale(1); opacity: 0.8; } 50% { transform: scale(1.12); opacity: 1; } }

  .logo-tap-area { width: 230px; height: 230px; border-radius: 50%; photo_5199585664964436662_y.jpg(circle, #222b3c 0%, #0f172a 100%); background-image: url('C:/Users/KDFX Team/Downloads/photo_5199585664964436662_y.jpg'); background-size: cover; background-position: center; border: 7px solid rgba(255, 71, 87, 0.45); box-shadow: 0 15px 40px rgba(0, 0, 0, 0.8), inset 0 0 30px rgba(255, 71, 87, 0.25); display: flex; justify-content: center; align-items: center; cursor: pointer; transition: transform 0.06s cubic-bezier(0, 0, 0.2, 1); position: relative; z-index: 2; padding: 10px; }
  .logo-tap-area:active { transform: scale(0.92); }
  .logo-svg { width: 0%; height: 0%; pointer-events: none; }

  /* Energy Bar Section */
  .energy-section { width: 100%; margin-bottom: 12px; background: rgba(255, 255, 255, 0.02); border: 1px solid rgba(255, 255, 255, 0.06); border-radius: 14px; padding: 10px 14px; }
  .energy-header { display: flex; justify-content: space-between; font-size: 12px; font-weight: 700; margin-bottom: 6px; color: #cbd5e1; }
  .energy-val { color: #ff4757; font-family: 'Russo One', sans-serif; }
  .energy-bar-bg { width: 100%; height: 12px; background: rgba(255, 255, 255, 0.08); border-radius: 8px; overflow: hidden; padding: 2px; border: 1px solid rgba(255, 255, 255, 0.1); }
  .energy-bar-fill { height: 100%; width: 100%; background: linear-gradient(90deg, #ff4757, #ff6b81); border-radius: 6px; transition: width 0.2s ease; box-shadow: 0 0 12px rgba(255, 71, 87, 0.7); }

  /* Navigation */
  .nav-bar { display: flex; background: rgba(13, 19, 34, 0.95); border: 1px solid rgba(255, 255, 255, 0.1); border-radius: 20px; padding: 6px; gap: 6px; }
  .nav-btn { flex: 1; padding: 10px 6px; border: none; background: transparent; color: #64748b; font-family: 'Montserrat', sans-serif; font-size: 11px; font-weight: 800; border-radius: 14px; cursor: pointer; display: flex; flex-direction: column; align-items: center; gap: 3px; }
  .nav-btn.active { background: rgba(255, 71, 87, 0.15); color: #ff4757; border: 1px solid rgba(255, 71, 87, 0.35); }
  .nav-btn-icon { font-size: 18px; }

  /* Tabs */
  .tab-content { display: none; flex-direction: column; gap: 10px; height: 100%; overflow-y: auto; }
  .tab-content.active { display: flex; }
  .shop-card { background: rgba(255, 255, 255, 0.03); border: 1px solid rgba(255, 255, 255, 0.07); border-radius: 16px; padding: 12px 14px; display: flex; align-items: center; justify-content: space-between; }
  .buy-btn { background: linear-gradient(90deg, #ff4757, #ff6b81); border: none; color: #ffffff; font-family: 'Russo One', sans-serif; padding: 9px 14px; border-radius: 12px; font-size: 12px; cursor: pointer; }
  .buy-btn:disabled { background: #1e293b; color: #64748b; }

  /* Floating +Points */
  .floating-number { position: absolute; font-family: 'Russo One', sans-serif; font-size: 28px; color: #ff4757; text-shadow: 0 0 10px rgba(0,0,0,0.9); pointer-events: none; animation: floatUp 0.75s ease-out forwards; z-index: 100; }
  @keyframes floatUp { 0% { opacity: 1; transform: translateY(0) scale(1); } 100% { opacity: 0; transform: translateY(-75px) scale(1.35); } }

  /* ------------------- PROFESSIONAL SETTINGS MODAL ------------------- */
  .modal-overlay {
    position: fixed;
    top: 0; left: 0; width: 100%; height: 100%;
    background: rgba(5, 7, 12, 0.9);
    backdrop-filter: blur(20px);
    display: flex; justify-content: center; align-items: center;
    z-index: 1000; opacity: 0; pointer-events: none; transition: all 0.3s ease; padding: 20px;
  }
  .modal-overlay.active { opacity: 1; pointer-events: auto; }

  .modal-content {
    background: #111625;
    border: 2px solid rgba(255, 71, 87, 0.4);
    border-radius: 32px;
    padding: 30px 24px;
    max-width: 420px; width: 100%;
    text-align: center;
    box-shadow: 0 25px 70px rgba(0, 0, 0, 1), 0 0 40px rgba(255, 71, 87, 0.2);
    transform: translateY(30px);
    transition: transform 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  }
  .modal-overlay.active .modal-content { transform: translateY(0); }

  .modal-title { font-family: 'Russo One', sans-serif; font-size: 22px; color: #ffffff; margin-bottom: 25px; letter-spacing: 1px; }

  /* Name Input Field */
  .input-group { margin-bottom: 25px; text-align: left; }
  .input-label { font-size: 11px; font-weight: 800; color: #ff4757; text-transform: uppercase; margin-bottom: 8px; display: block; letter-spacing: 1px; margin-left: 5px; }
  .name-input-wrapper { position: relative; }
  .name-input {
    width: 100%;
    background: rgba(255, 255, 255, 0.05);
    border: 1.5px solid rgba(255, 255, 255, 0.1);
    border-radius: 16px;
    padding: 14px 18px;
    color: #ffffff;
    font-family: 'Montserrat', sans-serif;
    font-weight: 700;
    font-size: 15px;
    transition: all 0.2s;
    outline: none;
  }
  .name-input:focus { border-color: #ff4757; background: rgba(255, 71, 87, 0.05); box-shadow: 0 0 15px rgba(255, 71, 87, 0.15); }

  /* Avatar Grid */
  .avatar-section { margin-bottom: 30px; text-align: left; }
  .avatars-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 12px; margin-top: 10px; }
  .avatar-option {
    width: 100%; aspect-ratio: 1 / 1;
    border-radius: 50%;
    border: 2px solid rgba(255, 255, 255, 0.1);
    background: #0f1322;
    overflow: hidden;
    cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    transition: all 0.2s;
  }
  .avatar-option:hover { transform: scale(1.08); border-color: rgba(255, 71, 87, 0.5); }
  .avatar-option.selected { border-color: #ff4757; box-shadow: 0 0 15px rgba(255, 71, 87, 0.5); transform: scale(1.1); }
  .avatar-option img, .avatar-option svg { width: 100%; height: 100%; object-fit: cover; }

  /* Custom Upload Label */
  .custom-upload-label {
    display: flex; align-items: center; justify-content: center; gap: 8px;
    width: 100%; background: rgba(56, 189, 248, 0.1);
    border: 1.5px dashed rgba(56, 189, 248, 0.4);
    color: #38bdf8; font-size: 13px; font-weight: 800;
    padding: 12px; border-radius: 14px; cursor: pointer; transition: all 0.2s;
    margin-top: 15px;
  }
  .custom-upload-label:hover { background: rgba(56, 189, 248, 0.2); transform: translateY(-2px); }

  /* Modal Buttons */
  .modal-actions { display: grid; grid-template-columns: 1fr; gap: 12px; margin-top: 10px; }
  .save-profile-btn {
    background: linear-gradient(90deg, #ff4757, #ff6b81);
    color: #ffffff; font-family: 'Russo One', sans-serif;
    padding: 16px; border-radius: 18px; border: none;
    font-size: 16px; cursor: pointer; box-shadow: 0 10px 25px rgba(255, 71, 87, 0.4);
    transition: all 0.2s;
  }
  .save-profile-btn:hover { transform: scale(1.03); box-shadow: 0 15px 35px rgba(255, 71, 87, 0.6); }

  .cancel-btn {
    background: transparent; border: none;
    color: #64748b; font-weight: 700; font-size: 14px;
    cursor: pointer; padding: 10px;
  }
  .cancel-btn:hover { color: #ffffff; }

</style>
</head>
<body>
<div class="game-container">
  
  <!-- Header Section -->
  <div class="header">
    <div class="ceo-profile" id="openProfileBtn">
      <div class="ceo-left">
        <div class="ceo-avatar-main" id="mainAvatarIcon">
          <!-- Rendered via JS -->
        </div>
        <div class="ceo-info">
          <h4 id="ceoNameDisplay">CEO РРіСЂРѕРє</h4>
          <p id="rankBadge">SAMP-NET PLAYER</p>
        </div>
      </div>
      <div class="edit-icon">вљ™пёЏ</div>
    </div>
    
    <div class="stats-grid">
      <div class="stat-card"><div class="stat-title">РўР°Рї</div><div class="stat-value" id="tapPowerVal">+1</div></div>
      <div class="stat-card"><div class="stat-title">Р’ СЃРµРє</div><div class="stat-value red" id="passiveIncomeVal">+0</div></div>
      <div class="stat-card"><div class="stat-title">РљР»РёРєРѕРІ</div><div class="stat-value" id="statTotalClicksMini">0</div></div>
    </div>
    
    <div class="balance-container">
      <div class="balance-text" id="coinsBalance">0</div>
    </div>
  </div>

  <!-- MAIN TAP TAB -->
  <div class="tab-content active" id="tabMain">
    <div class="click-area">
      <div class="logo-glow"></div>
      <button class="logo-tap-area" id="hamsterBtn">
        <svg class="logo-svg" viewBox="0 0 400 400" xmlns="http://www.w3.org/2000/svg">
          <circle cx="95" cy="40" r="10" fill="#ff4f5f"/>
          <circle cx="305" cy="40" r="10" fill="#ff4f5f"/>
          <defs>
            <mask id="logoMask">
              <rect x="0" y="0" width="400" height="400" fill="#ffffff"/>
              <g transform="translate(200, 215) rotate(-35)">
                <rect x="-250" y="-42" width="500" height="18" fill="#000000"/>
                <rect x="-250" y="24" width="500" height="18" fill="#000000"/>
              </g>
            </mask>
          </defs>
          <g mask="url(#logoMask)">
            <circle cx="200" cy="215" r="150" fill="none" stroke="#ff4f5f" stroke-width="40"/>
            <circle cx="200" cy="215" r="90" fill="none" stroke="#ff4f5f" stroke-width="36"/>
            <g transform="translate(200, 215) rotate(-35)">
              <rect x="-145" y="-23" width="290" height="46" fill="#ff4f5f"/>
            </g>
          </g>
        </svg>
      </button>
    </div>
    <div class="energy-section">
      <div class="energy-header"><span>вљЎ Р­РЅРµСЂРіРёСЏ</span><span class="energy-val"><span id="energyCur">1000</span> / <span id="energyMax">1000</span></span></div>
      <div class="energy-bar-bg"><div class="energy-bar-fill" id="energyFill"></div></div>
    </div>
  </div>

  <!-- SHOP TAB -->
  <div class="tab-content" id="tabShop">
    <div class="stat-card" style="margin-bottom: 5px;"><div class="stat-title" style="color:#ff4757; font-size:16px;">РњР°РіР°Р·РёРЅ РЈР»СѓС‡С€РµРЅРёР№</div></div>
    <div class="shop-card">
      <div class="shop-info-left"><div class="shop-icon">рџ‘†</div><div><div class="shop-title">РњСѓР»СЊС‚РёС‚Р°Рї</div><div class="shop-desc">+1 Р·Р° РєР»РёРє</div></div></div>
      <button class="buy-btn" id="buyTapBtn">100 рџЄ™</button>
    </div>
    <div class="shop-card">
      <div class="shop-info-left"><div class="shop-icon">рџ¤–</div><div><div class="shop-title">РђРІС‚Рѕ-РњР°Р№РЅРµСЂ</div><div class="shop-desc">+5 РІ СЃРµРєСѓРЅРґСѓ</div></div></div>
      <button class="buy-btn" id="buyMinerBtn">250 рџЄ™</button>
    </div>
    <div class="shop-card">
      <div class="shop-info-left"><div class="shop-icon">рџ”‹</div><div><div class="shop-title">Р—Р°РїР°СЃ СЌРЅРµСЂРіРёРё</div><div class="shop-desc">+500 РјР°РєСЃ.</div></div></div>
      <button class="buy-btn" id="buyEnergyBtn">500 рџЄ™</button>
    </div>
    <div class="shop-card">
      <div class="shop-info-left"><div class="shop-icon">вљЎ</div><div><div class="shop-title">Р—Р°СЂСЏРґРєР°</div><div class="shop-desc">+3 Рє СЂРµРіРµРЅСѓ</div></div></div>
      <button class="buy-btn" id="buyRechargeBtn">1000 рџЄ™</button>
    </div>
  </div>

  <!-- STATS TAB -->
  <div class="tab-content" id="tabStats">
    <div class="stat-card" style="margin-bottom: 5px;"><div class="stat-title" style="color:#ff4757; font-size:16px;">РЎС‚Р°С‚РёСЃС‚РёРєР°</div></div>
    <div class="shop-card">
      <div class="shop-info-left"><div class="shop-icon">рџ“Љ</div><div><div class="shop-title">Р’СЃРµРіРѕ РєР»РёРєРѕРІ</div><div class="shop-desc" id="statTotalClicks">0</div></div></div>
    </div>
    <div class="shop-card">
      <div class="shop-info-left"><div class="shop-icon">рџ’°</div><div><div class="shop-title">Р’СЃРµРіРѕ Р·Р°СЂР°Р±РѕС‚Р°РЅРѕ</div><div class="shop-desc" id="statTotalEarned">0 рџЄ™</div></div></div>
    </div>
    <div class="shop-card" style="margin-top: 10px; justify-content: center;">
      <button class="buy-btn" id="resetBtn" style="background:#ef4444; color:#fff; width:100%;">РЎР‘Р РћРЎРРўР¬ РџР РћР“Р Р•РЎРЎ</button>
    </div>
  </div>

  <!-- Navigation Bar -->
  <div class="nav-bar">
    <button class="nav-btn active" onclick="switchTab('tabMain', this)"><span class="nav-btn-icon">рџЋ®</span>РўР°РїР°Р»РєР°</button>
    <button class="nav-btn" onclick="switchTab('tabShop', this)"><span class="nav-btn-icon">рџљЂ</span>РџСЂРѕРєР°С‡РєР°</button>
    <button class="nav-btn" onclick="switchTab('tabStats', this)"><span class="nav-btn-icon">рџЏ†</span>РЎС‚Р°С‚С‹</button>
  </div>
</div>

<!-- ------------------- COMBINED PROFILE SETTINGS MODAL ------------------- -->
<div class="modal-overlay" id="profileModal">
  <div class="modal-content">
    <div class="modal-title">РќРђРЎРўР РћР™РљР РџР РћР¤РР›РЇ</div>
    
    <div class="input-group">
      <label class="input-label" for="profileNameInput">Р’Р°С€Рµ РёРјСЏ CEO</label>
      <div class="name-input-wrapper">
        <input type="text" id="profileNameInput" class="name-input" placeholder="Р’РІРµРґРёС‚Рµ РёРјСЏ..." maxlength="16">
      </div>
    </div>

    <div class="avatar-section">
      <label class="input-label">Р’С‹Р±РµСЂРёС‚Рµ Р°РІР°С‚Р°СЂРєСѓ</label>
      <div class="avatars-grid" id="avatarsGrid">
        <!-- Built-in avatars via JS -->
      </div>
      
      <label class="custom-upload-label" for="customAvatarInput">
        <span>рџ“Ѓ</span> Р—Р°РіСЂСѓР·РёС‚СЊ СЃРІРѕС‘ РёР·РѕР±СЂР°Р¶РµРЅРёРµ
        <input type="file" id="customAvatarInput" accept="image/*" style="display: none;">
      </label>
    </div>

    <div class="modal-actions">
      <button class="save-profile-btn" id="saveProfileBtn">РЎРћРҐР РђРќРРўР¬ РР—РњР•РќР•РќРРЇ</button>
      <button class="cancel-btn" id="closeProfileBtn">РћС‚РјРµРЅР°</button>
    </div>
  </div>
</div>

<script>
  // Game State
  let state = {
    ceoName: 'CEO РРіСЂРѕРє',
    avatar: 'logo',
    coins: 0,
    totalEarned: 0,
    totalClicks: 0,
    tapPower: 1,
    coinsPerSec: 0,
    energy: 1000,
    maxEnergy: 1000,
    energyRegen: 3,
    costTap: 100,
    costMiner: 250,
    costEnergy: 500,
    costRecharge: 1000
  };
  
  // Storage
  const saved = localStorage.getItem('samp_net_save_v5');
  if (saved) { try { state = { ...state, ...JSON.parse(saved) }; } catch(e) {} }

  // Presets
  const presetAvatars = [
    { id: 'logo', html: `<svg viewBox="0 0 400 400"><circle cx="95" cy="40" r="10" fill="#ff4f5f"/><circle cx="305" cy="40" r="10" fill="#ff4f5f"/><mask id="m1"><rect x="0" y="0" width="400" height="400" fill="#ffffff"/><g transform="translate(200, 215) rotate(-35)"><rect x="-250" y="-42" width="500" height="18" fill="#000000"/><rect x="-250" y="24" width="500" height="18" fill="#000000"/></g></mask><g mask="url(#m1)"><circle cx="200" cy="215" r="150" fill="none" stroke="#ff4f5f" stroke-width="40"/><circle cx="200" cy="215" r="90" fill="none" stroke="#ff4f5f" stroke-width="36"/><g transform="translate(200, 215) rotate(-35)"><rect x="-145" y="-23" width="290" height="46" fill="#ff4f5f"/></g></g></svg>` },
    { id: 'cop', html: `<svg viewBox="0 0 100 100"><circle cx="50" cy="50" r="50" fill="#1e293b"/><rect x="35" y="30" width="30" height="25" rx="5" fill="#3b82f6"/><path d="M 25 70 Q 50 45 75 70 Z" fill="#0f172a"/><circle cx="50" cy="40" r="8" fill="#fbbf24"/></svg>` },
    { id: 'king', html: `<svg viewBox="0 0 100 100"><circle cx="50" cy="50" r="50" fill="#78350f"/><polygon points="25,65 30,35 50,55 70,35 75,65" fill="#fbbf24"/></svg>` },
    { id: 'mask', html: `<svg viewBox="0 0 100 100"><circle cx="50" cy="50" r="50" fill="#0f172a"/><path d="M 30 40 L 70 40 L 50 80 Z" fill="#334155"/></svg>` },
    { id: 'rich', html: `<svg viewBox="0 0 100 100"><circle cx="50" cy="50" r="50" fill="#065f46"/><circle cx="50" cy="40" r="12" fill="#fde68a"/></svg>` },
    { id: 'fire', html: `<svg viewBox="0 0 100 100"><circle cx="50" cy="50" r="50" fill="#7f1d1d"/><polygon points="30,40 40,15 50,35 60,15 70,40" fill="#f97316"/></svg>` },
    { id: 'cyber', html: `<svg viewBox="0 0 100 100"><circle cx="50" cy="50" r="50" fill="#311042"/><rect x="25" y="45" width="50" height="10" fill="#00ffff"/></svg>` },
    { id: 'cool', html: `<svg viewBox="0 0 100 100"><circle cx="50" cy="50" r="50" fill="#1e1b4b"/><rect x="30" y="40" width="40" height="8" rx="2" fill="#ffffff"/></svg>` }
  ];

  // DOM
  const coinsBalance = document.getElementById('coinsBalance');
  const tapPowerVal = document.getElementById('tapPowerVal');
  const passiveIncomeVal = document.getElementById('passiveIncomeVal');
  const statTotalClicksMini = document.getElementById('statTotalClicksMini');
  const energyCur = document.getElementById('energyCur');
  const energyMax = document.getElementById('energyMax');
  const energyFill = document.getElementById('energyFill');
  const hamsterBtn = document.getElementById('hamsterBtn');
  const statTotalClicks = document.getElementById('statTotalClicks');
  const statTotalEarned = document.getElementById('statTotalEarned');
  const ceoNameDisplay = document.getElementById('ceoNameDisplay');
  const mainAvatarIcon = document.getElementById('mainAvatarIcon');

  // Modal DOM
  const profileModal = document.getElementById('profileModal');
  const openProfileBtn = document.getElementById('openProfileBtn');
  const closeProfileBtn = document.getElementById('closeProfileBtn');
  const saveProfileBtn = document.getElementById('saveProfileBtn');
  const profileNameInput = document.getElementById('profileNameInput');
  const avatarsGrid = document.getElementById('avatarsGrid');
  const customAvatarInput = document.getElementById('customAvatarInput');

  let selectedAvatar = state.avatar;

  // Profile Modal Logic
  function openProfileSettings() {
    profileNameInput.value = state.ceoName;
    selectedAvatar = state.avatar;
    renderAvatarsGrid();
    profileModal.classList.add('active');
  }

  function renderAvatarsGrid() {
    avatarsGrid.innerHTML = '';
    presetAvatars.forEach(av => {
      const item = document.createElement('div');
      item.className = 'avatar-option' + (selectedAvatar === av.id ? ' selected' : '');
      item.innerHTML = av.html;
      item.onclick = () => {
        selectedAvatar = av.id;
        renderAvatarsGrid();
      };
      avatarsGrid.appendChild(item);
    });
  }

  customAvatarInput.onchange = (e) => {
    const file = e.target.files[0];
    if (file) {
      const reader = new FileReader();
      reader.onload = (ev) => {
        selectedAvatar = ev.target.result; // base64
        renderAvatarsGrid();
      };
      reader.readAsDataURL(file);
    }
  };

  saveProfileBtn.onclick = () => {
    if (profileNameInput.value.trim()) {
      state.ceoName = profileNameInput.value.trim();
      state.avatar = selectedAvatar;
      updateUI();
      profileModal.classList.remove('active');
    }
  };

  openProfileBtn.onclick = openProfileSettings;
  closeProfileBtn.onclick = () => profileModal.classList.remove('active');

  // UI Helpers
  function formatNum(num) {
    if (num >= 1000000000000) return (num / 1000000000000).toFixed(2) + 'T';
    if (num >= 1000000000) return (num / 1000000000).toFixed(2) + 'B';
    if (num >= 1000000) return (num / 1000000).toFixed(2) + 'M';
    if (num >= 1000) return (num / 1000).toFixed(1) + 'K';
    return Math.floor(num).toLocaleString('ru-RU');
  }

  function updateUI() {
    ceoNameDisplay.innerText = state.ceoName;
    
    // Avatar Update
    const preset = presetAvatars.find(p => p.id === state.avatar);
    if (preset) mainAvatarIcon.innerHTML = preset.html;
    else mainAvatarIcon.innerHTML = `<img src="${state.avatar}" alt="AV">`;

    coinsBalance.innerText = formatNum(state.coins);
    tapPowerVal.innerText = '+' + state.tapPower;
    passiveIncomeVal.innerText = '+' + state.coinsPerSec + '/СЃРµРє';
    statTotalClicksMini.innerText = formatNum(state.totalClicks);
    energyCur.innerText = Math.floor(state.energy);
    energyMax.innerText = state.maxEnergy;
    energyFill.style.width = (state.energy / state.maxEnergy * 100) + '%';

    document.getElementById('buyTapBtn').innerText = formatNum(state.costTap) + ' рџЄ™';
    document.getElementById('buyTapBtn').disabled = state.coins < state.costTap;
    document.getElementById('buyMinerBtn').innerText = formatNum(state.costMiner) + ' рџЄ™';
    document.getElementById('buyMinerBtn').disabled = state.coins < state.costMiner;
    document.getElementById('buyEnergyBtn').innerText = formatNum(state.costEnergy) + ' рџЄ™';
    document.getElementById('buyEnergyBtn').disabled = state.coins < state.costEnergy;
    document.getElementById('buyRechargeBtn').innerText = formatNum(state.costRecharge) + ' рџЄ™';
    document.getElementById('buyRechargeBtn').disabled = state.coins < state.costRecharge;

    statTotalClicks.innerText = formatNum(state.totalClicks);
    statTotalEarned.innerText = formatNum(state.totalEarned) + ' рџЄ™';
    localStorage.setItem('samp_net_save_v5', JSON.stringify(state));
  }

  // Interaction
  hamsterBtn.addEventListener('pointerdown', (e) => {
    if (state.energy < state.tapPower) return;
    state.coins += state.tapPower;
    state.totalEarned += state.tapPower;
    state.totalClicks++;
    state.energy -= state.tapPower;

    const rect = hamsterBtn.getBoundingClientRect();
    const x = e.clientX ? e.clientX : rect.left + rect.width / 2;
    const y = e.clientY ? e.clientY : rect.top + rect.height / 2;

    const num = document.createElement('div');
    num.className = 'floating-number';
    num.innerText = '+' + state.tapPower;
    num.style.left = (x - 15) + 'px'; num.style.top = (y - 30) + 'px';
    document.body.appendChild(num);
    setTimeout(() => num.remove(), 750);
    updateUI();
  });

  // Shop Functions
  document.getElementById('buyTapBtn').onclick = () => {
    if (state.coins >= state.costTap) { state.coins -= state.costTap; state.tapPower += 1; state.costTap = Math.floor(state.costTap * 1.8); updateUI(); }
  };
  document.getElementById('buyMinerBtn').onclick = () => {
    if (state.coins >= state.costMiner) { state.coins -= state.costMiner; state.coinsPerSec += 5; state.costMiner = Math.floor(state.costMiner * 1.7); updateUI(); }
  };
  document.getElementById('buyEnergyBtn').onclick = () => {
    if (state.coins >= state.costEnergy) { state.coins -= state.costEnergy; state.maxEnergy += 500; state.energy += 500; state.costEnergy = Math.floor(state.costEnergy * 2); updateUI(); }
  };
  document.getElementById('buyRechargeBtn').onclick = () => {
    if (state.coins >= state.costRecharge) { state.coins -= state.costRecharge; state.energyRegen += 3; state.costRecharge = Math.floor(state.costRecharge * 2.2); updateUI(); }
  };

  document.getElementById('resetBtn').onclick = () => {
    if (confirm('РЎР±СЂРѕСЃРёС‚СЊ РІРµСЃСЊ РїСЂРѕРіСЂРµСЃСЃ?')) { localStorage.removeItem('samp_net_save_v5'); location.reload(); }
  };

  setInterval(() => {
    if (state.coinsPerSec > 0) { state.coins += state.coinsPerSec / 10; state.totalEarned += state.coinsPerSec / 10; }
    if (state.energy < state.maxEnergy) state.energy = Math.min(state.maxEnergy, state.energy + (state.energyRegen / 10));
    updateUI();
  }, 100);

  function switchTab(tabId, btn) {
    document.querySelectorAll('.tab-content').forEach(t => t.classList.remove('active'));
    document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
    document.getElementById(tabId).classList.add('active');
    btn.classList.add('active');
  }

  updateUI();
</script>
</body>
</html>
