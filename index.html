<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gõ chữ</title>
<style>
  html, body { margin: 0; height: 100%; background: #000; color: #ddd; font: 16px/1.6 monospace; }
  #man { box-sizing: border-box; height: 100%; overflow-y: auto; padding: 16px; white-space: pre-wrap; }
  #man::after { content: "▋"; }
</style>
</head>
<body>
<div id="man">Chạm để bắt đầu
</div>
<script>
const TOC_DO = 60; // mili giây mỗi ký tự, nhỏ hơn = gõ nhanh hơn

// [giây bắt đầu, "chữ"]  -  "" là dòng trống
const DONG = [
  [0.0, "Đưa anh đi về không đâu"],
  [1.6, "Cao xa và nông sâu"],
  [3.1, "Song song đi kề khoác tay như thể chưa bao giờ quen nhau"],
  [6.0, "Đằng sau hai đường song song"],
  [6.5, "Đéo biết sống được bao lâu"],
  [8.5, "Thu chân vào bên trong em ở nơi đâu nhắn được hai câu"],
  [10.1, ""],
  [12.7, "We ain't got no problem"],
  [13.1, "Unless you wanna have some"],
  [15.1, "We only got no problem"],
  [16.6, "'Cuz nothing ever happened"],
  [18.6, ""],
  [19.8, "We ain't got no problem"],
  [20.1, "Unless you wanna have some"],
  [21.6, "We only got no problem"],
  [23.6, "'Cuz nothing ever happened"],
];

const man = document.getElementById('man');
const cho = ms => new Promise(r => setTimeout(r, ms));
let dangChay = false;

document.body.onclick = async () => {
  if (dangChay) return;
  dangChay = true;
  man.textContent = '';
  const batDau = Date.now();
  for (const [giay, chu] of DONG) {
    await cho(Math.max(0, batDau + giay * 1000 - Date.now()));
    for (const kyTu of chu) {
      man.append(kyTu);
      man.scrollTop = man.scrollHeight;
      await cho(TOC_DO);
    }
    man.append('\n');
  }
  dangChay = false;
};
</script>
</body>
</html>
