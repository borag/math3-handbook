---
title: "Banach limitleri"
source: content/N7-functional-analysis/04-hahn-banach/07-hahn-banach-limit.md
source_hash: "3e302729"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 4.1, limitin $c$'den $\ell^\infty$'a normu $1$ olan bir genişlemesini sordu. @thm:hahn-norming hemen bir tane verir. Banach daha fazlasını istedi: her sınırlı diziye bir limit atayan ve limitin, bütün sınırlı diziler için anlamlı olan özelliklerini koruyan bir fonksiyonel [@banach1932].

## Tanım

$S^*$, $\ell^\infty$ üzerinde sola kaydırma olsun; Bölüm 3'teki gibi $S^* (x_1, x_2, \ldots) = (x_2, x_3, \ldots)$'dir. Her $k$ için $x_k \ge 0$ ise $x \ge 0$ yazın ve $\mathbf{1} = (1, 1, \ldots)$ olsun.

::: definition def:hahn-banach-limit (Banach limiti)
$\ell^\infty$ üzerinde şu üç özelliği olan doğrusal bir $L$ fonksiyoneline **Banach limiti** (Banach limit) denir:

1. her $x \in \ell^\infty$ için $L(S^* x) = L(x)$;
2. her $x \ge 0$ için $L(x) \ge 0$;
3. $L(\mathbf{1}) = 1$.
:::

::: lean def:hahn-banach-limit
:::

Bilinen limitin $c$ üzerinde bu üç özelliği vardır. 1\. özellik, ilk terimin önemli olmadığını söyler. 2\. özellik, her $k$ için $x_k \le y_k$ iken $L(x) \le L(y)$ verir.

## Varlık

::: theorem thm:hahn-banach-limit-exists (Banach limitleri vardır)
Bir Banach limiti vardır. Her $L$ Banach limiti için şu geçerlidir:
$$ \liminf_k x_k \le L(x) \le \limsup_k x_k \qquad \text{şu dizilerin her biri için: } x \in \ell^\infty . $$
Demek ki her $x \in c$ için $L(x) = \lim_k x_k$ olur, $L$ sınırlıdır ve $\lVert L \rVert = 1$'dir.
:::

::: proof
$x \in \ell^\infty$ için $A_n x = (x_1 + \dots + x_n)/n$, ilk $n$ terimin ortalaması olsun ve şunu tanımlayın:
$$ p(x) = \limsup_n A_n x . $$
Her $|A_n x| \le \lVert x \rVert_\infty$ olduğundan $p(x)$ gerçek bir sayıdır. Her $A_n$ doğrusaldır, dolayısıyla @def:hahn-sublinear tanımından sonraki açıklamalar gereğince $p$ alt doğrusaldır. @thm:hahn-dominated teoremini $M = \{0\}$ ve $f = 0$ ile uygulayın. Teorem, $\ell^\infty$ üzerinde $L \le p$, dolayısıyla $-p(-x) \le L(x) \le p(x)$ olan doğrusal bir $L$ verir.

Üç özelliği kontrol edelim. Her $x$ için şu geçerlidir:
$$ A_n (S^* x - x) = \frac{(x_2 + \dots + x_{n+1}) - (x_1 + \dots + x_n)}{n} = \frac{x_{n+1} - x_1}{n} , $$
ve bu $0$'a yakınsar. Demek ki $p(S^* x - x) = 0$ ve $p(x - S^* x) = 0$ olur ve iki sınır birlikte $L(S^* x - x) = 0$ verir. $x \ge 0$ ise $A_n(-x) \le 0$, dolayısıyla $L(-x) \le p(-x) \le 0$ ve $L(x) \ge 0$ olur. Son olarak her $n$ için $A_n \mathbf{1} = 1$'dir, dolayısıyla $p(\mathbf{1}) = 1 = -p(-\mathbf{1})$ ve $L(\mathbf{1}) = 1$ olur.

Şimdi $L$ herhangi bir Banach limiti, $x \in \ell^\infty$ ve $s > \limsup_k x_k$ olsun. O zaman bir $N$ için, her $k > N$ iken $x_k \le s$ olur. $(S^*)^N x$ dizisinin terimleri $x_{N+1}, x_{N+2}, \ldots$'dir, dolayısıyla $s \mathbf{1} - (S^*)^N x \ge 0$ olur. 1, 2 ve 3 numaralı özellikler gereğince $L(x) = L((S^*)^N x) \le s$ olur. Demek ki $L(x) \le \limsup_k x_k$'dir. $-x$ için aynı sınır $L(x) \ge \liminf_k x_k$ verir. $x \in c$ için iki sınır da $\lim_k x_k$'ye eşittir. Bu sınırlar ayrıca $|L(x)| \le \lVert x \rVert_\infty$ verir ve $L(\mathbf{1}) = 1$'dir, dolayısıyla $\lVert L \rVert = 1$ olur.
:::

::: lean thm:hahn-banach-limit-exists
:::

$L \le p$ olduğundan, ispattaki Banach limiti için daha güçlü $\liminf_n A_n x \le L(x) \le \limsup_n A_n x$ sınırı geçerlidir. Demek ki bu limit, ortalamaları yakınsayan her diziye $\lim_n A_n x$ ortalama değerini verir. Örneğin, @fig:hahn-banach-limit içindeki resmin gösterdiği gibi, $x = (1, 0, 1, 0, \ldots)$ dizisinin ortalamaları $\frac12$'ye yakınsar, dolayısıyla $L(x) = \frac12$ olur. Gerçekte her Banach limiti bu $x$'te $\frac12$ değerini alır (@exr:hahn-banach-limit-alternating).

::: figure fig:hahn-banach-limit {fig=n7-hahn-banach-limit width=0.95}
Solda: $k \le 20$ için $x = (1, 0, 1, 0, \ldots)$ dizisi. Sağda: $n \le 40$ için ilk $n$ teriminin $A_n x$ ortalaması. Bu, çift $n$ için $\frac12$, tek $n$ için $(n + 1)/(2n)$'dir, dolayısıyla $\frac12$'ye yakınsar.
:::

Uzun pencereler üzerindeki ortalamaları tek bir sayıya düzgün biçimde yakın olan bir dizide bütün Banach limitleri çakışır. Sıradaki örnek bunu gösterir.

::: example ex:hahn-squares (Tam kareler)
$k$ bir tam kare ise $x_k = 1$, değilse $x_k = 0$ olsun. $n$'yi sabitleyin ve $y_k = (x_k + x_{k+1} + \dots + x_{k+n-1})/n$, $k$'de başlayan $n$ terimlik pencere üzerindeki ortalama olsun. O zaman $y = \frac1n \sum_{j < n} (S^*)^j x$ olur, dolayısıyla her Banach limiti için $L(y) = L(x)$'tir. Penceredeki tam karelerin karekökleri, uzunluğu $\sqrt{n}$'den küçük olan $[\sqrt{k}, \sqrt{k + n - 1}]$ aralığındadır. Demek ki pencerede en çok $1 + \sqrt{n}$ tam kare vardır ve $0 \le y_k \le (1 + \sqrt{n})/n$ olur. @thm:hahn-banach-limit-exists gereğince $0 \le L(x) = L(y) \le (1 + \sqrt{n})/n$ olur. $n \to \infty$ alarak her $L$ Banach limiti için $L(x) = 0$ elde edin.
:::

## $\ell^\infty$ uzayının duali

Bölüm 3, $\ell^\infty$'un dualinin $b \mapsto \varphi_b$ yoluyla $\ell^1$'i içerdiğini buldu ve dualin daha büyük olduğunun gösterileceği sözünü verdi.

::: corollary cor:hahn-ellinfty-dual ($\ell^\infty$ uzayının duali $\ell^1$ uzayından büyüktür)
Hiçbir Banach limiti, $b \in \ell^1$ olmak üzere $\varphi_b(x) = \sum_k b_k x_k$ biçiminde değildir. Demek ki $\ell^1$'den $(\ell^\infty)^*$ içine $b \mapsto \varphi_b$ dönüşümü örten değildir.
:::

::: proof
$L$ bir Banach limiti olsun. Her $e_k$, limiti $0$ olmak üzere $c$ içindedir, dolayısıyla @thm:hahn-banach-limit-exists gereğince $L(e_k) = 0$ olur. $L = \varphi_b$ ise her $k$ için $b_k = \varphi_b(e_k) = 0$, dolayısıyla $L = 0$ olur. $L(\mathbf{1}) = 1$ olduğundan bu yanlıştır.
:::

::: lean cor:hahn-ellinfty-dual
:::

Aynı ispat, Kısım 4.1'deki gibi, limitin $c$'den $\ell^\infty$'a her genişlemesine uygulanır. Bir Banach limiti için hiçbir formül bilinmez ve $\ell^\infty$ ayrılabilir olmadığından ispatımız Zorn lemmasını kullanır.

## Sonlu toplamsal bir yoğunluk

Bir Banach limiti, pozitif tam sayıların her alt kümesine bir büyüklük verir. $A \subseteq \{1, 2, 3, \ldots\}$ için $1_A$, $A$'nın elemanlarında $1$, başka yerlerde $0$ olan dizi ve $\mu(A) = L(1_A)$ olsun. O zaman:

- $0 \le \mu(A) \le 1$'dir ve bütün pozitif tam sayılar kümesinin $\mu$ değeri $1$'dir;
- $1_{A \cup B} = 1_A + 1_B$ olduğundan, ayrık $A$ ve $B$ için $\mu(A \cup B) = \mu(A) + \mu(B)$'dir;
- $A + 1 = \{ a + 1 : a \in A \}$ olmak üzere $S^* 1_{A + 1} = 1_A$ olduğundan $\mu(A + 1) = \mu(A)$'dır;
- her sonlu $A$ için $1_A \in c_0$ olduğundan $\mu(A) = 0$'dır;
- @ex:hahn-squares gereğince tam kareler kümesinin $\mu$ değeri $0$'dır.

@thm:hahn-banach-limit-exists teoreminin ispatındaki Banach limiti için $\mu(A)$, bu limit var olduğunda, $\lim_n |A \cap \{1, \dots, n\}|/n$ doğal yoğunluğudur. Ama $\mu$, N6'daki anlamda bir ölçü değildir. Pozitif tam sayılar, her biri için $\mu(\{ k \}) = 0$ olan sayılabilir çoklukta $\{ k \}$ kümesinin birleşimidir, oysa birleşimin $\mu$ değeri $1$'dir. Demek ki $\mu$ sonlu birleşimler için toplamsaldır, ama sayılabilir birleşimler için değildir.

::: check chk:hahn-banach-limit
1. $k$, $2$'nin bir kuvveti ise $x_k = 1$, değilse $x_k = 0$ olsun. Her $L$ Banach limiti için $L(x) = 0$ olduğunu gösterin.
2. $x \mapsto \limsup_k x_k$, $\ell^\infty$ üzerinde doğrusal mıdır? Karar vermek için @ex:hahn-squares örneğindeki diziyi kullanın.
3. $L$ bir Banach limiti ve $x \in \ell^\infty$ olsun. Her $k \ge 100$ için $x_k = y_k$ iken $L(x) = L(y)$ olduğunu gösterin.
:::
