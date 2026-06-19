
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>keuangan kelas</title>
<style>
  body {
    background: linear-gradient(135deg, #11998e 0%, #38ef7d 100%);
    font-family: Arial, sans-serif;
    padding: 20px;
    margin: 0;
  }
.box {
    background: white;
    border-radius: 20px;
    padding: 25px;
    max-width: 420px;
    margin: auto;
    box-shadow: 0 10px 30px rgba(0,0,0,0.3);
  }
  h1 { text-align: center; color: #11998e; }
.duit {
    background: #11998e;
    color: white;
    padding: 20px;
    border-radius: 15px;
    text-align: center;
    margin: 20px 0;
  }
.duit h2 { font-size: 32px; margin: 5px 0; }
.stats {
    display: flex;
    justify-content: space-around;
    margin: 20px 0;
    padding: 15px;
    background: #f0f0f0;
    border-radius: 12px;
  }
.item {
    padding: 12px;
    margin-bottom: 8px;
    border-radius: 10px;
    cursor: pointer;
    display: flex;
    align-items: center;
  }
.lunas { background: #e8f5e9; border: 2px solid #4CAF50; }
.nunggak { background: #ffebee; border: 2px solid #f44336; }
.icon { font-size: 24px; margin-right: 10px; }
.nama { flex: 1; font-weight: bold; }
 button {
    width: 100%;
    padding: 12px;
    margin-top: 15px;
    background: #11998e;
    color: white;
    border: none;
    border-radius: 10px;
    font-weight: bold;
  }
</style>
</head>
<body>

<div class="box">
  <h1>💰 keuangan kelas</h1>

  <div class="duit">
    <div>Total Kas Masuk</div>
    <h2 id="totalDuit">Rp 16.570.000</h2>
    <small>Target: Rp 45.520.000</small>
  </div>

  <div class="stats">
    <div>Lunas: <b id="jumlahLunas">0</b> orang</div>
    <div>Nunggak: <b id="jumlahNunggak">0</b> orang</div>
  </div>

  <div id="daftar"></div>

  <button onclick="resetSemua()">Reset Semua 🔄</button>
</div>

<script>
  // 30 ORANG = 1.517.333/ORANG
  const tarif = 45520000 / 30;

  // 5 SULTAN LUNAS + SISA NYA NUNGGAK
  let data = [
    {nama: "Daffa Ibni Hafy", lunas: true},
    {nama: "Aidelweis Baynababil", lunas: true},
    {nama: "Muhammad Risky Fadillah", lunas: true},
    {nama: "Raditya Elsaldi", lunas: true},
    {nama: "Jihan Nazwa", lunas: true},
    {nama: "Ahmad Maulana", lunas: false},
    {nama: "Siti Nurhaliza", lunas: false},
    {nama: "Bima Sakti", lunas: false},
    {nama: "Citra Kirana", lunas: false},
    {nama: "Doni Pratama", lunas: false},
    {nama: "Elsa Putri", lunas: false},
    {nama: "Fikri Hidayat", lunas: false},
    {nama: "Gina Salsabila", lunas: false},
    {nama: "Hendra Wijaya", lunas: false},
    {nama: "Indah Permata", lunas: false},
    {nama: "Joko Susilo", lunas: false},
    {nama: "Krisna Aditya", lunas: false},
    {nama: "Lestari Dewi", lunas: false},
    {nama: "Mira Anjani", lunas: false},
    {nama: "Naufal Rizky", lunas: false},
    {nama: "Olivia Maharani", lunas: false},
    {nama: "Putra Ramadhan", lunas: false},
    {nama: "Queen Aqila", lunas: false},
    {nama: "Raka Saputra", lunas: false},
    {nama: "Salsa Bila", lunas: false},
    {nama: "Tegar Pratama", lunas: false},
    {nama: "Umi Kalsum", lunas: false},
    {nama: "Vino Bastian", lunas: false},
    {nama: "Wulan Sari", lunas: false},
    {nama: "Zaki Firmansyah", lunas: false}
  ];

  function format(angka) {
    return "Rp " + angka.toLocaleString("id-ID");
  }

  function update() {
    let lunas = 0;
    let html = "";

    data.forEach(function(orang, i) {
      if(orang.lunas) lunas++;

      let kelas = orang.lunas? "lunas" : "nunggak";
      let icon = orang.lunas? "✅" : "❌";
      let status = orang.lunas? "LUNAS" : "NUNGGAK";

      html += '<div class="item ' + kelas + '" onclick="toggle(' + i + ')">';
      html += '<span class="icon">' + icon + '</span>';
      html += '<span class="nama">' + orang.nama + '</span>';
      html += '<span>' + status + '</span>';
      html += '</div>';
    });

    let total = lunas * tarif;

    document.getElementById("daftar").innerHTML = html;
    document.getElementById("jumlahLunas").innerText = lunas;
    document.getElementById("jumlahNunggak").innerText = data.length - lunas;
    document.getElementById("totalDuit").innerText = format(total);
  }

  function toggle(i) {
    data[i].lunas =!data[i].lunas;
    update();
  }

  function resetSemua() {
    if(confirm("Reset semua?")) {
      for(let i=0; i<data.length; i++) {
        data[i].lunas = false;
      }
      update();
    }
  }

  update();
</script>

</body>
</html>