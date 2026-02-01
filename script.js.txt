const video = document.getElementById("video");
const startBtn = document.getElementById("startBtn");
const countdownEl = document.getElementById("countdown");
const stripCanvas = document.getElementById("stripCanvas");
const ctx = stripCanvas.getContext("2d");
const bwToggle = document.getElementById("bwToggle");
const downloadBtn = document.getElementById("downloadBtn");
const shareBtn = document.getElementById("shareBtn");
const actions = document.getElementById("actions");

let isBW = false;

// Camera access
navigator.mediaDevices.getUserMedia({ video: true })
  .then(stream => {
    video.srcObject = stream;
  });

// B&W toggle
bwToggle.addEventListener("change", () => {
  isBW = bwToggle.checked;
  video.classList.toggle("bw", isBW);
});

// Countdown function
function countdown(seconds) {
  return new Promise(resolve => {
    countdownEl.classList.remove("hidden");
    let count = seconds;
    countdownEl.textContent = count;

    const interval = setInterval(() => {
      count--;
      if (count === 0) {
        clearInterval(interval);
        countdownEl.classList.add("hidden");
        resolve();
      } else {
        countdownEl.textContent = count;
      }
    }, 1000);
  });
}

// Capture photo
function capturePhoto(yPosition) {
  ctx.filter = isBW ? "grayscale(100%)" : "none";
  ctx.drawImage(video, 0, yPosition, stripCanvas.width, 300);
}

// Start photobooth
startBtn.addEventListener("click", async () => {
  startBtn.disabled = true;
  actions.classList.add("hidden");
  ctx.clearRect(0, 0, stripCanvas.width, stripCanvas.height);

  for (let i = 0; i < 4; i++) {
    await countdown(3);
    capturePhoto(i * 300);
    await new Promise(r => setTimeout(r, 500));
  }

  stripCanvas.classList.remove("hidden");
  actions.classList.remove("hidden");

  const imageURL = stripCanvas.toDataURL("image/png");
  downloadBtn.href = imageURL;

  startBtn.disabled = false;
});

// Share (mobile)
shareBtn.addEventListener("click", async () => {
  if (!navigator.share) {
    alert("Sharing not supported. Please save the photo.");
    return;
  }

  stripCanvas.toBlob(async blob => {
    const file = new File([blob], "photobooth.png", { type: "image/png" });
    await navigator.share({
      files: [file],
      title: "Photobooth",
    });
  });
});