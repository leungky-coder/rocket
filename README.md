import React, { useState, useEffect, useRef } from 'react';
import { Rocket, Wind, Droplets, Scale, Scissors, RotateCcw, Play, QrCode, X } from 'lucide-react';

export default function App() {
  // --- 狀態管理 ---
  const [pressure, setPressure] = useState(60); // 水壓 (psi)
  const [angle, setAngle] = useState(45); // 發射角度 (度)
  const [waterVolume, setWaterVolume] = useState(33); // 水量 (%)
  const [weight, setWeight] = useState(100); // 機身重量 (克)
  const [finShape, setFinShape] = useState('三角形'); // 尾翼形狀
  
  const [status, setStatus] = useState('idle'); // 'idle', 'flying', 'finished'
  const [results, setResults] = useState({ distance: 0, maxHeight: 0 });
  const [showQR, setShowQR] = useState(false); // 控制 QR Code 彈出視窗

  // Canvas 參考與物理狀態
  const canvasRef = useRef(null);
  const animationRef = useRef(null);
  const physicsRef = useRef({
    x: 0, y: 0, vx: 0, vy: 0, path: [], isFlying: false, totalMass: 0, cd: 0
  });

  // --- 物理與尾翼參數 ---
  const finData = {
    '無': { cd: 0.8, label: '無 (不穩定，阻力極大)' },
    '矩形': { cd: 0.4, label: '矩形 (中等阻力)' },
    '三角形': { cd: 0.2, label: '三角形 (低阻力，穩定)' },
    '後掠翼': { cd: 0.1, label: '後掠翼 (極低阻力，極穩定)' }
  };

  // --- 繪製函數 ---
  const drawScene = (ctx, width, height, state) => {
    // 1. 繪製背景 (天空與草地)
    const skyGradient = ctx.createLinearGradient(0, 0, 0, height);
    skyGradient.addColorStop(0, '#87CEEB'); // 天藍色
    skyGradient.addColorStop(1, '#E0F6FF');
    ctx.fillStyle = skyGradient;
    ctx.fillRect(0, 0, width, height);

    ctx.fillStyle = '#4CAF50'; // 草地綠
    const groundY = height - 40;
    ctx.fillRect(0, groundY, width, 40);

    // 2. 比例尺 (網格)
    ctx.strokeStyle = 'rgba(255,255,255,0.5)';
    ctx.lineWidth = 1;
    ctx.beginPath();
    for (let i = 0; i < width; i += 100) {
      ctx.moveTo(i, 0);
      ctx.lineTo(i, groundY);
    }
    for (let j = groundY; j > 0; j -= 50) {
      ctx.moveTo(0, j);
      ctx.lineTo(width, j);
    }
    ctx.stroke();

    // 距離標記
    ctx.fillStyle = '#333';
    ctx.font = '12px Arial';
    for (let i = 100; i < width; i += 100) {
      ctx.fillText(`${i}m`, i + 2, groundY + 15);
    }

    // 3. 繪製軌跡
    if (state.path.length > 0) {
      ctx.strokeStyle = 'rgba(255, 69, 0, 0.8)'; // 橘紅色軌跡
      ctx.lineWidth = 2;
      ctx.setLineDash([5, 5]);
      ctx.beginPath();
      ctx.moveTo(0, groundY);
      state.path.forEach(p => {
        ctx.lineTo(p.x, groundY - p.y);
      });
      ctx.stroke();
      ctx.setLineDash([]); // 恢復實線
    }

    // 4. 繪製發射台
    ctx.fillStyle = '#555';
    ctx.fillRect(-10, groundY - 20, 20, 20);

    // 5. 繪製水火箭
    const rx = state.x;
    const ry = groundY - state.y;
    const rotation = state.isFlying ? Math.atan2(-state.vy, state.vx) : -angle * (Math.PI / 180);

    ctx.save();
    ctx.translate(rx, ry);
    ctx.rotate(rotation);

    // 火箭主體
    ctx.fillStyle = '#FFF';
    ctx.strokeStyle = '#333';
    ctx.lineWidth = 1;
    ctx.beginPath();
    ctx.moveTo(15, 0); // 鼻錐
    ctx.lineTo(5, -4);
    ctx.lineTo(-10, -4);
    ctx.lineTo(-10, 4);
    ctx.lineTo(5, 4);
    ctx.closePath();
    ctx.fill();
    ctx.stroke();

    // 畫尾翼
    ctx.fillStyle = '#FF5722';
    if (finShape === '矩形') {
      ctx.fillRect(-10, -8, 8, 4);
      ctx.fillRect(-10, 4, 8, 4);
    } else if (finShape === '三角形') {
      ctx.beginPath(); ctx.moveTo(-2, -4); ctx.lineTo(-10, -10); ctx.lineTo(-10, -4); ctx.fill();
      ctx.beginPath(); ctx.moveTo(-2, 4); ctx.lineTo(-10, 10); ctx.lineTo(-10, 4); ctx.fill();
    } else if (finShape === '後掠翼') {
      ctx.beginPath(); ctx.moveTo(2, -4); ctx.lineTo(-8, -12); ctx.lineTo(-12, -4); ctx.fill();
      ctx.beginPath(); ctx.moveTo(2, 4); ctx.lineTo(-8, 12); ctx.lineTo(-12, 4); ctx.fill();
    }

    // 火箭噴射火焰 (如果在加速階段)
    if (state.isFlying && state.y < 50 && state.vy > 0) {
      ctx.fillStyle = '#FFD700';
      ctx.beginPath();
      ctx.moveTo(-10, 0);
      ctx.lineTo(-25, -3);
      ctx.lineTo(-20, 0);
      ctx.lineTo(-25, 3);
      ctx.closePath();
      ctx.fill();
    }

    ctx.restore();
  };

  // --- 物理引擎與迴圈 ---
  const startSimulation = () => {
    setStatus('flying');
    
    const waterMass = waterVolume * 10; 
    const totalMass = weight + waterMass;
    
    const airVolume = 100 - waterVolume;
    const energy = pressure * waterVolume * airVolume;
    
    const baseV0 = waterVolume === 0 ? (pressure * 0.1) : Math.sqrt(energy / totalMass) * 4.5;
    
    const rad = angle * (Math.PI / 180);
    
    physicsRef.current = {
      x: 0,
      y: 0,
      vx: baseV0 * Math.cos(rad),
      vy: baseV0 * Math.sin(rad),
      path: [{x: 0, y: 0}],
      isFlying: true,
      totalMass: totalMass,
      cd: finData[finShape].cd,
      maxHeight: 0
    };

    if (animationRef.current) cancelAnimationFrame(animationRef.current);
    animationLoop();
  };

  const animationLoop = () => {
    const state = physicsRef.current;
    if (!state.isFlying) return;

    const dt = 0.05; 
    const g = 9.81; 

    const v = Math.sqrt(state.vx ** 2 + state.vy ** 2);
    
    const flyingMass = weight; 
    const dragForce = 0.02 * state.cd * v * v; 
    const ax_drag = -dragForce * (state.vx / v) / flyingMass;
    const ay_drag = -dragForce * (state.vy / v) / flyingMass;

    state.vx += ax_drag * dt;
    state.vy += (-g + ay_drag) * dt;
    state.x += state.vx * dt * 5; 
    state.y += state.vy * dt * 5;

    if (state.y > state.maxHeight) state.maxHeight = state.y;

    if (Math.random() < 0.3) {
        state.path.push({ x: state.x, y: state.y });
    }

    if (state.y <= 0) {
      state.y = 0;
      state.isFlying = false;
      setStatus('finished');
      setResults({
        distance: Math.max(0, state.x).toFixed(1),
        maxHeight: state.maxHeight.toFixed(1)
      });
    }

    const canvas = canvasRef.current;
    if (canvas) {
      const ctx = canvas.getContext('2d');
      drawScene(ctx, canvas.width, canvas.height, state);
    }

    if (state.isFlying) {
      animationRef.current = requestAnimationFrame(animationLoop);
    }
  };

  const resetSimulation = () => {
    setStatus('idle');
    setResults({ distance: 0, maxHeight: 0 });
    physicsRef.current = { x: 0, y: 0, vx: 0, vy: 0, path: [], isFlying: false, totalMass: 0, cd: 0 };
    const canvas = canvasRef.current;
    if (canvas) {
      const ctx = canvas.getContext('2d');
      drawScene(ctx, canvas.width, canvas.height, physicsRef.current);
    }
  };

  useEffect(() => {
    resetSimulation();
  }, [angle, finShape]); 

  // 取得當前網址用於生成 QR Code
  const currentUrl = typeof window !== 'undefined' ? window.location.href : '';

  return (
    <div className="min-h-screen bg-gray-50 text-gray-800 font-sans p-4 md:p-8 relative">
      <div className="max-w-6xl mx-auto space-y-6">
        
        {/* 標題與分享區塊 */}
        <header className="bg-blue-600 text-white p-6 rounded-2xl shadow-lg flex flex-col md:flex-row items-start md:items-center justify-between gap-4">
          <div>
            <h1 className="text-3xl font-bold flex items-center gap-2">
              <Rocket className="w-8 h-8" />
              水火箭發射模擬器
            </h1>
            <p className="text-blue-100 mt-2">調整參數，發射你的專屬水火箭，並學習背後的科學原理！</p>
          </div>
          <button 
            onClick={() => setShowQR(true)}
            className="bg-white/20 hover:bg-white/30 backdrop-blur-sm transition-colors text-white py-2 px-4 rounded-xl flex items-center gap-2 font-semibold shadow-sm border border-white/30"
          >
            <QrCode className="w-5 h-5" />
            分享給朋友
          </button>
        </header>

        <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
          
          {/* 控制台 (左側) */}
          <div className="bg-white p-6 rounded-2xl shadow-md lg:col-span-1 space-y-6 border border-gray-100">
            <h2 className="text-xl font-bold border-b pb-2 mb-4">發射控制台</h2>

            {/* 水壓 */}
            <div className="space-y-2">
              <label className="flex items-center justify-between text-sm font-semibold">
                <span className="flex items-center gap-1"><Wind className="w-4 h-4 text-blue-500"/> 水壓 (Pressure)</span>
                <span className="text-blue-600">{pressure} psi</span>
              </label>
              <input type="range" min="20" max="100" value={pressure} onChange={(e) => setPressure(Number(e.target.value))} disabled={status === 'flying'}
                className="w-full h-2 bg-gray-200 rounded-lg appearance-none cursor-pointer accent-blue-600" />
            </div>

            {/* 發射角度 */}
            <div className="space-y-2">
              <label className="flex items-center justify-between text-sm font-semibold">
                <span className="flex items-center gap-1"><RotateCcw className="w-4 h-4 text-orange-500"/> 發射角度 (Angle)</span>
                <span className="text-orange-600">{angle}°</span>
              </label>
              <input type="range" min="10" max="90" value={angle} onChange={(e) => setAngle(Number(e.target.value))} disabled={status === 'flying'}
                className="w-full h-2 bg-gray-200 rounded-lg appearance-none cursor-pointer accent-orange-600" />
            </div>

            {/* 水量 */}
            <div className="space-y-2">
              <label className="flex items-center justify-between text-sm font-semibold">
                <span className="flex items-center gap-1"><Droplets className="w-4 h-4 text-cyan-500"/> 水量 (Water Volume)</span>
                <span className="text-cyan-600">{waterVolume}%</span>
              </label>
              <input type="range" min="0" max="100" value={waterVolume} onChange={(e) => setWaterVolume(Number(e.target.value))} disabled={status === 'flying'}
                className="w-full h-2 bg-gray-200 rounded-lg appearance-none cursor-pointer accent-cyan-600" />
            </div>

            {/* 機身重量 */}
            <div className="space-y-2">
              <label className="flex items-center justify-between text-sm font-semibold">
                <span className="flex items-center gap-1"><Scale className="w-4 h-4 text-purple-500"/> 機身重量 (Empty Weight)</span>
                <span className="text-purple-600">{weight} g</span>
              </label>
              <input type="range" min="30" max="250" value={weight} onChange={(e) => setWeight(Number(e.target.value))} disabled={status === 'flying'}
                className="w-full h-2 bg-gray-200 rounded-lg appearance-none cursor-pointer accent-purple-600" />
            </div>

            {/* 尾翼形狀 */}
            <div className="space-y-2">
              <label className="flex items-center gap-1 text-sm font-semibold mb-2">
                <Scissors className="w-4 h-4 text-red-500"/> 尾翼形狀 (Fin Shape)
              </label>
              <select 
                value={finShape} 
                onChange={(e) => setFinShape(e.target.value)} 
                disabled={status === 'flying'}
                className="w-full p-2 border border-gray-300 rounded-lg bg-gray-50 focus:ring-2 focus:ring-blue-500 focus:outline-none"
              >
                {Object.keys(finData).map(shape => (
                  <option key={shape} value={shape}>{finData[shape].label}</option>
                ))}
              </select>
            </div>

            {/* 按鈕 */}
            <div className="pt-4 flex gap-3">
              {status !== 'flying' ? (
                <button onClick={startSimulation} className="flex-1 bg-green-500 hover:bg-green-600 text-white font-bold py-3 px-4 rounded-xl flex items-center justify-center gap-2 transition-colors shadow-lg">
                  <Play className="w-5 h-5"/> 發射！
                </button>
              ) : (
                <button disabled className="flex-1 bg-gray-400 text-white font-bold py-3 px-4 rounded-xl flex items-center justify-center gap-2 cursor-not-allowed">
                  飛行中...
                </button>
              )}
              <button onClick={resetSimulation} disabled={status === 'flying'} className="bg-gray-200 hover:bg-gray-300 text-gray-700 font-bold py-3 px-4 rounded-xl transition-colors disabled:opacity-50">
                重置
              </button>
            </div>
          </div>

          {/* 模擬視窗與結果 (右側) */}
          <div className="lg:col-span-2 flex flex-col gap-6">
            <div className="bg-white p-2 rounded-2xl shadow-md border border-gray-100 overflow-hidden relative">
              {/* Canvas 容器，保持比例 */}
              <div className="w-full aspect-video bg-blue-50 rounded-xl overflow-hidden">
                <canvas 
                  ref={canvasRef} 
                  width={800} 
                  height={450} 
                  className="w-full h-full object-contain"
                />
              </div>
            </div>

            {/* 飛行數據 */}
            <div className="grid grid-cols-2 gap-4">
              <div className="bg-white p-4 rounded-2xl shadow-md border border-gray-100 flex flex-col items-center justify-center">
                <span className="text-gray-500 text-sm font-semibold mb-1">飛行距離 (Distance)</span>
                <span className="text-3xl font-bold text-blue-600">{results.distance} <span className="text-base text-gray-500 font-normal">m</span></span>
              </div>
              <div className="bg-white p-4 rounded-2xl shadow-md border border-gray-100 flex flex-col items-center justify-center">
                <span className="text-gray-500 text-sm font-semibold mb-1">最高高度 (Max Height)</span>
                <span className="text-3xl font-bold text-orange-500">{results.maxHeight} <span className="text-base text-gray-500 font-normal">m</span></span>
              </div>
            </div>
          </div>
        </div>

        {/* 科學原理區塊 */}
        <div className="bg-white p-6 rounded-2xl shadow-md border border-gray-100 mt-8">
          <h2 className="text-2xl font-bold mb-6 flex items-center gap-2">
            <span className="bg-blue-100 text-blue-600 p-2 rounded-lg">🔬</span> 
            科學原理分析
          </h2>
          
          <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            
            {/* 水壓 */}
            <div className="bg-blue-50 p-5 rounded-xl border border-blue-100">
              <h3 className="font-bold text-blue-800 text-lg mb-2 flex items-center gap-2">
                <Wind className="w-5 h-5"/> 水壓的影響
              </h3>
              <p className="text-gray-700 text-sm leading-relaxed">
                水壓代表瓶內空氣被壓縮的程度。<b>壓力越大，儲存的位能越多</b>。當噴嘴打開時，高壓空氣會以更大的力量將水向下推擠，根據牛頓第三運動定律（作用力與反作用力），水火箭將獲得更大的向上推力。
              </p>
            </div>

            {/* 角度 */}
            <div className="bg-orange-50 p-5 rounded-xl border border-orange-100">
              <h3 className="font-bold text-orange-800 text-lg mb-2 flex items-center gap-2">
                <RotateCcw className="w-5 h-5"/> 發射角度的影響
              </h3>
              <p className="text-gray-700 text-sm leading-relaxed">
                在真空環境中，45度角能拋射最遠。但在現實有<b>空氣阻力</b>的情況下，最佳角度通常略低於45度（約35-40度）。角度過高會飛很高但距離短；角度過低則會過早墜地。
              </p>
            </div>

            {/* 水量 */}
            <div className="bg-cyan-50 p-5 rounded-xl border border-cyan-100">
              <h3 className="font-bold text-cyan-800 text-lg mb-2 flex items-center gap-2">
                <Droplets className="w-5 h-5"/> 水量的影響
              </h3>
              <p className="text-gray-700 text-sm leading-relaxed">
                水是反作用力的質量來源。若沒有水（0%），空氣極快噴出但質量太輕，動量極小；若水太多（&gt;70%），火箭會因為太重而飛不高。<b>最佳水量通常在瓶子容積的 30% 到 40% 之間</b>。
              </p>
            </div>

            {/* 重量 */}
            <div className="bg-purple-50 p-5 rounded-xl border border-purple-100">
              <h3 className="font-bold text-purple-800 text-lg mb-2 flex items-center gap-2">
                <Scale className="w-5 h-5"/> 機身重量的影響
              </h3>
              <p className="text-gray-700 text-sm leading-relaxed">
                過重的機身需要極大的推力才能升空，導致初始速度慢；但過輕的機身（慣性小）在升空後，速度很容易被空氣阻力抵銷而迅速減速。因此，需要找到<b>慣性與起飛重量的完美平衡</b>。
              </p>
            </div>

            {/* 尾翼 */}
            <div className="bg-red-50 p-5 rounded-xl border border-red-100 md:col-span-2 lg:col-span-2">
              <h3 className="font-bold text-red-800 text-lg mb-2 flex items-center gap-2">
                <Scissors className="w-5 h-5"/> 尾翼形狀的影響 (空氣動力學)
              </h3>
              <p className="text-gray-700 text-sm leading-relaxed">
                尾翼的作用是將火箭的<b>壓力中心 (Center of Pressure)</b> 移到重心 (Center of Gravity) 之後，確保飛行時箭頭朝前，不會在空中翻滾。
                <br/><br/>
                • <b>無尾翼：</b>火箭會在空中翻滾，產生極大空氣阻力，飛行距離極短。<br/>
                • <b>矩形尾翼：</b>提供基本的穩定性，但前緣面積較大，產生中等阻力。<br/>
                • <b>三角形 / 後掠翼：</b>採用流線型設計，能有效切割空氣，提供極佳穩定性的同時<b>將空氣阻力降到最低</b>，是飛得最遠的設計。
              </p>
            </div>

          </div>
        </div>

      </div>

      {/* QR Code 彈出視窗 */}
      {showQR && (
        <div className="fixed inset-0 bg-black/60 backdrop-blur-sm flex items-center justify-center z-50 p-4 animate-in fade-in duration-200">
          <div className="bg-white rounded-3xl p-8 max-w-sm w-full relative flex flex-col items-center shadow-2xl">
            <button 
              onClick={() => setShowQR(false)}
              className="absolute top-4 right-4 text-gray-400 hover:text-gray-700 bg-gray-100 hover:bg-gray-200 p-2 rounded-full transition-colors"
            >
              <X className="w-5 h-5" />
            </button>
            
            <div className="bg-blue-100 p-3 rounded-full mb-4 text-blue-600">
              <QrCode className="w-8 h-8" />
            </div>
            
            <h3 className="text-2xl font-bold text-gray-800 mb-2 text-center">掃描分享</h3>
            <p className="text-sm text-gray-500 mb-6 text-center">
              使用手機相機掃描下方的 QR Code，<br/>即可在其他裝置上開啟這個模擬器！
            </p>
            
            <div className="bg-white p-3 rounded-xl shadow-inner border-2 border-gray-100 mb-6">
              {/* 利用第三方 API 動態生成目前網址的 QR Code */}
              <img 
                src={`https://api.qrserver.com/v1/create-qr-code/?size=200x200&data=${encodeURIComponent(currentUrl)}`} 
                alt="分享用的 QR Code"
                className="w-48 h-48"
              />
            </div>
            
            <div className="w-full space-y-2">
              <label className="text-xs font-semibold text-gray-500 ml-1">或者複製以下連結：</label>
              <input 
                type="text" 
                readOnly 
                value={currentUrl}
                className="w-full p-3 text-sm text-gray-600 bg-gray-50 rounded-xl border border-gray-200 outline-none focus:ring-2 focus:ring-blue-500 cursor-text"
                onClick={(e) => e.target.select()}
              />
            </div>
          </div>
        </div>
      )}
    </div>
  );
}
