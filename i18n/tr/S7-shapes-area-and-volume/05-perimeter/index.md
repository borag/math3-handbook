---
title: "Çevre uzunluğu: çepeçevre yol"
source: content/S7-shapes-area-and-volume/05-perimeter/index.md
source_hash: "1fdb0dbd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Okulun yeni bir bahçe tarhı var. Bu tarh 6 m uzunluğunda ve 4 m genişliğinde bir [[rectangle|dikdörtgen]]. Canan, Eren ve Kim, okul göletindeki ördekler içeri girmesin diye tarhın çevresine çit almak zorunda. @fig:perim-opening içindeki resme bakın.

::: figure fig:perim-opening {fig=s7-perim-opening width=0.9}
6 m uzunluğunda ve 4 m genişliğinde bahçe tarhı ve çitin her metresinde bir direk. Oklar başlangıçtan çepeçevre dolaşıyor. Eren 6 ile 4'ü topluyor. Kim çevreyi yürüyüp 20 m sayıyor.
:::

Eren, “Bahçe 6 m ve 4 m,” diyor. “O hâlde $6 + 4 = 10$ m çit lazım.”

Kim cevap vermiyor. Bir köşede duruyor ve tarhın kenarı boyunca yürüyor. 1 m'lik adımlarını sayıyor: önde 6, yanda yukarı doğru 4, arkada 6 ve öbür yanda aşağı doğru 4. “20 m yürüdüm,” diyor, “ve başladığım yere döndüm.”

Kim'in dediği doğru. Bir çit, dört kenarın her biri boyunca çepeçevre gider ve Eren bunlardan yalnızca ikisini saymış. Bir şeklin çepeçevre uzunluğunun bir adı var: çevre uzunluğu. Bu bölümde üçgenlerden basamaklı bahçelere kadar birçok şeklin çevre uzunluğunu bulacaksınız. Aynı çevre uzunluğuna sahip iki şeklin farklı büyüklükte yer kaplayabildiğini de göreceksiniz.

## Hedefler

Bu bölümde şunları öğreneceksiniz:

- bir şeklin çevre uzunluğunun ne olduğunu söylemek ve kenar uzunluklarını toplayarak bulmak;
- eğri bir şeklin çevre uzunluğunu bir iple ölçmek;
- bir dikdörtgenin çevre uzunluğunu $2 \times (\text{uzunluk} + \text{genişlik})$ ile, bir karenin çevre uzunluğunu $4 \times \text{kenar}$ ile bulmak ve bu kuralların neden işe yaradığını söylemek;
- basamaklı bir şeklin eksik kenarlarını bulmak ve merdiven hilesini kullanmak;
- çitler, direkler ve çerçevelerle ilgili hikâyeleri, tüm uzunlukları tek bir birimde yazarak çözmek;
- çevre uzunluğunu bildiğinizde eksik bir kenarı bulmak ve aynı çevre uzunluğunun farklı büyüklükteki şekilleri çevreleyebildiğini görmek.

## Başlamadan önce

Bir uzunluğu cetvelle santimetre ve metre olarak ölçebilirsiniz (S2, Bölüm 9). Bir uzunluğu bir birimden öbürüne çevirebilirsiniz, örneğin 1.5 m'yi 150 cm'ye (S6, Bölüm 8). Ondalık gösterimleri toplayabilir ve çarpabilirsiniz (S6, Bölüm 4 ve 5). Dikdörtgenleri, kareleri ve üçgenleri (S1, Bölüm 10) ve çokgenleri ve düzgün çokgenleri (Bölüm 3) tanıyorsunuz. S3, Bölüm 9'da bir şeklin alanını kareleri sayarak bulmuştunuz. Yanınızda bir cetvel, bir parça ip ve biraz kareli kâğıt bulundurun.

::: note {for=parents}
Çevre uzunluğu, bu kitaptaki üç ölçünün ilkidir ve en kolayıdır: bir uzunluktur ve çocuk uzunlukları S2'den beri ölçüyor. Zor kısım daha sonra, alan Bölüm 6'da gelip iki ölçü birbirine karışmaya başladığında ortaya çıkar. Bu yüzden bu bölüm her seferinde çevre uzunluğunun neyi saydığını söyler: kenarın uzunluğunu, santimetre ya da metre cinsinden; içindeki kareleri asla. İki hata yaygındır. Biri, açılış hikâyesinde Eren'in yaptığı gibi bir dikdörtgenin yalnızca iki kenarını toplamaktır. Öbürü, kareli kâğıt üzerindeki bir şeklin kenarlarını saymak yerine sınırındaki kareleri saymaktır.
:::
