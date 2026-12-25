---
title: x⁵ − 4x + 2 polinomu
source: content/A5-galois-theory/09-quintic/03-quin-example.md
source_hash: "34bb2185"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, $f = x^5 - 4x + 2$ polinomunun $\mathbb{Q}$ üzerindeki Galois grubunun $S_5$ olduğunu ispatlar. A3 grup teorisini verdi ve cisim teorisinden iki olguyu hazır aldı (@sec:solv-galois). İkisi de artık ispatlandı. Argümanın dört adımı vardır: indirgenemezlik, gerçek kökler, karmaşık eşlenik alma ve $S_p$'nin üreteçleri üzerine bir lemma.

## İndirgenemezlik ve gerçek kökler

$f$ polinomu 2 asalına göre bir Eisenstein polinomudur: 2 asalı $-4$ ve $2$'yi böler, baş katsayı 1'i bölmez ve 4, 2'yi bölmez. Yani $f$, $\mathbb{Q}$ üzerinde indirgenemezdir (@thm:irrt-eisenstein). Karakteristik 0'da ayrılabilirdir (@thm:sepn-char-zero), bu yüzden $\mathbb{C}$ içinde beş farklı kökü vardır.

::: proposition prop:quin-real-roots (Üç gerçek kök)
$f = x^5 - 4x + 2$ polinomunun tam üç gerçek kökü vardır ve bunlar $(-2, -1)$, $(0, 1)$ ve $(1, 2)$ aralıklarının her birinde birer tanedir.
:::

::: proof
$f(-2) = -22$, $f(-1) = 5$, $f(0) = 2$, $f(1) = -1$ ve $f(2) = 26$ değerleri üç aralığın her birinde işaret değiştirir. Ara değer teoremine göre (@thm:intermediate-value) $f$'nin bu aralıkların her birinde bir kökü vardır. $f$'nin $a < b < c < d$ biçiminde dört gerçek kökü olsaydı, Rolle teoremine göre (@thm:rolle) $f'$ türevi $(a, b)$, $(b, c)$ ve $(c, d)$ aralıklarında, üç farklı noktada sıfır olurdu. Oysa $f'(x) = 5x^4 - 4$ türevinin yalnızca iki gerçek sıfırı vardır: $\pm(4/5)^{1/4}$. Demek ki $f$'nin tam üç gerçek kökü vardır.
:::

::: lean prop:quin-real-roots
:::

Diğer iki kök gerçek değildir. $f$'nin katsayıları gerçek olduğu için $f(\bar z) = \overline{f(z)}$ olur, bu yüzden iki kök bir eşlenik çifti $z, \bar z$ oluşturur. Sayısal olarak kökler yaklaşık $-1.5185$, $0.5085$, $1.2436$ ve $-0.1168 \pm 1.4384\,i$ değerleridir (@fig:quin-x5-roots).

::: figure fig:quin-x5-roots {fig=a5-quin-x5-roots width=0.95}
$x^5 - 4x + 2$ polinomunun kökleri. Solda: grafik ekseni üç kez keser ve $\pm(4/5)^{1/4} \approx \pm 0.9457$ kritik noktaları işaretlenmiştir. Sağda: beş kök düzlemde gösterilmiş ve $\alpha_1, \dots, \alpha_5$ diye numaralanmıştır. Karmaşık eşlenik alma $\alpha_1, \alpha_2, \alpha_3$'ü sabit bırakır, $\alpha_4$ ile $\alpha_5$'in yerini değiştirir; bu $(4\ 5)$ transpozisyonudur.
:::

Gerçek kökleri türevle saymak, türev basit olduğunda işe yarar. Sturm dizileri ise rasyonel katsayılı her polinom için bu kökleri kesin olarak sayar. $p$, $\mathbb{Q}$ üzerinde katlı kökü olmayan bir polinom olsun. $p_0 = p$ ve $p_1 = p'$ alın. Kalan 0 olana kadar, $p_{k+1}$ de $p_{k-1}$'in $p_k$'ye bölümünden kalanın eksi işaretlisi olsun. $a \in \mathbb{R}$ için $V(a)$, sıfırlar atlanarak $p_0(a), p_1(a), \dots$ dizisindeki işaret değişimlerinin sayısı olsun. Sturm teoremi [@sturm1835] şunu söyler: $a < b$ ise ve ikisi de kök değilse, $p$'nin $(a, b)$ içinde tam $V(a) - V(b)$ kökü vardır. Baş katsayıların işaretleriyle bütün gerçek kökler sayılır.

::: algorithm alg:quin-sturm (Sturm dizisiyle gerçek kök sayma)
Girdi: katlı kökü olmayan $p$ ve $p$'nin kökü olmayan $a < b$.

1. $p_0 \gets p$ ve $p_1 \gets p'$
2. $p_{k-1}$'in $p_k$'ye bölümünden kalan $r$, 0 olmadığı sürece: $p_{k+1} \gets -r$ koyun
3. $V(a) - V(b)$ değerini, yani işaret değişimi sayısındaki azalmayı döndürün
:::

```go file=examples/A5/quintic/quintic.go region=sturm
seq := []Poly{p.trim(), p.Derivative()}
for {
    r := rem(seq[len(seq)-2], seq[len(seq)-1])
    if len(r) == 0 {
        break // the last entry is a gcd of p and p'
    }
    for i := range r {
        r[i].Neg(r[i]) // the next entry is minus the remainder
    }
    seq = append(seq, r)
}
```

```go file=examples/A5/quintic/quintic.go region=count
seq := Sturm(p)
return variations(signsAt(seq, a)) - variations(signsAt(seq, b))
```

$f = x^5 - 4x + 2$ için dizi kısadır. $f$'nin $5x^4 - 4$'e bölümünden kalan $-\tfrac{16}{5}x + 2$ olur, bu yüzden $p_2 = \tfrac{16}{5}x - 2$ bulunur. Kökü $x = 5/8$'dir ve $p_1(5/8) = -13259/4096$ olduğundan $p_3 = 13259/4096$ olur. $-\infty$'da işaretler $-, +, -, +$ olur ve üç değişim vardır. $+\infty$'da işaretler $+, +, +, +$ olur ve hiç değişim yoktur. Yani $f$'nin $3 - 0 = 3$ gerçek kökü vardır; @prop:quin-real-roots da bunu bulmuştu.

## Karmaşık eşlenik alma

$L \subseteq \mathbb{C}$, $f$'nin $\mathbb{Q}$ üzerindeki ve beş kök tarafından üretilen parçalanma cismi olsun.

::: proposition prop:quin-conjugation (Galois grubunda karmaşık eşlenik alma)
$f \in \mathbb{Q}[x]$ ayrılabilir olsun ve parçalanma cismi $L \subseteq \mathbb{C}$ olsun. O zaman karmaşık eşlenik alma $L$'yi örten biçimde kendisine gönderir ve $L$'ye kısıtlaması $c$, $\operatorname{Gal}(L/\mathbb{Q})$ içindedir. Köklerin bir permütasyonu olarak $c$, gerçek kökleri sabit bırakır ve gerçek olmayan her kök ile onun eşleniğinin yerini değiştirir. $f$'nin gerçek olmayan tam iki kökü varsa, $c$ bir transpozisyondur.
:::

::: proof
$z \mapsto \bar z$ eşlenik alma dönüşümü, $\mathbb{C}$'nin $\mathbb{Q}$'yu sabit bırakan bir otomorfizmasıdır. $f$'nin katsayıları rasyonel olduğu için her $\alpha$ kökü için $f(\bar\alpha) = \overline{f(\alpha)} = 0$ olur, bu yüzden eşlenik alma kökleri permüte eder. $L$ cismi köklerle üretildiğinden eşlenik alma $L$'yi $L$'nin içine gönderir. Eşlenik alma kendisinin tersidir, bu yüzden $L$'yi örten biçimde $L$'ye gönderir ve kısıtlaması $L$'nin $\mathbb{Q}$ üzerinde bir otomorfizmasıdır. Bir kök, ancak ve ancak gerçekse sabit kalır. Gerçek olmayan tam iki kök varsa $c$ onların yerini değiştirir ve geri kalanları sabit bırakır.
:::

::: lean prop:quin-conjugation
:::

## Bir devir ve bir transpozisyon

::: proposition prop:quin-cycle-transposition (Bir $p$-devir ve bir transpozisyon $S_p$'yi üretir)
$p$ bir asal olsun. Bir $p$-devir ve herhangi bir transpozisyon $S_p$'yi üretir.
:::

::: proof
$\sigma$ bir $p$-devir ve $\tau = (a\ b)$ bir transpozisyon olsun. $\sigma$'nın kuvvetleri $\{1, \dots, p\}$ üzerinde geçişli etki eder, bu yüzden $0 < k < p$ olan bir $k$ için $\sigma^k(a) = b$ olur. $p$ asal olduğundan $\sigma^k$'nin mertebesi $p$'dir, yani o da bir $p$-devirdir. $\sigma$ ile aynı devirli grubu üretir, bu yüzden $\sigma$ ve $\tau$, $\sigma^k$ ve $\tau$ ile aynı grubu üretir. Noktaları $\sigma^k = (1\ 2\ \dots\ p)$ olacak biçimde yeniden adlandırın; böylece $a = 1$ ve $b = 2$ olur. Eşleme $\sigma^{kj}(1\ 2)\sigma^{-kj} = (1 + j\ \ 2 + j)$ verir (@eq:alt-relabel). Böylece grup $(1\ 2), (2\ 3), \dots, (p - 1\ \ p)$ komşu transpozisyonlarının hepsini içerir ve bunlar $S_p$'yi üretir (@prop:alt-transpositions-generate).
:::

::: lean prop:quin-cycle-transposition
:::

Asallık koşulu önemlidir. $S_4$ içinde $(1\ 2\ 3\ 4)$ 4-devri ile $(1\ 3)$ transpozisyonu, mertebesi 8 olan dihedral grubu, yani köşeleri $1, 2, 3, 4$ olan bir karenin simetrilerini üretir (@exr:quin-s4-not-generated). @fig:quin-generate ispatı $p = 5$ için gösteriyor.

::: figure fig:quin-generate {fig=a5-quin-generate width=0.95}
$S_5$'in üretilmesi. Solda: $\sigma = (1\ 2\ 3\ 4\ 5)$ 5-devri beşgeni döndürür ve $\tau = (1\ 2)$ iki komşunun yerini değiştirir. Sağda: $j = 0, 1, 2, 3$ için $\sigma^j\tau\sigma^{-j}$ eşlenikleri $(1\ 2)$, $(2\ 3)$, $(3\ 4)$ ve $(4\ 5)$ biçimindeki dört komşu transpozisyondur ve bunlar $S_5$'i üretir.
:::

Bir bilgisayar, verilen permütasyonların ürettiği grubun mertebesini A3'teki Schreier-Sims algoritmasıyla bulur. Paket bu algoritmayı hazır sunar.

::: algorithm alg:quin-generate (Bir permütasyon grubunun mertebesi)
1. üreteçleri devir gösteriminden okuyun
2. Schreier-Sims algoritmasıyla bir sabitleyen zinciri kurun
3. zincir boyunca yörünge büyüklüklerinin çarpımını döndürün
:::

```go file=examples/A5/quintic/quintic.go region=generate
ps := make([]perm.Perm, len(gens))
for i, g := range gens {
    ps[i] = perm.MustParse(g, n)
}
return schreiersims.New(n, ps).Order() // the product of the orbit sizes
```

Bilgisayar, $(1\ 2\ 3\ 4\ 5)$ ile $S_5$'in on transpozisyonundan her birinin mertebesi 120 olan bir grup ürettiğini ve $(1\ 2\ 3\ 4)$ ile $(1\ 3)$'ün mertebesi 8 olan bir grup ürettiğini doğrular.

## Grup $S_5$'tir

::: theorem thm:quin-example (x⁵ − 4x + 2 polinomunun Galois grubu)
$f = x^5 - 4x + 2$ polinomunun $\mathbb{Q}$ üzerindeki Galois grubu, beş kök üzerinde bütün permütasyonlarla etki eden $S_5$'tir. Dolayısıyla $f$, $\mathbb{Q}$ üzerinde köklerle çözülebilir değildir.
:::

::: proof
$G = \operatorname{Gal}(L/\mathbb{Q})$, beş kökün permütasyonlarından oluşan bir grup olarak görülsün. $f$ 5. dereceden indirgenemez olduğu için 5, $\lvert G\rvert$'yi böler (@prop:ftgt-transitive). Cauchy teoremine göre (@thm:act-cauchy) $G$'nin mertebesi 5 olan bir elemanı vardır. $S_5$ içinde mertebesi 5 olan bir eleman bir 5-devirdir, çünkü devir uzunluklarının en küçük ortak katı 5'tir. @prop:quin-real-roots gereğince $f$'nin gerçek olmayan tam iki kökü vardır, bu yüzden @prop:quin-conjugation gereğince $G$ bir transpozisyon içerir. @prop:quin-cycle-transposition gereğince $G = S_5$ olur. $S_5$ çözülebilir olmadığı için (@thm:solv-sn), Galois ölçütüne göre (@thm:kumm-criterion) $f$ köklerle çözülebilir değildir.
:::

::: lean thm:quin-example
:::

Yani $[L : \mathbb{Q}] = 120$ olur. Bir kökün cismi olan $\mathbb{Q}(\alpha_1)$ 5. derecedendir ve $L$ bundan çok daha büyüktür. $L$'nin her elemanı köklerin bir polinomudur ve $\mathbb{Q}$ üzerinde $\alpha_1$'i içeren bir kök kulesi yoktur. $\alpha_1$'i içeren bir kök genişlemesi, bir Galois kök genişlemesinin içinde yer alırdı (@prop:kumm-radical-galois-closure). Bu genişleme de $f$'nin her kökünü, dolayısıyla $L$'yi içerirdi.

::: pitfall pit:quin-one-real-root (Tek bir gerçek kök yetmez)
Argüman, gerçek olmayan kök sayısının tam iki olmasını ister. $x^5 - x - 1$ polinomunun tek bir gerçek kökü ve iki eşlenik çifti vardır, bu yüzden eşlenik alma iki transpozisyonun çarpımıdır. Grubu yine de $S_5$'tir, ama ispat başka bir araç gerektirir: bir asal modülünde indirgeme (@thm:cgal-dedekind, @exr:quin-x5-x-1).
:::

::: check chk:quin-example
1. $x^5 - 6x + 3$ polinomunun $\mathbb{Q}$ üzerinde indirgenemez olduğunu gösterin.
2. $x^5 - 6x + 3$ polinomunun $-2, -1, 0, 1, 2$ noktalarındaki işaretlerini bulun. Kaç gerçek kökü vardır?
3. $S_5$ içinde mertebesi 5 olan bir eleman neden bir 5-devirdir?
:::
