
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">

<meta name="viewport"
content="width=device-width, initial-scale=1, viewport-fit=cover">

<meta name="apple-mobile-web-app-capable" content="yes">

<title>Breakfast with Santa</title>

<style>
:root {
  --green: #173e2c;
  --red: #a6222c;
  --cream: #fff3dc;
  --gold: #d8b575;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100dvh;
  background: radial-gradient(
    ellipse at top, #326347, #102d20
  );
  color: var(--cream);
  font-family: Georgia, serif;
  text-align: center;
}

.screen {
  display: none;
  min-height: 100dvh;
  padding: 24px 20px;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.screen.active {
  display: flex;
}

h1 {
  font-size: clamp(36px, 6vw, 64px);
  line-height: 1.1;
  margin: 15px 0;
  font-weight: normal;
}

h2 {
  font-size: 28px;
  font-weight: normal;
  margin: 12px 0;
}

p {
  line-height: 1.5;
}

.subtitle {
  color: var(--gold);
  font-size: 22px;
  letter-spacing: 1px;
}

.eyebrow {
  letter-spacing: 5px;
  font-size: 14px;
  color: var(--gold);
}

button {
  font-family: Georgia, serif;
  font-size: 22px;
  border: 1px solid var(--gold);
  border-radius: 14px;
  padding: 18px 26px;
  min-height: 62px;
  cursor: pointer;
  touch-action: manipulation;
  background: var(--red);
  color: white;
  margin: 6px;
}

button:disabled {
  opacity: 0.5;
  cursor: default;
}

button.secondary {
  background: var(--cream);
  color: var(--green);
}

button.outline {
  background: transparent;
  color: var(--cream);
}

button.large {
  width: min(90%, 440px);
  font-size: 26px;
  padding: 22px;
}

.actions {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  width: 100%;
  margin-top: 14px;
}

.welcome-frame {
  width: min(45vw, 300px);
  aspect-ratio: 2 / 3;
  object-fit: contain;
  margin: 24px 0;
  background: #e9dfcb;
  border-radius: 8px;
  box-shadow: 0 10px 35px #0005;
}

.photo-stage {
  position: relative;
  width: min(88vw, 460px, 43dvh);
  aspect-ratio: 2 / 3;
  overflow: hidden;
  border-radius: 8px;
  background: #101010;
  box-shadow: 0 10px 35px #0005;
}

video {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  transform: scaleX(-1);
}

.frame {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  object-fit: fill;
}

#countdown {
  position: absolute;
  top: 38%;
  left: 50%;
  transform: translate(-50%, -50%);
  font-size: 110px;
  color: white;
  text-shadow: 0 4px 20px black;
  z-index: 5;
}

#flash {
  position: absolute;
  inset: 0;
  background: white;
  opacity: 0;
  pointer-events: none;
  z-index: 10;
}

.final-photo {
  width: min(85vw, 420px, 40dvh);
  aspect-ratio: 2 / 3;
  object-fit: contain;
  border-radius: 8px;
  box-shadow: 0 10px 35px #0005;
}

.status {
  background: #ffffff12;
  border: 1px solid #d8b57566;
  padding: 14px 20px;
  border-radius: 12px;
  max-width: 480px;
  margin: 16px 0;
  font-family: Arial, sans-serif;
  font-size: 15px;
  line-height: 1.5;
}

input {
  font-size: 28px;
  padding: 18px;
  border-radius: 12px;
  border: 2px solid var(--gold);
  background: var(--cream);
  color: var(--green);
  width: min(90%, 360px);
  text-align: center;
}

.small {
  font-family: Arial, sans-serif;
  font-size: 13px;
  color: #e3d9c6;
  max-width: 420px;
}

.snowflake {
  position: fixed;
  top: -30px;
  color: white;
  pointer-events: none;
  opacity: 0.5;
  animation: snowfall linear infinite;
}

@keyframes snowfall {
  from { transform: translateY(-30px); }
  to { transform: translateY(110vh); }
}

@media (prefers-reduced-motion: reduce) {
  .snowflake {
    display: none;
  }
}
</style>
</head>

<body>

<!-- WELCOME SCREEN -->

<section id="welcome" class="screen active">

  <div class="eyebrow">WELCOME TO</div>

  <h1>Breakfast<br>with Santa</h1>

  <div class="subtitle">
    Broadstone Vintage Park
  </div>

  <img
    src="vertical.png"
    class="welcome-frame"
    alt="Christmas photo frame"
  >

  <button class="large" onclick="startCamera()">
    Start Photo Booth
  </button>

  <p>Capture a little Christmas magic!</p>

  <p class="small">
    Approved photos are stored privately by the
    event organizer. By continuing, you agree to
    this storage. A parent or guardian should
    approve photos of children.
  </p>

  <button class="outline" onclick="getHelp()">
    Get Help
  </button>

</section>


<!-- CAMERA SCREEN -->

<section id="camera" class="screen">

  <h2>Smile for Santa!</h2>

  <p>Position yourself inside the Christmas frame.</p>

  <div class="photo-stage">

    <video
      id="video"
      autoplay
      muted
      playsinline
    ></video>

    <img
      id="overlay"
      src="vertical.png"
      class="frame"
      alt=""
    >

    <div id="countdown"></div>
    <div id="flash"></div>

  </div>

  <div id="cameraStatus" class="status">
    Starting camera...
  </div>

  <button
    id="captureButton"
    class="large"
    onclick="startCountdown()"
    disabled
  >
    Take Photo
  </button>

  <button class="outline" onclick="startOver()">
    Cancel
  </button>

</section>


<!-- REVIEW SCREEN -->

<section id="review" class="screen">

  <h2>How does your photo look?</h2>

  <img
    id="reviewPhoto"
    class="final-photo"
    alt="Your Christmas photo"
  >

  <div class="actions">

    <button
      class="secondary"
      onclick="retakePhoto()"
    >
      Retake
    </button>

    <button onclick="approvePhoto()">
      Approve Photo
    </button>

  </div>

  <p class="small">
    Your photo will be uploaded when you approve it.
  </p>

</section>


<!-- DELIVERY SCREEN -->

<section id="delivery" class="screen">

  <h2>Merry Christmas!</h2>

  <img
    id="deliveryPhoto"
    class="final-photo"
    alt="Your completed Christmas photo"
  >

  <div id="uploadStatus" class="status">
    Waiting for upload confirmation.
  </div>

  <button
    id="retryButton"
    class="outline"
    onclick="uploadPhoto()"
  >
    Retry Photo Upload
  </button>

  <button
    class="large"
    onclick="downloadPhoto()"
  >
    Download Now
  </button>

  <button
    class="large secondary"
    onclick="showPhoneScreen()"
  >
    Send Later
  </button>

  <button class="outline" onclick="finishSession()">
    Done
  </button>

</section>


<!-- PHONE NUMBER SCREEN -->

<section id="phone" class="screen">

  <h2>Send My Photo Later</h2>

  <p>
    Enter your phone number so the event
    organizer can send your photo to you.
  </p>

  <input
    id="phoneNumber"
    type="tel"
    inputmode="tel"
    autocomplete="off"
    maxlength="18"
    placeholder="(123) 456-7890"
  >

  <div id="phoneStatus" class="status">
    Your number will only be used for photo delivery.
  </div>

  <button class="large" onclick="submitPhone()">
    Submit
  </button>

  <button
    class="outline"
    onclick="showScreen('delivery')"
  >
    Go Back
  </button>

</section>


<!-- COMPLETION SCREEN -->

<section id="complete" class="screen">

  <h1>Merry Christmas!</h1>

  <p>Thank you for joining us at</p>

  <h2>Breakfast with Santa</h2>

  <div class="subtitle">
    Broadstone Vintage Park
  </div>

  <button class="large" onclick="startOver()">
    Next Guest
  </button>

</section>


<canvas id="canvas" hidden></canvas>


<script>

const BACKEND_URL =
  'https://script.google.com/macros/s/AKfycbznEtIzyegB0r2ShaIu0fjtrK_x9ykUp8uLOcLIEY4d9MHSduJT3MVr5o4YWoAIkuqJ/exec';

const PHOTO_WIDTH = 1200;
const PHOTO_HEIGHT = 1800;

const video = document.getElementById('video');
const overlay = document.getElementById('overlay');
const canvas = document.getElementById('canvas');

let stream = null;
let photoData = null;
let photoId = null;
let countdownTimer = null;
let sessionVersion = 0;
let uploadConfirmed = false;
let receiptWindow = null;
let pendingRequest = null;


function showScreen(id) {

  document.querySelectorAll('.screen')
    .forEach(screen => {
      screen.classList.remove('active');
    });

  document.getElementById(id)
    .classList.add('active');

  window.scrollTo(0, 0);
}


function stopCamera() {

  if (stream) {
    stream.getTracks().forEach(track => track.stop());
    stream = null;
  }

  video.srcObject = null;
}


async function startCamera() {

  const version = ++sessionVersion;

  showScreen('camera');

  const status =
    document.getElementById('cameraStatus');

  const button =
    document.getElementById('captureButton');

  status.textContent = 'Starting camera...';
  button.disabled = true;

  stopCamera();

  try {

    if (!navigator.mediaDevices?.getUserMedia) {
      throw new Error(
        'Camera access requires a supported HTTPS browser.'
      );
    }

    const newStream =
      await navigator.mediaDevices.getUserMedia({
        audio: false,
        video: {
          facingMode: 'user',
          width: { ideal: 1920 },
          height: { ideal: 1440 }
        }
      });

    if (version !== sessionVersion) {
      newStream.getTracks().forEach(t => t.stop());
      return;
    }

    stream = newStream;

    video.srcObject = stream;

    await video.play();

    await overlay.decode();

    if (version !== sessionVersion) return;

    status.textContent = 'Ready!';

    button.disabled = false;

  } catch (error) {

    if (version !== sessionVersion) return;

    stopCamera();

    status.textContent =
      'Camera or template could not load. ' +
      'Check Safari camera permissions and reload. ' +
      error.message;
  }
}


function startCountdown() {

  if (!stream || !video.videoWidth) return;

  const button =
    document.getElementById('captureButton');

  const countdown =
    document.getElementById('countdown');

  button.disabled = true;

  let seconds = 5;

  countdown.textContent = seconds;

  countdownTimer = setInterval(() => {

    seconds--;

    if (seconds > 0) {
      countdown.textContent = seconds;
      return;
    }

    clearInterval(countdownTimer);

    countdownTimer = null;

    countdown.textContent = '';

    capturePhoto();

  }, 1000);
}


function capturePhoto() {

  if (!video.videoWidth || !overlay.naturalWidth) {

    document.getElementById('cameraStatus')
      .textContent = 'Camera is not ready. Try again.';

    document.getElementById('captureButton')
      .disabled = false;

    return;
  }

  canvas.width = PHOTO_WIDTH;
  canvas.height = PHOTO_HEIGHT;

  const ctx = canvas.getContext('2d');

  const sourceWidth = video.videoWidth;
  const sourceHeight = video.videoHeight;

  const scale = Math.max(
    PHOTO_WIDTH / sourceWidth,
    PHOTO_HEIGHT / sourceHeight
  );

  const drawWidth = sourceWidth * scale;
  const drawHeight = sourceHeight * scale;

  const x = (PHOTO_WIDTH - drawWidth) / 2;
  const y = (PHOTO_HEIGHT - drawHeight) / 2;

  ctx.fillStyle = '#000';
  ctx.fillRect(0, 0, PHOTO_WIDTH, PHOTO_HEIGHT);

  // Final photo is not mirrored.
  ctx.drawImage(
    video,
    x, y,
    drawWidth, drawHeight
  );

  ctx.drawImage(
    overlay,
    0, 0,
    PHOTO_WIDTH,
    PHOTO_HEIGHT
  );

  photoData = canvas.toDataURL('image/jpeg', 0.94);

  photoId = crypto.randomUUID();

  uploadConfirmed = false;

  document.getElementById('reviewPhoto').src =
    photoData;

  const flash = document.getElementById('flash');

  flash.style.opacity = '1';

  setTimeout(() => {

    flash.style.opacity = '0';

    stopCamera();

    showScreen('review');

  }, 150);
}


function retakePhoto() {

  photoData = null;
  photoId = null;

  startCamera();
}


function approvePhoto() {

  if (!photoData) return;

  document.getElementById('deliveryPhoto').src =
    photoData;

  showScreen('delivery');

  uploadPhoto();
}


// Submit directly to the private Apps Script web app.
// A separate Google receipt page reports the result.

function submitToBackend(action, payload) {

  if (receiptWindow && !receiptWindow.closed) {
    receiptWindow.close();
  }

  receiptWindow = window.open(
    'about:blank',
    'SantaReceipt'
  );

  if (!receiptWindow) {

    alert(
      'Please allow pop-ups in Safari, then try again.'
    );

    return false;
  }

  pendingRequest = {
    action: action,
    photoId: photoId
  };

  const form = document.createElement('form');

  form.method = 'POST';
  form.action = BACKEND_URL;
  form.target = 'SantaReceipt';
  form.style.display = 'none';

  const fields = {
    action: action,
    payload: JSON.stringify(payload)
  };

  Object.entries(fields).forEach(([key, value]) => {

    const input = document.createElement('input');

    input.type = 'hidden';
    input.name = key;
    input.value = value;

    form.appendChild(input);
  });

  document.body.appendChild(form);

  form.submit();

  form.remove();

  return true;
}


function uploadPhoto() {

  if (!photoData || !photoId) return;

  const status =
    document.getElementById('uploadStatus');

  status.textContent =
    'Submitting photo. Check the Google receipt ' +
    'page to verify that it was saved.';

  const submitted = submitToBackend('savePhoto', {
    photoId: photoId,
    template: 'vertical',
    image: photoData
  });

  if (!submitted) {

    status.textContent =
      'Upload could not start. Allow pop-ups and retry.';
  }
}


function showPhoneScreen() {

  if (!photoId) return;

  document.getElementById('phoneNumber').value = '';

  document.getElementById('phoneStatus').textContent =
    'Your number will only be used for photo delivery.';

  showScreen('phone');
}


function submitPhone() {

  let phone = document.getElementById('phoneNumber')
    .value.replace(/\D/g, '');

  if (phone.length === 11 && phone.startsWith('1')) {
    phone = phone.substring(1);
  }

  const status =
    document.getElementById('phoneStatus');

  if (phone.length !== 10) {

    status.textContent =
      'Please enter a valid 10-digit phone number.';

    return;
  }

  status.textContent =
    'Submitting your request. Check the Google receipt.';

  const submitted = submitToBackend('savePhoneNumber', {
    photoId: photoId,
    phone: phone
  });

  if (!submitted) {

    status.textContent =
      'Request could not start. Please allow pop-ups.';
  }
}


// Receipt messages are optional. Safari or Google
// may prevent cross-window messaging.
// The Google receipt remains the source of truth.

window.addEventListener('message', event => {

  if (
    event.origin !== 'https://script.google.com' &&
    !/^https:\/\/[a-zA-Z0-9-]+-script\.googleusercontent\.com$/
      .test(event.origin)
  ) {
    return;
  }

  const data = event.data;

  if (
    !data ||
    data.type !== 'SANTA_RECEIPT' ||
    !pendingRequest ||
    data.photoId !== photoId ||
    data.action !== pendingRequest.action
  ) {
    return;
  }

  if (data.action === 'savePhoto') {

    uploadConfirmed = data.success === true;

    document.getElementById('uploadStatus')
      .textContent = uploadConfirmed
        ? 'Your photo was successfully saved!'
        : 'Upload failed. Please retry.';

    document.getElementById('retryButton')
      .hidden = uploadConfirmed;

  } else if (data.action === 'savePhoneNumber') {

    document.getElementById('phoneStatus')
      .textContent = data.success
        ? 'Your Send Later request was recorded!'
        : 'Request failed. Verify the photo upload first.';

    if (data.success) {
      showScreen('complete');
    }
  }
});


async function downloadPhoto() {

  if (!photoData) return;

  const link = document.createElement('a');

  link.href = photoData;

  link.download =
    'Breakfast-with-Santa-' + photoId + '.jpg';

  document.body.appendChild(link);

  link.click();

  link.remove();
}


function finishSession() {

  if (!uploadConfirmed) {

    const proceed = confirm(
      'Have you checked the Google receipt and ' +
      'confirmed that your photo was saved?'
    );

    if (!proceed) return;
  }

  showScreen('complete');
}


function startOver() {

  sessionVersion++;

  clearInterval(countdownTimer);

  countdownTimer = null;

  stopCamera();

  if (receiptWindow && !receiptWindow.closed) {
    receiptWindow.close();
  }

  photoData = null;
  photoId = null;
  uploadConfirmed = false;
  pendingRequest = null;

  document.getElementById('phoneNumber').value = '';

  document.getElementById('countdown').textContent = '';

  document.getElementById('reviewPhoto')
    .removeAttribute('src');

  document.getElementById('deliveryPhoto')
    .removeAttribute('src');

  document.getElementById('retryButton').hidden = false;

  canvas.width = 1;
  canvas.height = 1;

  showScreen('welcome');
}


function getHelp() {

  alert(
    'Please ask a Broadstone Vintage Park ' +
    'event attendant for assistance.'
  );
}


// Decorative snowfall

for (let i = 0; i < 20; i++) {

  const snow = document.createElement('div');

  snow.className = 'snowflake';
  snow.textContent = '❄';

  snow.style.left = Math.random() * 100 + 'vw';

  snow.style.fontSize =
    (8 + Math.random() * 15) + 'px';

  snow.style.animationDuration =
    (8 + Math.random() * 12) + 's';

  snow.style.animationDelay =
    (-Math.random() * 15) + 's';

  document.body.appendChild(snow);
}

</script>

</body>
</html>
