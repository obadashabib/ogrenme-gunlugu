# C++'ta Polimorfizm

## Nerede karşılaştım?

C++ dönem projemde, Kampüs Araç Takip Sistemi'ni yaparken karşılaştım. Kisi sınıfından türeyen Personel ve Ogrenci sınıflarında kullandım

## Ne öğrendim?

Polimorfizm, aynı komutun nesnenin türüne göre farklı çalışması demek. Temel sınıfta virtual bir fonksiyon yazıp alt sınıflarda override edince, temel sınıf işaretçisiyle çağırsam bile doğru sınıfın fonksiyonu çalışıyor.

## Örnek

```cpp
class Kisi {
public:
    virtual void yazdir() { cout << "Kisi" << endl; }
};

class Ogrenci : public Kisi {
public:
    void yazdir() override { cout << "Ogrenci" << endl; }
};

Kisi* k = new Ogrenci();
k->yazdir(); // Ekrana "Ogrenci" yazar
```

## Kaynak

[cppreference - virtual function specifier](https://en.cppreference.com/w/cpp/language/virtual)
