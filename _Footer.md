Копіювати код
<!-- footer.html -->
<footer class="site-footer">
  <div class="footer-container">

    <div class="footer-block">
      <h3>Про нас</h3>
      <p>
        Магазин «Все для дому та сім'ї» — корисні товари для дому, кухні та щоденного вжитку.
      </p>
    </div>

    <div class="footer-block">
      <h3>Навігація</h3>
      <ul>
        <li><a href="index.html">Головна</a></li>
        <li><a href="pages.html">Всі сторінки</a></li>
        <li><a href="contacts.html">Контакти</a></li>
        <li><a href="about.html">Про нас</a></li>
      </ul>
    </div>

    <div class="footer-block">
      <h3>Контакти</h3>
      <p>Телефон: <a href="tel:+380989477418">098 947 7418</a></p>
      <p>Telegram: <a href="https://t.me/prokofiev" target="_blank">@Prokofiev</a></p>
    </div>

  </div>

  <div class="footer-bottom">
    © 2026 «Все для дому та сім'ї». Всі права захищені.
  </div>
</footer>

<style>
.site-footer {
  background: #222;
  color: #fff;
  padding: 30px 15px;
  font-family: Arial, sans-serif;
}

.footer-container {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  max-width: 1000px;
  margin: auto;
}

.footer-block {
  flex: 1 1 250px;
}

.footer-block h3 {
  margin-bottom: 10px;
  font-size: 18px;
}

.footer-block a {
  color: #ddd;
  text-decoration: none;
}

.footer-block a:hover {
  text-decoration: underline;
}

.footer-block ul {
  list-style: none;
  padding: 0;
}

.footer-block li {
  margin-bottom: 6px;
}

.footer-bottom {
  text-align: center;
  margin-top: 20px;
  font-size: 14px;
  color: #aaa;
}
</style