# wew
Zadanieee
CREATE DATABASE YandexLavka;
GO
USE YandexLavka;
GO

CREATE TABLE Roles (
    RoleId   INT IDENTITY PRIMARY KEY,
    Name     NVARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE Users (
    UserId       INT IDENTITY PRIMARY KEY,
    Login        NVARCHAR(50)  NOT NULL UNIQUE,
    PasswordHash NVARCHAR(64)  NOT NULL,
    LastName     NVARCHAR(50)  NOT NULL,
    FirstName    NVARCHAR(50)  NOT NULL,
    MiddleName   NVARCHAR(50)  NULL,
    Phone        NVARCHAR(20)  NULL,
    RoleId       INT NOT NULL REFERENCES Roles(RoleId)
);

CREATE TABLE Categories (
    CategoryId INT IDENTITY PRIMARY KEY,
    Name       NVARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE Products (
    ProductId   INT IDENTITY PRIMARY KEY,
    Name        NVARCHAR(150) NOT NULL,
    CategoryId  INT NOT NULL REFERENCES Categories(CategoryId),
    Price       DECIMAL(10,2) NOT NULL CHECK (Price >= 0),
    Unit        NVARCHAR(20)  NOT NULL,
    StockQty    INT NOT NULL DEFAULT 0 CHECK (StockQty >= 0),
    Description NVARCHAR(500) NULL,
    ImagePath   NVARCHAR(260) NULL
);

CREATE TABLE OrderStatuses (
    StatusId INT IDENTITY PRIMARY KEY,
    Name     NVARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE Orders (
    OrderId         INT IDENTITY PRIMARY KEY,
    UserId          INT NOT NULL REFERENCES Users(UserId),
    OrderDate       DATETIME2 NOT NULL DEFAULT SYSDATETIME(),
    StatusId        INT NOT NULL REFERENCES OrderStatuses(StatusId),
    DiscountPercent DECIMAL(5,2) NOT NULL DEFAULT 0
        CHECK (DiscountPercent BETWEEN 0 AND 100)
);

CREATE TABLE OrderItems (
    OrderItemId INT IDENTITY PRIMARY KEY,
    OrderId     INT NOT NULL REFERENCES Orders(OrderId) ON DELETE CASCADE,
    ProductId   INT NOT NULL REFERENCES Products(ProductId),
    Quantity    INT NOT NULL CHECK (Quantity > 0),
    Price       DECIMAL(10,2) NOT NULL CHECK (Price >= 0),
    UNIQUE (OrderId, ProductId)
);
GO

-- Тестовые данные (пароль у всех: 123, SHA-256)
INSERT INTO Roles (Name) VALUES (N'Клиент'), (N'Менеджер'), (N'Администратор');

INSERT INTO Users (Login, PasswordHash, LastName, FirstName, MiddleName, Phone, RoleId) VALUES
(N'client', 'a665a45920422f9d417e4867efdc4fb8a04a1f3fff1fa07e998e86f7f7a27ae3', N'Иванов', N'Иван', N'Иванович', N'+79001112233', 1),
(N'manager','a665a45920422f9d417e4867efdc4fb8a04a1f3fff1fa07e998e86f7f7a27ae3', N'Петрова', N'Анна', N'Сергеевна', N'+79002223344', 2),
(N'admin',  'a665a45920422f9d417e4867efdc4fb8a04a1f3fff1fa07e998e86f7f7a27ae3', N'Сидоров', N'Олег', NULL, N'+79003334455', 3);

INSERT INTO Categories (Name) VALUES (N'Молочные продукты'), (N'Овощи и фрукты'), (N'Хлеб и выпечка'), (N'Напитки');

INSERT INTO Products (Name, CategoryId, Price, Unit, StockQty, Description) VALUES
(N'Молоко 3,2% 1 л',     1,  89.90, N'шт', 50, N'Пастеризованное'),
(N'Творог 5% 200 г',     1, 119.00, N'шт', 30, NULL),
(N'Бананы',              2, 149.00, N'кг', 40, N'Эквадор'),
(N'Яблоки Гала',         2, 179.00, N'кг', 35, NULL),
(N'Батон нарезной',      3,  59.90, N'шт', 25, NULL),
(N'Вода негаз. 1,5 л',   4,  49.00, N'шт', 60, NULL);

INSERT INTO OrderStatuses (Name) VALUES (N'Новый'), (N'Собирается'), (N'Доставлен'), (N'Отменён');

INSERT INTO Orders (UserId, OrderDate, StatusId, DiscountPercent) VALUES
(1, DATEADD(DAY, -5, SYSDATETIME()), 3, 0),
(1, SYSDATETIME(), 1, 5);

INSERT INTO OrderItems (OrderId, ProductId, Quantity, Price) VALUES
(1, 1, 2, 89.90), (1, 3, 1, 149.00),
(2, 2, 3, 119.00), (2, 5, 1, 59.90);
