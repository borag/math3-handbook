---
title: Devleri tanımak
source: content/A15-finite-group-theory/01-permutation-groups/09-prim-computing.md
source_hash: "61eb2eb1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir bilgisayara 1000 noktanın iki permütasyonunu verin. Bunlar $A_{1000}$'i ya da $S_{1000}$'i mi üretir? $A_n$ ve $S_n$ gruplarına *devler* denir. Bir sabitleyen zinciri soruyu cevaplar, ama yaklaşık 1000 düzeyin her birinde yörüngelerinde 1000'e kadar nokta vardır. Çok daha hızlı bir yol vardır. Jordan teoremi, doğru biçimdeki bir elemanın cevabı ispatladığını söyler. $A_n$ ve $S_n$'de ise böyle elemanlar seyrek değildir.

## Uzun asal devirler

::: lemma lem:prim-long-cycle (Uzun bir asal devir) {lean="none: checked by the Go tests"}
$G$, derecesi $n$ olan geçişli bir permütasyon grubu olsun ve $g \in G$'nin, $p > n/2$ olan bir $p$ asalı için uzunluğu $p$ olan bir devri olsun. O zaman $G$ ilkeldir ve $g$'nin bir kuvveti, uzunluğu $p$ olan bir devirdir. Ayrıca $p \le n - 3$ ise $G \ge A_n$ olur.
:::

::: proof
$g$'nin öbür bütün devirlerinde toplam $n - p < p$ nokta vardır, bu yüzden uzunlukları $p$'den küçüktür. $e$ bu uzunlukların en küçük ortak katı olsun. O zaman $p$, $e$'yi bölmez, dolayısıyla $c = g^e$ uzunluğu $p$ olan bir devirdir ve öbür bütün noktaları sabit bırakır.

$G$'nin, $k, b \ge 2$ olmak üzere, büyüklüğü $b$ olan $k$ bloktan oluşan bir blok sistemi olduğunu varsayalım. O zaman $kb = n$'dir ve bu yüzden $k \le n/2 < p$ ve $b \le n/2 < p$ olur. $c$'nin $k$ blok üzerinde indüklediği permütasyonun mertebesi 1 ya da $p$'dir. $p$'den az sayıda noktanın bir permütasyonunun mertebesi $p$ olamaz, bu yüzden $c$ her bloğu sabit bırakır. Aynı nedenle $c$ her bloğun her noktasını sabit bırakır. Ama $c \ne 1$'dir. Demek ki $G$ ilkeldir. Son ifade @thm:prim-jordan-prime teoremidir.
:::

Rastgele bir permütasyonun ne sıklıkla böyle bir devri vardır?

::: proposition prop:prim-giant (Uzun asal devirlerin oranı) {lean="none: checked by the Go tests"}
$p$ bir asal olmak üzere $n/2 < p \le n - 2$ olsun. Uzunluğu $p$ olan bir devri olan permütasyonların oranı $S_n$'de, aynı zamanda $A_n$'de, tam olarak $1/p$'dir.
:::

::: proof
Bir permütasyonun uzunluğu $p$ olan iki devri olamaz, çünkü $2p > n$'dir. Öyleyse devrin $p$ noktasını, bunlar üzerindeki $(p - 1)!$ devirden birini ve öbür $n - p$ noktanın herhangi bir permütasyonunu seçin. Böyle bir devri olan permütasyonların sayısı
$$
\binom{n}{p} (p - 1)! \, (n - p)! = \frac{n!}{p} .
$$
En az iki başka nokta vardır. $p$ noktanın her seçimi için öbürlerinden ikisini, $u$'yu ve $v$'yi sabitleyin. $(u\ v)$ ile çarpma öbür $n - p$ noktanın permütasyonunu değiştirir ve kümemizin çift ve tek permütasyonlarını birbiriyle değiştirir. Demek ki bunların yarısı çift permütasyondur ve bu, $A_n$ içinde de $1/p$ oranını verir.
:::

$n/2$'den büyük iki farklı asal için olaylar birbirini dışlar. Demek ki $n/2 < p \le n - 3$ olan bir $p$ asalı için uzunluğu $p$ olan bir devri olan elemanların $\beta(n)$ oranı, bu asallar üzerinde $1/p$'lerin toplamıdır. Her $n \ge 8$ için böyle asallar vardır. Bu, Chebyshev'in ispatladığı Bertrand postulatından çıkar: her $m > 3$ tam sayısı için $m < p < 2m - 2$ olan bir $p$ asalı vardır. $m = \lfloor n/2 \rfloor$ alın. @fig:prim-giant ve tablo $\beta(n)$'nin büyüklüğünü gösterir.

| $n$ | $n/2 < p \le n - 3$ olan $p$ asalları | $\beta(n)$ | $\log 2 / \log n$ | $\varepsilon = 1/1000$ için deneme sayısı |
| --- | --- | --- | --- | --- |
| 8 | 5 | 0.2000 | 0.3333 | 35 |
| 12 | 7 | 0.1429 | 0.2789 | 49 |
| 20 | 11, 13, 17 | 0.2267 | 0.2314 | 31 |
| 100 | 53'ten 97'ye kadar 10 asal | 0.1412 | 0.1505 | 49 |
| 1000 | 503'ten 997'ye kadar 73 asal | 0.1014 | 0.1003 | 69 |
| 10 000 | 5003'ten 9973'e kadar 560 asal | 0.0779 | 0.0753 | 89 |

$\log 2/\log n$ sütunu, asal sayı teoreminin büyük $n$ için öngördüğü değerdir. 10 000 nokta için bile 13 elemandan biri iyidir.

::: figure fig:prim-giant {fig=a15-prim-giant width=0.9}
$8 \le n \le 200$ için, $S_n$'nin ya da $A_n$'nin, $n/2 < p \le n - 3$ olan bir $p$ asalı için uzunluğu $p$ olan bir devri olan elemanlarının $\beta(n)$ oranı. Bir asal aralığa girdiğinde ya da aralıktan çıktığında noktalar sıçrar. Kesikli eğri $\log 2/\log n$'dir. Oran bütün resimde 0.09'un üzerinde kalır.
:::

## Test

::: algorithm alg:prim-giant (Alterne grup ve simetrik grup için rastgele bir test) {lean="none: checked by the Go tests"}
Girdi: derecesi $n \ge 8$ olan geçişli bir $G$ permütasyon grubu, $G$'nin rastgele elemanlarını veren bir kaynak ve bir $\varepsilon > 0$ sayısı. Çıktı: “evet, $G \ge A_n$” ya da “büyük olasılıkla hayır”.

1. $\beta(n)$'yi, yani $n/2 < p \le n - 3$ olan asallar üzerinde $1/p$'lerin toplamını hesaplayın. $t$, $t \ge \log(1/\varepsilon)/\beta(n)$ olan en küçük tam sayı olsun.
2. $G$'nin rastgele bir $g$ elemanını alın ve devirlerinin uzunluklarını bulun. Bunlardan biri $n/2 < p \le n - 3$ olan bir $p$ asalıysa “evet” cevabıyla durun.
3. $t$ eleman test edilene kadar 2. adımı tekrarlayın. Sonra “büyük olasılıkla hayır” cevabıyla durun.
:::

“Evet” cevabı, @lem:prim-long-cycle gereğince bir ispattır. “Büyük olasılıkla hayır” cevabı yanlış olabilir. $G \ge A_n$ ise ve elemanlar bağımsız ve düzgün dağılmışsa her deneme $1 - \beta(n) \le e^{-\beta(n)}$ olasılıkla başarısız olur. Demek ki yanlış cevabın olasılığı en çok $e^{-t\beta(n)} \le \varepsilon$'dur. Hatalar yalnızca bir yandadır. Maliyet küçüktür, çünkü bir deneme yalnızca bir permütasyonu okur.

```go file=examples/A15/permgroup/giant.go region=giant
for t := Trials(n, eps); t > 0; t-- {
    if LongCycle(random()) > 0 {
        return true // by the theorem of Jordan
    }
}
return false
```

İki karıştırmanın grubu için $n = 12$'dir ve aralıktaki tek asal $p = 7$'dir. 95 040 mertebesi 7'nin bir katı değildir, bu yüzden test hiçbir zaman “evet” demez. Programımız, $\varepsilon = 1/1000$ ile “büyük olasılıkla hayır” cevabı için 49 deneme yapar. 1000 noktanın rastgele iki permütasyonu için yaklaşık on denemeden sonra bir “evet” gelir.

Rastgele elemanlar nereden gelir? Bir sabitleyen zinciri onları verir, ama testin kaçınmak istediği şey tam da bir zincirdir. Uygulamada $G$'nin elemanlarından oluşan kısa bir liste tutulur ve rastgele bir öğesi başka bir öğesiyle tekrar tekrar çarpılır. Bu yöntem için $\varepsilon$ sınırı bir ispata değil deneyime dayanır [@seress2003, Bölüm 2].

Rastgele iki permütasyon bir devi ne sıklıkla üretir? Dixon, olasılığın 1'e gittiğini ispatladı [@dixon1969]. Ana engel ortak bir sabit noktadır: bunun olasılığı yaklaşık $1/n$'dir. @exr:prim-random-pairs, sizden $n = 12$ için saymanızı ister.

## Kaç ilkel grup vardır?

Her $n \ge 3$ derecesinde $A_n$ ve $S_n$ ilkel grupları vardır. Bu tablo, derecesi $n$ olan ilkel grupları $S_n$ içinde eşlenik olma farkıyla, $A_n$ ve $S_n$ dahil, sayar.

| $n$ | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| grup sayısı | 1 | 2 | 2 | 5 | 4 | 7 | 7 | 11 | 9 | 8 | 6 |

Sayılar, tam sayı dizilerinin çevrimiçi ansiklopedisinden alınmıştır [@oeisa000019]. Derecesi 4096'dan küçük olan bütün ilkel gruplar [@coutts2011] içinde listelenmiştir ve daha sonraki çalışmalar daha ileri gider. Derecelerin çoğunda yalnızca iki ilkel grup vardır; bu, Cameron, Neumann ve Teague'in sınıflandırmayı kullanan bir teoremidir [@cameron1982]. Derecesi 6 olan dört grup $A_6$, $S_6$, $\mathrm{PGL}_2(5)$ ve onun indeksi 2 olan alt grubudur.

Öbür gruplar için en eski sınırlardan biri şudur.

*Bochert teoremi.* $G$, derecesi $n$ olan ve $A_n$'yi içermeyen ilkel bir grup olsun. O zaman $|S_n : G| \ge \lfloor (n + 1)/2 \rfloor!$ olur [@bochert1889].

@exr:prim-bochert bunu @thm:prim-jordan-three teoreminden ispatlar. $n = 6$ için sınır, indeksin en az 6 olduğunu söyler ve $\mathrm{PGL}_2(5)$'in indeksi tam olarak budur. $n = 12$ için sınır $6! = 720$'dir ve karıştırma grubunun indeksi $5040$'tır. Büyük $n$ için sınır zayıftır. Maróti aşağıdakini sonlu basit grupların sınıflandırılmasıyla ispatladı ve onu kullanmayız. $G$ ilkelse ve derecesi $n$ ise, iki tür istisna dışında

$$
|G| \le n \prod_{i = 0}^{\lfloor \log_2 n \rfloor - 1} (n - 2^i) < n^{1 + \lfloor \log_2 n \rfloor} ,
$$ {#eq:prim-maroti}

olur [@maroti2002]. Birinci tür, $\{1, \dots, m\}$'nin her biri $k$ elemanlı $r$ alt kümesinden oluşan diziler üzerinde etki eden, $(A_m)^r$ ile $S_m \wr S_r$ arasındaki gruplardan oluşur. $r = k = 1$ için bunlar devlerin kendileridir. İkinci türde, dereceleri 11, 12, 23 ve 24 olan 4 kat geçişli dört grup vardır. Derecesi 12 olan, bizim karıştırma grubumuzdur. $n = 12$ için sınır $12 \cdot 11 \cdot 10 \cdot 8 = 10\,560$'tır ve $95\,040$ bunun dokuz katıdır.

Bu, bölümün başındaki soruyu genel bir biçimde cevaplar. On iki kartın geçişli bir grubu ya kartların bir bölünüşünü korur, ya bütün çift permütasyonları içerir, ya da kartların adları farkıyla dört küçük gruptan biridir. Karıştırma grubu bu dördünün en büyüğüdür.

::: check chk:prim-computing
1. Derecesi 20 olan geçişli bir grup, devir tipi $13 \cdot 4 \cdot 2 \cdot 1$ olan bir eleman içeriyor. Grup hakkında ne biliyorsunuz? Tip $13 \cdot 6 \cdot 1$ ise ne biliyorsunuz?
2. $\beta(9)$'u ve $\varepsilon = 1/100$ için deneme sayısını hesaplayın.
3. Test, derecesi 30 olan bir $G$ grubu için “büyük olasılıkla hayır” diyor. Hangi ifadeler ispatlanmıştır?
:::
