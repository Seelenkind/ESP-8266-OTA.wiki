Cep telefonlarından alışkın olduğumuz bir olay, yeni bir firmware hazır olunca otomatik olarak cep telefonumuza indirilir, update yüklenir, ceptelefonu yeniden başlatılır ve yeni fonksiyonlar hazır olur, sorunlar giderilmiş olur. 
Arduino ve ESP'lerde biz bunu sıkça yapmak zorunda kalıyoruz. Kervan yolda dizilir misali başlıyoruz programlamaya ve değişiklikler kodladıkça takıyoruz PC'ye yüklüyoruz yeni kodu. ESP yanımızda olduğu müddetçe bu sorun değil. Hatta diğer anlatımda sürekli tak çıkar yapmamak için OTA üzeri kod güncellemeyi ele aldık ve oldukça zevkli bir deneyimdi. 
Ama ESP'nin bağlandığı WiFi'ye erişimimiz yoksa hatta ESP çok uzak bir yerde görev yapıyorsa ne yapmalıyız ? 
Bunun için ESP'nin internet üzerinden HTTP get komutu ile güncelleme yapmasını ele alacağız. 
Kullandığımız kod çok uzun gibi gözükse de güncellemeyi yapan aslında sadece bir satır. Diğer satırlar başka bir dosyada güncelleme var mı diye kontrol ediyor, güncelleme yapılırken hata oluşursa güncelleme iptal ediliyor ve ESP'nin donup kalmasına mani olunuyor. Fotoğrafta gördüğünüz #include <ESP8266httpUpdate.h> kütüphanesi ESP8266Wifi.h kütüphanesi ile birlikte kurulmuş oluyor. Eğer eksik ise bunu yüklemeniz gerekmektedir. 
İlk etapta kodu indirdikten sonra değiştirmemiz gereken versiyon numarası. Bu versiyon numarasını yüklemek istediğimiz update'ten önce +1 artırmamız gerekiyor. Çünkü kullandığımız kod update yapmadan önce internette firmware.version isimli dosyada saklı versiyon numarası ile karşılaştırılıyor. Eğer internetteki rakam kod içindeki rakamdan büyükse yeni versiyon hazır olduğu kabul ediliyor ve yeni firmware indiriliyor. 

![](https://github.com/Seelenkind/ESP-8266-OTA/blob/main/resimler/11%20OTA%20HTTP%20get%20library.jpg)

İkinci olarak değiştirmemiz gereken konu, versiyon dosyasını sakladığımız adres ve firmware dosyasını sakladığımız adres. 
Bu adreslere password kullanmadan http ile erişim yapma imkanımız olmalı. Bunun için ücretli yada ücretsiz web hosting sağlayan bir servisten hizmet alıp ftp yada web upload ile dosya aktarabilme imkanımız olmalı. 
Ben güncelleme için zaten kullandığım internet sayfama bir alt sayfa açıp update dosyalarımı oraya yüklüyorum. 

![](https://github.com/Seelenkind/ESP-8266-OTA/blob/main/resimler/12%20OTA%20HTTP%20get%20update%20adress.jpg)

Nasıl oluşturulacağını birazdan ele alacağımız bu iki dosya internete yükledikten sonra bu şekilde kontrol edilmeyi ve indirilmeyi bekliyorlar. 

![](https://github.com/Seelenkind/ESP-8266-OTA/blob/main/resimler/13%20OTA%20HTTP%20get%20update%20file%20upload.jpg)
