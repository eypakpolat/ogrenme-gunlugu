# C++'ta Polimorfizm ve Sanal Fonksiyonlar

## Nerede karşılaştım?
Kampüs araç kayıt ve takip ödevinde farklı araç türlerini (`Otomobil`, `Motosiklet` gibi) tek bir temel `Arac` sınıfı üzerinden yönetmeye çalışırken karşılaştım. Kalıtım tek başına yeterli olmayınca alt sınıfların kendi davranışlarını doğru çağırabilmek için `virtual` ve `override` anahtar kelimelerini inceledim.

## Ne öğrendim?
Çalışma zamanı polimorfizmi, bir temel sınıf işaretçisi veya referansı üzerinden çağrılan üye fonksiyonun nesnenin gerçek alt sınıfındaki karşılığını çalıştırmasını sağlar. Bunun için temel sınıftaki fonksiyon `virtual` olarak işaretlenir, aksi halde çağrı temel sınıfın fonksiyonuna gider. Alt sınıfta aynı imzayı ezdiğimizi garantilemek için `override` kullanılır ve fonksiyon `const` ise `const override` sırası izlenir. Sanal fonksiyon doğrudan nesne yerine temel sınıf işaretçisi veya referansı üzerinden çağrıldığında polimorfik çalışır. Ayrıca kalıtım kullanılan temel sınıfta yıkıcıyı `virtual ~Arac() = default;` şeklinde sanal tanımlamak güvenli kaynak temizliği sağlar.

## Örnek
Aşağıdaki örnekte `bilgiGoster` fonksiyonu `const Arac&` parametresi alır, ancak `turYazdir()` sanal olduğu için nesnenin gerçek türüne göre çıktı üretir:

```cpp
#include <iostream>

class Arac {
public:
    virtual ~Arac() = default;

    virtual void turYazdir() const {
        std::cout << "Genel arac\n";
    }
};

class Otomobil : public Arac {
public:
    void turYazdir() const override {
        std::cout << "Otomobil\n";
    }
};

class Motosiklet : public Arac {
public:
    void turYazdir() const override {
        std::cout << "Motosiklet\n";
    }
};

void bilgiGoster(const Arac& arac) {
    arac.turYazdir();
}

int main() {
    Otomobil oto;
    Motosiklet motor;

    bilgiGoster(oto);   // Çıktı: Otomobil
    bilgiGoster(motor); // Çıktı: Motosiklet
    return 0;
}
```

## Kaynak
[Learn C++ - 25.2 Virtual functions and polymorphism](https://www.learncpp.com/cpp-tutorial/virtual-functions/)