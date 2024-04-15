# 模板

- [简介](#简介)
- [编译细节](#编译细节)

## 简介

泛型，是一种将类型参数化以达到代码复用的技术，C++ 中使用模板来实现泛型

- 模板的使用格式如下
  - `template <typename\class T>`
  - `typename` 和 `class` 是等价的
- 模板没有被使用时，是不会被实例化出来的
- 模板的声明和实现如果分离到`.h`和`.cpp`中，会导致链接错误
- 一般将模板的声明和实现统一放到一个`.hpp`文件中

- 示例代码

    ```c++
    template <typename T> T add(T a, T b) {
        return a + b;
    }

    class Point {
    public:
        int m_x;
        int m_y;

        Point(int x, int y) :m_x(x), m_y(y) { }
        
        Point operator+(const Point &p) const {
            return Point(this.m_x + p.m_x, this.m_y + p.m_y);
        }
    };

    int main() {

        /// 按照常规重载的写法，也不会报错, 编译器也会自动推导出类型
        cout << add(10, 20) << endl;
        cout << add(1.5, 21.5) << endl;
        cout << add(Point(10, 20), Point(11, 25)) << endl;

        /// 模板的标准写法
        add<Int>(10, 20);
        add<Float>(1.5, 21.5);
        add<Point>(Point(10, 20), Point(11, 25));
        
        return 0;
    }
    ```

## 编译细节

编译器会根据参数的不同，调用不同的函数，不同的函数由编译器自动生成

- 示例代码

    ```c++
    template <typename T> 
    T add(T a, T b) {
        return a + b;
    }

    class Point {
    public:
        int m_x;
        int m_y;

        Point(int x, int y) :m_x(x), m_y(y) { }
        
        Point operator+(const Point &p) const {
            return Point(this.m_x + p.m_x, this.m_y + p.m_y);
        }
    };

    int main() {

        /// 模板的标准写法
        add<Int>(10, 20);                           /// 汇编: call add<int>(函数地址1)
        add<Float>(1.5, 21.5);                      /// 汇编: call add<Float>(函数地址2)
        add<Point>(Point(10, 20), Point(11, 25));   /// 汇编: call add<Point>(函数地址3)
        
        return 0;
    }
    ```

如果没有使用一个模板函数，编译器不会自动生成函数
