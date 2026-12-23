---
title: "Bir tam taban bulmak"
source: content/T2-algebraic-number-theory/02-norm-trace-discriminant/06-nrmd-finding.md
source_hash: "ecba5eb3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@cor:nrmd-squarefree gereğince yalnızca, karesi diskriminantı bölen asallar indeksi bölebilir. Böyle her asal için sonlu bir test vardır. Bu kısım testi, onu çoğu zaman gereksiz kılan bir lemmayı ve iki cisim ailesinin tam tabanlarını verir.

## Bir asalda test

::: proposition prop:nrmd-test (Bir asalda test) {lean="none: the test needs the ring of integers modulo the lattice as a finite abelian group, which Mathlib does not package"}
$w_1, \dots, w_n$, $K$'nin, $K$'nin tam sayılarından oluşan bir tabanı, $\Lambda$ bunların gerdiği alt grup, $p$ de bir asal olsun. O zaman $p$ ancak ve ancak
$$ z = \frac{c_1w_1 + \dots + c_nw_n}{p} , \qquad 0 \le c_i < p , \quad c_i \in \mathbb{Z} \text{, en az biri şundan farklı: } 0 , $$ {#eq:nrmd-test}
sayılarından en az biri $K$'nin bir tam sayısı ise $[\mathcal{O}_K : \Lambda]$'yı böler.
:::

::: proof
$p$'nin sonlu $\mathcal{O}_K/\Lambda$ değişmeli grubunun mertebesini böldüğünü varsayalım. O zaman grubun mertebesi $p$ olan bir elemanı vardır. Bu, $x \notin \Lambda$ ve $px \in \Lambda$ olan bir $x \in \mathcal{O}_K$'nin sınıfıdır. $a_i \in \mathbb{Z}$ olmak üzere $px = \sum_i a_iw_i$ yazın ve $c_i$, $a_i$'nin $p$ modülündeki kalanı olsun. O zaman $z = \frac1p\sum_i c_iw_i$, $x$'ten $\Lambda$'nın bir elemanı kadar farklıdır. Demek ki $z$, $\mathcal{O}_K$'nin içindedir ve $\Lambda$'nın içinde değildir. Özel olarak $c_i$'lerin en az biri $0$'dan farklıdır.

Tersine, @eq:nrmd-test içindeki gibi bir $z$, $\mathcal{O}_K$'nin içinde olsun. $c_i/p$ koordinatlarının en az biri $\mathbb{Z}$'nin içinde değildir, dolayısıyla $z \notin \Lambda$ olur. Ama $pz \in \Lambda$'dır, dolayısıyla $z$'nin sınıfının mertebesi $p$'dir ve $p$, $\mathcal{O}_K/\Lambda$'nın mertebesini böler.
:::

Test bir $z$ bulursa kafesi genişletebiliriz. $k$, $c_k \neq 0$ olan son konum olsun. $uc_k \equiv 1 \pmod p$ olan bir $u$ seçin. $z$'yi $u$ ile çarpar ve katsayıları $p$ modülünde indirgeriz, dolayısıyla $c_k = 1$ olduğunu varsayabiliriz. O zaman şu geçerlidir:
$$ w_k = pz - c_1w_1 - \dots - c_{k-1}w_{k-1} . $$
Demek ki $\Lambda + \mathbb{Z}z$ kafesinin, $w_k$'nin yerini $z$'nin aldığı bir tabanı vardır. Bu değişikliğin matrisinin determinantı $1/p$'dir, dolayısıyla diskriminant $p^2$'ye bölünür. Bu, işi de azaltır: sıfırdan farklı son katsayısı $1$ olan $z$ sayılarını test etmek yeter ve bunlardan $1 + p + \dots + p^{n-1}$ tane vardır.

::: algorithm alg:nrmd-basis (Tam taban) {lean="none: the algorithm rests on the test at a prime, which needs the ring of integers modulo a lattice as a finite abelian group that Mathlib does not package"}
Girdi: `w` listesi olarak, $K$'nin $K = \mathbb{Q}(a)$ olan bir $a$ tam sayısının $1, a, \dots, a^{n-1}$ kuvvetleri, bunların `d` diskriminantı ve $p^2 \mid d$ olan $p$ asalları. Çıktı: $K$'nin bir tam tabanı ve $d_K$. `missing` fonksiyonu, yukarıdaki gibi $c_k = 1$ olan bir $z$ sayısını ve $k$ konumunu döndürür ya da hiçbir şey döndürmez.

```go file=examples/T2/disc/disc.go region=basis
for _, p := range primes {
    p2 := big.NewInt(p * p)
    for new(big.Int).Rem(d, p2).Sign() == 0 {
        z, k := K.missing(w, p) // z = (... + 1 w[k])/p
        if z == nil {
            break // p does not divide the index
        }
        w[k] = z
        d.Quo(d, p2)
    }
}
return w, d
```
:::

Program durur, çünkü $\lvert d\rvert$ tam sayısı her değiştirmede küçülür. Döngü bir $p$ asalından ayrıldığında bu asal, @prop:nrmd-test gereğince indeksi bölmez. Sonraki her indeks bu indeksi böler. Demek ki sonunda listedeki hiçbir asal indeksi bölmez. Listenin dışındaki bir asal da onu bölmez, çünkü ilk indeksi bölmüyordu. Demek ki indeks $1$'dir. Asalların sırasının kafes üzerinde etkisi yoktur, çünkü sonuç her zaman $\mathcal{O}_K$'dir. $z$'nin bir tam sayı olup olmadığını test etmek için program, $z$'nin karakteristik polinomunu $z, z^2, \dots, z^n$'nin izlerinden hesaplar ve katsayılarına bakar.

::: example ex:nrmd-dedekind (Dedekind'in kübik cismi)
$a$, $f(x) = x^3 - x^2 - 2x - 8$'in bir kökü olsun. $8$'in bölenleri kök değildir, dolayısıyla $f(x)$ indirgenemezdir. Bir kübik için olan formül şunu verir:
$$ \operatorname{disc} f = 4 + 32 - 32 - 1728 - 288 = -2012 = -2^2 \cdot 503 , $$
ve $503$ asaldır. Demek ki indeks $1$ ya da $2$'dir. $2$'deki testin yedi adayı vardır ve bunlardan biri $c = (a^2 + a)/2$'dir. $a^3 = a^2 + 2a + 8$'i kullanarak şunları buluruz:
$$ c \cdot 1 = \tfrac12 a + \tfrac12 a^2 , \qquad c \cdot a = 4 + a + a^2 , \qquad c \cdot a^2 = 8 + 6a + 2a^2 . $$
Bu matrisin karakteristik polinomu $x^3 - 3x^2 - 10x - 8$'dir. Demek ki $c$ bir tam sayıdır, $a$'nın indeksi $2$'dir ve $d_K = -2012/4 = -503$'tür. $1, a, c$ bir tam tabandır.

$c$'nin indeksi de $2$'dir. Bölüm 4, bu cisimde her indeksin çift sayı olduğunu, dolayısıyla hiçbir $\mathbb{Z}[b]$ halkasının $\mathcal{O}_K$'ye eşit olmadığını ispatlar.
:::

## Eisenstein polinomları

Büyük bir asal için test uzundur, ama bir sonraki lemma birçok durumu hesapsız çözer.

::: lemma lem:nrmd-eisenstein (Eisenstein ve indeks)
$a$, $p$ asalında bir [[eisenstein-criterion|Eisenstein polinomu]] olan, tam sayı katsayılı monik bir $f(x)$ polinomunun bir kökü ve $K = \mathbb{Q}(a)$ olsun. O zaman $p$, $[\mathcal{O}_K : \mathbb{Z}[a]]$'yı bölmez.
:::

::: proof
$n$, $f(x)$'in derecesi olsun. $f(x)$ indirgenemezdir (A4, @thm:irrt-eisenstein), dolayısıyla $n = [K : \mathbb{Q}]$ olur. $p$'nin indeksi böldüğünü varsayalım. @prop:nrmd-test gereğince $K$'nin, $0 \le c_i < p$ olan ve $c_i$'lerin en az biri $0$'dan farklı olan şu biçimde bir tam sayısı vardır:
$$ z = \frac{c_0 + c_1a + \dots + c_{n-1}a^{n-1}}{p} $$
$j$, $c_j \neq 0$ olan en küçük indis olsun ve $z$'yi $a^{n-1-j}$ ile çarpın:
$$ z a^{n-1-j} = \frac{c_ja^{n-1}}{p} + \frac{a^n}{p}\bigl(c_{j+1} + c_{j+2}a + \dots + c_{n-1}a^{n-2-j}\bigr) . $$
$p$, $f(x)$'in ilki dışındaki bütün katsayılarını böldüğünden $f(a) = 0$ denklemi $a^n/p \in \mathbb{Z}[a]$ verir. Demek ki $y = c_ja^{n-1}/p$, $\mathcal{O}_K$'nin içindedir ve normu bir tam sayıdır. Ama $\operatorname{N}(a)$, işaret farkıyla $f(0)$'dır ve $p$, $f(0)$'ı tam bir kez böler. Demek ki
$$ \operatorname{N}(y) = \frac{c_j^n \operatorname{N}(a)^{n-1}}{p^n} $$
sayısının payında $p^{n-1}$, paydasında $p^n$ vardır ve $p$, $c_j$'yi bölmez. Bu bir tam sayı değildir, çelişki.
:::

::: lean lem:nrmd-eisenstein
:::

Lemma çoğu zaman bir kaydırmadan sonra kullanılır. Her $c$ tam sayısı için $\mathbb{Z}[a] = \mathbb{Z}[a - c]$'dir ve $a - c$, $f(x + c)$'nin bir köküdür.

::: example ex:nrmd-cube-root-10 (10'un küpkökünün cismi, tamamlanmış)
$\theta = \sqrt[3]{10}$ olsun. $x^3 - 10$ polinomu $2$'de ve $5$'te bir Eisenstein polinomudur, dolayısıyla $2$ ve $5$, $\theta$'nın indeksini bölmez. Diskriminant $-2700 = -2^2 \cdot 3^3 \cdot 5^2$'dir, dolayısıyla indeks $1$ ya da $3$'tür. $b = (1 + \theta + \theta^2)/3$ tam sayısı onun $3$ olduğunu gösterir. Bu yüzden $d_K = -2700/9 = -300$'dür ve $b$, $\theta^2$'nin yerini aldığından $1, \theta, b$ bir tam tabandır.

$\theta = \sqrt[3]{2}$ için diskriminant $-108 = -2^2 \cdot 3^3$'tür. $x^3 - 2$ polinomu $2$'de bir Eisenstein polinomudur. $(x + 2)^3 - 2 = x^3 + 6x^2 + 12x + 6$ kaydırması $3$'te bir Eisenstein polinomudur. Demek ki $\mathcal{O}_K = \mathbb{Z}[\sqrt[3]{2}]$ ve $d_K = -108$'dir. Bu, @sec:nrmd-opening kısmındaki aramanın vermediği nedendir.
:::

::: example ex:nrmd-cyclotomic (p-inci birim köklerin cismi)
$p$ tek sayı olan bir asal, $\zeta = \zeta_p$ ve $K = \mathbb{Q}(\zeta)$ olsun; $K$'nin derecesi $p - 1$'dir. $\zeta$'nın minimal polinomu $\Phi_p(x) = x^{p-1} + \dots + x + 1$'dir ve $\Phi_p(x + 1)$, $p$'de bir Eisenstein polinomudur (A4, @prop:irrt-cyclotomic-prime, ispatı gereğince). Demek ki $p$, $\zeta$'nın indeksini bölmez.

Diskriminantı @prop:nrmd-power-basis ile hesaplarız. $(x - 1)\Phi_p(x) = x^p - 1$'in $\zeta$'daki türevi $(\zeta - 1)\Phi_p'(\zeta) = p\zeta^{p-1}$'dir. @eq:nrmd-norm-linear gereğince $\operatorname{N}(1 - \zeta) = \Phi_p(1) = p$ ve $\operatorname{N}(\zeta) = \Phi_p(0) = 1$ olur. $p - 1$ derecesi çift sayıdır, dolayısıyla $\operatorname{N}(\zeta - 1) = p$ de geçerlidir. Bu yüzden $\operatorname{N}(\Phi_p'(\zeta)) = p^{p-1}/p = p^{p-2}$ olur. $p - 2$ tek sayı olduğundan işaret $(-1)^{(p-1)(p-2)/2} = (-1)^{(p-1)/2}$'dir. Demek ki şu geçerlidir:
$$ \operatorname{disc}\mathbb{Z}[\zeta_p] = (-1)^{(p-1)/2}\, p^{p-2} . $$ {#eq:nrmd-cyclotomic}
Bu sayıyı başka hiçbir asal bölmez. Demek ki indeks $1$'dir, *$\mathbb{Q}(\zeta_p)$'nin tam sayılar halkası $\mathbb{Z}[\zeta_p]$'dir* ve @eq:nrmd-cyclotomic cismin diskriminantıdır. $p = 3$, $5$ ve $7$ için bu $-3$, $125$ ve $-7^5 = -16\,807$'dir. Bölüm 9 aynısını bütün $\mathbb{Q}(\zeta_n)$'ler için ispatlar.
:::

## Saf kübik cisimler

Bir **saf kübik cisim** (pure cubic field), küp olmayan bir $m$ tam sayısıyla bir $\mathbb{Q}(\sqrt[3]{m})$ cismidir. $m$'nin küp çarpanları ve işareti cismi değiştirmez, dolayısıyla $m > 1$ küpsüz olsun. O zaman, aralarında asal, karesiz, pozitif $h$ ve $k$ tam sayılarıyla $m = hk^2$ olur: $k$'nin asalları, $m$'yi iki kez bölen asallardır. $\theta = \sqrt[3]{m}$ ve $\theta' = \theta^2/k$ olsun. O zaman $\theta'^3 = h^2k$'dir, dolayısıyla $\theta'$ de cismin bir tam sayısıdır.

::: proposition prop:nrmd-pure-cubic (Saf kübik cisimlerin tam tabanları) {lean="none: the integral bases of pure cubic fields need case work modulo 9 and the discriminant of x cubed minus m, which Mathlib does not have"}
$m = hk^2 > 1$ yukarıdaki gibi küpsüz ve $\theta = \sqrt[3]{m}$ olmak üzere $K = \mathbb{Q}(\theta)$ olsun.

1. $m \not\equiv 1, 8 \pmod 9$ ise $1, \theta, \theta^2/k$ bir tam tabandır ve $d_K = -27h^2k^2$ olur.
2. $\varepsilon = 1$ ya da $\varepsilon = -1$ olmak üzere $m \equiv \varepsilon \pmod 9$ ise $1, \theta, (k + \varepsilon k\theta + \theta^2/k)/3$ bir tam tabandır ve $d_K = -3h^2k^2$ olur.
:::

@exr:nrmd-pure-cubic ispatı ister. $hk$'yi bölen asallar için sonucu lemma, $3$ için ise bir kaydırma belirler. $m = 10$ için $h = 10$, $k = 1$ ve $\varepsilon = 1$'dir; bu, yeniden $1, \theta, b$ tabanını ve $d_K = -300$'ü verir. $m = 28 = 7 \cdot 2^2$ için $\theta$'nın indeksi $6$'dır: taban $1, \theta, (4 + 4\theta + \theta^2)/6$'dır ve $d_K = -3 \cdot 14^2 = -588$'dir.

@fig:nrmd-pure-cubic içinde her durumun kendi doğrusu vardır. $m$'si karesiz olan noktalar kendi durumlarının doğrusu üzerindedir, $k > 1$ olan noktalar ise onun altındadır. $m = hk^2$ ve $m = h^2k$ için cisimler aynıdır, çünkü $\theta'$, $K$'yi üretir. Örneğin $\mathbb{Q}(\sqrt[3]{12}) = \mathbb{Q}(\sqrt[3]{18})$'dir.

::: figure fig:nrmd-pure-cubic {fig=t2-nrmd-pure-cubic width=0.88}
Küpsüz $m \le 50$ için $\mathbb{Q}(\sqrt[3]{m})$'nin diskriminantı. Yükseklik $\sqrt{\lvert d_K\rvert/3}$'tür; bu, 1. durumda $3hk$, 2. durumda $hk$'dir. İki doğru $y = 3m$ ve $y = m$'dir.
:::

Diskriminant cismi belirlemez. $\mathbb{Q}(\sqrt[3]{6})$ ve $\mathbb{Q}(\sqrt[3]{12})$ cisimlerinin her ikisi için $hk = 6$'dır ve diskriminant $-972$'dir. Bunlar izomorf değildir. $\theta = \sqrt[3]{6}$ için, küpü $12$ olan bir $r + s\theta + t\theta^2$ elemanının izi $0$'dır, dolayısıyla $r = 0$ olur. $s\theta + t\theta^2$'nin küpü $6s^3 + 36t^3 + 18st(s\theta + t\theta^2)$'dir. Demek ki $st = 0$ ve o zaman $12 = 6s^3$ ya da $12 = 36t^3$ olur. Hiçbirinin $\mathbb{Q}$ içinde çözümü yoktur.

::: check chk:nrmd-finding
1. Derecesi 4 olan bir cisim için $p = 3$'te, sıfırdan farklı son katsayı $1$ olduğunda, kaç sayı test edilmelidir?
2. Diskriminantı $81$ olan $x^3 - 3x + 1$'in bir $a$ kökü için $\mathbb{Z}[a] = \mathcal{O}_K$ olduğunu tek bir kaydırmayla gösterin.
3. $\mathbb{Q}(\sqrt[3]{17})$'nin bir tam tabanını ve diskriminantını verin.
4. Hangi küpsüz $m > 1$ sayıları için $\sqrt[3]{m}$'nin indeksi $1$'dir?
:::
