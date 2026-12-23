---
title: Rastgele ağaçlar
source: content/D2-combinatorics/12-lagrange-inversion/06-lgi-random-trees.md
source_hash: "53cc4b6c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Bir soy ağacının büyüklüğü {#sec:lgi-random-trees-link link=P1}

Bu kısım, bölümü P1'deki [[branching-process|dallanma süreçlerine]] bağlar (@def:branching-process). Bir ailenin her üyesinin $\xi$ tane çocuğu vardır. Burada $\xi$, $p_k = \mathbb{P}(\xi = k)$ ile verilen yavru dağılımına sahiptir ve her üye için diğer bütün üyelerden bağımsızdır. P1, yavru dağılımının olasılık üreten fonksiyonu için $G$ yazar. Biz bölümün geri kalanıyla uyumlu olsun diye aynı seriyi $\phi(w) = \sum_k p_k w^k$ diye yazıyoruz. P1, ailenin tükenip tükenmediğini sordu. Burada ise tükendiğinde ailenin ne kadar büyük olduğunu soruyoruz.

Aileyi bir ağaç olarak çizin: ilk üye kök olsun ve her üyenin çocukları doğum sırasına göre dizilsin. Bu, rastgele bir düzlem ağacıdır; yavru dağılımı $(p_k)$ olan bu ağaca **Galton-Watson ağacı** (Galton-Watson tree) denir. @fig:lgi-galton-watson içindeki resim, ortalaması 1 olan Poisson dağılımlı bir örneği gösterir. Sonlu bir düzlem ağacı $t$ şu olasılıkla ortaya çıkar:
$$ \mathbb{P}(\text{ağaç şudur: } t) = \prod_{v} p_{c(v)} , $$ {#eq:lgi-gw-probability}
burada $v$, $t$'nin düğümlerini dolaşır ve $c(v)$, $v$'nin çocuk sayısıdır. Bu eşitlik, üyelerin çocuk sayıları bağımsız olduğu için geçerlidir.

::: figure fig:lgi-galton-watson {fig=d2-lgi-galton-watson width=1.0}
Ortalaması 1 olan Poisson yavru dağılımına sahip bir Galton-Watson ağacı. Ağaç, kök en üstte olacak biçimde kuşaklar hâlinde çizilmiştir. Kuşaklar sırayla iki renkle boyanmıştır ve büyüklükleri $Z_0, \dots, Z_6$ solda yazılıdır. Aile 7 kuşakta 24 üyeden oluşur ve son kuşağın üyelerinin çocuğu yoktur.
:::

Toplam soy $N = Z_0 + Z_1 + Z_2 + \dots$, ağacın düğüm sayısıdır ve $\infty$ da olabilir. Sonlu ağaçlar üzerinden toplanan olasılık üreten fonksiyonu şudur:
$$ \mathbb{E}\bigl[x^N ; N < \infty\bigr] = \sum_t \Bigl( \prod_v p_{c(v)} \Bigr) x^{\lvert t \rvert} . $$
Bu, @sec:lgi-plane-trees kısmındaki ağaçlarla ispatın, ağırlıkları $\phi_k = p_k$ alınmış $S$ serisidir. Dolayısıyla bu seri, $T = x \, \phi(T)$ denkleminin çözümü olan $T$'dir.

::: theorem thm:lgi-dwass (Dwass formülü) {lean="none: needs random walks; rests on Lagrange inversion"}
$\xi_1, \xi_2, \dots$ yavru dağılımına sahip bağımsız değişkenler olsun ve $S_n = \xi_1 + \dots + \xi_n$ olsun. Aile $k \ge 1$ üyeyle başlıyorsa $n \ge 1$ için şu eşitlik geçerlidir:
$$ \mathbb{P}(N = n) = \frac{k}{n} \, \mathbb{P}(S_n = n - k) . $$ {#eq:lgi-dwass}
:::

::: proof
$k$ ilk üyeyle aile, $k$ bağımsız ağaçtan oluşur. Bu yüzden $\mathbb{P}(N = n) = [x^n] \, T^k$ olur. @thm:lgi-lagrange-powers gereğince bu, $\frac{k}{n} [w^{n-k}] \, \phi(w)^n$ değerine eşittir. Bağımsız değişkenlerin toplamının olasılık üreten fonksiyonu, onların olasılık üreten fonksiyonlarının çarpımıdır (@thm:pgf-sum-independent). Bu nedenle $\phi(w)^n$, $S_n$'nin olasılık üreten fonksiyonudur ve $w^{n-k}$ katsayısı $\mathbb{P}(S_n = n - k)$ olur.
:::

Formülün, devir lemması ile doğrudan bir okunuşu vardır. Çocuk sayılarını önsırayla listeleyin. Bu liste, ormanın Łukasiewicz kelimesidir ve @prop:lgi-lukasiewicz gereğince, toplamı $n - k$ olan bir kelimenin $n$ döndürmesinden tam olarak $k$ tanesi bir orman kelimesidir. Bütün döndürmelerin olasılığı aynıdır, bu yüzden $k/n$ çarpanı, orman olan kelimelerin oranıdır.

::: example ex:lgi-borel (Poisson dağılımı)
$\xi$, ortalaması $\lambda$ olan Poisson dağılımına sahip olsun. O zaman $S_n$, ortalaması $n\lambda$ olan Poisson dağılımına sahiptir ve $k = 1$ için şu bulunur:
$$ \mathbb{P}(N = n) = \frac{1}{n} \, e^{-n\lambda} \frac{(n\lambda)^{n-1}}{(n - 1)!} = e^{-n\lambda} \frac{(n\lambda)^{n-1}}{n!} . $$
Bu dağılıma [Borel dağılımı]{.idx} denir. $\lambda = 1$ için değer $n^{n-1} e^{-n}/n!$ olur ve $n^{n-1}$, köklü etiketli ağaçların sayısıdır. Bu bir rastlantı değildir. @eq:lgi-gw-probability gereğince $n$ düğümlü bir düzlem ağacının olasılığı $e^{-n} \prod_v 1/c(v)!$ olur. Düğümlere $1, \dots, n$ etiketlerini düzgün rastgele bir sırayla verin ve çocukların sırasını unutun. O zaman $[n]$ üzerindeki her köklü etiketli ağacın olasılığı aynı olur.
:::

## Kritik durum

$p_1 < 1$ olsun. P1, bu durumda, ortalama $\mu$ en çok 1 olduğunda ailenin 1 olasılıkla tükendiğini ispatladı. $\mu = 1$ olan kritik durumda ağaç sonludur ama büyüklüğünün kuyruğu ağırdır. $\lambda = 1$ olan Poisson dağılımı için, Bölüm 11'deki Stirling formülü şunu verir:
$$ \mathbb{P}(N = n) = \frac{n^{n-1} e^{-n}}{n!} \sim \frac{n^{n-1} e^{-n}}{\sqrt{2\pi n} \, (n/e)^n} = \frac{1}{\sqrt{2\pi}} \, n^{-3/2} . $$
@fig:lgi-progeny içindeki resim, kesin değerleri ve bu biçimi gösterir. Aynı $n^{-3/2}$, varyansı sonlu $\sigma^2 > 0$ olan ve $d > 1$ için $d\mathbb{Z}$ kafesinde yoğunlaşmamış her kritik dağılım için ortaya çıkar. Bir yerel limit teoremi gereğince $\mathbb{P}(S_n = n - 1)$, ortalamadaki normal yoğunluğa, yani $1/(\sigma \sqrt{2\pi n})$ değerine yakındır ve @eq:lgi-dwass onu $n$'ye böler:
$$ \mathbb{P}(N = n) \sim \frac{1}{\sigma \sqrt{2\pi}} \, n^{-3/2} . $$ {#eq:lgi-critical}
$\sum_n n \cdot n^{-3/2}$ ıraksadığı için, $N$ 1 olasılıkla sonlu olsa da $\mathbb{E}[N]$ ortalaması sonsuzdur. Bu, P1'deki her kuşak için $\mathbb{E}[Z_n] = 1$ olmasıyla uyumludur.

::: figure fig:lgi-progeny {fig=d2-lgi-progeny width=0.9}
Ortalaması 1 olan Poisson yavru dağılımı için toplam soyun dağılımı: $\mathbb{P}(N = n) = n^{n-1} e^{-n}/n!$ değerleri, logaritmik ölçeklerde, $n = 1, \dots, 10$ için ve 200'e kadar yaklaşık 30 büyük $n$ için gösterilmiştir. Kesikli çizgi $n^{-3/2}/\sqrt{2\pi}$ eğrisidir. Noktalar çizgiye yaklaşır ve oran $n = 1$ için $0.92$, $n = 200$ için $0.999$'un üzerindedir.
:::

## Düzgün rastgele ağaçlar

$p_k = 2^{-k-1}$ geometrik dağılımının ortalaması 1, varyansı 2'dir. @eq:lgi-gw-probability gereğince $n$ düğümlü bir düzlem ağacının olasılığı $\prod_v 2^{-c(v) - 1} = 2^{-(n-1) - n}$ olur ve bu, bütün $C_{n-1}$ ağaç için aynıdır. Dolayısıyla bu dağılımlı Galton-Watson ağacı, $N = n$ koşuluyla, $n$ düğümlü düzgün rastgele bir düzlem ağacıdır. O zaman $\mathbb{P}(N = n) = C_{n-1} \, 2^{1 - 2n} \sim n^{-3/2}/(2\sqrt\pi)$ olur ve bu, $\sigma = \sqrt2$ için @eq:lgi-critical eşitliğidir.

Devir lemması, her yavru dağılımı için $N = n$ koşuluna bağlı Galton-Watson ağacını üreten bir örnekleyici verir. Dağılıma sahip bağımsız $\xi_1, \dots, \xi_n$ değerlerini, toplamları $n - 1$ olacak koşuluyla seçin ve kelimeyi, döndürmeleri arasındaki ağaç kelimesine çevirin. Kelimenin koşullu dağılımı döndürmeyle değişmez ve her döndürme sınıfı bir ağaç içerir. Geometrik dağılım için koşullu kelime, toplamı $n - 1$ olan kelimeler arasında düzgündür ve örnekleyici @alg:lgi-random-tree algoritmasıdır.

`RandomPlaneTree` testi, sekiz düğümlü $200\,000$ rastgele ağacın yaprak sayısını kesin dağılımla karşılaştırır. Sekiz düğümlü bir düzlem ağacının yedi ayrıtı vardır, bu yüzden @def:smb-narayana gereğince $j$ yapraklı olanların sayısı $N(7, j)$ Narayana sayısıdır. Sıklıklar, $N(7, j)/C_7$ değerleriyle en çok $0.005$ farkla uyuşur.

::: check chk:lgi-random-trees-link
1. $p_0 = p_2 = \frac12$ yavru dağılımı için @eq:lgi-dwass ile $\mathbb{P}(N = n)$ değerini bulun. Çift $n$ için neden 0'dır?
2. $\lambda = 1$ olan Poisson dağılımı için $\mathbb{P}(N = 3)$ değerini bulun ve $n^{-3/2}/\sqrt{2\pi}$ ile karşılaştırın.
3. $\mu < 1$ olduğunda neden $\mathbb{E}[N] = 1/(1 - \mu)$ olur?
:::
