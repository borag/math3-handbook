---
title: Bozulmalı ayrım
source: content/P5-information-theory/11-rate-distortion/09-ratd-separation.md
source_hash: "dc71a54d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kaynak gürültülü bir kanaldan geçmelidir ve kanal kesin bir kopya için fazla zayıftır. Bölüm 9'da hikâye orada bitti. Şimdi kanalın izin verdiği en iyi kopyayı soruyoruz.

Kaynak, $\mathcal{V}$ üzerindeki dağılımları $p$ olan bağımsız $V_1, V_2, \ldots$ harflerini verir; $d$, cevapları $\hat{\mathcal{V}}$ içinde olan bir bozulma fonksiyonudur. Kanalın belleği yoktur ve kapasitesi $C$'dir. Onu her harf için bir kez kullanırız. Demek ki $n$ uzunluğundaki bir kod, @def:ccth-source-channel tanımındaki gibi bir kaynak-kanal kodudur, ama $g : \mathcal{Y}^n \to \hat{\mathcal{V}}^n$ çözücüsü cevaplar verir. Ortalama bozulması $\mathbb{E} \, d(V^n, \hat V^n)$'dir; burada $\hat V^n$ cevap kelimesidir.

::: theorem thm:ratd-separation (Bozulmalı ayrım) {lean="none: not in Mathlib"}
Kaynağın harfleri bağımsız ve dağılımları $p$ olsun, kanal da belleksiz ve kapasitesi $C$ olsun.

1. $D \ge D_{\min}$ ve $R(D) < C$ ise her $\delta > 0$ ve bütün büyük $n$'ler için, uzunluğu $n$ ve ortalama bozulması en çok $D + \delta$ olan bir kod vardır.
2. Bir $n$ uzunluğundaki bir kodun ortalama bozulması en çok $D$ ise $R(D) \le C$'dir.
:::

::: proof
*Madde 1.* $R(D) < R < C$ olan bir $R$ seçin. @thm:ratd-coding gereğince bütün büyük $n$'ler için, $M \le 2^{nR}$ kelimeli ve ortalama bozulması en çok $D + \frac\delta2$ olan bir kaynak kodu vardır. @thm:ccth-coding gereğince en az $2^{nR}$ kod kelimesi olan ve en büyük hataları $\mu_n \to 0$ olan kanal kodları vardır. Kaynak kodlayıcısı bir $m$ numarası verir ve kanal kodu onu gönderir.

Numara ulaşırsa cevap, kaynak kodunun cevabıdır. Ulaşmazsa bozulma en çok $d$'nin en büyük değeri olan $d_{\max}$'tır. *Her* $m$ numarası için yanlış bir numara olasılığı en çok $\mu_n$'dir. Demek ki ortalama bozulma en çok $D + \frac\delta2 + d_{\max} \mu_n$'dir ve bütün büyük $n$'ler için bu en çok $D + \delta$'dır.

*Madde 2.* $D' \le D$ kodun ortalama bozulması, $X^n$ kanalın girdisi, $Y^n$ de çıktısı olsun. @lem:ratd-words, $V^n \to X^n \to Y^n \to \hat V^n$ zinciri için @thm:mutu-data-processing ve @thm:cpty-n-letters gereğince
$$ n R(D) \le n R(D') \le I(V^n; \hat V^n) \le I(X^n; Y^n) \le n C . $$ {#eq:ratd-separation}
:::

$C > 0$ olsun ve $D^*$, $R(D) \le C$ olan en küçük $D$ olsun. $R$ sürekli olduğundan bu sayı vardır. Madde 2 gereğince hiçbir uzunluktaki hiçbir kodun ortalama bozulması $D^*$'ın altında değildir. $D^*$'ın üstünde $R(D) < C$'dir, çünkü $R$, 0 olana kadar kesin olarak azalır. Demek ki madde 1 gereğince $D^*$'ın üstündeki her ortalama bozulma uzun kelimeler için olanaklıdır. Teorem, bir kodun ortalama bozulmasının $D^*$'ın kendisi olup olamayacağını söylemez.

::: example ex:ratd-coin-bsc (Bir kanal üzerinden iki para)
0.11 gürültülü ikili simetrik kanalın kapasitesi $1 - h(0.11) = 0.5001$'dir.

*Hilesiz bir para.* $1 - h(D) = 1 - h(0.11)$ denklemi $D^* = 0.11$ verir. Ama her atışı olduğu gibi gönderirsek yanlış bitlerin payı da 0.11'dir. Demek ki en iyi sonuç hiç kod kullanmadan, $n = 1$'de ve gecikmesiz elde edilir. Aynısı her $q < \frac12$ gürültüsü için geçerlidir: hilesiz bit için $R(q) = 1 - h(q) = C$'dir.

*Olasılığı 0.2 olan bir para.* Şimdi $R(D) = h(0.2) - h(D)$'dir. $0.7219 - h(D) = 0.5001$ denklemi $D^* = 0.0356$ verir. Kodsuz atışlarda hataların payı hâlâ 0.11'dir. Demek ki burada uzun kodlar hataların üçte ikisini ortadan kaldırabilir.
:::

Hilesiz para neden bu kadar şanslıdır? Onun için @eq:ratd-separation içindeki bütün adımlar eşitliktir. Hilesiz bit kanalın en iyi girdisidir ve kanal, hilesiz bitin en iyi test kanalıdır. İkinci para için iki cümle de yanlıştır.

@fig:ratd-separation hilesiz paranın başka bir yanını gösteriyor. Ayrılmış bir plan tek bir gürültü için yapılır.

::: figure fig:ratd-separation {fig=p5-ratd-separation width=0.9}
$q$ gürültülü ikili simetrik kanal üzerinden hilesiz bir para. Doğru, kodsuz hataların payıdır ve teorem gereğince hiçbir kod onun altına inmez. Düz parça, kaynak kodu $D = 0.11$ için yapılmış ayrılmış planların limitidir. Böyle bir plan 0.11'in altındaki her gürültü için işe yarar, ama daha az gürültü sonucu iyileştirmez.
:::

Planın kaynak kodu, kanal daha hiçbir şey yapmadan bitlerin $\%11$'ini kaybetmiştir. Daha iyi bir kanal onları geri veremez. Kodsuz bitler, kanaldaki her iyileşmeyle daha iyi olur. Gürültü 0.11'in üstündeyse doğru, hiçbir planın 0.11 payını koruyamadığını gösterir.

Demek ki teorem, bildiğimiz bir kanal için iki ayrı makinenin *limitte* yeterli olduğunu söyler. Bunların kısa kelimeler için ya da değişen bir kanal için en iyi seçim olduğunu söylemez.

::: check chk:ratd-separation
1. Hilesiz bir bit, $C = \frac12$ olan belleksiz bir kanaldan, her bit için bir kullanımla geçiyor. Hataların ortalama payı 0.1 olabilir mi? 0.12 olabilir mi?
2. Kanalı her harf için iki kez kullanabiliriz. $R(D) < C$'nin yerini hangi koşul alır?
3. İspat, kanal kodunun *en büyük* hatasının küçük olmasını nerede kullanır?
:::
