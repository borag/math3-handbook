---
title: "Çarpma gibi davranan çarpımlar"
source: content/F6-category-theory/10-monoidal-closed/01-mcc-opening.md
source_hash: "5c65d234"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, doğal izomorfizma farkıyla birleşmeli olan ve bir birimi bulunan nesne çarpımlarını bir araya toplar. Vektör uzaylarının tensör çarpımıyla başlar.

## Vektör uzaylarının tensör çarpımı

$K$ bir cisim olsun. A2, $K$ üzerindeki iki vektör uzayının $V \otimes W$ tensör çarpımını kurar ve @thm:tp-isomorphisms teoreminde şu doğrusal izomorfizmaların var ve tek olduğunu ispatlar:
$$ \alpha \colon (U \otimes V) \otimes W \to U \otimes (V \otimes W) , \qquad \lambda \colon K \otimes V \to V , \qquad \sigma \colon V \otimes W \to W \otimes V $$
burada $\alpha((u \otimes v) \otimes w) = u \otimes (v \otimes w)$, $\lambda(c \otimes v) = c v$ ve $\sigma(v \otimes w) = w \otimes v$ olur. A2 bunların her birinin bir doğal izomorfizma olduğunu söyler. Tensör çarpımı bir $\otimes \colon \mathsf{Vect}_K \times \mathsf{Vect}_K \to \mathsf{Vect}_K$ funktörüdür. Bu funktör, $f \colon V \to V'$ ve $g \colon W \to W'$ doğrusal dönüşümlerinin çiftini, $(f \otimes g)(v \otimes w) = f(v) \otimes g(w)$ olan $f \otimes g$ dönüşümüne gönderir (@prop:tp-map-product). Böylece $(U \otimes V) \otimes W$ ve $U \otimes (V \otimes W)$ iki tane $\mathsf{Vect}_K^3 \to \mathsf{Vect}_K$ funktörüdür ve $\alpha$, her uzay üçlüsü için bir tane olmak üzere, bunların arasındaki dönüşümlerden oluşan bir ailedir.

$\alpha$ ailesi bir doğal dönüşümdür (@def:fnt-natural). $f \colon U \to U'$, $g \colon V \to V'$ ve $h \colon W \to W'$ doğrusal dönüşümleri için şu kare değişmelidir:
$$ \alpha_{U', V', W'} \circ ((f \otimes g) \otimes h) = (f \otimes (g \otimes h)) \circ \alpha_{U, V, W} $$
çünkü iki taraf da $(u \otimes v) \otimes w$'yi $f(u) \otimes (g(v) \otimes h(w))$'ye gönderir ve bu $(u \otimes v) \otimes w$ vektörleri $(U \otimes V) \otimes W$ uzayını gerer. Her $\alpha_{U, V, W}$ bir izomorfizmadır, dolayısıyla $\alpha$ bir [[natural-isomorphism|doğal izomorfizmadır]] (@def:fnt-natural-iso). $c \otimes v$ ve $v \otimes w$ üzerindeki aynı hesap, $\lambda$ ve $\sigma$'nın doğal olduğunu gösterir.

Koordinatlarda, tabanlar Kronecker çarpımının sırasıyla alındığında (@def:tp-kronecker), $\alpha_{U, V, W}$'nin matrisi bir birim matristir (@sec:mcc-monoidal). $\sigma$ takasının matrisi bir permütasyon matrisidir ve iki uzayın da boyutu en az $2$ olduğunda birim matris değildir.

## Üç çarpım daha

Aynı örüntü başka kategorilerde de görülür.

1. *Kümeler.* $\mathsf{Set}$'te $((a, b), c) \mapsto (a, (b, c))$, birebir örten bir $(A \times B) \times C \to A \times (B \times C)$ fonksiyonudur. Tek noktalı bir $1 = \{\ast\}$ kümesi için $(\ast, a) \mapsto a$, birebir örten bir $1 \times A \to A$ fonksiyonudur. Bu birebir örten fonksiyonlar doğaldır; yukarıdaki hesap, saf tensörlerin yerine elemanlar konarak bunu gösterir. Aynı fonksiyonlar, çarpım topolojileri için $\mathsf{Top}$'ta homeomorfizmalardır.
2. *Direkt toplamlar.* $\mathsf{Vect}_K$'de $V \oplus W$ direkt toplamı da $((u, v), w) \mapsto (u, (v, w))$ doğal izomorfizması farkıyla birleşmelidir ve sıfır vektör uzayı bir birimdir. Direkt toplam $\mathsf{Vect}_K$'nin çarpımıdır (@ex:lim-products); tensör çarpımı ise değildir, çünkü $\dim (V \otimes W) = \dim V \cdot \dim W$.
3. *Endofunktörler.* $\mathcal{C}$ bir kategori olsun. $\mathcal{C} \to \mathcal{C}$ funktörleri $[\mathcal{C}, \mathcal{C}]$ funktör kategorisini oluşturur (@def:fnt-functor-category). Bileşke, bu kategorinin nesneleri üzerinde bir çarpımdır ve $1_{\mathcal{C}}$ birim funktörü onun birimidir. Burada $(H \circ G) \circ F = H \circ (G \circ F)$ ve $1_{\mathcal{C}} \circ F = F$ birer eşitlik olarak geçerlidir ve hiçbir izomorfizma gerekmez. Bileşke, @def:fnt-horizontal tanımındaki yatay bileşke yoluyla $[\mathcal{C}, \mathcal{C}]$'nin morfizmaları üzerinde de etki eder.

Öteki üç durumdan farklı olarak, endofunktörler için genelde bir $G \circ F \cong F \circ G$ doğal izomorfizması yoktur. $\mathsf{Set}$ üzerindeki $F(X) = X \times X$ ve $G(X) = X + X$ funktörleri için iki noktalı bir küme $|G(F(X))| = 8$ ve $|F(G(X))| = 16$ verir. Bu yüzden monoidal bir kategori takas istemez ve @sec:mcc-braided kısmı onu ek bir yapı olarak ekler.

## Neden eşitlikler değil de izomorfizmalar

$\mathsf{Set}$'te, birçok metnin yaptığı gibi, $(A \times B) \times C$ ile $A \times (B \times C)$'yi özdeşleştirebilirdik. Ama iki küme farklıdır ve onları özdeşleştiren bir hesap her adımda $\alpha$ birebir örten fonksiyonunu kullanır. Monoidal bir kategori $\alpha$'yı veri olarak kaydeder, onun doğal olmasını ister ve dört çarpanın parantezlerini yeniden düzenlemenin iki yolunun uyuşmasını ister. @sec:mcc-coherence kısmındaki tutarlılık teoremi de bu özdeşleştirmeyi haklı çıkarır.

::: check chk:mcc-opening
1. $\lambda \colon K \otimes V \to V$ dönüşümünün $V$'de doğal olduğunu gösterin.
2. $\sigma \colon K^2 \otimes K^2 \to K^2 \otimes K^2$ takasının matrisini $e_1 \otimes e_1, e_1 \otimes e_2, e_2 \otimes e_1, e_2 \otimes e_2$ tabanında yazın.
3. $G \circ F \not\cong F \circ G$ olan, yukarıdakilerden başka iki $F, G \colon \mathsf{Set} \to \mathsf{Set}$ funktörü bulun.
:::
