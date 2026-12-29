---
title: Hesap
source: content/N23-special-functions-asymptotics-approximation/12-best-uniform-approximation/09-chba-computing.md
source_hash: "46e2a029"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Değişim yöntemi için iyi bir program

Dört seçim, değişim yöntemini hızlı ve güvenli yapar.

*Polinom.* $x$'in kuvvetlerinin katsayıları büyük $n$ için kötü bir seçimdir, çünkü o zaman doğrusal denklemler yuvarlamaya duyarlıdır. $p$'nin o anki $n + 2$ noktadaki değerlerini saklamak daha iyidir. $c_i = \prod_{j \ne i} (x_i - x_j)^{-1}$ olsun; bunlar $\mathcal{P}_n$ için @eq:chba-weights içindeki gibi ağırlıklardır. $\ell(t) = \prod_i (t - x_i)$ olsun. @prop:dual-lagrange formülü $n + 2$ noktayla $p(t) = \ell(t) \sum_i \frac{c_i \, p(x_i)}{t - x_i}$'dir. Bunu, 1 sabiti için olan aynı formüle böler ve *barisentrik formülü* elde ederiz:
$$ p(t) = \Big( \sum_{i=0}^{n+1} \frac{c_i}{t - x_i} \, p(x_i) \Big) \Big/ \Big( \sum_{i=0}^{n+1} \frac{c_i}{t - x_i} \Big) . $$ {#eq:chba-barycentric}
Ağırlıkların ortak bir çarpanı olabilir. Demek ki onları $\sum |c_i| = 1$ olacak biçimde ölçekleyebiliriz ve hiçbir şey taşmaz. Aynı ağırlıklar @eq:chba-leveled ile seviyeyi verir ve çözülecek doğrusal denklem kalmaz. Program parçasında `p.W` içinde ölçeklenmiş ağırlıklar vardır ve `p.Y`, $p$'nin noktalardaki değerlerini alır.

```go file=examples/N23/bestapprox/exchange.go region=leveled
for i := range x {
    p.Y[i] = f(x[i])
    p.Level += p.W[i] * p.Y[i]
}
for i := range x {
    if i%2 == 0 {
        p.Y[i] -= p.Level
    } else {
        p.Y[i] += p.Level
    }
}
```

`Eval` fonksiyonu @eq:chba-barycentric formülüdür. $t$ noktalardan biriyse, saklanan değeri verir.

```go file=examples/N23/bestapprox/exchange.go region=eval
num, den := 0.0, 0.0
for i, x := range p.X {
    if t == x {
        return p.Y[i]
    }
    c := p.W[i] / (t - x)
    num += c * p.Y[i]
    den += c
}
return num / den
```

*Başlangıç.* İyi ilk noktalar, $T_{n+1}$'in $\pm 1$ olduğu $n + 2$ noktanın $[a, b]$'ye taşınmış hâlidir. O zaman birinci seviye, çoğu zaman uzaklığa yakın olan @eq:chba-chebyshev-bound sınırıdır. $e^x$ ve $n = 2$ için $0.0443369$'dur, uzaklık ise $0.0450174$'tür.

*En büyük hata.* Pahalı kısım budur, çünkü yöntemin sonuna doğru $f - p$ fonksiyonunun en az $n + 2$ yerel ekstrem noktası vardır. Program, aralığın uçlarına yakın yerlerde daha çok noktası olan bir ızgaraya bakar, sonra $|f - p|$'nin her yerel maksimumunu daha ince olarak hesaplar. Maksimumların yalnızca bir bölümünü bulursa, seviye yine doğru bir alt sınırdır, ama $M$ sayısı fazla küçüktür.

*Son.* Program $M \le (1 + \tau) |h|$ ise durur. Yuvarlama $\tau$'ya bir sınır koyar: 53 ikili basamaklı aritmetikte $f(x) - p(x)$ değerlerinin hatası yaklaşık $10^{-16}$'dır. Demek ki seviyenin bağıl doğruluğu yaklaşık $10^{-16} / \operatorname{dist}(f, V)$'dir.

::: example ex:chba-many-degrees (Yine üstel fonksiyon)
$\tau = 10^{-6}$ ile program, $[-1, 1]$ üzerinde $e^x$ için aşağıdaki uzaklıkları verir.

| $n$ | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| $E_n(e^x)$ | $0.278802$ | $0.0450174$ | $0.00552837$ | $5.46668 \cdot 10^{-4}$ | $4.52055 \cdot 10^{-5}$ |

Son polinomun altı katsayısı vardır ve hata eğrisi @fig:chba-alternation içindeki eğridir.
:::

## En iyi polinom bu işe değer mi?

İyi seçilmiş $n + 1$ noktada interpolasyon, $C[-1, 1]$'den $\mathcal{P}_n$'ye giden ve $q \in \mathcal{P}_n$ için $Iq = q$ olan bir $I$ doğrusal dönüşümüdür. $\Lambda$ onun normu olsun, dolayısıyla $\lVert If \rVert \le \Lambda \lVert f \rVert$'dir. En iyi $p$ polinomu için $f - If = (f - p) - I(f - p)$'dir ve dolayısıyla
$$ \lVert f - If \rVert \le (1 + \Lambda) \, E_n(f) . $$ {#eq:chba-near-best}
$0 \le i \le n$ olan $\cos \frac{i\pi}{n}$ noktaları için $n = 10$, $20$ ve $100$ değerlerinde sırasıyla $\Lambda = 2.421$, $2.868$ ve $3.894$ hesapladık. Demek ki bu noktalarda interpolasyonun hatası, $n \le 100$ için, en iyi hatanın en çok 5 katıdır ve yineleme gerektirmez.

$|x|$ için bu noktalardaki interpolasyon hatası $n = 10$ için $0.0592200$, $n = 20$ için $0.0297870$'tir. Bu, $E_n(|x|)$'in $2.127$ ve $2.130$ katıdır. Demek ki çoğu amaç için interpolasyon ve belki biraz daha büyük bir $n$ alınır. En iyi polinom, bir fonksiyon sabit ve küçük bir dereceyle çok kez hesaplanıyorsa, örneğin bir elemanter fonksiyonlar kütüphanesinde, maliyetine değer. @prop:chba-lower-bound içindeki alt sınır her durumda yararlıdır: daha iyi bir polinomun ne kadar kazandırabileceğini söyler.

::: pitfall pit:chba-coefficients (Katsayıları yuvarlamak)
Gerçek katsayılı en iyi polinom, katsayıları 24 ya da 53 ikili basamaklı olanların en iyisi değildir. Yuvarlamadan sonra hata daha büyüktür ve alternasyon kaybolur. @ex:chba-rounded örneğinde $0.99$, $1.13$ ve $0.554$'e yuvarladıktan sonra hata $0.0450$'den $0.0461$'e çıkar. Yuvarlanmış polinomun hatasını her zaman yeniden hesaplayın.
:::

## Rasyonel fonksiyonlar

$(m, n)$ tipi için de noktalar değiştirilebilir; şimdi bunlardan $m + n + 2$ tane vardır. Ama seviye için denklemler artık doğrusal değildir ve $f$'nin bir köşesinin yakınında noktalar üstel olarak yığılır. O zaman $p$ ve $q$'nun katsayıları 53 ikili basamaklı aritmetikte işe yaramaz. Filip, Nakatsukasa, Trefethen ve Beckermann $r$'yi, $\sum \frac{\alpha_i}{x - t_i}$ ve $\sum \frac{\beta_i}{x - t_i}$ toplamlarının oranı olarak yazar ve $t_i$ noktalarını her adımda yeniden seçer [@filip2018]. 2018 tarihli makalelerinde bu, $|x|$'e $(80, 80)$ tipinden en iyi yaklaşımı, $4.39 \cdot 10^{-12}$ hatasıyla, bir masaüstü bilgisayarda 15 saniyeden kısa sürede verir.

Nakatsukasa, Sète ve Trefethen'in AAA algoritması en iyi hatadan vazgeçer [@nakatsukasasetetrefethen2018]. $f$'yi $t_i$ noktalarında interpole eden, toplamların benzer bir oranını kullanır. Her adımda hatası en büyük olan noktayı ekler ve ağırlıkları, sonlu bir örnek noktalar kümesi üzerinde en küçük karelerle bulur. Bir aralık gerektirmez: örnek noktalar gerçek doğrunun ya da karmaşık düzlemin herhangi bir kümesinde olabilir.

*27 Aralık 2026'daki durum.* Nakatsukasa ve Trefethen'in derleme makalesi [@nakatsukasatrefethen2026] iki yolu karşılaştırır. Bir aralık üzerindeki gerçek fonksiyonlar için değişim yönteminin barisentrik biçimde iyi bir uygulaması vardır: Chebfun sisteminin `minimax` komutu. AAA'dan çok daha yavaştır ve sonucu tipik olarak yaklaşık bir basamak daha doğrudur. Başka kümeler üzerindeki rasyonel fonksiyonlar için değişim yöntemi uygulanamaz. Orada AAA ile başlanabilir ve sonuç, yinelenen bir ağırlıklı en küçük kareler yöntemiyle iyileştirilebilir. Bu sık sık yakınsar, ama her zaman değil.

::: check chk:chba-computing
1. @eq:chba-barycentric içindeki bütün $c_i$'lerin aynı sayıyla çarpılabileceğini gösterin. $t \ne x_i$ için $\sum_i \frac{c_i}{t - x_i}$ neden 0 değildir?
2. $f$'nin bir interpolasyon polinomunun en büyük hatası $3 \cdot 10^{-7}$'dir ve @eq:chba-chebyshev-bound $E_n(f) \ge 1.4 \cdot 10^{-7}$ verir. Aynı dereceden en iyi polinomun hatası en çok kaç kat daha küçük olabilir?
3. Bir maksimumu kaçıran bir ızgara, programın neden fazla erken durmasına yol açabilir?
:::
