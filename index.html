<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Web3 Calculator</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/ethers/6.7.0/ethers.umd.min.js"></script>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }

    body {
      min-height: 100vh;
      background: #0f0f0f;
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: 'Segoe UI', sans-serif;
      color: #fff;
    }

    .card {
      background: #1a1a1a;
      border: 1px solid #2a2a2a;
      border-radius: 20px;
      padding: 40px;
      width: 420px;
      box-shadow: 0 0 40px rgba(99, 102, 241, 0.1);
    }

    .title {
      font-size: 22px;
      font-weight: 700;
      text-align: center;
      margin-bottom: 6px;
      color: #fff;
    }

    .subtitle {
      text-align: center;
      font-size: 13px;
      color: #555;
      margin-bottom: 28px;
    }

    .connect-btn {
      width: 100%;
      padding: 14px;
      background: #6366f1;
      color: white;
      border: none;
      border-radius: 12px;
      font-size: 15px;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.2s;
      margin-bottom: 24px;
    }

    .connect-btn:hover { background: #4f46e5; }
    .connect-btn:disabled { background: #2a2a2a; color: #555; cursor: not-allowed; }

    .wallet-info {
      background: #111;
      border: 1px solid #2a2a2a;
      border-radius: 10px;
      padding: 12px 16px;
      font-size: 12px;
      color: #888;
      margin-bottom: 24px;
      display: none;
      word-break: break-all;
    }

    .wallet-info span { color: #6366f1; font-weight: 600; }

    .result-box {
      background: #111;
      border: 1px solid #2a2a2a;
      border-radius: 12px;
      padding: 16px;
      text-align: center;
      margin-bottom: 24px;
    }

    .result-label {
      font-size: 12px;
      color: #555;
      margin-bottom: 6px;
      text-transform: uppercase;
      letter-spacing: 1px;
    }

    .result-value {
      font-size: 36px;
      font-weight: 700;
      color: #6366f1;
    }

    .input-group {
      margin-bottom: 20px;
    }

    .input-group label {
      display: block;
      font-size: 12px;
      color: #555;
      margin-bottom: 8px;
      text-transform: uppercase;
      letter-spacing: 1px;
    }

    .input-group input {
      width: 100%;
      padding: 12px 16px;
      background: #111;
      border: 1px solid #2a2a2a;
      border-radius: 10px;
      color: #fff;
      font-size: 16px;
      outline: none;
      transition: border 0.2s;
    }

    .input-group input:focus { border-color: #6366f1; }

    .buttons {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      margin-bottom: 16px;
    }

    .op-btn {
      padding: 12px;
      border: none;
      border-radius: 10px;
      font-size: 14px;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.2s;
    }

    .op-btn:hover { opacity: 0.85; transform: translateY(-1px); }
    .op-btn:disabled { opacity: 0.3; cursor: not-allowed; transform: none; }

    .btn-add      { background: #22c55e; color: #000; }
    .btn-subtract { background: #ef4444; color: #fff; }
    .btn-multiply { background: #f59e0b; color: #000; }
    .btn-divide   { background: #3b82f6; color: #fff; }

    .get-btn {
      width: 100%;
      padding: 12px;
      background: transparent;
      border: 1px solid #6366f1;
      color: #6366f1;
      border-radius: 10px;
      font-size: 14px;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.2s;
      margin-bottom: 16px;
    }

    .get-btn:hover { background: #6366f1; color: #fff; }
    .get-btn:disabled { opacity: 0.3; cursor: not-allowed; }

    .status {
      font-size: 12px;
      text-align: center;
      min-height: 18px;
      color: #888;
    }

    .status.success { color: #22c55e; }
    .status.error   { color: #ef4444; }
    .status.pending { color: #f59e0b; }

    .network-badge {
      display: inline-block;
      background: #1e293b;
      border: 1px solid #334155;
      border-radius: 20px;
      padding: 4px 12px;
      font-size: 11px;
      color: #94a3b8;
      margin: 0 auto 20px;
      display: block;
      text-align: center;
      width: fit-content;
      margin: 0 auto 20px;
    }
  </style>
</head>
<body>

<div class="card">
  <div class="title">⛓️ Web3 Calculator</div>
  <p class="subtitle">Deployed on Sepolia Testnet</p>
  <span class="network-badge">🟢 Sepolia Testnet</span>

  <button class="connect-btn" id="connectBtn" onclick="connectWallet()">
    Connect MetaMask
  </button>

  <div class="wallet-info" id="walletInfo">
    Connected: <span id="walletAddress"></span>
  </div>

  <div class="result-box">
    <div class="result-label">Current Result</div>
    <div class="result-value" id="resultValue">—</div>
  </div>

  <div class="input-group">
    <label>Enter Number</label>
    <input type="number" id="numInput" placeholder="e.g. 10" min="0" />
  </div>

  <div class="buttons">
    <button class="op-btn btn-add"      disabled id="addBtn"      onclick="operate('add')">      ＋ Add</button>
    <button class="op-btn btn-subtract" disabled id="subtractBtn" onclick="operate('subtract')"> － Subtract</button>
    <button class="op-btn btn-multiply" disabled id="multiplyBtn" onclick="operate('multiply')"> × Multiply</button>
    <button class="op-btn btn-divide"   disabled id="divideBtn"   onclick="operate('division')"> ÷ Divide</button>
  </div>

  <button class="get-btn" disabled id="getBtn" onclick="getResult()">
    🔍 Get Current Result
  </button>

  <div class="status" id="status"></div>
</div>

<script>
  const CONTRACT_ADDRESS = "0x97aE711d26F4088E3A5968765BbFD9EDa165D4c7";
  const ABI = [
    { "inputs": [{ "internalType": "uint256", "name": "num", "type": "uint256" }], "name": "add",      "outputs": [], "stateMutability": "nonpayable", "type": "function" },
    { "inputs": [{ "internalType": "uint256", "name": "num", "type": "uint256" }], "name": "division", "outputs": [], "stateMutability": "nonpayable", "type": "function" },
    { "inputs": [{ "internalType": "uint256", "name": "num", "type": "uint256" }], "name": "multiply", "outputs": [], "stateMutability": "nonpayable", "type": "function" },
    { "inputs": [{ "internalType": "uint256", "name": "num", "type": "uint256" }], "name": "subtract", "outputs": [], "stateMutability": "nonpayable", "type": "function" },
    { "inputs": [], "name": "get", "outputs": [{ "internalType": "uint256", "name": "", "type": "uint256" }], "stateMutability": "view", "type": "function" }
  ];

  let provider, signer, contract;

  function setStatus(msg, type = "") {
    const el = document.getElementById("status");
    el.textContent = msg;
    el.className = "status " + type;
  }

  function enableButtons(state) {
    ["addBtn","subtractBtn","multiplyBtn","divideBtn","getBtn"].forEach(id => {
      document.getElementById(id).disabled = !state;
    });
  }

  async function connectWallet() {
    if (!window.ethereum) {
      setStatus("MetaMask not found. Please install it.", "error");
      return;
    }
    try {
      setStatus("Connecting...", "pending");
      await window.ethereum.request({ method: "eth_requestAccounts" });

      const network = await window.ethereum.request({ method: "eth_chainId" });
      if (network !== "0xaa36a7") {
        setStatus("Please switch MetaMask to Sepolia testnet.", "error");
        return;
      }

      provider = new ethers.BrowserProvider(window.ethereum);
      signer   = await provider.getSigner();
      contract = new ethers.Contract(CONTRACT_ADDRESS, ABI, signer);

      const address = await signer.getAddress();
      document.getElementById("walletAddress").textContent = address;
      document.getElementById("walletInfo").style.display = "block";
      document.getElementById("connectBtn").textContent = "✅ Connected";
      document.getElementById("connectBtn").disabled = true;

      enableButtons(true);
      setStatus("Wallet connected successfully.", "success");
      await getResult();
    } catch (err) {
      setStatus("Connection failed: " + err.message, "error");
    }
  }

  async function operate(fnName) {
    const input = document.getElementById("numInput").value.trim();
    if (!input || isNaN(input) || Number(input) < 0) {
      setStatus("Please enter a valid positive number.", "error");
      return;
    }
    try {
      setStatus("Sending transaction...", "pending");
      enableButtons(false);
      const tx = await contract[fnName](BigInt(input));
      setStatus("Transaction sent. Waiting for confirmation...", "pending");
      await tx.wait();
      setStatus("Transaction confirmed! ✅", "success");
      await getResult();
    } catch (err) {
      setStatus("Error: " + (err.reason || err.message), "error");
    } finally {
      enableButtons(true);
    }
  }

  async function getResult() {
    try {
      const val = await contract.get();
      document.getElementById("resultValue").textContent = val.toString();
      setStatus("Result fetched from chain.", "success");
    } catch (err) {
      setStatus("Could not fetch result: " + err.message, "error");
    }
  }
</script>
</body>
</html>
