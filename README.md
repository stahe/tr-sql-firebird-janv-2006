# Firebird Veritabanı Yönetim Sistemi ile SQL Diline Giriş

➡️ İlgili kurs: **[Firebird Veritabanı Yönetim Sistemi ile SQL Diline Giriş](https://stahe.github.io/tr-sql-firebird-janv-2006/)**

## Genel Bakış

Bu belge, **Firebird veritabanı yönetim sistemi** üzerinde uygulanan **SQL (Yapısal Sorgu Dili)** diline bir giriş niteliğindedir.
Bu belge, **1991 yılında Oracle için** yazılmış ve büyük ölçüde Oracle'ın resmi belgelerinden ve şu kitaptan esinlenerek hazırlanmış eski bir eğitim belgesinin güncellenmiş halidir:

* *SQL – Giriş, Programlama ve Ustalık*
  **Christian Marée** ve **Guy Ledant** tarafından yazılmış, Eyrolles yayınevi tarafından basılmıştır. 

SQL, **ilişkisel veritabanlarının oluşturulmasını, bakımını ve aranmasını sağlayan standart bir dildir**.
Bu dil, kullanılan veritabanı yönetim sisteminden (DBMS) büyük ölçüde bağımsızdır; ancak bazı DBMS’ler kendi uzantılarını ekler. 

## Neden Firebird?

Bu belgedeki örneklerde **Firebird DBMS** kullanılmaktadır.
Bu seçim, eğitim bağlamında son derece pratik olan bir özellikten kaynaklanmaktadır: bir Firebird veritabanı **tek bir dosyada saklanabilir**.

Bu sayede örneğin şunlar mümkün olur:

* bir veritabanını kolayca bir **USB belleğe** kopyalamak
* bunu **farklı bilgisayarlarda** kullanmak (evde, üniversitede, laboratuvarda)
* karmaşık bir altyapı olmadan çalışmak

## SQL uyumluluğu

Örnekler Firebird için yazılmış olsa da, çoğu diğer ilişkisel veritabanı yönetim sistemlerinde de uygulanabilir; örneğin:

* MySQL
* PostgreSQL
* Firebird
* SQL Server Express
* Microsoft Access
* Oracle

Bu sistemlerin tümü SQL kullanır; bazen **ürüne özgü varyantlar veya uzantılar** da olabilir. 

## Hedef Kitle

Bu belge şunlara yöneliktir:

* **SQL ile tanışmak isteyen yeni başlayanlar**
* **dilin temellerini tazelemek isteyenler**

Belge, **temel SQL** bilgilerinin öğrenilmesine odaklanmaktadır.

## Bu belgenin kapsamı dışında kalan konular

Bazı konular kasıtlı olarak ele alınmamıştır:

* depolanmış yordamlar
* ileri düzey SQL programlama
* SQL API'leri
* DBMS yönetimi

Amaç, **SQL diline ilişkin açık ve adım adım bir giriş** sunmaktır. 
