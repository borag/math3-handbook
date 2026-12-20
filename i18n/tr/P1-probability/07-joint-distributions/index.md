---
title: Ortak dağılımlar
source: content/P1-probability/07-joint-distributions/index.md
source_hash: "8c854e0b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1889'da Joseph Bertrand basit bir soru sordu [@bertrand1889]. Bir çemberde rastgele bir kiriş çizin. Kirişin, çembere içten çizilmiş eşkenar üçgenin kenarından uzun olma olasılığı nedir? Bertrand üç cevap verdi: $\frac13$, $\frac12$ ve $\frac14$. Her cevabın doğru bir ispatı var. @fig:jd-bertrand-chords içindeki resim kirişi çizmenin üç yolunu gösteriyor.

::: figure fig:jd-bertrand-chords {fig=p1-bertrand-chords width=1}
Birim çemberin rastgele bir kirişini çizmenin üç yolu, her yolda 40 kiriş. Bir kiriş, içteki üçgenin $\sqrt3$ olan kenarından uzunsa koyu çizilir. (a) Her biri çember üzerinde düzgün olan iki uç nokta: uzun kirişlerin oranı $\frac13$'tür. (b) Düzgün bir yön ve $[0, 1]$ üzerinde düzgün olan merkeze uzaklık: oran $\frac12$'dir. (c) Daire içinde düzgün olan bir orta nokta: oran $\frac14$'tür.
:::

İspatlarda hata yok. “Rastgele” sözü tek bir deneyi anlatmaz. Resimdeki her yöntem iki rastgele sayı alır: iki açı, ya da bir açı ve bir uzaklık, ya da bir noktanın iki koordinatı. Cevap, bu iki sayının birlikte nasıl dağıldığına bağlıdır. Üç yöntem üç farklı ortak dağılım kullanır. Rastgele bir kirişten söz etmek için hangi ortak dağılımı kastettiğimizi söylemeliyiz.

Bu bölüm birkaç rastgele değişkeni birlikte inceler. Bir $(X, Y)$ çiftinin, ortak olasılık kütle fonksiyonu ya da ortak yoğunlukla verilen bir ortak dağılımı vardır. Bundan $X$ ve $Y$ değişkenlerinin dağılımlarını, yani marjinalleri geri buluruz. Bağımsız değişkenlerde $X + Y$ toplamının dağılımı bir evrişimdir ve varyanslar toplanır. Kovaryans ve korelasyon, iki değişkenin birlikte nasıl hareket ettiğini ölçer. Sonunda düzlemde değişken değiştiririz. Bu, Bertrand'ın cevaplarını açıklığa kavuşturur. Ardından iki değişkenli normal dağılımla tanışırız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir rastgele değişken çiftini ortak dağılım fonksiyonu, olasılık kütle fonksiyonu ya da yoğunlukla anlatmak, marjinalleri bulmak ve bağımsızlığı test etmek;
- bağımsız değişkenlerin toplamının dağılımını evrişim olarak hesaplamak ve bağımsız Poisson değişkenlerinin toplamlarının Poisson olduğunu ispatlamak;
- kovaryansları ve korelasyonları hesaplamak ve bunları bir toplamın varyansını bulmak için kullanmak;
- düzlemde değişken değiştirmek, Bertrand paradoksunu açıklamak ve üç cevabını simülasyonla kontrol etmek;
- iki değişkenli normal dağılımla çalışmak: yoğunluğu, marjinalleri ve seviye eğrileri.

## Ön koşullar

Olasılığın sürekliliğini (@thm:continuity-of-probability), karşılıklı bağımsız olayları (@def:mutually-independent), dağılım fonksiyonları, olasılık kütle fonksiyonları ve yoğunluklarıyla rastgele değişkenleri (@def:random-variable, @def:distribution-function, @def:pmf, @def:density) ve beklenen değeri kurallarıyla birlikte (@def:expectation-general, @thm:linearity-expectation, @thm:lotus, @def:variance) bilmeniz gerekir. Bölüm 5 ve 6 adlandırılmış dağılımları verir. Basit bölgeler üzerindeki çift katlı integraller N2'nin Bölüm 10'undan gelir ve her seferinde neyi kullandığımızı söyleriz.
