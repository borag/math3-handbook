---
title: Permütasyon testleri
source: content/P2-statistics/08-rank-permutation-tests/05-perm-permutation.md
source_hash: "f339194f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ranklar, sıfır dağılımları bütün veriler için bir kez tablolanabilen testler verir. Bir permütasyon testi ise değerlerin kendilerini tutar ve sıfır dağılımını eldeki veriden hesaplar. Her istatistik kullanılabilir ve düzey yine kesindir. Bu kısım bunu ispatlar, sonra permütasyonlardan alınan rastgele bir örneklemin de düzeyi kesin tuttuğunu gösterir.

## Kesin test

$Z = (Z_1, \dots, Z_N)$ veri ve $T$, büyük değerleri $H_0$ aleyhine konuşan bir istatistik olsun. İki örneklem probleminde $Z$ önce birinci grubun $m$ değerini, sonra ikinci grubun $n$ değerini listeler ve $T(Z)$ örneğin $|\bar X - \bar Y|$ olabilir.

::: definition def:perm-permutation-test (Permütasyon testi)
$z$ verisinin permütasyon [[p-value|p-değeri]], $T$'ye en az gözlenen değer kadar büyük bir değer veren permütasyonların oranıdır:
$$ p(z) = \frac{1}{N!} \, \#\{\pi : T(z \circ \pi) \ge T(z)\} . $$
$\alpha$ düzeyindeki **permütasyon testi** (permutation test), $p(z) \le \alpha$ olduğunda $H_0$'ı reddeder.
:::

::: lean def:perm-permutation-test
:::

$T$ yalnızca hangi değerlerin hangi gruba düştüğüne bağlıysa, $\binom{N}{m}$ bölünüşün her biri $m! \, n!$ permütasyondan doğar ve $p(z)$ bölünüşlerin bir oranıdır. p-değeri, $T$'nin permütasyon dağılımının (@def:perm-permutation-distribution) gözlenen değerdeki üst kuyruğudur. Düzey bir sayma olgusuna dayanır.

::: lemma lem:perm-count (İnce bir üst kuyrukta az değer bulunur)
$t_1, \dots, t_M$ gerçek sayılar, $q_k = \frac1M \#\{j : t_j \ge t_k\}$ ve $\alpha \in (0, 1)$ olsun. O zaman $\#\{k : q_k \le \alpha\} \le \alpha M$ olur.
:::

::: proof
$q_k \le \alpha$ olan hiçbir $k$ yoksa ispatlanacak bir şey yoktur. Öyle değilse, $q_k \le \alpha$ olan $k$'ler arasından $t_k$'si en küçük olan bir $k^*$ seçin. Böyle her $k$ için $t_k \ge t_{k^*}$ olur; bu yüzden $k$, $M q_{k^*} \le \alpha M$ elemanlı $\{j : t_j \ge t_{k^*}\}$ kümesindedir.
:::

::: lean lem:perm-count
:::

::: theorem thm:perm-exact-level (Permütasyon testleri düzeylerini tutar)
$Z$, $H_0$ altında değiştirilebilirse her $\alpha \in (0, 1)$ ve her $T$ istatistiği için $P_{H_0}(p(Z) \le \alpha) \le \alpha$ olur.
:::

::: proof
$\Sigma$, $Z$'den bağımsız, düzgün dağılımlı rastgele bir permütasyon olsun. Her $A$ olayı için değiştirilebilirlik $P(Z \circ \Sigma \in A) = \frac{1}{N!} \sum_\sigma P(Z \circ \sigma \in A) = P(Z \in A)$ verir; yani $Z \circ \Sigma$, $Z$ ile aynı dağılıma sahiptir. Dolayısıyla şu eşitlik geçerlidir:
$$ P(p(Z) \le \alpha) = P(p(Z \circ \Sigma) \le \alpha) . $$
$Z$'nin bir $z$ değerini sabitleyin ve $t_\sigma = T(z \circ \sigma)$ yazın. $\pi$ bütün permütasyonları dolaşırken $\sigma \circ \pi$ de bütün permütasyonları dolaşır; bu yüzden $p(z \circ \sigma) = \frac{1}{N!} \#\{\pi : t_\pi \ge t_\sigma\}$ olur. $M = N!$ ile @lem:perm-count gereğince en çok $\alpha N!$ tane $\sigma$ permütasyonu için $p(z \circ \sigma) \le \alpha$ olur ve $\Sigma$ bunlardan birine en çok $\alpha$ olasılıkla düşer. $Z$'nin dağılımı üzerinden ortalama almak iddiayı verir.
:::

::: lean thm:perm-exact-level
:::

$T$ değerleri arasında eşitliklere izin verilir ve ispata verinin hiçbir modeli girmez. Bedeli hipotezdir: $H_0$ altında bütün $N$ değerin değiştirilebilirliği.

::: example ex:perm-beans (Sara'nın fasulyeleri)
Sara 8 fasulye bitkisi yetiştiriyor ve gübre verilecek 4 tanesini rastgele seçiyor. Üç hafta sonra bitki boyları santimetre cinsinden, gübre verilen bitkiler için 31, 32, 30, 28, diğerleri için 24, 22, 25, 29'dur (boylar simülasyonla üretildi, tohum 7). Ortalamaların farkı $30.25 - 25 = 5.25$'tir. @fig:perm-opening içindeki resim 8 boyun 4'er değerlik iki gruba 70 bölünüşünün hepsini listeliyor. Bunlardan ikisi 5.25 ya da daha büyük bir fark verir: gözlenen bölünüş ve 28 ile 29'un yerini değiştiren, 5.75 veren bölünüş. Tek yönlü p-değeri $\frac{2}{70} = 0.029$, $|\bar x - \bar y|$ ile iki yönlü p-değeri ise $\frac{4}{70} = 0.057$'dir.
:::

@ex:perm-bus-rank-sum örneğindeki otobüs beklemeleri için $T = |\bar X - \bar Y| = 0.949$'dur. $\binom{27}{12} = 17\,383\,860$ bölünüş vardır. Bölünüşleri birinci grubun toplamına göre, toplamın yüzde birlik birimleriyle indislenen bir tabloyla sayan bir program, $T \ge 0.949$ olan 1 295 982 bölünüş bulur. Kesin p-değeri 0.075'tir; rank toplamı testinin 0.041'inden büyüktür. Ortalamaların farkı az sayıdaki uzun beklemeye ağırlık verir ve bunların gruplardaki yeri bir rastlantı meselesidir. Bölüm 9 bunun yerine @ex:boot-two-sample örneğindeki studentlaştırılmış farkı permüte etti ve 0.050 buldu; demek ki istatistiğin seçimi önemlidir ve bu seçim veri görülmeden önce yapılmalıdır.

## Monte Carlo testi

Çoğu veri için $N!$ listelenemeyecek kadar büyüktür. Bunun yerine $B$ tane rastgele permütasyon çekin.

::: algorithm alg:perm-monte-carlo (Bir Monte Carlo permütasyon testi)
1. $t = T(z)$ değerini hesaplayın.
2. $b = 1, \dots, B$ için: tohumlu bir [[pseudorandom-generator|üreteçle]] düzgün dağılımlı rastgele bir $\Pi_b$ permütasyonu çekin ve $T_b = T(z \circ \Pi_b)$ değerini hesaplayın.
3. $\hat p = \frac{1 + \#\{b : T_b \ge t\}}{1 + B}$ döndürün.
:::

```go file=examples/P2/rank/perm.go region=monte-carlo
t := stat(x, y)
z := slices.Concat(x, y)
m := len(x)
count := 0
for range B {
    rng.Shuffle(len(z), func(i, j int) { z[i], z[j] = z[j], z[i] })
    if stat(z[:m], z[m:]) >= t {
        count++
    }
}
return float64(1+count) / float64(1+B)
```

$\hat p$ p-değeri, $p(z)$'nin bir [[monte-carlo-estimator|Monte Carlo kestirimidir]]; standart sapması $p$ civarında $\sqrt{p(1-p)/B}$'dir (@thm:monte-carlo-error). Paydaki ve paydadaki 1, $\hat p = 0$ olmasını önlemekten fazlasını yapar: düzeyi kesin tutar.

::: proposition prop:perm-monte-carlo-valid (Monte Carlo p-değeri geçerlidir)
$Z$, $H_0$ altında değiştirilebilirse ve $\Pi_1, \dots, \Pi_B$, $Z$'den ve birbirinden bağımsız düzgün permütasyonlarsa her $\alpha \in (0, 1)$ ve her $B$ için $P_{H_0}(\hat p \le \alpha) \le \alpha$ olur.
:::

::: proof
$\Sigma$, geri kalanlardan bağımsız başka bir düzgün permütasyon olsun. $(\sigma, \pi_1, \dots, \pi_B) \mapsto (\sigma, \sigma \circ \pi_1, \dots, \sigma \circ \pi_B)$ dönüşümü, permütasyonların $(B+1)$'lileri kümesinden kendisine birebir ve örten bir dönüşümdür. Bu yüzden $\Sigma, \Sigma \circ \Pi_1, \dots, \Sigma \circ \Pi_B$ bağımsız ve düzgündür. $Z$ verildiğinde $T(Z \circ \Sigma), T(Z \circ \Sigma \circ \Pi_1), \dots, T(Z \circ \Sigma \circ \Pi_B)$ değerleri bu durumda b.a.d., dolayısıyla değiştirilebilirdir. @thm:perm-exact-level ispatındaki gibi $(Z \circ \Sigma, \Pi_1, \dots, \Pi_B)$, $(Z, \Pi_1, \dots, \Pi_B)$ ile aynı ortak dağılıma sahiptir. Böylece $T_0 = T(Z), T_1, \dots, T_B$ değiştirilebilirdir.

Şimdi $k$ 0'dan $B$'ye kadar olmak üzere $\hat p = \frac{1}{B+1} \#\{k : T_k \ge T_0\}$ olur. $T_0$ yerine $T_k$ ile aynı oranı $q_k$ ile gösterin. Değiştirilebilirlikten her $k$ için $P(q_0 \le \alpha) = P(q_k \le \alpha)$ olur; dolayısıyla şu bulunur:
$$ P(\hat p \le \alpha) = \frac{1}{B+1} E \, \#\{k : q_k \le \alpha\} \le \alpha $$
Son eşitsizlik $M = B + 1$ ile @lem:perm-count gereğince geçerlidir.
:::

::: lean prop:perm-monte-carlo-valid
:::

Bölüm 9 aynı sınırı eşitliği olmayan değiştirilebilir kopyalar için ispatladı (@prop:boot-test-level). Burada eşitliklere izin verilir ve kopyalar verinin permütasyonlarından gelir. Otobüs beklemeleri için $B = 999$ rastgele bölünüş (numpy üreteci, tohum 80) $T_b \ge 0.949$ olan 67 değer ve $\hat p = \frac{68}{1000} = 0.068$ verdi. @fig:perm-mc-pvalue içindeki resim, $B$ büyüdükçe $\hat p$'nin kesin değer olan 0.075'in yakınına nasıl yerleştiğini gösteriyor.

::: figure fig:perm-mc-pvalue {fig=p2-perm-mc-pvalue width=0.68}
Otobüs verisinin Monte Carlo p-değeri, rastgele bölünüşlerin $B$ sayısına karşı, logaritmik ölçekte; 20 000 bölünüşlük tek bir çalıştırmadan (tohum 80). Bant, kesin p-değeri 0.0746 artı eksi iki standart sapmadır, $\sqrt{p(1-p)/B}$.
:::

::: pitfall pit:perm-unequal-spread (Eşit ortalamalar değiştirilebilirlik demek değildir)
$|\bar X - \bar Y|$ için permütasyon testi, $H_0$ altında iki dağılım eşit olduğunda kesindir. Soru ortalamaların eşit olup olmadığıysa ve yayılımlar farklı olabiliyorsa değerler $H_0$ altında değiştirilebilir değildir. O zaman düzey $\alpha$'dan çok uzak olabilir; küçük grubun yayılımı daha büyük olduğunda $\alpha$'nın üstündedir. Bu soru için eşit olmayan yayılımlar için kurulmuş bir test kullanın. Bölüm 6'daki [[welch-test|Welch testi]] bunlardan biridir, Bölüm 9'daki bootstrap testi bir diğeri.
:::

::: check chk:perm-permutation
1. $x = (5, 7)$ ve $y = (1, 2)$ örneklemleri verilsin. 6 bölünüşü listeleyin ve $\bar x - \bar y$ için tek yönlü permütasyon p-değerini bulun.
2. $B = 19$ ile mümkün olan en küçük $\hat p$ nedir?
3. $B = 999$ ile bir Monte Carlo testi $\hat p = 0.04$ veriyor. $p(z)$'nin bir kestirimi olarak $\hat p$'nin standart sapmasını bulun.
:::
