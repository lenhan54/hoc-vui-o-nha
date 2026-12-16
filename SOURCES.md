# Nguồn bài học, hình và giọng — lấy từ app mã nguồn mở

Ngày lấy: 16/12/2026. App chỉ cho bé học ở nhà, không thương mại.
Phần của nhà mình chỉ là vỏ web, xếp buổi học, chữ hướng dẫn tiếng Việt cho bố mẹ, nút Con đọc và đo kết quả. Không tự tạo bài học, câu, truyện hay giọng.

## GCompris (KDE)

- Bài: Colors Level 1 (`src/activities/colors/colors.js`, GPL-3.0-or-later), Enumerate Level 1 (`src/activities/enumerate/resource/1/Data.qml`, GPL-3.0-or-later; đếm tối đa 4 quả, một loại quả), Click on Letter Level 1 (`src/activities/click_on_letter/resource/levels-en.json`: a e i o u y).
- Hình: `src/activities/colors/resource/{yellow,black,green,red,white,blue}_duck.svg`, `src/activities/enumerate/resource/apple.svg` (apple.svg ghi CC BY-SA 4.0, Timothée Giet).
- Giọng: gói en_US https://cdn.kde.org/gcompris/data3/voices-ogg/voices-en_US-2026-07-28-15-07-14.rcc
  sha256 gói gốc: ed88033477018095e7849cfa4b827a64c0ae673e8ec6035d66cbb3b07622d8f6 (đã tự kiểm khi tải).
  Giấy phép gói giọng GCompris theo bản phân phối: hỗn hợp GPL-2.0-or-later, GPL-3.0-or-later, CC-BY-SA và giấy phép tự do khác; kho từ words từ Art4Apps CC BY-SA. Giữ nguyên clip, không sửa nội dung.
- Clip đã trích (đường dẫn trong gói -> file trong repo, sha256):
  - en_US/colors/yellow.ogg -> audio/gcompris/colors-yellow.ogg (10741 byte, sha256 1463e084b4c7b12dd35c79fcd85b35f2c4ea4bf3febc909238e49a728ae75b8f)
  - en_US/colors/black.ogg -> audio/gcompris/colors-black.ogg (12195 byte, sha256 7582518be7fa5e73b471f033c43953b70077a4fafc226210d7f388315f592598)
  - en_US/colors/green.ogg -> audio/gcompris/colors-green.ogg (9293 byte, sha256 cb0c0da823267d11a981d9cc4894a7cb64ef6261cfd3bfee2b442a7d51ce5bef)
  - en_US/colors/red.ogg -> audio/gcompris/colors-red.ogg (10653 byte, sha256 cbed6d2ceb294262aae9dd0f94473d3689b6db887498fe0ba23d896d212f5843)
  - en_US/colors/white.ogg -> audio/gcompris/colors-white.ogg (8452 byte, sha256 a8b1e04c4f16e29737b7f98275ba8397ff94bce5ad541ec20771014fff1e911f)
  - en_US/colors/blue.ogg -> audio/gcompris/colors-blue.ogg (9968 byte, sha256 9b4c4d1d851b0bdd6cdc024f1553546c8e483e37ca21674662950b0388a5b9fc)
  - en_US/misc/click_on_letter.ogg -> audio/gcompris/misc-click_on_letter.ogg (13730 byte, sha256 c9166e70ac0551facbc67af6dff6cab13b205a9c4a5d5ee64d65bb9ec3786e51)
  - en_US/misc/good.ogg -> audio/gcompris/misc-good.ogg (10902 byte, sha256 96a005a9e5e5a299f4b688bc0db7f2e03be71e0953d92cf3187e1f5fe0ece7fa)
  - en_US/misc/great.ogg -> audio/gcompris/misc-great.ogg (7432 byte, sha256 5957a40d851f7b70f78fd6f200de8c3fee8cb34ed3de258ef2eabcfef662ec5d)
  - en_US/misc/try_again.ogg -> audio/gcompris/misc-try_again.ogg (11953 byte, sha256 1274f6160970c6f3651d3325da9191e08bc669f6fb1d5a7d9f943b9adfeba119)
  - en_US/misc/welcome.ogg -> audio/gcompris/misc-welcome.ogg (20665 byte, sha256 5a25d436ca7239341ef8ecf1491f5639e0729adea38a5088d16b9cd064e3bbad)
  - en_US/intro/colors.ogg -> audio/gcompris/intro-colors.ogg (18130 byte, sha256 4362c81a0dfeb95321e0da562ee12ef64a6a57f82f3ea01b50b59e5b2385ffbe)
  - en_US/intro/enumerate.ogg -> audio/gcompris/intro-enumerate.ogg (46321 byte, sha256 531174545bbb83ba292728397c3a2a9f4f825b95ace1b5baa4ab848e38ef4321)
  - en_US/intro/click_on_letter.ogg -> audio/gcompris/intro-click_on_letter.ogg (42468 byte, sha256 110f9eed339d93db83b846eaa78c323b3715be181f631536c8c641dac64f99fe)
  - en_US/alphabet/U0061.ogg -> audio/gcompris/alphabet-U0061.ogg (8449 byte, sha256 41b716c09aa0fe7a666bb6ce524b1ae1e6d77862bab4d17195e526a1f73b2375)
  - en_US/alphabet/U0065.ogg -> audio/gcompris/alphabet-U0065.ogg (6927 byte, sha256 bb902b7aece752e55d65c09994f2bc7eeb56e7e5dc4f224b4bdb7dcf4fda919f)
  - en_US/alphabet/U0069.ogg -> audio/gcompris/alphabet-U0069.ogg (9314 byte, sha256 c74338398d758851064b789517ca419aa1b8e3795f44b3a3dfd82c4df1d5296e)
  - en_US/alphabet/U006F.ogg -> audio/gcompris/alphabet-U006F.ogg (7565 byte, sha256 d90ad73be0622362afa9af0aecaf7f27342d67c2f7654665d16d906e726eccd7)
  - en_US/alphabet/U0075.ogg -> audio/gcompris/alphabet-U0075.ogg (7780 byte, sha256 f9069c35f494bda7a3dbf2a8d6c2e76d4f146a700bc30fd676ac6bb4ba55d024)
  - en_US/alphabet/U0079.ogg -> audio/gcompris/alphabet-U0079.ogg (11153 byte, sha256 c0bf5fedceafb617e49190e0e90f7acc36b8d9154288c4f1fc1f4907d6b45898)
  - en_US/alphabet/U0031.ogg -> audio/gcompris/alphabet-U0031.ogg (7263 byte, sha256 54444be76bb322f720ab17c55e9df35ddd36d252599e006fbe9fd6a81905abec)
  - en_US/alphabet/U0032.ogg -> audio/gcompris/alphabet-U0032.ogg (7971 byte, sha256 5c6739959bc4abfd877c361ee92faa06b357971088d2c171ea05b232f3caad0d)
  - en_US/alphabet/U0033.ogg -> audio/gcompris/alphabet-U0033.ogg (9900 byte, sha256 e4e83111678ec86ca6edfff99c9be14ce01ac15afa3863a8863aa8995ee94ffb)
  - en_US/alphabet/U0034.ogg -> audio/gcompris/alphabet-U0034.ogg (9783 byte, sha256 c459c59763014f9badfa75f4fe1f06aa0168ec6b8829bfffdc3f40259e8dd085)
  - en_US/words/sun.ogg -> audio/gcompris/words-sun.ogg (9344 byte, sha256 ac8e8deb891e169d5b25f1710270c28b4fce7df053ace292f721f41f19633d96)
  - en_US/words/ant.ogg -> audio/gcompris/words-ant.ogg (10665 byte, sha256 264d4e9ca08ba34a56fd093d53fb0f1aac4bce487b4de562d75ea047df6d4ef2)
  - en_US/words/net.ogg -> audio/gcompris/words-net.ogg (10138 byte, sha256 dfffed9eba864b23e9d3c55767706600f5dceb656dfa0a28047bd5db6d72e841)
  - en_US/words/apple.ogg -> audio/gcompris/words-apple.ogg (10823 byte, sha256 b8dac1c5b76bfe797caf5dcbeb5597fe58cd40352c98c05e8a4f0d9f66cbe943)
  - en_US/words/duck.ogg -> audio/gcompris/words-duck.ogg (11445 byte, sha256 c28e1562574b1cb41e2062a88fe072a4529555830bcffb717d18510e2dd45e2f)
  - en_US/words/cat.ogg -> audio/gcompris/words-cat.ogg (12670 byte, sha256 cec36cde68c435f2b495af61c87c87c749c7fcdf0c3825e5fa88e53dad314d54)
  - en_US/words/dog.ogg -> audio/gcompris/words-dog.ogg (11713 byte, sha256 6b0ac1172fef1b35b0428ffe11f17ef46f006c49ef453ae723db7300f99e3fa8)

## Buzzphonics (hellodeborahuk/buzzphonics, MIT, Copyright 2022 Debbie Dann)

- Bài: Phase Two trong `src/components/Sounds.js` / `PhaseTwo.js`, 6 âm đầu s a t p i n với từ gợi nhớ sun, ant, tap, penguin, igloo, net.
- Âm: `public/sounds/{s,a,t,p,i,n}.m4a` lấy nguyên file. Icon Flaticon/Freepik của app gốc không lấy vì giấy phép riêng.
- sha256:
  - audio/buzzphonics/a.m4a sha256 5ba2a50bd9ef5c06e5f4ee418a52a3e14dc3f201cf58a939bff8e97192376326
  - audio/buzzphonics/i.m4a sha256 fd02de038dbb219fcabe2bd60184562671926c6cd3e1e671d702d5c99582aede
  - audio/buzzphonics/n.m4a sha256 8d4bf46c1409fb084da034265560a0dc4aea51c401ed05b44ed39c99f28ff110
  - audio/buzzphonics/p.m4a sha256 83ad47c0f4cf544575850a3e117d6d7337be94e20431e63fed505b97cf6eb347
  - audio/buzzphonics/s.m4a sha256 9cf75bbb7844dea796c953da59fb4be35b7d6b4ad67e6fbbb71ebd7a7d1da9ed
  - audio/buzzphonics/t.m4a sha256 1764fed487d8bcb93b43f3491636c3309aa7f357aaf42c8a5e2f7dd75aba06ea

## Đã bỏ vì không có nguồn

- Truyện ngắn tự viết và câu nói mẫu tự viết của prototype trước: bỏ.
- Giọng máy trình duyệt và giọng TTS tự tạo: bỏ, không dùng.
- Bài đếm/hình tự chế trước đây: thay bằng Enumerate và Click on Letter gốc GCompris.

- Clip GCompris .ogg được chuyển định dạng sang .m4a (AAC) để Safari/iPhone phát được; nội dung giọng giữ nguyên của GCompris, không tạo giọng mới.

## Chấm đọc (nhận giọng nói)

- Whisper của OpenAI, giấy phép Apache-2.0; bản dùng trong app là
  `Xenova/whisper-tiny.en` dạng quantized q8 (encoder khoảng 10,1 MB,
  decoder khoảng 30,7 MB, tổng khoảng 41 MB tải lần đầu), chạy ngay
  trong trình duyệt, giọng bé không gửi lên máy chủ nào.
- Thư viện chạy model: Transformers.js của Hugging Face
  (`@huggingface/transformers`, giấy phép Apache-2.0), nạp từ CDN
  jsdelivr. Model được trình duyệt giữ cache sau lần tải đầu.
- Điểm phần trăm là mức giống giữa từ máy nghe được và từ mẫu,
  chỉ tham khảo, chưa phải chấm từng âm.
