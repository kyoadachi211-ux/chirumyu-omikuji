<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ちるみゅー新春おみくじ 2027</title>
<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  min-height: 100vh;
  font-family: "Hiragino Kaku Gothic ProN", "Yu Gothic", sans-serif;
  background: #fff8e9;
  color: #503525;
  text-align: center;
  padding: 24px 16px 40px;
}

.container {
  max-width: 480px;
  margin: 0 auto;
  background: #fffdf7;
  border: 3px solid #bd3932;
  border-radius: 22px;
  padding: 28px 20px;
  box-shadow: 0 6px 0 #e5c9a8;
}

.top {
  color: #b52e2e;
  font-size: 14px;
  letter-spacing: 4px;
  font-weight: bold;
}

h1 {
  font-size: 29px;
  line-height: 1.5;
  color: #b52e2e;
  margin: 12px 0;
}

.subtitle {
  font-size: 14px;
  line-height: 1.8;
  margin-bottom: 22px;
}

.illustration {
  font-size: 58px;
  margin: 12px 0;
}

button {
  border: none;
  cursor: pointer;
  font-family: inherit;
}

#drawButton {
  background: #bd3932;
  color: white;
  border-radius: 50px;
  padding: 17px 30px;
  font-size: 19px;
  font-weight: bold;
  box-shadow: 0 5px 0 #82221e;
  width: 100%;
  max-width: 290px;
  margin: 12px auto;
}

#drawButton:active {
  transform: translateY(4px);
  box-shadow: 0 1px 0 #82221e;
}

#result {
  display: none;
  margin-top: 26px;
  padding: 22px 14px;
  background: #fff4d9;
  border: 2px dashed #d4a34e;
  border-radius: 16px;
}

#result.show {
  display: block;
  animation: appear 0.5s ease;
}

@keyframes appear {
  from { opacity: 0; transform: translateY(12px) scale(.96); }
  to { opacity: 1; transform: translateY(0) scale(1); }
}

.fortune {
  color: #bd3932;
  font-size: 38px;
  font-weight: bold;
  margin: 5px 0 14px;
}

.message {
  font-size: 15px;
  line-height: 1.9;
  white-space: pre-line;
}

.lucky {
  margin-top: 16px;
  padding-top: 13px;
  border-top: 1px solid #dfc58e;
  font-size: 14px;
  line-height: 2;
}

#againButton {
  background: #d79b35;
  color: white;
  border-radius: 30px;
  padding: 13px 25px;
  font-size: 16px;
  font-weight: bold;
  margin-top: 18px;
}

.footer {
  margin-top: 26px;
  font-size: 12px;
  color: #967b65;
  line-height: 1.8;
}
</style>
</head>

<body>
<div class="container">

  <div class="top">HAPPY NEW YEAR 2027</div>

  <div class="illustration">🎍 🐎 🎍</div>

  <h1>ちるみゅー<br>新春おみくじ</h1>

  <div class="subtitle">
    あけましておめでとう！<br>
    2027年、どんな一年になるかな？<br>
    さっそく運勢を占ってみよう！
  </div>

  <button id="drawButton" type="button">
    🎊 おみくじを引く！
  </button>

  <div id="result" aria-live="polite">
    <div style="font-size:14px;">今年のあなたの運勢は……</div>
    <div class="fortune" id="fortune"></div>
    <div class="message" id="message"></div>
    <div class="lucky" id="lucky"></div>
    <button id="againButton" type="button">
      🔄 もう一度引く！
    </button>
  </div>

  <div class="footer">
    今年も、いっぱい遊んで、いっぱい笑おう！<br>
    篠山チルドレンズミュージアム
  </div>

</div>

<script>
(function () {
  const fortunes = [
    {
      name: "大吉",
      message: "最高の一年になりそう！\n新しいことにもどんどん挑戦してみよう。\n思いきって一歩踏み出せば、素敵な出会いが待っているかも！",
      item: "チャレンジする気持ち",
      color: "赤"
    },
    {
      name: "中吉",
      message: "毎日の小さな発見が、大きな宝物になる一年。\n身近な自然や人との時間を大切にしてみよう！",
      item: "お気に入りの場所",
      color: "黄色"
    },
    {
      name: "小吉",
      message: "焦らず、自分のペースで進めば大丈夫。\nゆっくりでも、昨日の自分より一歩前へ！",
      item: "笑顔",
      color: "緑"
    },
    {
      name: "吉",
      message: "誰かと一緒に過ごす時間に幸運あり！\n友だちや家族と、楽しい思い出をいっぱい作ろう。",
      item: "大切な人",
      color: "オレンジ"
    },
    {
      name: "末吉",
      message: "これから運気がどんどん上向きに！\n失敗も新しい発見のチャンス。何事も楽しんでみよう！",
      item: "好奇心",
      color: "青"
    },
    {
      name: "大大吉",
      message: "びっくりするような幸運がやってくる予感！\nやってみたいことは、今年こそ思いきって挑戦だ！",
      item: "冒険心",
      color: "金色"
    }
  ];

  const drawButton = document.getElementById("drawButton");
  const againButton = document.getElementById("againButton");
  const result = document.getElementById("result");
  const fortune = document.getElementById("fortune");
  const message = document.getElementById("message");
  const lucky = document.getElementById("lucky");

  let previous = -1;

  function drawOmikuji() {
    let index;

    do {
      index = Math.floor(Math.random() * fortunes.length);
    } while (index === previous && fortunes.length > 1);

    previous = index;

    const selected = fortunes[index];

    fortune.textContent = selected.name;
    message.textContent = selected.message;
    lucky.innerHTML =
      "✨ ラッキーアイテム： " + selected.item +
      "<br>🎨 ラッキーカラー： " + selected.color;

    result.classList.remove("show");

    void result.offsetWidth;

    result.classList.add("show");
    result.scrollIntoView({
      behavior: "smooth",
      block: "nearest"
    });
  }

  drawButton.addEventListener("click", drawOmikuji);
  againButton.addEventListener("click", drawOmikuji);
})();
</script>

</body>
</html>
