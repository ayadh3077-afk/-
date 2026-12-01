<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>منصة كرة القدم والفانتزي</title>
  <style>
    body { font-family: Tahoma, Arial, sans-serif; margin: 0; background: #0f172a; color: #f8fafc; }
    header { background: #1e293b; padding: 16px; display: flex; justify-content: space-between; align-items: center; }
    nav button { margin-right: 8px; padding: 8px 14px; border: none; border-radius: 6px; cursor: pointer; background: #334155; color: #fff; }
    nav button.active { background: #16a34a; }
    .container { max-width: 960px; margin: 20px auto; padding: 0 16px; }
    .sponsor-banner { background: #fef08a; color: #1e293b; padding: 12px; border-radius: 8px; text-align: center; font-weight: bold; margin-bottom: 20px; }
    .card { background: #1e293b; padding: 16px; border-radius: 10px; margin-bottom: 12px; }
    .hidden { display: none; }
  </style>
</head>
<body>
  <header>
    <div id="brand-name">⚽ كورة لايف</div>
    <nav>
      <button id="btn-matches" class="active" onclick="switchTab('matches')">المباريات</button>
      <button id="btn-fantasy" onclick="switchTab('fantasy')">الفانتزي</button>
    </nav>
  </header>

  <div class="container">
    <div class="sponsor-banner" id="sponsor-slot">
      مساحة إعلانية / راعي رسمي: أضف إعلانك هنا
    </div>

    <section id="tab-matches">
      <div class="card">
        <strong>مباراة اليوم:</strong> فريق أ vs فريق ب — <span style="color:#4ade80;">مباشر 1 - 0</span>
      </div>
    </section>

    <section id="tab-fantasy" class="hidden">
      <div class="card">
        <h3>تشكيلتي في الفانتزي</h3>
        <p>الميزانية المتبقية: 100.0 | النقاط الحالية: 0</p>
        <ul id="squad-list"></ul>
        <button onclick="addPlayer('لاعب وسط - 8.5m', 12)">إضافة لاعب تجريبي</button>
      </div>
    </section>
  </div>

  <script>
    let totalPoints = 0;

    function switchTab(tab) {
      document.getElementById('tab-matches').classList.toggle('hidden', tab !== 'matches');
      document.getElementById('tab-fantasy').classList.toggle('hidden', tab !== 'fantasy');
      document.getElementById('btn-matches').classList.toggle('active', tab === 'matches');
      document.getElementById('btn-fantasy').classList.toggle('active', tab === 'fantasy');
    }

    function addPlayer(name, points) {
      const li = document.createElement('li');
      totalPoints += points;
      li.textContent = `${name} (+${points} نقطة)`;
      document.getElementById('squad-list').appendChild(li);
    }
  </script>
</body>
</html>
# -
 تطبيق لكره القدم نفس فوت موب بتغير الاسم واضافه اماكن اعلانات ورعايه وقسم مثل الفناتزي بنفس الفانتزي الاصلي في كل شيء
