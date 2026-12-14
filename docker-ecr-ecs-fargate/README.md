# Docker, ECR та ECS Fargate

## Завдання 1: Створення ASP.NET Minimal API проєкту

### Виконання

- Створено проєкт [`MyApi`](./MyApi) на базі .NET 8 (`MyApi.csproj`, `Program.cs`).
- Реалізовано два ендпоінти:
  - `GET /` — повертає JSON `{ "status": "ok", "version": "1.0.0" }`.
  - `GET /health` — health check через `app.MapHealthChecks("/health")`, що повертає `Healthy`.

### Відповіді на питання

- **Навіщо потрібен окремий `/health` endpoint для ECS?**  
  ECS (та балансувальники навантаження ALB) періодично опитують `/health`, щоб перевірити, чи контейнер живий і готовий приймати трафік. Якщо `/health` перестає відповідати `200 OK`, ECS автоматично перезапускає нездоровий Task.
- **Що потрібно додати в `Program.cs`, щоб health check запрацював?**  
  Потрібно зареєструвати сервіс `builder.Services.AddHealthChecks();` та замапити маршрут `app.MapHealthChecks("/health");`.

---

## Завдання 2: Написання Dockerfile (multi-stage build)

### Виконання

- Створено [`MyApi/Dockerfile`](./MyApi/Dockerfile) з двома етапами:
  - `build` (`mcr.microsoft.com/dotnet/sdk:8.0`) — копіює `.csproj`, виконує `dotnet restore`, копіює решту коду та збирає релізний артефакт (`dotnet publish -c Release`).
  - `final` (`mcr.microsoft.com/dotnet/aspnet:8.0`) — копіює лише зібрані файли з `/app/publish` та запускає `dotnet MyApi.dll` на порту `8080`.
- Створено [`MyApi/.dockerignore`](./MyApi/.dockerignore) із виключенням `**/bin/`, `**/obj/`, `.git`, `**/appsettings.Development.json`.

### Відповіді на питання

- **Чому спочатку копіюється тільки `.csproj`, а потім весь код?**  
  Для використання кешування шарів Docker. Залежності (`dotnet restore`) змінюються рідко, тому при зміні лише C#-коду Docker бере закешований шар із відновленими пакетами, що значно прискорює збірку.
- **Які переваги multi-stage build з точки зору безпеки?**  
  У фінальний образ не потрапляють .NET SDK, компілятори, вихідний код та зайві інструменти розробки — лише мінімальний runtime (`aspnet:8.0`) і скомпільовані бінарники, що суттєво зменшує поверхню атаки.

---

## Завдання 3: Локальна збірка та запуск контейнера

### Виконання

- Зібрано образ `my-api:latest` та запущено контейнер `my-api-local` з пробросом порту `8080:8080`.
- Перевірено роботу ендпоінтів локально:

**Перевірка `http://localhost:8080/health`:**

![Локальний health check](https://raw.githubusercontent.com/timm4k/aws-cloud/main/docker-ecr-ecs-fargate/screens/1.png)

**Перевірка `http://localhost:8080/`:**

![Локальний root endpoint](https://raw.githubusercontent.com/timm4k/aws-cloud/main/docker-ecr-ecs-fargate/screens/2.png)

**Шари та деталі зібраного образу у Docker Desktop:**

![Шари образу](https://raw.githubusercontent.com/timm4k/aws-cloud/main/docker-ecr-ecs-fargate/screens/3.png)

**Образ my-api:latest у списку Docker Images:**

![Список образів Docker Desktop](https://raw.githubusercontent.com/timm4k/aws-cloud/main/docker-ecr-ecs-fargate/screens/4.png)

### Відповіді на питання

- **Якщо `/health` не відповідає — де шукати причину: у Dockerfile чи в `Program.cs`?**  
  Причина може бути в обох місцях: у `Program.cs` (якщо не додано `AddHealthChecks()`/`MapHealthChecks("/health")`) або в `Dockerfile` (якщо не задано `ASPNETCORE_URLS=http://+:8080` чи не відкрито порт `8080`).

---

## Завдання 4: Створення ECR репозиторію

### Виконання

- У регіоні `eu-north-1` створено приватний репозиторій **Amazon ECR** з назвою `my-api` та увімкненим скануванням образів (`scanOnPush=true`).
- URI репозиторію: `269469928922.dkr.ecr.eu-north-1.amazonaws.com/my-api`.

**Створений репозиторій `my-api` в Amazon ECR:**

![Репозиторій my-api в ECR](https://raw.githubusercontent.com/timm4k/aws-cloud/main/docker-ecr-ecs-fargate/screens/5.png)

### Відповіді на питання

- **Чому ECR є кращим вибором для ECS, ніж Docker Hub?**  
  ECR нативно інтегрований з AWS IAM (не потрібно зберігати окремі логіни/паролі), працює всередині мережі AWS із високою швидкістю завантаження, підтримує вбудоване сканування вразливостей і не має жорстких лімітів на pull-запити, як Docker Hub.
- **Що таке Lifecycle Policy в ECR і навіщо вона потрібна?**  
  Це набір правил автоматичного очищення старих або нетегованих (`untagged`) образів у репозиторії (наприклад, зберігати лише останні 10 версій), щоб не накопичувати сміття і не платити за зайве сховище.

---

## Завдання 5: Push образу в Amazon ECR

### Виконання

- Виконано аутентифікацію Docker в ECR (`aws ecr get-login-password`), тегування образу та `docker push` у `269469928922.dkr.ecr.eu-north-1.amazonaws.com/my-api:latest`.

**Образ `my-api:latest` у репозиторії Amazon ECR:**

![Образ latest в ECR](https://raw.githubusercontent.com/timm4k/aws-cloud/main/docker-ecr-ecs-fargate/screens/6.png)

---

## Завдання 6: Створення IAM ролі для ECS Task Execution

### Виконання

- Створено IAM-роль `ecsTaskExecutionRole` з trusted entity `ecs-tasks.amazonaws.com`.
- Прикріплено AWS Managed Policy `AmazonECSTaskExecutionRolePolicy`.

### Відповіді на питання

- **У чому різниця між `executionRoleArn` і `taskRoleArn` у Task Definition?**
  - **`executionRoleArn`** — роль для самого агента ECS (щоб завантажити образ з ECR та відправляти логи в CloudWatch).
  - **`taskRoleArn`** — роль для коду всередині контейнера (щоб сам застосунок міг звертатися до інших сервісів AWS, наприклад, читати з S3 чи DynamoDB).

---

## Завдання 7: Створення ECS Cluster та Task Definition

### Виконання

- Створено ECS Cluster `my-cluster` у регіоні `eu-north-1`.
- Створено CloudWatch Log Group `/ecs/my-api`.
- Підготовлено [`task-definition.json`](./task-definition.json) (`FARGATE`, `awsvpc`, CPU `256`, Memory `512`, порт `8080`, драйвер логів `awslogs`) та зареєстровано ревізію `my-api:1`.

---

## Завдання 8: Запуск ECS Service на Fargate

### Виконання

- Отримано Default VPC та публічну підмережу, створено Security Group `my-api-sg` з дозволом вхідного TCP-трафіку на порт `8080` (`0.0.0.0/0`).
- Запущено ECS Service `my-api-service` (`launchType: FARGATE`, `desiredCount: 1`, `assignPublicIp: ENABLED`).
- Контейнер перейшов у стан `RUNNING` з публічним IP `13.51.36.188`.

**Перевірка `http://13.51.36.188:8080/health` на запущеному Fargate Task:**

![Fargate health check](https://raw.githubusercontent.com/timm4k/aws-cloud/main/docker-ecr-ecs-fargate/screens/7.png)

**Перевірка `http://13.51.36.188:8080/` (версія `1.0.0`):**

![Fargate root endpoint v1](https://raw.githubusercontent.com/timm4k/aws-cloud/main/docker-ecr-ecs-fargate/screens/8.png)

**Стан сервісу `my-api-service` в AWS ECS Console (`Active`, `1/1 tasks running`):**

![ECS Service Active](https://raw.githubusercontent.com/timm4k/aws-cloud/main/docker-ecr-ecs-fargate/screens/9.png)

### Відповіді на питання

- **Чому Task розміщується у публічній підмережі з `assignPublicIp: ENABLED`, а не в приватній?**  
  Щоб Task міг напряму вийти в інтернет для завантаження образу з ECR (без платного NAT Gateway) і щоб ми могли звернутися до нього напряму за публічним IP без Load Balancer.
- **Що відбудеться з сервісом, якщо Task впаде?**  
  ECS Service автоматично зафіксує, що кількість запущених Tasks менша за `desiredCount` (1), і запустить новий Task на заміну.

---

## Завдання 9: Перегляд логів у CloudWatch

### Виконання

- Перевірено створену Log Group `/ecs/my-api` у **CloudWatch → Log groups**, куди ECS автоматично записує stdout/stderr контейнера.

**Log Group `/ecs/my-api` у CloudWatch:**

![CloudWatch Log Group](https://raw.githubusercontent.com/timm4k/aws-cloud/main/docker-ecr-ecs-fargate/screens/10.png)

### Відповіді на питання

- **Де у Task Definition вказується, куди писати логи?**  
  У блоці `containerDefinitions[].logConfiguration` (вказується `"logDriver": "awslogs"` та `"options"` з `awslogs-group`, `awslogs-region`, `awslogs-stream-prefix`).

---

## Завдання 10: Оновлення застосунку без простою

### Виконання

- Оновлено `Program.cs`: ендпоінт `/` тепер повертає `version: "2.0.0"`.
- Зібрано образ `my-api:v2`, теґовано як `:v2` та `:latest` і запушено в ECR.
- Виконано примусове оновлення сервісу (`aws ecs update-service --force-new-deployment`).
- Після запуску нового Task на публічному IP `13.50.101.119` перевірено, що `/` повертає версію `2.0.0`.

**Перевірка оновленого API (`version: "2.0.0"`) на Fargate:**

![Fargate root endpoint v2](https://raw.githubusercontent.com/timm4k/aws-cloud/main/docker-ecr-ecs-fargate/screens/11.png)

![Підтвердження відповіді v2.0.0](https://raw.githubusercontent.com/timm4k/aws-cloud/main/docker-ecr-ecs-fargate/screens/12.png)

### Відповіді на питання

- **Яка різниця між `force-new-deployment` і реєстрацією нової ревізії Task Definition?**  
  `force-new-deployment` перезапускає сервіс з **тим самим** Task Definition (наприклад, щоб підтягнути оновлений образ із тегом `:latest`), а реєстрація нової ревізії потрібна, коли змінюються параметри самого Task Definition (новий тег образу, CPU/RAM, змінні середовища тощо).
- **Як ECS гарантує відсутність простою під час оновлення?**  
  ECS використовує стратегію rolling update: спочатку запускає новий Task, чекає, поки він пройде перевірки стану (`RUNNING` / health checks), і лише після цього зупиняє старий Task.
