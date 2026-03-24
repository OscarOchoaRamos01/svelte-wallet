<script>
  import { ethers } from "ethers";
  import Web3 from "web3";

  let account = null;
  let balance = null;

  let provider;
  let signer;
  let web3;

  async function connectWallet() {
    if (window.ethereum) {
      try {
        provider = new ethers.BrowserProvider(window.ethereum);

        await window.ethereum.request({
          method: "eth_requestAccounts",
        });

        signer = await provider.getSigner();
        account = await signer.getAddress();

        web3 = new Web3(window.ethereum);

        getBalance();
      } catch (error) {
        console.error(error);
      }
    } else {
      alert("Instala Pali Wallet");
    }
  }

  async function getBalance() {
    if (web3 && account) {
      const bal = await web3.eth.getBalance(account);
      balance = web3.utils.fromWei(bal, "ether");
    }
  }
</script>

<main class="app-container">
  <div class="glass-card">
    <div class="header">
      <div class="logo-wrapper">
        <div class="pulse-ring"></div>
        <span class="logo-icon">🌐</span>
      </div>
      <h1>Pali Wallet</h1>
      <p class="subtitle">Seamless Web3 Experience</p>
    </div>

    {#if !account}
      <button class="connect-btn" on:click={connectWallet}>
        <span class="btn-icon">🔐</span>
        <span class="btn-text">Connect Wallet</span>
      </button>
    {:else}
      <div class="wallet-info">
        <div class="info-group">
          <span class="label">Connected Address</span>
          <div class="value-box address">
            <span class="icon">📬</span>
            <span class="text">{account.slice(0, 6)}...{account.slice(-4)}</span>
          </div>
        </div>

        {#if balance}
          <div class="info-group">
            <span class="label">Current Balance</span>
            <div class="value-box balance">
              <span class="icon">💰</span>
              <span class="text">{Number(balance).toFixed(4)} ETH</span>
            </div>
          </div>
        {/if}

        <div class="status-indicator">
          <div class="dot active"></div>
          <span>Connected to Network</span>
        </div>
      </div>
    {/if}
  </div>
</main>

<style>
  .app-container {
    padding: 2rem;
    width: 100%;
    max-width: 440px;
    margin: 0 auto;
  }

  .glass-card {
    background: var(--card-bg);
    backdrop-filter: blur(20px);
    -webkit-backdrop-filter: blur(20px);
    border: 1px solid var(--card-border);
    border-radius: 28px;
    padding: 2.5rem;
    box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5), inset 0 1px 0 rgba(255, 255, 255, 0.1);
    display: flex;
    flex-direction: column;
    gap: 2.5rem;
    transition: transform 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275), box-shadow 0.4s ease;
  }

  .glass-card:hover {
    transform: translateY(-8px);
    box-shadow: 0 35px 60px -15px rgba(0, 0, 0, 0.6), inset 0 1px 0 rgba(255, 255, 255, 0.2);
  }

  .header {
    text-align: center;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
  }

  .logo-wrapper {
    position: relative;
    width: 72px;
    height: 72px;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--primary), #d946ef);
    display: flex;
    align-items: center;
    justify-content: center;
    margin-bottom: 1rem;
    box-shadow: 0 0 25px rgba(139, 92, 246, 0.5);
  }

  .logo-icon {
    font-size: 2rem;
    z-index: 2;
  }

  .pulse-ring {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    width: 100%;
    height: 100%;
    border-radius: 50%;
    border: 2px solid var(--primary);
    animation: pulse 2.5s cubic-bezier(0.4, 0, 0.6, 1) infinite;
  }

  @keyframes pulse {
    0% { transform: translate(-50%, -50%) scale(1); opacity: 0.8; }
    100% { transform: translate(-50%, -50%) scale(1.6); opacity: 0; }
  }

  h1 {
    font-size: 2.2rem;
    font-weight: 700;
    letter-spacing: -0.025em;
    background: linear-gradient(to right, #ffffff, #a1a1aa);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
  }

  .subtitle {
    font-size: 1.05rem;
    color: var(--text-muted);
    font-weight: 300;
  }

  .connect-btn {
    width: 100%;
    padding: 1.2rem;
    border: none;
    border-radius: 18px;
    background: linear-gradient(135deg, var(--primary), #d946ef);
    color: white;
    font-family: inherit;
    font-size: 1.15rem;
    font-weight: 600;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 0.75rem;
    transition: all 0.3s cubic-bezier(0.25, 0.8, 0.25, 1);
    box-shadow: 0 10px 25px -10px var(--primary);
  }

  .connect-btn:hover {
    transform: translateY(-3px) scale(1.02);
    box-shadow: 0 15px 35px -10px var(--primary);
    filter: brightness(1.1);
  }

  .connect-btn:active {
    transform: translateY(1px) scale(0.98);
  }

  .wallet-info {
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
    animation: slideUp 0.6s cubic-bezier(0.16, 1, 0.3, 1);
  }

  @keyframes slideUp {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
  }

  .info-group {
    display: flex;
    flex-direction: column;
    gap: 0.6rem;
  }

  .label {
    font-size: 0.85rem;
    font-weight: 600;
    color: var(--text-muted);
    text-transform: uppercase;
    letter-spacing: 0.08em;
    margin-left: 4px;
  }

  .value-box {
    background: rgba(255, 255, 255, 0.04);
    border: 1px solid rgba(255, 255, 255, 0.08);
    border-radius: 16px;
    padding: 1.1rem 1.2rem;
    display: flex;
    align-items: center;
    gap: 1rem;
    transition: all 0.3s ease;
  }

  .value-box:hover {
    background: rgba(255, 255, 255, 0.08);
    border-color: rgba(255, 255, 255, 0.15);
    transform: translateX(4px);
  }

  .value-box .icon {
    font-size: 1.2rem;
  }

  .value-box .text {
    font-family: 'Courier New', Courier, monospace;
    font-weight: 600;
    font-size: 1.15rem;
    letter-spacing: 0.05em;
    color: #e4e4e7;
  }

  .status-indicator {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 0.5rem;
    margin-top: 0.5rem;
    padding: 0.75rem;
    background: var(--success-bg);
    border-radius: 20px;
    border: 1px solid rgba(16, 185, 129, 0.2);
    box-shadow: inset 0 2px 10px rgba(0, 0, 0, 0.1);
  }

  .status-indicator span {
    font-size: 0.9rem;
    color: var(--success);
    font-weight: 600;
    letter-spacing: 0.02em;
  }

  .dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: var(--success);
  }

  .dot.active {
    box-shadow: 0 0 12px var(--success);
    animation: blink 2s infinite ease-in-out;
  }

  @keyframes blink {
    0%, 100% { opacity: 1; transform: scale(1); }
    50% { opacity: 0.5; transform: scale(1.2); }
  }
</style>