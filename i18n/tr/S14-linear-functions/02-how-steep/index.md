---
title: "Ne kadar dik? Benzer üçgenlerden eğim"
source: content/S14-linear-functions/02-how-steep/index.md
source_hash: "c2002317"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir okul tekerlekli sandalyeler için iki rampa yapıyor. A rampası 5 m'lik yatay uzaklıkta 2 m yükseliyor. B rampası 8 m'lik yatay uzaklıkta 3 m yükseliyor. B rampası daha yükseğe çıkıyor. Peki daha dik mi? @fig:slp-opening iki rampayı aynı ızgara üzerinde, aynı ölçekte çiziyor.

::: figure fig:slp-opening {fig=s14-slp-opening width=0.85}
Aynı ölçekte iki rampa. A rampası 5 m yatayda 2 m yükseliyor. B rampası 8 m yatayda 3 m yükseliyor. B rampası daha yüksektir ama A rampası yatayda her metre için daha çok yükselir.
:::

Rampaları adil biçimde karşılaştırmanın yolu, her birinin yatayda her metre için ne kadar yükseldiğini sormaktır. A rampası her metre için $2 \div 5 = 0.4$ m yükselir. B rampası her metre için $3 \div 8 = 0.375$ m yükselir. Demek ki B rampası daha yüksek olsa da A rampası daha diktir. Dikliği belirleyen yükseklik değildir. Dikliği belirleyen, yükselmenin yatay uzaklığa [[ratio|oranı]]dır.

Bu bölüm, bu fikri [[coordinate-plane|koordinat düzlemi]]ndeki her doğru için bir sayıya dönüştürür. Bir doğrunun iki noktası arasında iki şey ölçeriz: dikey değişimi, yani yükseklikteki değişimi ve yatay değişimi, yani yatay yöndeki değişimi. Bunların bölümü eğimdir. Bölümün ana sonucu, eğimin seçtiğimiz iki noktaya bağlı olmamasıdır. Bir doğrunun herhangi iki noktası aynı eğimi verir. İspat, S12'deki benzer üçgenleri kullanır. Bu sonuçla Bölüm 1'deki sözümüzü de tutarız: $y = mx + b$ doğrusal fonksiyonunun noktaları tek bir doğru üzerinde durur ve bu doğrunun eğimi $m$'dir.

::: note {for=teachers}
Bölüm, iki nokta arasındaki dikey ve yatay değişimi koordinat farkları olarak tanımlar, dolayısıyla bunlar negatif olabilir. Eğimi de bunların bölümü olarak tanımlar. Benzer üçgenlerle, eğimin dikey olmayan bir doğrunun her nokta çifti için aynı olduğunu ispatlar. Sonra $y = mx + b$ grafiğinin eğimi $m$ olan bir doğru olduğunu ispatlar. İspatlar S12'den iki bilgiyi kullanır: paralel doğrularda yöndeş açılar eşittir ve benzer üçgenlerin kenarları orantılıdır. Bölüm ayrıca dik kenarları orantılı olan dik üçgenlerin benzerlik kuralını da kullanır. Sık görülen hatalar şunlardır: dikey ve yatay değişimin yer değiştirmesi, noktalar farklı sırayla alındığında işaretin kaybolması ve dikey bir doğruya 0 eğiminin verilmesi. Öğrenciler ayrıca, açılıştaki gibi dikliği yükseklikle değerlendirir ve daha uzun bir doğrunun daha dik olduğunu düşünür.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki nokta arasındaki dikey değişimi, yatay değişimi ve eğimi koordinatlardan ya da bir ızgaradan bulmak;
- iki noktanın sırasının eğimi neden değiştirmediğini açıklamak;
- bir doğrunun her nokta çiftinin aynı eğimi verdiğini benzer üçgenlerle ispatlamak;
- $y = mx + b$ grafiğinin eğimi $m$ olan bir doğru olduğunu ispatlamak;
- eğimi pozitif, negatif ve sıfır olan doğruları ayırt etmek ve dikey bir doğrunun neden eğimi olmadığını açıklamak;
- doğruların dikliğini eğimlerine bakarak karşılaştırmak;
- bir doğruyu bir noktasından ve eğiminden çizmek ve eğimi birimli bir oran olarak okumak.

## Başlamadan önce

S9, Bölüm 1 ve 2'den [[ratio|oranları]] ve [[equivalent-ratios|denk oranları]], S9, Bölüm 3'ten [[unit-rate|birim oranları]] bilmeniz gerekir. S9, Bölüm 9'dan $y = kx$ biçimindeki [[proportional-relationship|doğru orantıları]] bilmeniz gerekir. S10, Bölüm 11'den [[coordinate-plane|koordinat düzlemini]], S10'dan da negatif sayılarla işlemleri bilmeniz gerekir. S12, Bölüm 1'den paralel doğrularda eşit açıları, S12, Bölüm 6'dan benzer üçgenleri bilmeniz gerekir. Bu kitabın Bölüm 1'inden $y = mx + b$ biçimindeki [[linear-function|doğrusal fonksiyonlar]]ı ve eşit adımlarını bilmeniz gerekir.
