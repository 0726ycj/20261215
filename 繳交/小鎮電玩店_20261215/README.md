---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

:::info
🌐 **作品網站（可直接執行）**：https://0726ycj.github.io/20261215/
📦 **程式碼壓縮檔下載**：https://0726ycj.github.io/20261215/%E7%B9%B3%E4%BA%A4/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261215/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261215_%E7%A8%8B%E5%BC%8F%E7%A2%BC.zip
💻 **GitHub 原始碼**：https://github.com/0726ycj/20261215
📝 **HackMD 筆記**：https://hackmd.io/@0726ycj/SJBcuLG0x7x
:::

## 詢問AI_1

> 求助（三句話問題描述）｜結果：成功｜2026/12/15 10:25:22

:::success
```tex!
【接續修改】延續上一次的程式，這次只修改下面的內容，其他已完成的功能保持不變。
【問題描述】希望題目可以更多元
【目前的程式】（index.html）
'''
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>電玩店挑戰 - 接星星</title>
  <style>
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #120822;
    }
    canvas {
      display: block;
    }
  </style>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.9.0/p5.min.js"></script>
</head>
<body>
  <script>
    let playerX;
    let score = 0;
    const TARGET_SCORE = 3;
    let stars = [];
    let cleared = false;

    function setup() {
      createCanvas(windowWidth, windowHeight);
      playerX = width / 2;
      for (let i = 0; i < 3; i++) {
        stars.push(createStar());
      }
    }

    function createStar() {
      return {
        x: random(40, width - 40),
        y: random(-300, -40),
        speed: random(3.5, 6.2),
        size: 28
      };
    }

    function draw() {
      background(22, 10, 42);

      // 移動板子（支援左右方向鍵、A/D、滑鼠或手指拖曳）
      if (keyIsDown(LEFT_ARROW) || keyIsDown(65)) playerX -= 8;
      if (keyIsDown(RIGHT_ARROW) || keyIsDown(68)) playerX += 8;
      if (mouseIsPressed) playerX = lerp(playerX, mouseX, 0.25);
      playerX = constrain(playerX, 55, width - 55);

      // 繪製接取平台
      noStroke();
      fill(255, 102, 196);
      rectMode(CENTER);
      rect(playerX, height - 70, 110, 20, 10);

      // 更新並繪製掉落星星
      for (let s of stars) {
        s.y += s.speed;

        fill(255, 225, 90);
        circle(s.x, s.y, s.size);

        // 碰撞判定
        if (
          !cleared &&
          abs(s.x - playerX) < 62 &&
          abs(s.y - (height - 70)) < 24
        ) {
          score++;
          Object.assign(s, createStar());

          if (score >= TARGET_SCORE) {
            cleared = true;
            // 通知外層 3D 小鎮過關並傳回分數
            setTimeout(() => {
              window.parent.postMessage({ type: "game-cleared", score }, "*");
            }, 400);
          }
        } else if (s.y > height + 30) {
          Object.assign(s, createStar());
        }
      }

      // 介面文字
      fill(255);
      textAlign(LEFT, TOP);
      textSize(22);
      text(`得分：${score} / ${TARGET_SCORE}`, 24, 24);
      textSize(15);
      fill(220, 195, 245);
      text("操作：← → 或 A / D（手機可直接觸控拖曳）｜按 ESC 離開", 24, 56);

      if (cleared) {
        fill(255, 130, 215);
        textAlign(CENTER, CENTER);
        textSize(36);
        text("過關！正在離開電玩店...", width / 2, height / 2);
      }
    }

    function keyPressed() {
      if (keyCode === ESCAPE) {
        window.parent.postMessage({ type: "game-exit" }, "*");
      }
    }

    function windowResized() {
      resizeCanvas(windowWidth, windowHeight);
    }
  </script>
</body>
</html>
'''

【回覆方式】
請先用白話說明可能的原因，再修正；提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明問題出在哪裡、你改了什麼。
```
:::

## 詢問後_程式碼_1
::::spoiler 按下顯示_程式碼_1
:::info
（這次沒有修改程式檔）
:::
::::

![貼圖_1]()

---

## 詢問AI_2

> 求助（三句話問題描述）｜結果：成功｜2026/12/15 11:14:54

:::success
```tex!
【接續修改】延續上一次的程式，這次只修改下面的內容，其他已完成的功能保持不變。
【問題描述】希望題目可以更多元
【目前的程式】（小鎮電玩店_20261215.md）
'''
---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

## 詢問AI_1

> 求助（三句話問題描述）｜結果：成功｜2026/12/15 10:25:22

:::success
'''tex!
【接續修改】延續上一次的程式，這次只修改下面的內容，其他已完成的功能保持不變。
【問題描述】希望題目可以更多元
【目前的程式】（index.html）
'''
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>電玩店挑戰 - 接星星</title>
  <style>
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #120822;
    }
    canvas {
      display: block;
    }
  </style>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.9.0/p5.min.js"></script>
</head>
<body>
  <script>
    let playerX;
    let score = 0;
    const TARGET_SCORE = 3;
    let stars = [];
    let cleared = false;

    function setup() {
      createCanvas(windowWidth, windowHeight);
      playerX = width / 2;
      for (let i = 0; i < 3; i++) {
        stars.push(createStar());
      }
    }

    function createStar() {
      return {
        x: random(40, width - 40),
        y: random(-300, -40),
        speed: random(3.5, 6.2),
        size: 28
      };
    }

    function draw() {
      background(22, 10, 42);

      // 移動板子（支援左右方向鍵、A/D、滑鼠或手指拖曳）
      if (keyIsDown(LEFT_ARROW) || keyIsDown(65)) playerX -= 8;
      if (keyIsDown(RIGHT_ARROW) || keyIsDown(68)) playerX += 8;
      if (mouseIsPressed) playerX = lerp(playerX, mouseX, 0.25);
      playerX = constrain(playerX, 55, width - 55);

      // 繪製接取平台
      noStroke();
      fill(255, 102, 196);
      rectMode(CENTER);
      rect(playerX, height - 70, 110, 20, 10);

      // 更新並繪製掉落星星
      for (let s of stars) {
        s.y += s.speed;

        fill(255, 225, 90);
        circle(s.x, s.y, s.size);

        // 碰撞判定
        if (
          !cleared &&
          abs(s.x - playerX) < 62 &&
          abs(s.y - (height - 70)) < 24
        ) {
          score++;
          Object.assign(s, createStar());

          if (score >= TARGET_SCORE) {
            cleared = true;
            // 通知外層 3D 小鎮過關並傳回分數
            setTimeout(() => {
              window.parent.postMessage({ type: "game-cleared", score }, "*");
            }, 400);
          }
        } else if (s.y > height + 30) {
          Object.assign(s, createStar());
        }
      }

      // 介面文字
      fill(255);
      textAlign(LEFT, TOP);
      textSize(22);
      text(`得分：${score} / ${TARGET_SCORE}`, 24, 24);
      textSize(15);
      fill(220, 195, 245);
      text("操作：← → 或 A / D（手機可直接觸控拖曳）｜按 ESC 離開", 24, 56);

      if (cleared) {
        fill(255, 130, 215);
        textAlign(CENTER, CENTER);
        textSize(36);
        text("過關！正在離開電玩店...", width / 2, height / 2);
      }
    }

    function keyPressed() {
      if (keyCode === ESCAPE) {
        window.parent.postMessage({ type: "game-exit" }, "*");
      }
    }

    function windowResized() {
      resizeCanvas(windowWidth, windowHeight);
    }
 
'''

【回覆方式】
請先用白話說明可能的原因，再修正；提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明問題出在哪裡、你改了什麼。
```
:::

## 詢問後_程式碼_2
::::spoiler 按下顯示_程式碼_2
:::info
（這次沒有修改程式檔）
:::
::::

![貼圖_2]()

---

## 詢問AI_3

> 求助（三句話問題描述）｜結果：成功｜2026/12/15 11:16:13

:::success
```tex!
【接續修改】延續上一次的程式，這次只修改下面的內容，其他已完成的功能保持不變。
【問題描述】希望題目可以更多元
【目前的程式】（小鎮電玩店_20261215.md）
'''
---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

## 詢問AI_1

> 求助（三句話問題描述）｜結果：成功｜2026/12/15 10:25:22

:::success
'''tex!
【接續修改】延續上一次的程式，這次只修改下面的內容，其他已完成的功能保持不變。
【問題描述】希望題目可以更多元
【目前的程式】（index.html）
'''
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>電玩店挑戰 - 接星星</title>
  <style>
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #120822;
    }
    canvas {
      display: block;
    }
  </style>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.9.0/p5.min.js"></script>
</head>
<body>
  <script>
    let playerX;
    let score = 0;
    const TARGET_SCORE = 3;
    let stars = [];
    let cleared = false;

    function setup() {
      createCanvas(windowWidth, windowHeight);
      playerX = width / 2;
      for (let i = 0; i < 3; i++) {
        stars.push(createStar());
      }
    }

    function createStar() {
      return {
        x: random(40, width - 40),
        y: random(-300, -40),
        speed: random(3.5, 6.2),
        size: 28
      };
    }

    function draw() {
      background(22, 10, 42);

      // 移動板子（支援左右方向鍵、A/D、滑鼠或手指拖曳）
      if (keyIsDown(LEFT_ARROW) || keyIsDown(65)) playerX -= 8;
      if (keyIsDown(RIGHT_ARROW) || keyIsDown(68)) playerX += 8;
      if (mouseIsPressed) playerX = lerp(playerX, mouseX, 0.25);
      playerX = constrain(playerX, 55, width - 55);

      // 繪製接取平台
      noStroke();
      fill(255, 102, 196);
      rectMode(CENTER);
      rect(playerX, height - 70, 110, 20, 10);

      // 更新並繪製掉落星星
      for (let s of stars) {
        s.y += s.speed;

        fill(255, 225, 90);
        circle(s.x, s.y, s.size);

        // 碰撞判定
        if (
          !cleared &&
          abs(s.x - playerX) < 62 &&
          abs(s.y - (height - 70)) < 24
        ) {
          score++;
          Object.assign(s, createStar());

          if (score >= TARGET_SCORE) {
            cleared = true;
            // 通知外層 3D 小鎮過關並傳回分數
            setTimeout(() => {
              window.parent.postMessage({ type: "game-cleared", score }, "*");
            }, 400);
          }
        } else if (s.y > height + 30) {
          Object.assign(s, createStar());
        }
      }

      // 介面文字
      fill(255);
      textAlign(LEFT, TOP);
      textSize(22);
      text(`得分：${score} / ${TARGET_SCORE}`, 24, 24);
      textSize(15);
      fill(220, 195, 245);
      text("操作：← → 或 A / D（手機可直接觸控拖曳）｜按 ESC 離開", 24, 56);

      if (cleared) {
        fill(255, 130, 215);
        textAlign(CENTER, CENTER);
        textSize(36);
        text("過關！正在離開電玩店...", width / 2, height / 2);
      }
    }

    function keyPressed() {
      if (keyCode === ESCAPE) {
        window.parent.postMessage({ type: "game-exit" }, "*");
      }
    }

    function windowResized() {
      resizeCanvas(windowWidth, windowHeight);
    }
 
'''

【回覆方式】
請先用白話說明可能的原因，再修正；提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明問題出在哪裡、你改了什麼。
```
:::

## 詢問後_程式碼_3
::::spoiler 按下顯示_程式碼_3
:::info
（這次沒有修改程式檔）
:::
::::

![貼圖_3]()

---

## 詢問AI_4

> 求助（三句話問題描述）｜結果：部分成功｜2026/12/15 11:17:30

:::success
```tex!
【接續修改】延續上一次的程式，這次只修改下面的內容，其他已完成的功能保持不變。
【問題描述】希望題目可以更多元
【目前的程式】（小鎮電玩店_20261215.md）
'''
---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

## 詢問AI_1

> 求助（三句話問題描述）｜結果：成功｜2026/12/15 10:25:22

:::success
'''tex!
【接續修改】延續上一次的程式，這次只修改下面的內容，其他已完成的功能保持不變。
【問題描述】希望題目可以更多元
【目前的程式】（index.html）
'''
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>電玩店挑戰 - 接星星</title>
  <style>
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #120822;
    }
    canvas {
      display: block;
    }
  </style>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.9.0/p5.min.js"></script>
</head>
<body>
  <script>
    let playerX;
    let score = 0;
    const TARGET_SCORE = 3;
    let stars = [];
    let cleared = false;

    function setup() {
      createCanvas(windowWidth, windowHeight);
      playerX = width / 2;
      for (let i = 0; i < 3; i++) {
        stars.push(createStar());
      }
    }

    function createStar() {
      return {
        x: random(40, width - 40),
        y: random(-300, -40),
        speed: random(3.5, 6.2),
        size: 28
      };
    }

    function draw() {
      background(22, 10, 42);

      // 移動板子（支援左右方向鍵、A/D、滑鼠或手指拖曳）
      if (keyIsDown(LEFT_ARROW) || keyIsDown(65)) playerX -= 8;
      if (keyIsDown(RIGHT_ARROW) || keyIsDown(68)) playerX += 8;
      if (mouseIsPressed) playerX = lerp(playerX, mouseX, 0.25);
      playerX = constrain(playerX, 55, width - 55);

      // 繪製接取平台
      noStroke();
      fill(255, 102, 196);
      rectMode(CENTER);
      rect(playerX, height - 70, 110, 20, 10);

      // 更新並繪製掉落星星
      for (let s of stars) {
        s.y += s.speed;

        fill(255, 225, 90);
        circle(s.x, s.y, s.size);

        // 碰撞判定
        if (
          !cleared &&
          abs(s.x - playerX) < 62 &&
          abs(s.y - (height - 70)) < 24
        ) {
          score++;
          Object.assign(s, createStar());

          if (score >= TARGET_SCORE) {
            cleared = true;
            // 通知外層 3D 小鎮過關並傳回分數
            setTimeout(() => {
              window.parent.postMessage({ type: "game-cleared", score }, "*");
            }, 400);
          }
        } else if (s.y > height + 30) {
          Object.assign(s, createStar());
        }
      }

      // 介面文字
      fill(255);
      textAlign(LEFT, TOP);
      textSize(22);
      text(`得分：${score} / ${TARGET_SCORE}`, 24, 24);
      textSize(15);
      fill(220, 195, 245);
      text("操作：← → 或 A / D（手機可直接觸控拖曳）｜按 ESC 離開", 24, 56);

      if (cleared) {
        fill(255, 130, 215);
        textAlign(CENTER, CENTER);
        textSize(36);
        text("過關！正在離開電玩店...", width / 2, height / 2);
      }
    }

    function keyPressed() {
      if (keyCode === ESCAPE) {
        window.parent.postMessage({ type: "game-exit" }, "*");
      }
    }

    function windowResized() {
      resizeCanvas(windowWidth, windowHeight);
    }
 
'''

【回覆方式】
請先用白話說明可能的原因，再修正；提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明問題出在哪裡、你改了什麼。
```
:::

## 詢問後_程式碼_4
::::spoiler 按下顯示_程式碼_4
:::info
（這次沒有修改程式檔）
:::
::::

![貼圖_4]()

---


## 作業檢核清單

> 完成 7 / 8 項（打包時間：2026/12/15 11:26:39）

- [x] 有詢問 AI 的筆記紀錄（4 段）
- [x] 驗收條件全部通過（5 / 5）
- [ ] 筆記有網頁截圖（0 張）
- [x] 反思三題都寫了（3 / 3）
- [x] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [x] 程式每一段都有中文註解　*自行勾選*
- [x] 筆記裡有每一次詢問 AI 的提示和截圖　*自行勾選*
- [x] 繳交資料夾已上傳到學校作業區　*自行勾選*
