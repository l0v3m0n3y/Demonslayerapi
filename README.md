# Demonslayerapi
api for demonslayer-api.com site about anime demon slayer
# main
```cpp
#include "Demonslayerapi.h"
#include <iostream>

int main() {
   Demonslayerapi api;

    auto characters = api.characters_list().then([](json::value result) {
        std::cout << result<< std::endl;
    });
    characters.wait();
    
    return 0;
}
```

# Launch (your script)
```
g++ -std=c++11 -o main main.cpp -lcpprest -lssl -lcrypto -lpthread -lboost_system -lboost_chrono -lboost_thread
./main
```
