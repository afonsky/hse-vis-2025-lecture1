---
zoom: 0.83
---

# Обо мне

<style scoped>
.img-container {
  background-color: purple;
  padding: 10px 0;
  width: 200px;
}

img {
  border-radius: 50%;
  width: 180px;
  height: 180px;
  display: block;
  margin: 0 auto;
}

img.rect-img {
  object-fit: cover;
}

img.no-border-radius {
  height: auto;
  width: 380px;
  border-radius: 0; /* Make sure to remove the rounded border */
}

</style>

<div class="grid grid-cols-[4fr_3fr] gap-10">

<div>
<figure>
  <img src="/Alexey.jpg" style="width: 180px, height: 180px !important, border-radius: 50%;">
</figure>
<p style="text-align: center">Алексей Болдырев</p>

* Физик-экспериментатор, к.ф.-м.н. (МГУ)
* Опыт работы:
  * ФИАН, эксперимент SHALON
  * ЦЕРН, эксперимент ATLAS
  * ЦЕРН, эксперимент LHCb
* Лектор и автор курсов в Вышке:
  * Машинное обучение
  * Глубинное обучение
  * Научная визуализация данных
</div>

<div>

<figure>
  <img src="/ATLAS.jpg" class="no-border-radius" style="height: 105px, width: 320px">
</figure>
<br>
<figure>
  <img src="/LHCb.jpg" class="no-border-radius" style="height: 105px, width: 320px">
</figure>
</div>
</div>

---
zoom: 0.99
---

# Расписание курса (возможны изменения)

<br>

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{border-color:black;border-style:solid;border-width:1px;font-family:Arial, sans-serif;font-size:14px;
  overflow:hidden;padding:10px 5px;word-break:normal;}
.tg th{border-color:black;border-style:solid;border-width:1px;font-family:Arial, sans-serif;font-size:14px;
  font-weight:normal;overflow:hidden;padding:10px 5px;word-break:normal;}
.tg .tg-o7ju{border-color:#000000;font-size:small;text-align:left;vertical-align:top}
.tg .tg-nqm6{background-color:#ffe6c9;border-color:#000000;font-size:small;text-align:center;vertical-align:top}
.tg .tg-mevj{background-color:#ffe6c9;font-size:small;text-align:left;vertical-align:middle}
.tg .tg-jdzo{border-color:#000000;font-size:small;text-align:center;vertical-align:top}
.tg .tg-e4vo{background-color:#ffe6c9;border-color:#000000;font-size:small;text-align:left;vertical-align:top}
.tg .tg-1p0a{border-color:#000000;font-size:small;text-align:left;vertical-align:middle}
</style>
<table class="tg" style="undefined;table-layout: fixed; width: 594px"><colgroup>
<col style="width: 149.166667px">
<col style="width: 66.166667px">
<col style="width: 378.166667px">
</colgroup>
<thead>
  <tr>
    <th class="tg-o7ju">Дата</th>
    <th class="tg-jdzo">Время</th>
    <th class="tg-o7ju">Занятие<br></th>
  </tr></thead>
<tbody>
  <tr>
    <td class="tg-mevj">14 ноября (перенос)</td>
    <td class="tg-nqm6">19:00</td>
    <td class="tg-e4vo">Лекция 1: Введение в визуализацию данных</td>
  </tr>
  <tr>
    <td class="tg-1p0a">18 ноября</td>
    <td class="tg-jdzo">18:10</td>
    <td class="tg-o7ju">Лекция 2: В мире данных</td>
  </tr>
  <tr>
    <td class="tg-1p0a">25 ноября</td>
    <td class="tg-jdzo">18:10</td>
    <td class="tg-o7ju">Лекция 3: Зрительная система и визуализация данных</td>
  </tr>
  <tr>
    <td class="tg-1p0a">2 декабря</td>
    <td class="tg-jdzo">18:10</td>
    <td class="tg-o7ju">Семинар 1: Практика создания визуализаций</td>
  </tr>
  <tr>
    <td class="tg-1p0a">5 декабря</td>
    <td class="tg-jdzo" colspan="2">Дедлайн выбора темы мини-проекта</td>
  </tr>
  <tr>
    <td class="tg-1p0a">9 декабря</td>
    <td class="tg-jdzo">18:10</td>
    <td class="tg-o7ju">Лекция 4: Визуализация геопространственных данных</td>
  </tr>
  <tr>
    <td class="tg-1p0a">16 декабря</td>
    <td class="tg-jdzo">18:10</td>
    <td class="tg-o7ju">Семинар 2: Практика взаимодействия с визуализациями</td>
  </tr>
  <tr>
    <td class="tg-1p0a">Следите за анонсом</td>
    <td class="tg-jdzo" colspan="2">Защита мини-проектов</td>
  </tr>
</tbody></table>

---

# Формула оценки

<br>
<br>
<center>

## Итоговая оценка = $25\% ~*$ квизы + $75\% ~*$ мини-проект
</center>

<br>
<br>

* Квизы помогают закрепить знания, полученные на занятиях

<br>

* В рамках мини-проекта вам предстоит провести анализ и визуализацию набора данных,
чтобы рассказать понятную и увлекательную историю
  * Нужно будет выбрать подходящие инструменты для визуализации данных (Matplotlib, Seaborn, Plotly, Microsoft
Excel, Google Sheets, D3 и другие)

---
zoom: 0.71
---

# Мини-проект

  1. Выбор набора данных
      * Из вашей предметной области
      * Из интересующей вас сферы
        * Используйте, например, [https://datasetsearch.research.google.com/](https://datasetsearch.research.google.com/) для поиска набора данных
  2. Разведочный анализ данных
      * Поймите, что из себя представляют эти данные
      * Задайте себе ключевые вопросы по данным, например:  
        * Какие признаки наиболее характеризуют данные?
        * Существуют ли линейные зависимости между переменными?
  3. Выбор подходящего инструмента для визуализации данных (Matplotlib, Seaborn, Plotly, Microsoft
Excel, Google Sheets, D3 и другие)
  4. Создание визуализаций
      * Постройте не менее 3-5 визуализаций различного типа
  5. Интерпретация визуализаций
      * Для каждой визуализации напишите краткое объяснение:
        * Что она показывает?
        * Какие выводы можно сделать?
        * Чем могут быть полезны или удивительны приведенные данные?
  6. Оформление мини-проекта в виде слайдов объемом 4-12 страниц и предоставление исходников (например, Jupyter notebook)
  7. Защита вашего мини-проекта на занятии в декабре (дата будет объявлена подзднее)


---

# Учебник

<br>
<figure>
  <img src="/textbook/cover.jpg" style="width: 330px !important;">
    <figcaption style="color:#b3b3b3ff; font-size: 11px; position: relative; top: -30px; left: 400px;"><a href="https://www.cs.ubc.ca/~tmm/vadbook/">T. Munzner. Visualization Analysis and Design. A K Peters Visualization Series, CRC Press, 2014</a>
  </figcaption>
</figure>

