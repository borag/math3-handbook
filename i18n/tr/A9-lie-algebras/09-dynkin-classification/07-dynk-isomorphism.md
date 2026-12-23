---
title: "Kök sistemlerinden Lie cebirlerine"
source: content/A9-lie-algebras/09-dynkin-classification/07-dynk-isomorphism.md
source_hash: "0236f966"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her yarı basit Lie cebiri bir kök sistemi verir. Geri dönebilir miyiz? Önce cebirde yalnızca Cartan matrisini kullanan bağıntılar arıyoruz.

## Yarı basit bir cebirin üreteçleri

$L$, $\mathbb{C}$ üzerinde yarı basit bir Lie cebiri, $H$ onun maksimal bir toral alt cebiri, $\Phi$ kök sistemi ve $\alpha_1, \dots, \alpha_n$, $\Phi$'nin bir tabanı olsun. Her $i$ için $\alpha_i$ kökünün $\mathfrak{sl}_2$ kopyasını alırız (@thm:rtsp-sl2-of-root):
$$ e_i \in L_{\alpha_i}, \qquad f_i \in L_{-\alpha_i}, \qquad h_i = h_{\alpha_i} = [e_i, f_i] . $$
Bölüm 6 gereğince her $\beta$ kökü için $\beta(h_i) = \langle\beta, \alpha_i\rangle$'dir. Demek ki $h_i$, $L_{\alpha_j}$ üzerinde $\langle\alpha_j, \alpha_i\rangle = c_{ji}$ sayısıyla etki eder. İndislerin sırasına bakın: $h$'nin indisi ikinci indistir.

::: definition def:dynk-serre-relations (Serre bağıntıları)
$C = (c_{ij})$, $n$ elemanlı bir tabanın Cartan matrisi olsun. $3n$ tane $e_i, f_i, h_i$ elemanı için, $1$'den $n$'ye kadar bütün $i$ ve $j$'lerle yazılan aşağıdaki bağıntılara $C$'nin **Serre bağıntıları** (Serre relations) denir.

- (S1) $[h_i, h_j] = 0$.
- (S2) $[e_i, f_i] = h_i$ ve $i \neq j$ için $[e_i, f_j] = 0$.
- (S3) $[h_i, e_j] = c_{ji}e_j$ ve $[h_i, f_j] = -c_{ji}f_j$.
- (S4) $i \neq j$ için $(\operatorname{ad} e_i)^{1 - c_{ji}}(e_j) = 0$ ve $(\operatorname{ad} f_i)^{1 - c_{ji}}(f_j) = 0$.

Üreteçleri $e_i, f_i, h_i$ ve bağıntıları bunlar olan, $\mathbb{C}$ üzerindeki Lie cebiri için $L(C)$ yazarız (@def:pbw-relations).
:::

::: lean def:dynk-serre-relations
:::

Burada $i \neq j$ için $c_{ji} = \langle\alpha_j, \alpha_i\rangle \leq 0$'dır, dolayısıyla $1 - c_{ji}$ üssü $1$, $2$, $3$ ya da $4$'tür. $c_{ji} = 0$ için (S4) bağıntısı $[e_i, e_j] = 0$ olduğunu söyler. Genel olarak, $\alpha_j$'nin $\alpha_i$ boyunca dizisinin $\alpha_j - c_{ji}\alpha_i$'de sona erdiğini söyler.

::: proposition prop:dynk-serre-hold (Bağıntılar $L$'de geçerlidir) {lean="none: needs the standard generators of a semisimple Lie algebra; Mathlib has the relations only in its own construction"}
$L$'nin $e_i, f_i, h_i$ elemanları $\Phi$'nin Cartan matrisinin Serre bağıntılarını sağlar ve $L$ Lie cebirini üretir.
:::

::: proof
(S1), $H$ değişmeli olduğundan; (S3) ise $e_j \in L_{\alpha_j}$, $f_j \in L_{-\alpha_j}$ ve $\alpha_j(h_i) = c_{ji}$ olduğundan geçerlidir. (S2)'nin birinci kısmı $f_i$'nin seçimidir. $i \neq j$ için $[e_i, f_j] \in L_{\alpha_i - \alpha_j}$'dir. (B2) gereğince $\alpha_i - \alpha_j$ bir kök değildir; $0$ da değildir. Demek ki parantez $0$'dır.

(S4) için $\alpha_j$'nin $\alpha_i$ boyunca dizisini ele alın. $\alpha_j - \alpha_i$ bir kök olmadığından $r = 0$'dır ve @prop:rsys-strings gereğince $q = -\langle\alpha_j, \alpha_i\rangle = -c_{ji}$'dir. Demek ki $\alpha_j + (1 - c_{ji})\alpha_i$ bir kök değildir. $0$ da değildir, dolayısıyla kök uzayı $0$'dır ve bu uzay $(\operatorname{ad} e_i)^{1 - c_{ji}}(e_j)$'yi içerir. $f_i$'ler için her kökün yerine negatifini koyun.

*$L$'yi üretirler.* $K$, ürettikleri alt cebir olsun. $h_\alpha$ elemanı $t_\alpha$'nın bir katıdır ve $\alpha_i$'ler $H^*$'ın bir tabanını oluşturur. Demek ki $h_i$'ler $H$'nin bir tabanını oluşturur ve $H \subseteq K$'dir. Yükseklik üzerinde tümevarımla, her $\beta$ pozitif kökü için $L_\beta \subseteq K$ olduğunu gösteririz. Bir basit kök için $L_{\alpha_i} = \mathbb{C}e_i$'dir. $\beta$ basit değilse, @prop:rsys-add-simple gereğince, $\beta'$ bir pozitif kök olmak üzere $\beta = \beta' + \alpha_i$'dir. @prop:rtsp-string önermesinin 3. maddesi gereğince $L_\beta = [L_{\alpha_i}, L_{\beta'}] \subseteq K$'dir. $f_i$'lerle aynı akıl yürütme $L_{-\beta} \subseteq K$ verir. Demek ki $K = L$'dir.
:::

::: example ex:dynk-serre-sp4 ($\mathfrak{sp}_4$'te indislerin sırası)
$\mathfrak{sp}_4$'te $C_2$'nin $\alpha_1 = \varepsilon_1 - \varepsilon_2$ ve $\alpha_2 = 2\varepsilon_2$ tabanını alın. Bölüm 6'daki gibi $1' = 3$ ve $2' = 4$ ile şunları seçeriz:
$$ e_1 = E_{12} - E_{43}, \quad e_2 = E_{24}, \quad f_1 = E_{21} - E_{34}, \quad f_2 = E_{42} . $$
O zaman $h_1 = E_{11} - E_{22} - E_{33} + E_{44}$ ve $h_2 = E_{22} - E_{44}$'tür. $[h_1, e_2] = -2e_2$ ve $[h_2, e_1] = -e_1$ olduğunu hesaplarız. Cartan matrisinde $c_{12} = \langle\alpha_1, \alpha_2\rangle = -1$ ve $c_{21} = \langle\alpha_2, \alpha_1\rangle = -2$'dir. Demek ki $h_1$, $e_2$ üzerinde $c_{12}$ ile değil $c_{21}$ ile etki eder.

Aynı sıra (S4)'te de görülür. $[e_1, e_2] = E_{14} + E_{23}$ ve $[e_1, [e_1, e_2]] = 2E_{13}$'tür ve bu $0$ değildir. $e_1$ ile üçüncü parantez $0$'dır. Demek ki $i = 1$, $j = 2$ için üs $3 = 1 - c_{21}$'dir. $\mathfrak{sl}_3$ için iki eleman da $-1$'dir ve yanlış bir sıra fark edilmezdi.
:::

## Serre teoremi

@prop:pbw-free-universal gereğince $3n$ üreteçli serbest Lie cebirinden $L$'ye, üreteçleri $L$'nin $e_i, f_i, h_i$ elemanlarına gönderen bir homomorfizma vardır. Bu elemanlar bağıntıları sağlar ve $L$'yi üretir, dolayısıyla örten bir $L(C) \to L$ homomorfizması elde ederiz. Bu bir izomorfizma mıdır? $L(C)$ cebiri, serbest bir Lie cebirinin bir bölüm cebiridir ve $L$'den büyük olabilir. Sonsuz boyutlu bile olabilir. Aşağıdaki teorem bunun olmadığını söyler ve $L$ cebirine hiç ihtiyaç duymaz. Bu, **üreteçler ve bağıntılar üzerine Serre teoremi**dir (Serre's theorem on generators and relations) ve onu ispatsız ifade ederiz.

::: theorem thm:dynk-serre (Serre teoremi, ispatsız) {lean="none: Mathlib does not prove Serre's theorem, and the book gives no proof"}
$\Phi$, tabanı $\alpha_1, \dots, \alpha_n$ ve Cartan matrisi $C$ olan bir kök sistemi olsun. O zaman $L(C)$ sonlu boyutlu yarı basit bir Lie cebiridir. $h_1, \dots, h_n$ elemanları, $L(C)$'nin maksimal bir $H$ toral alt cebirinin bir tabanını oluşturur. $\alpha'_j \in H^*$, $\alpha'_j(h_i) = c_{ji}$ olan doğrusal fonksiyon olsun. O zaman $\alpha'_1, \dots, \alpha'_n$, $L(C)$'nin $H$'ye göre kök sisteminin, Cartan matrisi $C$ olan bir tabanıdır. Demek ki bu kök sistemi $\Phi$'ye izomorftur.
:::

İspatlar [@serre1966, Bölüm VI, Ek] ve [@humphreys1972, Kısım 18] içindedir. Son cümle @thm:dynk-cartan-determines teoreminden çıkar. Asıl nokta, $L(C)$'nin ne çok büyük ne de çok küçük olmasıdır.

$C = (2)$ için bağıntılar $\mathfrak{sl}_2$'nin bağıntılarıdır ve teorem @prop:pbw-sl2-presentation önermesidir. Öteki klasik tipler için, kök sistemi $\Phi$ olan bir $L$ cebiri biliyoruz ve yenilik, bağıntıların onu tanımlamaya yetmesidir. $E_6$, $E_7$, $E_8$, $F_4$ ve $G_2$ için yenilik, bir cebirin var olmasıdır. $E_8$ için bu cebirin $24$ üreteci vardır ve kimsenin onun $248 \times 248$ matrislerini yazması gerekmez.

Teorem, sonlu tipte olmayan matrisler için geçersizdir. Satırları $(2, -2)$ ve $(-2, 2)$ olan matris için bağıntılar anlamlıdır, ama cebir sonsuz boyutludur.

## İzomorf kök sistemleri izomorf cebirler verir

::: theorem thm:dynk-isomorphism (İzomorfizma teoremi) {lean="none: Mathlib has no isomorphism theorem for semisimple Lie algebras"}
$L$ ve $L'$, $\mathbb{C}$ üzerinde, maksimal toral alt cebirleri $H$ ve $H'$, kök sistemleri $\Phi$ ve $\Phi'$ olan yarı basit Lie cebirleri olsun. $\varphi$, $\Phi$'den $\Phi'$'ye bir izomorfizma olsun. O zaman öyle bir $g \colon L \to L'$ Lie cebiri izomorfizması vardır ki $g(H) = H'$ ve her $\beta \in \Phi$ için $g(L_\beta) = L'_{\varphi(\beta)}$ olur.
:::

Bunu Serre teoreminden ispatlarız.

::: proof
$\alpha_1, \dots, \alpha_n$, $\Phi$'nin bir tabanı olsun. O zaman $\varphi(\alpha_1), \dots, \varphi(\alpha_n)$, $\Phi'$'nün bir tabanıdır ve $\varphi$ eşleme sayılarını koruduğundan ikisinin $C$ Cartan matrisi aynıdır. $L$'nin $e_i, f_i, h_i$ ve $L'$'nün $e'_i, f'_i, h'_i$ üreteçlerini yukarıdaki gibi seçeriz. @prop:dynk-serre-hold ve @prop:pbw-free-universal gereğince, üreteçleri bu elemanlara gönderen örten $\pi \colon L(C) \to L$ ve $\pi' \colon L(C) \to L'$ homomorfizmaları vardır.

Kök uzayı ayrışımı ve @thm:rtsp-dim-one gereğince yarı basit bir cebirin boyutu, maksimal bir toral alt cebirin boyutu ile köklerinin sayısının toplamıdır. $L$ ve $L'$ için bu $n + |\Phi|$'dir. @thm:dynk-serre gereğince $L(C)$ için de $n + |\Phi|$'dir. Demek ki $\pi$ ve $\pi'$ izomorfizmadır ve $g = \pi' \circ \pi^{-1}$, $L$'den $L'$'ye bir izomorfizmadır.

$g(h_i) = h'_i$'dir ve bu elemanlar $H$ ile $H'$'yü gerer. Demek ki $g(H) = H'$'dür. $x \in L_\beta$ için $[h_i, x] = \langle\beta, \alpha_i\rangle x$'tir. Demek ki her $i$ için $[h'_i, g(x)] = \langle\beta, \alpha_i\rangle g(x) = \langle\varphi(\beta), \varphi(\alpha_i)\rangle g(x)$'tir. Demek ki $g(x)$, $\varphi(\beta)$'nın kök uzayındadır. İki uzayın da boyutu $1$'dir, dolayısıyla $g(L_\beta) = L'_{\varphi(\beta)}$'dır.
:::

İspat, Serre teoreminden yalnızca boyutu kullanır. İzomorfizma teoreminin başka ispatları bağıntılara ihtiyaç duymaz [@humphreys1972, Kısım 14]. Cebiri kök sisteminden kuran ve serbest Lie cebirinden kaçınan yapılar da vardır. Geck, tabanı $n + |\Phi|$ elemanlı bir uzay üzerinde $e_i$ ve $f_i$ için matrisler yazar ve bunların bütün elemanları $\geq 0$ tam sayılardır [@geck2017].

::: check chk:dynk-isomorphism
1. $\alpha_1$ kısa olmak üzere $G_2$ için (S4) bağıntılarını yazın.
2. $\Phi$ bir kök sistemi olsun. Kök sistemi $\Phi$ olan yarı basit bir $L$ Lie cebirinin, her $\beta$ kökü için $L_\beta$'yı $L_{-\beta}$'ya gönderen bir otomorfizması olduğunu gösterin.
3. (S4)'te $1 - c_{ji}$ yerine $1 - c_{ij}$ koyarsak $\mathfrak{sp}_4$'ün hangi bağıntısı bozulur?
:::
