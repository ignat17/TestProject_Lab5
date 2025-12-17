# Лабораторна робота №5  
## Тема: Модульне тестування (Unit Testing). MSTest

### Виконав:
- **Студент:** Кранго Ігнат Андрійович  
- **Група:** 622п  
- **Освітня програма:** 121 «Інженерія програмного забезпечення»

### Прийняв:
- **Доц. Лучшев П.О.**

---

## Мета роботи
- навчитися використовувати фреймворк **MSTest** для модульного тестування;  
- створювати та запускати юніт-тести;  
- застосовувати AAA-структуру (Arrange → Act → Assert);  
- відпрацювати тестування конструкторів, властивостей, нестатичних і статичних методів;
- протестувати методи **Parse** та **TryParse** з урахуванням обробки помилок.

---

## Опис класу `Product` (об’єкт тестування)

У лабораторній роботі №5 тестується клас **Product**, реалізований у Lab-4.

Клас містить:
- приватні поля (Name, Category, Price, Stock, LastUpdated);  
- інкапсульовані властивості з валідацією;  
- три конструктори (у тому числі з constructor chaining);  
- три перевантаження методу **discount()**;  
- методи **restock()**, **purchase()**;  
- статичні методи **GetRestrictions()**, **Parse()**, **TryParse()**;  
- статичні властивості **Count**, **DefaultCategory**;  
- перевизначений метод **ToString()**.

---

# Створення тестового проєкту MSTest

У Solution було додано новий проєкт типу:

MSTest Test Project (.NET)

У цьому проекті створено тест-клас **ProductTest**, назва якого відповідає назві тестованого класу згідно вимог роботи.

Для виконання тестів використовується:

- `[TestClass]`  
- `[TestMethod]`  
- `[TestInitialize]`  
- `[TestCleanup]`  
- `[ExpectedException]`  
- `[DataRow]`  
- `Assert.AreEqual`, `Assert.IsTrue`, `Assert.IsFalse`, `Assert.ThrowsException`

---

# Покриття тестами

Було створено повний набір тестів, що перевіряють:

### ✔ Конструктори
- Створення об’єкта за замовчуванням  
- Створення з параметрами  
- Повний конструктор з викликом іншого конструктора

### ✔ Властивості
- Перевірка коректних та некоректних значень (`Name`, `Price`, `Stock`, `Category`)  
- Генерація виключень при недопустимих даних

### ✔ Нестатичні методи
- `restock()`  
- `purchase()`  
- Перевантажені методи `discount()`

### ✔ Статичні властивості та методи
- `Product.Count`  
- `Product.DefaultCategory`  
- `Product.GetRestrictions()`

### ✔ Методи розбору рядка
- `Parse()` — коректний та некоректний формат  
- `TryParse()` — з поверненням error-повідомлення  
- Тести з `[DataRow]` для кількох коректних рядків

---

# Код тестового класу `ProductTest.cs`

```csharp
using Microsoft.VisualStudio.TestTools.UnitTesting;
using System;

namespace TestProject_Lab5
{
    [TestClass]
    public class ProductTest
    {
        private Product product;

        [TestInitialize]
        public void Setup()
        {
            product = new Product("milk", Category.Food, 25, 10);
        }

        [TestCleanup]
        public void Cleanup()
        {
            product = null;
        }

        [TestMethod]
        public void Constructor_NoParameters_CreatesDefaultProduct()
        {
            var p = new Product();

            Assert.AreEqual("default", p.Name);
            Assert.AreEqual(Category.Food, p.Category);
            Assert.AreEqual(10, p.Price);
            Assert.AreEqual(1, p.Stock);
        }

        [TestMethod]
        public void Constructor_TwoParameters_SetsNameAndPrice()
        {
            var p = new Product("apple", 30);

            Assert.AreEqual("apple", p.Name);
            Assert.AreEqual(30, p.Price);
        }

        [TestMethod]
        public void Constructor_FullParameters_SetsAllFields()
        {
            var p = new Product("bread", Category.Food, 20, 5);

            Assert.AreEqual("bread", p.Name);
            Assert.AreEqual(Category.Food, p.Category);
            Assert.AreEqual(20, p.Price);
            Assert.AreEqual(5, p.Stock);
        }

        [TestMethod]
        [ExpectedException(typeof(Exception))]
        public void Name_Invalid_Throws()
        {
            product.Name = "a";
        }

        [TestMethod]
        public void Name_Valid_AssignsCorrectly()
        {
            product.Name = "cheese";
            Assert.AreEqual("cheese", product.Name);
        }

        [TestMethod]
        [ExpectedException(typeof(Exception))]
        public void Price_Invalid_Throws()
        {
            product.Price = -5;
        }

        [TestMethod]
        public void Price_Valid_AssignsCorrectly()
        {
            product.Price = 78;
            Assert.AreEqual(78, product.Price);
        }

        [TestMethod]
        [ExpectedException(typeof(Exception))]
        public void Stock_Invalid_Throws()
        {
            product.Stock = 50000;
        }

        [TestMethod]
        public void Stock_Valid_AssignsCorrectly()
        {
            product.Stock = 50;
            Assert.AreEqual(50, product.Stock);
        }


        [TestMethod]
        public void Restock_AddsToStock()
        {
            product.restock(5);
            Assert.AreEqual(15, product.Stock);
        }

        [TestMethod]
        [ExpectedException(typeof(Exception))]
        public void Restock_InvalidAmount_Throws()
        {
            product.restock(-10);
        }

        [TestMethod]
        public void Purchase_ReducesStock()
        {
            product.purchase(3);
            Assert.AreEqual(7, product.Stock);
        }

        [TestMethod]
        [ExpectedException(typeof(Exception))]
        public void Purchase_TooMuch_Throws()
        {
            product.purchase(50);
        }


        [TestMethod]
        public void Discount_Default_10Percent()
        {
            decimal oldPrice = product.Price;
            product.discount();
            Assert.AreEqual(oldPrice * 0.9m, product.Price);
        }

        [TestMethod]
        public void Discount_WithPercent()
        {
            decimal oldPrice = product.Price;
            product.discount(20);
            Assert.AreEqual(oldPrice * 0.8m, product.Price);
        }

        [TestMethod]
        [ExpectedException(typeof(Exception))]
        public void Discount_InvalidPercent_Throws()
        {
            product.discount(200);
        }

        [TestMethod]
        public void Discount_Force_IgnoresValidation()
        {
            decimal oldPrice = product.Price;
            product.discount(500, true);

            Assert.AreNotEqual(oldPrice, product.Price);
        }


        [TestMethod]
        public void Static_DefaultCategory_IsCorrect()
        {
            Assert.AreEqual("Food", Product.DefaultCategory);
        }

        [TestMethod]
        public void Static_Count_Increments()
        {
            int before = Product.Count;

            var p1 = new Product();
            var p2 = new Product();

            Assert.AreEqual(before + 2, Product.Count);
        }


        [TestMethod]
        public void Parse_ValidString_ReturnsProduct()
        {
            var p = Product.Parse("milk, Food, 25, 10");

            Assert.AreEqual("milk", p.Name);
            Assert.AreEqual(Category.Food, p.Category);
            Assert.AreEqual(25, p.Price);
            Assert.AreEqual(10, p.Stock);
        }

        [TestMethod]
        [ExpectedException(typeof(Exception))]
        public void Parse_InvalidCategory_Throws()
        {
            Product.Parse("milk, Wrong, 25, 10");
        }

        [TestMethod]
        [ExpectedException(typeof(Exception))]
        public void Parse_InvalidPrice_Throws()
        {
            Product.Parse("milk, Food, abc, 10");
        }

        [TestMethod]
        [ExpectedException(typeof(ArgumentException))]
        public void Parse_WrongFormat_Throws()
        {
            Product.Parse("IncorrectFormat");
        }


        [TestMethod]
        public void TryParse_ValidString_ReturnsTrue()
        {
            bool ok = Product.TryParse("milk, Food, 25, 10", out Product p, out string error);

            Assert.IsTrue(ok);
            Assert.IsNull(error);
            Assert.IsNotNull(p);
        }

        [TestMethod]
        public void TryParse_InvalidString_ReturnsFalse()
        {
            bool ok = Product.TryParse("Bad input", out Product p, out string error);

            Assert.IsFalse(ok);
            Assert.IsNull(p);
            Assert.IsNotNull(error);
        }

        [DataTestMethod]
        [DataRow("bread, Food, 12, 3")]
        [DataRow("juice, Food, 30, 7")]
        public void TryParse_ValidWithDataRow(string input)
        {
            bool ok = Product.TryParse(input, out Product p, out string error);

            Assert.IsTrue(ok);
            Assert.IsNull(error);
            Assert.IsNotNull(p);
        }
    }
}
