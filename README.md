index.html

<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>فرصتي | FORSATI</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #f5f8f6;
      color: #18352a;
    }
    header {
      background: #087b50;
      color: white;
      padding: 22px 7%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 12px;
    }
    header h1 { margin: 0; }
    nav a {
      color: white;
      text-decoration: none;
      margin: 8px;
    }
    .hero {
      text-align: center;
      padding: 65px 15px;
      background: #e0f2e8;
    }
    .hero h2 { font-size: 32px; }
    .hero p { color: #52675d; }
    .search {
      max-width: 650px;
      margin: 25px auto;
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }
    input, select, button {
      padding: 14px;
      border: 1px solid #ddd;
      border-radius: 8px;
      font-size: 15px;
    }
    input { flex: 1; min-width: 180px; }
    button {
      background: #087b50;
      color: white;
      border: none;
      cursor: pointer;
    }
    main { padding: 35px 7%; }
    .categories, .jobs {
      display: grid;
      grid-template-columns: repeat(auto-fit,minmax(220px,1fr));
      gap: 18px;
      margin-top: 22px;
    }
    .card {
      background: white;
      padding: 22px;
      border-radius: 12px;
      box-shadow: 0 3px 12px #0000000a;
    }
    .card h3 { color: #087b50; }
    footer {
      text-align: center;
      background: #18352a;
      color: white;
      padding: 25px;
      margin-top: 40px;
    }
  </style>
</head>
<body>
  <header>
    <h1>فرصتي FORSATI</h1>
    <nav>
      <a href="#jobs">عروض العمل</a>
      <a href="#categories">المجالات</a>
      <a href="#about">من نحن</a>
    </nav>
  </header>

  <section class="hero">
    <h2>مستقبلك المهني يبدأ من هنا</h2>
    <p>اكتشفي فرص العمل والمباريات والتداريب في المغرب</p>
    <div class="search">
      <input id="search" placeholder="ابحثي عن وظيفة أو مباراة...">
      <button onclick="searchJobs()">بحث</button>
    </div>
  </section>

  <main>
    <section id="categories">
      <h2>تصفحي حسب المجال</h2>
      <div class="categories">
        <div class="card"><h3>المباريات</h3><p>مباريات الوظيفة العمومية</p></div>
        <div class="card"><h3>القطاع الخاص</h3><p>عروض العمل في الشركات</p></div>
        <div class="card"><h3>التداريب</h3><p>فرص التدريب والتكوين</p></div>
        <div class="card"><h3>التعليم</h3><p>فرص التدريس والتعليم</p></div>
      </div>
    </section>

    <section id="jobs">
      <h2>أحدث فرص العمل</h2>
      <div id="jobList" class="jobs">
        <div class="card">
          <h3>لا توجد عروض حالياً</h3>
          <p>ستظهر هنا فرص العمل بعد إضافة عروض حقيقية.</p>
        </div>
      </div>
    </section>

    <section id="about">
      <h2>عن فرصتي</h2>
      <p>فرصتي منصة لمساعدة الباحثين عن العمل في المغرب على اكتشاف فرص العمل والمباريات والتداريب.</p>
    </section>
  </main>

  <footer>
    <p>© 2026 FORSATI - جميع الحقوق محفوظة</p>
  </footer>

  <script>
    function searchJobs() {
      const value = document.getElementById('search').value.trim();
      if (!value) {
        alert('اكتبي كلمة البحث أولاً');
        return;
      }
      alert('سيتم تفعيل البحث في العروض عند ربط قاعدة البيانات.');
    }
  </script>
</body>
</html>
