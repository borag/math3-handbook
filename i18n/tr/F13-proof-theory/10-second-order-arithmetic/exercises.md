---
title: Alıştırmalar
source: content/F13-proof-theory/10-second-order-arithmetic/exercises.md
source_hash: "929d8183"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:soar-five-sums {level=1}
Kendi numaraları üzerinde, program 0, 4 adımdan sonra, program 1, 1 adımdan sonra durur, program 2 hiç durmaz, program 3 ve 4 ise 2 adımdan sonra durur. @eq:soar-specker içindeki $c_0, \dots, c_4$ toplamlarını hesaplayın. Program 3 toplama hangi aşamada girer ve neden daha önce girmez?
:::

::: exercise exr:soar-primes {level=1}
$\mathsf{RCA}_0$'ın, asal sayılar kümesinin var olduğunu ispatladığını gösterin. Sonra bir $Y$ kümesi verilsin. “$Y$'deki bütün asallar” ve “$Y$'deki en az bir asalın $n$'den büyük olduğu bütün $n$'ler” kümelerinden hangisini aynı biçimde elde edersiniz?
:::

::: exercise exr:soar-four-families {level=1}
Bu ailelerden hangileri Turing idealidir?

1. Sonlu kümeler ve tümleyeni sonlu olan kümeler.
2. $Y$ ya da tümleyeni hesaplanabilir sayılabilir olan bütün $Y$'ler.
3. $Y \le_T \emptyset'$ olan bütün $Y$'ler.
4. @thm:tdeg-kleene-post içindeki $A$ ve $B$ kümeleri için, $Y \le_T A$ ya da $Y \le_T B$ olan bütün $Y$'ler.
:::

::: exercise exr:soar-total {level=1}
$\mathsf{ACA}_0$'ın her ω-modelinin, $P_e$'nin *her* girdide durduğu bütün $e$'lerin kümesini içerdiğini gösterin. Sonra $\mathsf{WKL}_0$'ın, bu kümeyi içermeyen bir ω-modeli olduğunu gösterin.
:::

::: exercise exr:soar-chain {level=2}
$\mathcal{S}_0 \subseteq \mathcal{S}_1 \subseteq \mathcal{S}_2 \subseteq \dots$ Turing idealleri olsun. Birleşimlerinin bir Turing ideali olduğunu gösterin. Her $\mathcal{S}_i$, $\mathsf{WKL}_0$'ın bir modeliyse birleşim de öyle midir?
:::

::: exercise exr:soar-composition {level=2}
$\mathsf{RCA}_0$'da şunu ispatlayın: $f$ ve $g$ fonksiyonlarsa, bütün $n$'ler için $h(n) = g(f(n))$ olan bir $h$ fonksiyonu vardır. Kavrama aksiyomu için iki formülü yazın.
:::

::: exercise exr:soar-intermediate-value {level=2}
Bu alıştırmada ve @exr:soar-maximum alıştırmasında, $[0, 1]$ üzerinde *sürekli bir $F$ fonksiyonu* iki şeyle verilir. Birincisi, $[0, 1]$'deki her rasyonel $a$ için bir $F(a)$ gerçek sayısıdır; bunların hepsi birlikte iki argümanlı tek bir fonksiyondur. İkincisi, aşağıdakini sağlayan bir $\mu$ fonksiyonudur:

$$ |a - b| \le 2^{-\mu(k)} \; \rightarrow \; |F(a) - F(b)| \le 2^{-k} . $$ {#eq:soar-modulus}

(Simpson'ın sürekli fonksiyon kodları daha geneldir.) $[0, 1]$'deki bir $x$ gerçek sayısı için $F(x)$, bütün $k$'ler ve $|x - a| \le 2^{-\mu(k)}$ olan bütün rasyonel $a$'lar için $|y - F(a)| \le 2^{-k}$ olan $y$ gerçek sayısıdır. $\mathsf{RCA}_0$ onun var olduğunu ispatlar.

$F(0) < 0 < F(1)$ olsun. Bir $x$ için $F(x) = 0$ olduğunu $\mathsf{RCA}_0$'da ispatlayın. *İpucu.* Önce bir rasyonel $a$ için $F(a) = 0$ olduğunu varsayın. Böyle değilse bir program her $F(a)$'nın işaretini bulabilir. Hangi durumda olduğunuzu size hiçbir program söylemez ve ispatın buna ihtiyacı yoktur.
:::

::: exercise exr:soar-pigeonhole {level=2}
$\mathsf{RCA}_0$'da şunu ispatlayın: $f$, değerleri 0 ve 1 olan bir fonksiyonsa, $f$'nin üzerinde sabit olduğu, en büyük elemanı olmayan bir $H$ kümesi vardır. İspatınız 3 renk için de yürümelidir. Renklerin $k$ sayısı bir değişkense ne aksar (bkz. @ex:frag-pigeonhole)?
:::

::: exercise exr:soar-arithmetical-sets {level=2}
Aritmetik kümelerin, yani $\mathcal{L}_A$'nın bir formülünün $\mathbb{N}$'de tanımladığı kümelerin, $\mathsf{ACA}_0$'ın bir ω-modeli olduğunu ve $\mathsf{ACA}_0$'ın her ω-modelinin bunların hepsini içerdiğini gösterin.
:::

::: exercise exr:soar-separation {level=2}
$f$ ve $g$, bütün $i$ ve $j$'ler için $f(i) \ne g(j)$ olan fonksiyonlar olsun. $f$'nin bütün değerlerini içeren ve $g$'nin hiçbir değerini içermeyen bir $X$ kümesinin var olduğunu $\mathsf{WKL}_0$'da ispatlayın. $\mathsf{RCA}_0$ bunu ispatlar mı?
:::

::: exercise exr:soar-one-path {level=2}
$T$, tam olarak bir yolu olan, hesaplanabilir ve sonsuz bir 0-1 ağacı olsun. Bu yolun hesaplanabilir olduğunu gösterin. Programınız @thm:soar-kleene-tree teoreminin ağacı için nerede yürümez?
:::

::: exercise exr:soar-least-upper-bound {level=2}
$\mathsf{RCA}_0$ üzerinde $\mathsf{ACA}_0$ teorisinin şuna denk olduğunu gösterin: Gerçek sayılardan oluşan ve üst sınırı olan her dizinin bir en küçük üst sınırı vardır.
:::

::: exercise exr:soar-low-sets {level=3}
$X$ düşük olsun.

1. $X$'e göre hesaplanabilir sayılabilir olan her kümenin $\emptyset'$ kümesinden hesaplanabilir olduğunu gösterin.
2. $\emptyset'$ kümesine göre hesaplanabilir sayılabilir olan ve $\emptyset'$ kümesinden hesaplanabilir olmayan bir küme bulun. $X$'in durma probleminin üstünde olmadığı sonucunu yeniden çıkarın.
3. $\emptyset' \le_T X \oplus Y$ olduğunu varsayın. $Y$'nin $X$'ten hesaplanabilir olmadığını gösterin.
:::

::: exercise exr:soar-avoid {level=3}
$C$ hesaplanabilir olmayan bir küme, $T$ de hesaplanabilir ve sonsuz bir 0-1 ağacı olsun. $T$'nin $C \not\le_T P$ olan bir $P$ yolu olduğunu gösterin. *İpucu.* Ağacı @thm:soar-low-basis içindeki gibi inceltin. $e$ programı için şunu sorun: Bir $n$ için, $e$'nin en çok $|\sigma|$ adımda doğru $C(n)$ cevabını vermediği sonsuz sayıda $\sigma$ düğümü kalıyor mu? Böyle bir $n$ yoksa $C$'yi hesaplayın.
:::

::: exercise exr:soar-quarters {level=3}
Zayıf König lemmasını Heine-Borel teoreminden başka bir örtüyle ispatlayın. Her aralığı dört çeyreğe bölün. 0 basamağı ikinci çeyreği, 1 ise üçüncüyü alır. Örtüde, her düğümün aralığının ilk ve son çeyreği ile ağacın hemen dışındaki dizilerin aralıkları vardır. Bunların her biri iki yanda uzunluğunun dörtte biri kadar genişletilir. $T$'nin $m$. düzeyde bir düğümü varsa hangi nokta örtülmeden kalır? İkinci ve üçüncü çeyreğin ortak bir noktası vardır. O hâlde bir $x$ gerçek sayısını $\mathsf{RCA}_0$'da nasıl izlersiniz?
:::

::: exercise exr:soar-maximum {level=4 source=simpson2009}
$F$, @exr:soar-intermediate-value içindeki gibi verilen, $[0, 1]$ üzerinde sürekli bir fonksiyon olsun. Bütün $y$'ler için $F(y) \le F(x)$ olan bir $x$'in var olduğunu $\mathsf{WKL}_0$'da gösteriyoruz.

1. $\mathsf{RCA}_0$'da $m_k$, $a = i \cdot 2^{-\mu(k)}$ olmak üzere en büyük $F(a)$ olsun. $m_k$'lerin $|M - m_k| \le 2^{-k}$ olan bir $M$ limiti olduğunu ve bütün $y$'ler için $F(y) \le M$ olduğunu gösterin.
2. Bir $z$ gerçek sayısı için $z_j$, onun $j$ numaralı kesri olsun. $a_j$, $\rho$, $\sigma$'nın ilk $\mu(j)$ basamağından oluşmak üzere, $I_\rho$'nun sol ucu olsun. $T$, $\mu(j) \le |\sigma|$ olan bütün $j \le |\sigma|$'ler için $F(a_j)_j \ge M_j - 4 \cdot 2^{-j}$ olan bütün $\sigma$'ların kümesi olsun. $T$'nin sonsuz bir ağaç olduğunu gösterin.
3. Bir yol alın ve onun $x$ gerçek sayısı için $F(x) = M$ olduğunu gösterin.
4. Şimdi, $\mathsf{RCA}_0$ üzerinde, maksimum hakkındaki teoremin zayıf König lemmasını gerektirdiğini gösterin. *İpucu.* $T$'nin yolu olmasın ve $(a_i, b_i)$, @thm:soar-heine-borel teoreminin ispatındaki örtü olsun. $\sum_i 2^{-i} \max(0, \min(x - a_i, b_i - x))$ fonksiyonu her yerde pozitiftir. $T$ sonsuzsa en küçük bir değeri yoktur.
:::

::: exercise exr:soar-register-tree {level=2 compute=true}
@sec:soar-computing kısmının paketiyle, yazmaç programları için Kleene ağacının 0'dan 12'ye kadar olan düzeylerini listeleyin. 12. düzeyde hangi basamak serbesttir ve neden? 23. düzeyin kaç düğümü vardır? (`Level` 16. düzeyde durur, dolayısıyla düşünmeniz gerekir.)
:::

::: exercise exr:soar-lean-konig {level=3 lean=true}
`T : Set (List Bool)` olsun. Bütün `l ∈ T`'ler ve bütün `n`'ler için `l.take n ∈ T` olduğunu ve `T`'de her uzunlukta bir liste bulunduğunu varsayalım. Bütün `n`'ler için `List.ofFn (fun i : Fin n => P i) ∈ T` olacak biçimde bir `P : ℕ → Bool` fonksiyonunun var olduğunu Lean'de ispatlayın. *İpucu.* König lemması Mathlib'de, sıralamalar için, `exists_seq_covby_of_forall_covby_finite` adıyla vardır. Sonlu tiplerin bir dizisi için olan `exists_seq_forall_proj_of_forall_finite` biçimini burada kullanmak daha kolaydır.
:::
