---
title: "Çözümler"
source: content/G14-cohomology-of-schemes/03-projective-space/solutions.md
source_hash: "8dd0f521"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cpsp-opening

1. $x_0^3$'ün eşi $\frac{1}{x_0^4x_1}$, $x_0x_1^2$'nin eşi $\frac{1}{x_0^2x_1^3}$'tür.
2. $m = -1$ ve $m = -2$ için.
3. $x_0$ ile $x_2$'nin tersinir olduğu yerde, yani $U_0 \cap U_2$ üzerinde ve $U_0 \cap U_1 \cap U_2$ üzerinde bir kesittir. $1$-kozincirler, öteki iki kümede $0$ olmak üzere $U_0 \cap U_2$ üzerindeki katlardır. $2$-kozincirler üçlü kesişim üzerindeki katlardır. $(dc)_{012} = c_{12} - c_{02} + c_{01} = -c_{02}$ eşitliğinden bunların her birinin bir kosınır olduğunu görürüz.
:::

::: answer chk:cpsp-cohomology

1. $\binom{5}{3} = 10$ tane vardır. Bunların dördünün bir üssü $-3$, üç üssü $-1$'dir; $\frac{1}{x_0^3x_1x_2x_3}$ gibi. Altısının iki üssü $-2$, iki üssü $-1$'dir; $\frac{1}{x_0^2x_1^2x_2x_3}$ gibi.
2. $1$ derecesinde $(hc)_0 = c_{20} = -c_{02}$'dir. $2$ derecesinde $(hc)_{01} = c_{201} = c_{012}$ ve $(hc)_{02} = c_{202} = 0$'dır. $c = (c_{01}, c_{02})$ için $hc$ kozinciri, $b_0 = -c_{02}$ ve $b_1 = b_2 = 0$ olan $b$'dir, dolayısıyla $(dhc)_{01} = (dhc)_{02} = c_{02}$'dir. Öte yandan $(dc)_{012} = c_{01} - c_{02}$'dir, dolayısıyla $(hdc)_{01} = c_{01} - c_{02}$ ve $(hdc)_{02} = 0$'dır. Toplam $(c_{01}, c_{02})$'dir.
3. Teoremin 4. maddesi gereğince $\mathbb{Z}^3 \otimes \mathbb{Z}/6 = (\mathbb{Z}/6)^3$'tür.
4. Yalnızca $m = -4$ için. $m \geq -3$ için sayı negatif değildir, $m \leq -5$ için ise $-\binom{-m-1}{3} \leq -4$'tür.
:::

::: answer chk:cpsp-pairing

1. İkinci tek terimli $\frac{x_0}{x_1^2x_2^2}$ olduğundan $x_0^2\alpha = \eta$'dır. Birincisi $\frac{1}{x_0^3}$ olduğundan $x_1x_2\alpha = \eta$'dır. Demek ki $F\alpha = -2\eta$'dır.
2. $\sigma = x_0\,dx_1 \wedge dx_2 - x_1\,dx_0 \wedge dx_2 + x_2\,dx_0 \wedge dx_1$'dir. $dt_i = x_0^{-1}dx_i - x_0^{-2}x_i\,dx_0$ ile çarpım şudur: $x_0^{-2}dx_1 \wedge dx_2 - x_0^{-3}x_2\,dx_1 \wedge dx_0 - x_0^{-3}x_1\,dx_0 \wedge dx_2 = x_0^{-3}\sigma$.
3. $\eta' = \frac{1}{5}\eta$ ve $\sigma' = 5\sigma$'dır, dolayısıyla $\tau' = \tau$'dur.
4. $t_1^{-1}$'in katsayısıdır ve bu $3$'tür.
:::

::: answer chk:cpsp-intersections

1. $h^0(\mathcal{O}_X(2)) = 15 - 2 = 13$'tür. Burada $D = 2$ ve $\chi(\mathcal{O}_X) = \binom{4}{4} - 2\binom{2}{4} + \binom{0}{4} = 1$'dir, dolayısıyla $h^2(\mathcal{O}_X) = 0$'dır.
2. Son adımda, kestiğimiz $X'$ şemasının boyutu $n - r + 1 \geq 2$'dir. Demek ki $H^1(X', \mathcal{O}_{X'}(m - d_r)) = 0$'dır ve $X$'e kısıtlama örtendir. $r = n$ için $X'$ şeması bir eğridir ve bu grup sıfırdan farklı olabilir.
3. Hayır: $x_1 \cdot x_0x_2$, $x_0x_1$'in bir katıdır, ama $x_1$ değildir. $X$ şeması $x_0 = 0$ düzlemini ve $x_1 = x_2 = 0$ doğrusunu içerir ve boyutu $2$'dir.
4. $\binom{d-1}{3} = 10$ eşitliği yalnızca $d = 6$ için geçerlidir.
:::

::: answer chk:cpsp-bott

1. $q = 0$: $m = 3$ için $4$ ve $m = 4$ için $\binom{5}{4}\binom{3}{2} = 15$. $q = 2$: $m = 0$ için $1$. $q = 3$: $m = -2$ için $\binom{4}{2}\binom{1}{1} = 6$ ve $m = -3$ için $\binom{5}{3}\binom{2}{1} = 20$.
2. $x_0\,dx_1 \wedge dx_2 - x_1\,dx_0 \wedge dx_2 + x_2\,dx_0 \wedge dx_1$'dir. Görüntüsü $x_0(x_1\,dx_2 - x_2\,dx_1) - x_1(x_0\,dx_2 - x_2\,dx_0) + x_2(x_0\,dx_1 - x_1\,dx_0) = 0$'dır.
3. $\mathcal{T} \cong \Omega^1(3)$'tür, dolayısıyla $h^0 = \binom{4}{3}\binom{2}{1} = 8$ ve $h^1 = h^2 = 0$'dır.
4. $S$ üzerindeki Koszul kompleksinin homolojisi, $0$ toplam derecesinde $k$'dir (ya da $A$'dır) ve her $x_i$ onu sıfırlar. $x_i$'yi tersinir yaptıktan sonra $0$'dır. Demek ki $U_i$ kümeleri üzerindeki kompleksler tamdır.
:::

::: answer chk:cpsp-bundles

1. Satırların dereceleri $1$ ve $2$'dir ve ikisinin de baş vektörü $(0, 1)$'dir. İkinci satır eksi birinci satırın $t$ katı $(-t^{-1}, 0)$'dır. Artık dereceler $1$ ve $-1$'dir ve vektörler bağımsızdır. Tip $(1, -1)$'dir.
2. İkinci farklar $m = 0$ için $0$, $m = 1$ için $2$ ve $m = 2$ için $0$'dır. $m = -1$ için, $h^0(\mathcal{E}(-3)) = 0$ olduğundan, fark $1$'dir. Demek ki $a_i = 1$ bir kez, $a_i = -1$ iki kez geçer. Tip $(1, -1, -1)$'dir.
3. Kaldırma için $H^1(\mathcal{E}(-a_i - 1)) = 0$ gerekir ve bu, yalnızca $1 < n$ için varsayımda vardır. Ayrıca $\mathcal{O}_H(a) \cong \mathcal{O}_H(b)$, yalnızca $H$ bir nokta değilse $a = b$ verir.
4. $a_2 \geq -1$ gerekir. Demek ki tipler $(0, 0)$ ve $(1, -1)$'dir.
:::

::: answer chk:cpsp-projective-bundles

1. $\pi_\ast\mathcal{O}(2) = \operatorname{Sym}^2\mathcal{E} = \mathcal{O} \oplus \mathcal{O}(1)^2 \oplus \mathcal{O}(2)^3$'tür. $\det\mathcal{E} = \mathcal{O}(2)$ olduğundan $R^2\pi_\ast\mathcal{O}(-4) = (\mathcal{E} \otimes \mathcal{O}(2))^\vee = \mathcal{O}(-2) \oplus \mathcal{O}(-3)^2$'dir.
2. $\mathbb{P}^n_A$ üzerinde $\omega \cong \mathcal{O}(-n - 1)$ olduğunu söyler ve Kısım 3.3'ün $H^n(\mathbb{P}^n_A, \omega) \cong A$ iz dönüşümünü verir.
3. Çarpım, hem $\mathbb{P}^1$ üzerindeki $\mathcal{O}^3$'ün hem de $\mathbb{P}^2$ üzerindeki $\mathcal{O}^2$'nin projektif lif demetidir. 5\. madde, $\mathcal{G} = \mathcal{O}$ ile, $h^i(\mathbb{P}^1, \mathcal{O})$ ve $h^i(\mathbb{P}^2, \mathcal{O})$ sayılarını verir. İki yol da $h^0 = 1$ ve $i > 0$ için $h^i = 0$ verir.
:::

## Alıştırmalar

::: solution exr:cpsp-table-space
$H^1$ ve $H^2$ grupları $0$'dır.

| $m$ | $-7$ | $-6$ | $-5$ | $-4$ | $-3$ | $-2$ | $-1$ | $0$ | $1$ | $2$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $h^0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $1$ | $4$ | $10$ |
| $h^3$ | $20$ | $10$ | $4$ | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $\binom{m+3}{3}$ | $-20$ | $-10$ | $-4$ | $-1$ | $0$ | $0$ | $0$ | $1$ | $4$ | $10$ |

Alterne toplam $h^0 - h^3$'tür ve bu, son satırdır.
:::

::: solution exr:cpsp-basis-line
Bir taban $\frac{1}{x_0^4x_1}, \frac{1}{x_0^3x_1^2}, \frac{1}{x_0^2x_1^3}, \frac{1}{x_0x_1^4}$'tür. $x_0x_1$ ile çarpım, birincisi ve sonuncusu için, bir üs $0$ olduğundan, $0$'dır. Öteki ikisi $\frac{1}{x_0^2x_1}$'e ve $\frac{1}{x_0x_1^2}$'ye gider. Demek ki matris şudur:
$$ \begin{pmatrix} 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 \end{pmatrix} , $$
ve çekirdeği birinci ve sonuncu sınıf gerer. @thm:cpsp-pairing gereğince bu, $x_0$'ı $x_0^2x_1$'e ve $x_1$'i $x_0x_1^2$'ye gönderen $x_0x_1 : S_1 \to S_3$ dönüşümünün devriğidir.
:::

::: solution exr:cpsp-cubic
$0 \to \mathcal{O}(m - 3) \to \mathcal{O}(m) \to \mathcal{O}_C(m) \to 0$ dizisinin kohomolojisini alın. Düzlem üzerinde $H^1(\mathcal{O}(m)) = 0$ olduğundan $h^0(\mathcal{O}_C(m)) = h^0(\mathcal{O}(m)) - h^0(\mathcal{O}(m - 3))$ ve $h^1(\mathcal{O}_C(m)) = h^2(\mathcal{O}(m - 3)) - h^2(\mathcal{O}(m))$ elde ederiz. İkinci eşitlik için $H^2(\mathcal{O}_C(m)) = 0$ olduğuna dikkat edin.

- $m < 0$ için $h^0 = 0$ ve $h^1 = \binom{2-m}{2} - \binom{-m-1}{2} = -3m$ elde ederiz.
- $m = 0$ için $h^0 = 1$ ve $h^1 = \binom{2}{2} = 1$ elde ederiz.
- $m > 0$ için $h^0 = \binom{m+2}{2} - \binom{m-1}{2} = 3m$ ve $h^1 = 0$ elde ederiz.
:::

::: solution exr:cpsp-type-product
Çarpım $\mathcal{O}(1) \oplus \mathcal{O}(4) \oplus \mathcal{O}(-2) \oplus \mathcal{O}(1)$'dir. Demek ki tip $(4, 1, 1, -2)$'dir. $h^0 = 5 + 2 + 2 = 9$ ve $h^1 = h^1(\mathcal{O}(-2)) = 1$ elde ederiz.
:::

::: solution exr:cpsp-characteristic
$H = V_+(x_n)$ olsun; bu $\mathbb{P}^{n-1}_k$'dir. Dizi $0 \to \mathcal{O}(m - 1) \to \mathcal{O}(m) \to \mathcal{O}_H(m) \to 0$'dır. Uzun tam dizideki boyutların alterne toplamı $0$'dır. Kural budur; $H$'nin bir nokta ve $\chi_0(m) = 1$ olduğu $n = 1$ için de geçerlidir.

$n$ üzerinden tümevarım kullanın. $n = 0$ için iki taraf da $1$'dir. $n \geq 1$ olsun. $\binom{m+n}{n}$ polinomu, bütün $m \in \mathbb{Z}$ için $\binom{m+n}{n} - \binom{m-1+n}{n} = \binom{m+n-1}{n-1}$ eşitliğini sağlar ve bu $\chi_{n-1}(m)$'dir. Demek ki $\chi_n(m)$ ile $\binom{m+n}{n}$'nin farkları aynıdır ve $m = 0$'da ikisi de $1$'dir. $m = 0$'dan yukarı ve aşağı giderek bütün $m$'ler için eşit olduklarını görürüz.
:::

::: solution exr:cpsp-top-module

1. $x^c \cdot \frac{1}{x^b} = x^{c-b}$'dir. Bu, bütün $j$'ler için $c_j < b_j$ ise bir taban elemanıdır, öteki durumlarda $0$'dır. Demek ki alt modül, $1 \leq b_j' \leq b_j$ olan $\frac{1}{x^{b'}}$ tabanıyla $A$ üzerinde serbesttir. Rankı $\prod_j b_j$'dir.
2. Bir eleman, $\frac{1}{x^b}$ sınıflarının sonlu bir birleşimidir. $|c| > \sum_j (b_j - 1)$ ise bir $j$ için $c_j \geq b_j$'dir, dolayısıyla $x^c$, $\frac{1}{x^b}$'yi sıfırlar. Demek ki idealin büyük bir kuvveti elemanı sıfırlar. 1\. madde gereğince sonlu sayıda elemanın ürettiği alt modülde üsler sınırlıdır. Ama $E$'nin üsleri istenildiği kadar büyük olan taban elemanları vardır ve $A \neq 0$'dır.
3. $x_j$ ile çarpma, $b_j = 1$ olan taban elemanlarını $0$'a, ötekileri farklı taban elemanlarına gönderir. Demek ki $x_j\alpha = 0$, $\alpha$'da yalnızca $b_j = 1$ olan taban elemanlarının geçtiği anlamına gelir. Bu, bütün $j$'ler için geçerliyse $\alpha$, $\eta = \frac{1}{x_0 \cdots x_n}$'nin bir katıdır. Ve bütün $x_j$'ler $\eta$'yı sıfırlar.
:::

::: solution exr:cpsp-disjoint

1. Kesişmediklerini varsayın. $V_+(F)$'nin bir noktasında $G$ formu, burgu demetinin bir tabanı farkıyla, tersinir bir elemandır. Demek ki $Y = V_+(FG)$, $V_+(F)$ ve $V_+(G)$ açık alt şemalarının ayrık birleşimidir. İkisi için de $h^0(\mathcal{O}) = 1$'dir, dolayısıyla $h^0(\mathcal{O}_Y) = 2$'dir. Ama @prop:cpsp-hypersurface önermesi $h^0(\mathcal{O}_Y) = 1$ olduğunu söyler.
2. Boyutu $1$ olan bir tam kesişim bağlantılıdır (@cor:cpsp-connected), $C \cup C'$ ise değildir. Bir polinom, ancak ve ancak tek terimlilerinin her biri $x_0$ ya da $x_1$ içeriyorsa $(x_0, x_1)$'dedir. Demek ki $(x_0, x_1) \cap (x_2, x_3)$'ü, $x_0, x_1$'den birini ve $x_2, x_3$'ten birini içeren tek terimliler gerer. Üreteçleri $x_0x_2$, $x_0x_3$, $x_1x_2$, $x_1x_3$'tür.
:::

::: solution exr:cpsp-trivial-canonical
$X_i = V_+(F_1, \dots, F_i)$ olsun. @lem:cpsp-dimension gereğince boyutu $n - i$'dir. $F_i$ formu $F_1, \dots, F_{i-1}$ modülünde bir sıfır bölen değildir. Demek ki $F_i$ ile çarpma, $\mathcal{O}_{X_{i-1}}(-d_i)$'den $X_{i-1}$'deki $X_i$'nin ideal demetine bir izomorfizmadır. @thm:smo-adjunction gereğince $\omega_{X_i} \cong \omega_{X_{i-1}}(d_i)|_{X_i}$'dir. $\omega_{\mathbb{P}^n} \cong \mathcal{O}(-n - 1)$'den başlar ve $d_i$'leri ekleriz.

$n = D + c$ olduğundan koşul, bütün $d_i - 1 \geq 1$ olmak üzere $\sum_i (d_i - 1) = D + 1$'dir. Demek ki tipler $D + 1$'in parçalanışlarına aittir:

- $D = 1$: $(3)$ ve $(2, 2)$;
- $D = 2$: $(4)$, $(2, 3)$ ve $(2, 2, 2)$;
- $D = 3$: $(5)$, $(2, 4)$, $(3, 3)$, $(2, 2, 3)$ ve $(2, 2, 2, 2)$.

@thm:cpsp-intersection teoreminin 3. maddesinde $m = 0$ alın. $J = \varnothing$ kümesi $1$ verir. $d_J \leq n$ olan öteki kümeler $\binom{n - d_J}{n} = 0$ verir. Kümenin tamamı $(-1)^c\binom{-1}{n} = (-1)^{c+n} = (-1)^D$ verir. Demek ki $\chi(\mathcal{O}_X) = 1 + (-1)^D$ ve $h^D(\mathcal{O}_X) = 1$'dir.
:::

::: solution exr:cpsp-rational-quartic
$u = t/s$ koyun. $s \neq 0$ üzerinde $x_1/x_0$ fonksiyonu $u$ olur. $t \neq 0$ üzerinde $x_2/x_3$ fonksiyonu $u^{-1}$ olur. Bu iki küme $U_0$ ve $U_3$'ün ters görüntüleridir; halkaları $k[u]$ ve $k[u^{-1}]$'dir. $U_1$ ve $U_2$'nin ters görüntülerinin halkası $k[u, u^{-1}]$'dir. Orada $x_0/x_1 = u^{-1}$ ve $x_2/x_1 = u^2$, ayrıca $x_3/x_2 = u$ ve $x_1/x_2 = u^{-2}$'dir. Demek ki her $U_i$ üzerinde halkaların dönüşümü örtendir ve dönüşüm bir kapalı daldırmadır.

$\mathcal{O}_C(1) = \mathcal{O}_{\mathbb{P}^1}(4)$'tür. Demek ki $h^0(\mathcal{O}_C(1)) = 5$, $\dim S_1$ ise $4$'tür. $S_1 \to H^0(\mathcal{O}_C(1))$ kısıtlaması örten değildir. @thm:cpsp-intersection teoreminin 1. maddesi gereğince $C$ bir tam kesişim değildir.

Derecesi $2$ olan $10$ tek terimli, $e$, $0, 1, 3, 4$ sayılarından ikisinin toplamı olmak üzere, $s^{8-e}t^e$'ye gider. $0$'dan $8$'e bütün $e$'ler geçer. Demek ki derecesi $8$ olan formların, boyutu $9$ olan uzayına giden dönüşüm örtendir. Çekirdeğinin boyutu $1$'dir. Çekirdeği $x_0x_3 - x_1x_2$ gerer.
:::

::: solution exr:cpsp-exterior-square
$\mathcal{L}_i$ doğru demetlerinin bir toplamının dış karesi, $i < j$ için $\mathcal{L}_i \otimes \mathcal{L}_j$'lerin toplamıdır. Demek ki tip, $i < j$ olan $a_i + a_j$ sayılarından oluşur. $r = 3$ için bunlar $a_1 + a_2 \geq a_1 + a_3 \geq a_2 + a_3$'tür ve toplamları $2(a_1 + a_2 + a_3)$'tür. Demek ki $a_1 + a_2 + a_3$'ü ve çıkarma yoluyla $a_3$, $a_2$ ve $a_1$'i belirlerler. $r = 4$ için iki tip de $(2, 2, 2, 0, 0, 0)$ verir. Demek ki orada $\Lambda^2\mathcal{E}$, $\mathcal{E}$'yi belirlemez.
:::

::: solution exr:cpsp-lattices

1. $\mathcal{E}$, rankı $r$ olan bir yerel serbest demet olsun. Bir $\Gamma(U_0 \cap U_1, \mathcal{E}) \cong W$ izomorfizması seçin. $L_0$ ve $L_1$, $\Gamma(U_0, \mathcal{E})$ ve $\Gamma(U_1, \mathcal{E})$'nin görüntüleri olsun. Bu modüller serbesttir ve tabanları $W$'nin tabanlarıdır. Başka bir izomorfizma ikisini de $\operatorname{GL}_r(k[t, t^{-1}])$'in aynı elemanıyla değiştirir. Tersine, bir çift, $U_0$ üzerinde $\widetilde{L_0}$ ve $U_1$ üzerinde $\widetilde{L_1}$ demetlerini verir. İkisinin de ortak kısma kısıtlaması $\widetilde{W}$'dir ve onları orada yapıştırırız. Böyle iki demetin bir izomorfizması, $W$'nin, $L_0$'ı $L_0'$'ye ve $L_1$'i $L_1'$'ye gönderen bir otomorfizmasıdır.
2. $U_0, U_1$'in Čech kompleksi $L_0 \times L_1 \to W$, $(a, b) \mapsto b - a$'dır. Çekirdeği $L_0 \cap L_1$, koçekirdeği $W/(L_0 + L_1)$'dir.
3. $L_1$'in bir elemanı, $a, b \in k[t^{-1}]$ ile $(at^{-1} + b, bt)$'dir. $b_0, b_1 \in k$ ile $b = b_0 + b_1t^{-1}$ ve $a = -b_1$ ise $k[t]^2$'dedir. Demek ki bir taban $(1, t)$ ve $(0, 1)$'dir. Determinant $1$ olduğundan bu, $k[t]^2$'nin bir tabanıdır. $(0, 1) = -(t^{-1}, 0) + t^{-1}(1, t)$'dir, dolayısıyla $L_1$'in tabanından geçişin determinantı $\pm 1$'dir. Demek ki çift $(k[t]^2, k[t^{-1}]^2)$'ye denktir ve vektör demeti $\mathcal{O} \oplus \mathcal{O}$'dur.
:::

::: solution exr:cpsp-null-correlation
$s$'nin $V \otimes \mathcal{O}(1)$'deki katsayıları $-x_1, x_0, -x_3, x_2$'dir. Ortak sıfırları yoktur. $\Omega^1(2)$ demeti her $U_i$ üzerinde $V \otimes \mathcal{O}(1)$'in bir direkt toplam terimidir, dolayısıyla $s$'nin $\Omega^1(2)$'nin lifindeki değeri hiçbir yerde $0$ değildir. @thm:cpsp-splitting teoreminin ispatındaki gibi, $\Omega^1(2)/\mathcal{O}s$ bölümü, rankı $2$ olan bir yerel serbest demettir.

$\Omega^1(2)$'nin determinantı $\omega \otimes \mathcal{O}(6) \cong \mathcal{O}(2)$'dir. Demek ki @lem:smo-det gereğince bölümün determinantı $\mathcal{O}(2)$'dir ve $\det\mathcal{N} \cong \mathcal{O}(2 - 2) = \mathcal{O}$'dur. Burgulanmış dizi şudur:
$$ 0 \to \mathcal{O}(m - 1) \to \Omega^1(m + 1) \to \mathcal{N}(m) \to 0 . $$
$\mathbb{P}^3$ üzerinde $\mathcal{O}(m - 1)$'in $H^1$ ve $H^2$ grupları $0$'dır. Demek ki $H^1(\mathcal{N}(m)) \cong H^1(\Omega^1(m + 1))$'dir. @thm:cpsp-bott gereğince bu, $m = -1$ için $k$, öteki durumlarda $0$'dır. Demek ki $\mathcal{N}$, doğru demetlerinin bir toplamı değildir. Ayrıca $h^0(\mathcal{N}(m)) = h^0(\Omega^1(m + 1)) - h^0(\mathcal{O}(m - 1))$'dir. Bu, $m = 0$ için $0 - 0 = 0$, $m = 1$ için $6 - 1 = 5$'tir.
:::

::: solution exr:cpsp-end-tangent
$\mathcal{T}^\vee = \Omega^1$'dir. Euler dizisinin duali $0 \to \mathcal{O} \to V^\vee \otimes \mathcal{O}(1) \to \mathcal{T} \to 0$'dır. $\Omega^1$ ile tensör çarpımı şudur:
$$ 0 \to \Omega^1 \to V^\vee \otimes \Omega^1(1) \to \mathcal{T} \otimes \mathcal{T}^\vee \to 0 . $$
@thm:cpsp-bott gereğince $\Omega^1(1)$'in bütün grupları $0$'dır: $q = 0$ durumu $m > 1$, $q = p$ durumu $m = 0$, $q = n$ durumu $m < 1 - n$ ister. Demek ki $H^i(\mathcal{T} \otimes \mathcal{T}^\vee) \cong H^{i+1}(\Omega^1)$'dir. Bu, $i = 0$ için $k$, $i > 0$ için $0$'dır.

Demek ki $\mathcal{T}$'nin endomorfizmaları skalerlerdir. $\mathcal{T}$, sıfırdan farklı iki demetin direkt toplamı ise iki izdüşüm doğrusal bağımsız endomorfizmalardır. Demek ki böyle bir toplam yoktur.
:::

::: solution exr:cpsp-random-types
Programın `Split` fonksiyonu, $7^5 = 16\,807$ polinomun hepsi için şunu verir:

| tip | $(0, 0)$ | $(1, -1)$ | $(2, -2)$ | $(3, -3)$ |
| --- | --- | --- | --- | --- |
| $f$'lerin sayısı | $14\,406$ | $2352$ | $48$ | $1$ |

Demek ki $(0, 0)$ tipi $\frac{6}{7}$ olasılıkla geçer. $100$ rastgele $f$ arasında bu tipten yaklaşık $86$, $(1, -1)$ tipinden yaklaşık $14$ tane bekleriz.

Determinant $1$'dir, dolayısıyla tip, $a \geq 0$ ile $(a, -a)$'dır ve $a = h^0(\mathcal{E}_f(-1))$'dir. $\mathcal{E}_f(-1)$'in bir kesitinin $U_1$ üzerinde $u_1, u_2 \in k[t^{-1}]$ koordinatları vardır ve $t^{-1}$ çarpı matris çarpı $(u_1, u_2)$, $k[t]^2$'dedir. İkinci satır $t^2u_2 \in k[t]$ olduğunu söyler, dolayısıyla $u_2 = b_0 + b_1t^{-1} + b_2t^{-2}$'dir. Birinci satır $t^{-4}u_1 + t^{-1}fu_2 \in k[t]$ olduğunu söyler. Biricik bir $u_1$, $-4$'e kadar bütün üsleri yok eder. $t^{-1}, t^{-2}, t^{-3}$'ün katsayıları, yani $fu_2$'deki $t^0, t^{-1}, t^{-2}$ katsayıları $0$ olmalıdır. Bunlar $i = 0, 1, 2$ için $\sum_j c_{j-i}b_j$'dir. Demek ki $a = 3 - \rho$'dur.
:::

::: solution exr:cpsp-family

1. $c = 0$ için matris köşegendir ve tip $(1, -1)$'dir. $c \neq 0$ için ikinci satırdan birinci satırın $c^{-1}t$ katını çıkarın. Satırlar artık $(t^{-1}, c)$ ve $(-c^{-1}, 0)$'dır. İkisinin de derecesi $0$'dır ve baş vektörler bağımsızdır. Demek ki tip $(0, 0)$'dır.
2. $A$ üzerindeki Čech kompleksi, $k$'nin yerine $A$ konularak bir cisim üzerindekidir. $\mathcal{E}(-1)$'in bir kesiti, $t^{-2}u_1 + st^{-1}u_2 \in A[t]$ ve $u_2 \in A[t]$ olan bir $u_1, u_2 \in A[t^{-1}]$ çiftidir. Demek ki $u_2 = b \in A$'dır ve $t^{-1}$'in $sb$ katsayısı $0$'dır. Bu yüzden $b = 0$ ve $u_1 = 0$'dır ve $H^0 = 0$'dır. $H^1$'de ikinci koordinatı $0$ yapabiliriz. O zaman birinci koordinat, $A[t]$, $t^{-2}A[t^{-1}]$ ve $b \in A$ olan $sbt^{-1}$ elemanları modülünde alınır. Demek ki $H^1 = A/(s)$'dir ve $(t^{-1}, 0)$'ın sınıfı bir üreteçtir.

   $\mathcal{E}_0(-1) = \mathcal{O} \oplus \mathcal{O}(-2)$ lifi üzerinde $h^0 = h^1 = 1$'dir. Demek ki $H^1 \otimes_A A/(s) = k$ lifle uyuşur. Ama $H^0 \otimes_A A/(s) = 0$'dır, oysa lifin bir kesiti vardır. $A \to A/(s)$ homomorfizması düz değildir, dolayısıyla @thm:cech-flat-base-change uygulanmaz.
:::

::: solution exr:cpsp-hypersurface-pairing

1. $n \geq 2$ için $H^{n-1}(\mathbb{P}^n_k, \mathcal{O}(m)) = 0$'dır. Demek ki $0 \to \mathcal{O}(m - d) \to \mathcal{O}(m) \to \mathcal{O}_Y(m) \to 0$ dizisi, $H^{n-1}(\mathcal{O}_Y(m))$'den $F : H^n(\mathcal{O}(m - d)) \to H^n(\mathcal{O}(m))$'nin çekirdeğine bir $\delta$ izomorfizması verir. @thm:cpsp-pairing gereğince birinci uzay $S_{d-m-n-1} = S_{e-m}$'nin dualidir ve dönüşüm $F : S_{e-m-d} \to S_{e-m}$'nin devriğidir. Çekirdeği, $S_{e-m}$ üzerindeki, $F S_{e-m-d}$ üzerinde $0$ olan doğrusal formlardan oluşur. Bunlar $R_{e-m}$ üzerindeki doğrusal formlardır.
2. @thm:cpsp-intersection gereğince $H^0(\mathcal{O}_Y(m)) = R_m$'dir. 1\. madde gereğince, $e - m$ ile, bir $\alpha \in H^{n-1}(\mathcal{O}_Y(e - m))$ sınıfı, $R_m$ üzerinde $G\,\delta(\alpha) = \lambda(G)\eta$ olan $\lambda$ doğrusal formuna karşılık gelir. $G \in S_m$ ile çarpma, tam dizilerin bir morfizmasıdır, dolayısıyla $\delta(G\alpha) = G\,\delta(\alpha)$'dır. $m = 0$ için 1. madde $H^{n-1}(\mathcal{O}_Y(e)) \cong \operatorname{Hom}_k(R_0, k) = k$ verir. Demek ki çarpım, $R_m \times \operatorname{Hom}_k(R_m, k)$ üzerinde $(G, \lambda) \mapsto \lambda(G)$'dir. $R_m$ uzayı sonlu boyutludur, dolayısıyla bu mükemmeldir.
3. Derecesi $d$ olan bir düzlem eğrisi için $h^1(\mathcal{O}_Y(d - 3 - m)) = h^0(\mathcal{O}_Y(m))$ elde ederiz. Bir kübik için bu $h^1(\mathcal{O}_C(-m)) = h^0(\mathcal{O}_C(m))$'dir. İkisi de $m > 0$ için $3m$, $m = 0$ için $1$ ve $m < 0$ için $0$'dır.
:::

::: solution exr:cpsp-general-line
Alıştırma bize aittir.

1. Üç formun ortak sıfırı yoktur. Demek ki @thm:cpsp-splitting teoreminin ispatındaki gibi koçekirdek, rankı $2$ olan bir yerel serbest demettir ve determinantı @lem:smo-det gereğince $\mathcal{O}(d)$'dir. Aynısı $L$'ye kısıtlama için de geçerlidir, dolayısıyla $a_1 + a_2 = d$'dir. $L$ üzerindeki dual dizi şudur:
$$ 0 \to \mathcal{O}_L(-a_1) \oplus \mathcal{O}_L(-a_2) \to \mathcal{O}_L^3 \to \mathcal{O}_L(d) \to 0 , \qquad (A, B, C) \mapsto Ax_0^d + Bx_1^d + Cx_2^d . $$
Onu $a$ ile burgulayın. Derecesi $a$ olan bağıntılar, $\mathcal{O}_L(a - a_1) \oplus \mathcal{O}_L(a - a_2)$'nin kesitleridir. Sıfırdan farklı olanlar ancak ve ancak $a \geq a_2$ ise vardır. $a < 0$ için hiç yoktur, dolayısıyla $a_2 \geq 0$'dır.

2. $u_2 = 0$ olsun; öteki durumlar aynıdır. $L$ üzerinde $u_0x_0 + u_1x_1$ doğrusal formu $0$'dır. Demek ki $x_0, x_1$'den biri, ötekinin bir $c$ sabit katıdır; $x_1 = cx_0$ diyelim. O zaman $-c^d x_0^d + x_1^d = 0$, derecesi $0$ olan bir bağıntıdır. Demek ki $a_2 = 0$ ve $a_1 = d$'dir.
3. $a_1 \geq a_2$ olduğundan $a_2 \leq d/2$'dir. $(A, B, C) \neq 0$, derecesi $a$ olan bir bağıntı ve $f = Ax_0^d$, $g = Bx_1^d$, $h = Cx_2^d$ olsun. Üçünün de derecesi $a + d$'dir. $f_x, f_y$ türevleri ve $f$, $x_0^{d-1}$ ile bölünür, dolayısıyla $W$ da bölünür. Aynı yolla $x_1^{d-1}$, $W$'yu böler. $h = -f - g$ olduğundan $f_xh_y - f_yh_x = -W$'dur, dolayısıyla $x_2^{d-1}$ de $W$'yu böler. $u_0u_1u_2 \neq 0$ olduğundan, $L$ üzerindeki $x_0, x_1, x_2$ doğrusal formlarının herhangi ikisi orantılı değildir.

   $W \neq 0$ ise $2(a + d) - 2$ derecesi en az $3(d - 1)$'dir. Demek ki $a \geq \frac{d-1}{2}$'dir. $W = 0$ ise $x$ ve $y$ ile çarpın ve $xf_x + yf_y = (a + d)f$'yi kullanın. Bu, $fg_x = f_xg$ ve $fg_y = f_yg$ verir. Karakteristik $0$'da bundan $f$ ve $g$'nin doğrusal bağımlı olduğu çıkar. Demek ki $x_0^d$, $B$'yi böler ya da $x_1^d$, $A$'yı böler ya da $f$ veya $g$, $0$'dır. $f = 0$ ise $Bx_1^d = -Cx_2^d$'dir ve $x_1^d$, $C \neq 0$'ı böler. Bütün bu durumlarda $a \geq d$'dir.

   Demek ki $a_2 \geq \frac{d-1}{2}$'dir ve $a_2 \leq \frac{d}{2}$ ile birlikte $a_2 = \lfloor d/2 \rfloor$ elde ederiz. Genel bir doğru üzerindeki tip $(\lceil d/2 \rceil, \lfloor d/2 \rfloor)$'dir.
4. $u_0x_0 + u_1x_1 + u_2x_2 = 0$ için $p$'inci kuvvet $u_0^px_0^p + u_1^px_1^p + u_2^px_2^p = 0$ verir. Bu, her doğru üzerinde derecesi $0$ olan bir bağıntıdır. Demek ki bütün doğrular üzerinde tip $(p, 0)$'dır.
:::

::: solution exr:cpsp-lean
```lean
import Mathlib.Data.Sym.Card
import Mathlib.Data.Finsupp.Multiset
import Mathlib.SetTheory.Cardinal.Finite

open Finset

/-- The exponents of the monomials of degree `m` in `x_0, ..., x_n`. -/
theorem card_monomials (n m : ℕ) :
    Nat.card {a : Fin (n + 1) → ℕ // ∑ i, a i = m} = (m + n).choose n := by
  rw [← Nat.card_congr (Sym.equivNatSumOfFintype (Fin (n + 1)) m),
    Nat.card_eq_fintype_card, Sym.card_sym_eq_choose, Fintype.card_fin,
    show n + 1 + m - 1 = m + n by omega, Nat.choose_symm_add]

/-- The exponents of the classes `1 / x^b` in the top group. -/
theorem card_top_classes (n m : ℕ) :
    Nat.card {b : Fin (n + 1) → ℕ // (∀ i, 1 ≤ b i) ∧ ∑ i, b i = m + n + 1} =
      (m + n).choose n := by
  rw [← card_monomials n m]
  refine Nat.card_congr
    { toFun := fun b => ⟨fun i => b.1 i - 1, ?_⟩
      invFun := fun a => ⟨fun i => a.1 i + 1, fun i => Nat.le_add_left 1 _, ?_⟩
      left_inv := fun b => Subtype.ext (funext fun i => Nat.sub_add_cancel (b.2.1 i))
      right_inv := fun a => Subtype.ext (funext fun i => Nat.add_sub_cancel ..) }
  · have h : ∑ i, (b.1 i - 1) + (n + 1) = ∑ i, b.1 i := by
      rw [← sum_congr rfl fun i _ => Nat.sub_add_cancel (b.2.1 i), sum_add_distrib]
      simp
    have hb := b.2.2
    show ∑ i, (b.1 i - 1) = m
    omega
  · rw [sum_add_distrib, a.2]
    simp [add_assoc]
```

Kâğıt üzerinde: derecesi $m$ olan bir tek terimli, $\{0, \dots, n\}$'nin $m$ elemanından oluşan bir çoklu kümedir. Bunlardan $\binom{n+1+m-1}{m} = \binom{m+n}{n}$ tane vardır. Mathlib'de $m$ elemanlı çoklu kümeler `Sym` tipidir ve `Sym.equivNatSumOfFintype`, her indisin kaç kez geçtiğini sayar. İkinci teorem için her üsten $1$ çıkarın. Bu, @thm:cpsp-pairing teoreminin $b \mapsto b - 1$ birebir örten dönüşümüdür ve toplam $m + n + 1$'den $m$'ye gider.
:::
