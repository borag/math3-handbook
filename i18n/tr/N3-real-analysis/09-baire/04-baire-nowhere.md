---
title: Hiçbir yerde türevlenemeyen fonksiyonlar
source: content/N3-real-analysis/09-baire/04-baire-nowhere.md
source_hash: "0a6c212c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1, Takagi fonksiyonu $T$'yi testere dişi dalgalarından kurmuş ve onun hiçbir noktada türevi olmadığını ispatlamıştı (@def:fs-takagi, @thm:fs-takagi-nowhere). Bu kısım, N1'in çizdiği ama incelemediği Weierstrass fonksiyonuna döner (@fig:fs-weierstrass-function). Sonra Baire teoremiyle bu tür fonksiyonların seyrek olmadığını gösterir. Tam $C[0, 1]$ uzayında, hiçbir noktada türevi olmayan fonksiyonlar rezidüel bir küme oluşturur.

## Takagi fonksiyonu yeniden

$T$ için ispatı hatırlayın. $s(x)$, $x$'ten en yakın tam sayıya olan uzaklık olsun. Bir $x_0$ noktası ve $n \ge 1$ için $u_n = j/2^n \le x_0 < (j + 1)/2^n = v_n$ olsun. $T$'nin $[u_n, v_n]$ üzerindeki kirişinin $D_n$ eğimi, her biri $\pm 1$ olan $n$ terimin toplamıdır. Gerçekten de $k$'inci terim, $x_0$'ın $(k+1)$'inci ikili basamağı $0$ ise $+1$, $1$ ise $-1$'dir. Yani $D_n$, $x_0$'ın ilk $n$ ikili basamağı arasında $0$ olanların sayısı eksi $1$ olanların sayısıdır. Her adımda $\pm 1$ değiştiği için limiti yoktur ve @lem:fs-straddle gereğince $T$'nin $x_0$ noktasında türevi yoktur.

@fig:baire-takagi-slopes içindeki resim bunu $x_0 = \tfrac{3}{10} = 0.0100110011\ldots_2$ noktasında gösterir. Eğimler $1, 0, 1, 2, 1, 0, 1, 2, \ldots$ biçiminde ilerler ve basamakların $4$ periyoduyla tekrarlanır. Sınırlı kalırlar ama bir değere yerleşmezler.

::: figure fig:baire-takagi-slopes {fig=n3-baire-takagi-slopes width=1}
Takagi fonksiyonunun $x_0 = \tfrac{3}{10}$ noktasının iki yanına uzanan kirişleri. (a) $T$'nin $x_0$ yakınındaki grafiği ve $n = 2, 3, 4, 5$ için $[u_n, v_n]$ üzerindeki kirişler; eğimleri $0, 1, 2, 1$. (b) $n = 1, \dots, 24$ için $D_n$ eğimleri. Bunlar $x_0$'ın ikili basamaklarını izler ve $1, 2, 1, 0$ diye tekrarlanır.
:::

## Weierstrass fonksiyonu

::: definition def:baire-weierstrass-function (Weierstrass fonksiyonu)
$0 < a < 1$ ve $b > 1$ olsun. $a$ ve $b$ sabitli **Weierstrass fonksiyonu** (Weierstrass function) şudur:
$$ W(x) = \sum_{k=0}^\infty a^k \cos(b^k \pi x) , \qquad x \in \mathbb{R} . $$ {#eq:baire-weierstrass}
:::

::: lean def:baire-weierstrass-function
:::

Terimler süreklidir ve $\sum a^k < \infty$ olmak üzere $|a^k \cos(b^k \pi x)| \le a^k$ olur. Bu yüzden Weierstrass M-testi (@thm:weierstrass-m-test) gereğince seri düzgün yakınsar ve $W$ süreklidir. $ab < 1$ olduğunda, terimleri $-\pi (ab)^k \sin(b^k \pi x)$ olan türevler serisi de düzgün yakınsar ve $W$ her noktada türevlenebilirdir. İlginç durum $ab \ge 1$ durumudur. Weierstrass 1872'de, $b$ bir tek tam sayı ve $ab > 1 + \tfrac{3\pi}{2}$ olduğunda $W$'nin hiçbir noktada türevi olmadığını ispatladı [@duboisreymond1875]. Onun ispatını veriyoruz.

::: proposition prop:baire-weierstrass-function (Weierstrass fonksiyonunun türevi yoktur)
$0 < a < 1$ olsun, $b$ bir tek tam sayı olsun ve $ab > 1 + \tfrac{3\pi}{2}$ olsun. O zaman @eq:baire-weierstrass ile verilen $W$ fonksiyonu $\mathbb{R}$ üzerinde süreklidir ve hiçbir noktada sonlu türevi yoktur.
:::

::: proof
$x$ ve $m \ge 1$ sabit olsun. $\alpha_m$, $b^m x = \alpha_m + \xi_m$ ve $-\tfrac12 \le \xi_m < \tfrac12$ olacak biçimdeki tam sayı olsun. Şunları tanımlayın:
$$ y_m = \frac{\alpha_m - 1}{b^m} , \qquad z_m = \frac{\alpha_m + 1}{b^m} . $$
O zaman $x - y_m = (1 + \xi_m)/b^m$ ve $z_m - x = (1 - \xi_m)/b^m$ olur ve ikisi de $1/(2b^m)$ ile $3/(2b^m)$ arasındadır. Yani $y_m < x < z_m$ olur, ayrıca $y_m \to x$ ve $z_m \to x$.

$y_m$ noktasındaki fark bölümünü, $k < m$ olan terimlere ve $k \ge m$ olan terimlere ayırın:
$$ \frac{W(y_m) - W(x)}{y_m - x} = \sum_{k < m} a^k \frac{\cos(b^k \pi y_m) - \cos(b^k \pi x)}{y_m - x} + \sum_{k \ge m} a^k \frac{\cos(b^k \pi y_m) - \cos(b^k \pi x)}{y_m - x} = S_1 + S_2 . $$
Ortalama değer teoremi (@thm:mean-value) gereğince $|\cos(b^k \pi y) - \cos(b^k \pi x)| \le b^k \pi |y - x|$ olur. Dolayısıyla şu geçerlidir:
$$ |S_1| \le \pi \sum_{k < m} (ab)^k = \pi \frac{(ab)^m - 1}{ab - 1} < \frac{\pi (ab)^m}{ab - 1} . $$
$k \ge m$ için $b^{k-m}$ sayısı tektir. $b^k y_m = b^{k-m}(\alpha_m - 1)$ sayısı, tek ya da çift olma bakımından $\alpha_m - 1$ ile aynı olan bir tam sayıdır, bu yüzden $\cos(b^k \pi y_m) = -(-1)^{\alpha_m}$ olur. Ayrıca $b^k x = b^{k-m} \alpha_m + b^{k-m} \xi_m$ olur ve toplam formülü $\cos(b^k \pi x) = (-1)^{\alpha_m} \cos(b^{k-m} \pi \xi_m)$ verir. Buradan şu elde edilir:
$$ S_2 = (-1)^{\alpha_m} \sum_{k \ge m} a^k \, \frac{1 + \cos(b^{k-m} \pi \xi_m)}{x - y_m} . $$
Toplamın her terimi en az $0$'dır. $|\xi_m| \le \tfrac12$ için $\cos(\pi \xi_m) \ge 0$ ve $x - y_m \le 3/(2b^m)$ olduğundan $k = m$ terimi en az $a^m b^m \cdot \tfrac23$'tür. Yani $S_2$'nin işareti $(-1)^{\alpha_m}$'dir ve $|S_2| \ge \tfrac23 (ab)^m$ olur.

Aynı adımlar $z_m$ noktasında bir $S_1' + S_2'$ fark bölümü verir; burada $|S_1'| < \pi (ab)^m/(ab - 1)$ olur, $S_2'$'nin işareti $-(-1)^{\alpha_m}$'dir ve $|S_2'| \ge \tfrac23 (ab)^m$ olur. $c = \tfrac23 - \pi/(ab - 1)$ olsun. $ab > 1 + \tfrac{3\pi}{2}$ varsayımı $c > 0$ demektir. Böylece şu geçerlidir:
$$ (-1)^{\alpha_m} \frac{W(y_m) - W(x)}{y_m - x} > c \, (ab)^m , \qquad (-1)^{\alpha_m} \frac{W(z_m) - W(x)}{z_m - x} < -c \, (ab)^m . $$ {#eq:baire-weierstrass-quotients}
$W$'nin $x$ noktasında sonlu bir $L$ türevi olsaydı, iki fark bölümü de $L$'ye yakınsardı ve farkları $0$'a yakınsardı. @eq:baire-weierstrass-quotients gereğince farklarının mutlak değeri $2c (ab)^m \to \infty$ değerinden büyüktür. Yani $W$'nin $x$ noktasında sonlu türevi yoktur.
:::

$a = \tfrac12$ için koşul $b \ge 13$ gerektirir. Hardy 1916'da, $0 < a < 1$, $b > 1$ ve $ab \ge 1$ olduğu her durumda $W$'nin hiçbir noktada sonlu türevi olmadığını ispatladı [@hardy1916]. Onun ispatı daha uzundur. Bölümün açılış resmindeki $\sum 2^{-k} \cos(3^k \pi x)$ fonksiyonunu da kapsar; bu fonksiyon için $ab = \tfrac32$'dir.

## Sürekli fonksiyonların çoğunun türevi yoktur

Takagi ve Weierstrass tek tek örnekler verdi. Banach ve Mazurkiewicz 1931'de bu örneklerin tipik olduğunu gösterdi [@banach1931; @mazurkiewicz1931]: düzgün uzaklıkla tam olan $C[0, 1]$ uzayında, bir noktada türevi olan fonksiyonlar birinci kategoriden bir küme oluşturur. İspat, fark bölümlerini tek bir noktada sınırlar. $n \ge 1$ için şunu tanımlayalım:
$$ E_n = \big\{ f \in C[0, 1] : \text{öyle bir } x \in [0, 1] \text{ vardır ki } |f(t) - f(x)| \le n |t - x| \text{, şu değerlerin her biri için: } t \in [0, 1] \big\} . $$ {#eq:baire-e-n}

::: theorem thm:baire-nowhere-differentiable (Sürekli fonksiyonların çoğu hiçbir yerde türevlenemez)
Her $E_n$ kümesi $C[0, 1]$ içinde kapalıdır ve içi boştur. $[0, 1]$'in bir noktasında (uçlarda tek yanlı) sonlu türevi olan her $f \in C[0, 1]$ fonksiyonu bir $E_n$ içinde yer alır. Yani hiçbir noktada sonlu türevi olmayan fonksiyonlar $C[0, 1]$'in rezidüel bir kümesini oluşturur. Özellikle $C[0, 1]$ içinde yoğundurlar.
:::

::: proof
$E_n$ kümesi kapalıdır. $f_k \in E_n$ ve $\lVert f_k - f \rVert_\infty \to 0$ olsun, $x_k$ de $f_k$ için @eq:baire-e-n içindeki gibi bir nokta olsun. $[0, 1]$ aralığı kompakt olduğundan bir $(x_{k_j})$ alt dizisi bir $x \in [0, 1]$ noktasına yakınsar (@thm:cpt-sequential-equivalence). Her $t$ için şu geçerlidir:
$$ |f(t) - f(x)| \le 2 \lVert f - f_k \rVert_\infty + |f_k(t) - f_k(x_k)| + |f_k(x_k) - f_k(x)| \le 2 \lVert f - f_k \rVert_\infty + n |t - x_k| + n |x_k - x| . $$
Alt dizi boyunca sağ taraf $n |t - x|$ değerine yakınsar. Yani $x$ noktasıyla birlikte $f \in E_n$ olur.

$E_n$ kümesinin içi boştur. $f \in C[0, 1]$ ve $\varepsilon > 0$ olsun. $\lVert g - f \rVert_\infty < \varepsilon$ olan bir $g \notin E_n$ bulacağız. Weierstrass yaklaşım teoremi (@thm:weierstrass-approximation) gereğince $\lVert f - p \rVert_\infty < \varepsilon/2$ olan bir $p$ polinomu vardır. $M = \max_{[0, 1]} |p'|$ olsun ve $\varepsilon m > n + M$ olacak biçimde bir $m$ tam sayısı seçin. Şunları tanımlayın:
$$ \varphi(t) = \varepsilon \, s(mt) , \qquad g = p + \varphi . $$
$\varphi$ testere dişinin değerleri $[0, \varepsilon/2]$ içindedir, bu yüzden $\lVert g - f \rVert_\infty < \varepsilon$ olur. $\varphi$, her $I = [\tfrac{i}{2m}, \tfrac{i+1}{2m}]$ aralığında eğimi $\pm \varepsilon m$ olan doğrusal bir fonksiyondur. $x \in [0, 1]$ olsun, $x$'i içeren böyle bir $I$ aralığı alın ve $t$, $I$'nın $x$'e uzak olan ucu olsun; böylece $|t - x| \ge \tfrac{1}{4m} > 0$ olur. Ortalama değer teoremi gereğince $|p(t) - p(x)| \le M |t - x|$ olur, dolayısıyla şu geçerlidir:
$$ |g(t) - g(x)| \ge \varepsilon m |t - x| - M |t - x| > n |t - x| . $$
Yani hiçbir $x$ noktası $g$ için @eq:baire-e-n koşulunu sağlamaz ve $g \notin E_n$ olur. @fig:baire-sawtooth içindeki resim böyle bir $g$ gösterir.

Türevi olan bir fonksiyon bir $E_n$ içinde yer alır. $f$'nin $x$ noktasında sonlu $f'(x)$ türevi olsun. $|t - x| < \delta$ için $|f(t) - f(x)| \le (|f'(x)| + 1) |t - x|$ olacak biçimde bir $\delta > 0$ vardır. $|t - x| \ge \delta$ için $|f(t) - f(x)| \le 2 \lVert f \rVert_\infty \le (2 \lVert f \rVert_\infty / \delta) |t - x|$ olur. Yani $n \ge \max(|f'(x)| + 1, 2 \lVert f \rVert_\infty / \delta)$ olan her $n$ tam sayısı için $f \in E_n$ olur.

Her $E_n$ kapalıdır ve içi boştur, bu yüzden hiçbir yerde yoğun olmayan bir kümedir ve $\bigcup_n E_n$ birinci kategoridendir. Bir noktada türevi olan fonksiyonlar bu birleşimin bir alt kümesini, dolayısıyla birinci kategoriden bir küme oluşturur. Bu kümenin tümleyeni rezidüeldir. $C[0, 1]$ uzayı tamdır (@cor:cmpl-continuous-functions), bu yüzden @cor:baire-category gereğince bu rezidüel küme yoğundur.
:::

::: figure fig:baire-sawtooth {fig=n3-baire-sawtooth width=0.7}
@thm:baire-nowhere-differentiable ispatındaki adım; $p(t) = 0.2 + 1.2 t - t^2$ (kesikli), $\varepsilon = 0.2$ ve $m = 12$. $g = p + \varepsilon s(12 t)$ fonksiyonu, $p$'nin üstündeki $0.1$ yüksekliğindeki şeridin içinde kalır. Eğimleri, $\pm 2.4$ ile $p$'nin büyüklüğü en çok $1.2$ olan bir eğiminin toplamıdır, bu yüzden her parçanın eğiminin büyüklüğü en az $1.2$'dir.
:::

Teorem, hiçbir yerde türevlenemeyen fonksiyonların var olduğunu, bir formül vermeden ispatlar. Ayrıca her sürekli fonksiyonun böyle fonksiyonların düzgün limiti olduğunu söyler. Tipik bir sürekli fonksiyonun resmi bir polinomun grafiğine değil, $W$'nin grafiğine benzer.

## Bilgisayarla fark bölümleri

Bir program fark bölümlerinin nasıl büyüdüğünü gösterebilir. $Q_k(f, x)$, $i = 8, \dots, 16$ olmak üzere $h = \pm i/2^{k+4}$ adımları üzerinden $|f(x + h) - f(x)|/|h|$ değerlerinin en büyüğü olsun; böylece $2^{-k-1} \le |h| \le 2^{-k}$ olur. $f'(x)$ varsa $Q_k(f, x) \to |f'(x)|$ olur. Hiçbir $E_n$ içinde olmayan bir fonksiyon için $|f(t) - f(x)|/|t - x|$ bölümleri her $x$ noktasında sınırsızdır ve $Q_k$ onlardan $2^{-k}$ ölçeğinde örnek alır.

::: algorithm alg:baire-difference-quotients (En büyük fark bölümleri)
1. girdi: bir programın ikili noktalarda bir hata sınırıyla hesapladığı bir $f$ fonksiyonu, bir ikili $x$ noktası ve $k_0 \le k_1$ ölçekleri
2. $f(x)$'i bir $e_0$ hata sınırıyla hesaplayın
3. $k = k_0, \dots, k_1$ için:
4. | $Q_k = 0$ ve $E_k = 0$ olsun
5. | $i = 8, \dots, 16$ ve $h = \pm i/2^{k+4}$ için:
6. | | $f(x + h)$'yi bir $e_h$ hata sınırıyla hesaplayın
7. | | $Q_k = \max(Q_k, |f(x + h) - f(x)|/|h|)$ ve $E_k = \max(E_k, (e_0 + e_h)/|h|)$ olsun
8. $Q_k$ sayılarını $E_k$ hata sınırlarıyla birlikte ve $(k, \log_2 Q_k)$ noktalarından geçen en küçük kareler doğrusunun eğimini döndürün
:::

Program $W$'yi bir $x = J/2^M$ ikili noktasında @eq:baire-weierstrass serisinin kısmi toplamlarıyla hesaplar. Kuyruk sınırı $a^n/(1 - a)$ bir toleransın altına düşünce durur. Büyük $k$ için $\cos(b^k \pi x)$ içindeki argüman büyüktür ve kayan noktalı bir $b^k x$ çarpımı bütün basamaklarını kaybederdi. Bu yüzden program $b^k x$'i $2$ modülünde kesin olarak indirger: $b^k x - r/2^M$ bir çift tam sayı olacak biçimdeki $0 \le r < 2^{M+1}$ tam sayısı $r$'yi tutar ve her adımda $r$'yi $2^{M+1}$ modülünde $b$ ile çarpar.

```go file=examples/N3/weierstrass/weierstrass.go region=terms
n := int64(1) << (x.M + 1) // b^k x = r / 2^M modulo 2
r := mod(x.J, n)
ak := 1.0
tail = 1 / (1 - a)
for tail > tol {
    sum += ak * math.Cos(math.Pi*math.Ldexp(float64(r), -int(x.M)))
    ak *= a
    tail = ak / (1 - a)
    r = mod(r*b, n)
}
```

Takagi fonksiyonu bir ikili noktada sonlu bir toplamdır ve program onu kesin olarak hesaplar. $h$ adımları üzerindeki döngü, en büyük fark bölümüyle birlikte hata sınırını da taşır.

```go file=examples/N3/weierstrass/weierstrass.go region=quotients
for i := int64(8); i <= 16; i++ {
    h := Dyadic{i, k + 4}
    for _, y := range []Dyadic{x.Add(h), x.Add(h.Neg())} {
        fy, ey, err := f(y)
        if err != nil {
            return 0, 0, err
        }
        hf := h.Float()
        if d := math.Abs(fy-fx) / hf; d > q {
            q = d
        }
        e = max(e, (ex+ey)/hf)
    }
}
```

@fig:baire-difference-quotients içindeki resim, $\tfrac13$'e en yakın, $46$ ikili basamaklı ikili $x$ noktasında $k = 0, \dots, 40$ için sonuçları gösterir. $a = \tfrac12$ ve $b = 3$ olan $W$ için fark bölümleri $Q_4 \approx 18.9$ değerinden $Q_{40} \approx 141\,631$ değerine büyür ve $\log_2 Q_k$ değerlerinin eğimi yaklaşık $0.364$'tür. Bunu $1 - \log 2/\log 3 \approx 0.369$ değeri öngörür: $W$, $\alpha = \log 2/\log 3$ ile $|W(x + h) - W(x)| \le C |h|^{\alpha}$ eşitsizliğini sağlar (@exr:baire-holder), dolayısıyla $Q_k \le C' \, 2^{k(1 - \alpha)}$ olur. Takagi fonksiyonu için $0$ noktasında fark bölümleri $k + 1 \le Q_k \le k + 3$ eşitsizliğini sağlar. $\tfrac13$ yakınında ise, $T$'nin $\tfrac13$ noktasında türevi olmadığı hâlde, $1.8$'in altında kalırlar. $T$ en büyük değeri olan $\tfrac23$'ü orada alır, bu yüzden soldaki kirişler yükselir, sağdaki kirişler alçalır.

::: figure fig:baire-difference-quotients {fig=n3-baire-difference-quotients width=0.75}
$2^{-k}$ ölçeğindeki en büyük fark bölümü $Q_k$, $k$'ye karşı $\log_2 Q_k$ olarak. Üstte: $\tfrac13$ yakınında Weierstrass fonksiyonu $\sum 2^{-j} \cos(3^j \pi x)$ ve eğimi $1 - \log 2/\log 3$ olan kesikli doğru. Ortada: $0$ noktasında Takagi fonksiyonu; burada $Q_k$, $k$ gibi büyür. Altta: $\tfrac13$ yakınında Takagi fonksiyonu; burada $Q_k$ sınırlı kalır.
:::

::: check chk:baire-nowhere
1. $\tfrac{5}{8}$'in ilk dört ikili basamağını ve Takagi fonksiyonunun $\tfrac58$'deki $D_1, \dots, D_4$ eğimlerini bulun.
2. $a = \tfrac14$ için hangi $b$ tek tam sayıları @prop:baire-weierstrass-function önermesinin koşulunu sağlar?
3. $|x - \tfrac12|$ fonksiyonu $E_1$ içinde midir? $\sqrt{x}$ hangi $E_n$ kümelerinde yer alır?
:::
