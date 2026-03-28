import { useState, useEffect, useRef, useCallback } from 'react';
import confetti from 'canvas-confetti';
import Paytable from './Paytable';
import { playSpinSound, playReelStopSound, playWinSound, playClickSound, toggleMute, isMuted } from '@/hooks/useSound';

// ─── Symbols ───
const symbols = [
  { id: 0, name: 'អប្សរា', value: 80, emoji: '💃' },
  { id: 1, name: 'នាគ', value: 60, emoji: '🐉' },
  { id: 2, name: 'ផ្កាឈូក', value: 50, emoji: '🌸' },
  { id: 3, name: 'អង្គរ', value: 100, emoji: '🏯' },
  { id: 4, name: 'ហនុមាន', value: 120, emoji: '🐒' },
  { id: 5, name: 'ក្បាច់', value: 20, emoji: '🔷' },
  { id: 6, name: 'JILI', value: 150, emoji: '🎰' },
];

const NUM_REELS = 5;
const NUM_ROWS = 3;
const SYMBOL_SIZE = 80;
const REEL_GAP = 6;

// ─── 8 Paylines (row indices per reel) ───
const PAYLINES = [
  [1, 1, 1, 1, 1], // middle
  [0, 0, 0, 0, 0], // top
  [2, 2, 2, 2, 2], // bottom
  [0, 1, 2, 1, 0], // V shape
  [2, 1, 0, 1, 2], // inverted V
  [0, 0, 1, 2, 2], // diagonal down
  [2, 2, 1, 0, 0], // diagonal up
  [1, 0, 1, 2, 1], // zigzag
];

const PAYLINE_COLORS = [
  '#fbbf24', '#ef4444', '#22c55e', '#3b82f6',
  '#a855f7', '#ec4899', '#14b8a6', '#f97316',
];

function calculateWins(grid: number[][], activeLines: number, betPerLine: number) {
  const wins: { line: number; count: number; symbol: number; payout: number }[] = [];
  let totalWin = 0;

  for (let l = 0; l < activeLines; l++) {
    const payline = PAYLINES[l];
    const firstSym = grid[0][payline[0]];
    let count = 1;

    for (let r = 1; r < NUM_REELS; r++) {
      if (grid[r][payline[r]] === firstSym) {
        count++;
      } else break;
    }

    if (count >= 3) {
      const multiplier = count === 3 ? 1 : count === 4 ? 3 : 8;
      const payout = symbols[firstSym].value * multiplier * betPerLine;
      totalWin += payout;
      wins.push({ line: l, count, symbol: firstSym, payout });
    }
  }

  return { totalWin, wins };
}

export default function ApsaraSlot() {
  const [coins, setCoins] = useState(2000);
  const [bet, setBet] = useState(10);
  const [lines, setLines] = useState(8);
  const [isSpinning, setIsSpinning] = useState(false);
  const [totalWin, setTotalWin] = useState(0);
  const [winningLines, setWinningLines] = useState<number[]>([]);
  const [autoplayLeft, setAutoplayLeft] = useState(0);
  const [muted, setMutedState] = useState(isMuted());
  const [grid, setGrid] = useState<number[][]>(() =>
    Array.from({ length: NUM_REELS }, () =>
      Array.from({ length: NUM_ROWS }, () => Math.floor(Math.random() * symbols.length))
    )
  );

  const canvasRef = useRef<HTMLCanvasElement>(null);
  const animationRef = useRef<number>(0);
  const reelStripRef = useRef<number[][]>([]);
  const spinRef = useRef<(() => void) | null>(null);

  const totalBet = bet * lines;

  // Generate a long random reel strip for each reel
  const generateReelStrip = () => {
    return Array.from({ length: NUM_REELS }, () =>
      Array.from({ length: 40 }, () => Math.floor(Math.random() * symbols.length))
    );
  };

  const canvasWidth = NUM_REELS * SYMBOL_SIZE + (NUM_REELS - 1) * REEL_GAP;
  const canvasHeight = NUM_ROWS * SYMBOL_SIZE;

  const drawStaticGrid = useCallback((currentGrid: number[][], highlightLines: number[] = []) => {
    const canvas = canvasRef.current;
    if (!canvas) return;
    const ctx = canvas.getContext('2d');
    if (!ctx) return;

    const dpr = window.devicePixelRatio || 1;
    canvas.width = canvasWidth * dpr;
    canvas.height = canvasHeight * dpr;
    ctx.scale(dpr, dpr);

    ctx.clearRect(0, 0, canvasWidth, canvasHeight);

    // Draw reel backgrounds
    for (let r = 0; r < NUM_REELS; r++) {
      const x = r * (SYMBOL_SIZE + REEL_GAP);
      ctx.fillStyle = 'hsla(30, 20%, 10%, 0.8)';
      ctx.beginPath();
      ctx.roundRect(x, 0, SYMBOL_SIZE, canvasHeight, 8);
      ctx.fill();

      for (let row = 0; row < NUM_ROWS; row++) {
        const sym = symbols[currentGrid[r][row]];
        const y = row * SYMBOL_SIZE;

        ctx.font = '42px system-ui';
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.fillText(sym.emoji, x + SYMBOL_SIZE / 2, y + SYMBOL_SIZE / 2 - 6);

        ctx.font = '11px "Kantumruy Pro", sans-serif';
        ctx.fillStyle = 'hsl(43, 96%, 56%)';
        ctx.fillText(sym.name, x + SYMBOL_SIZE / 2, y + SYMBOL_SIZE - 12);
        ctx.fillStyle = '#fff';
      }
    }

    // Draw winning paylines
    if (highlightLines.length > 0) {
      for (const lineIdx of highlightLines) {
        const payline = PAYLINES[lineIdx];
        ctx.strokeStyle = PAYLINE_COLORS[lineIdx];
        ctx.lineWidth = 3;
        ctx.shadowColor = PAYLINE_COLORS[lineIdx];
        ctx.shadowBlur = 10;
        ctx.beginPath();
        for (let r = 0; r < NUM_REELS; r++) {
          const x = r * (SYMBOL_SIZE + REEL_GAP) + SYMBOL_SIZE / 2;
          const y = payline[r] * SYMBOL_SIZE + SYMBOL_SIZE / 2;
          if (r === 0) ctx.moveTo(x, y);
          else ctx.lineTo(x, y);
        }
        ctx.stroke();
        ctx.shadowBlur = 0;
      }
    }
  }, [canvasWidth, canvasHeight]);

  const drawSpinningReels = useCallback((
    offsets: number[],
    speeds: number[],
    strips: number[][]
  ) => {
    const canvas = canvasRef.current;
    if (!canvas) return;
    const ctx = canvas.getContext('2d');
    if (!ctx) return;

    const dpr = window.devicePixelRatio || 1;
    canvas.width = canvasWidth * dpr;
    canvas.height = canvasHeight * dpr;
    ctx.scale(dpr, dpr);

    ctx.clearRect(0, 0, canvasWidth, canvasHeight);

    for (let r = 0; r < NUM_REELS; r++) {
      const x = r * (SYMBOL_SIZE + REEL_GAP);
      ctx.fillStyle = 'hsla(30, 20%, 10%, 0.8)';
      ctx.beginPath();
      ctx.roundRect(x, 0, SYMBOL_SIZE, canvasHeight, 8);
      ctx.fill();

      ctx.save();
      ctx.beginPath();
      ctx.roundRect(x, 0, SYMBOL_SIZE, canvasHeight, 8);
      ctx.clip();

      const offset = offsets[r];
      const speed = Math.abs(speeds[r]);
      const blurCopies = Math.min(5, Math.floor(speed / 12));
      const strip = strips[r];
      const stripLen = strip.length;

      for (let i = -1; i < NUM_ROWS + 2; i++) {
        const baseIndex = Math.floor(offset / SYMBOL_SIZE) + i;
        const symIdx = ((baseIndex % stripLen) + stripLen) % stripLen;
        const sym = symbols[strip[symIdx]];
        const yPos = i * SYMBOL_SIZE - (offset % SYMBOL_SIZE);

        for (let b = 0; b <= blurCopies; b++) {
          const blurY = yPos + b * 5;
          const alpha = 1 - (b * 0.18);
          ctx.globalAlpha = Math.max(0.2, alpha);

          ctx.font = '42px system-ui';
          ctx.textAlign = 'center';
          ctx.textBaseline = 'middle';
          ctx.fillStyle = '#ffffff';
          ctx.fillText(sym.emoji, x + SYMBOL_SIZE / 2, blurY + SYMBOL_SIZE / 2 - 6);

          if (blurCopies < 2) {
            ctx.font = '11px "Kantumruy Pro", sans-serif';
            ctx.fillStyle = 'hsl(43, 96%, 56%)';
            ctx.fillText(sym.name, x + SYMBOL_SIZE / 2, blurY + SYMBOL_SIZE - 12);
          }
        }
        ctx.globalAlpha = 1;
      }

      ctx.restore();
    }
  }, [canvasWidth, canvasHeight]);

  const spin = useCallback(() => {
    if (coins < totalBet || isSpinning) {
      if (coins < totalBet) setAutoplayLeft(0);
      return;
    }

    setIsSpinning(true);
    setTotalWin(0);
    setWinningLines([]);
    setCoins(prev => prev - totalBet);
    playSpinSound();

    // Generate final grid
    const newGrid = Array.from({ length: NUM_REELS }, () =>
      Array.from({ length: NUM_ROWS }, () => Math.floor(Math.random() * symbols.length))
    );

    // Build reel strips that end with the target symbols
    const strips = Array.from({ length: NUM_REELS }, (_, r) => {
      const strip = Array.from({ length: 30 }, () =>
        Math.floor(Math.random() * symbols.length)
      );
      // Append the final 3 rows at the end
      strip.push(...newGrid[r]);
      return strip;
    });
    reelStripRef.current = strips;

    const targetOffset = 30 * SYMBOL_SIZE; // land at index 30 (first of final 3)
    const offsets = Array(NUM_REELS).fill(0);
    const speeds = Array(NUM_REELS).fill(50);
    const stopped = Array(NUM_REELS).fill(false);
    const stopDelays = Array.from({ length: NUM_REELS }, (_, i) => 600 + i * 380);
    const startTime = Date.now();

    const animate = () => {
      const elapsed = Date.now() - startTime;
      let allStopped = true;

      for (let r = 0; r < NUM_REELS; r++) {
        if (stopped[r]) continue;

        if (elapsed < stopDelays[r]) {
          // Fast spin
          offsets[r] += speeds[r];
          speeds[r] = Math.max(18, speeds[r] * 0.995);
          allStopped = false;
        } else {
          // Decelerate toward target
          const remaining = targetOffset - offsets[r];
          if (remaining > 2) {
            offsets[r] += Math.max(2, remaining * 0.18);
            speeds[r] = Math.max(2, remaining * 0.18);
            allStopped = false;
          } else {
            offsets[r] = targetOffset;
            speeds[r] = 0;
            stopped[r] = true;
            playReelStopSound();
          }
        }
      }

      drawSpinningReels([...offsets], [...speeds], strips);

      if (!allStopped) {
        animationRef.current = requestAnimationFrame(animate);
      } else {
        // Done
        setGrid(newGrid);
        const { totalWin: tw, wins } = calculateWins(newGrid, lines, bet);
        const winLineIndices = wins.map(w => w.line);

        setTotalWin(tw);
        setWinningLines(winLineIndices);

        if (tw > 0) {
          setCoins(prev => prev + tw);
          playWinSound();
          confetti({
            particleCount: Math.min(200, tw),
            spread: 80,
            origin: { y: 0.6 },
            colors: ['#fbbf24', '#f59e0b', '#d97706', '#ef4444', '#ec4899'],
          });
        }

        setIsSpinning(false);
        drawStaticGrid(newGrid, winLineIndices);

        // Autoplay: schedule next spin
        setAutoplayLeft(prev => {
          if (prev > 0) {
            const next = prev - 1;
            if (next > 0) {
              setTimeout(() => {
                spinRef.current?.();
              }, tw > 0 ? 1500 : 600);
            }
            return next;
          }
          return 0;
        });
      }
    };

    animationRef.current = requestAnimationFrame(animate);
  }, [coins, totalBet, isSpinning, lines, bet, drawSpinningReels, drawStaticGrid]);

  // Keep spinRef in sync
  spinRef.current = spin;

  // Initial draw
  useEffect(() => {
    drawStaticGrid(grid);
    return () => {
      if (animationRef.current) cancelAnimationFrame(animationRef.current);
    };
  }, []);

  // Redraw on winning lines change (flash effect)
  useEffect(() => {
    if (!isSpinning && winningLines.length > 0) {
      let visible = true;
      const interval = setInterval(() => {
        visible = !visible;
        drawStaticGrid(grid, visible ? winningLines : []);
      }, 400);
      return () => clearInterval(interval);
    }
  }, [winningLines, isSpinning, grid, drawStaticGrid]);

  return (
    <div className="min-h-screen bg-background flex flex-col items-center justify-center px-3 py-6 select-none">
      {/* Title */}
      <div className="text-center mb-4">
        <h1 className="text-3xl font-bold text-primary tracking-wide">
          អប្សរា សំណាង
        </h1>
        <p className="text-muted-foreground text-xs mt-1">
          ល្បែងសម្រាប់កំសាន្តតែប៉ុណ្ណោះ
        </p>
      </div>

      {/* Balance & Mute */}
      <div className="flex gap-4 mb-3 text-sm items-center">
        <button
          onClick={() => { const m = toggleMute(); setMutedState(m); }}
          className="w-9 h-9 rounded-lg bg-card border border-border flex items-center justify-center text-lg hover:bg-secondary transition-colors"
          title={muted ? 'បើកសំឡេង' : 'បិទសំឡេង'}
        >
          {muted ? '🔇' : '🔊'}
        </button>
        <div className="bg-card border border-border rounded-lg px-4 py-2 flex items-center gap-2">
          <span className="text-muted-foreground">🪙</span>
          <span className="font-bold text-primary">{coins.toLocaleString()}</span>
        </div>
        <div className="bg-card border border-border rounded-lg px-4 py-2 flex items-center gap-2">
          <span className="text-muted-foreground">ភ្នាល់</span>
          <span className="font-bold text-accent-foreground">{totalBet}</span>
        </div>
      </div>

      {/* Canvas Reels */}
      <div
        className="rounded-xl border-2 border-primary/30 p-2 mb-3"
        style={{
          background: 'linear-gradient(180deg, hsl(30,20%,6%) 0%, hsl(30,15%,12%) 100%)',
          boxShadow: '0 0 30px hsla(43,96%,56%,0.15), inset 0 1px 0 hsla(43,96%,56%,0.1)',
        }}
      >
        <canvas
          ref={canvasRef}
          style={{ width: canvasWidth, height: canvasHeight }}
          className="block"
        />
      </div>

      {/* Bet Controls */}
      <div className="flex gap-3 mb-3">
        <div className="flex items-center gap-2 bg-card border border-border rounded-lg px-3 py-1.5">
          <span className="text-xs text-muted-foreground">ភ្នាល់/ជួរ</span>
          <button
            onClick={() => { playClickSound(); setBet(b => Math.max(1, b - 5)); }}
            disabled={isSpinning}
            className="w-7 h-7 rounded bg-secondary text-secondary-foreground font-bold text-sm hover:bg-secondary/80 disabled:opacity-40"
          >−</button>
          <span className="w-8 text-center font-bold text-primary text-sm">{bet}</span>
          <button
            onClick={() => { playClickSound(); setBet(b => Math.min(100, b + 5)); }}
            disabled={isSpinning}
            className="w-7 h-7 rounded bg-secondary text-secondary-foreground font-bold text-sm hover:bg-secondary/80 disabled:opacity-40"
          >+</button>
        </div>

        <div className="flex items-center gap-2 bg-card border border-border rounded-lg px-3 py-1.5">
          <span className="text-xs text-muted-foreground">ជួរ</span>
          <button
            onClick={() => { playClickSound(); setLines(l => Math.max(1, l - 1)); }}
            disabled={isSpinning}
            className="w-7 h-7 rounded bg-secondary text-secondary-foreground font-bold text-sm hover:bg-secondary/80 disabled:opacity-40"
          >−</button>
          <span className="w-8 text-center font-bold text-primary text-sm">{lines}</span>
          <button
            onClick={() => { playClickSound(); setLines(l => Math.min(8, l + 1)); }}
            disabled={isSpinning}
            className="w-7 h-7 rounded bg-secondary text-secondary-foreground font-bold text-sm hover:bg-secondary/80 disabled:opacity-40"
          >+</button>
        </div>
      </div>

      {/* Spin & Autoplay Buttons */}
      <div className="flex gap-3 mb-1 w-full max-w-xs">
        <button
          onClick={spin}
          disabled={isSpinning || coins < totalBet}
          className="flex-1 py-3 rounded-xl font-bold text-lg transition-all duration-200 disabled:opacity-40 disabled:cursor-not-allowed"
          style={{
            background: isSpinning
              ? 'hsl(30, 15%, 20%)'
              : 'linear-gradient(135deg, hsl(43,96%,50%), hsl(15,80%,50%))',
            color: isSpinning ? 'hsl(30,15%,50%)' : 'hsl(30,30%,8%)',
            boxShadow: isSpinning ? 'none' : '0 4px 20px hsla(43,96%,56%,0.4)',
          }}
        >
          {isSpinning ? '⏳' : 'វិល 🎰'}
        </button>

        {autoplayLeft > 0 ? (
          <button
            onClick={() => setAutoplayLeft(0)}
            className="px-4 py-3 rounded-xl font-bold text-sm transition-all"
            style={{
              background: 'hsl(0, 70%, 45%)',
              color: '#fff',
              boxShadow: '0 4px 15px hsla(0,70%,45%,0.4)',
            }}
          >
            ⏹ {autoplayLeft}
          </button>
        ) : (
          <div className="flex gap-1 flex-wrap justify-center">
            {[10, 30, 50, 100, 200, 400, 500, 999].map(n => (
              <button
                key={n}
                onClick={() => { setAutoplayLeft(n); setTimeout(() => spinRef.current?.(), 100); }}
                disabled={isSpinning || coins < totalBet}
                className="px-2 py-2 rounded-lg font-bold text-[10px] transition-all disabled:opacity-40"
                style={{
                  background: 'hsl(30, 15%, 18%)',
                  color: 'hsl(43, 96%, 56%)',
                  border: '1px solid hsl(43, 96%, 56%, 0.3)',
                }}
              >
                ▶{n}
              </button>
            ))}
          </div>
        )}
      </div>

      {/* Win Display */}
      {totalWin > 0 && !isSpinning && (
        <div
          className="mt-3 px-6 py-3 rounded-xl text-center font-bold text-lg animate-pulse"
          style={{
            background: 'linear-gradient(135deg, hsla(43,96%,56%,0.2), hsla(15,80%,50%,0.2))',
            border: '1px solid hsl(43,96%,56%)',
            color: 'hsl(43,96%,70%)',
          }}
        >
          🎉 ឈ្នះ {totalWin.toLocaleString()} កាក់!
        </div>
      )}

      {/* Insufficient balance */}
      {coins < totalBet && !isSpinning && (
        <p className="text-destructive text-xs mt-2">កាក់មិនគ្រប់គ្រាន់</p>
      )}

      {/* Footer */}
      <div className="mt-4 flex flex-col items-center gap-2">
        <Paytable />
        <p className="text-muted-foreground text-[10px] text-center">
          Telegram @NetadminVU9 • កំសាន្តតែប៉ុណ្ណោះ
        </p>
      </div>
    </div>
  );
}
