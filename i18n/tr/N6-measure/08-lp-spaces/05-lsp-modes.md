---
title: Yakınsaklık türleri
source: content/N6-measure/08-lp-spaces/05-lsp-modes.md
source_hash: "153b09a9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir fonksiyon dizisi her noktada, hemen her yerde, düzgün olarak ya da $L^p$ içinde yakınsayabilir. $L^p$ içinde yakınsaklık, $|f_n - f|$ ifadesinin uzayın büyük bölümünde küçük olduğunu söyler, ama yer değiştiren küçük bir kötü kümeye izin verir. Sonraki örnek bunun ne kadar ileri gidebildiğini gösterir.

## Daktilo

$[0, 1]$ aralığını önce $2$ yarıma, sonra $4$ çeyreğe, sonra $8$ sekizde bire ve böyle devam ederek bölün. Parçaları şu sırayla dizin: $[0, \frac12], [\frac12, 1], [0, \frac14], [\frac14, \frac12], \dots$. $f_n$, $n$ numaralı parçanın gösterge fonksiyonu olsun. @fig:lsp-typewriter içindeki resim ilk parçaları gösterir.

::: figure fig:lsp-typewriter {fig=n6-lsp-typewriter width=0.85}
Daktilo dizisi: $[0, 1]$ aralığının yarımlarının, dörtte birlerinin ve sekizde birlerinin parçalarının $f_1, \dots, f_{14}$ gösterge fonksiyonları, her $n$ için bir satır. Parçalar $[0, 1]$ üzerinde tekrar tekrar gezinir ve kısalır. $x = 0.3$ noktası (kesik çizgi) her gezinmede bir parçanın içindedir.
:::

$n$ numaralı parçanın uzunluğu $2^{-k}$'dir, burada $2^k \le n + 1 < 2^{k+1}$. Bu yüzden her $p < \infty$ için $\lVert f_n \rVert_p = 2^{-k/p} \to 0$ olur. Ama her $x \in [0, 1]$ her gezinmede bir parçanın içindedir ve ikinci gezinmeden başlayarak her gezinmede $x$'i içermeyen bir parça da vardır. Bu yüzden $f_n(x) = 1$ ve $f_n(x) = 0$ durumlarının her biri sonsuz çoklukta $n$ için olur ve $f_n(x)$ hiçbir $x$ için yakınsamaz. Gezinmelerin $[0, 2^{-k}]$ ilk parçaları, @thm:lsp-riesz-fischer içinde söylendiği gibi, her $x \ne 0$ noktasında $0$'a yakınsayan bir alt dizi verir.

## Ölçüde yakınsaklık

Daktilo dizisinin, $L^p$ içinde yakınsaklıktan daha zayıf bir özelliği vardır: $f_n$'nin $0$'dan uzak olduğu kümenin ölçüsü küçüktür.

::: definition def:lsp-in-measure (Ölçüde yakınsaklık)
$f_n$ ve $f$, hemen her yerde sonlu fonksiyonlar olsun. Her $\varepsilon > 0$ için şu koşul sağlanıyorsa $(f_n)$ dizisi $f$'ye **ölçüde yakınsar** (converges in measure):
$$ \mu \{ |f_n - f| > \varepsilon \} \to 0 \quad (n \to \infty) . $$
:::

::: proposition prop:lsp-modes (Yakınsaklık türleri)
$f_n$ ve $f$, hemen her yerde sonlu fonksiyonlar olsun.

1. Bir $1 \le p < \infty$ için $\lVert f_n - f \rVert_p \to 0$ ise $(f_n)$ dizisi $f$'ye ölçüde yakınsar.
2. $\mu(X) < \infty$ ise ve hemen her yerde $f_n \to f$ ise $(f_n)$ dizisi $f$'ye ölçüde yakınsar.
3. Hemen her yerde $f_n \to f$ ise ve $p < \infty$ olmak üzere bütün $n$ için aynı bir $g \in L^p$ ile $|f_n| \le g$ ise $\lVert f_n - f \rVert_p \to 0$ olur.
:::

::: proof
1. $|f_n - f|^p$ ifadesine uygulanan Markov eşitsizliği gereğince $\mu\{|f_n - f| > \varepsilon\} \le \varepsilon^{-p} \lVert f_n - f \rVert_p^p \to 0$ olur.
2. $\varepsilon > 0$ sabitleyin. $f_n \to f$ olan yerlerde $\{|f_n - f| > \varepsilon\}$ kümesinin gösterge fonksiyonu büyük $n$ için $0$'dır. Bu yüzden bu gösterge fonksiyonları hemen her yerde $0$'a gider ve en çok $1$'dir. @cor:mct-bounded gereğince bunların integralleri $0$'a gider.
3. O zaman hemen her yerde $|f| \le g$ ve $|f_n - f|^p \le 2^p g^p$ olur. Baskın yakınsaklık teoremini uygulayın.
:::

Madde 2'nin karşıtı geçersizdir (daktilo dizisi) ve geri kazanabileceğimiz en fazla şey bir alt dizidir.

::: proposition prop:lsp-riesz-subsequence (Riesz alt dizi teoremi)
$(f_n)$ dizisi $f$'ye ölçüde yakınsıyorsa $(f_n)$ dizisinin bir alt dizisi hemen her yerde $f$'ye yakınsar.
:::

::: proof
$A_k = \{|f_{n_k} - f| > 2^{-k}\}$ kümesi için $\mu(A_k) < 2^{-k}$ olacak biçimde $n_1 < n_2 < \cdots$ seçin. $\sum_k \mu(A_k) < \infty$ olduğundan, Borel ve Cantelli lemması (@prop:mct-borel-cantelli) hemen her $x$'in yalnızca sonlu çoklukta $A_k$ içinde olduğunu söyler. $f$'nin de sonlu olduğu böyle bir $x$ için, yeterince büyük her $k$ için $|f_{n_k}(x) - f(x)| \le 2^{-k}$ olur.
:::

## Yakınsaklık türlerinin şeması

@fig:lsp-modes içindeki resim gerektirmeleri bir araya getirir. Düzgün yakınsaklık her noktada yakınsaklığı verir. $\mu(X) < \infty$ ise $L^p$ içinde yakınsaklığı da verir, çünkü $\lVert f_n - f \rVert_p \le \mu(X)^{1/p} \sup |f_n - f|$ olur. Bölüm 6'daki, kütlesini yitiren üç dizi öteki okların bulunmadığını gösterir. $n \mathbf{1}_{(0, 1/n)}$ iğneleri hemen her yerde ve ölçüde $0$'a yakınsar, ama $\lVert f_n \rVert_1 = 1$'dir. $\frac1n \mathbf{1}_{[0, n]}$ platoları düzgün olarak $0$'a yakınsar, ama $\lVert f_n \rVert_1 = 1$'dir. $\mathbb{R}$ üzerindeki $\mathbf{1}_{[n, n + 1]}$ tümsekleri her noktada $0$'a yakınsar, ama $m\{f_n > \frac12\} = 1$ olduğundan ölçüde yakınsamaz. Daktilo dizisi $L^p$ içinde ve ölçüde yakınsar, ama hiçbir noktada yakınsamaz.

::: figure fig:lsp-modes {fig=n6-lsp-modes width=0.95}
Yakınsaklık türleri. Düz ok, koşuluyla birlikte bir gerektirmedir. Çarpı konmuş her ok yanlıştır ve etiketi bir karşı örneği adlandırır: $n \mathbf{1}_{(0, 1/n)}$ iğneleri, $\frac1n \mathbf{1}_{[0, n]}$ platoları, $\mathbb{R}$ üzerindeki $\mathbf{1}_{[n, n + 1]}$ tümsekleri ve daktilo dizisi.
:::

::: check chk:lsp-modes
1. $[0, 1]$ üzerinde $f_n = \mathbf{1}_{[0, 1/n]}$ olsun. $f_n \to 0$ hemen her yerde, ölçüde, $L^1$ içinde, $L^\infty$ içinde yakınsar mı?
2. $0 < \varepsilon < n$ için $m\{n \mathbf{1}_{(0, 1/n)} > \varepsilon\}$ değerini bulun.
3. $\mathbb{R}$ üzerindeki $\mathbf{1}_{[n, n + 1]}$ tümsekleri için @prop:lsp-modes içindeki 2. maddenin hangi varsayımı bozulur?
:::
