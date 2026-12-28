---
title: Aritmetiğin modeli
source: content/C3-numerical-linear-algebra/02-backward-stability/02-bks-model.md
source_hash: "88953be1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu cildin bütün hata sınırları, donanım hakkındaki tek bir varsayıma dayanır. Bu varsayım, C1'in standart modelidir (@def:flp-standard-model): bir $F$ kayan nokta sisteminin $x$ ve $y$ sayıları için ve $+$, $-$, $\times$ ile $/$ arasından seçilen bir $\operatorname{op}$ işlemi için şu geçerlidir:
$$ \operatorname{fl}(x \operatorname{op} y) = (x \operatorname{op} y)(1 + \delta) = \frac{x \operatorname{op} y}{1 + \eta} , \qquad \lvert \delta \rvert , \lvert \eta \rvert \le u , $$ {#eq:bks-model}
Bunun koşulu, sonucun taşmaması ve normal aralığın altına düşmemesidir. [[unit-roundoff|Birim yuvarlama]] $u$, A2'deki [[machine-epsilon|makine epsilonu]]nun yarısıdır (@def:nla-machine-epsilon, @def:flp-unit-roundoff). İkinci biçim çoğu zaman daha kullanışlıdır, @sec:bks-precision bunu gösterir.

## Dört biçim

Anlamlı kısmı $p$ bit olan ve normal sayılarının üsleri $e_{\min}, \dots, e_{\max}$ olan bir ikili biçimde $u = 2^{-p}$ olur. Bu biçimin en büyük sayısı $(2 - 2^{1 - p}) 2^{e_{\max}}$, en küçük pozitif normal sayısı $2^{e_{\min}}$'dir. Bunun altında, $2^{e_{\min} - p + 1}$ sabit aralığına sahip alt normal sayılar yer alır. @fig:bks-floats, $p = 3$ olan oyuncak bir biçimin bütün sayılarını çiziyor.

::: figure fig:bks-floats {fig=c3-bks-floats width=0.95}
$p = 3$, $e_{\min} = -1$ ve $e_{\max} = 2$ olan ikili biçimin negatif olmayan sayıları. 2'nin her kuvvetinden bir sonrakine kadar dört sayı vardır. Bu yüzden aralık 2'nin her kuvvetinde iki katına çıkar, bağıl aralık ise $2^{-3}$ ile $2^{-2}$ arasında kalır. En büyük sayı 7, en küçük normal sayı $0.5$'tir. $0.125$, $0.25$ ve $0.375$ alt normal sayıları 0'a kadar olan boşluğu doldurur.
:::

IEEE standardı [@ieee2019], çift, tek ve **yarım duyarlık** (half precision) olarak adlandırılan binary64, binary32 ve binary16 biçimlerini tanımlar. bfloat16 biçimi makine öğrenmesinden gelir. Tek duyarlığın 8 üs bitini korur, anlamlı kısım için yalnızca 8 bit ayırır. Aşağıdaki tablo dört biçimi sıralıyor, @fig:bks-formats ise aralıklarını karşılaştırıyor. `fpa` paketinin `TestFormats` testi, tablodaki her sayıyı $p$, $e_{\min}$ ve $e_{\max}$ değerlerinden hesaplar.

| biçim | $p$ | $e_{\min}$ | $e_{\max}$ | $u$ | en büyük sayı | en küçük normal sayı |
| --- | --- | --- | --- | --- | --- | --- |
| çift | 53 | $-1022$ | 1023 | $2^{-53} \approx 1.11 \cdot 10^{-16}$ | $1.80 \cdot 10^{308}$ | $2.23 \cdot 10^{-308}$ |
| tek | 24 | $-126$ | 127 | $2^{-24} \approx 5.96 \cdot 10^{-8}$ | $3.40 \cdot 10^{38}$ | $1.18 \cdot 10^{-38}$ |
| yarım | 11 | $-14$ | 15 | $2^{-11} \approx 4.88 \cdot 10^{-4}$ | $65\,504$ | $6.10 \cdot 10^{-5}$ |
| bfloat16 | 8 | $-126$ | 127 | $2^{-8} \approx 3.91 \cdot 10^{-3}$ | $3.39 \cdot 10^{38}$ | $1.18 \cdot 10^{-38}$ |

::: figure fig:bks-formats {fig=c3-bks-formats width=0.95}
Dört biçimin normal sayılarının aralığı, logaritmik ölçekte ve her birinin birim yuvarlamasıyla birlikte. Çift duyarlık $10^{-308}$ ile $10^{308}$ arasındadır ve resmin çok ötesine uzanır. Tek duyarlık ile bfloat16 aynı aralığa sahiptir, ama bfloat16'nın $u$ değeri tek duyarlığınkinin $2^{16}$ katıdır. Yarım duyarlığın aralığı 10'un on kuvvetinden azını kapsar.
:::

Yarım duyarlık yaklaşık 3, bfloat16 yaklaşık 2 ondalık basamak tutar. $0.1$ sayısı, yarım duyarlıkta $0.0999755859375$, bfloat16'da $0.10009765625$ olarak saklanır. Tek duyarlıkta $0.100000001490116$, çift duyarlıkta $0.1000000000000000055511$ olarak saklanır. Bu [[half-precision|yarım duyarlık]] biçimleri tek duyarlığın yarısı kadar bellek tutar ve makine öğrenmesi için üretilen birçok donanım onları kat kat daha hızlı çarpar. @sec:bks-precision bu biçimlere geri döner.

Kitabın kullandığı bilgisayarların hiçbirinin Go derleyicisinde yarım duyarlık yoktur. Bu yüzden `fpa` paketi, çift duyarlıklı bir sayıyı yazılımla herhangi bir ikili biçime yuvarlar. Biçimin normal aralığındaki bir $x$ sayısı, $q = 2^{e - p + 1}$ aralıklı iki komşusunun arasında yer alır. Burada $2^e \le \lvert x \rvert < 2^{e + 1}$ olur. Alt normal aralıkta aralık $q = 2^{e_{\min} - p + 1}$'dir. En yakına yuvarlama, $x$'e en yakın $q$ katını seçer. Eşitlik durumunda son biti 0 olan katı seçer.

::: algorithm alg:bks-half (Bir ikili biçime yuvarlama)
1. $x = 0$ ise ya da $x$ sonsuzsa, $x$'i döndürün
2. $q \leftarrow$ biçimin $x$'teki aralığı
3. $r \leftarrow q \cdot (x/q \text{ en yakın tam sayıya yuvarlanmış, eşitlikte çifte})$
4. $\lvert r \rvert >$ biçimin en büyük sayısı ise $\pm \infty$ döndürün
5. $r$'yi döndürün
:::

```go file=examples/C3/fpa/fpa.go region=round
if x == 0 || math.IsInf(x, 0) || math.IsNaN(x) {
    return x
}
q := f.spacing(x)
r := math.RoundToEven(x/q) * q // x/q and the product are exact: q is a power of 2
if math.Abs(r) > f.Max() {
    return math.Copysign(math.Inf(1), x)
}
return r
```

$q$, 2'nin bir kuvveti olduğu için 3. satırdaki bölme ve çarpım çift duyarlıkta kesindir, bu yüzden program yalnızca bir kez yuvarlar. Test, yarım duyarlığın uçlarını kontrol eder: $65\,519$, $65\,504$'e yuvarlanır. $65\,504$ ile biçimde bulunmayan bir sonraki değer $65\,536$ arasındaki orta nokta olan $65\,520$ ise $\infty$'a yuvarlanır.

## Birleşik çarpma-toplama

2010 dolaylarından beri işlemcilerin çoğunda bir **birleşik çarpma-toplama** (fused multiply-add) bulunur. Bu, $xy + z$ değerini tek bir yuvarlamayla hesaplayan bir komuttur:
$$ \operatorname{fl}(xy + z) = (xy + z)(1 + \delta) , \qquad \lvert \delta \rvert \le u . $$ {#eq:bks-fma}
Bir çarpım ile bir toplamdan daha hızlıdır ve hatası daha küçüktür. Bu bölümün sınırları $xy + z$ için iki yuvarlama sayar, bu yüzden [[fused-multiply-add|FMA]] ile de FMA olmadan da geçerlidir. Ancak modele ilişkin bir olgu geçersiz olur: FMA ile aynı ifade iki makinede farklı sonuçlar verebilir. Go belirtimi, derleyicinin $x * y + z$ ifadesini birleştirmesine izin verir. `float64(x * y)` gibi açık bir dönüşüm, çarpımın yuvarlanmasını zorunlu kılar. `fpa` paketinin programları yuvarlama hatalarını ölçtükleri yerlerde bu tür dönüşümleri kullanır. Bu yüzden testleri her makinede aynı sayıları verir.

## Yuvarlama çarpanlarının çarpımları

Yuvarlama hatalarının bir analizi, $1 + \delta_i$ çarpanlarını ve bunların terslerini biriktirir. A2 bunların çarpımını şu sınırla sınırlamıştı:
$$ \gamma_n = \frac{nu}{1 - nu} \qquad (nu < 1) $$ {#eq:bks-gamma}
(@lem:nla-gamma). Bu tür $n$ çarpanın çarpımından 1 çıkarılarak elde edilen ve $\lvert \theta_n \rvert \le \gamma_n$ olan herhangi bir sayı için $\theta_n$ yazarız. Bu gösterim, $O(\cdot)$ gibi, kesin değeri gizler: $\theta_n$ denen iki sayı eşit olmayabilir. Aşağıdaki kurallar hesabı kısaltır.

::: lemma lem:bks-gamma-rules ($\gamma_n$ için kurallar)
$i = 1, \dots, n$ için $\lvert \delta_i \rvert \le u$ ve $\rho_i = \pm 1$ olsun ve $nu < 1$ olsun. O zaman

1. $\prod_{i = 1}^{n} (1 + \delta_i)^{\rho_i} = 1 + \theta_n$ ve $\lvert \theta_n \rvert \le \gamma_n$;
2. $(1 + \theta_k)(1 + \theta_j) = 1 + \theta_{k + j}$ ve $(1 + \theta_k)/(1 + \theta_j) = 1 + \theta_{k + j}$;
3. $\gamma_k + \gamma_j + \gamma_k \gamma_j \le \gamma_{k + j}$;
4. her $j \ge 1$ tam sayısı için $j \gamma_k \le \gamma_{jk}$ ve $\gamma_k + u \le \gamma_{k + 1}$;

olur. Burada 2., 3. ve 4. maddelerde görünen bütün indisler $(\text{indis}) \cdot u < 1$ koşulunu sağlar.
:::

::: proof
1. Her çarpan $1 - u$ ile $1/(1 - u)$ arasındadır. $\rho_i = 1$ için bu, $1 - u \le 1 + \delta_i \le 1 + u \le 1/(1 - u)$ demektir. $\rho_i = -1$ için $1 - u \le 1/(1 + u) \le 1/(1 + \delta_i) \le 1/(1 - u)$ olur. Böylece çarpım $(1 - u)^n$ ile $(1 - u)^{-n}$ arasındadır. Bernoulli eşitsizliğine göre $(1 - u)^n \ge 1 - nu$ olur. Bu yüzden çarpımdan 1 çıkarınca, $-nu \ge -\gamma_n$ ile $1/(1 - nu) - 1 = \gamma_n$ arasında bir değer elde edilir.
2. İki çarpımın çarpımı ve oranı, $k + j$ tane $(1 + \delta)^{\pm 1}$ çarpanının çarpımlarıdır. Bu yüzden onlara 1. madde uygulanır.
3. $1 + \gamma_k = 1/(1 - ku)$ olduğundan sol taraf $(1 + \gamma_k)(1 + \gamma_j) - 1 = 1/((1 - ku)(1 - ju)) - 1$ olur. Şimdi $(1 - ku)(1 - ju) = 1 - (k + j)u + kju^2 \ge 1 - (k + j) u$ olduğundan sol taraf en çok $1/(1 - (k + j)u) - 1 = \gamma_{k + j}$ olur.
4. Birincisi, $j \gamma_k = jku/(1 - ku) \le jku/(1 - jku) = \gamma_{jk}$. İkincisi, $\gamma_k + u = (ku + u - ku^2)/(1 - ku) \le (k + 1)u/(1 - ku) \le (k + 1)u/(1 - (k + 1)u) = \gamma_{k + 1}$.
:::

::: lean lem:bks-gamma-rules
:::

`TestGammaRules` testi, 3. ve 4. kuralları @sec:bks-model içindeki dört biçim için ve 20'ye kadar $k$ ile $j$ için kontrol eder. @exr:bks-lean-gamma-two, 1. maddenin $n = 2$ durumunu, iki üs de $+1$ olacak şekilde Lean'de kontrol eder. Uygulamada $nu$ çok küçüktür: çift duyarlıkta $n \le 10^{13}$ için $\gamma_n \le 1.01 \, nu$ olur. O zaman $\gamma_n$, önemli olan her basamağa kadar $nu$'dur ve bu cildin sınırları “$u$ bağıl büyüklüğünde $n$ yuvarlama” diye okunur.

::: check chk:bks-model
1. $p = 4$, $e_{\min} = -2$ ve $e_{\max} = 3$ olan ikili biçimin $u$ değerini, en büyük sayısını ve en küçük pozitif normal sayısını hesaplayın.
2. $2049$, $2050$ ve $2051$ sayılarını yarım duyarlığa yuvarlayın. Hangi eşitlik durumları ortaya çıkar?
3. $(1 + \theta_2)(1 + \theta_3)/(1 + \theta_1) = 1 + \theta_6$ olduğunu gösterin ve $u = 2^{-11}$ için $\lvert \theta_6 \rvert$ değerini sınırlayın.
:::
