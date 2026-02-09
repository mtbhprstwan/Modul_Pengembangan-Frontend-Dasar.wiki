Tailwind CSS adalah framework CSS modern yang mengusung pendekatan utility-first. Dari pada menulis CSS kustom dalam jumlah besar, Tailwind menyediakan class utilitas kecil yang dapat langsung digunakan di HTML atau JSX/TSX untuk membangun UI dengan cepat, konsisten, dan mudah dipelihara.
1. Utility-first CSS
Pendekatan utility-first CSS berarti setiap class memiliki satu tanggung jawab spesifik, seperti mengatur margin, padding, warna, font, atau layout.
Contoh:
<div class="p-4 bg-blue-600 text-white rounded">
  Hello Tailwind
</div>

Perbandingan dengan CSS Konvensional
<html>
<body>
<!--StartFragment--><html><head></head><body>
CSS Konvensional | Tailwind CSS
-- | --
Banyak file CSS | Hampir tanpa file CSS
Naming class manual | Class utilitas siap pakai
Sulit refactor | Mudah refactor
CSS terpisah dari komponen | Styling dekat dengan komponen

</body></html><!--EndFragment-->
</body>
</html>