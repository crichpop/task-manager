Многопоточная система обработки заказов (Task Manager)

Учебная работа по Java. Консольная программа имитирует склад: заказы создаются,
попадают в очередь, обрабатываются в нескольких потоках и сохраняются в коллекцию.

Автор: Crich673
Ветка для сдачи: task-manager

Как запустить программу

Нужны Java 17 (или новее) и Maven.

Откройте терминал в папке проекта и выполните:

mvn compile exec:java

Или соберите jar и запустите:

mvn package
java -jar target/task-manager-1.0-SNAPSHOT.jar

Как запустить тесты

mvn test

Что реализовано в проекте

- Custom annotations: @Validate и @OrderType на полях класса Order
- OrderValidator — проверка заказа через Reflection
- BlockingQueue (LinkedBlockingQueue) — очередь между Producer и Consumer
- ConcurrentHashMap — хранение обработанных заказов (потокобезопасно)
- ExecutorService — запуск Producer и нескольких Consumer (минимум 2)
- JUnit 5 — unit-тесты

Структура

src/main/java/ru/student/taskmanager — основной код
src/test/java/ru/student/taskmanager — тесты
