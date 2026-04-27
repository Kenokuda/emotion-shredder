<script>
  let text = '';
  let state = 'idle'; // 'idle' | 'animating' | 'cleared'

  // CSS variables for animation variety
  let tossDir = 300;
  let tossRot = 45;
  let skewDir = 1;

  function playCrumpleSound() {
    const AudioContext = window.AudioContext || window.webkitAudioContext;
    if (!AudioContext) return;
    const ctx = new AudioContext();

    // 1. 紙をクシャクシャにする音（ノイズの連続バースト）
    for (let i = 0; i < 10; i++) {
      setTimeout(() => {
        const bufferSize = ctx.sampleRate * 0.08; // 80ms
        const buffer = ctx.createBuffer(1, bufferSize, ctx.sampleRate);
        const data = buffer.getChannelData(0);
        for (let j = 0; j < bufferSize; j++) {
          data[j] = Math.random() * 2 - 1; // ホワイトノイズ
        }
        
        const noise = ctx.createBufferSource();
        noise.buffer = buffer;
        
        // 紙っぽい高めのカサカサ音にするためのフィルター
        const filter = ctx.createBiquadFilter();
        filter.type = 'bandpass';
        filter.frequency.value = 800 + Math.random() * 2000;
        
        const gainNode = ctx.createGain();
        noise.connect(filter);
        filter.connect(gainNode);
        gainNode.connect(ctx.destination);
        
        // アタックとリリース（エンベロープ）
        gainNode.gain.setValueAtTime(0, ctx.currentTime);
        gainNode.gain.linearRampToValueAtTime(0.6 + Math.random() * 0.4, ctx.currentTime + 0.01);
        gainNode.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 0.08);
        
        noise.start();
      }, i * 70 + Math.random() * 30);
    }

    // 2. 投げ捨てる時の「シュッ」という風切り音
    setTimeout(() => {
      const osc = ctx.createOscillator();
      const gainNode = ctx.createGain();
      
      osc.type = 'sine';
      osc.frequency.setValueAtTime(200, ctx.currentTime);
      osc.frequency.exponentialRampToValueAtTime(30, ctx.currentTime + 0.4); // ピッチダウン
      
      gainNode.gain.setValueAtTime(0, ctx.currentTime);
      gainNode.gain.linearRampToValueAtTime(0.4, ctx.currentTime + 0.05);
      gainNode.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 0.4);
      
      osc.connect(gainNode);
      gainNode.connect(ctx.destination);
      osc.start();
      osc.stop(ctx.currentTime + 0.5);
    }, 700);
  }

  function playSuccessSound() {
    const AudioContext = window.AudioContext || window.webkitAudioContext;
    if (!AudioContext) return;
    const ctx = new AudioContext();
    
    // スッキリした時のキラキラ音（簡単なチャイム）
    const osc1 = ctx.createOscillator();
    const osc2 = ctx.createOscillator();
    const gainNode = ctx.createGain();
    
    osc1.type = 'sine';
    osc1.frequency.setValueAtTime(880, ctx.currentTime); // A5
    osc1.frequency.exponentialRampToValueAtTime(1760, ctx.currentTime + 0.2); // A6
    
    osc2.type = 'triangle';
    osc2.frequency.setValueAtTime(1108.73, ctx.currentTime); // C#6
    
    gainNode.gain.setValueAtTime(0, ctx.currentTime);
    gainNode.gain.linearRampToValueAtTime(0.15, ctx.currentTime + 0.05);
    gainNode.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 0.8);
    
    osc1.connect(gainNode);
    osc2.connect(gainNode);
    gainNode.connect(ctx.destination);
    
    osc1.start();
    osc2.start();
    osc1.stop(ctx.currentTime + 1);
    osc2.stop(ctx.currentTime + 1);
  }

  function handleClear() {
    if (!text.trim() || state !== 'idle') return;
    
    // ランダムなアニメーション用の値を生成
    tossDir = (Math.random() * 400) - 200; // -200px から 200px
    tossRot = (Math.random() * 360) - 180; // -180度 から 180度
    skewDir = Math.random() > 0.5 ? 1 : -1; // ひねる方向（右か左か）

    state = 'animating';
    
    // クシャクシャ音の再生
    playCrumpleSound();
    
    // メモリからデータを消去し、フィードバック画面へ遷移
    setTimeout(() => {
      text = '';
      state = 'cleared';
      
      // 成功音の再生
      playSuccessSound();
      
      // 少し待ってから元の状態に戻る
      setTimeout(() => {
        state = 'idle';
      }, 2500);
    }, 1200); // アニメーション時間(1.2秒)に合わせる
  }
</script>

<main class="container">
  <div class="content-wrapper">
    {#if state === 'cleared'}
      <div class="feedback fade-in">
        <div class="feedback-icon">✨</div>
        <h2 class="feedback-title">スッキリ！</h2>
        <p class="feedback-text">空っぽになりました。</p>
      </div>
    {:else}
      <div 
        class="paper-wrapper {state === 'animating' ? 'crumpling' : ''}"
        style={state === 'animating' ? `--toss-dir: ${tossDir}px; --toss-rot: ${tossRot}deg; --skew-dir: ${skewDir};` : ''}
      >
        <textarea
          bind:value={text}
          placeholder="ここに、捨てたい嫌な感情や出来事を思いのままに書き出してください..."
          disabled={state === 'animating'}
        ></textarea>
      </div>
    {/if}
  </div>

  <div class="controls-wrapper">
    <button 
      class="delete-btn {text.trim().length === 0 ? 'empty' : ''}" 
      on:click={handleClear}
      disabled={state !== 'idle' || text.trim().length === 0}
    >
      <svg xmlns="http://www.w3.org/2000/svg" width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
        <path d="M3 6h18"/>
        <path d="M19 6v14c0 1-1 2-2 2H7c-1 0-2-1-2-2V6"/>
        <path d="M8 6V4c0-1 1-2 2-2h4c1 0 2 1 2 2v2"/>
        <line x1="10" x2="10" y1="11" y2="17"/>
        <line x1="14" x2="14" y1="11" y2="17"/>
      </svg>
      <span>すべて捨ててスッキリする</span>
    </button>
  </div>
</main>

<style>
  :global(body) {
    background-color: #121212;
    color: #e5e5e5;
    margin: 0;
    padding: 0;
    font-family: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100dvh;
    overflow: hidden; /* アニメーション中にはみ出さないように */
  }

  .container {
    width: 100%;
    max-width: 600px;
    min-height: 100dvh;
    display: flex;
    flex-direction: column;
    padding: 2rem 1.5rem;
    box-sizing: border-box;
    margin: 0 auto;
  }

  .content-wrapper {
    flex-grow: 1;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    position: relative;
    width: 100%;
    margin-bottom: 2rem;
  }

  .paper-wrapper {
    width: 100%;
    height: 50vh;
    min-height: 300px;
    transform-origin: center center;
    transition: all 0.3s ease;
  }

  textarea {
    width: 100%;
    height: 100%;
    background-color: #fdfbf7;
    color: #2d3748;
    border: none;
    border-radius: 16px;
    padding: 1.5rem;
    font-size: 1.125rem;
    line-height: 1.6;
    resize: none;
    box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
    outline: none;
    transition: box-shadow 0.3s ease, border-radius 0.3s ease;
  }

  textarea::placeholder {
    color: #a0aec0;
  }

  textarea:focus {
    box-shadow: 0 0 0 3px rgba(239, 68, 68, 0.3), 0 10px 25px rgba(0, 0, 0, 0.2);
  }

  .controls-wrapper {
    width: 100%;
    padding-bottom: 2rem;
  }

  .delete-btn {
    width: 100%;
    background-color: #e63946;
    color: #ffffff;
    border: none;
    border-radius: 20px;
    padding: 1.25rem 1rem;
    font-size: 1.25rem;
    font-weight: 700;
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 0.75rem;
    cursor: pointer;
    box-shadow: 0 8px 20px rgba(230, 57, 70, 0.4);
    transition: all 0.2s cubic-bezier(0.175, 0.885, 0.32, 1.275);
    user-select: none;
    -webkit-tap-highlight-color: transparent;
  }

  .delete-btn:hover:not(:disabled) {
    transform: translateY(-4px) scale(1.02);
    box-shadow: 0 12px 25px rgba(230, 57, 70, 0.5);
    background-color: #f03e4d;
  }

  .delete-btn:active:not(:disabled) {
    transform: translateY(2px) scale(0.98);
    box-shadow: 0 4px 10px rgba(230, 57, 70, 0.4);
  }

  .delete-btn.empty, .delete-btn:disabled {
    background-color: #3f3f46;
    color: #a1a1aa;
    box-shadow: none;
    cursor: not-allowed;
    transform: none;
  }

  /* ランダム性を取り入れたクシャクシャ＆投げ捨てアニメーション */
  .crumpling {
    animation: crumple-toss-random 1.2s cubic-bezier(0.25, 1, 0.5, 1) forwards;
    pointer-events: none;
  }

  @keyframes crumple-toss-random {
    0% {
      transform: scale(1) rotate(0deg) translateX(0);
      opacity: 1;
      filter: brightness(1) contrast(1);
    }
    15% {
      transform: scale(0.95) rotate(calc(-2deg * var(--skew-dir))) translateX(0);
      filter: brightness(0.9) contrast(1.1);
    }
    30% {
      transform: scale(0.8) rotate(calc(4deg * var(--skew-dir))) skewX(calc(2deg * var(--skew-dir))) translateX(0);
      filter: brightness(0.8) contrast(1.2);
    }
    50% {
      transform: scale(0.6) rotate(calc(-8deg * var(--skew-dir))) skewY(calc(-3deg * var(--skew-dir))) translateY(20px) translateX(calc(var(--toss-dir) * 0.1));
      filter: brightness(0.7) contrast(1.3);
    }
    70% {
      transform: scale(0.4) rotate(calc(15deg * var(--skew-dir))) translateY(60px) translateX(calc(var(--toss-dir) * 0.4));
      filter: brightness(0.5) contrast(1.5);
      opacity: 1;
    }
    100% {
      transform: scale(0.1) rotate(var(--toss-rot)) translateY(400px) translateX(var(--toss-dir));
      filter: brightness(0.3) contrast(2);
      opacity: 0;
    }
  }

  /* 成功時のフィードバック */
  .feedback {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    height: 50vh;
    min-height: 300px;
  }

  .feedback-icon {
    font-size: 4rem;
    margin-bottom: 1rem;
    animation: bounce 2s infinite ease-in-out;
  }

  .feedback-title {
    font-size: 2.5rem;
    font-weight: 800;
    color: #10b981;
    margin: 0 0 0.5rem 0;
    letter-spacing: 0.05em;
  }

  .feedback-text {
    font-size: 1.125rem;
    color: #a1a1aa;
    margin: 0;
  }

  .fade-in {
    animation: fadeInScale 0.6s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
  }

  @keyframes fadeInScale {
    0% {
      opacity: 0;
      transform: scale(0.8) translateY(20px);
    }
    100% {
      opacity: 1;
      transform: scale(1) translateY(0);
    }
  }

  @keyframes bounce {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-10px); }
  }

  @media (max-width: 480px) {
    .container {
      padding: 1.5rem 1rem;
    }
    .delete-btn {
      font-size: 1.1rem;
      padding: 1rem;
    }
    .paper-wrapper {
      height: 60vh;
    }
    textarea {
      font-size: 1rem;
      padding: 1.25rem;
    }
  }
</style>
