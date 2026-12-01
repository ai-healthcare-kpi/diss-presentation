class: middle, center,    title-slide



<br>
.larger-x.title[Метод глибинного машинного навчання для ідентифікації, класифікації та семантичної сегментації об’єктів]

.smaller-x[121 «Інженерія програмного забезпечення»<br> 12 «Інформаційні технології»] 

.smaller-x[Результати дисертаційного дослідження на здобуття наукового ступеня доктора фiлософії]


<br><br><br>
.larger-x[КОЧУРА Юрій Петрович]<br><br>
.left[.bold[Науковий керiвник]<br>
ГОРДІЄНКО Юрій Григорович, д-р. фiз.-мат. наук, проф.]  <br>


 Київ &mdash; 2026

???
Скорочення: https://bati.nubip.edu.ua/index.php/ua/activityfooter/vimogi-do-skorochennya-nazv-naukovikh-stupeniv.html

---

class:  middle
## Актуальність

.width-110[![](./figures/pic/Physicians-confidence.png)]


У галузi .bold[охорони здоров’я] спостерiгається .bold[стрiмке зростання] застосування методiв штучного iнтелекту та .bold[збiльшення числа лiкарiв], якi використовують iнтелектуальнi методи обробки даних для прийняття клiнiчних рiшень.

.footnote[Джерело: [American Medical Association Augmented Intelligence Research: Physician sentiments around the use of AI in heath care:
motivations, opportunities, risks, and use cases, 2025.](https://www.optomed.com/us/wp-content/uploads/sites/2/2025/06/physician-ai-sentiment-report-2025.pdf)]

---


class:  middle
## Актуальність

- Особливе значення має застосування методiв комп’ютерного зору для аналiзу .bold[рентгенограм грудної клiтки] &mdash; найпоширенiшого радiологiчного дослiдження, яке .bold[виконує ключову роль] для скринiнгу, дiагностики та лiкування захворювань органiв грудної порожнини, багато з яких є лiдируючими причинами смертностi у всьому свiтi.

- Сучаснi системи комп’ютерного зору продемонстрували .bold[високу ефективнiсть] у задачах класифiкацiї та сегментацiї медичних зображень, проте є .bold[потреба] в їх оптимiзацiї для досягнення точностi, швидкодiї та надiйностi, спiвставних або вищих за результати експертiв-радiологiв.

-  .bold[Раннє виявлення] легеневих патологій відкриває можливість пацієнтам отримувати ефективне лікування на початкових етапах, що може .bold[суттєво підвищити] шанси на одужання та .bold[зменшити ризик] ускладнень. Це обумовлює .bold[актуальнiсть розробки] нових комплексних методiв глибинного машинного навчання для аналізу медичних даних.

.footnote[Джерело: [Guo, L., Zhou, C., Xu, J., Huang, C., Yu, Y., & Lu, G. (2024). Deep learning for chest X-ray diagnosis: competition between radiologists with or without artificial intelligence assistance. Journal of Imaging Informatics in Medicine, 37(3), 922-934. DOI: 10.1007/s10278-024-00990-6.](https://pmc.ncbi.nlm.nih.gov/articles/PMC11169143/)]

---

class:  middle

.qr-text[
## Проблематика
]

У медичній практиці помилки поділяються на дві основні категорії: .bold[помилки сприйняття та когнітивні помилки], які призводять до невиявлення або неправильної інтерпретації патологій. .bold[Помилки сприйняття] становлять .bold[60–80%] усіх радіологічних помилок  і є .bold[головною причиною] високої частоти невиявлених аномалій.

Робота лікарів часто виконується в умовах .bold[численних відволікаючих факторів], що .bold[підвищують навантаження] та .bold[викликають втому]. Через .bold[людський фактор] певний рівень помилок у діагностиці є неминучим навіть у досвідчених спеціалістів.

.bold[Розробка та впровадження] інтелектуальних методів обробки даних у медичну практику може допомогти .bold[знизити ризик медичних помилок] та .bold[підвищити ефективність] медичних закладів шляхом надання лікарю .bold[релевантних] діагностичних підказок та .bold[швидкого аналізу] великих обсягів медичних даних.

.footnote[Джерело: [S. Waite, J. Scott, B. Gale, T. Fuchs, S. Kolla, and D. Reede, “Interpretive error in radiology”, American Journal of Roentgenology, vol. 208, no. 4, pp. 739–749, 2017.](https://www.ajronline.org/doi/10.2214/AJR.16.16963)]

---

class: middle

## Задача, мета, предмет, об'єкт дослідження

.bold[Науково-прикладна задача досліджень:] покращення результатів аналізу медичних даних шляхом створення та оптимізації методів і моделей глибинного машинного навчання.

.bold[Метою дисертаційної роботи] є покращення показників продуктивності методів глибинного машинного навчання для ідентифікації, класифікації та семантичної сегментації об'єктів порівняно з існуючими підходами, зокрема для задачі діагностики легеневих захворювань.

.bold[Предмет дослідження:] методи попередньої обробки даних, ансамблевої класифікації у федеративному навчанні та генеративної аугментації даних шляхом дистиляції набору даних, що застосовуються при розробленні програмного забезпечення для ідентифікації, класифікації та семантичної сегментації об'єктів на цифрових зображеннях

.bold[Об’єкт дослiдження:] процес програмної обробки та аналізу цифрових зображень, спрямований на ідентифікацію, класифікацію та семантичну сегментацію представлених на них об’єктів.

---

class: middle


.qr-text[
## Для досягнення поставленої мети необхідно було вирішити такі задачі:
]

.smaller-x[
1. .bold[Проаналізувати переваги та недоліки існуючих методів] машинного та глибинного навчання, які застосовуються до задач комп'ютерного зору та сформулювати шляхи вдосконалення результатів ідентифікації, класифікації та семантичної сегментації об'єктів на цифрових зображеннях, зокрема для задачі діагностики легеневих захворювань на основі 2D рентгенограм;
1. .bold[Розробити технологію попередньої обробки графічних даних] на основі глибинних нейронних мереж типу кодер-декодер для сегментації ділянок, що містять цільові об'єкти;
1. .bold[Удосконалити метод глибинного навчання] на основі згорткових нейронних мереж шляхом інтеграції сегментації анатомічних структур та вилучення тіней кісток з рентгенограм;
1. .bold[Адаптувати методику зменшення розмірності даних] на основі t-SNE для виключення викидів серед розподілу сегментованих масок;
1. .bold[Розробити метод класифікації у федеративному навчанні] на основі ансамблю опорних моделей з архітектурами низької обчислювальної складності;
1. .bold[Розвинути метод дистиляції набору даних шляхом узгодження навчальних траєкторій] для збільшення кількості згенерованих синтетичних зображень на клас.]

---


class: middle

## Наукова новизна отриманих результатів

.smaller-x[
1. .bold[Вперше запропоновано інтегровану технологію попередньої обробки 2D рентгенограм], яка .bold[поєднує] сегментацію цільових ділянок на основі глибоких нейронних мереж типу кодер-декодер із подальшою класифікацією патологій. .bold[На відміну від класифікації за ознаками всього зображення] , запропонована технологія .bold[дозволяє] зосередити аналіз на клінічно значущих ділянках, знизити вплив нецільових анатомічних структур, зменшити розмірність вхідних даних та покращити результати діагностики окремих легеневих захворювань.

1. .bold[Вперше запропоновано метод класифікації у федеративному навчанні], що .bold[поєднує] ансамбль опорних моделей з архітектурами низької обчислювальної складності за стратегією «ширина важливіша за глибину», який .bold[на відміну від існуючих підходів до збільшення глибини] нейронних мереж, .bold[дозволяє] підвищити узагальнювальну здатність моделі та зменшити ризик перенавчання .bold[за рахунок] зменшення дисперсії передбачень при агрегуванні частково некорельованих похибок окремих моделей.

]

---

class: middle

## Наукова новизна отриманих результатів

.smaller-x[
<ol start="3">

<li>  .bold[Удосконалено] метод глибинного навчання на основі згорткових нейронних мереж, який .bold[на відміну від відомих методів] автоматизованої діагностики за рентгенограмами .bold[доповнено] етапами сегментації анатомічних структур та вилучення з рентгенограм тіней кісток, що .bold[дозволяє] зменшити перекриття патологічних ознак кістковими структурами, а також додатково скоротити розмірність вхідних даних за рахунок вилучення нерелевантних ознак, що знижує ризик перенавчання моделі за умов обмеженого розміру навчальної вибірки. </li>

<li> .bold[Отримав подальший розвиток]  метод виключення викидів серед  сегментованих масок, який .bold[на відміну від відомих підходів] ґрунтується  на проєкції розподілу масок у простір зниженої розмірності за допомогою  методу t-SNE з подальшою пороговою фільтрацією відносно ядра даних, що .bold[дозволило] покращити якість вхідних даних для методів глибинного  навчання під час класифікації патологічних станів легень за  2D-рентгенограмами. </li>

<li> .bold[Отримав подальший розвиток] метод дистиляції набору даних шляхом узгодження навчальних траєкторій (DDMTT): .bold[запропоновано генеративну аугментацію даних GDADD], яка, .bold[на відміну від DDMTT], .bold[суттєво збільшує кількість синтетичних зображень на клас], синтезуючи набір даних, обсяг якого наближається до реального набору даних. За рахунок цього синтезовані зображення кодують ширший спектр інформативних ознак, що .bold[дозволяє] моделям, навченим на такому наборі, досягати узагальнювальної здатності, зіставної з моделями, навченими на значно більшому реальному наборі даних.</li>

</ol>

]

---


class: black-slide
background-image: url("./figures/pic/tech.png")
background-size: contain

---

## Сегментація і класифікація

Нехай $\mathbf{X} \in \mathbb{R}^{H \times W}$ — 2D рентгенограма грудної клітки з датасету, де $H$ та $W$ позначають відповідно висоту та ширину зображення.

Завдання полягає у знаходженні функції відображення

<div class="eq">
$$f : \mathbf{X} \mapsto \mathbf{S}, \qquad \mathbf{S} \in [0,1]^{H \times W},$$
<span class="eqno">(1)</span>
</div>

де $\mathbf{S}$ — сегментована маска, що вказує ймовірність приналежності кожного пікселя до цільової області.

Далі, на основі отриманої сегментованої маски легень виконується класифікація:

<div class="eq">
$$g : \mathbf{S} \mapsto \mathbf{\hat p}, \qquad \mathbf{\hat p} \in [0,1]^C,$$
<span class="eqno">(2)</span>
</div>



де $\mathbf{\hat p}$ — вектор ймовірностей для $C$ визначених класів.

---

background-image: url("./figures/pic/pipline.png")
background-size: auto 99%

<div style="position: absolute; right: 2em; top: 20%; transform: translateY(-50%); width: 27%; background: rgba(255,255,255,0.9); border: 1px solid #b0bec5; border-radius: 6px; padding: 0.8em; font-size: 0.7em; color: #555;  line-height: 1.5;">
  Блок-схема методу попередньої обробки графiчних даних iз використанням сегментацiї дiлянок, якi мiстять цiльовi об’єкти
</div>

---


background-image: url("./figures/pic/pipline_without_bone_shadows.png")
background-size: auto 99%

<div style="position: absolute; left: 28%; top: 8%; width: 25%; height: 10%; border: 2px dashed red; box-sizing: border-box;"></div>

<div style="position: absolute; right: 2em; top: 20%; transform: translateY(-50%); width: 30%; background: rgba(255,255,255,0.9); border: 1px solid #b0bec5; border-radius: 6px; padding: 0.8em; font-size: 0.7em; color: #555;  line-height: 1.5;">
  Блок-схема методу попередньої обробки графiчних даних без кiсткових структур iз використанням сегментацiї дiлянок, якi мiстять цiльовi об’єкти
</div>

---


background-image: url("./figures/pic/Unet.png")
background-size: contain
## Модель 1: сегментацiя
---

## Модель 2: iдентифiкацiя та класифiкацiя

Вхідне зображення $X \in \mathbb{R}^{2048 \times 2048 \times 3}$ перетворюється чотирма згортковими блоками:

<div class="eq">
$$\boxed{\begin{aligned}
Z^{(l)} &= \text{MaxPool}\_{2\times2} \bigl(\text{ReLU}(W^{(l)} \cdot Z^{(l-1)} + b^{(l)})\bigr), \quad l = 1,2,3 \\[-0.22em]
Z^{(4)} &= \text{ReLU}(W^{(4)} * Z^{(3)} + b^{(4)}),
\end{aligned}}$$
<span class="eqno">(3)</span>
</div>
 
 
де $Z^{(0)} = X$, $\cdot$ — операція двовимірної згортки, $W^{(l)}$ — ядра розміру $3\times3$ з числом фільтрів $c_l \\in \lbrace 32,64,128,256\rbrace$.

<div class="eq-inline">
<span>Векторизація:</span>
$$v = \text{vec}(Z^{(4)}) \in \mathbb{R}^{n}$$
<span class="eqno">(4)</span>
</div>

<div class="eq-inline">
<span>Прихований шар:</span>
$$h = \text{ReLU}(W_1^{\mathsf{T}} v + b_1) \in \mathbb{R}^{128}$$
<span class="eqno">(5)</span>
</div>

<div class="eq-inline">
  <span>Вихідний шар:</span>
$$\hat{y} = \sigma(w_2^{\mathsf{T}} h + b_2)$$
<span class="eqno">(6)</span>
</div>

<div class="eq-inline">
  <span>Функція втрат:</span>
$$\mathcal{L}(y,\hat{y}) = -\bigl[y\log\hat{y} + (1-y)\log(1-\hat{y})\bigr]$$
<span class="eqno">(6)</span>
</div>

---


class: middle, 

##  Зменшення розмірності на основі t-SNE

.center.width-80[![](./figures/pic/pic-2-11-t-sne.png)]

.center.caption-fig[3D t-SNE візуалізація масок легень (червоний — з вузликами, синій — без)]

---

class: middle,

## Зменшення розмірності на основі t-SNE


.center.width-100[![](./figures/pic/pic-2-12-t-sne.png)]

.center.caption-fig[2D t-SNE проєкція масок легень]

---


class: middle

## Метод виключення викидів серед розподілу сегментованих масок на основі t-SNE

<div class="algorithm">
<div class="algo-io">
<span class="algo-label">Вхід:</span> набір масок $X = \{x_1, x_2, \ldots, x_N\}$; параметри: $d$, $\text{Perp}(P_i)$, кількість ітерацій
</div>
<div class="algo-steps">
  <div class="algo-step"><span class="algo-num">1</span><span>Для кожної пари $x_i, x_j \in X$ обчислити умовні ймовірності $P_{j|i}$</span></div>
  <div class="algo-step"><span class="algo-num">2</span><span>Побудувати симетричну матрицю подібності $P$</span></div>
  <div class="algo-step"><span class="algo-num">3</span><span>Ініціалізувати координати $Y = \{y_1, \ldots, y_N\}$ у $d$-вимірному просторі</span></div>
  <div class="algo-block">
    <div class="algo-block-header">Повторювати до збіжності</div>
    <div class="algo-step"><span class="algo-num">4</span><span>Обчислити матрицю подібності $Q$ на основі $Y$</span></div>
    <div class="algo-step"><span class="algo-num">5</span><span>Оновити $Y$ мінімізуючи $KL(P \| Q)$</span></div>
  </div>
  <div class="algo-step"><span class="algo-num">6</span><span>Визначити ядро як щільний кластер точок $Y$</span></div>
  <div class="algo-block">
    <div class="algo-block-header">Для кожної точки $y_i \in Y$</div>
    <div class="algo-step"><span class="algo-num">7</span><span>Якщо $\min d(y_i, \text{ядро}) > \theta$ — позначити $x_i$ як викид</span></div>
  </div>
</div>
<div class="algo-io">
<span class="algo-label">Вихід:</span> очищений набір $X^* = X \setminus \{\text{викиди}\}$
</div>
</div>

---


background-image: url("./figures/pic/pipline_t_sne.png")
background-size: auto 99%

<div style="position: absolute; left: 31%; top: 34%; width: 20%; height: 10%; border: 2px dashed red; box-sizing: border-box;"></div>

<div style="position: absolute; right: 2em; top: 20%; transform: translateY(-50%); width: 28%; background: rgba(255,255,255,0.9); border: 1px solid #b0bec5; border-radius: 6px; padding: 0.8em; font-size: 0.7em; color: #555;  line-height: 1.5;">
  Блок-схема методу попередньої обробки графiчних даних iз використанням сегментацiї дiлянок, якi мiстять цiльовi об’єкти та фiльтрацiєю викидiв за допомогою t-SNE
</div>

---
exclude: true
background-image: url("./figures/pic/fl-bb.png")
background-size: contain

<div style="position: absolute; right: 2em; top: 20%; transform: translateY(-50%); width: 26%; background: rgba(255,255,255,0.9); border: 1px solid #b0bec5; border-radius: 6px; padding: 0.8em; font-size: 0.7em; color: #555;  line-height: 1.5;">
  Метод класифiкацiї у федеративному навчаннi за допомогою ансамблю опорних моделей
</div>

---


class: middle,

## Метод класифiкацiї у федеративному навчаннi за допомогою ансамблю опорних моделей LCNet050

.center.width-100[![](./figures/pic/fl-bb.png)]

<!-- .center.caption-fig[Метод класифiкацiї у федеративному навчаннi за допомогою ансамблю опорних моделей LCNet050] -->

---
exclude: true
class: middle, 

.center.width-100[![](./figures/pic/fl-agr.png)]

.center.caption-fig[Стратегiя агрегацiї локальних моделей FedAvg з взаємодією «сервер-клiєнт»]

---

exclude: true
class: middle, center

<div style="position: relative; width: 90%;">
  <div style="position: relative; width: 100%; height: 70vh;">
    <img src="./figures/pic/fl-bb.png" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; object-fit: contain; opacity: 0.3;">
    <img src="./figures/pic/fl-agr.png" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; object-fit: contain;">
  </div>
  <div style="margin-top: 0.1em; font-size: 0.8em; color: #555; font-style: italic;">
    <b>Рис. X.</b> Метод класифікації у федеративному навчанні за допомогою ансамблю опорних моделей LCNet050
  </div>
</div>


---


class: middle, overlay
background-image: url("./figures/pic/fl-bb.png")
background-size: contain

<div style="position: relative; z-index: 10;">
.center.width-100[![](./figures/pic/fl-agr.png)]
<p style="text-align: center; font-size: 0.8em; color: #ffffff; font-weight: bold; margin-top: 0.4em;">
 Агрегацiя локальних моделей з взаємодією «сервер-клiєнт»
</p>
</div>

---


## Метод GDADD
.smaller-x[
<div class="algorithm">
<div class="algo-io">
<span class="algo-label">Вхід:</span> реальний набір даних $\mathcal{D}_{\text{real}}$; кількість експертів $E$; кількість синтетичних зображень на клас IPC (у режимі GDADD: IPC $\gg 10^1$, до значень, що наближають обсяг $\mathcal{D}_{\text{syn}}$ до обсягу $\mathcal{D}_{\text{real}}$); кількість кроків навчання студента $N$; горизонт експертної траєкторії $M$; кількість ітерацій дистиляції
</div>
<div class="algo-steps">
  <div class="algo-step"><span class="algo-num">1</span><span>Навчити $E$ незалежних експертних моделей на наборі $\mathcal{D}_{\text{real}}$ та зберегти для кожної експертну траєкторію $\{\theta_0^*, \theta_1^*, \ldots, \theta_T^*\}$</span></div>
  <div class="algo-step"><span class="algo-num">2</span><span>Ініціалізувати синтетичний набір даних $\mathcal{D}_{\text{syn}}$ розміром $|\mathcal{D}_{\text{syn}}| = \text{IPC} \times C$ (де $C$ -- кількість класів) випадковим шумом або випадковою вибіркою реальних зображень</span></div>
  <div class="algo-block">
    <div class="algo-block-header">До тих пір, поки не досягнута задана кількість ітерацій дистиляції або збіжність функції втрат</div>
    <div class="algo-step"><span class="algo-num">3</span><span>Випадково обрати експертну траєкторію та початкову епоху $t$</span></div>
    <div class="algo-step"><span class="algo-num">4</span><span>Ініціалізувати параметри моделі-студента: $\hat{\theta}_t = \theta_t^*$</span></div>
    <div class="algo-block">
      <div class="algo-block-header">Цикл $i = 1$ до $N$</div>
      <div class="algo-step"><span class="algo-num">5</span><span>Виконати один крок навчання моделі-студента на $\mathcal{D}_{\text{syn}}$ із застосуванням диференційовних аугментацій</span></div>
    </div>
    <div class="algo-step"><span class="algo-num">6</span><span>Отримати параметри моделі $\hat{\theta}_{t+N}$</span></div>
    <div class="algo-step"><span class="algo-num">7</span><span>Обчислити функцію втрат $\mathcal{L}(\mathcal{D}_{\text{syn}})$ як нормалізовану відстань між $\hat{\theta}_{t+N}$ та $\theta_{t+M}^*$ </span></div>
    <div class="algo-step"><span class="algo-num">8</span><span>Оновити синтетичний набір даних $\mathcal{D}_{\text{syn}}$ градієнтним спуском </span></div>
  </div>
</div>
<div class="algo-io">
<span class="algo-label">Вихід:</span> дистильований синтетичний набір даних $\mathcal{D}_{\text{syn}}$ <span class="algo-comment">(в режимі GDADD: $|\mathcal{D}_{\text{syn}}| \to |\mathcal{D}_{\text{real}}|$)</span>
</div>
</div>
]

GDADD (Generative Data Augmentation by Dataset Distillation) &mdash; генеративна аугментація даних на основі дистиляції набору даних

---

class:  middle, 

.center[<iframe src="datasets_slide.html" width="600" height="600" style="border:none;"></iframe>]

.footnote[[Two public chest X-ray datasets for computer-aided screening of pulmonary diseases](https://pmc.ncbi.nlm.nih.gov/articles/PMC4256233/), [JSRT Database](http://db.jsrt.or.jp/eng.php), [Development of a Digital Image Database for Chest Radiographs ...](https://www.ajronline.org/doi/pdf/10.2214/ajr.174.1.1740071)]

---

exclude: true 
class: black-slide, middle, 

# JSRT vs BSE-JSRT

.center[<iframe src="before-after.html" width="600" height="600" style="border:none;"></iframe>]

---

exclude: true
class: black-slide, middle
.center[<iframe src="cancer_stats_slide.html" width="600" height="600" style="border:none;"></iframe>]

---

class: middle

##  Cегментацiя легень з кiстковими структурами 

.grid[
.kol-1-3[ 
.center.width-100[![](./figures/pic/pic2-7-jsrt-a.png)]
.bold.center[а) Оригiнальний приклад, датасет №01, JSRT]

]

.kol-1-3[ 
.center.width-100[![](./figures/pic/pic2-7-jsrt-b.png)]
.bold.center[б) Передбачена маска легень]

  ]

.kol-1-3[
.center.width-90[![](./figures/pic/pic2-7-jsrt-c.png)]
.bold.center[в) Cегментована версiя JSRT – датасет №03]

]]

.center.caption-fig[Приклад оригінального зображення з JSRT та результату після сегментації цілової області]

---

class: middle

##  Cегментацiя легень без кiсткових структур 

.grid[
.kol-1-3[ 
.center.width-100[![](./figures/pic/pic2-8-bse-jsrt-a.png)]
.bold.center[а) Оригiнальний приклад, датасет №02, BSE-JSRT]

]

.kol-1-3[ 
.center.width-100[![](./figures/pic/pic2-8-bse-jsrt-b.png)]
.bold.center[б) Передбачена маска легень]

  ]

.kol-1-3[
.center.width-90[![](./figures/pic/pic2-8-bse-jsrt-c.png)]
.bold.center[в) Cегментована версiя BSE-JSRT – датасет №04]

]]

.center.caption-fig[Приклад оригінального зображення з BSE-JSRT та результату після сегментації цілової області]

---


class: middle

## Зменшення розмірності даних за допомогою сегментації та вилучення тіней кісток

.grid[
.kol-1-3[ 
.center.width-100[![](./figures/pic/seg-jsrt.png)]
.bold.center[а) Сегментована маска легень з датасету JSRT]

]

.kol-1-3[ 
.center.width-100[![](./figures/pic/seg-bon-mask.png)]
.bold.center[б) Маска кiсток]

  ]

.kol-1-3[
.center.width-90[![](./figures/pic/seg-without-bones.png)]
.bold.center[в) Результуюча маска легень без кiсток]

]]

.center.caption-fig[Сегментована маска легень з датасету JSRT а), маска кісток б) і результуюча маска легень без кісток в)]

---

class: middle 
## Cегментацiя легень

.width-90[![](./figures/pic/jsrt-train-4.png)]
.center.caption-fig[Точнiсть навчання а), точнiсть валiдацiї б), втрати навчання в) та втрати валiдацiї г) на наборах даних JSRT (крива 01), BSE-JSRT (крива 02), сегментованому JSRT (крива 03) та сегментованому BSE-JSRT (крива 04)]

---


class: middle 
## Cегментацiя легень

.width-95[![](./figures/pic/jsrt-train.png)]
.center.caption-fig[Точнiсть навчання а), точнiсть валiдацiї б), втрати навчання в) та втрати валiдацiї г) на наборах даних BSE-JSRT (крива 02), сегментованому JSRT (крива 03) та сегментованому BSE-JSRT (крива 04)]

---

class: middle
##  Cегментацiя легень з кiстковими структурами

.grid[
.kol-1-3[ 
.center.width-100[![](./figures/pic/sh-a.png)]
.bold.center[а)]

]

.kol-1-3[ 
.center.width-100[![](./figures/pic/sh-b.png)]
.bold.center[б)]

  ]

.kol-1-3[
.center.width-90[![](./figures/pic/sh-c.png)]
.bold.center[в) ]

]]

.center.caption-fig[а) Оригiнальне зображення з датасету Shenzhen Hospital (SH), б) маска легень цього зображення, в) результат сегментацiї за маскою]

---


class: middle 
##  Cегментацiя легень з кiстковими структурами

.width-100[![](./figures/pic/sh-mean.png)]
.center.caption-fig[Усередненi та згладженi значення точностi а) та втрат б) навчання та валiдацiї на наборах даних: сегментованому наборi SH (червоний колiр), сегментованому наборi SH з розширенням даних без втрат iнформацiї (синiй колiр) та сегментованому наборi SH з розширенням даних з втратою iнформацiї (зелений колiр)]

.smaller-xx[Розширення даних без втрат інформації включало: дзеркальні відбиття (вліво-вправо та вгору-вниз) і повороти на 90n градусів, де $n = 1, 2, 3$. З втратою інформації: повороти на 5 градусів.]

---

class: middle,  
##  Cегментацiя легень з кiстковими структурами

.center.width-90[![](./figures/pic/CheXpert.png)]
.center.caption-fig[CheXpert: понад 224 тис. рентгенограм грудної клiтки для 65 240 пацiєнтiв з мiтками, якi охоплюють 14 дiагностичних
категорiй (патологiї та вiдсутнiсть вiдхилень). У ході експериментів застосовувалася версiя (CheXpert-v1.0-small), де всi зображення приведенi до єдиного розмiру 320×320 пiкселiв. Навчальна вибiрка налiчувала понад 200 тис. зображень, валiдацiйна – 234 знiмки вiд 200 пацiєнтiв, тестова – 500 дослiджень вiд рiзних пацiєнтiв]

---

class: middle, 
##  Cегментацiя легень з кiстковими структурами 

.center.width-90[![](./figures/pic/cheXpert-tab.png)]
.center.caption-fig[Значення AUC для моделей, навчених iз використанням рiзних пiдходiв. Значення у дужках отриманi пiсля додаткового навчання протягом 15 епох (2-й / 3-й запуск)]

---

class: middle, 
##  Ансамблева класифікація у федеративному навчаннi

.center.width-100[![](./figures/pic/fd-param.png)]
.center.caption-fig[Основнi параметри FedAvg та їхнi значення, використанi в експериментах для ансамблю опорних моделей у
федеративному навчаннi]

---

class: middle,  
##  Ансамблева класифікація у федеративному навчаннi

.center.width-100[![](./figures/pic/fl-local.png)]
.center.caption-fig[Типовi кривi валiдацiйних втрат а) та валiдацiйної точностi б) для архiтектури LCNet050 з рiзною кiлькiстю опорних моделей
$N\_{MB} \in \\{1, 2, 4\\}$, кiлькiстю локальних епох $N\_{le} \in \\{1, 10, 100\\}$  для розмiру пакету $N\_b = 32$]

---

class: middle,
##  Ансамблева класифікація у федеративному навчаннi 

Максимальнi значення точностi досягнутi для рiзної кiлькостi локальних епох $N\_{le}$ та кiлькостi опорних моделей $N\_{MB}$. Жирним шрифтом видiлено максимальне значення точностi для конкретного $N\_{le}$ серед усiх розглянутих опорних моделей $N\_{MB}$ 

.width-100[![](./figures/pic/fl-max.png)]

---

class: middle 
##  Генеративна аугментація даних на основі дистиляції набору даних (GDADD)

.width-100[![](./figures/pic/path-syn.png)]
.center.caption-fig[Приклади синтезованих (ліворуч) та реконструйованих (праворуч) зображень із набору даних PathMNIST для різної кількості
зображень на клас: 1 (а, б) та 10 (в, г)]

---


class: middle 
##  Генеративна аугментація даних на основі дистиляції набору даних (GDADD)

.width-100[![](./figures/pic/cifar-100-ipc.png)]
.center.caption-fig[Точність на валідаційній вибірці. Вплив на ефективність моделі кількості дистильованих зображень на клас для набору даних CIFAR-100. Вертикальні відрізки показують стандартне відхилення точності після 5 запусків]

---

class: middle
## Генеративна аугментація даних на основі дистиляції набору даних (GDADD)

.larger-x[

| Експеримент | CIFAR-10 | CIFAR-100 |
|---|:---:|:---:|
| DD, повний оригінальний набір даних$^1$  | 0.848 ± 0.001 | 0.562 ± 0.003 |
| .bold[Наш метод, дистильований менший набір даних (GDADD)] | <span style="color:#2e7d32; font-weight:bold;">0.879 ± 0.001</span> | <span style="color:#2e7d32; font-weight:bold;">0.591 ± 0.003</span> |
]

 .footnote[$^1$ G. Cazenavette, T. Wang, A. Torralba, A. A. Efros, and J.-Y. Zhu, “Dataset
distillation by matching training trajectories,” in Proceedings of the IEEE/CVF
conference on computer vision and pattern recognition, 2022, pp. 4750–4759.]

---

class: middle 
##  Генеративна аугментація даних на основі дистиляції набору даних (GDADD)

.width-100[![](./figures/pic/path-ipc.png)]
.center.caption-fig[Вплив на ефективність моделі кількості дистильованих зображень на клас для набору даних PathMNIST. Вертикальні відрізки показують стандартне відхилення точності після 5 запусків]

---

exclude: true 
class: middle 

.width-100[![](./figures/pic/derma-ipc.png)]
.center.caption-fig[Вплив на ефективність моделі кількості дистильованих зображень на клас для набору даних DermaMNIST. Вертикальні відрізки показують стандартне відхилення точності після 5 запусків]

---

exclude: true 
class: middle 

.width-100[![](./figures/pic/retana-ipc.png)]
.center.caption-fig[Точність на валідаційній вибірці. Вплив на ефективність моделі кількості дистильованих зображень на клас для набору даних RetinaMNIST. Вертикальні відрізки показують стандартне відхилення точності після 5 запусків]

---

class: middle 
##  Генеративна аугментація даних на основі дистиляції набору даних (GDADD)

.caption-fig[Максимальні значення точності на валідаційній вибірці для датасету зі слабким дисбалансом класів (PathMNIST) та датасетів із вираженим дисбалансом класів (DermaMNIST, RetinaMNIST)]
.width-100[![](./figures/pic/medmnist-acc2.png)]

---


class: middle

## Практичне значення отриманих результатів 1

.bold[Запропонована технологія попередньої обробки 2D рентгенограм] дозволяє .bold[зосередити] аналіз на клінічно значущих ділянках і .bold[покращити] результати діагностики окремих легеневих захворювань .bold[за рахунок] зменшення впливу нецільових анатомічних структур на результат класифікації та зменшення розмірності вхідних даних у .bold[3,2 ± 0,7 рази] (середня частка площі сегментації &mdash; 0,32 ± 0,06). .bold[Експериментально встановлено], що вплив сегментації на результати класифікації є нерівномірним залежно від типу патології та розміру вибірки: для малих та незбалансованих наборів даних (JSRT, BSE-JSRT) сегментація суттєво покращує здатність моделі до навчання, тоді як для великого набору даних (CheXpert) її вплив на якість діагностики є обмеженим, оскільки модель здатна самостійно виокремити релевантні ознаки з достатньо великої вибірки; .bold[покращення діагностичної точності] на CheXpert спостерігалося лише для окремих класів (.bold[Lung Opacity, Consolidation] та .bold[Pleural Other]).


---

class:  middle

## Практичне значення отриманих результатів 2

.bold[Застосування сегментації у поєднанні з аугментацією даних]  забезпечило покращення діагностичної точності для .bold[10 із 14] досліджуваних патологій порівняно з моделлю, навченою лише на сегментованих зображеннях (без аугментації). .bold[Зменшення кількості нерелевантних ознак] завдяки сегментації є особливо корисним для невеликих вибірок, де обмежена кількість прикладів підвищує ризик того, що модель почне враховувати випадкові патерни у фонових областях зображення (поза межами легень) замість клінічно значущих ознак. Для великих вибірок цей ризик зменшується, оскільки достатня кількість прикладів дозволяє моделі самостійно навчитися ігнорувати нерелевантні області зображення без попередньої сегментації. 

---

class:  middle

## Практичне значення отриманих результатів 3


.bold[Запропонований метод класифікації у федеративному навчанні], що ґрунтується на ансамблі опорних моделей у поєднанні з архітектурами низької обчислювальної складності за стратегією «ширина важливіша за глибину», .bold[дозволяє] підвищити узагальнювальну здатність моделі та зменшити ризик перенавчання .bold[за рахунок] зменшення дисперсії передбачень при агрегуванні частково некорельованих похибок окремих моделей. .bold[Експериментально встановлено], що чутливість моделі до кількості .bold[локальних епох] між раундами усереднення FedAvg зростає зі збільшенням кількості опорних моделей в ансамблі. .bold[Найбільшу різницю] валідаційної точності між максимальною та мінімальною кількістю локальних епох отримано для моделі з чотирма опорними архітектурами ($\NMB = 4$) &mdash; .bold[13,39%]. Для моделі з двома опорними архітектурами ($\NMB = 2$) ця різниця становила .bold[5%], а для однієї базової моделі ($\NMB = 1$) лише .bold[1,89%]. При недостатній кількості локальних епох траєкторії навчання опорних моделей зближуються, що знижує виграш від ансамблювання.

---

class: middle

## Практичне значення отриманих результатів 4

 .bold[Cегментація анатомічних структур] та .bold[вилучення з рентгенограм тіней кісток] дозволяє .bold[зменшити перекриття] патологічних ознак кістковими структурами, а також додатково .bold[скоротити розмірність] вхідних даних приблизно у .bold[2 рази] (середнє значення частки релевантної площі &mdash; 0,15 ± 0,04) за рахунок вилучення нерелевантних ознак.

---

class: middle

## Практичне значення отриманих результатів 5

.bold[Метод виключення викидів], що ґрунтується на проєкції розподілу масок у простір зниженої розмірності методом t-SNE з подальшою пороговою фільтрацією відносно ядра даних, .bold[дозволяє] контролювати статистичну надлишковість у даних, обирати для навчання  маски, форма яких є типовою для вибірки (близькою до ядра розподілу) і відфільтрувати нетипові маски.

---

class:  middle

## Практичне значення отриманих результатів 6

.bold[Генеративна аугментація даних GDADD] дозволяє .bold[збільшити кількість синтетичних зображень на клас] і синтезувати набір даних, обсяг якого наближається до реального набору даних. За рахунок цього синтезовані зображення .bold[кодують ширший спектр інформативних ознак], що дозволяє моделям, навченим на такому наборі, досягати узагальнювальної здатності, зіставної з моделями, навченими на значно більшому реальному наборі даних.  .bold[Експериментально підтверджено], що на збалансованому наборі даних PathMNIST валідаційна точність класифікації моделей, навчених на даних, синтезованих методом GDADD (.bold[0,917 ± 0,003]), є дещо вищою за класичні згорткові архітектури (ResNet-18, ResNet-50) та   перевищує результати методів автоматизованого машинного навчання (auto-sklearn, AutoKeras, Google AutoML Vision) .bold[на 9,9-28,1%].

???
Розроблені методи з використанням сегментації, вилучення тіней кісток, виключення викидів, генеративної аугментації даних та ансамблювання опорних моделей у рамках федеративного навчання є взаємодоповнювальними за характером дії: перші чотири методи спрямовані на послідовне зменшення різних типів надлишковості та шуму  на рівні вхідних даних (просторової &mdash; сегментація, структурної &mdash; вилученням тіней кісток, статистичної &mdash; виключення викидів) та компенсацію дефіциту репрезентативності класів (аугментація даних), тоді як ансамблювання опорних моделей забезпечує підвищення надійності рішення на рівні агрегації прогнозів. Ефективність кожного компонента підтверджено експериментально за окремою лінією дослідження; частину методів інтегровано на рівні програмної платформи, що обґрунтовує перспективність подальшого застосування розроблених методів для підвищення узагальнювальної здатності та надійності систем автоматизованого аналізу візуальних даних до рівня продуктивності, зіставного з лікарями-експертами; кількісна оцінка сукупного ефекту в єдиному наскрізному експерименті становить завдання подальших досліджень.

---


class:  middle
# Публікації за темою дисертації

Основні результати за темою дисертації були висвітлені в .bold[22] наукових працях, які розкривають основний зміст дисертації, зокрема у 16 наукових публікаціях, з яких:
- .bold[1 стаття] у закордонному фаховому виданні першого квартиля (Q1), 
- .bold[7 статей] у закордонних фахових виданнях третього квартиля (Q3), 
- .bold[6 статей] у закордонних фахових виданнях четвертого квартиля (Q4)
- .bold[1 стаття] у періодичному закордонному фаховому виданні, яке індексується у Scopus, без квартильного рейтингу,
- .bold[1 стаття] у фаховому виданні України категорії Б,

а також у .bold[6 матеріалах науково-технічних конференцій]. Із 22 наукових праць 21 опубліковано у закордонних виданнях, які проіндексовані у базі даних Scopus.

---

class:  middle, 

# Публікації за темою дисертації

.smaller-x[
.pub-list[
.pub-item[
.pub-year[1.]
.pub-content[
.pub-title[Generative Data Augmentation by Dataset Distillation.]
.pub-authors[Gordienko, Y., Nowakowski, G., Kochura, Y., Taran, V., & Stirenko, S.]
.pub-venue[Communications in Computer and Information Science, 2026, vol. 2696, pp. 105–118.]
.pub-meta[.pub-doi[[10.1007/978-3-032-17216-7_9](https://doi.org/10.1007/978-3-032-17216-7_9)] .pub-issn[1865-0929] .pub-scopus[Scopus] .pub-q4[Q4]]
]
]

.pub-item[
.pub-year[2.]
.pub-content[
.pub-title[Multi-Backbone Ensembling for Performance Improvement in Federated Learning Setup.]
.pub-authors[Gordienko, Y., Gordienko, N., El Mhamdi, E. M., Kochura, Y., & Stirenko, S.]
.pub-venue[Lecture Notes in Networks and Systems, 2026, vol. 1598, pp. 129–138.]
.pub-meta[.pub-doi[[10.1007/978-3-032-04160-9_12](https://doi.org/10.1007/978-3-032-04160-9_12)] .pub-issn[2367-3370] .pub-scopus[Scopus] .pub-q4[Q4]]
]
]

.pub-item[
.pub-year[3.]
.pub-content[
.pub-title[UAeroNet: Domain-Specific Dataset for Automation of Unmanned Aerial Vehicles.]
.pub-authors[Kochura, Y., Trochun, Y., Taran, V., Gordienko, Y., Rokovyi, O., & Stirenko, S.]
.pub-venue[Information, Computing and Intelligent Systems, no. 7, pp. 83–95, 2025.]
.pub-meta[.pub-doi[[10.20535/2786-8729.7.2025.341779](https://doi.org/10.20535/2786-8729.7.2025.341779)] .pub-issn[2786-8729] .pub-scopus[Фахове видання України] .pub-q4[Б]]
]
]

.pub-item[
.pub-year[4.]
.pub-content[
.pub-title[Multimodal Metadata Augmentation for Federated Learning in Medical Applications.]
.pub-authors[Gordienko, Y., Shulha, M., Kochura, Y., Rokovyi, O., Taran, V., Alienin, O., & Stirenko, S.]
.pub-venue[Lecture Notes in Networks and Systems, 2024, vol. 1002, pp. 537–547.]
.pub-meta[.pub-doi[[10.1007/978-981-97-3299-9_43](https://doi.org/10.1007/978-981-97-3299-9_43)] .pub-issn[2367-3370] .pub-scopus[Scopus] .pub-q4[Q4]]
]
]

]
]

---

class:  middle,

# Публікації за темою дисертації

.smaller-x[
.pub-list[
.pub-item[
.pub-year[5.]
.pub-content[
.pub-title[Ensemble Knowledge Distillation for Edge Intelligence in Medical Applications.]
.pub-authors[Gordienko, Y., Shulha, M., Kochura, Y., Rokovyi, O., Alienin, O., Taran, V., & Stirenko, S.]
.pub-venue[Studies in Computational Intelligence, 2023, vol. 1100, pp. 135–168.]
.pub-meta[.pub-doi[[10.1007/978-3-031-32095-8_5](https://doi.org/10.1007/978-3-031-32095-8_5)] .pub-issn[1860-949X] .pub-scopus[Scopus] .pub-q4[Q4]]
]
]

.pub-item[
.pub-year[6.]
.pub-content[
.pub-title[Fuzzy Metadata Augmentation for Multimodal Data Classification.]
.pub-authors[Gordienko, Y., Shulha, M., Kochura, Y., Rokovyi, O., Alienin, O., & Stirenko, S.]
.pub-venue[Lecture Notes on Data Engineering and Communications Technologies, 2023, vol. 166, pp. 157–172.]
.pub-meta[.pub-doi[[10.1007/978-981-99-0835-6_11](https://doi.org/10.1007/978-981-99-0835-6_11)] .pub-issn[2367-4512] .pub-scopus[Scopus] .pub-q3[Q3]]
]
]

.pub-item[
.pub-year[7.]
.pub-content[
.pub-title[Edge Intelligence for Medical Applications Under Field Conditions.]
.pub-authors[Taran, V., Gordienko, Y., Rokovyi, O., Alienin, O., Kochura, Y., & Stirenko, S.]
.pub-venue[Lecture Notes on Data Engineering and Communications Technologies, 2022, vol. 135, pp. 71–80.]
.pub-meta[.pub-doi[[10.1007/978-3-031-04809-8_6](https://doi.org/10.1007/978-3-031-04809-8_6)] .pub-issn[2367-4512] .pub-scopus[Scopus] .pub-q3[Q3]]
]
]

.pub-item[
.pub-year[8.]
.pub-content[
.pub-title[Artificial Intelligence Platform for Distant Computer-Aided Detection (CADe) and Computer-Aided Diagnosis (CADx) of Human Diseases.]
.pub-authors[Alienin, O., Rokovyi, O., Gordienko, Y., Kochura, Y., Taran, V., & Stirenko, S.]
.pub-venue[Lecture Notes on Data Engineering and Communications Technologies, 2022, vol. 135, pp. 91–100.]
.pub-meta[.pub-doi[[10.1007/978-3-031-04809-8_8](https://doi.org/10.1007/978-3-031-04809-8_8)] .pub-issn[2367-4512] .pub-scopus[Scopus] .pub-q3[Q3]]
]
]
]
]

---

class:  middle,

# Публікації за темою дисертації

.smaller-xm[
.pub-list[
.pub-item[
.pub-year[9.]
.pub-content[
.pub-title[Deep Learning for Melanoma Detection with Testing Time Data Augmentation.]
.pub-authors[Doms, V., Gordienko, Y., Kochura, Y., Rokovyi, O., Alienin, O., & Stirenko, S.]
.pub-venue[Lecture Notes on Data Engineering and Communications Technologies, 2021, vol. 82, pp. 131–140.]
.pub-meta[.pub-doi[[10.1007/978-3-030-80475-6_13](https://doi.org/10.1007/978-3-030-80475-6_13)] .pub-issn[2367-4512] .pub-scopus[Scopus]]
]
]

.pub-item[
.pub-year[10.]
.pub-content[
.pub-title["Last Mile" Optimization of Edge Computing Ecosystem with Deep Learning Models and Specialized Tensor Processing Architectures.]
.pub-authors[Gordienko, Y., Kochura, Y., Taran, V., Gordienko, N., Rokovyi, O., Alienin, O., & Stirenko, S.]
.pub-venue[Advances in Computers, 2021, vol. 122, pp. 303–341.]
.pub-meta[.pub-doi[[10.1016/bs.adcom.2020.10.003](https://doi.org/10.1016/bs.adcom.2020.10.003)] .pub-issn[0065-2458] .pub-scopus[Scopus] .pub-q1[Q1]]
]
]

.pub-item[
.pub-year[11.]
.pub-content[
.pub-title[Scaling Analysis of Specialized Tensor Processing Architectures for Deep Learning Models.]
.pub-authors[Gordienko, Y., Kochura, Y., Taran, V., Gordienko, N., Rokovyi, A., Alienin, O., & Stirenko, S.]
.pub-venue[Studies in Computational Intelligence, 2020, vol. 866, pp. 65–99.]
.pub-meta[.pub-doi[[10.1007/978-3-030-31756-0_3](https://doi.org/10.1007/978-3-030-31756-0_3)] .pub-issn[1860-949X] .pub-scopus[Scopus] .pub-q4[Q4]]
]
]

.pub-item[
.pub-year[12.]
.pub-content[
.pub-title[Effect of Data Augmentation and Lung Mask Segmentation for Automated Chest Radiograph Interpretation of Some Lung Diseases.]
.pub-authors[Gang, P., Zeng, W., Gordienko, Y., Kochura, Y., Alienin, O., Rokovyi, O., & Stirenko, S.]
.pub-venue[Communications in Computer and Information Science, 2019, vol. 1142, pp. 333–340.]
.pub-meta[.pub-doi[[10.1007/978-3-030-36808-1_36](https://doi.org/10.1007/978-3-030-36808-1_36)] .pub-issn[1865-0929] .pub-scopus[Scopus] .pub-q3[Q3]]
]
]
]
]

---

class:  middle,

# Публікації за темою дисертації

.smaller-xm[
.pub-list[
.pub-item[
.pub-year[13.]
.pub-content[
.pub-title[Batch Size Influence on Performance of Graphic and Tensor Processing Units During Training and Inference Phases.]
.pub-authors[Kochura, Y., Gordienko, Y., Taran, V., Gordienko, N., Rokovyi, A., Alienin, O., & Stirenko, S.]
.pub-venue[Advances in Intelligent Systems and Computing, 2019, vol. 938, pp. 658–668.]
.pub-meta[.pub-doi[[10.1007/978-3-030-16621-2_61](https://doi.org/10.1007/978-3-030-16621-2_61)] .pub-issn[2194-5357] .pub-scopus[Scopus] .pub-q4[Q4]]
]
]

.pub-item[
.pub-year[14.]
.pub-content[
.pub-title[Deep Learning with Lung Segmentation and Bone Shadow Exclusion Techniques for Chest X-Ray Analysis of Lung Cancer.]
.pub-authors[Gordienko, Y., Gang, P., Hui, J., Zeng, W., Kochura, Y., Alienin, O., Rokovyi, O., & Stirenko, S.]
.pub-venue[Advances in Intelligent Systems and Computing, 2018, vol. 754, pp. 638–647.]
.pub-meta[.pub-doi[[10.1007/978-3-319-91008-6_63](https://doi.org/10.1007/978-3-319-91008-6_63)] .pub-issn[2194-5357] .pub-scopus[Scopus] .pub-q3[Q3]]
]
]

.pub-item[
.pub-year[15.]
.pub-content[
.pub-title[Performance Analysis of Open Source Machine Learning Frameworks for Various Parameters in Single-Threaded and Multi-Threaded Modes.]
.pub-authors[Kochura, Y., Stirenko, S., Alienin, O., Novotarskiy, M., & Gordienko, Y.]
.pub-venue[Advances in Intelligent Systems and Computing, 2018, vol. 689, pp. 243–256.]
.pub-meta[.pub-doi[[10.1007/978-3-319-70581-1_17](https://doi.org/10.1007/978-3-319-70581-1_17)] .pub-issn[2194-5357] .pub-scopus[Scopus] .pub-q3[Q3]]
]
]

]
]

---

class:  middle,

# Публікації за темою дисертації

.smaller-x[
.pub-list[

.pub-item[
.pub-year[16.]
.pub-content[
.pub-title[User-Driven Intelligent Interface on the Basis of Multimodal Augmented Reality and Brain-Computer Interaction for People with Functional Disabilities.]
.pub-authors[Gang, P., Hui, J., Stirenko, S., Gordienko, Y., Shemsedinov, T., Alienin, O., Kochura, Y., Gordienko, N., Rojbi, A., Lopez Benito, J., & Artetxe Gonzalez, E.]
.pub-venue[Advances in Intelligent Systems and Computing, 2018, vol. 886, pp. 612–631.]
.pub-meta[.pub-doi[[10.1007/978-3-030-03402-3_43](https://doi.org/10.1007/978-3-030-03402-3_43)] .pub-issn[2194-5357] .pub-scopus[Scopus] .pub-q3[Q3]]
]
]

.pub-item[
.pub-year[17.]
.pub-content[
.pub-title[Adaptive Iterative Pruning for Accelerating Deep Neural Networks.]
.pub-authors[Gordienko, Y., Kochura, Y., Taran, V., Gordienko, N., Bugaiov, A., & Stirenko, S.]
.pub-venue[11th International Scientific and Practical Conference on Electronics and Information Technologies (ELIT 2019), 2019, pp. 173–178.]
.pub-meta[.pub-doi[[10.1109/ELIT.2019.8892346](https://doi.org/10.1109/ELIT.2019.8892346)] .pub-scopus[Scopus]]
]
]

.pub-item[
.pub-year[18.]
.pub-content[
.pub-title[Performance Evaluation of Deep Learning Networks for Semantic Segmentation of Traffic Stereo-Pair Images.]
.pub-authors[Taran, V., Gordienko, Y., Gordienko, N., Rokovyi, A., Kochura, Y., Alienin, O., & Stirenko, S.]
.pub-venue[ACM International Conference Proceeding Series, 2018, pp. 73–80.]
.pub-meta[.pub-doi[[10.1145/3274005.3274032](https://doi.org/10.1145/3274005.3274032)] .pub-scopus[Scopus]]
]
]
]]

---

class:  middle,

# Публікації за темою дисертації

.smaller-xm[
.pub-list[
.pub-item[
.pub-year[19.]
.pub-content[
.pub-title[Chest X-Ray Analysis of Tuberculosis by Deep Learning with Segmentation and Augmentation.]
.pub-authors[Stirenko, S., Kochura, Y., Alienin, O., Rokovyi, O., Gordienko, Y., Gang, P., & Zeng, W.]
.pub-venue[38th International Conference on Electronics and Nanotechnology (ELNANO 2018), 2018, pp. 422–428.]
.pub-meta[.pub-doi[[10.1109/ELNANO.2018.8477564](https://doi.org/10.1109/ELNANO.2018.8477564)] .pub-scopus[Scopus]]
]
]

.pub-item[
.pub-year[20.]
.pub-content[
.pub-title[Dimensionality Reduction in Deep Learning for Chest X-Ray Analysis of Lung Cancer.]
.pub-authors[Gang, P., Zhen, W., Zeng, W., Gordienko, Y., Kochura, Y., Alienin, O., Rokovyi, O., & Stirenko, S.]
.pub-venue[10th International Conference on Advanced Computational Intelligence (ICACI 2018), 2018, pp. 878–883.]
.pub-meta[.pub-doi[[10.1109/ICACI.2018.8377579](https://doi.org/10.1109/ICACI.2018.8377579)] .pub-scopus[Scopus]]
]
]

.pub-item[
.pub-year[21.]
.pub-content[
.pub-title[Comparative Performance Analysis of Neural Networks Architectures on H2O Platform for Various Activation Functions.]
.pub-authors[Kochura, Y., Stirenko, S., & Gordienko, Y.]
.pub-venue[International Young Scientists Forum on Applied Physics and Engineering (YSF 2017), 2017, pp. 70–73.]
.pub-meta[.pub-doi[[10.1109/YSF.2017.8126654](https://doi.org/10.1109/YSF.2017.8126654)] .pub-scopus[Scopus]]
]
]

.pub-item[
.pub-year[22.]
.pub-content[
.pub-title[Comparative Analysis of Open Source Frameworks for Machine Learning with Use Case in Single-Threaded and Multi-Threaded Modes.]
.pub-authors[Kochura, Y., Stirenko, S., Alienin, O., Novotarskiy, M., & Gordienko, Y.]
.pub-venue[12th International Scientific and Technical Conference on Computer Sciences and Information Technologies (CSIT 2017), 2017, vol. 1, pp. 373–376.]
.pub-meta[.pub-doi[[10.1109/STCCSIT.2017.8098808](https://doi.org/10.1109/STC-CSIT.2017.8098808)] .pub-scopus[Scopus]]
]
]
]
]

---

# Апробація результатів дисертації

.center[<iframe src="aprobation.html" width="800" height="700" style="border:none;"></iframe>]

---

class:  middle,
# Зв'язок з науковими програмами

.larger-x.title[Робота виконана в рамках науково-дослiдного проєкту .bold[«Платформа штучного iнтелекту для дистанцiйного автоматизованого виявлення та дiагностики захворювань людини»] (реєстрацiйний номер 2020.01/0490), який реалiзовувався за рахунок грантової пiдтримки .bold[Нацiонального фонду дослiджень України] (протокол №21 вiд 16-17 вересня 2020 року) на 2020-2021 роки в рамках конкурсу «Наука для безпеки людини та суспiльства».]

???
Тема дисертацiйної роботи входить до затвердженого плану наукової роботи кафедри ОТ, що враховує розпорядження Кабiнету Мiнiстрiв України вiд 2 грудня 2020 р. № 1556-р про схвалення Концепцiї розвитку штучного iнтелекту в Українi.

---


exclude: true
class: black-slide, middle

.qr-layout[
.qr-text[

# Повний перелік

Відскануйте QR-код або перейдіть за посиланням, щоб переглянути повний перелік наукових праць.

.qr-url[🔗 https://docs.google.com/spreadsheets/d/1klLBoxAHcaCt_xi6hSAnBVTWXZqS9-j743C29vdzrUs/edit?usp=sharing]
]

.qr-box[
<div id="qr-render"></div>
.qr-caption[Сканувати камерою]
]
]

---

class: middle, center,  black-slide,  title-slide

background-image: url(./figures/pic/voice-wave.gif)
background-size: 100% 95%
background-position: center bottom
background-repeat: no-repeat


<br>
.larger-x.title[Метод глибинного машинного навчання для ідентифікації, класифікації та семантичної сегментації об’єктів]

.smaller-x[121 «Інженерія програмного забезпечення»<br> 12 «Інформаційні технології»] 

.smaller-x[Результати дисертаційного дослідження на здобуття наукового ступеня доктора фiлософії]


<br><br><br>
.larger-x[Кочура Юрій Петрович]<br><br>
.left[Науковий керiвник<br>
.bold[Гордієнко Юрій Григорович], д-р. фiз.-мат. наук, проф.]  <br>


 Київ &mdash; 2026 

---

## Зауваження рецензента Волокити А.М.

.center[<iframe src="volokyta_zauvazhennya.html" width="800" height="700" style="border:none;"></iframe>]

---

## Зауваження рецензента Шелестова А.Ю.

.center[<iframe src="zauvazhennya_shelestova.html" width="800" height="700" style="border:none;"></iframe>]

---

## Зауваження опонента Чумаченка Д.І.

.center[<iframe src="chumachenko_zauvazhennya.html" width="800" height="700" style="border:none;"></iframe>]

---

## Зауваження опонента Снитюка В.Є.

.center[<iframe src="snytyuk_zauvazhennya.html" width="800" height="700" style="border:none;"></iframe>]







