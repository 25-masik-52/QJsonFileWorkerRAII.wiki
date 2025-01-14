# How to use QJsonFileWorkerRAII

QJsonFileWorkerRAII provides 2 methods for working with files: `save()` and `load()`, as well as a constructor.

## Preparation
Before saving or loading your class in/from .json file you will need to redefine the `operator QJsonObject()` (for the _save()_ method) and add a constructor that will have the **mandatory first parameter QJsonObject** (for the _load()_ method).

For example:
```c++
class ExampleClass
{
public:
    // ...code...
    
    explicit ExampleClass(const QJsonObject& obj);
    
    operator QJsonObject() const;
    
    // ...code...
};
```

## Adding lib to project
Just copy past this file `qjsonfileworkerraii.h` to your project. After that in code use `#include "qjsonfileworkerraii.h"`.

## Documentation

### QJsonFileWorkerRAII(const QString& path, QIODevice::OpenMode ioFlags)
The constructor that takes over the path to .json file and OpenModeFlag. For using `save()` method use `QIODevice::WriteOnly`, similarly for using `load()` method use `QIODevice::ReadOnly`.

***

### template \<typename T\> T load() const
A template method capable of reading from the .json file an object passed to a generic type.

[See 'Container capacity'](#container_capacity).

***

### template \<typename T\> T save(const T& value) const
A template method that allows you to save to the .json file an object of the type passed to the general type, with the value passed to the `value` parameter.

[See 'Container capacity'](#container_capacity).

***

### Container capacity<a name="container_capacity"></a>
Methods `load()` and `save()` can accept containers of objects into the generic type, for example, QList\<ExampleClass\>.

## Example code
```c++
#include <QCoreApplication>
#include "qjsonfileworkerraii.h"

class ExampleClass
{
public:
    ExampleClass() = default;
    
    explicit ExampleClass(int p1, const QString& p2, bool p3, const QList<int>& p4)
        : m_param_1{ p1 }
        , m_param_2{ p2 }
        , m_param_3{ p3 }
        , m_param_4{ p4 }
    {}
    
    explicit ExampleClass(const QJsonObject& obj)
        : m_param_1{ obj.value("p1").toInt(-1) }
        , m_param_2{ obj.value("p2").toString({}) }
        , m_param_3{ obj.value("p3").toBool(false) }
    {
        for (const auto& parameter : obj.value("p4").toArray())
            m_param_4.append(parameter.toInt(-1));
    }
    
    ~ExampleClass() = default;
    
    operator QJsonObject() const
    {
        QJsonArray parametersJson;
        for (const auto& parameter : m_param_4)
            parametersJson.append(parameter);
        
        return QJsonObject{
            { "p1", m_param_1 },
            { "p2", m_param_2 },
            { "p3", m_param_3 },
            { "p4", parametersJson }
        };
    }
    
    friend QDebug operator<<(QDebug dbg, const ExampleClass& example)
    {
        return dbg << "{"
                   << example.m_param_1 << ","
                   << example.m_param_2 << ","
                   << example.m_param_3 << ","
                   << example.m_param_4 << "}";
    }
    
public:
    int m_param_1{ -1 };
    QString m_param_2{};
    bool m_param_3{ false };
    QList<int> m_param_4{};
};

int main(int argc, char *argv[])
{
    QCoreApplication a(argc, argv);
    
    ExampleClass ec{ 2346, "example", true, { 0, 1, 2, 3, 4, 5 } };
    QJsonFileWorkerRAII{ "one_object.json", QIODevice::WriteOnly }.save<ExampleClass>(ec);
    
    auto ec_res = QJsonFileWorkerRAII{ "one_object.json", QIODevice::ReadOnly }.load<ExampleClass>();
    qDebug () << ec_res;
    
    //////////////////////////////////////////////////
    
    ExampleClass ec_0{ 0, "zero", false, { 0 } };
    ExampleClass ec_1{ 1, "one", true, { 0, 1 } };
    ExampleClass ec_2{ 2, "two", true, { 0, 1, 2 } };
    ExampleClass ec_3{ 3, "three", true, { 0, 1, 2, 3 } };
    
    QList<ExampleClass> list { ec_0, ec_1, ec_2, ec_3 };
    qDebug() << list;
    QJsonFileWorkerRAII{ "list_of_objects.json", QIODevice::WriteOnly }.save<QList<ExampleClass>>(list);
    
    auto list_res = QJsonFileWorkerRAII{ "list_of_objects.json", QIODevice::ReadOnly }.load<QList<ExampleClass>>();
    qDebug() << list_res;
    
    return a.exec();
}
```
**one_object.json**
> {
    "p1": 2346,
    "p2": "example",
    "p3": true,
    "p4": [
        0,
        1,
        2,
        3,
        4,
        5
    ]
}

**list_of_objects.json**
> [
    {
        "p1": 0,
        "p2": "zero",
        "p3": false,
        "p4": [
            0
        ]
    },
    {
        "p1": 1,
        "p2": "one",
        "p3": true,
        "p4": [
            0,
            1
        ]
    },
    {
        "p1": 2,
        "p2": "two",
        "p3": true,
        "p4": [
            0,
            1,
            2
        ]
    },
    {
        "p1": 3,
        "p2": "three",
        "p3": true,
        "p4": [
            0,
            1,
            2,
            3
        ]
    }
]

