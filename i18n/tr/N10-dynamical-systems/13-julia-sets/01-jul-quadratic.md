---
title: Kuadratik aile
source: content/N10-dynamical-systems/13-julia-sets/01-jul-quadratic.md
source_hash: "5ba2169f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{R}^2$ düzlemi, uzunluk olarak $|z| = \sqrt{x^2 + y^2}$ modülüyle, $z = x + iy$ biçimindeki karmaşık sayıların $\mathbb{C}$ kümesidir. Bu kısımda bütün işi $|zw| = |z|\,|w|$ ve $|z + w| \le |z| + |w|$ kuralları görür. $z$ ile $w$ arasındaki uzaklık $|z - w|$'dir. Bu yüzden $\mathbb{C}$'nin açık ve kapalı kümeleri, kompakt kümeleri ve sürekli dönüşümleri $\mathbb{R}^2$'ninkilerle aynıdır. $0$ merkezli, yarıçapı $R$ olan kapalı diski $D_R = \{ z : |z| \le R \}$ ile yazarız.

::: definition def:jul-quadratic-family (Kuadratik aile)
$c \in \mathbb{C}$ için $f_c(z) = z^2 + c$ olsun. Bu, $\mathbb{C}$'den kendisine bir dönüşümdür. $c \in \mathbb{C}$ olmak üzere $f_c$ dönüşümleri **kuadratik aile**yi (quadratic family) oluşturur. $c$ sabit olduğunda $f_c$ yerine $f$ yazarız.
:::

$f'(z) = 2z$ türevi bir polinomdur ve gerçek polinomlarla aynı kurallarla hesaplanır. Yalnızca $0$'da sıfır olur. Bu nokta $f$'nin kritik noktasıdır ve kritik değer $f(0) = c$'dir. Her $w$ noktasının $\pm\sqrt{w - c}$ ters görüntüleri vardır. Bunlar iki noktadır, yalnızca $w = c$ için tek ters görüntü $0$'dır. Yani $f$, kritik nokta dışında ikiye birdir ve bu, $0$'ı sonraki her şeyde özel kılar.

Neden yalnızca $z^2 + c$? Koordinat kaydırılıp ölçeklendiğinde her ikinci dereceden polinom bunlardan biri gibi davranır.

::: proposition prop:jul-normal-form (Normal biçim)
$\alpha \ne 0$ olmak üzere $p(z) = \alpha z^2 + \beta z + \gamma$ olsun. $h \circ p = f_c \circ h$ eşitliğini sağlayan, $a \ne 0$ olan bir $h(z) = az + b$ afin dönüşümünün bulunduğu tek bir $c$ vardır. Bu $c = \alpha\gamma + \beta/2 - \beta^2/4$'tür ve $a = \alpha$, $b = \beta/2$'dir.
:::

::: proof
$h(p(z)) = a\alpha z^2 + a\beta z + a\gamma + b$ ve $f_c(h(z)) = a^2 z^2 + 2ab z + b^2 + c$ elde ederiz. İkisi bütün $z$ için ancak ve ancak $a\alpha = a^2$, $a\beta = 2ab$ ve $a\gamma + b = b^2 + c$ ise eşittir. $a \ne 0$ olduğundan bu, $a = \alpha$, $b = \beta/2$ ve $c = \alpha\gamma + \beta/2 - \beta^2/4$ demektir. Dolayısıyla $c$ ve $h$ tektir.
:::

$h$ dönüşümü, $p$'den $f_c$'ye bir eşlenikliktir (@def:orb-conjugacy). Yörüngeleri yörüngelere, sabit noktaları sabit noktalara, sınırlı yörüngeleri sınırlı yörüngelere götürür. $c \ne c'$ olan iki $f_c$ ve $f_{c'}$ dönüşümü hiçbir afin dönüşümle eşlenik değildir, çünkü ikisi de $p$ biçimindedir ve $c$ tektir.

## Kaçış yarıçapı

$f$'nin yörüngelerinin çoğu sonsuza ıraksar ve bunu hızla yapar. Aşağıdaki teorem, bunun kesin olması için bir noktanın ne kadar uzakta olması gerektiğini söyler.

::: theorem thm:jul-escape (Kaçış)
$R = \max(2, |c|)$ olsun.

1. $|z| > R$ ise her $n$ için $|f^n(z)| \ge (|z| - 1)^n |z|$ olur, dolayısıyla $|f^n(z)| \to \infty$ olur.
2. $z$'nin yörüngesi ancak ve ancak her $n \ge 0$ için $|f^n(z)| \le R$ ise sınırlıdır.
3. Yörüngesi sınırlı olan $z$ noktalarının kümesi $\bigcap_{n \ge 0} f^{-n}(D_R)$'dir. Bu küme kompakttır ve boş değildir, ayrıca $f^{-n}(D_R)$ kümeleri $n$ ile birlikte azalır.
:::

::: proof
1. $|z| > R$ ve $k = |z| - 1$ olsun, yani $k > 1$. $|c| \le R < |z|$ olduğundan
$$ |f(z)| \ge |z|^2 - |c| \ge |z|^2 - |z| = k\,|z| > |z| . $$
Böylece $|f(z)| > R$ ve $|f(z)| - 1 \ge k$ olur. Tümevarımla $|f^n(z)| \ge k^n |z|$ bulunur.
2. Bir $n$ için $|f^n(z)| > R$ ise madde 1 $f^n(z)$'ye uygulanır ve yörünge sınırsızdır. Her $n$ için $|f^n(z)| \le R$ ise yörünge sınırlıdır.
3. İlk iddia madde 2'nin yeniden ifadesidir. Madde 1'den, $|z| > R$ ise $|f(z)| > R$ olur, yani $f^{-1}(D_R) \subseteq D_R$. $f^{-n}$ uygulanırsa $f^{-n-1}(D_R) \subseteq f^{-n}(D_R)$ elde edilir. $f^n$ sürekli olduğundan her $f^{-n}(D_R)$ kapalıdır. Bu yüzden kesişim, @thm:heine-borel gereğince kompakt olan $D_R$'nin kapalı bir alt kümesidir. Boş değildir: $z^2 - z + c = 0$ denkleminin kökleri $f$'nin sabit noktalarıdır ve yörüngeleri sınırlıdır.
:::

$R = \max(2, |c|)$ sayısı $f_c$'nin **kaçış yarıçapı**dır (escape radius). Madde 1, bunun ötesindeki yörüngelerin kaçtığından daha fazlasını söyler. Modül her adımda en az $|z| - 1$ ile çarpılır, bu yüzden @ex:orb-squaring içindeki $z \mapsto z^2$ gibi kısa sürede bir kare kulesi gibi büyür.

::: example ex:jul-escape-i
$c = i$ olsun, yani $R = 2$. $z = 1$ noktasının yörüngesi $1$, $1 + i$, $(1 + i)^2 + i = 3i$ olur ve $|3i| > 2$'dir. Yani $2$. adımda kaçar ve madde 1'in $3i$'ye uygulanması $|f^{n+2}(1)| \ge 3 \cdot 2^n$ verir. $z = 0$ noktasının yörüngesi $0$, $i$, $-1 + i$, $-i$, $-1 + i$, $\ldots$ olur ve $D_2$'den hiç çıkmaz.
:::

## Kaçış hızı

Madde 1'deki büyüme kareye almaya yakındır ve bir limit bunu ölçer. $|z| \ge R$ için $|c/z^2| \le 1/|z| \le \frac12$ olduğundan
$$ \bigl| \log |f(z)| - 2\log |z| \bigr| = \bigl| \log |1 + c/z^2| \bigr| \le \log 2 . $$
$|f^n(z)| \ge R$ ise $2^{n+1}$'e bölün ve bunu $f^n(z)$'ye uygulayın:
$$ \bigl| 2^{-n-1} \log |f^{n+1}(z)| - 2^{-n} \log |f^n(z)| \bigr| \le 2^{-n-1} \log 2 . $$
Sağ tarafların toplamı sonludur, bu yüzden yörüngesi $D_R$'den çıkan her $z$ için
$$ G_c(z) = \lim_{n \to \infty} 2^{-n} \log |f^n(z)| $$ {#eq:jul-escape-rate}
limiti vardır ve yakınsama $|z| \ge R$ üzerinde düzgündür. Yörüngesi sınırlı olan noktalarda $G_c = 0$ alın. O zaman $G_c(f(z)) = 2G_c(z)$ olur ve $G_c > 0$ olması tam olarak sınırlı yörüngeler kümesinin dışında geçerlidir. $|z| \ge R$ için toplam $|G_c(z) - \log |z|| \le \log 2$ verir, yani uzakta $G_c$, sınırlı bir hata farkıyla $\log |z|$'dir. $\{ G_c \le t \}$ kümeleri $t \to 0$ iken sınırlı yörüngeler kümesine daralır, büyük $t$ için ise yarıçapı $e^t$ olan disklere yakındır. Bu bölümün resimleri $|f^n(z)| = 2$ eğrilerini çizer. $|c| \le 2$ olduğunda aynı sınırın $f^n(z)$'ye uygulanması bu eğriler üzerinde $0 \le G_c \le 2^{1-n} \log 2$ verir, bu yüzden $n$ büyüdükçe eğriler sınırlı yörüngeler kümesine yapışır.

## Julia kümeleri

::: definition def:jul-filled (Dolu Julia kümesi)
$f_c$'nin **dolu Julia kümesi** (filled Julia set), yörüngesi $z, f_c(z), f_c^2(z), \ldots$ sınırlı olan $z$ noktalarının $K_c$ kümesidir.
:::

::: definition def:jul-julia (Julia kümesi)
$f_c$'nin **Julia kümesi** (Julia set), $J_c = \partial K_c$ sınırıdır (@def:tsp-boundary).
:::

@thm:jul-escape gereğince $K_c$ kompakttır ve boş değildir. $K_c$ kapalı olduğundan $J_c = K_c \setminus \operatorname{int} K_c$ kümesi $K_c$ içinde yer alır. $J_c$ de boş değildir. Aksi hâlde $K_c$ kendi iç kümesine eşit olurdu ve hem açık hem kapalı olurdu. Ama $K_c$ ne boştur ne de bütün $\mathbb{C}$'dir, çünkü sınırlıdır, $\mathbb{C}$ ise bağlantılıdır (@def:tcon-connected). Bir $z$ noktası, ancak ve ancak $z$ merkezli her disk hem yörüngesi sınırlı noktaları hem de yörüngesi kaçan noktaları içeriyorsa $J_c$ içindedir. Yani $J_c$, bir yörüngenin kaderinin başlangıcındaki en küçük değişimle değiştiği yerdir.

Teorem, Julia kümesi resimlerinin çoğunun arkasındaki algoritmayı verir. Bir ızgara noktası, yörüngesi $n_{\max}$ adım boyunca $D_R$ içinde kalıyorsa $K_c$ içinde sayılır. Yani resim $f^{-n_{\max}}(D_R)$ kümesini gösterir. Bu küme $K_c$'yi içerir ve $n_{\max}$ büyüdükçe ona daralır.

::: algorithm alg:jul-escape (Kaçış zamanı)
1. girdi: bir $c$ parametresi, bir $z$ noktası ve bir $n_{\max}$ sınırı
2. $R \leftarrow \max(2, |c|)$
3. $n = 1, 2, \ldots, n_{\max}$ için: $z \leftarrow z^2 + c$; $|z| > R$ ise $n$ ve “kaçar” döndürün
4. $n_{\max}$ ve “kalır” döndürün
:::

@thm:jul-escape gereğince “kaçar” cevabı her zaman doğrudur, “kalır” cevabı ise yalnızca bir tahmindir. `julia` Go paketinin `Escape` fonksiyonu algoritmayı izler ve bir karekökten kaçınmak için $|z|^2$ ile $R^2$'yi karşılaştırır. `Grid` fonksiyonu algoritmayı bir ızgara üzerinde çalıştırır ve testleri sonraki kısımdaki çemberi ve doğru parçasını kontrol eder.

```go file=examples/N10/julia/julia.go region=escape
R2 := Radius(c) * Radius(c)
for n := 1; n <= nmax; n++ {
    z = z*z + c
    if real(z)*real(z)+imag(z)*imag(z) > R2 {
        return n, true
    }
}
return nmax, false
```

@fig:jul-escape içindeki resim, $c = -0.75 + 0.1i$ için $f^{-n}(D_2)$ bölgelerini gösterir. Kaçış zamanının her yeni adımı bir katmanı keser ve bölgeler $K_c$'ye doğru daralır.

::: figure fig:jul-escape {fig=n10-jul-escape panels=1 width=1.0}
$c = -0.75 + 0.1i$ ve $n = 0, 1, 2, 3, 5, 10, 30$ için $f^{-n}(D_2) = \{ z : |f^n(z)| \le 2 \}$ bölgeleri; $n$ büyüdükçe daha koyu, ilki $D_2$ diskidir. İç içedirler ve $K_c$ bunların kesişimidir.
:::

::: pitfall pit:jul-grid
@fig:jul-escape içindeki en koyu bölge, bağlantılı lekelerden oluşan bir zincir gibi görünür. Oysa bu $c$ için $0$'ın yörüngesi $D_2$'den $33$. adımda çıkar, yani $c$, @sec:jul-mandelbrot kısmındaki Mandelbrot kümesinin dışındadır. @thm:jul-dichotomy gereğince $K_c$ bu durumda hiç iç noktası olmayan bir Cantor kümesidir. $f^{-n}(D_2)$ bölgeleri yaklaşık $n = 33$'e kadar bağlantılı kalır, sonra bir ızgara hücresinden çok daha ince boyunlarda kopar. $f^{-n}(D_R)$ resmi, bağlantılı bir kümeyi ona yakın duran tozdan ayıramaz.
:::

::: check chk:jul-quadratic
1. $p(z) = 2z^2 + 4z + 1$ polinomunu $z^2 + c$ biçimine getirin.
2. $c = -3$ için kaçış yarıçapını bulun. İkisi de $D_R$ içinde olduğu hâlde $z = 2.5$'in kaçtığını ve $z = 2$'nin kaçmadığını gösterin.
3. $K_c$'nin $0$'a göre simetrik olduğunu, yani $-K_c = K_c$ olduğunu gösterin.
:::
