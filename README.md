<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#101827" />
  <meta name="mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <title>Isaac Turinpay</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      padding: 20px;
      background: #101827;
      color: #ffffff;
      font-family: Arial, sans-serif;
    }
    .app {
      max-width: 720px;
      margin: 0 auto;
    }
    header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      color: #42e6a4;
      margin-bottom: 20px;
    }
    header h1 {
      font-size: 28px;
      margin: 0;
    }
    .lang-bar button, button {
      background: #42e6a4;
      color: #101827;
      border: none;
      border-radius: 8px;
      padding: 10px 14px;
      font-weight: bold;
      cursor: pointer;
    }
    .lang-bar button.inactive {
      background: #1f2d46;
      color: #cbd5e1;
    }
    .card {
      background: #182338;
      border: 1px solid #283a5c;
      border-radius: 12px;
      padding: 16px;
      margin-bottom: 16px;
    }
    .balance {
      font-size: 32px;
      font-weight: bold;
      color: #42e6a4;
      margin: 6px 0 12px;
    }
    .row {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-top: 10px;
    }
    input, select {
      background: #101827;
      color: #ffffff;
      border: 1px solid #334a73;
      border-radius: 8px;
      padding: 10px;
      flex: 1;
      min-width: 140px;
    }
    .msg {
      margin-top: 10px;
      color: #42e6a4;
      font-size: 14px;
    }
    .err {
      color: #f87171;
    }
    ul {
      list-style: none;
      padding: 0;
      margin: 0;
    }
    li {
      padding: 8px 0;
      border-bottom: 1px solid #283a5c;
      font-size: 14px;
    }
  </style>
</head>
<body>
  <div class="app">
    <header>
      <h1 id="title">Isaac Turinpay</h1>
      <div class="lang-bar">
        <button id="btn-en" onclick="setLang('en')">EN</button>
        <button id="btn-es" class="inactive" onclick="setLang('es')">ES</button>
      </div>
    </header>

    <div class="card">
      <div id="lbl-balance">Balance</div>
      <div class="balance" id="balance">$0.00 USD</div>
      <div class="row">
        <button id="btn-bonus" onclick="claimBonus()">Daily Bonus (+$2.00)</button>
        <button id="btn-wheel" onclick="spinWheel()">Spin Wheel</button>
        <button id="btn-survey" onclick="takeSurvey()">Survey (+$1.50)</button>
      </div>
      <div class="msg" id="status"></div>
    </div>

    <div class="card">
      <h3 id="lbl-withdraw">Withdraw (Min $10.00 USD)</h3>
      <div class="row">
        <select id="method">
          <option value="MonCash">MonCash</option>
          <option value="Natcash">Natcash</option>
          <option value="PayPal">PayPal</option>
          <option value="USDT">USDT</option>
          <option value="Zelle">Zelle</option>
        </select>
        <input id="account" type="text" placeholder="Account / Phone" />
        <input id="amount" type="number" step="0.01" min="10" placeholder="10.00" />
        <button id="btn-withdraw" onclick="withdraw()">Withdraw</button>
      </div>
    </div>

    <div class="card">
      <h3 id="lbl-tx">Transactions</h3>
      <ul id="tx-list"></ul>
    </div>
  </div>

  <script>
    const MIN_WITHDRAW = 10;
    let lang = localStorage.getItem('tp_lang') || 'en';
    let balance = Number(localStorage.getItem('tp_balance') || '0');
    let tx = JSON.parse(localStorage.getItem('tp_tx') || '[]');

    const i18n = {
      en: {
        balance: 'Balance',
        bonus: 'Daily Bonus (+$2.00)',
        wheel: 'Spin Wheel',
        survey: 'Survey (+$1.50)',
        withdrawTitle: 'Withdraw (Min $10.00 USD)',
        accountPh: 'Account / Phone',
        withdrawBtn: 'Withdraw',
        txTitle: 'Transactions',
        minErr: 'Minimum withdrawal is $10.00 USD.',
        lowErr: 'Insufficient balance.',
        bonusOk: 'Daily bonus added: +$2.00',
        wheelOk: 'Wheel reward: +$',
        surveyOk: 'Survey completed: +$1.50',
        withdrawOk: 'Withdrawal requested: '
      },
      es: {
        balance: 'Saldo',
        bonus: 'Bono Diario (+$2.00)',
        wheel: 'Girar Ruleta',
        survey: 'Encuesta (+$1.50)',
        withdrawTitle: 'Retirar (Mín. $10.00 USD)',
        accountPh: 'Cuenta / Teléfono',
        withdrawBtn: 'Retirar',
        txTitle: 'Transacciones',
        minErr: 'El retiro mínimo es de $10.00 USD.',
        lowErr: 'Saldo insuficiente.',
        bonusOk: 'Bono diario agregado: +$2.00',
        wheelOk: 'Premio de ruleta: +$',
        surveyOk: 'Encuesta completada: +$1.50',
        withdrawOk: 'Retiro solicitado: '
      }
    };

    function save() {
      localStorage.setItem('tp_balance', String(balance.toFixed(2)));
      localStorage.setItem('tp_tx', JSON.stringify(tx));
      render();
    }

    function addTx(text) {
      tx.unshift(`${new Date().toLocaleTimeString()} - ${text}`);
      tx = tx.slice(0, 20);
    }

    function setMsg(text, isErr = false) {
      const el = document.getElementById('status');
      el.textContent = text;
      el.className = isErr ? 'msg err' : 'msg';
    }

    function setLang(newLang) {
      lang = newLang;
      localStorage.setItem('tp_lang', lang);
      document.getElementById('btn-en').className = lang === 'en' ? '' : 'inactive';
      document.getElementById('btn-es').className = lang === 'es' ? '' : 'inactive';
      render();
    }

    function claimBonus() {
      balance += 2;
      addTx('+$2.00 Bonus');
      setMsg(i18n[lang].bonusOk);
      save();
    }

    function spinWheel() {
      const prizes = [0.25, 0.5, 1, 2, 5, 8];
      const prize = prizes[Math.floor(Math.random() * prizes.length)];
      balance += prize;
      addTx(`+$${prize.toFixed(2)} Wheel`);
      setMsg(`${i18n[lang].wheelOk}${prize.toFixed(2)}`);
      save();
    }

    function takeSurvey() {
      balance += 1.5;
      addTx('+$1.50 Survey');
      setMsg(i18n[lang].surveyOk);
      save();
    }

    function withdraw() {
      const method = document.getElementById('method').value;
      const account = document.getElementById('account').value.trim();
      const amount = Number(document.getElementById('amount').value);

      if (!amount || amount < MIN_WITHDRAW) {
        return setMsg(i18n[lang].minErr, true);
      }
      if (amount > balance) {
        return setMsg(i18n[lang].lowErr, true);
      }
      balance -= amount;
      addTx(`-$${amount.toFixed(2)} ${method} (${account || 'N/A'})`);
      setMsg(`${i18n[lang].withdrawOk}$${amount.toFixed(2)} via ${method}`);
      document.getElementById('amount').value = '';
      save();
    }

    function render() {
      const t = i18n[lang];
      document.getElementById('lbl-balance').textContent = t.balance;
      document.getElementById('balance').textContent = `$${balance.toFixed(2)} USD`;
      document.getElementById('btn-bonus').textContent = t.bonus;
      document.getElementById('btn-wheel').textContent = t.wheel;
      document.getElementById('btn-survey').textContent = t.survey;
      document.getElementById('lbl-withdraw').textContent = t.withdrawTitle;
      document.getElementById('account').placeholder = t.accountPh;
      document.getElementById('btn-withdraw').textContent = t.withdrawBtn;
      document.getElementById('lbl-tx').textContent = t.txTitle;

      const ul = document.getElementById('tx-list');
      ul.innerHTML = tx.map(item => `<li>${item}</li>`).join('');
    }

    setLang(lang);
  </script>
</body>
</html>

