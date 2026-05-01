<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<!-- FONT MIRIP -->
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap" rel="stylesheet">

<title>Form Pendaftaran</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Poppins', sans-serif;
}

body {
    background: #000;
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    color: white;
}

/* CONTAINER */
.container {
    width: 90%;
    max-width: 400px;
}

/* HEADER */
.title {
    text-align: center;
    font-size: 26px;
    font-weight: 700;
}

.title span {
    color: #ff3b3b;
}

.subtitle {
    text-align: center;
    font-size: 11px;
    color: #aaa;
    margin-bottom: 20px;
    letter-spacing: 2px;
}

/* CARD */
.card {
    background: #111;
    border-radius: 20px;
    padding: 20px;
    border: 1px solid #222;
    position: relative;
    box-shadow: 0 0 40px rgba(0,0,0,0.8);
}

/* garis merah atas */
.card::before {
    content: "";
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 4px;
    background: #ff3b3b;
    border-top-left-radius: 20px;
    border-top-right-radius: 20px;
}

/* FORM TITLE */
.form-title {
    font-weight: 600;
    margin-bottom: 15px;
    display: flex;
    align-items: center;
}

.form-title::before {
    content: "";
    width: 5px;
    height: 18px;
    background: #ff3b3b;
    margin-right: 10px;
}

/* INPUT */
.form-group {
    margin-bottom: 15px;
}

label {
    font-size: 11px;
    color: #aaa;
}

input, select {
    width: 100%;
    padding: 13px;
    margin-top: 5px;
    border-radius: 12px;
    border: none;
    background: #1a1a1a;
    color: white;
    outline: none;
}

input::placeholder {
    color: #666;
}

/* BUTTON */
button {
    width: 100%;
    padding: 14px;
    border-radius: 12px;
    border: none;
    margin-top: 15px;
    font-weight: 600;
    letter-spacing: 1px;
    color: white;
    background: linear-gradient(120deg, #ff3b3b, #ff5c3b);
    cursor: pointer;
    transition: 0.2s;
}

button:hover {
    transform: scale(1.03);
}

/* MESSAGE */
.msg {
    margin-top: 10px;
    text-align: center;
    font-size: 12px;
}

/* FOOTER */
.footer {
    text-align: center;
    font-size: 10px;
    color: #555;
    margin-top: 15px;
    letter-spacing: 2px;
}
</style>
</head>

<body>

<div class="container">

    <div class="title">RYUDYCK <span>MARGA</span></div>
    <div class="subtitle">BY HAMDIZ</div>

    <div class="card">
        <div class="form-title">FORM PENDAFTARAN</div>

        <div class="form-group">
            <label>NAMA LENGKAP</label>
            <input id="nama" placeholder="Masukkan nama...">
        </div>

        <div class="form-group">
            <label>UMUR</label>
            <input id="umur" type="number" placeholder="Contoh: 18">
        </div>

        <div class="form-group">
            <label>GENDER</label>
            <select id="gender">
                <option value="">Pilih Gender</option>
                <option>Laki-laki</option>
                <option>Perempuan</option>
            </select>
        </div>

        <button onclick="kirim()">KIRIM PENDAFTARAN</button>
        <div class="msg" id="msg"></div>
    </div>

    <div class="footer">© 2024 RYUDYCK MARGA - OFFICIAL REGISTRATION</div>

</div>

<script>
function kirim() {
    let nama = document.getElementById("nama").value;
    let umur = document.getElementById("umur").value;
    let gender = document.getElementById("gender").value;
    let msg = document.getElementById("msg");

    if (!nama || !umur || !gender) {
        msg.style.color = "red";
        msg.innerText = "Lengkapi data dulu!";
        return;
    }

    let data = { nama, umur, gender };

    let list = JSON.parse(localStorage.getItem("pendaftaran")) || [];
    list.push(data);
    localStorage.setItem("pendaftaran", JSON.stringify(list));

    msg.style.color = "#4ade80";
    msg.innerText = "Berhasil! Mengalihkan ke grup...";

    setTimeout(() => {
        window.location.href = "https://chat.whatsapp.com/JQlMF2RJ54V0o0bjmu6g5r";
    }, 1500);
}
</script>

</body>
</html>
