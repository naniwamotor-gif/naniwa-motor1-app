<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>なにわモーター 素材買取 最終完全版</title>

<style>
*{box-sizing:border-box;}

:root{
  --bg1:#08110d;
  --bg2:#0d1712;
  --card:rgba(14,24,19,0.96);
  --line:#234335;
  --text:#eef7f1;
  --accent:#59f0a8;
  --accent2:#7fffc0;
}

body{
  margin:0;
  font-family:"Yu Gothic","Hiragino Sans",sans-serif;
  background:linear-gradient(180deg,var(--bg1),var(--bg2));
  color:var(--text);
  overflow-x:hidden;
}

/* ===== 基本 ===== */
.container{
  width:100%;
  max-width:none;
  padding:8px 6px 80px;
}

/* ===== PCワイド最適化 ===== */
@media (min-width:1400px){
  .container{
    padding-left:4px;
    padding-right:4px;
  }
}

/* ===== ヘッダー ===== */
.header{
  width:100%;
  padding:14px;
  background:var(--card);
  border:1px solid var(--line);
  border-radius:12px;
  margin-bottom:8px;
}

.title{
  text-align:center;
  font-size:28px;
  color:var(--accent);
}

.subtitle{
  text-align:center;
  font-size:12px;
  color:#a9d8bd;
}

/* ===== カード ===== */
.card{
  width:100%;
  padding:10px;
  background:var(--card);
  border:1px solid var(--line);
  border-radius:12px;
  margin-bottom:8px;
}

/* ===== グリッド ===== */
.grid-4{
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:8px;
}

@media (min-width:1400px){
  .grid-4{
    grid-template-columns:1.2fr 1.2fr 0.8fr 0.8fr;
  }
}

@media (max-width:900px){
  .grid-4{
    grid-template-columns:1fr;
  }
}

/* ===== 入力 ===== */
input,textarea{
  width:100%;
  padding:10px;
  background:#09110d;
  border:1px solid #315544;
  border-radius:8px;
  color:white;
}

/* ===== テーブル ===== */
.table-wrap{
  width:100%;
  overflow-x:auto;
}

table{
  width:max-content;
  min-width:2500px;
  border-collapse:collapse;
}

th,td{
  border:1px solid #2f4e40;
  padding:10px;
  text-align:center;
}

th{
  background:#0c1510;
  color:var(--accent2);
}

td{
  background:#101a15;
}

/* ===== スマホ維持 ===== */
@media (max-width:700px){
  table{
    min-width:1800px;
  }
}

/* ===== ボタン ===== */
button{
  padding:10px 14px;
  border:none;
  border-radius:8px;
  cursor:pointer;
  font-weight:bold;
}

.btn{background:#00c16a;color:white;}
.btn2{background:#1ea7ff;color:white;}
.btn3{background:#e34a4a;color:white;}

.buttons{
  display:flex;
  gap:8px;
  flex-wrap:wrap;
  margin-top:10px;
}
</style>
</head>

<body>

<div class="container">

<div class="header">
  <div class="title">なにわモーター 素材買取【完全版】</div>
  <div class="subtitle">PCはフル横幅・スマホはそのまま</div>
</div>

<div class="card">
  <div class="grid-4">
    <input placeholder="担当者">
    <input placeholder="業者名">
    <input type="number" value="2000">
    <input type="number" value="2000">
  </div>
</div>

<div class="card">
  <div class="table-wrap">
    <table>
      <thead>
        <tr>
          <th>素材</th>
          <th>数量</th>
          <th>単価</th>
          <th>状態</th>
          <th>ボーナス</th>
          <th>joint</th>
          <th>小計</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>鉄</td>
          <td><input type="number"></td>
          <td><input type="number" value="2000"></td>
          <td>ON</td>
          <td>30</td>
          <td>30</td>
          <td>0</td>
        </tr>
      </tbody>
    </table>
  </div>

  <div class="buttons">
    <button class="btn">保存</button>
    <button class="btn2">コピー</button>
    <button class="btn3">リセット</button>
  </div>
</div>

</div>

</body>
</html>
