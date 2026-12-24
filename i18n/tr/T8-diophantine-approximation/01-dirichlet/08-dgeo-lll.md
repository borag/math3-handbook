---
title: LLL algoritması
source: content/T8-diophantine-approximation/01-dirichlet/08-dgeo-lll.md
source_hash: "5d65b05f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Minkowski teoremi kısa bir vektörün var olduğunu ispatlar ama o vektörü bulmaz. A. K. Lenstra, H. W. Lenstra ve Lovász'ın algoritması neredeyse o kadar kısa bir vektör bulur [@lenstralenstralovasz1982]. Bir tabanı, vektörleri neredeyse ortogonal olana kadar adım adım değiştirir.

Bu kısımda $b_1, \dots, b_n$, $\mathbb{R}^d$ uzayının doğrusal bağımsız vektörleridir ve $\Lambda = \mathbb{Z}b_1 + \dots + \mathbb{Z}b_n$ olur. $d > n$ için bu kafes yalnızca kendi germesi içinde tam ranklıdır. $|x|_2$ yerine $|x|$ yazarız ve $\lambda_1$, $\Lambda$ kafesinin sıfırdan farklı en kısa bir vektörünün uzunluğudur.

## İndirgenmiş tabanlar

Gram-Schmidt yöntemi (A1, @thm:gram-schmidt) $\hat b_i = b_i - \sum_{j<i}\mu_{ij}\hat b_j$ ortogonal vektörlerini verir; burada $\mu_{ij} = (b_i \cdot \hat b_j)/|\hat b_j|^2$ olur. $|\hat b_i|$ sayılarının çarpımı $\Lambda$ kafesinin eş hacmidir. $d > n$ için bu çarpımı tanım olarak alırız. Karesi, bütün $b_i \cdot b_j$ sayılarının matrisinin determinantıdır, bu yüzden tabana bağlı değildir.

::: definition def:dgeo-lll (LLL-indirgenmiş taban) {lean="none: Mathlib has the Gram-Schmidt process but no reduced bases of lattices"}
$b_1, \dots, b_n$ tabanı şu iki koşulu sağlıyorsa ona $\Lambda$ kafesinin bir **LLL-indirgenmiş taban**ı (LLL-reduced basis) denir:

1. $1 \leq j < i \leq n$ için $|\mu_{ij}| \leq \frac12$;
2. $2 \leq i \leq n$ için $|\hat b_i|^2 \geq \bigl(\frac34 - \mu_{i,i-1}^2\bigr)|\hat b_{i-1}|^2$.
:::

$b_{i-1}$ ile $b_i$ vektörlerinin yer değiştirmesi, $|\hat b_{i-1}|^2$ değerini $|\hat b_i|^2 + \mu_{i,i-1}^2|\hat b_{i-1}|^2$ yapar. Demek ki koşul 2, hiçbir yer değiştirmenin $|\hat b_{i-1}|^2$ sayısını kendi değerinin $\frac34$'ünden küçük yapmadığını söyler.

::: algorithm alg:dgeo-lll (LLL indirgemesi)
Girdi: bir $b_1, \dots, b_n$ tabanı. Çıktı: aynı kafesin LLL-indirgenmiş bir tabanı. $k = 2$ ile başlayın. $k \leq n$ olduğu sürece bir geçiş yapın:

1. $j = k - 1, \dots, 1$ için $b_k$ yerine $b_k - tb_j$ koyun; burada $t$, $\mu_{kj}$ sayısına en yakın bir tam sayıdır.
2. Koşul 2 $i = k$ için sağlanıyorsa $k$ yerine $k + 1$ koyun. Sağlanmıyorsa $b_{k-1}$ ile $b_k$ vektörlerinin yerini değiştirin ve $k$ yerine $\max(k - 1, 2)$ koyun.

Programda indisler $0$'dan başlar. `Gram`, $\mu_{ij}$ ve $|\hat b_i|^2$ sayılarını tam sayıların oranları olarak verir ve `lovasz` koşul 2'yi test eder.

```go file=examples/T8/lattices/lattices.go region=lll
// LLL replaces the rows of b by an LLL-reduced basis of the same lattice.
// It returns the number of exchanges and the number of passes.
func LLL(b [][]*big.Int) (swaps, passes int) {
    for k := 1; k < len(b); passes++ {
        for j := k - 1; j >= 0; j-- {
            d, l := Gram(b)
            subtract(b[k], nearest(l[k][j], d[j+1]), b[j])
        }
        if d, l := Gram(b); lovasz(d, l, k) {
            k++
            continue
        }
        b[k-1], b[k] = b[k], b[k-1]
        swaps++
        k = max(k-1, 1)
    }
    return swaps, passes
}
```
:::

::: theorem thm:dgeo-lll (LLL algoritması) {lean="none: Mathlib has no lattice reduction"}
1. $b_1, \dots, b_n$ LLL-indirgenmiş ise şu sınırlar geçerlidir:
$$ |b_1| \leq 2^{(n-1)/2}\lambda_1 , \qquad |b_1| \leq 2^{(n-1)/4}\operatorname{covol}(\Lambda)^{1/n} . $$ {#eq:dgeo-lll-bounds}
2. Girdi, $\mathbb{Z}^d$ içinde, bütün $i$'ler için $|b_i|^2 \leq B$ koşulunu sağlayan vektörler olsun; burada $B \geq 1$ olur. O zaman @alg:dgeo-lll LLL-indirgenmiş bir tabanla durur. En çok $\frac{n(n-1)}2 \cdot \frac{\log B}{\log(4/3)}$ yer değiştirme yapar. $S$ yer değiştirme ile en çok $2S + n - 1$ geçiş yapar.
:::

::: proof
1\. İki koşul gereğince $|\hat b_i|^2 \geq (\frac34 - \frac14)|\hat b_{i-1}|^2$ olur. Buradan şunu elde ederiz:
$$ |b_1|^2 = |\hat b_1|^2 \leq 2^{i-1}|\hat b_i|^2 \qquad (i = 1, \dots, n) . $$ {#eq:dgeo-lll-chain}
$x = t_1b_1 + \dots + t_kb_k$, $\Lambda$ kafesinin $t_k \neq 0$ olan bir vektörü olsun. $\hat b_k$ yönündeki bileşeni $t_k\hat b_k$ vektörüdür ve $t_k$ bir tam sayıdır. Bu yüzden $|x| \geq |\hat b_k| \geq 2^{-(n-1)/2}|b_1|$ olur. Bu, birinci sınırdır. @eq:dgeo-lll-chain eşitsizliğinin bütün $i$'ler üzerinden çarpımı $|b_1|^{2n} \leq 2^{n(n-1)/2}\operatorname{covol}(\Lambda)^2$ olur ve bu da ikincisini verir.

2\. Her adım kafesi korur ve her geçişin başında $b_1, \dots, b_{k-1}$ LLL-indirgenmiştir. Bu yüzden algoritma durursa taban indirgenmiştir.

$1 \leq i \leq n$ için $d_i$, $j, l \leq i$ olan bütün $b_j \cdot b_l$ sayılarının matrisinin determinantı olsun. Bu bir tam sayıdır ve $d_i = |\hat b_1|^2 \cdots |\hat b_i|^2 > 0$ olur. Bu yüzden $d_i \geq 1$ olur. Adım 1 hiçbir $\hat b_i$ vektörünü, dolayısıyla hiçbir $d_i$ sayısını değiştirmez. $b_{k-1}$ ile $b_k$ vektörlerinin yer değiştirmesi, $i \neq k - 1$ olan bütün $d_i$ sayılarını korur, çünkü $b_1, \dots, b_i$ vektörleri öncekiyle aynı kafesi üretir. Yer değiştirme $d_{k-1}$ sayısını, yeni $|\hat b_{k-1}|^2$ değerinin eskisine oranıyla çarpar; koşul 2 sağlanmadığı için bu oran $\frac34$'ten küçüktür. $D = d_1 \cdots d_{n-1}$ olsun. Başlangıçta $d_i \leq B^i$ olur, çünkü $|\hat b_j| \leq |b_j|$ olur. Bu yüzden $D \leq B^{n(n-1)/2}$ olur. $S$ yer değiştirmeden sonra $1 \leq D \leq (\frac34)^SB^{n(n-1)/2}$ olur ve bu, $S$ için verilen sınırdır.

Yer değiştirme içermeyen bir geçiş $k$'yi $1$ artırır, bir yer değiştirme ise $k$'yi en çok $1$ azaltır. $k$, $2$'den $n + 1$'e gittiği için en çok $S + n - 1$ geçişte yer değiştirme yoktur.
:::

::: example ex:dgeo-lll-plane (Düzlemde bir taban)
$b_1 = (11, 2)$ ve $b_2 = (15, 4)$ olsun; eş hacim $14$'tür. Birinci geçişte $\mu_{21} = \frac{173}{125}$ olur, bu yüzden $b_2$ yerine $(4, 2)$ gelir ve bir yer değiştirme yapılır. İkinci geçişte $\mu_{21} = \frac{48}{20}$ olur, bu yüzden $(11, 2)$ yerine $(3, -2)$ gelir ve bir yer değiştirme daha yapılır. Üçüncü geçişte $\mu_{21} = \frac8{13}$ olur, bu yüzden $(4, 2)$ yerine $(1, 4)$ gelir. İndirgenmiş taban $(3, -2), (1, 4)$ olur (@fig:dgeo-lll).
:::

::: figure fig:dgeo-lll {fig=t8-dgeo-lll width=0.98}
@ex:dgeo-lll-plane içindeki tabanlar: başlangıçta, iki geçişten sonra ve sonda. Paralelkenarların alanı aynıdır: $14$.
:::

## İki kullanım

::: proposition prop:dgeo-lll-denominator (LLL ile ortak bir payda) {lean="none: Mathlib has no lattice reduction"}
$\alpha \in \mathbb{R}^n$ ve $0 < \varepsilon < 1$ olsun, ayrıca $\delta = 2^{-n(n+1)/4}\varepsilon^{n+1}$ olsun. $\Lambda$, $q \in \mathbb{Z}$ ve $p \in \mathbb{Z}^n$ olmak üzere bütün $(\delta q, q\alpha - p)$ vektörlerinin kafesi olsun. $\Lambda$ kafesinin LLL-indirgenmiş bir tabanının ilk vektörü için $1 \leq |q| \leq 2^{n(n+1)/4}\varepsilon^{-n}$ ve bütün $i$'ler için $|q\alpha_i - p_i| \leq \varepsilon$ olur.
:::

::: proof
Kafesin rankı $n + 1$, eş hacmi $\delta$'dır. @eq:dgeo-lll-bounds gereğince vektörün uzunluğu en çok $2^{n/4}\delta^{1/(n+1)} = \varepsilon$ olur. Bu yüzden bütün hatalar en çok $\varepsilon$'dur ve $|q| \leq \varepsilon/\delta$ olur. $q = 0$ ise bütün $i$'ler için $|p_i| \leq \varepsilon < 1$ olur. O zaman vektör $0$'dır, bu bir çelişkidir.
:::

Dirichlet teoremi $q \leq \varepsilon^{-n}$ verir. LLL $2^{n(n+1)/4}$ çarpanını kaybeder ama arama yapmayı gerektirmez. Kesin tam sayılar elde etmek için büyük bir sayıyla çarpar ve yuvarlarız.

::: example ex:dgeo-lll-4109 (Üç karekök)
$\sqrt2, \sqrt3, \sqrt5$ sayılarının $10^7$ katlarını içeren $(1, 14142136, 17320508, 22360680)$ satırını ve $10^7e_2, 10^7e_3, 10^7e_4$ satırlarını alın. $23$ yer değiştirme ve $41$ geçişten sonra ilk vektör $-(4109, 36824, -32628, 34120)$ olur. Demek ki $q = 4109$ olur. $q\sqrt2, q\sqrt3, q\sqrt5$ sayılarına en yakın tam sayılar $5811, 7117, 9188$'dir ve hatalar $0.0036$'nın altındadır.
:::

İkinci kullanım bir tam sayı bağıntısıdır. $x_1, \dots, x_n$ gerçek sayılar olsun. $(e_i, \lfloor 10^sx_i \rceil)$ satırları $\mathbb{Z}^{n+1}$ içinde bir kafes üretir; burada $\lfloor y \rceil$, $y$'ye en yakın bir tam sayıdır. Bu kafesin bir vektörü $(a, \sum a_i\lfloor 10^sx_i \rceil)$ biçimindedir. Bu vektör kısaysa $a_1x_1 + \dots + a_nx_n$ toplamı $0$'a yakındır.

::: example ex:dgeo-lll-polynomial (Altı ondalık basamaktan bir polinom)
$x = 3.146264$, derecesi $4$ olan küçük katsayılı bir polinomun bir köküne yakın mıdır? $i = 0, \dots, 4$ için $x_i = x^i$ ve $s = 6$ alın. İndirgenmiş tabanın ilk vektörü $(1, 0, -10, 0, 1, -21)$ olur. Demek ki $x^4 - 10x^2 + 1$ yaklaşık olarak $-21 \cdot 10^{-6}$'dır. Bu bir tahmindir, bir ispat değildir. $\sqrt2 + \sqrt3 = 3.1462643\ldots$ sayısı bir köktür, çünkü karesi $5 + 2\sqrt6$'dır ve $(x^2 - 5)^2 = 24$, $x^4 - 10x^2 + 1 = 0$ denklemidir.
:::

::: pitfall pit:dgeo-lll-guess (Kısa bir vektör sayılar hakkında hiçbir şey ispatlamaz)
Algoritma her girdi için, aralarında bağıntı olmayan sayılar için de bir cevap verir. Minkowski teoremi gereğince, $x = (x_1, \dots, x_n)$ olmak üzere, büyüklüğü yaklaşık $(10^s|x|)^{1/n}$ olan bir vektör vardır. @ex:dgeo-lll-polynomial içinde bu yaklaşık $40$'tır ve bulunan vektörün uzunluğu $23.3\ldots$ olur, bu yüzden altı ondalık basamak az şey söyler. Bir bağıntı ancak vektör çok daha kısaysa inandırıcıdır ve o zaman bile bir ispat gerektirir.
:::

::: check chk:dgeo-lll
1. $(2, 0), (1, 1)$ tabanı LLL-indirgenmiş midir?
2. $n = 2$ için @thm:dgeo-lll, $|b_1|$ ile $\lambda_1$ arasında hangi çarpana izin verir?
3. Bağıntı kafesinde bir vektörün ilk $n$ koordinatı ne yapar?
:::
