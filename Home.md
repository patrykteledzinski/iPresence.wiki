Welcome to the Omada-Test wiki!

Test jest napisany na podstawie maila "Zadanie - Omada" i jest bazą pod kolejne testy.
Test uruchamiamy poprzez testNG z tej lokalizacji: Template\src\test\java\tests
Wszystkie potrzebne biblioteki są zaciągane przez mavena. Lista znajduje się w pliku pom.xml
W sekcji @BeforTest możemy ustawić przeglądarkę oraz jej parametry (domyślnie jest to chrome)
Dodałem 2 drivery dla chrome (chromedriver.exe) i firefox (geckodriver.exe)

Testy są napisane przy użyciu page object model i możemy dodawać kolejne klasy z obiektami.
Template\src\main\java\pageObjects\HomePage.java
W teście dodałem jedynie jedną klasę ze względu na niewielką ilość obiektów.

