---
title: "Bir dizinin Koszul kompleksi"
source: content/A10-homological-algebra/05-ext-tor/06-exto-koszul.md
source_hash: "b6ca144c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir tensör çarpımından bir çözülüm

A6, $k$'nin $k[x, y]$ üzerindeki çözülümünü, rankları $1, 2, 1$ olan bir kompleksle verdi (@thm:proj-koszul). Komplekslerin tensör çarpımı onun nereden geldiğini gösterir ve aynısını $n$ değişken için verir. Bu kısımda $R$ değişmeli bir halkadır.

$x \in R$ için $K(x)$, $-1$ ve $0$ derecelerindeki $R \xrightarrow{x} R$ kompleksi olsun. $R$'de bir $x_1, \dots, x_n$ dizisi ve bir $M$ $R$-modülü için şöyle koyun:
$$ K(x_1, \dots, x_n) = K(x_1) \otimes_R \cdots \otimes_R K(x_n), \qquad H_i(x_1, \dots, x_n; M) = H_i(K(x_1, \dots, x_n) \otimes_R M) . $$ {#eq:exto-koszul}
Bu, dizinin [[koszul-complex|Koszul kompleksidir]]; sağdaki modüller ise onun, katsayıları $M$'de olan *Koszul homolojisidir*.

$e_i$, $K(x_i)$'nin $-1$ derecesindeki üreteci olsun. $S = \{i_1 < \dots < i_p\}$ için $e_S$, $i \in S$ olan $e_i$'lerin ve öteki yerlerdeki $0$ dereceli $1$ üreteçlerinin tensör çarpımı olsun. Bu elemanlar $-p$ derecesinde bir tabandır. @def:chcx-tensor-complex tanımındaki işaretler şunu verir:
$$ d(e_S) = \sum_{j=1}^p (-1)^{j-1} x_{i_j}\, e_{S \setminus \{i_j\}} . $$ {#eq:exto-koszul-d}
Demek ki $-p$ derecesindeki modül, $e_S = e_{i_1} \wedge \dots \wedge e_{i_p}$ ile $\Lambda^p(R^n)$'dir (@thm:talg-exterior-basis) ve rankı $\binom{n}{p}$ olan serbest bir modüldür (@fig:exto-koszul). $n = 2$ için, A6'daki gibi, $d(e_{12}) = x_1e_2 - x_2e_1$ elde ederiz.

::: figure fig:exto-koszul {fig=a10-exto-koszul width=0.95}
İki ve üç eleman üzerindeki Koszul kompleksi. Köşeler $S$ kümeleridir ve bir kenar $S$'nin tek bir elemanını çıkarır. Renkli kenarların işareti $-1$'dir. Her karenin renkli kenarlarının sayısı tek sayıdır, dolayısıyla $d^2 = 0$'dır.
:::

İlk ve son homoloji modülleri şunlardır:
$$ H_0(x_1, \dots, x_n; M) = M/(x_1, \dots, x_n)M, \qquad H_n(x_1, \dots, x_n; M) = \{m \in M : x_im = 0 \text{ şu değerlerin her biri için: } i\} . $$
Her $x_i$ bütün homoloji modülleri üzerinde $0$ olarak etki eder. Gerçekten de $d(e_i \wedge u) = x_iu - e_i \wedge du$'dur, dolayısıyla $e_i \wedge -$, $x_i$ ile çarpmadan $0$'a bir homotopidir.

## Düzenli diziler

Bir $x_1, \dots, x_n$ dizisi, her $i$ için $x_i$ ile çarpma $M/(x_1, \dots, x_{i-1})M$ üzerinde birebir olduğunda $M$ üzerinde *düzenlidir*. Örneğin $R = k[x_1, \dots, x_n]$'nin değişkenleri $R$ üzerinde düzenlidir, çünkü $R/(x_1, \dots, x_{i-1})$, öteki değişkenlerde bir polinom halkasıdır.

::: lemma lem:exto-koszul-step (Bir eleman daha) {lean="none: the statement uses the Koszul complex as a resolution, which Mathlib does not have"}
$C$, $R$-modüllerinin bir kompleksi ve $y \in R$ olsun. Her $i$ için şu tam dizi vardır:
$$ 0 \to H_i(C)/yH_i(C) \to H_i(K(y) \otimes_R C) \to \{h \in H_{i-1}(C) : yh = 0\} \to 0 . $$ {#eq:exto-koszul-step}
:::

::: proof
$K(y)$'nin $0$ derecesi bir alt komplekstir. Demek ki $C$, $K(y) \otimes_R C$'nin bir alt kompleksidir ve bölüm kompleksi $C[1]$'dir. $c \in C$ bir çevrim olsun ve $e$, $K(y)$'nin $-1$ derecesindeki üreteci olsun. $e \otimes c$ elemanı $c$'yi kaldırır ve $d(e \otimes c) = yc$'dir. Demek ki $H_{i-1}(C) \to H_{i-1}(C)$ bağlantı dönüşümü $y$ ile çarpmadır (@prop:lexh-delta-formula). Uzun tam dizi iddiayı verir.
:::

::: theorem thm:exto-koszul-regular (Bir düzenli dizinin Koszul kompleksi) {lean="none: the proof needs the exactness of the Koszul complex of a regular sequence, which Mathlib does not have"}
$x_1, \dots, x_n$, $M$ üzerinde düzenli olsun. O zaman $i > 0$ için $H_i(x_1, \dots, x_n; M) = 0$'dır. $M = R$ için $K(x_1, \dots, x_n)$ kompleksi, $R/(x_1, \dots, x_n)$'nin bir serbest çözülümüdür.
:::

::: proof
$n$ üzerinde tümevarım kullanırız. $n = 0$ için kompleks, $0$ derecesindeki $M$'dir. $C = K(x_1, \dots, x_{n-1}) \otimes_R M$ olsun. Çarpanların sırası, izomorfizma farkıyla, önemli değildir (@exr:chcx-swap), dolayısıyla $K(x_1, \dots, x_n) \otimes_R M \cong K(x_n) \otimes_R C$'dir. Tümevarım gereğince $i > 0$ için $H_i(C) = 0$ ve $H_0(C) = M/(x_1, \dots, x_{n-1})M$'dir. @eq:exto-koszul-step içinde $i \geq 2$ için iki dış terim de $0$'dır. $i = 1$ için sol terim $0$'dır; sağ terim ise $x_n$'nin $H_0(C)$ üzerindeki çekirdeğidir ve bu $0$'dır.
:::

Koszul kompleksi dizinin sırasını görmez, ama düzenlilik koşulu görür. Demek ki teoremin karşıtı genel olarak yanlıştır (@exr:exto-order).

::: corollary cor:exto-koszul-tor (Polinom halkası üzerinde cismin Tor ve Ext'i) {lean="none: the statement uses the Koszul complex as a resolution, which Mathlib does not have"}
$k$ bir cisim ve $S = k[x_1, \dots, x_n]$ olsun; değişkenler $k$ üzerinde $0$ olarak etki etsin.

1. Her $M$ $S$-modülü için $\operatorname{Tor}_i^S(k, M) \cong H_i(x_1, \dots, x_n; M)$'dir ve bu, $i > n$ için $0$'dır.
2. $\operatorname{Tor}_i^S(k, k) \cong \Lambda^i(k^n)$'dir ve $\operatorname{Ext}_S^i(k, k)$'nin $k$ üzerindeki boyutu $\binom{n}{i}$'dir.
3. $\operatorname{pd}_S k = n$'dir.
:::

::: proof
$K = K(x_1, \dots, x_n)$ kompleksi, $k = S/(x_1, \dots, x_n)$'nin uzunluğu $n$ olan bir serbest çözülümüdür. Demek ki $\operatorname{Tor}_i^S(k, M) = H_i(K \otimes_S M)$'dir. $M = k$ için $K \otimes_S k$'nin ve $\operatorname{Hom}(K, k)$'nin diferansiyelleri $0$'dır, çünkü matrislerinin elemanları $\pm x_i$ ve $0$'dır. Boyutlar terimlerin boyutlarıdır. $\operatorname{Ext}_S^n(k, k) \neq 0$ olduğundan $n$ uzunluğu minimaldir (@prop:exto-dimension).
:::

$n = 2$ için $\operatorname{Tor}_i^S(k, k)$'nin boyutları $1, 2, 1$'dir.

::: check chk:exto-koszul
1. $(a, b, c)$ üzerindeki Koszul kompleksini üç matrisiyle yazın.
2. Bütün $i$ için $H_i(2; \mathbb{Z}/4)$'ü bulun. $2$, $\mathbb{Z}/4$ üzerinde düzenli midir?
3. $(x_1, \dots, x_n)$ ideali $R$'nin tamamı olsun. Koszul homolojisinin her derecede $0$ olduğunu gösterin.
:::
