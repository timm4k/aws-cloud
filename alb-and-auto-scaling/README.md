# Application Load Balancer та Auto Scaling

---

## Завдання 1: Підготовка інфраструктури та запуск двох EC2 instances з .NET API

- Створено Security Group `alb-lab-ec2-sg` (`sg-08722aa9a6466961f`) з правилами:
  - SSH (порт `22`) з власного IP
  - Custom TCP (порт `5000`) з діапазону Default VPC (`172.31.0.0/16`)
- Запущено два EC2 інстанси (`t3.micro`, Ubuntu) у різних Availability Zones:
  - `dotnet-api-1a` (`eu-north-1a`)
  - `dotnet-api-1b` (`eu-north-1b`)
- На обох інстансах встановлено `.NET 10 SDK` та розгорнуто мінімальний ASP.NET Core Web API з ендпоінтами:
  - `GET /` — повертає `{ "host": "<hostname>", "az": "<availability-zone>", "version": "1.0.0" }`
  - `GET /health` — повертає `{ "status": "Healthy" }`
- API налаштовано як `systemd` сервіс (`myapi.service`) на порту `5000` і перевірено локально через `curl`.

![Скрін 1 — Створена Security Group alb-lab-ec2-sg з правилами SSH (порт 22) та Custom TCP (порт 5000)](screens/1.png)
![Скрін 2 — Запущені EC2 інстанси dotnet-api-1a та dotnet-api-1b у різних Availability Zones](screens/2.png)
![Скрін 3 — Перевірка роботи .NET API на dotnet-api-1a через curl](screens/3.png)
![Скрін 4 — Перевірка роботи .NET API на dotnet-api-1b через curl](screens/4.png)

**Відповіді на питання:**

- **Навіщо запускати instances у різних Availability Zones? Що станеться з сервісом, якщо одна AZ вийде з ладу?**
  Кожна Availability Zone — це ізольований дата-центр зі своїм живленням, мережею та охолодженням. Якщо одна AZ вийде з ладу, інстанси в іншій AZ продовжать працювати, а Load Balancer автоматично направлятиме туди весь трафік — сервіс залишиться доступним.
- **Чому Security Group для EC2 дозволяє порт 5000 лише з діапазону VPC, а не з `0.0.0.0/0`?**
  Щоб користувачі не могли звертатися до бекенду напряму в обхід Application Load Balancer. Весь зовнішній трафік має йти через ALB, а інстанси приймають запити на порт `5000` тільки всередині VPC (від самого ALB).

---

## Завдання 2: Створення Target Group та реєстрація instances

- Створено Target Group `dotnet-api-tg` (Protocol: `HTTP`, Port: `5000`, Target type: `Instances`).
- Налаштовано Health Check: `GET /health`, очікуваний код `200`, інтервал `15s`, `Healthy threshold: 2`, `Unhealthy threshold: 3`.
- Зареєстровано обидва інстанси (`dotnet-api-1a` та `dotnet-api-1b`) і підтверджено статус **Healthy**.

![Скрін 5 — Налаштування Target Group dotnet-api-tg та параметрів Health Check](screens/5.png)
![Скрін 6 — Зареєстровані targets у Target Group зі статусом Healthy](screens/6.png)

**Відповіді на питання:**

- **Що відбувається з трафіком, якщо один із targets стає `unhealthy`? Чи отримає він хоч один запит?**
  ALB автоматично виключає `unhealthy` target із пулу балансування та перестає надсилати на нього нові запити, доки він знову не пройде health check. Жодного нового запиту такий target не отримає.
- **Чим `HealthyThresholdCount=2` відрізняється від `HealthyThresholdCount=1` на практиці? Коли перший варіант кращий?**
  При `1` сервер вважається здоровим одразу після першої успішної відповіді `/health`, а при `2` — лише після двох успішних перевірок поспіль. Значення `2` краще на практиці, бо захищає від «флапінгу» (коли сервер ледве стартував або працює нестабільно і може знову впасти).

---

## Завдання 3: Створення Application Load Balancer та тестування балансування

- Створено Security Group `alb-lab-alb-sg` (`sg-0e12aed9246754df7`) з inbound-правилом HTTP (порт `80`, `0.0.0.0/0`).
- Створено Application Load Balancer `dotnet-api-alb` (Internet-facing, IPv4, підмережі в `eu-north-1a` та `eu-north-1b`) з Listener `HTTP:80`, що перенаправляє трафік у `dotnet-api-tg`.
- Перевірено роботу через DNS-ім'я ALB: запити почергово обслуговуються інстансами з `eu-north-1a` та `eu-north-1b`.

![Скрін 7 — Створений Application Load Balancer dotnet-api-alb у стані Active](screens/7.png)
![Скрін 8 — Відповідь через DNS-ім'я ALB від інстансу в eu-north-1a](screens/8.png)
![Скрін 9 — Відповідь через DNS-ім'я ALB від інстансу в eu-north-1b](screens/9.png)

**Відповіді на питання:**

- **Чому DNS-ім'я ALB є кращим способом підключення ніж IP-адреса? Як ALB масштабується «під капотом»?**
  IP-адреси ALB динамічно змінюються, бо AWS автоматично додає або замінює вузли балансувальника під навантаженням і оновлює DNS-записи. Тому підключатися потрібно саме через DNS-ім'я, яке завжди вказує на актуальні IP.
- **Що означає `scheme: internet-facing` і коли використовують `internal` ALB?**
  `internet-facing` означає, що ALB має публічні IP-адреси та приймає запити з інтернету. `internal` ALB має лише приватні IP-адреси всередині VPC і використовується для внутрішніх сервісів (наприклад, між мікросервісами без доступу ззовні).

---

## Завдання 4: Перевірка відмовостійкості (Failover)

- На інстансі `dotnet-api-1a` зупинено сервіс `myapi` (`sudo systemctl stop myapi`).
- У Target Group `dotnet-api-tg` статус `dotnet-api-1a` змінився на **Unhealthy**, а весь трафік через ALB автоматично пішов на `dotnet-api-1b` без помилок для клієнта.
- Після повторного запуску сервісу (`sudo systemctl start myapi`) інстанс повернувся у стан **Healthy** і знову почав приймати трафік.

![Скрін 10 — Failover: після зупинки myapi один target став Unhealthy, інший продовжує роботу](screens/10.png)
![Скрін 11 — Відновлення після запуску сервісу: обидва targets знову Healthy](screens/11.png)

**Відповіді на питання:**

- **Скільки секунд проходить від зупинки API до того, як ALB перестане надсилати на нього запити? Покажіть розрахунок.**
  За нашими налаштуваннями (`Interval = 15s`, `Unhealthy threshold = 3`): \(3 \times 15 = 45\) секунд (плюс до 15 секунд очікування до наступної перевірки, тобто приблизно 45–60 секунд).
- **Що станеться з запитами, що «потрапили» на instance саме в момент, коли ALB вирішив його виключити? Чи отримає користувач помилку?**
  Якщо процес на інстансі вже зупинився, запит, який встиг піти туди до завершення 3-х невдалих health check-ів, отримає помилку (наприклад, `502 Bad Gateway`). Якщо ж target переходить у стан `draining` (при штатному відключенні), ALB дочекається завершення поточних з'єднань і не надсилатиме нових.

---

## Завдання 5: Custom AMI, Launch Template та Auto Scaling Group

- З інстансу `dotnet-api-1a` створено Custom AMI `dotnet-api-ami` (`ami-079299ebf4a086ec3`).
- Створено Launch Template `dotnet-api-lt` (`lt-00c89102d52ba87da`) на базі `dotnet-api-ami` (`t3.micro`, `my-ec2-key`, `alb-lab-ec2-sg`, User Data для запуску `myapi`).
- Створено Auto Scaling Group `dotnet-api-asg` у підмережах `eu-north-1a` та `eu-north-1b`:
  - Прив'язано до Target Group `dotnet-api-tg`
  - Health checks: `EC2, ELB`, Grace period: `120` секунд
  - Розмір групи: `Min: 2`, `Desired: 2`, `Max: 5`
- Усі 4 targets (2 початкові + 2 від ASG) перейшли у стан **Healthy**.

![Скрін 12 — Створений Custom AMI dotnet-api-ami](screens/12.png)
![Скрін 13 — Створений Launch Template dotnet-api-lt](screens/13.png)
![Скрін 14 — Налаштування Auto Scaling Group dotnet-api-asg](screens/14.png)
![Скрін 15 — Target Group dotnet-api-tg з інстансами Auto Scaling Group у стані Healthy](screens/15.png)

**Відповіді на питання:**

- **Чому `Health Check Type: ELB` кращий за `EC2` для instances за Load Balancer?**
  `EC2` перевіряє лише те, чи працює сама віртуальна машина. `ELB` перевіряє ще й відповідь самої аплікації через Target Group (`/health`). Якщо .NET API зависне або впаде, але ОС ще жива, `ELB` health check це виявить і ASG замінить проблемний інстанс.
- **Що таке `Health Check Grace Period` і чому без нього ASG може одразу видалити щойно запущений instance?**
  Це час очікування після запуску нового інстансу (у нас `120` секунд), протягом якого ASG не реагує на статус `unhealthy`. Без нього ASG міг би одразу позначити новий інстанс як нездоровий і видалити його ще до того, як ОС завантажиться, виконається User Data і стартує `.NET API`.

---

## Завдання 6: Target Tracking Scaling Policy

- Для `dotnet-api-asg` створено динамічну політику масштабування `cpu-target-tracking` (Target tracking scaling, `Average CPU utilization = 70%`, warmup `60s`).
- Перевірено автоматично створені CloudWatch Alarms (High та Low) для відстеження завантаження CPU.

![Скрін 16 — Створена політика Target Tracking Scaling cpu-target-tracking](screens/16.png)
![Скрін 17 — Автоматично створені CloudWatch Alarms для Target Tracking Policy](screens/17.png)

**Відповіді на питання:**

- **Чому `ScaleInCooldown` (300с) значно більший за `ScaleOutCooldown` (60с)? Що станеться, якщо зробити їх однаковими?**
  Навантаження потрібно обробляти швидко (scale-out за 60с), щоб користувачі не відчували затримок. А зменшувати кількість серверів (scale-in) потрібно обережно (300с), щоб переконатися, що пік справді минув. Якщо зробити їх однаковими, виникне «осциляція» — інстанси постійно створюватимуться і видалятимуться при коротких коливаннях навантаження.
- **Target Tracking Policy підтримує метрику `ALBRequestCountPerTarget` — в яких сценаріях вона точніша за CPU для масштабування .NET API?**
  Коли API виконує переважно I/O-операції (запити до бази даних, зовнішніх API або файлів), де CPU може залишатися низьким, але кількість одночасних запитів і черг уже перевантажує сервер.

---

## Завдання 7: Step Scaling Policy

- Видалено попередню політику `cpu-target-tracking`.
- Створено CloudWatch Alarm `cpu-above-70` (`CPUUtilization > 70%` для `dotnet-api-asg`, період `5 minutes`).
- Створено Step Scaling Policy `cpu-step-out` з кроками масштабування:
  - `70 <= CPUUtilization < 80` → додати `1` instance
  - `80 <= CPUUtilization < 90` → додати `2` instances
  - `90 <= CPUUtilization < +infinity` → додати `3` instances

![Скрін 18 — CloudWatch Alarm cpu-above-70 для відстеження перевищення CPU понад 70%](screens/18.png)
![Скрін 19 — Step Scaling Policy cpu-step-out з налаштованими кроками масштабування](screens/19.png)

**Відповіді на питання:**

- **Чому Step Scaling Policy потребує окремо створеного CloudWatch Alarm, тоді як Target Tracking Policy створює Alarms автоматично?**
  Target Tracking працює за простим правилом «тримати метрику на рівні X», тому AWS сам знає, які High/Low аларми створити. Step Scaling дає повний ручний контроль над тим, яка саме метрика, поріг і кроки реагування використовуються, тому Alarm потрібно створювати і прив'язувати вручну.
- **`AdjustmentType: ChangeInCapacity` vs `PercentChangeInCapacity` — коли доцільно використовувати відсотковий варіант?**
  `PercentChangeInCapacity` доцільно використовувати для великих кластерів (десятки чи сотні інстансів), де додавання 1–2 серверів майже не впливає на загальну потужність, а додавання, наприклад, `+25%` пропорційно масштабує систему.
