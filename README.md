
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#102b46">
<meta name="application-name" content="Giấy Cuộn Thanh V">
<meta name="apple-mobile-web-app-title" content="Giấy Cuộn Thanh V">
<meta name="description" content="Quét QR và ghi nhận kiểm giấy sang cuộn">
<title>Giấy Cuộn Thanh V</title>
<script src="https://unpkg.com/html5-qrcode@2.3.8/html5-qrcode.min.js"></script>

<style>
:root {
  color-scheme: light;
  --navy:#102b46;
  --blue:#1769aa;
  --ink:#182536;
  --muted:#718096;
  --line:#e1e8f0;
  --page:#f2f5f9;
  --green:#16834a;
  --red:#b42318;
}
*{box-sizing:border-box}
body{
  margin:0;
  min-height:100vh;
  padding:0 0 calc(25px + env(safe-area-inset-bottom));
  font-family:Inter,system-ui,-apple-system,"Segoe UI",Arial,sans-serif;
  color:var(--ink);
  background:linear-gradient(180deg,#eaf1f8 0,#f4f6f9 250px,var(--page) 100%);
}
button,input,textarea{font:inherit}
.app{width:min(100% - 24px,760px);margin:auto}
.topbar{
  margin:0 -12px 16px;
  padding:24px 18px 22px;
  color:white;
  background:linear-gradient(130deg,#102b46,#1e527b);
  border-radius:0 0 22px 22px;
}
.topbar-inner{
  width:min(100%,760px);margin:auto;
  display:flex;align-items:center;gap:14px;
}
.brand-mark{
  width:46px;height:46px;flex:0 0 46px;
  display:grid;place-items:center;
  border:1px solid #ffffff33;border-radius:13px;
  background:#ffffff1a;
}
.brand-mark svg{width:26px;height:26px}
.brand-copy{min-width:0;flex:1}
.brand-copy h1{margin:0;font-size:20px;font-weight:850;letter-spacing:.025em}
.brand-copy p{margin:5px 0 0;color:#d8e8f5;font-size:12px}
.live-chip{
  display:flex;align-items:center;gap:6px;
  padding:7px 9px;border:1px solid #ffffff3b;
  border-radius:999px;color:#edf7ff;font-size:10px;font-weight:800;
}
.live-dot{width:7px;height:7px;border-radius:50%;background:#67e3a1}
.notice{
  display:flex;align-items:flex-start;gap:10px;
  margin-bottom:13px;padding:12px 14px;
  border:1px solid #d6e4f2;border-radius:12px;
  background:#f7fbff;color:#315574;
  font-size:13px;line-height:1.45;font-weight:650;
}
.notice-dot{width:8px;height:8px;flex:0 0 8px;margin-top:4px;border-radius:50%;background:#3688ca}
.notice[data-type="success"]{border-color:#c7ead3;background:#e7f7ed;color:#17653c}
.notice[data-type="success"] .notice-dot{background:var(--green)}
.notice[data-type="error"]{border-color:#f4c9c6;background:#fff0ef;color:var(--red)}
.notice[data-type="error"] .notice-dot{background:#dc4a40}
.card{
  margin-bottom:14px;padding:17px;
  border:1px solid #e0e7ef;border-radius:16px;background:white;
}
.card-heading{display:flex;align-items:center;gap:10px;margin-bottom:14px}
.heading-icon{
  width:32px;height:32px;flex:0 0 32px;
  display:grid;place-items:center;border-radius:9px;
  background:#eaf4ff;color:var(--blue);
}
.heading-icon svg{width:18px;height:18px}
.heading-copy{min-width:0;flex:1}
.heading-copy h2{margin:0;color:var(--navy);font-size:15px;font-weight:850}
.heading-copy p{margin:3px 0 0;color:var(--muted);font-size:11px}
.camera-frame{
  position:relative;overflow:hidden;min-height:245px;
  border:1px solid #203b55;border-radius:13px;background:#071522;
}
#reader{width:100%;min-height:245px;overflow:hidden;background:#071522}
#reader video{width:100%!important;max-width:100%!important;object-fit:cover;border-radius:12px}
#reader canvas{max-width:100%}
#reader__scan_region{min-height:220px}
#reader__dashboard,#reader img{display:none!important}
.camera-hint{
  margin-top:11px;color:#718096;font-size:11px;
  line-height:1.5;text-align:center;
}
.action-row{display:grid;grid-template-columns:1.35fr 1fr;gap:9px;margin-top:13px}
.btn{
  display:inline-flex;align-items:center;justify-content:center;gap:8px;
  min-height:47px;padding:12px 14px;border:0;border-radius:11px;
  font-size:13px;font-weight:850;cursor:pointer;
}
.btn:active:not(:disabled){transform:scale(.985)}
.btn:disabled{opacity:.48;cursor:not-allowed}
.btn svg{width:17px;height:17px;flex:0 0 17px}
.btn-primary{color:white;background:#1769aa}
.btn-flash{color:#513600;background:#fff2d2;border:1px solid #f3dfad}
.btn-soft{color:#29445e;background:#edf2f7;border:1px solid #e0e8f0}
.btn-save{color:white;background:#16834a}
.scan-lock{
  margin-top:11px;padding:9px 11px;border-radius:9px;
  background:#edf7ff;color:#245c86;font-size:11px;font-weight:750;
}
.scan-lock[hidden]{display:none}
.qr-grid{display:grid;grid-template-columns:1fr 1fr;gap:11px}
.field{min-width:0}
.field.full{grid-column:1/-1}
.field label{
  display:flex;align-items:center;gap:5px;
  margin-bottom:6px;color:#596b7e;font-size:11px;font-weight:800;
}
.field input,.field textarea{
  display:block;width:100%;min-width:0;
  padding:11px 12px;border:1px solid var(--line);
  border-radius:10px;background:white;color:var(--ink);
  font-size:14px;line-height:1.35;outline:none;
}
.field input{min-height:44px}
.field input:focus,.field textarea:focus{
  border-color:#65a6d8;box-shadow:0 0 0 3px #247ebe1a;
}
.field input[readonly]{
  background:#f6f8fb;color:#354b61;border-color:#e5ebf2;font-weight:650;
}
.field input[readonly]:not(:placeholder-shown){
  border-left:3px solid #7bb7df;padding-left:10px;
}
.field textarea{min-height:76px;resize:vertical}
.field input::placeholder,.field textarea::placeholder{color:#a0adbb}
.required{color:#cf3e37;font-weight:900}
.input-note{margin:6px 0 0;color:#8391a1;font-size:10px}
.input-stack{display:grid;gap:12px}
.form-actions{
  display:grid;grid-template-columns:.85fr 1.4fr;gap:9px;
  margin-top:15px;padding-top:14px;border-top:1px solid #edf1f5;
}
.footer{text-align:center;padding:5px 0 10px;color:#93a0af;font-size:10px}
@media(min-width:620px){
  .topbar{margin-top:18px;border-radius:18px;padding:22px}
  .app{width:min(100% - 36px,760px)}
  .card{padding:20px}
  .camera-frame,#reader{min-height:285px}
}
@media(max-width:420px){
  .app{width:calc(100% - 18px)}
  .topbar{margin-left:-9px;margin-right:-9px;padding:20px 14px}
  .brand-copy h1{font-size:18px}
  .live-chip{padding:6px 7px;font-size:9px}
  .card{padding:14px;border-radius:14px}
  .camera-frame,#reader{min-height:220px}
  .qr-grid{gap:9px}
  .field input,.field textarea{font-size:13px;padding:10px}
  .btn{font-size:12px;padding:11px 9px}
}
</style>
</head>

<body>
<header class="topbar">
  <div class="topbar-inner">
    <div class="brand-mark">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor"
        stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
        <path d="M4 4h5v5H4zM15 4h5v5h-5zM4 15h5v5H4z"/>
        <path d="M15 15h2v2h-2zM19 15v2M15 20h2M20 19v1"/>
      </svg>
    </div>
    <div class="brand-copy">
      <h1>GIẤY CUỘN THANH V</h1>
      <p>Quét mã QR · Kiểm giấy sang cuộn</p>
    </div>
    <div class="live-chip"><span class="live-dot"></span>TRỰC TUYẾN</div>
  </div>
</header>

<main class="app">
  <div id="status" class="notice" data-type="info" role="status" aria-live="polite">
    <span class="notice-dot"></span>
    <span id="statusText">Sẵn sàng. Nhấn Bắt đầu quét để đọc mã QR.</span>
  </div>

  <section class="card">
    <div class="card-heading">
      <span class="heading-icon">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor"
          stroke-width="1.8" stroke-linecap="round">
          <path d="M4 7V5a1 1 0 0 1 1-1h3M16 4h3a1 1 0 0 1 1 1v3M20 16v3a1 1 0 0 1-1 1h-3M8 20H5a1 1 0 0 1-1-1v-3"/>
          <path d="M8 12h8M12 8v8"/>
        </svg>
      </span>
      <div class="heading-copy">
        <h2>Quét mã QR cuộn giấy</h2>
        <p>Đưa mã QR vào giữa khung camera</p>
      </div>
    </div>

    <div class="camera-frame"><div id="reader"></div></div>
    <div class="camera-hint">Giữ mã QR rõ nét, đủ sáng và nằm trọn trong khung</div>

    <div class="action-row">
      <button id="scanButton" class="btn btn-primary" type="button">
        <span id="scanButtonText">BẮT ĐẦU QUÉT</span>
      </button>
      <button id="flashButton" class="btn btn-flash" type="button" disabled>
        <span id="flashButtonText">FLASH</span>
      </button>
    </div>

    <div id="lockMessage" class="scan-lock" hidden>
      Đã nhận mã QR. Thông tin đã được điền vào biểu mẫu.
    </div>
  </section>

  <section class="card">
    <div class="card-heading">
      <span class="heading-icon">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor"
          stroke-width="1.8" stroke-linecap="round">
          <path d="M4 5h16v14H4z"/>
          <path d="M8 9h8M8 13h8M8 17h4"/>
        </svg>
      </span>
      <div class="heading-copy">
        <h2>Thông tin cuộn giấy</h2>
        <p>Tự động lấy từ QR · Không thể chỉnh sửa</p>
      </div>
    </div>

    <div class="qr-grid">
      <div class="field">
        <label for="maSoDo">MÃ SƠ ĐỒ</label>
        <input id="maSoDo" readonly placeholder="Chờ quét QR">
      </div>
      <div class="field">
        <label for="maCuon">MÃ CUỘN</label>
        <input id="maCuon" readonly placeholder="Chờ quét QR">
      </div>
      <div class="field">
        <label for="dinhLuong">ĐỊNH LƯỢNG</label>
        <input id="dinhLuong" readonly placeholder="Chờ quét QR">
      </div>
      <div class="field">
        <label for="khoGiay">KHỔ GIẤY</label>
        <input id="khoGiay" readonly placeholder="Chờ quét QR">
      </div>
      <div class="field full">
        <label for="kyHieuCu">KÝ HIỆU CŨ</label>
        <input id="kyHieuCu" readonly placeholder="Chờ quét QR">
      </div>
    </div>
  </section>

  <section class="card">
    <div class="card-heading">
      <span class="heading-icon">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor"
          stroke-width="1.8" stroke-linecap="round">
          <path d="M4 5h16v14H4z"/>
          <path d="m8 12 2.5 2.5L16 9"/>
        </svg>
      </span>
      <div class="heading-copy">
        <h2>Thông tin kiểm cuộn</h2>
        <p>Nhập thông tin thực tế trước khi ghi dữ liệu</p>
      </div>
    </div>

    <div class="input-stack">
      <div class="field">
        <label for="viTriCuon">VỊ TRÍ CUỘN</label>
        <input id="viTriCuon" autocomplete="off" placeholder="Nhập vị trí cuộn">
      </div>

      <div class="field">
        <label for="khoiLuongCuon">KHỐI LƯỢNG CUỘN <span class="required">*</span></label>
        <input id="khoiLuongCuon" inputmode="decimal" autocomplete="off"
          placeholder="Nhập khối lượng cuộn">
        <p class="input-note">Bắt buộc · Chỉ nhập số lớn hơn 0</p>
      </div>

      <div class="field">
        <label for="nguoiThucHien">NGƯỜI THỰC HIỆN</label>
        <input id="nguoiThucHien" autocomplete="off" placeholder="Nhập tên người thực hiện">
      </div>

      <div class="field">
        <label for="ghiChu">GHI CHÚ</label>
        <textarea id="ghiChu" placeholder="Thông tin bổ sung nếu có"></textarea>
      </div>
    </div>

    <div class="form-actions">
      <button id="rescanButton" class="btn btn-soft" type="button">QUÉT LẠI</button>
      <button id="saveButton" class="btn btn-save" type="button" disabled>
        <span id="saveButtonText">GHI DỮ LIỆU</span>
      </button>
    </div>
  </section>

  <div class="footer">HỆ THỐNG GIẤY CUỘN THANH V</div>
</main>

<script>
const API_URL = 'https://script.google.com/macros/s/AKfycbwraK6g3KocxnE2XysNINR5wdkw6MTcpVTj6ZPWJSrWj4bKrQtY50zYsWG6SK3lOfTy/exec';
const API_TOKEN = 'GIAY_CUON_THANH_V_2026';
const REQUEST_TIMEOUT_MS = 30000;

const SCAN_CONFIG = {
  fps: 15,
  qrbox: function(width, height) {
    const size = Math.max(120, Math.min(260, Math.floor(Math.min(width, height) * 0.82)));
    return {width: Math.min(size, width), height: Math.min(size, height)};
  },
  aspectRatio: 4 / 3
};

let scanner = null;
let scannerRunning = false;
let scannerStarting = false;
let scannerStopPromise = null;
let scanLocked = false;
let flashOn = false;
let saving = false;
let currentRequestId = '';
let qrData = null;

const fields = {
  maSoDo: document.getElementById('maSoDo'),
  maCuon: document.getElementById('maCuon'),
  dinhLuong: document.getElementById('dinhLuong'),
  khoGiay: document.getElementById('khoGiay'),
  kyHieuCu: document.getElementById('kyHieuCu'),
  viTriCuon: document.getElementById('viTriCuon'),
  khoiLuongCuon: document.getElementById('khoiLuongCuon'),
  nguoiThucHien: document.getElementById('nguoiThucHien'),
  ghiChu: document.getElementById('ghiChu')
};

const statusElement = document.getElementById('status');
const statusText = document.getElementById('statusText');
const scanButton = document.getElementById('scanButton');
const scanButtonText = document.getElementById('scanButtonText');
const flashButton = document.getElementById('flashButton');
const flashButtonText = document.getElementById('flashButtonText');
const rescanButton = document.getElementById('rescanButton');
const saveButton = document.getElementById('saveButton');
const saveButtonText = document.getElementById('saveButtonText');
const lockMessage = document.getElementById('lockMessage');

function setStatus(message, type = 'info') {
  statusText.textContent = message;
  statusElement.dataset.type = type;
}

function createRequestId() {
  if (window.crypto && crypto.randomUUID) return crypto.randomUUID();
  return Date.now().toString(36) + '-' + Math.random().toString(36).slice(2);
}

function parseNumber(value) {
  const normalized = String(value || '').trim()
    .replace(/\s+/g, '').replace(',', '.');

  if (!/^\d+(?:\.\d+)?$/.test(normalized)) return null;

  const number = Number(normalized);
  return Number.isFinite(number) && number > 0 ? number : null;
}

function parseQrText(text) {
  const parts = String(text || '').split('|').map(value => value.trim());
  const names = ['Mã sơ đồ', 'Mã cuộn', 'Định lượng', 'Khổ giấy', 'Ký hiệu cũ'];

  if (parts.length !== 5) {
    throw new Error('QR phải có đúng 5 trường: Mã sơ đồ | Mã cuộn | Định lượng | Khổ giấy | Ký hiệu cũ.');
  }

  parts.forEach((value, index) => {
    if (!value) throw new Error('QR đang thiếu trường ' + names[index] + '.');
  });

  return {
    maSoDo: parts[0],
    maCuon: parts[1],
    dinhLuong: parts[2],
    khoGiay: parts[3],
    kyHieuCu: parts[4]
  };
}

function fillQrFields(data) {
  Object.keys(data).forEach(key => {
    fields[key].value = data[key];
  });
}

function clearFormFields() {
  Object.values(fields).forEach(field => field.value = '');

  qrData = null;
  currentRequestId = '';
  scanLocked = false;
  lockMessage.hidden = true;
  saveButton.disabled = true;
  saveButtonText.textContent = 'GHI DỮ LIỆU';

  flashOn = false;
  flashButton.disabled = true;
  flashButtonText.textContent = 'FLASH';
}

function getScanner() {
  if (!scanner) {
    if (typeof Html5Qrcode === 'undefined') {
      throw new Error('Không tải được bộ quét QR. Hãy kiểm tra Internet và tải lại trang.');
    }

    scanner = new Html5Qrcode('reader', {
      verbose: false,
      formatsToSupport: [Html5QrcodeSupportedFormats.QR_CODE],
      useBarCodeDetectorIfSupported: true
    });
  }

  return scanner;
}

function checkCameraSupport() {
  const local = location.hostname === 'localhost' || location.hostname === '127.0.0.1';

  if (!window.isSecureContext && !local) {
    throw new Error('Camera yêu cầu HTTPS. Hãy mở website bằng GitHub Pages HTTPS.');
  }

  if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
    throw new Error('Trình duyệt không hỗ trợ camera. Hãy mở bằng Safari hoặc Chrome mới.');
  }
}

function showCameraError(error) {
  const name = error && error.name ? error.name : '';

  if (['NotAllowedError', 'PermissionDeniedError', 'SecurityError'].includes(name)) {
    setStatus('Trình duyệt chưa được cấp quyền camera. Hãy vào cài đặt website, chọn Camera → Cho phép rồi tải lại trang.', 'error');
  } else if (name === 'NotFoundError') {
    setStatus('Không tìm thấy camera trên thiết bị.', 'error');
  } else if (name === 'NotReadableError') {
    setStatus('Camera đang được ứng dụng khác sử dụng. Hãy đóng ứng dụng đó rồi thử lại.', 'error');
  } else {
    setStatus('Không mở được camera. Hãy kiểm tra quyền truy cập camera và thử lại.', 'error');
  }
}

function startScanner() {
  if (scannerRunning || scannerStarting || saving || scanLocked) return;

  try {
    checkCameraSupport();
    const activeScanner = getScanner();

    scannerStarting = true;
    scanButton.disabled = true;
    scanButtonText.textContent = 'ĐANG MỞ CAMERA...';
    flashButton.disabled = true;
    setStatus('Đang yêu cầu quyền truy cập camera...', 'info');

    const startPromise = activeScanner.start(
      {facingMode: 'environment'},
      SCAN_CONFIG,
      onScanSuccess,
      onScanFailure
    );

    startPromise.then(() => {
      scannerRunning = true;
      scannerStarting = false;
      scanButton.disabled = true;
      scanButtonText.textContent = 'CAMERA ĐANG QUÉT';
      updateFlashAvailability();
      setStatus('Camera đã sẵn sàng. Đưa mã QR vào giữa khung hình.', 'info');
    }).catch(error => {
      scannerRunning = false;
      scannerStarting = false;
      scanButton.disabled = false;
      scanButtonText.textContent = 'BẮT ĐẦU QUÉT';
      showCameraError(error);
    });

  } catch (error) {
    scannerStarting = false;
    scannerRunning = false;
    scanButton.disabled = false;
    scanButtonText.textContent = 'BẮT ĐẦU QUÉT';
    showCameraError(error);
  }
}

function stopScanner() {
  if (scannerStopPromise) return scannerStopPromise;
  if (!scanner || !scannerRunning) return Promise.resolve();

  const activeScanner = scanner;
  scannerRunning = false;
  flashOn = false;
  flashButton.disabled = true;
  flashButtonText.textContent = 'FLASH';
  scanButton.disabled = true;

  scannerStopPromise = activeScanner.stop().catch(() => {}).finally(() => {
    scannerStopPromise = null;

    if (scanLocked) {
      scanButton.disabled = false;
      scanButtonText.textContent = 'QUÉT MÃ TIẾP';
    }
  });

  return scannerStopPromise;
}

async function updateFlashAvailability() {
  try {
    const capabilities = scanner && scanner.getRunningTrackCapabilities
      ? scanner.getRunningTrackCapabilities() : null;

    const supported = Boolean(capabilities && capabilities.torch);
    flashButton.disabled = !supported;
    flashButtonText.textContent = supported ? (flashOn ? 'TẮT FLASH' : 'BẬT FLASH') : 'FLASH';
  } catch (error) {
    flashButton.disabled = true;
  }
}

async function toggleFlash() {
  if (!scanner || !scannerRunning || flashButton.disabled) return;

  try {
    await scanner.applyVideoConstraints({
      advanced: [{torch: !flashOn}]
    });

    flashOn = !flashOn;
    flashButtonText.textContent = flashOn ? 'TẮT FLASH' : 'BẬT FLASH';
  } catch (error) {
    setStatus('Thiết bị hoặc trình duyệt không hỗ trợ điều khiển đèn flash.', 'error');
  }
}

function onScanSuccess(decodedText) {
  if (scanLocked || saving) return;

  let data;

  try {
    data = parseQrText(decodedText);
  } catch (error) {
    setStatus(error.message, 'error');
    return;
  }

  scanLocked = true;
  qrData = data;
  currentRequestId = createRequestId();

  fillQrFields(data);
  lockMessage.hidden = false;
  saveButton.disabled = false;

  setStatus('Quét thành công. Nhập khối lượng cuộn rồi ghi dữ liệu.', 'success');
  stopScanner();
}

function onScanFailure() {}

function jsonpRequest(params) {
  return new Promise((resolve, reject) => {
    if (!API_URL || API_URL.indexOf('/exec') === -1 || API_URL.indexOf('DAN_URL') !== -1) {
      reject(new Error('Chưa cấu hình URL Web App trong index.html.'));
      return;
    }

    const callbackName = 'giayCuon_' + Date.now() + '_' + Math.floor(Math.random() * 1000000);
    const script = document.createElement('script');
    let finished = false;
    let timer;

    function cleanup() {
      clearTimeout(timer);
      try {
        delete window[callbackName];
      } catch (error) {
        window[callbackName] = undefined;
      }
      if (script.parentNode) script.parentNode.removeChild(script);
    }

    timer = setTimeout(() => {
      if (finished) return;
      finished = true;
      cleanup();
      reject(new Error('Hệ thống phản hồi quá lâu. Dữ liệu vẫn được giữ lại để gửi lại.'));
    }, REQUEST_TIMEOUT_MS);

    window[callbackName] = result => {
      if (finished) return;
      finished = true;
      cleanup();
      resolve(result);
    };

    script.onerror = () => {
      if (finished) return;
      finished = true;
      cleanup();
      reject(new Error('Không thể kết nối với Apps Script.'));
    };

    params.set('callback', callbackName);
    params.set('_', String(Date.now()));
    script.async = true;
    script.src = API_URL + '?' + params.toString();
    document.body.appendChild(script);
  });
}

async function saveData() {
  if (saving) return;

  if (!scanLocked || !qrData || !currentRequestId) {
    setStatus('Vui lòng quét QR trước khi ghi dữ liệu.', 'error');
    return;
  }

  const khoiLuongCuon = fields.khoiLuongCuon.value.trim();

  if (parseNumber(khoiLuongCuon) === null) {
    setStatus('Khối lượng cuộn phải là số lớn hơn 0.', 'error');
    fields.khoiLuongCuon.focus();
    return;
  }

  saving = true;
  saveButton.disabled = true;
  rescanButton.disabled = true;
  scanButton.disabled = true;
  saveButtonText.textContent = 'ĐANG GHI...';
  setStatus('Đang gửi dữ liệu lên Google Sheets...', 'info');

  const params = new URLSearchParams({
    token: API_TOKEN,
    action: 'save',
    source: 'QR',
    requestId: currentRequestId,
    maSoDo: qrData.maSoDo,
    maCuon: qrData.maCuon,
    dinhLuong: qrData.dinhLuong,
    khoGiay: qrData.khoGiay,
    kyHieuCu: qrData.kyHieuCu,
    viTriCuon: fields.viTriCuon.value.trim(),
    khoiLuongCuon: khoiLuongCuon,
    nguoiThucHien: fields.nguoiThucHien.value.trim(),
    ghiChu: fields.ghiChu.value.trim()
  });

  try {
    const result = await jsonpRequest(params);

    if (!result || result.success !== true) {
      throw new Error(result && result.message ? result.message : 'Không thể ghi dữ liệu.');
    }

    saving = false;
    clearFormFields();

    saveButton.disabled = true;
    rescanButton.disabled = false;
    scanButton.disabled = false;
    scanButtonText.textContent = 'BẮT ĐẦU QUÉT';

    setStatus(
      (result.message || 'Đã ghi dữ liệu thành công.') +
      ' Nhấn Bắt đầu quét để quét cuộn tiếp theo.',
      'success'
    );

  } catch (error) {
    saving = false;
    saveButton.disabled = false;
    rescanButton.disabled = false;
    scanButton.disabled = false;
    scanButtonText.textContent = 'QUÉT MÃ TIẾP';
    saveButtonText.textContent = 'GHI DỮ LIỆU';
    setStatus(error.message || 'Có lỗi khi gửi dữ liệu.', 'error');
  }
}

async function rescan() {
  if (saving || scannerStarting) return;

  rescanButton.disabled = true;
  scanButton.disabled = true;

  await stopScanner();
  clearFormFields();

  scanButton.disabled = false;
  scanButtonText.textContent = 'BẮT ĐẦU QUÉT';
  rescanButton.disabled = false;

  setStatus('Đã làm mới biểu mẫu. Nhấn Bắt đầu quét để mở camera.', 'info');
}

scanButton.addEventListener('click', () => {
  if (scanLocked) {
    rescan();
    return;
  }
  startScanner();
});

flashButton.addEventListener('click', toggleFlash);
rescanButton.addEventListener('click', rescan);
saveButton.addEventListener('click', saveData);

window.addEventListener('pagehide', () => {
  if (scanner && scannerRunning) scanner.stop().catch(() => {});
});
</script>
</body>
</html>
