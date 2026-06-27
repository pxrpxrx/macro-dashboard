# Macro Trading Dashboard

Многогоризонтный макро-аналитический дашборд для трейдинга, агрегирующий данные из FRED, Yahoo Finance и Binance/CoinGecko.

## Архитектура

```
Data Layer (FRED, Yahoo, Binance) 
    ↓
DataManager (Snapshot aggregation)
    ↓
Analysis Layer (MacroContext, BtcFrame, DivergenceScanner)
    ↓
HorizonMatrix (Multi-horizon analysis: 1-2w, 1-3m, 3-12m)
    ↓
Output (Console ANSI / HTML Dashboard)
```

## Технологии

- Java 17+
- Maven (сборка и зависимости)
- JUnit 5 + AssertJ + Mockito (тестирование)
- Allure (отчёты о тестировании)
- GitHub Actions (CI/CD)

## Запуск

```bash
# Компиляция и запуск тестов
mvn clean test

# Запуск приложения
mvn clean package
java -jar target/macro-dashboard-1.0-SNAPSHOT.jar

# Генерация Allure отчёта
mvn allure:serve
```

## Структура проекта

```
src/
├── main/java/com/tradingtabs/
│   ├── cli/           # Точки входа (Main, BacktestMain)
│   ├── data/          # HTTP-клиенты (FRED, Crypto)
│   ├── engine/        # Анализ (DataManager, MacroContext, BtcFrame)
│   ├── gann/          # Gann/астрология модуль
│   ├── horizon/       # Мульти-горизонтный анализ
│   ├── macro/         # Yahoo Finance клиент
│   └── model/         # DTO
└── test/java/         # Unit-тесты
```

## Тестирование

Проект использует многоуровневую стратегию тестирования:

- **Unit-тесты**: изолированная проверка бизнес-логики
- **Integration-тесты**: проверка взаимодействия компонентов
- **Smoke-тесты**: базовая проверка работоспособности

Отчёты генерируются в формате Allure с детализацией по каждому тесту.

## CI/CD

GitHub Actions автоматически запускает тесты при каждом push и pull request.

## Статус

🚧 В активной разработке
