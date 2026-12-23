---
title: "İki yerine üç katman"
source: content/A10-homological-algebra/08-spectral-sequences/01-spsq-opening.md
source_hash: "77a55398"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Katmanlı bir kompleks

$K$ bir cisim olsun. $C$, $C^0$ ve $C^1$'in boyutu $4$ olan bir vektör uzayları kompleksi olsun; tabanları
$$ x_0, \ x_0', \ x_1, \ x_2 \in C^0 , \qquad y_0, \ y_1, \ y_1', \ y_2 \in C^1 , $$
ve diferansiyeli şudur:
$$ dx_0 = y_1 + y_2 , \qquad dx_0' = y_1' , \qquad dx_1 = y_1 , \qquad dx_2 = 0 . $$ {#eq:spsq-opening}
Bir taban elemanının indisi onun *katman*ıdır. $F^pC$'yi $p, p + 1, \dots$ katmanlarının elemanları gersin. Diferansiyel bir katmanda kalır ya da sonraki bir katmana düşer, dolayısıyla şu alt kompleksler zincirini elde ederiz:
$$ C = F^0C \supseteq F^1C \supseteq F^2C \supseteq F^3C = 0 . $$
$p$ katmanı, $F^pC/F^{p+1}C$ bölüm kompleksidir. Onda $d$'nin yalnızca katmanda kalan parçası bulunur. Demek ki $0$ katmanının diferansiyeli sıfırdır, $1$ katmanında $x_1 \mapsto y_1$ vardır ve $2$ katmanının diferansiyeli yine sıfırdır.

Tek bir alt kompleks olsaydı uzun tam diziyi alırdık. Burada iki tane vardır ve ilerlemenin iki yolu vardır. Uzun tam diziyi iki kez, önce $F^2C \subseteq F^1C$'ye, sonra $F^1C \subseteq C$'ye uygulayabiliriz. Bu işe yarar, ama çok katman varsa her adım bir önceki adımın sonucunu gerektirir. İkinci yol bütün katmanları aynı anda ele alır.

## Sayı turlar hâlinde azalır

*1. tur.* Her katmanın kohomolojisini alın. $x_1, y_1$ çifti gider. Kalanın boyutu $8$'den $6$'ya iner. Sınıflar, $0$ katmanında $x_0, x_0', y_0$'ın, $1$ katmanında $y_1'$'nün, $2$ katmanında $x_2, y_2$'nin sınıflarıdır.

*2. tur.* Bu sınıfların hâlâ bir katman düşen diferansiyelleri vardır. $dx_0' = y_1'$'dür. $x_0$ için $dx_0 = y_1 + y_2$'dir ve $1$ katmanının kohomolojisinde bu, $y_1$'in sınıfıdır, o da $0$'dır. Demek ki bir çift, $x_0'$ ile $y_1'$, gider ve $4$ sınıf kalır.

*3. tur.* $x_0$'ın sınıfının işi bitmemiştir. Diferansiyeli $1$ katmanında, $y_1 = dx_1$ olduğu için $0$'dı. Demek ki $x_0$'ı $1$ katmanının bir elemanıyla düzeltiriz:
$$ d(x_0 - x_1) = y_2 . $$ {#eq:spsq-corrected}
$0$ katmanında $x_0 - x_1$ elemanının sınıfı $x_0$'ınkiyle aynıdır ve diferansiyeli iki katman düşer. $x_0, y_2$ çifti gider. İki sınıf kalır: $y_0$ ve $x_2$'nin sınıfları.

Düşülecek başka katman yoktur, dolayısıyla süreç durur. Sayım şöyledir:
$$ 8 \to 6 \to 4 \to 2 . $$ {#eq:spsq-count}

::: example ex:spsq-opening (Bütünün kohomolojisi)
@eq:spsq-opening diferansiyelinin rankı $3$'tür. Demek ki $\dim H^0(C) = 4 - 3 = 1$'dir ve tabanı $x_2$'dir. Ayrıca $\dim H^1(C) = 4 - 3 = 1$'dir ve $y_0$'ın sınıfı bir tabandır. Üç turda hayatta kalan sınıflar kohomolojinin bir tabanıdır.
:::

## Açıklanması gerekenler

Sınıflar için iyi bir yer bir tablodur. $n$ derecesinde $p$ katmanının bir sınıfı, $q = n - p$ olmak üzere $(p, q)$ konumunu alır. Demek ki $p + q$, sınıfın derecesidir. $r + 1$. turda diferansiyel, $p$'yi $r$ kadar ve dereceyi $1$ artırır, dolayısıyla $q$'yu $1 - r$ kadar değiştirir. Geriye dört soru kalır.

1. Turlar listesinin yapısı nedir? Bunu @sec:spsq-pages tanımlar.
2. Sonraki turların diferansiyelleri nereden gelir? @eq:spsq-corrected içinde bir temsilciyi değiştirdik ve sonucun seçime bağlı olmadığının gösterilmesi gerekir. @sec:spsq-couples bunu bütün durumlar için bir kez yapar.
3. Hayatta kalan sınıflar kohomoloji hakkında ne söyler? @sec:spsq-convergence.
4. Diferansiyeller bilinmiyorsa ne sonuç çıkarılabilir? Çoğu zaman çok şey, çünkü tablonun birçok konumu boştur. @sec:spsq-five-term ve @sec:spsq-extension.

::: check chk:spsq-opening
1. @eq:spsq-opening içinde $dx_0 = y_1$ yapın ve gerisini olduğu gibi bırakın. @eq:spsq-count sayılarının yerini hangi sayılar alır ve kohomoloji nedir?
2. Bir kompleksin tek bir alt kompleksi, dolayısıyla iki katmanı vardır. Kaç tur sınıf kaldırabilir? Bunlardan hangisi bağlantı morfizmasıdır?
3. 1\. turdan sonraki altı sınıf hangi $(p, q)$ konumlarındadır?
:::
