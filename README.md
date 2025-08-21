# calculadora
<!doctype html>
<html lang="pt-br">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Calculadora</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0; padding: 24px; font-family: system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif;
      background: #0f172a; color: #e5e7eb; display: grid; place-items: center; min-height: 100vh;
    }
    .calc {
      width: 320px; background: #111827; border-radius: 20px; padding: 16px; box-shadow: 0 20px 40px rgba(0,0,0,.4);
    }
    .screen {
      width: 100%; height: 72px; border: none; border-radius: 12px; padding: 12px 14px; margin-bottom: 12px;
      background: #0b1220; color: #e5e7eb; font-size: 28px; text-align: right;
    }
    .keys { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; }
    button {
      height: 56px; border: none; border-radius: 14px; font-size: 18px; cursor: pointer; background: #1f2937; color: #e5e7eb;
      transition: transform .05s ease, filter .15s ease;
    }
    button:active { transform: translateY(1px); }
    .op { background: #334155; }
    .eq { background: #4f46e5; color: white; grid-column: span 2; }
    .wide { grid-column: span 2; }
    .danger { background: #b91c1c; }
  </style>
</head>
<body>
  <div class="calc" role="application" aria-label="Calculadora">
    <input id="screen" class="screen" type="text" inputmode="decimal" aria-label="Visor" placeholder="0" readonly />
    <div class="keys">
      <button class="danger" data-action="clear" title="Limpar">C</button>
      <button class="op" data-action="del" title="Apagar">⌫</button>
      <button class="op" data-value="%" title="Resto">%</button>
      <button class="op" data-value="/" title="Dividir">÷</button>

      <button data-value="7">7</button>
      <button data-value="8">8</button>
      <button data-value="9">9</button>
      <button class="op" data-value="*" title="Multiplicar">×</button>

      <button data-value="4">4</button>
      <button data-value="5">5</button>
      <button data-value="6">6</button>
      <button class="op" data-value="-" title="Subtrair">−</button>

      <button data-value="1">1</button>
      <button data-value="2">2</button>
      <button data-value="3">3</button>
      <button class="op" data-value="+" title="Somar">+</button>

      <button class="wide" data-value="0">0</button>
      <button data-value="." title="Decimal">,</button>
      <button class="eq" data-action="equals" title="igual">=</button>
    </div>
  </div>

  <script>
    (function () {
      const screen = document.getElementById('screen');
      let expr = '';

      const render = () => { screen.value = expr || '0'; };

      const append = (val) => {
        if (val === '.') {
          // evita dois pontos decimais seguidos no mesmo número
          const parts = expr.split(/[\+\-\*\/%]/);
          const last = parts[parts.length - 1] || '';
          if (last.includes('.')) return;
          expr += '.';
        } else {
          expr += val;
        }
        render();
      };

      const calc = () => {
        if (!expr) return;
        try {
          // substitui possíveis vírgulas por ponto
          const safe = expr.replace(/,/g, '.');
          // evita eval inseguro: apenas números, operadores e ponto
          if (!/^[0-9+\-*/%. ()]*$/.test(safe)) return;
          let result = Function('return ' + safe)();
          if (!isFinite(result)) throw new Error('Inválido');
          expr = String(+parseFloat(result.toFixed(10))); // reduz ruído de ponto flutuante
          render();
        } catch {
          expr = '';
          screen.value = 'Erro';
          setTimeout(() => { expr = ''; render(); }, 800);
        }
      };

      const del = () => { expr = expr.slice(0, -1); render(); };
      const clear = () => { expr = ''; render(); };

      document.querySelector('.keys').addEventListener('click', (e) => {
        const btn = e.target.closest('button');
        if (!btn) return;
        const val = btn.dataset.value;
        const action = btn.dataset.action;
        if (action === 'clear') return clear();
        if (action === 'del') return del();
        if (action === 'equals') return calc();
        if (val !== undefined) return append(val);
      });

      // teclado
      window.addEventListener('keydown', (e) => {
        const k = e.key;
        if ('0123456789'.includes(k)) append(k);
        else if (['+', '-', '*', '/', '%', '.'].includes(k)) append(k);
        else if (k === 'Enter' || k === '=') calc();
        else if (k === 'Backspace') del();
        else if (k.toLowerCase() === 'c' && (e.ctrlKey || e.metaKey)) clear();
      });

      render();
    })();
  </script>
</body>
</html>
