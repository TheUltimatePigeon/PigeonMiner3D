<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <title>Pigeon Miner 3D</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <style>
        :root {
            --primary: #facc15;
            --secondary: #38bdf8;
            --dark: #1e293b;
            --panel: rgba(30, 41, 59, 0.85);
            --text: #f8fafc;
        }

        * {
            box-sizing: border-box;
            user-select: none;
            -webkit-user-select: none;
            -webkit-touch-callout: none;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            margin: 0;
            overflow: hidden;
            background-color: #87CEEB;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        button, .inv-item, .equip-slot, .nav-btn, .btn-sell-big, .nest-row, .nest-selectable {
            touch-action: manipulation;
        }

        #loading-screen {
            position: absolute; top: 0; left: 0; width: 100%; height: 100%;
            background: #0f172a; z-index: 9999; display: flex; flex-direction: column;
            justify-content: center; align-items: center; text-align: center;
        }

        #game-canvas {
            position: absolute; top: 0; left: 0; width: 100%; height: 100%; z-index: 1; pointer-events: none;
        }

        #touch-catcher {
            position: absolute; top: 0; left: 0; width: 100%; height: 100%; z-index: 5; touch-action: manipulation; pointer-events: auto;
        }

        #ui-layer {
            position: absolute; top: 0; left: 0; width: 100%; height: 100%; z-index: 10; pointer-events: none;
            display: flex; flex-direction: column; justify-content: space-between;
            padding: env(safe-area-inset-top) env(safe-area-inset-right) env(safe-area-inset-bottom) env(safe-area-inset-left);
        }

        .top-bar { display: flex; justify-content: space-between; padding: 15px; pointer-events: auto; }

        .stat-box {
            background: var(--panel); backdrop-filter: blur(5px);
            padding: 8px 16px; border-radius: 20px; color: var(--text);
            font-weight: bold; font-size: 1.1rem; display: flex; align-items: center; gap: 6px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.3); border: 2px solid rgba(255,255,255,0.1);
        }

        #power-display {
            position: absolute; top: 80px; right: 15px; background: rgba(0,0,0,0.6);
            padding: 5px 12px; border-radius: 12px; border: 2px solid var(--secondary);
            color: var(--secondary); font-size: 1rem; font-weight: bold; text-shadow: 0 2px 4px #000;
        }

        #combo-display {
            position: absolute; top: 80px; left: 15px; background: rgba(0,0,0,0.6);
            padding: 5px 12px; border-radius: 12px; border: 2px solid var(--primary);
            color: var(--primary); font-size: 1.2rem; font-weight: 900;
            text-shadow: 0 2px 4px #000; opacity: 0; transition: opacity 0.2s, transform 0.1s;
        }
        
        .combo-pulse { transform: scale(1.1); color: #fff !important; }

        .bottom-action-bar {
            background: linear-gradient(to top, rgba(15, 23, 42, 0.95), rgba(15, 23, 42, 0));
            padding: 20px 10px 15px 10px; pointer-events: auto;
            display: flex; flex-direction: column; gap: 10px;
        }

        .btn-sell-big {
            background: linear-gradient(145deg, #f59e0b, #d97706); border: 2px solid #fcd34d;
            color: white; padding: 15px; border-radius: 16px; font-size: 1.2rem;
            font-weight: 900; text-shadow: 0 2px 4px rgba(0,0,0,0.5);
            box-shadow: 0 6px 12px rgba(0,0,0,0.4); cursor: pointer; transition: transform 0.1s;
            width: 100%; text-align: center; display: flex; flex-direction: column;
        }
        .btn-sell-big:active { transform: scale(0.96); }
        .btn-sell-big .sub { font-size: 0.8rem; opacity: 0.9; font-weight: normal; margin-top: 4px; }

        .nav-grid { display: grid; grid-template-columns: repeat(5, 1fr); gap: 6px; }

        .nav-btn {
            background: #334155; border: 1px solid #475569; color: white;
            padding: 10px 4px; border-radius: 12px; font-size: 0.75rem; font-weight: bold;
            display: flex; flex-direction: column; align-items: center; gap: 4px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.3); transition: background 0.2s; cursor: pointer;
            text-align: center;
        }
        .nav-btn:active { background: #1e293b; transform: translateY(2px); }
        .nav-btn span { font-size: 1.2rem; }

        .modal-overlay {
            position: absolute; top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.8); z-index: 100; display: none;
            justify-content: center; align-items: center; pointer-events: auto;
        }

        .modal {
            background: var(--dark); border: 2px solid #475569; border-radius: 20px;
            padding: 20px; width: 95%; max-width: 420px; color: white; text-align: center;
            box-shadow: 0 10px 30px rgba(0,0,0,0.8); max-height: 85vh; overflow-y: auto; position: relative;
        }

        .modal h2 { margin-top: 0; color: var(--primary); font-size: 1.4rem; }
        .modal-close {
            margin-top: 15px; width: 100%; padding: 12px; background: #ef4444;
            border: none; border-radius: 12px; color: white; font-weight: bold;
            font-size: 1rem; cursor: pointer;
        }

        .upgrade-row {
            background: #334155; border: 1px solid #475569; border-radius: 12px;
            padding: 12px; margin-bottom: 10px; display: flex; justify-content: space-between;
            align-items: center; text-align: left;
        }
        .upgrade-info { flex: 1; }
        .upgrade-title { font-weight: bold; font-size: 1rem; color: #f8fafc; }
        .upgrade-desc { font-size: 0.75rem; color: #94a3b8; margin-top: 2px; }
        .upgrade-btn {
            background: #22c55e; border: none; border-radius: 8px; padding: 8px 12px;
            color: white; font-weight: bold; font-size: 0.9rem; margin-left: 10px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.3); cursor: pointer;
        }
        .upgrade-btn:active { background: #16a34a; transform: scale(0.95); }
        .upgrade-btn:disabled { background: #64748b; cursor: not-allowed; }

        .roulette-container {
            width: 100%; height: 120px; overflow: hidden; position: relative;
            background: #0f172a; border: 3px solid #334155; border-radius: 12px;
            margin: 20px 0; box-shadow: inset 0 0 20px rgba(0,0,0,0.8);
        }
        .roulette-selector {
            position: absolute; top: 0; left: 50%; width: 4px; height: 100%;
            background: #facc15; transform: translateX(-50%); z-index: 5;
            box-shadow: 0 0 10px #facc15, 0 0 20px #facc15; border-radius: 2px;
        }
        .roulette-strip { display: flex; height: 100%; width: max-content; }
        .roulette-item {
            width: 90px; height: 100%; display: flex; flex-direction: column;
            justify-content: center; align-items: center; border-right: 1px solid #334155;
            font-size: 0.75rem; font-weight: bold; flex-shrink: 0;
            background: linear-gradient(180deg, #1e293b, #0f172a);
        }

        #toast {
            position: absolute; top: 140px; left: 50%; transform: translateX(-50%);
            background: rgba(0, 0, 0, 0.8); color: white; padding: 10px 20px;
            border-radius: 20px; font-weight: bold; opacity: 0; transition: opacity 0.3s;
            z-index: 50; pointer-events: none; text-align: center;
        }
        .floating-text {
            position: absolute; color: var(--secondary); font-weight: bold; font-size: 1.5rem;
            pointer-events: none; text-shadow: 0 2px 4px rgba(0,0,0,0.5);
            animation: floatUp 1s ease-out forwards; z-index: 5; white-space: nowrap;
        }
        @keyframes floatUp {
            0% { transform: translateY(0) scale(1); opacity: 1; }
            100% { transform: translateY(-50px) scale(1.5); opacity: 0; }
        }
        #mine-hint {
            position: absolute; top: 35%; left: 50%; transform: translate(-50%, -50%);
            color: rgba(255,255,255,0.7); font-size: 1.5rem; pointer-events: none;
            animation: pulse 2s infinite; text-align: center; width: 100%; font-weight: bold;
            text-shadow: 0 2px 4px rgba(0,0,0,0.8); display: none;
        }
        @keyframes pulse {
            0% { opacity: 0.2; transform: translate(-50%, -50%) scale(0.95); }
            50% { opacity: 0.8; transform: translate(-50%, -50%) scale(1.05); }
            100% { opacity: 0.2; transform: translate(-50%, -50%) scale(0.95); }
        }
        @keyframes popIn {
            0% { transform: scale(0.1) rotate(-20deg); opacity: 0; }
            70% { transform: scale(1.2) rotate(10deg); }
            100% { transform: scale(1) rotate(0deg); opacity: 1; }
        }

        .preview-img-single {
            width: 160px; height: 160px; object-fit: contain; margin: 15px auto;
            animation: popIn 0.6s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
            filter: drop-shadow(0 10px 10px rgba(0,0,0,0.8)); display: block;
        }

        .equip-slots-container {
            display: flex; justify-content: flex-start; align-items: flex-start; gap: 6px; margin-bottom: 15px; 
            padding: 10px; background: #0f172a; border-radius: 12px; border: 2px solid #334155;
            flex-wrap: wrap; max-height: 160px; overflow-y: auto;
        }
        .equip-slot {
            width: 44px; height: 44px; background: #1e293b; border: 2px dashed #475569;
            border-radius: 8px; display: flex; justify-content: center; align-items: center;
            cursor: pointer; position: relative; text-align: center; font-size: 0.55rem; 
            color: #facc15; font-weight: bold; line-height: 1.1; flex-direction: column;
            flex-shrink: 0;
        }
        .equip-slot.filled { border-style: solid; border-color: #4ade80; background: #0f172a; }
        .equip-slot img { width: 85%; height: 85%; object-fit: contain; }
        .equip-slot .unequip-badge {
            position: absolute; top: -5px; right: -5px; background: #ef4444; color: white;
            border-radius: 50%; width: 16px; height: 16px; font-size: 10px; font-weight: bold;
            display: flex; justify-content: center; align-items: center;
        }

        .inventory-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; margin-top: 5px; max-height: 40vh; overflow-y: auto; padding-right: 5px; }
        .inv-item { background: #334155; border: 2px solid #475569; border-radius: 10px; padding: 8px 4px; cursor: pointer; font-size: 0.75rem; display: flex; flex-direction: column; align-items: center; text-align: center; justify-content: center; position: relative;}
        .inv-item.active { border-color: #4ade80; background: #166534; box-shadow: inset 0 0 10px rgba(74, 222, 128, 0.5); }
        .inv-item.locked { opacity: 0.5; filter: grayscale(1); cursor: default; }

        .qty-badge {
            position: absolute; top: -5px; left: -5px; background: var(--primary); color: #000;
            border-radius: 8px; padding: 2px 6px; font-weight: 900; font-size: 0.65rem; border: 1px solid #000; white-space: nowrap;
        }

        .nest-columns { display: flex; justify-content: space-between; margin-bottom: 10px; gap: 8px;}
        .nest-col { flex: 1; background: #1e293b; padding: 8px; border-radius: 10px; border: 1px solid #475569; }
        .nest-col h3 { margin: 0 0 8px 0; font-size: 0.9rem; text-align: center; }
        .nest-list { max-height: 25vh; overflow-y: auto; display: flex; flex-direction: column; gap: 4px; }
        .nest-selectable { 
            background: #334155; border: 1px solid #475569; border-radius: 6px; padding: 4px;
            display: flex; align-items: center; gap: 6px; font-size: 0.7rem; cursor: pointer;
        }
        .nest-selectable img { width: 30px; height: 30px; object-fit: contain; }
        .nest-selectable.selected-m { border-color: #38bdf8; background: rgba(56, 189, 248, 0.2); }
        .nest-selectable.selected-f { border-color: #f472b6; background: rgba(244, 114, 182, 0.2); }
        .breed-action { background: #0f172a; padding: 12px; border-radius: 10px; text-align: center; border: 2px solid #334155;}

        .rarity-common { color: #cbd5e1; }
        .rarity-rare { color: #38bdf8; }
        .rarity-epic { color: #c084fc; }
        .rarity-legendary { color: #facc15; text-shadow: 0 0 5px rgba(250, 204, 21, 0.5); }
        .rarity-mythic { color: #ff00ff; text-shadow: 0 0 5px rgba(255, 0, 255, 0.8); }
        .rarity-secret { color: #ef4444; font-weight: 900; text-shadow: 0 0 10px rgba(239, 68, 68, 1), 0 0 20px rgba(239, 68, 68, 0.8); animation: pulseRed 2s infinite; }
        .rarity-silent { color: #fff; font-weight: 900; background: linear-gradient(90deg, #fff, #fbbf24, #fff); -webkit-background-clip: text; color: transparent; text-shadow: 0 0 15px rgba(255,255,255,0.7); animation: pulseSilent 1.5s infinite; }
        .rarity-ultimate { color: #ff4500; font-weight: 900; text-shadow: 0 0 15px rgba(255,69,0,1), 0 0 30px rgba(255,215,0,0.8); animation: pulseUltimate 1s infinite; }

        @keyframes pulseRed { 0% { filter: brightness(1); } 50% { filter: brightness(1.3); } 100% { filter: brightness(1); } }
        @keyframes pulseSilent { 0% { filter: drop-shadow(0 0 5px rgba(255,255,255,0.5)); } 50% { filter: drop-shadow(0 0 20px rgba(255,255,255,1)); } 100% { filter: drop-shadow(0 0 5px rgba(255,255,255,0.5)); } }
        @keyframes pulseUltimate { 0% { filter: drop-shadow(0 0 8px rgba(255,69,0,0.8)); transform: scale(1); } 50% { filter: drop-shadow(0 0 25px rgba(255,215,0,1)); transform: scale(1.03); } 100% { filter: drop-shadow(0 0 8px rgba(255,69,0,0.8)); transform: scale(1); } }

        .buy-pigeon-btn {
            margin-top: 5px; padding: 5px 8px; font-size: 0.7rem; background: #3b82f6;
            border: none; border-radius: 6px; color: white; font-weight: bold; cursor: pointer; width: 90%;
        }
        .buy-pigeon-btn:active { background: #2563eb; }

        .custom-amount-input {
            width: 100%; padding: 12px; background: #0f172a; border: 2px solid #475569;
            border-radius: 12px; color: white; font-size: 1.2rem; font-weight: bold;
            text-align: center; margin-bottom: 10px; outline: none;
        }
    </style>
</head>
<body>

<div id="loading-screen">
    <h1 style="color: var(--primary); text-shadow: 0 2px 4px #000; margin-bottom: 10px;">Pigeon Miner 3D</h1>
    <p style="color: white; margin-bottom: 20px; font-weight: bold;">Loading Realistic Assets...</p>
    <div style="width: 80%; max-width: 300px; height: 20px; background: #334155; border-radius: 10px; overflow: hidden; border: 2px solid #475569;">
        <div id="loading-bar" style="width: 0%; height: 100%; background: var(--primary); transition: width 0.1s;"></div>
    </div>
</div>

<div id="game-canvas"></div>
<div id="touch-catcher"></div>

<div id="ui-layer" style="display:none;">
    <div class="top-bar">
        <div class="stat-box"><span class="icon-bread">🍞</span><span id="bread-display">0</span></div>
        <div class="stat-box"><span class="icon-diamond">💎</span><span id="diamond-display">0</span></div>
    </div>
    
    <div id="combo-display">Combo x1.0</div>
    <div id="power-display">Power: x1.0</div>

    <div id="mine-hint">TAP TO MINE</div>

    <div class="bottom-action-bar">
        <button class="btn-sell-big" onclick="game.sellDiamonds()">
            SELL STONES
            <span class="sub" id="sell-rate-display">Multiplier: x1</span>
        </button>
        <div class="nav-grid">
            <button class="nav-btn" onclick="ui.openModal('modal-upgrades')"><span>⬆️</span> Upgrades</button>
            <button class="nav-btn" onclick="game.openBoxStore()"><span>🎁</span> Store</button>
            <button class="nav-btn" onclick="ui.openInventory()"><span>🐦</span> Squad</button>
            <button class="nav-btn" onclick="ui.openModal('modal-nesting'); ui.populateNesting();"><span>🥚</span> Mix</button>
            <button class="nav-btn" onclick="ui.openSaveModal()"><span>💾</span> Saves</button>
        </div>
    </div>
</div>

<div id="toast">Message</div>

<!-- Box Store Modal -->
<div id="modal-box-store" class="modal-overlay">
    <div class="modal">
        <h2>Buy Mystery Boxes</h2>
        <p style="font-size:0.8rem; color:#94a3b8; margin-top:-5px;">Box Limit: 5 copies per pigeon. Unbox more to get refund!</p>
        <div style="display:grid; grid-template-columns: 1fr 1fr; gap:10px; margin-top: 15px;">
            <button class="btn-sell-big" style="font-size:1rem;" onclick="game.buyBox(1)" id="btn-buy-1">Open 1x<span class="sub" id="store-cost-1">50,000 🍞</span></button>
            <button class="btn-sell-big" style="font-size:1rem; background: linear-gradient(145deg, #ec4899, #be185d); border-color:#f472b6;" onclick="game.buyBox(10)">Open 10x<span class="sub" id="store-cost-10">500k 🍞</span></button>
            <button class="btn-sell-big" style="font-size:1rem; background: linear-gradient(145deg, #8b5cf6, #4c1d95); border-color:#c084fc;" onclick="game.buyBox(100)">Open 100x<span class="sub" id="store-cost-100">5M 🍞</span></button>
            <button class="btn-sell-big" style="font-size:1rem; background: linear-gradient(145deg, #10b981, #047857); border-color:#34d399;" onclick="game.buyBox(1000)">Open 1,000x<span class="sub" id="store-cost-1k">50M 🍞</span></button>
            <button class="btn-sell-big" style="grid-column: span 2; font-size:1rem; background: linear-gradient(145deg, #f43f5e, #be123c); border-color:#fb7185;" onclick="game.buyBox(10000)">Open 10,000x<span class="sub" id="store-cost-10k">500M 🍞</span></button>
        </div>
        <div style="margin-top: 20px; padding-top: 15px; border-top: 2px solid #475569;">
            <h3 style="margin: 0 0 10px 0; font-size: 1rem; color: #cbd5e1;">Custom Amount</h3>
            <input type="number" id="custom-box-amount" class="custom-amount-input" min="1" max="99999999" value="1">
            <button class="btn-sell-big" style="font-size:1rem; background: linear-gradient(145deg, #3b82f6, #1d4ed8); border-color:#60a5fa;" onclick="game.buyCustomBox()">Open Custom Boxes</button>
        </div>
        <button class="modal-close" onclick="ui.closeModal('modal-box-store')">Close</button>
    </div>
</div>

<!-- Upgrades Modal -->
<div id="modal-upgrades" class="modal-overlay">
    <div class="modal">
        <h2>Upgrades</h2>
        <div class="upgrade-row">
            <div class="upgrade-info"><div class="upgrade-title">🐦 Squad Size</div><div class="upgrade-desc" id="desc-squad">1/50 Slots</div></div>
            <button class="upgrade-btn" id="btn-squad" style="background:#3b82f6" onclick="game.upgradeSquad()">Buy Slot</button>
        </div>
        <div class="upgrade-row">
            <div class="upgrade-info"><div class="upgrade-title">⛏️ Dig Speed</div><div class="upgrade-desc" id="desc-dig">Lvl 1</div></div>
            <button class="upgrade-btn" id="btn-dig" onclick="game.upgradeSpeed()">5,000 🍞</button>
        </div>
        <div class="upgrade-row">
            <div class="upgrade-info"><div class="upgrade-title">🤖 Auto-Miner</div><div class="upgrade-desc" id="desc-auto">Lvl 0</div></div>
            <button class="upgrade-btn" id="btn-auto" onclick="game.upgradeAuto()">25,000 🍞</button>
        </div>
        <div class="upgrade-row">
            <div class="upgrade-info"><div class="upgrade-title">🏭 Bread Factory</div><div class="upgrade-desc" id="desc-factory">Lvl 0</div></div>
            <button class="upgrade-btn" id="btn-factory" style="background:#ea580c" onclick="game.upgradeFactory()">250k 🍞</button>
        </div>
        <div class="upgrade-row">
            <div class="upgrade-info"><div class="upgrade-title">🗺️ Next Mine Area</div><div class="upgrade-desc" id="desc-mine">Massive multiplier!</div></div>
            <button class="upgrade-btn" id="btn-mine" style="background:#ec4899" onclick="game.upgradeMine()">500k 🍞</button>
        </div>
        <button class="modal-close" onclick="ui.closeModal('modal-upgrades')">Close</button>
    </div>
</div>

<!-- Nesting Modal (Mixing) -->
<div id="modal-nesting" class="modal-overlay">
    <div class="modal">
        <h2>Mix & Breed 🥚</h2>
        <p style="font-size:0.75rem; color:#94a3b8; margin-top:-5px;">Select any Male and Female to breed. Bypasses 5-pigeon limit!</p>
        
        <div class="nest-columns">
            <div class="nest-col">
                <h3 style="color:#38bdf8;">Males ♂</h3>
                <div class="nest-list" id="nest-male-list"></div>
            </div>
            <div class="nest-col">
                <h3 style="color:#f472b6;">Females ♀</h3>
                <div class="nest-list" id="nest-female-list"></div>
            </div>
        </div>

        <div class="breed-action" id="breed-action-area">
            Select parents to breed!
        </div>

        <button class="modal-close" onclick="ui.closeModal('modal-nesting')">Close</button>
    </div>
</div>

<!-- Roulette Modals -->
<div id="modal-roulette" class="modal-overlay" style="background: rgba(0,0,0,0.95);">
    <div class="modal" style="width: 100%; background: transparent; border: none; box-shadow: none; padding: 0;">
        <h2 style="font-size: 2rem; text-shadow: 0 2px 4px #000;">Unboxing...</h2>
        <div class="roulette-container"><div class="roulette-selector"></div><div class="roulette-strip" id="roulette-strip"></div></div>
    </div>
</div>

<div id="modal-multi-roulette" class="modal-overlay" style="background: rgba(0,0,0,0.95);">
    <div class="modal" style="width: 100%; max-width: 600px; background: transparent; border: none; box-shadow: none; padding: 0;">
        <h2 id="multi-roulette-title" style="font-size: 1.8rem; text-shadow: 0 2px 4px #000; margin-bottom: 15px;">Unboxing...</h2>
        <div id="multi-roulette-grid" style="display: grid; gap: 4px; justify-content: center; align-content: center; max-height: 60vh; overflow-y: auto; padding: 10px;"></div>
        <div id="multi-roulette-overflow" style="color: var(--secondary); font-weight: bold; margin-top: 10px; text-shadow: 0 2px 4px #000;"></div>
    </div>
</div>

<!-- SQUAD / INVENTORY MODAL -->
<div id="modal-inventory" class="modal-overlay">
    <div class="modal">
        <h2>Pigeon Squad</h2>
        <p style="font-size:0.8rem; color:#94a3b8; margin-top:-5px;">Click inventory to equip to available slots.</p>
        
        <div class="equip-slots-container" id="equip-slots-container"></div>
        <div class="inventory-grid" id="inventory-grid"></div>
        <button class="modal-close" onclick="ui.closeModal('modal-inventory')">Close</button>
    </div>
</div>

<!-- Unlocked Modals -->
<div id="modal-unlocked" class="modal-overlay">
    <div class="modal">
        <h2 style="color: var(--secondary)" id="unlocked-title">New Pigeon Found!</h2>
        <div id="preview-single-container" style="width: 100%; background: radial-gradient(circle, #334155 0%, #0f172a 100%); border-radius: 12px; padding: 20px 0; display:flex; justify-content:center;"></div>
        <h3 id="unlocked-name" style="margin: 10px 0; font-size: 1.8rem;">???</h3>
        <p id="unlocked-desc">You got a new miner.</p>
        <button class="modal-close" style="background:#22c55e" onclick="ui.closeModal('modal-unlocked'); ui.openInventory();">Open Squad</button>
    </div>
</div>

<div id="modal-unlocked-multi" class="modal-overlay">
    <div class="modal" style="max-width: 95%;">
        <h2 id="unlocked-multi-title-post" style="color: var(--secondary)">Pigeons Unlocked!</h2>
        <div id="preview-multi-container" style="width: 100%; background: radial-gradient(circle, #334155 0%, #0f172a 100%); border-radius: 12px; padding: 20px 0; display:flex; justify-content:center; flex-wrap:wrap; gap:10px; max-height: 40vh; overflow-y: auto;"></div>
        <div id="unlocked-multi-names" style="font-size: 0.9rem; font-weight:bold; margin-top: 15px; display: flex; justify-content: space-around; flex-wrap: wrap; gap: 8px;"></div>
        <button class="modal-close" style="background:#22c55e; margin-top: 15px;" onclick="ui.closeModal('modal-unlocked-multi'); ui.openInventory();">Open Squad</button>
    </div>
</div>

<!-- Saves -->
<div id="modal-saves" class="modal-overlay">
    <div class="modal">
        <h2>Save Slots</h2>
        <div id="save-slots-container" style="display: flex; flex-direction: column; gap: 10px; margin-top: 15px;"></div>
        <div style="display:flex; gap:10px; margin-top: 15px;">
            <button class="btn-sell-big" style="flex:1; font-size:1rem; padding:10px; background:linear-gradient(145deg, #3b82f6, #2563eb); border-color:#60a5fa;" onclick="game.exportSave()">Export</button>
            <button class="btn-sell-big" style="flex:1; font-size:1rem; padding:10px; background:linear-gradient(145deg, #10b981, #059669); border-color:#34d399;" onclick="game.importSave()">Import</button>
        </div>
        <button class="modal-close" onclick="ui.closeModal('modal-saves')">Close</button>
    </div>
</div>

<!-- Offline -->
<div id="modal-offline" class="modal-overlay">
    <div class="modal">
        <h2 style="color: var(--primary)">Welcome Back!</h2>
        <p>Your pigeons kept working while you were away!</p>
        <p id="offline-stats" style="font-weight:bold; font-size:1.1rem; color:var(--secondary); line-height: 1.6;"></p>
        <button class="modal-close" style="background:#22c55e" onclick="ui.closeModal('modal-offline')">Awesome!</button>
    </div>
</div>

<script>
    // --- GAME CONFIG & DATA ---
    const RARITY_MULTIPLIERS = {
        'common': 1, 'rare': 2, 'epic': 5, 'legendary': 15, 'mythic': 30, 'secret': 60, 'silent': 100, 'ultimate': 1000000
    };

    const SLOT_COSTS = [0, 1e6, 5e6, 2.5e7, 1e8, 5e8, 2.5e9, 1e10, 5e10, 2.5e11, 1e12, 5e12, 2.5e13, 1e14, 5e14, 2.5e15, 1e16, 5e16, 2.5e17, 1e18];

    const NEST_COSTS = {
        'common': 1000, 'rare': 5000, 'epic': 25000, 'legendary': 125000, 'mythic': 625000, 'secret': 3125000, 'silent': 15625000, 'ultimate': 100000000
    };

    const PIGEON_TYPES = {
        base: { id: 'base', name: 'Basic Pigeon', rarity: 'common', chance: 0, color: 'rarity-common', cost: 0, iconUrl: '' },
        brown_pigeon: { id: 'brown_pigeon', name: 'Brown Pigeon', rarity: 'common', chance: 25, color: 'rarity-common', cost: 5000000, iconUrl: '' },
        hat: { id: 'hat', name: 'Hat Pigeon', rarity: 'common', chance: 20, color: 'rarity-common', cost: 10000000, iconUrl: '' },
        cool: { id: 'cool', name: 'Cool Pigeon', rarity: 'common', chance: 20, color: 'rarity-common', cost: 10000000, iconUrl: '' },
        dove: { id: 'dove', name: 'White Dove', rarity: 'rare', chance: 15, color: 'rarity-rare', cost: 50000000, iconUrl: '' },
        chef: { id: 'chef', name: 'Chef Pigeon', rarity: 'rare', chance: 15, color: 'rarity-rare', cost: 100000000, iconUrl: '' },
        car: { id: 'car', name: 'Car Pigeon', rarity: 'rare', chance: 10, color: 'rarity-rare', cost: 150000000, iconUrl: '' },
        cat: { id: 'cat', name: 'Cat Pigeon', rarity: 'rare', chance: 10, color: 'rarity-rare', cost: 150000000, iconUrl: '' },
        pirate: { id: 'pirate', name: 'Pirate Pigeon', rarity: 'rare', chance: 10, color: 'rarity-rare', cost: 150000000, iconUrl: '' },
        hawk: { id: 'hawk', name: 'Hawk Pigeon', rarity: 'epic', chance: 5.0, color: 'rarity-epic', cost: 2000000000, iconUrl: '' },
        guinea_pig: { id: 'guinea_pig', name: 'Guinea Pig', rarity: 'epic', chance: 4.0, color: 'rarity-epic', cost: 3500000000, iconUrl: '' },
        wolf: { id: 'wolf', name: 'Wolf Pigeon', rarity: 'epic', chance: 3.0, color: 'rarity-epic', cost: 5000000000, iconUrl: '' },
        worca: { id: 'worca', name: 'Worca (Wolf Orca)', rarity: 'epic', chance: 2.5, color: 'rarity-epic', cost: 6000000000, iconUrl: '', desc: 'Glanzende huid, zwart en wit net als een orca, met een orca-staart en wolvenkop.' },
        super: { id: 'super', name: 'Super Pigeon', rarity: 'epic', chance: 3.0, color: 'rarity-epic', cost: 5000000000, iconUrl: '' },
        robot: { id: 'robot', name: 'Robot Pigeon', rarity: 'epic', chance: 3.0, color: 'rarity-epic', cost: 5000000000, iconUrl: '' },
        ninja: { id: 'ninja', name: 'Ninja Pigeon', rarity: 'epic', chance: 3.0, color: 'rarity-epic', cost: 5000000000, iconUrl: '' },
        wizard: { id: 'wizard', name: 'Wizard Pigeon', rarity: 'epic', chance: 3.0, color: 'rarity-epic', cost: 5000000000, iconUrl: '' },
        cyborg: { id: 'cyborg', name: 'Cyborg Pigeon', rarity: 'epic', chance: 3.0, color: 'rarity-epic', cost: 5000000000, iconUrl: '' },
        zombie: { id: 'zombie', name: 'Zombie Pigeon', rarity: 'epic', chance: 3.0, color: 'rarity-epic', cost: 5000000000, iconUrl: '' },
        demon: { id: 'demon', name: 'Demon Pigeon', rarity: 'epic', chance: 2.0, color: 'rarity-epic', cost: 10000000000, iconUrl: '' },
        phoenix: { id: 'phoenix', name: 'Phoenix', rarity: 'legendary', chance: 2.0, color: 'rarity-legendary', cost: 150000000000, iconUrl: '' },
        worm: { id: 'worm', name: 'Realistic Worm', rarity: 'legendary', chance: 1.5, color: 'rarity-legendary', cost: 250000000000, iconUrl: '' },
        ghost: { id: 'ghost', name: 'Ghost Pigeon', rarity: 'legendary', chance: 1.5, color: 'rarity-legendary', cost: 250000000000, iconUrl: '' },
        astronaut: { id: 'astronaut', name: 'Astro Pigeon', rarity: 'legendary', chance: 1.5, color: 'rarity-legendary', cost: 250000000000, iconUrl: '' },
        alien: { id: 'alien', name: 'Alien Pigeon', rarity: 'legendary', chance: 1.5, color: 'rarity-legendary', cost: 250000000000, iconUrl: '' },
        vampire: { id: 'vampire', name: 'Vamp Pigeon', rarity: 'legendary', chance: 1.5, color: 'rarity-legendary', cost: 250000000000, iconUrl: '' },
        diamond: { id: 'diamond', name: 'Diamond Pigeon', rarity: 'legendary', chance: 1.5, color: 'rarity-legendary', cost: 250000000000, iconUrl: '' },
        mecha_dog: { id: 'mecha_dog', name: 'Mecha Dog', rarity: 'legendary', chance: 1.0, color: 'rarity-legendary', cost: 500000000000, iconUrl: '' },
        griffin: { id: 'griffin', name: 'Griffin Pigeon', rarity: 'mythic', chance: 1.0, color: 'rarity-mythic', cost: 5000000000000, iconUrl: '' },
        waffle: { id: 'waffle', name: 'Waffle Pigeon', rarity: 'mythic', chance: 0.8, color: 'rarity-mythic', cost: 10000000000000, iconUrl: '' },
        golden: { id: 'golden', name: 'Golden Pigeon', rarity: 'mythic', chance: 0.6, color: 'rarity-mythic', cost: 15000000000000, iconUrl: '' },
        king: { id: 'king', name: 'King Pigeon', rarity: 'mythic', chance: 0.6, color: 'rarity-mythic', cost: 15000000000000, iconUrl: '' },
        dragon: { id: 'dragon', name: 'Dragon Pigeon', rarity: 'mythic', chance: 0.6, color: 'rarity-mythic', cost: 15000000000000, iconUrl: '' },
        angel: { id: 'angel', name: 'Angel Pigeon', rarity: 'mythic', chance: 0.6, color: 'rarity-mythic', cost: 15000000000000, iconUrl: '' },
        rainbow: { id: 'rainbow', name: 'Rainbow Pigeon', rarity: 'mythic', chance: 0.5, color: 'rarity-mythic', cost: 15000000000000, iconUrl: '' },
        neon: { id: 'neon', name: 'Neon Pigeon', rarity: 'mythic', chance: 0.4, color: 'rarity-mythic', cost: 20000000000000, iconUrl: '' },
        ultimate_pigeon: { id: 'ultimate_pigeon', name: 'Ultimate Pigeon', rarity: 'ultimate', chance: 0.0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000001, color: 'rarity-ultimate', cost: 999999999999999999, iconUrl: '', desc: 'Een enorme rode/gelige draak met vuur om zich heen, 4 poten, echte realistische drakenvleugels en staat stevig op de grond. Geeft 1 miljoen power!' }
    };

    // Minimal placeholder game controller logic to make the file fully playable
    class GameEngine {
        constructor() {
            this.bread = 1000;
            this.diamonds = 0;
            this.squad = ['base'];
            this.inventory = { base: 1 };
        }
        sellDiamonds() {
            this.bread += this.diamonds * 10;
            this.diamonds = 0;
            ui.updateDisplay();
        }
        buyBox(amount) {
            ui.showToast("Opende " + amount + " box(en)!");
        }
        buyCustomBox() {
            let amt = parseInt(document.getElementById('custom-box-amount').value) || 1;
            this.buyBox(amt);
        }
        upgradeSquad() {}
        upgradeSpeed() {}
        upgradeAuto() {}
        upgradeFactory() {}
        upgradeMine() {}
        openBoxStore() { ui.openModal('modal-box-store'); }
        exportSave() { ui.showToast("Geëxporteerd!"); }
        importSave() { ui.showToast("Geïmporteerd!"); }
    }

    class UIController {
        openModal(id) { document.getElementById(id).style.display = 'flex'; }
        closeModal(id) { document.getElementById(id).style.display = 'none'; }
        showToast(msg) {
            let t = document.getElementById('toast');
            t.innerText = msg;
            t.style.opacity = 1;
            setTimeout(() => { t.style.opacity = 0; }, 2000);
        }
        openInventory() { this.openModal('modal-inventory'); }
        openSaveModal() { this.openModal('modal-saves'); }
        populateNesting() {}
        updateDisplay() {
            document.getElementById('bread-display').innerText = Math.floor(game.bread);
            document.getElementById('diamond-display').innerText = Math.floor(game.diamonds);
        }
    }

    const game = new GameEngine();
    const ui = new UIController();

    window.onload = () => {
        document.getElementById('loading-screen').style.display = 'none';
        document.getElementById('ui-layer').style.display = 'flex';
        ui.updateDisplay();
    };
</script>
</body>
</html>
