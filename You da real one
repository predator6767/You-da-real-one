<!DOCTYPE html>
<html>
<head>
  <title>Will You Be My GF?</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      background: #ffe6f0;
      padding-top: 100px;
    }

    h1 {
      color: #ff4081;
    }

    button {
      font-size: 20px;
      padding: 12px 24px;
      margin: 10px;
      border: none;
      border-radius: 10px;
      cursor: pointer;
    }

    #yesBtn {
      background: #4caf50;
      color: white;
    }

    #noBtn {
      background: #f44336;
      color: white;
      position: absolute;
    }

    #message {
      font-size: 28px;
      color: #ff4081;
      margin-top: 30px;
    }
  </style>
</head>
<body>

<h1>Will You Be My Girlfriend? ❤️</h1>

<button id="yesBtn">Yes 😍</button>
<button id="noBtn">No 😅</button>

<div id="message"></div>

<script>
  const noBtn = document.getElementById("noBtn");
  const yesBtn = document.getElementById("yesBtn");
  const message = document.getElementById("message");

  noBtn.style.left = "55%";
  noBtn.style.top = "50%";

  noBtn.addEventListener("mouseover", () => {
    const x = Math.random() * (window.innerWidth - 100);
    const y = Math.random() * (window.innerHeight - 50);

    noBtn.style.left = `${x}px`;
    noBtn.style.top = `${y}px`;
  });

  yesBtn.addEventListener("click", () => {
    document.body.innerHTML = `
      <h1 style="color:#ff4081;margin-top:150px;">
        Yay! ❤️🥰
      </h1>
      <h2>You've made me the happiest person!</h2>
    `;
  });
</script>

</body>
</html>
