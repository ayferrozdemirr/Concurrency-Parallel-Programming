###Concurrency and Parallel Programming Report

##Concurrency (Eşzamanlılık)

Concurrency, birden fazla işin aynı zaman diliminde ilerliyormuş gibi yönetilmesidir.
Burada işler gerçekten aynı anda çalışmak zorunda değildir.

Tek bir işlemci (CPU) üzerinde bile yapılabilir
Görevler sırayla ama çok hızlı şekilde birbirine geçiş yapar (context switching)
Amaç: kaynakları verimli kullanmak ve sistemin tepki süresini artırmak

#Örnek:
Bir web sunucusunun aynı anda birden fazla kullanıcı isteğini yönetmesi
İşler sırayla işlenir ama kullanıcıya aynı anda oluyormuş gibi görünür

#Kısa tanım:
Concurrency = “Aynı anda birden fazla işle ilgilenebilme”

##Parallelism (Paralellik)

Parallelism, birden fazla işin gerçekten aynı anda çalıştırılmasıdır.

Çok çekirdekli işlemciler gerektirir
Her görev farklı bir çekirdekte çalışır
Amaç: işlem hızını artırmak

#Örnek:
Bir görüntü işleme uygulamasında farklı parçaların aynı anda işlenmesi
Büyük bir veri setinin parçalara bölünüp aynı anda hesaplanması

#Kısa tanım:
Parallelism = “Aynı anda birden fazla işi gerçekten çalıştırma”

yani kısacası; Concurrency, sistemin aynı anda birden fazla işle ilgilenmesini sağlarken
Parallelism, sistemin birden fazla işlemi gerçekten aynı anda yürütmesini sağlar.
Parallelism genellikle concurrency’nin bir alt kümesi olarak düşünülebilir

##Race Condition Nedir?

Race condition (yarış durumu), birden fazla thread (iş parçacığı) ya da process’in aynı paylaşılan veriye aynı anda erişmeye çalışması ve sonucun erişim sırasına bağlı olarak değişmesi durumudur.

Başka bir deyişle:

Programın doğru çalışması, işlemlerin hangi sırayla gerçekleştiğine bağlıysa ve bu sıra kontrol edilmiyorsa race condition oluşur.

#Nasıl Ortaya Çıkar?

Race condition genellikle şu durumlarda görülür:

-Paylaşılan bir değişken varsa
-Birden fazla thread bu değişkeni aynı anda okuyup yazıyorsa
-Senkronizasyon (lock, mutex vs.) kullanılmıyorsa

#Neden Tehlikelidir?

Sonuçlar tahmin edilemez olur
Hatalar her zaman ortaya çıkmaz (debug zorlaşır)
Veri tutarsızlığına yol açar
Kritik sistemlerde ciddi problemlere neden olabilir

##Mutex, semaphore, lock kavramları


1. Mutex (Mutual Exclusion)

Mutex, aynı anda sadece bir thread’in kritik bölgeye girmesine izin veren bir kilit mekanizmasıdır.

#Temel özellikler:

Binary (0 veya 1 durumunda) çalışır
Ya kilitlidir ya da serbesttir
Kilidi alan thread, işini bitirmeden başkası giremez

#Nasıl çalışır:

1)Thread mutex’i lock eder
2)Kritik bölgeye girer
3)İşini bitirir
4)Mutex’i unlock eder


2. Semaphore

Semaphore, aynı anda birden fazla thread’in bir kaynağa erişmesini kontrol eden sayısal bir mekanizmadır.

#İki türü vardır:

▪ Binary Semaphore
Mutex’e benzer (0 veya 1)
Ama sahiplik (ownership) zorunlu değildir
▪ Counting Semaphore
Birden fazla thread’e izin verir
Örneğin değer = 3 → aynı anda 3 thread girebilir

#Temel işlemler:

wait (P) → azaltır (giriş isteği)
signal (V) → artırır (çıkış)


3. Lock (Genel Kilit Kavramı)

Lock, daha genel bir terimdir. Mutex de aslında bir lock türüdür.

#Lock neyi ifade eder?

Kritik bölgeyi koruyan herhangi bir mekanizma
Mutex, spinlock, read-write lock gibi türleri vardır

#Örnek lock türleri:

Mutex → en yaygın lock
Spinlock → beklerken sürekli kontrol eder (busy waiting)
Read-Write Lock → aynı anda birden fazla okuma, tek yazma

#Amaç:

Paylaşılan veriye kontrollü erişim sağlamak