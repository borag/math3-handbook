---
title: İnvolüsyonlar
source: content/A15-finite-group-theory/11-cfsg-classification/04-cfsg-involutions.md
source_hash: "c5f620ba"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

1954'te Richard Brauer, Uluslararası Matematikçiler Kongresi'nde mertebesi çift sayı olan gruplar üzerine konuştu. Öğrencisi Fowler ile bulduğu bir teoremi duyurdu ve bu teorem sınıflandırmanın başlangıç noktası oldu [@solomon2001]. Teorem, küçük bir alt grubun bütün bir basit grubun büyüklüğünü denetlediğini söyler.

## İnvolüsyon ikilileri

*İnvolüsyon*, mertebesi 2 olan bir elemandır. $A_5$ alterne grubunda bunlardan 15 tane vardır; bunlar $(1\ 2)(3\ 4)$ gibi çarpımlardır. İnvolüsyonların $15 \cdot 15 = 225$ $(u, v)$ ikilisinin hepsini alıyor ve $uv$ çarpımlarını hesaplıyoruz.

| $uv$'nin mertebesi | 1 | 2 | 3 | 5 |
| --- | --- | --- | --- | --- |
| ikili sayısı | 15 | 30 | 60 | 120 |

@fig:cfsg-involutions içinde her ikili bir hücredir.

::: figure fig:cfsg-involutions {fig=a15-cfsg-involutions width=0.7}
$A_5$'in involüsyon ikilileri. Satırlar ve sütunlar, üçerlik beş blok hâlinde 15 involüsyondur. Aynı bloktaki iki involüsyon birbiriyle değişmelidir. Bir hücrenin rengi çarpımın mertebesini verir: köşegende 1, köşegen blokların geri kalanında 2, dışarıda 3 ya da 5. Her satırda mertebesi 1 olan bir, 2 olan iki, 3 olan dört ve 5 olan sekiz hücre vardır.
:::

$A_5$ grubunun mertebesi 2 olan 15, 3 olan 20 ve 5 olan 24 elemanı vardır. Demek ki her involüsyon iki involüsyonun çarpımı olarak $30/15 = 2$ yolla, mertebesi 3 olan her eleman $60/20 = 3$ yolla ve mertebesi 5 olan her eleman $120/24 = 5$ yolla yazılır. Bu sayılar küçüktür. Nedeni kısa bir hesaptır. $u$ ve $v$ involüsyonlar olmak üzere $x = uv$ ise şu geçerlidir:
$$
uxu^{-1} = u\,uv\,u = vu = x^{-1} .
$$ {#eq:cfsg-invert}
Demek ki $u$, $x$'i tersine götürür. $x$'i biliyorsak $u$ için çok seçenek yoktur ve o zaman $v = ux$ belirlenmiştir.

::: definition def:cfsg-centralizer (Bir involüsyonun merkezleyeni) {lean="none: Subgroup.centralizer of one element"}
$u$, bir $G$ grubunun mertebesi 2 olan bir elemanı olsun. $u$ ile değişmeli olan elemanların $C_G(u)$ alt grubuna $u$ **involüsyonun merkezleyeni** (centralizer of an involution) denir.
:::

$u$'nun eşleniklerinin sayısı $|G|/|C_G(u)|$'dur (@prop:act-class-size). Demek ki küçük bir merkezleyen çok involüsyon demektir. $G$'nin $t$ involüsyonu varsa $t^2$ ikilinin $|G|$ çarpım arasında paylaştırılması gerekir. İspat bunu kesinleştirir.

::: lemma lem:cfsg-pairs (İkilileri saymak) {lean="none: not in Mathlib"}
$G$, tam olarak $t \ge 1$ involüsyonu olan bir grup olsun. $x \in G$ için $b(x)$, $uv = x$ olan $(u, v)$ involüsyon ikililerinin sayısı olsun.

1. $b(1) = t$'dir ve her $x \ne 1$ için $b(x) \le |C_G(x)|$'tir.
2. $x$ bir involüsyonsa $b(x) \le |C_G(x)| - 2$'dir.
3. $k$, involüsyon olan ya da iki involüsyonun çarpımı olan $x \ne 1$ elemanlarının eşlenik sınıflarının sayısı olsun. O zaman $t(t + 1) \le k\,|G|$'dir.
:::

::: proof
*Madde 1.* $uv = 1$ ise $v = u^{-1} = u$'dur. Demek ki $b(1) = t$'dir. $x \ne 1$ olsun. $b(x) = 0$ ise ispatlanacak bir şey yoktur. Değilse $u_0v_0 = x$ olan bir $(u_0, v_0)$ ikilisini sabitleyin. $uv = x$ olan her $(u, v)$ ikilisi için @eq:cfsg-invert gereğince $u$ da $u_0$ da $x$'i tersine götürür. Demek ki $u_0^{-1}u$, $x$ ile değişmelidir ve $u \in u_0C_G(x)$'tir. Bu yan kümenin $|C_G(x)|$ elemanı vardır ve $u$, $v = ux$'i belirler. Böylece $b(x) \le |C_G(x)|$'tir.

*Madde 2.* $x$ bir involüsyon ve $uv = x$ olsun. O zaman $u$, $x$'i tersine götürür ve $x^{-1} = x$'tir, dolayısıyla $u \in C_G(x)$'tir. Ayrıca $u \ne 1$'dir. $u = x$ ise $v = 1$'dir ve bu bir involüsyon değildir. Demek ki $u$, $C_G(x)$'in öbür $|C_G(x)| - 2$ elemanından biridir.

*Madde 3.* $t^2$ ikili vardır. Çarpımları $1$'dir ya da ifadedeki $k$ sınıfın, $K_1, \dots, K_k$'nin içindedir. $b(x)$ sayısı bir sınıftaki bütün $x$'ler için aynıdır, çünkü eşleme ikilileri ikililere götürür. $x \in K_i$ için $|K_i|\,|C_G(x)| = |G|$'dir. Demek ki $K_i$ sınıfı en çok $|G|$ ikili alır. $K_i$ involüsyonlardan oluşuyorsa en çok $|K_i|(|C_G(x)| - 2) = |G| - 2|K_i|$ ikili alır. İnvolüsyon sınıflarının toplam $t$ elemanı vardır ve bu sınıfların hepsi $K_i$'lerin arasındadır. Toplarız:
$$
t^2 \le t + k\,|G| - 2t = k\,|G| - t .
$$
Bu, Madde 3'tür.
:::

$A_5$'te dört sınıf, involüsyonların sınıfı, mertebesi 3 olan elemanların sınıfı ve mertebesi 5 olan elemanların iki sınıfıdır. Orada $t(t + 1) = 240 = 4 \cdot 60$'tır, dolayısıyla sınırda eşitlik vardır.

## Teorem

::: theorem thm:cfsg-brauer-fowler (Brauer ve Fowler) {lean="none: not in Mathlib"}
$G$, mertebesi çift sayı olan sonlu bir basit grup, $u \in G$ bir involüsyon ve $m = |C_G(u)|$ olsun. O zaman $G$'nin indeksi $m^2$'den küçük olan bir has alt grubu vardır ve şu geçerlidir:
$$
|G| \le (m^2 - 1)! .
$$ {#eq:cfsg-brauer-fowler}
:::

Bu, en basit biçimiyle **Brauer-Fowler teoremi**dir (theorem of Brauer and Fowler).

::: proof
Planın üç adımı vardır. İkililerin sayımı, $G$'nin en az bir sınıfının küçük olduğunu gösterir. Demek ki en az bir merkezleyenin indeksi küçüktür. Sonra $G$ bu merkezleyenin yan kümeleri üzerinde etki eder ve basit bir grup simetrik gruba gömülür.

*Mertebesi 2 olan grup.* Önce $G$'nin değişmeli olduğunu varsayın. $G$ basit ve mertebesi çift sayı olduğundan $|G| = 2$'dir. O zaman $u$ tek involüsyondur ve $m = 2$'dir. Aşikâr alt grubun indeksi $2 < 4$'tür ve $2 \le 3! = 6$'dır. Bundan sonra $G$ değişmeli değildir. Merkezi, $G$'den farklı bir normal alt gruptur, dolayısıyla merkez aşikârdır.

*Küçük bir sınıf.* $t$, $G$'nin involüsyonlarının sayısı ve $K_1, \dots, K_k$, @lem:cfsg-pairs lemmasındaki sınıflar olsun. $u$ bir involüsyon olduğundan $k \ge 1$'dir. $d$, $|K_1|, \dots, |K_k|$ sayılarının en küçüğü olsun. Sınıflar ayrıktır ve $1$'i içermez, dolayısıyla $kd \le |G| - 1 < |G|$'dir. Lemma gereğince şu geçerlidir:
$$
t^2 < t(t + 1) \le k\,|G| < \frac{|G|^2}{d}, \qquad \text{dolayısıyla} \qquad d < \Bigl(\frac{|G|}{t}\Bigr)^{2} .
$$ {#eq:cfsg-small-class}
$u$'nun bütün eşlenikleri involüsyondur, dolayısıyla $t \ge |G|/m$'dir. Bu, $|G|/t \le m$ ve $d < m^2$ verir.

*İndeksi küçük bir alt grup.* $d$ elemanlı bir sınıfta bir $x$ alın. O zaman $C_G(x)$'in indeksi $d$'dir. $x \ne 1$ merkezde olmadığından $C_G(x)$ bir has alt gruptur. Bu, birinci iddiayı ispatlar.

*Gömme.* $G$ grubu $C_G(x)$'in $d$ yan kümesi üzerinde etki eder. Çekirdek, $G$'nin $C_G(x)$'in içindeki bir normal alt grubudur (@prop:act-coset-action), dolayısıyla $G$ değildir. $G$ basit olduğundan çekirdek $1$'dir. Demek ki $G$, $S_d$'nin bir alt grubuna izomorftur. Böylece $|G| \le d! \le (m^2 - 1)!$'dir.
:::

İspat, bütün involüsyonların eşlenik olduğunu varsaymaz. Birden çok involüsyon sınıfı varsa $t$, $|G|/m$'den büyüktür ve bu işimizi yalnızca kolaylaştırır. İspat, $G$'nin basit olduğunu iki yerde kullanır: merkezde olmayan bir eleman vardır ve çekirdek aşikârdır.

::: example ex:cfsg-bound-a5 ($A_5$ için sınır)
$A_5$'in $u = (1\ 2)(3\ 4)$ involüsyonunun 15 eşleniği vardır. Demek ki $m = 60/15 = 4$'tür ve merkezleyen, mertebesi 4 olan $V_4$ grubudur. Teorem, böyle bir merkezleyeni olan her basit grup için $|G| \le 15! = 1\,307\,674\,368\,000$ verir. Gerçek cevap 60'tır: sınıflandırma gereğince yalnızca $A_5$'in, merkezleyeninin mertebesi 4 olan bir involüsyonu vardır. $15!$ sayısı bir sınır olarak işe yaramaz, ama bir sayıdır. İspat, faktöriyelin gösterdiğinden fazlasını verir. $A_5$'te dört sınıfın en küçüğünün $d = 12$ elemanı vardır.
:::

::: example ex:cfsg-psl28 ($\mathrm{PSL}_2(8)$'in involüsyonları)
Karakteristik 2'de $\mathrm{PSL}_2(8) = \mathrm{SL}_2(8)$'dir ve mertebesi $504$'tür. $A^2 = 1$ olan bir $A \ne 1$ matrisi $(A - 1)^2 = 0$ eşitliğini sağlar, dolayısıyla izi $1 + 1 = 0$'dır. Tersine, izin 0 ve determinantın 1 olması Cayley-Hamilton teoremi gereğince $A^2 = 1$ verir. Demek ki involüsyonlar şu matrislerdir:
$$
\begin{pmatrix} a & b \\ c & a \end{pmatrix} \ne 1, \qquad a^2 + bc = 1 .
$$ {#eq:cfsg-involution-matrix}
64 $(b, c)$ ikilisinin her biri için tam olarak bir $a$ vardır, çünkü $\mathbb{F}_8$'in her elemanının tam olarak bir karekökü vardır. $(0, 0)$ ikilisi birim elemanı verir. Demek ki $t = 63$ involüsyon vardır. $a = b = 1$ ve $c = 0$ olan matris yalnızca şu biçimdeki matrislerle değişmelidir:
$$
\begin{pmatrix} 1 & s \\ 0 & 1 \end{pmatrix}, \qquad s \in \mathbb{F}_8 .
$$ {#eq:cfsg-centralizer-eight}
Demek ki $m = 8$'dir ve bu involüsyonun $504/8 = 63$ eşleniği vardır. Bütün involüsyonlar eşleniktir. $63^2 = 3969$ ikilinin sayımı şöyledir:

| $uv$'nin mertebesi | 1 | 2 | 3 | 7 | 9 |
| --- | --- | --- | --- | --- | --- |
| ikili sayısı | 63 | 378 | 504 | 1512 | 1512 |

1'den farklı elemanların sekiz sınıfı vardır ve $63 \cdot 64 = 4032 = 8 \cdot 504$'tür. @lem:cfsg-pairs lemmasının 3. maddesindeki sınırda yine eşitlik vardır.
:::

`TestPairs`, ikilileri iki grup için de sayar. Fonksiyon iç içe iki döngüdür.

```go file=examples/A15/cfsg/pairs.go region=pairs
    for _, u := range us {
        for _, v := range us {
            count[perm.Mul(u, v).Order()]++
        }
    }
```

::: remark rem:cfsg-characters (Aynı sayım karakterlerle) {lean="none: a remark"}
A8'de $y^2 = 1$ denkleminin $G$'deki çözümlerinin sayısı, indirgenemez karakterler üzerinden bir toplam olarak yazılır (@thm:fsi-square-roots). Bu, $\nu(\chi) \in \{1, 0, -1\}$ olmak üzere $1 + t = \sum_\chi \nu(\chi)\chi(1)$ verir. @cor:chor-sum-squares gereğince $\chi(1)^2$ karelerinin toplamı $|G|$'dir ve karakterlerin sayısı, bütün sınıfların $k(G)$ sayısıdır. Cauchy-Schwarz eşitsizliği $(1 + t)^2 \le k(G)\,|G|$ verir. Bu, küçük bir sınıfa götüren başka bir yoldur.
:::

## Bundan çıkan plan

::: corollary cor:cfsg-finitely-many (Bir merkezleyen için sonlu sayıda grup) {lean="none: not in Mathlib"}
$H$ sonlu bir grup olsun. $C_G(u) \cong H$ olan bir $u$ involüsyonu bulunan sonlu $G$ basit gruplarından, izomorfizma farkıyla, yalnızca sonlu sayıda vardır.
:::

::: proof
$m = |H|$ olsun. Böyle bir $G$ grubunun mertebesi çift sayıdır, çünkü $u$'yu içerir. @thm:cfsg-brauer-fowler gereğince mertebesi en çok $(m^2 - 1)!$'dir. Her $n$ sayısı için $n$ elemanlı bir küme üzerinde yalnızca sonlu sayıda çarpım tablosu vardır, dolayısıyla mertebesi $n$ olan gruplardan izomorfizma farkıyla yalnızca sonlu sayıda vardır. Demek ki yalnızca sonlu sayıda $G$ grubu vardır.
:::

Demek ki “bu merkezleyeni olan bütün basit grupları bulun”, her $H$ için sonlu bir problemdir. Mertebesi en çok $15!$ olan bütün grupları hiç kimse tarayamaz. Ama sonuç, iki adımlı bir plan akla getirdi [@solomon2001].

1. Basit bir grupta bir involüsyonun merkezleyeni olabilen bütün $H$ gruplarını bulun.
2. Böyle her $H$ için, bu merkezleyeni olan bütün basit grupları bulun.

İkinci adımın birden çok cevabı olabilir. $H = \mathrm{GL}_2(3)$, mertebesi 48 olan bir grup olsun. $\mathrm{PSL}_3(3)$ grubunun, hepsi eşlenik olan ve merkezleyeni $H$'ye izomorf olan $5616/48 = 117$ involüsyonu vardır. $M_{11}$ grubunun aynı özellikte $7920/48 = 165$ involüsyonu vardır. Program iki grubu da `TestSameCentralizer` içinde test eder. Brauer 1954'te böyle bir sonuç duyurdu: $\mathrm{PSL}_3(q)$ gruplarının ve $M_{11}$'in, bir involüsyonun merkezleyeniyle bir karakterizasyonu [@solomon2001].

Plan yalnızca, değişmeli olmayan bir basit grubun bir involüsyonu varsa işleyebilir. Başka bir deyişle grubun mertebesi çift sayı olmalıdır. Miller ve Burnside bunu 1900 dolaylarında bekliyordu [@solomon2001]. Bu, Feit ve Thompson'ın tek mertebeli gruplar teoremidir ve Kısım 6.8 onu ispatsız ifade eder.

::: check chk:cfsg-involutions
1. $A_5$'in hangi $u$ ve $v$ elemanları, iki involüsyonun çarpımının mertebesinin 5 olabileceğini gösterir? Bir ikili verin.
2. Bir basit grubun, merkezleyeninin mertebesi 8 olan bir involüsyonu vardır. @thm:cfsg-brauer-fowler bu grubun mertebesi için hangi sınırı verir?
3. @thm:cfsg-brauer-fowler teoreminin ispatı, $u$'nun mertebesi 3 olan bir eleman değil de bir involüsyon olduğunu nerede kullanır?
:::
