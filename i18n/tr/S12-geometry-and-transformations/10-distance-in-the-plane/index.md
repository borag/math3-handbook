---
title: Koordinat düzleminde uzaklık
source: content/S12-geometry-and-transformations/10-distance-in-the-plane/index.md
source_hash: "9ffeb9b7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir gemi konumunu telsizle limana bildiriyor. @fig:dist-opening içindeki haritada ızgaranın her karesi 1 km $\times$ 1 km büyüklüğündedir. Liman $L(-3, 1)$ noktasında, gemi ise $G(9, 6)$ noktasındadır. Hızlı bir tekne limandan çıkıp doğrudan gemiye gidiyor. Ne kadar yol almalıdır?

::: figure fig:dist-opening {fig=s12-dist-opening width=0.6}
1 km'lik ızgarası olan bir harita. Liman $L(-3, 1)$ noktasında, gemi $G(9, 6)$ noktasındadır. Kesikli doğru parçası teknenin düz yoludur.
:::

$LG$ doğru parçası bir ızgara doğrusunun üzerinde değildir, bu yüzden onun boyunca kareleri sayamazsınız. S10'da yalnızca yatay ya da düşey bir doğru boyunca uzaklıkları buldunuz. Bu bölümde, Bölüm 9'daki Pisagor bağıntısını kullanarak herhangi iki nokta arasındaki uzaklığı koordinatlarından bulacaksınız. Aynı fikirle bir doğru parçasının orta noktasını bulacak, bir çemberin denklemini yazacak ve bir kutuya sığan en uzun çubuğu bulacaksınız.

::: note {for=teachers}
Bu bölüm, S10'daki koordinat düzlemini Pisagor bağıntısına bağlar. Uzaklık formülü, dik kenarları ızgara doğruları üzerinde olan tek bir dik üçgenden çıkar. Orta nokta formülü yalnızca söylenmez, ispatlanır: iki yarı, uzaklık formülüne göre eşittir ve nokta, üçgen eşitsizliği sayesinde doğru parçasının üzerindedir. Çember, bu derslerde denklemi olan ilk eğridir; S15 ve S23 onu kullanır. Öğrenciler negatif bir farkın karesini alırken sık sık işareti kaybeder ve $(y + 1)^2$ ifadesini merkez $y = 1$ üzerindeymiş gibi okur. Her hata için bir “Dikkat” kutusu vardır. Kodaira [@kodaira1996] aynı formülleri Japonya'nın 10. sınıfında verir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki noktanın koordinatlarından aralarındaki uzaklığı bulmak ve cevabı kök kullanarak tam olarak vermek;
- bir doğru parçasının orta noktasını bulmak, bir ucunu ve orta noktasını bilerek öbür ucunu bulmak;
- bir çemberin denklemini merkezinden ve yarıçapından yazmak, merkezi ve yarıçapı denklemden okumak;
- bir noktanın çemberin içinde mi, üzerinde mi, dışında mı olduğuna karar vermek;
- uzunlukları kullanarak bir üçgenin dik açılı ya da ikizkenar olduğunu veya dört noktanın bir paralelkenar oluşturduğunu göstermek;
- bir kutunun köşegenini ve orijinden üç koordinatlı bir noktaya olan uzaklığı bulmak.

## Başlamadan önce

S10'dan dört [[quadrant|bölge]]siyle [[coordinate-plane|koordinat düzlemi]]ni ve tek bir ızgara doğrusu üzerindeki iki nokta arasındaki uzaklığı (@prop:quad-distance) bilmeniz gerekir. Bölüm 7'den [[square-root|karekök]]ü ve @thm:sqr-one-root sonucunu bilmeniz gerekir: karesi aynı olan iki pozitif sayı eşittir. Bölüm 9'dan Pisagor bağıntısını (@thm:pyth-theorem) ve karşıtını (@thm:pyth-converse) bilmeniz gerekir. Bölüm 3'ten bir doğru parçasının [[midpoint|orta nokta]]sını ve üçgen eşitsizliğini (@thm:ruc-triangle-inequality) bilmeniz gerekir. S8'den iki sayının [[mean|aritmetik ortalama]]sını bilmeniz gerekir.
