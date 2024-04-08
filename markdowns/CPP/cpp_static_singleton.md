# static单例模式

1. 将构造函数、析构函数私有化， 外界将不允许通过构造函数初始化对象
2. 定义一个私有的static成员变量，指向唯一的哪个单例对象
3. 提供一个公共的访问的访问单例对象的接口

- 示例

    ```c++
    class Rocket {
    private:
        Rocket() { }
        /// 防止外界通过实例调用 delete 释放堆空间
        ~Rocket() { }
        static Rocket *ms_rocket;

    public:
        static Rocket *sharedRocket() { 
            /// 这里要考虑多线程安全
            if (ms_rocket == NULL) {
                ms_rocket = new Rocket();
            }
            return ms_rocket;
        }

        static void deleteRocket() {
            /// 这里要考虑多现成安全
            if (ms_rocket != NULL) {
                /// 将指针所指向的堆空间回收掉， 但是指针所指向堆空间依然有值，所以仍然需要清空置为 NULL，否则容易出现野指针
                delete ms_rocket;
                ms_rocket = NULL;
            }
        }
    }

    Rocket *Rocket::ms_rocket = NULL;

    int main() {
        
        Rocket *p = Rocket::sharedRocket();

        return 0;
    }
    ```
