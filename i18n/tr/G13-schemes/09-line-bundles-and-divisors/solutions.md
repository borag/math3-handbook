---
title: "Çözümler"
source: content/G13-schemes/09-line-bundles-and-divisors/solutions.md
source_hash: "9b3dde84"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lbd-opening
1. $w\bar{w} = 6$'dır. $D(3)$ üzerinde $3$ sayısı tersinirdir, dolayısıyla orada halkanın tamamı olan ideali üretir. $D(2)$ üzerinde $3 = w\bar{w}/2$'dir, dolayısıyla ideali $w$ üretir. İki üreteç $w = (w/3) \cdot 3$'ü sağlar. $D(6)$ üzerinde $w/3$ elemanı tersinirdir, çünkü $w$, $6$'yı böler.
2. $D(s)$ üzerinde $a = (sa)/s \in (b)$'dir, dolayısıyla $I_s = (b)$'dir. Bu serbesttir, çünkü $b \neq 0$'dır ve $A$ bir tamlık bölgesidir. Aynı yolla $D(t)$ üzerinde $I_t = (a)$'dır. $s + t = 1$ olduğundan $D(s)$ ve $D(t)$ kümeleri $\operatorname{Spec} A$'yı örter.
3. $D(x)$ ve $D(y)$ kümeleri düzlemi örtmez. Orijin eksiktir ve orada ideal için iki üreteç gerekir.
4. $D(3)$ üzerinde $w$ kesiti bir tabandır, dolayısıyla orada sıfırı yoktur. $D(2)$ üzerinde taban $2$'dir ve $w = (w/2) \cdot 2$'dir. Demek ki $w$'nin $\widetilde{P}$'yi üretmediği asallar tam olarak $D(2)$'nin, $w$'yi içeren asallarıdır. $A/(w) = \mathbb{Z}/6$ olduğundan $w$'yi iki asal, yani $(2, w)$ ve $(3, w)$ içerir. Bunlardan yalnızca $(3, w)$, $D(2)$'dedir.
:::

::: answer chk:lbd-picard
1. $\mathcal{O}_X \to \mathcal{L}$, $a \mapsto as$, morfizması saplar üzerinde örtendir. Rankı $1$ olan bir serbest modülün bir üreteci bir tabandır. Demek ki morfizma saplar üzerinde birebir örtendir.
2. İşaret $U_1$ üzerinde tersinir bir elemandır ve $e_1$ tabanını onunla değiştirebiliriz. Demek ki demet $\mathcal{O}(2)$'dir. $s_0 = -t^2s_1$ ve $s_1 \in \mathbb{Q}[t^{-1}]$ ile kesitler, $s_0$'ı $t$'de derecesi en çok $2$ olan bir polinom olan ikililerdir. Boyutu $3$ olan bir uzay oluştururlar.
3. İki grup da $0$'dır. $\operatorname{Spec}\mathbb{Z}/12$ uzayı iki açık noktadan oluşur ve bir tersinir demet bunların her birinin yakınında serbesttir. Bu, bütün uzay üzerinde tek bir taban verir. İkinci halka yereldir.
4. $\mathcal{O}(3)$'ün $x_0^3, x_1^3$ kesitleri $x_0, x_1$'in geri çekmeleridir ve $t$ geçiş fonksiyonu $t^3$ olur. Demek ki $f^\ast\mathcal{O}(1) = \mathcal{O}(3)$'tür ve $f^\ast$, $3$ ile çarpmadır.
:::

::: answer chk:lbd-height-one
1. $\mathbb{Z} = \bigcap_p \mathbb{Z}_{(p)}$'dir, çünkü sadeleştirilmiş bir kesir, ancak paydasını hiçbir asal bölmüyorsa bütün bu halkalardadır. $1/5$ sayısı, $\mathbb{Z}_{(5)}$ dışında hepsindedir.
2. $\mathbb{Z}[x]$ halkası normaldir ve $(5, x)$ asalının yüksekliği $2$'dir. Demek ki halka $\mathbb{Z}[x]$'tir.
3. Afin doğrunun bir kapalı noktasının koboyutu birdir. $1/t$ fonksiyonu $t = 0$ dışında regülerdir ve genişlemez.
4. $x \notin A$ olduğundan $xy$'nin $A/yA$'daki sınıfı $0$ değildir. $xy$'nin $x^2$, $x^3$, $y$ ve $xy$ ile çarpımları $x^3 \cdot y$, $x^4 \cdot y$, $xy \cdot y$ ve $x^2y \cdot y$'dir. Hepsi $yA$'dadır. Demek ki bu sınıfın sıfırlayanı $(x^2, x^3, y, xy)$ maksimal idealidir.
:::

::: answer chk:lbd-weil
1. $2V_+(y) - V_+(x) - V_+(x - z)$'dir ve $2 - 1 - 1 = 0$'dır.
2. $V(x - 2) + V(x + 2) - V(2) - V(3)$'tür. Dört eleman $\mathbb{Z}[x]$'in asal elemanlarıdır.
3. Bir doğrunun koboyutu $2$'dir, dolayısıyla $\operatorname{Cl}(U) = \mathbb{Z}$'dir. İkinci durumda bileşenlerin sınıfları $1$ ve $2$'dir ve $\operatorname{Cl}(U) = \mathbb{Z}/(1, 2) = 0$'dır.
4. $\ell^2/F$ fonksiyonu. $\mathbb{P}^2_k$ üzerindeki böleni $2V_+(\ell) - V_+(F)$'dir.
:::

::: answer chk:lbd-cartier
1. $t = x_1/x_0$ ve $s = 1/t$ olsun. Denklemler $U_0$ üzerinde $t - 1$, $U_1$ üzerinde $s - 1$'dir. Ortak kısımda $(t - 1)/(s - 1) = -t$ tersinirdir. Demet $\mathcal{O}(1)$'dir.
2. $t^{-n}k[t]$'dir.
3. Yalnızca $x + y$. $xy = 0$ olduğundan $x$ ve $y$ elemanları sıfır bölendir. $(x + y)g = 0$ ise $g$ her iki doğru üzerinde $0$'dır ve halka indirgenmiştir, dolayısıyla $g = 0$'dır.
4. $Z(x_0)$ bir doğrudur. $Z(x_0x_1^2)$ bu doğrunun ve $x_1^2 = 0$ çift katlı doğrusunun birleşimidir. $x_1 = 0$ olan her noktada indirgenmiş değildir. Buna iki doğrunun ortak noktası da dahildir: orada $a, b$ afin koordinatlarıyla halka $k[a, b]/(ab^2)$'dir ve $ab$ nilpotenttir ve $0$ değildir.
:::

::: answer chk:lbd-factorial
1. $M = V(v, w)$ ile, simetri gereğince $\operatorname{div} v = 2M$ ve ayrıca $\operatorname{div} w = L + M$'dir. Demek ki iki taraf da $2L + 2M$'dir.
2. Nokta tepe noktasıdır. Öteki noktalarda $L$ tek bir denklemle verilir. Tensör çarpımının tepe noktasındaki lifinin boyutu $2 \cdot 2 = 4$'tür. Demek ki $2L$ bir Cartier böleni olduğu hâlde tensör çarpımı tersinir değildir. $2L$'nin ideali $(u)$'dur. Tensör çarpımının koordinat halkasındaki görüntüsü $(u, w)^2 = u \cdot (u, v, w)$'dir ve bu, tepe noktasında $(u)$'dan küçüktür.
3. $\operatorname{Pic}(\mathbb{A}^n_k)$, $\operatorname{Cl}(\mathbb{A}^n_k) = 0$'ın bir alt grubudur. Tepe noktasının koboyutu $2$'dir, dolayısıyla $\operatorname{Cl}(X \setminus \{\text{tepe noktası}\}) = \operatorname{Cl}(X) = \mathbb{Z}/2$'dir. Tepe noktasının dışında yerel halkalar düzenlidir, dolayısıyla faktöriyeldir. Demek ki $\operatorname{Pic}$ ve $\operatorname{Cl}$ orada uyuşur. Bu doğrudan da görülebilir, çünkü $A_u = k[u, u^{-1}, w]$ ve $A_v = k[v, v^{-1}, w]$'de çarpanlama tek türlüdür.
4. $\mathfrak{m} = (t^2, t^3)$ maksimal ideali için $\mathfrak{m}/\mathfrak{m}^2$'nin boyutu $2$'dir, dolayısıyla $\mathfrak{m}$ esas değildir. $A$ halkası bir tamlık bölgesidir, dolayısıyla $t^2$ ve $t^3$ sıfır bölen değildir. $A/t^2A$ halkasının tabanı $1, t^3$, $A/t^3A$'nınki ise $1, t^2, t^4$'tür. Demek ki boyutlar $2$ ve $3$'tür.
:::

::: answer chk:lbd-maps
1. $(x_0 : x_1) \mapsto (x_0^2 : x_0x_1 : x_1^2)$'dir; bu, $y_0y_2 = y_1^2$ koniği üzerine bir kapalı daldırmadır. $y_0 - y_2$'nin geri çekmesi $x_0^2 - x_1^2 = (x_0 - x_1)(x_0 + x_1)$'dir. Demek ki bölen $(1 : 1) + (1 : -1)$'dir. Karakteristik $2$'de bu $2(1 : 1)$'dir.
2. Birim dönüşüm için $(\mathcal{O}(1); x_0, \dots, x_n)$'yi alın. Sabit morfizma için $(\mathcal{O}_X; 1, 0, \dots, 0)$'ı alın.
3. Koşul $\gcd(f, g) = 1$'dir. Morfizmalar ancak ve ancak $(f', g') = \pm(f, g)$ ise aynıdır, çünkü $\mathcal{O}$'nun otomorfizmaları $\pm 1$'dir.
4. Bir taban $x_0x_1, x_0x_2, x_1x_2$'dir. En az iki koordinatın $0$ olduğu yerlerde birlikte sıfır olurlar. Demek ki taban noktaları verilen üç noktadır.
:::

::: answer chk:lbd-ample
1. Bir afin şema üzerinde her kuazi koherent demet global üreteçlidir. Demek ki $\mathcal{O}_X$ boldur. Çok boldur da: bir $X \to \mathbb{A}^N_k = U_0 \subset \mathbb{P}^N_k$ kapalı daldırması vardır ve $\mathcal{O}(1)$, $U_0$ üzerinde aşikârdır.
2. Birinci iddia, $\mathcal{M}$ koherent demeti için tanımdır. $\mathcal{F} = \mathcal{O}_X$ için $\mathcal{L}^n$ demetleri büyük $n$'ler için global üreteçlidir. İkisi için aynı $n$'yi alın. O zaman $\mathcal{M} \cong (\mathcal{L}^n \otimes \mathcal{M}) \otimes (\mathcal{L}^n)^{-1}$'dir.
3. $X$'in Noether olduğunu ve her $B_i$'nin $A$ üzerinde sonlu sayıda üreteci olduğunu verir. Bu olmadan sonsuz sayıda $t_{ij}$ kesiti gerekirdi.
4. Bütün $d$'ler için. Şema bir noktadır, dolayısıyla $\mathcal{O}(d) \cong \mathcal{O}$'dur.
:::

::: answer chk:lbd-blow-up
1. Birinci ideal $(p, pq) = (p)$, üçüncüsü $(pq)$'dur. Bu iki morfizma patlatma üzerinden geçer. İkinci ideal $(p, q^2)$ orijinde esas değildir, çünkü $p$ ve $q^2$, $(p, q^2)/(p, q)(p, q^2)$'de doğrusal bağımsızdır.
2. $(x)$ ideali nilpotenttir, dolayısıyla patlatma boştur.
3. İspat $T \setminus f^{-1}(Z)$'yi kullanır, bu ise o zaman boştur. $T = \operatorname{Spec} k$ ve düzlemin orijini için $E$'nin her rasyonel noktası $b \circ g = f$ olan bir $g$ morfizması verir.
4. İdeal $(t, t(t + 1)) = (t)$'dir, dolayısıyla $s = t + 1$'dir. Kaldırma $t \mapsto (x, s) = (t, t + 1)$'dir. $t = 0$'da bu, $E$'nin $s = 1$ noktası, yani $y = x$ teğetinin yönüdür.
:::

::: answer chk:lbd-computing
1. Form $\mathbb{F}_2$ üzerinde indirgenemezdir, dolayısıyla derece $2$'dir. $(x_0^2 + x_0x_1 + x_1^2)/x_0^2$ fonksiyonunun bu noktada mertebesi $1$ olan bir sıfırı ve $(0 : 1)$'de mertebesi $2$ olan bir kutbu vardır.
2. $P_{\pm} = (\pm 1, 0)$ olsun. O zaman $\operatorname{div} y = P + P_+ + P_- - 3Q$'dur. $x$ için olduğu gibi $\operatorname{div}(x - 1) = 2P_+ - 2Q$'dur, dolayısıyla ikinci bölen $2P_+ - 2P$'dir.
3. $U$'nun halkası, $t_i = x_i/x_0$ ile $k[t_1, t_1^{-1}, \dots, t_n, t_n^{-1}]$'dir ve tersinir elemanları sabitlerle tek terimlilerin çarpımlarıdır. Satırlar, $\epsilon_0, \dots, \epsilon_n$, $\mathbb{Z}^{n + 1}$'in standart tabanı olmak üzere, $i = 1, \dots, n$ için $\epsilon_i - \epsilon_0$'dır. Bölüm grubu, koordinatların toplamı yoluyla, $\mathbb{Z}$'dir.
4. Elemanların en büyük ortak böleni $2$, determinant ise $-8$'dir. Demek ki grup $\mathbb{Z}/2 \oplus \mathbb{Z}/4$'tür.
:::

## Alıştırmalar

::: solution exr:lbd-number
Bölen $2(2) + (3) - (5) - (7)$'dir. Bölen yalnızca $\mathbb{Z}$'nin tersinir elemanları olan $\pm 1$ için $0$'dır.
:::

::: solution exr:lbd-line-function
Bölen $(0 : 1) + (1 : 0) - 2(1 : -1)$'dir. Üç nokta her karakteristikte farklıdır. Derece $1 + 1 - 2 = 0$'dır.
:::

::: solution exr:lbd-cubic
Sınıf, $\deg : \operatorname{Cl}(\mathbb{P}^2_k) \cong \mathbb{Z}$ altında $3$'tür. $\ell_i$, $L_i$'nin denklemi ise $\operatorname{div}(F/(\ell_1\ell_2\ell_3)) = C - L_1 - L_2 - L_3$'tür.
:::

::: solution exr:lbd-two-lines
Bir doğrunun sınıfı $1$'dir ve @prop:lbd-open gereğince sınıf grubu $\mathbb{Z}/(1, 1) = 0$'dır. Tersinir bir $f$'nin $\mathbb{P}^2_k$ üzerindeki böleni, $a + b = 0$ olmak üzere $aL_1 + bL_2$'dir. Demek ki $f$ ve $(\ell_1/\ell_2)^a$'nın bölenleri aynıdır ve oranları bir sabittir. Tersinir elemanlar, $c \in k^\times$ ve $a \in \mathbb{Z}$ olmak üzere $c(\ell_1/\ell_2)^a$'lardır.
:::

::: solution exr:lbd-square
1. $P^2 = (4, 2w, w^2)$ ve $w^2 = -4 + 2\sqrt{-5} = 2(-2 + \sqrt{-5})$'tir. Demek ki $P^2 = 2 \cdot (2, w, -2 + \sqrt{-5})$'tir. İkinci ideal $w - (-2 + \sqrt{-5}) = 3$'ü ve $2$'yi içerir, dolayısıyla $1$'i içerir. Bu yüzden $P^2 = (2)$'dir.
2. $g^2 = w^2/4 = (-2 + \sqrt{-5})/2$'dir. $v_2 = 2$ sayısı $D(2)$ üzerinde tersinirdir. $v_3 = -2 + \sqrt{-5}$ elemanı $D(3)$ üzerinde tersinirdir, çünkü $v_3 \cdot (-2 - \sqrt{-5}) = 9$'dur. @prop:lbd-transition gereğince bu, yine $\widetilde{P} \otimes \widetilde{P}$'nin aşikâr olduğu anlamına gelir.
:::

::: solution exr:lbd-quadric-class
$X$ çarpım, $F_1 = \{\infty\} \times \mathbb{P}^1_k$ ve $F_2 = \mathbb{P}^1_k \times \{\infty\}$ olsun. $X$ şeması dört düzlemle örtülür ve bir tamlık şemasıdır. $F_1 \cup F_2$'nin tümleyeni $\operatorname{Spec} k[s, t]$ düzlemidir. Sınıf grubu $0$'dır ve tersinir elemanları sabitlerdir. @prop:lbd-class-open gereğince $\operatorname{Cl}(X) = \mathbb{Z}F_1 \oplus \mathbb{Z}F_2$'dir.

$\Delta$ köşegeni düzlem üzerinde $s = t$'dir. $s - t$ fonksiyonunun $F_1$ boyunca mertebesi $1$ olan bir kutbu vardır: $s' = 1/s$ ile bu fonksiyon $(1 - s't)/s'$'dür ve $1 - s't$, $F_1$ üzerinde özdeş olarak $0$ değildir. Aynısı $F_2$ için de geçerlidir. Demek ki $\operatorname{div}(s - t) = \Delta - F_1 - F_2$'dir ve $\Delta$'nın sınıfı $(1, 1)$'dir.
:::

::: solution exr:lbd-open-affine-space
@prop:lbd-open gereğince $\operatorname{Cl}(\mathbb{A}^n_k) = 0 \to \operatorname{Cl}(U)$ dönüşümü örtendir. @thm:lbd-factorial gereğince $\operatorname{Pic}(U)$, $\operatorname{Cl}(U)$'nun bir alt grubudur. Kapalı alt şemalar için iddia yanlıştır. $\mathbb{A}^3_k$'deki kuadrik koninin sınıf grubu $\mathbb{Z}/2$'dir.

Picard grubu da $0$'dan farklı olabilir. $\operatorname{char} k \neq 2$ ve $g = x^3 - x$ olsun. $A = k[x, y]/(y^2 - g)$ halkası, boyutu $1$ olan normal bir tamlık bölgesidir (@exr:mph-normal-double-cover), dolayısıyla bir Dedekind bölgesidir. O zaman $(x, y)$ maksimal ideali tersinirdir. $a, b \in k[x]$ olmak üzere $a + by$'nin onu ürettiğini varsayın. O zaman $A/(a + by)$'nin $k$ üzerindeki boyutu $1$'dir. Bu boyut, $a + by$ ile çarpmanın $a^2 - b^2g$ determinantının derecesidir. Ama $a^2$'nin derecesi çift sayıdır, $b^2g$'nin derecesi ise tek sayıdır ve en az $3$'tür ya da $b^2g$, $0$'dır. Demek ki derece çift sayıdır ya da en az $3$'tür; bu bir çelişkidir.
:::

::: solution exr:lbd-two-sections
$x_0^2$ ve $x_1^2$ kesitleri $\mathcal{O}(2)$'yi üretir, çünkü $U_0$ ve $U_1$ üzerinde tabandırlar. Morfizma $(x_0 : x_1) \mapsto (x_0^2 : x_1^2)$, $U_0$ üzerinde ise $t \mapsto t^2$ dönüşümüdür. $k[t]$ halkası $k[t^2]$ üzerinde tamdır, dolayısıyla $U_0 \to U_0$ örtendir. Aynısı $U_1$ için de geçerlidir. Görüntü $\mathbb{P}^1_k$'dir.

$x_0^2$ ve $x_0x_1$ kesitleri $(0 : 1)$'de birlikte sıfır olur ve üretmez. Bu taban noktasının dışında $(x_0^2 : x_0x_1) = (x_0 : x_1)$'i verirler. Bu, $U_0$'ın içermesidir ve görüntüsü $U_0$'dır. $\mathbb{P}^1_k$'nin birim dönüşümüne genişler; bu ise başka bir aileye, $(\mathcal{O}(1); x_0, x_1)$'e aittir. $x_0x_1$ ve $x_1^2$ için koordinatların yerlerini değiştirin.
:::

::: solution exr:lbd-segre
Çarpım üzerinde $\mathcal{O}(1, 1) = p^\ast\mathcal{O}(1) \otimes q^\ast\mathcal{O}(1)$ olsun. $x_iy_j$ kesitleri onu üretir, çünkü $x_iy_j$, $U_i \times U_j$ üzerinde bir tabandır. Segre gömmesi orada $(x_ky_l)/(x_iy_j)$ oranlarıyla verilir. @thm:lbd-maps gereğince bu ailenin morfizmasıdır ve $\mathcal{O}(1)$'in geri çekmesi $\mathcal{O}(1, 1)$'dir. Aynı yolla Veronese gömmesi, derecesi $d$ olan bütün tek terimlilerle $\mathcal{O}(d)$'nin morfizmasıdır. Demek ki $\mathcal{O}(1)$'in geri çekmesi $\mathcal{O}(d)$'dir.

$\sum_e c_ez_e = 0$ hiperdüzleminin geri çekmesi $\sum_e c_ex^e$ formunun sıfır şemasıdır. Tek terimliler doğrusal bağımsız olduğundan bu form $0$ değildir. Derecesi $d$ olan her $F \neq 0$ formu ortaya çıkar. Demek ki geri çekmeler, $d$ sınıfının bütün efektif bölenleridir.
:::

::: solution exr:lbd-random-functions
1. `examples/G13/divisors` içindeki `Zeros` fonksiyonu bir polinomu, derecelerine göre sırayla, bütün monik polinomlara böler. Demek ki bulduğu her bölen indirgenemezdir. $\infty$'daki mertebe $\deg g - \deg f$'dir. `TestLine` testi mertebelerle noktaların derecelerinin çarpımlarını toplar ve bütün ikililer için $0$ bulur.
2. $\mathbb{F}_2$ üzerinde $f/g = 1/(t^2 + t + 1)$ olsun. Mertebeler, derecesi $2$ olan tek bir noktada $-1$ ve $\infty$'da $2$'dir. Toplamları $1$'dir.
3. Sabit tutulan bir $a \in \mathbb{F}_p$ için, bu polinomların uzayından $\mathbb{F}_p$'ye giden $f \mapsto f(a)$ dönüşümü doğrusal ve örtendir. Demek ki bütün $f$'lerin $1/p$'lik kısmı $a$'da sıfır olur. $p$ tane $a$ elemanı üzerinden toplam $1$'dir. $0$ polinomu olmadan yapılan testte ortalamalar $p = 2, 3, 5$ için $0.970$, $0.965$ ve $0.995$'ti.
:::

::: solution exr:lbd-lean
Mathlib'de mertebe, değerleri `ℕ∞`'da olan toplamsal bir değerleme olan `IsDiscreteValuationRing.addVal R`'dir. Birinci ispat kütüphanenin lemmasıdır.

```lean
import Mathlib.RingTheory.DiscreteValuationRing.Basic

open IsDiscreteValuationRing

example {R : Type*} [CommRing R] [IsDomain R] [IsDiscreteValuationRing R]
    (a b : R) : addVal R (a * b) = addVal R a + addVal R b :=
  addVal_mul

example {R : Type*} [CommRing R] [IsDomain R] [IsDiscreteValuationRing R]
    {a b ϖ : R} (hϖ : Irreducible ϖ) (ha : a ≠ 0) (hb : b ≠ 0) :
    addVal R (a * b) = addVal R a + addVal R b := by
  obtain ⟨m, u, rfl⟩ := eq_unit_mul_pow_irreducible ha hϖ
  obtain ⟨n, v, rfl⟩ := eq_unit_mul_pow_irreducible hb hϖ
  have h : (u : R) * ϖ ^ m * (v * ϖ ^ n) = ((u * v : Rˣ) : R) * ϖ ^ (m + n) := by
    push_cast; ring
  rw [h, addVal_def' (u * v) hϖ, addVal_def' u hϖ, addVal_def' v hϖ]
  push_cast; rfl
```

İkinci ispat kâğıt üzerindekidir: $a = u\varpi^m$ ve $b = v\varpi^n$, $ab = uv\varpi^{m + n}$'yi verir. $a$ ya da $b$, $0$ ise iki taraf da $\infty$'dur.
:::

::: solution exr:lbd-cone-n
1. $A$'da $uv$'nin yerine $w^n$ koyabiliriz. Demek ki $i, c \geq 0$ olan $u^iw^c$ ve $v^iw^c$ elemanları $A$'yı gerer. $c \geq n$ olan her $w^c$'yi $(uv)^qw^r$ olarak yazarız, dolayısıyla $0 \leq r < n$ olan $u^av^bw^r$ elemanları $A$'yı gerer. Görüntüleri $s^{na + r}t^{nb + r}$'dir. Bu tek terimliler farklı $(a, b, r)$'ler için farklıdır, çünkü $r$, $s$'nin üssünün $n$ modülünde kalanıdır ve o zaman $a$ ile $b$ de belirlidir. Demek ki dönüşüm birebirdir. Görüntü, $a \equiv b \pmod n$ olan $s^at^b$ tek terimlilerinin bileşimlerinden oluşur.
2. $s^at^b$'ye $\mathbb{Z}/n$'de $a - b$ derecesini verin. Bu, $k[s, t]$'yi bir dereceli halka yapar ve $A$ onun derecesi $0$ olan parçasıdır. $f$, $A$'nın kesirler cisminde ve $A$ üzerinde tam olsun. O zaman $f$, $k[s, t]$ üzerinde tamdır, dolayısıyla $f \in k[s, t]$'dir. $g, h \in A$, $h \neq 0$ ile $f = g/h$ yazın. $f$'nin $f_i$ parçaları için $hf = g$ denklemi $i \neq 0$ için $hf_i = 0$'ı verir. Demek ki $i \ne 0$ için $f_i = 0$ ve $f \in A$'dır. Karakteristiğin bir rolü yoktur.
3. $A/(u, w)$ halkası $k[v]$'dir, dolayısıyla $\mathfrak{p} = (u, w)$ asaldır. $w^n = uv$ olduğundan $(u)$ üzerinde minimaldir. Demek ki $L = V(\mathfrak{p})$ bir asal bölendir ve $V(u)$'daki biricik asal bölendir. $A_{\mathfrak{p}}$'de $v$ elemanı tersinirdir ve $u = w^n/v$'dir. Demek ki $w$ maksimal ideali üretir, $v_L(w) = 1$ ve $v_L(u) = n$'dir. Bu yüzden $\operatorname{div} u = nL$ ve simetri gereğince $\operatorname{div} v = nM$'dir. $n\operatorname{div} w = \operatorname{div} u + \operatorname{div} v$'den $\operatorname{div} w = L + M$'yi elde ederiz.

   $D(w)$ üzerinde $u$ elemanı, $w^n$'yi böldüğü için tersinirdir ve $v = w^n/u$'dur. Demek ki $A_w = k[u, u^{-1}, w, w^{-1}]$, tersinir elemanları $cu^aw^b$'ler olan bir tek türlü çarpanlama bölgesidir. @prop:lbd-class-open gereğince $\operatorname{Cl}(\operatorname{Spec} A)$, $nL$ ve $L + M$ modülünde $\mathbb{Z}L \oplus \mathbb{Z}M$'dir. $\mathbb{Z}/n$'ye giden $aL + bM \mapsto a - b$ homomorfizması örtendir. Çekirdeğini $nL$ ve $L + M$ üretir, çünkü $aL + bM = (a - b)L + b(L + M)$'dir. Demek ki grup $\mathbb{Z}/n$'dir.
:::

::: solution exr:lbd-ample-quadric
$a, b \geq 0$ olsun. $x_0^a, x_1^a$'nın $y_0^b, y_1^b$ ile çarpımları $\mathcal{O}(a, b)$'yi üretir. Tersine, $\mathcal{O}(a, b)$ global üreteçli olsun. Bir $x$ rasyonel noktası için $\{x\} \times \mathbb{P}^1_k$ kapalı alt şemasına kısıtlaması $\mathcal{O}(b)$'dir ve global üreteçlidir. Demek ki $b \geq 0$ ve simetri gereğince $a \geq 0$'dır.

$a, b > 0$ olsun. $\mathbb{P}^1_k \to \mathbb{P}^a_k$ ve $\mathbb{P}^1_k \to \mathbb{P}^b_k$ Veronese gömmeleri çarpımların bir kapalı daldırmasını verir. Ardından Segre gömmesini uygulayın. @exr:lbd-segre gereğince $\mathcal{O}(1)$'in bileşke altındaki geri çekmesi $\mathcal{O}(a, b)$'dir. Demek ki $\mathcal{O}(a, b)$, $k$'ye göre çok boldur ve @thm:lbd-ample gereğince boldur.

$\mathcal{O}(a, b)$ bol olsun. @lem:lbd-ample-rules gereğince $\{x\} \times \mathbb{P}^1_k$'ye kısıtlaması olan $\mathcal{O}(b)$ boldur. Demek ki @ex:lbd-ample-pn gereğince $b > 0$ ve simetri gereğince $a > 0$'dır.
:::

::: hint exr:lbd-cusp
$k(t)$ sabit demetinin iki alt demeti arasındaki bir izomorfizma, bir $f$ fonksiyonuyla çarpmadır. Bu fonksiyon $\mathbb{P}^1_k$'nin $t = 0$ dışındaki noktalarında neyi, $c$'de neyi sağlamalıdır? 3\. madde için $\mathcal{L}$'yi $\nu_\ast\nu^\ast\mathcal{L}$'nin içine gömün ve tersinir elemanlar üzerindeki $g \mapsto g'(0)/g(0)$ homomorfizmasını kullanın.
:::

::: solution exr:lbd-cusp
1. $D_+(z)$ üzerinde $C$'nin halkası $k[x, y]/(y^2 - x^3) \cong k[t^2, t^3]$'tür. $D_+(y)$ üzerinde eğri $z = x^3$, yani koordinatı $x = 1/t$ olan bir doğrudur. $C$'nin $y = 0$ olan noktalarında $x = 0$'dır, dolayısıyla $D_+(y) \cap C = C \setminus \{c\}$'dir ve $\nu$ onun üzerinde bir izomorfizmadır. $\mathcal{O}_{C, c}$ halkası, $f, h \in k[t^2, t^3]$ ve $h(0) \neq 0$ olan $f/h$'lerden oluşur. O zaman $f'(0) = h'(0) = 0$, dolayısıyla $(f/h)'(0) = 0$'dır. Tersine, $f, h \in k[t]$, $h(0) = 1$ ve $g'(0) = 0$ ile $g = f/h$ olsun. $f$ ve $h$'yi $1 - h'(0)t$ ile çarpın. Yeni $h$'nin birinci dereceden terimi yoktur, yeni $f = gh$'nin de yoktur. Demek ki ikisi de $k[t^2, t^3]$'tedir.
2. $C$ şeması bir tamlık şemasıdır ve $P_a$'da düzenlidir. Demek ki $P_a$ bir efektif Cartier bölenidir ve $[a]$, $t = a$ noktasının böleni olmak üzere $\nu^\ast\mathcal{O}_C(P_a) \cong \mathcal{O}_{\mathbb{P}^1}([a])$'dır. Bir $\mathcal{O}_C(P_a) \to \mathcal{O}_C(P_b)$ izomorfizması, bir $f \in k(t)^\times$ ile çarpmadır. Bu, $c$ dışındaki noktalarda, $f$'nin $\mathbb{P}^1_k$ üzerindeki böleninin, $0$ noktasının bir katı farkıyla, $a$ noktası eksi $b$ noktası olduğunu gösterir. $c$'de iki demet de $\mathcal{O}_{C, c}$'dir, dolayısıyla $f$, $\mathcal{O}_{C, c}$'nin tersinir bir elemanıdır ve $0$ geçmez. Demek ki $a \neq b$ için $f = \lambda(t - a)/(t - b)$'dir; burada $\infty$ içeren bir çarpan yazılmaz. O zaman, $1/\infty = 0$ ile, $f'(0)/f(0) = -1/a + 1/b$'dir. $a \ne b$ için bu $0$ değildir; bu ise $f \in \mathcal{O}_{C, c}$ ile çelişir.

   $\mathcal{O}_C(P_a)$ demetlerinin derecesi $1$'dir. Demek ki derece, $\operatorname{Pic}(C)$'den $\mathbb{Z}$'ye örten bir homomorfizmadır. $\mathcal{O}_C(P_1) \otimes \mathcal{O}_C(P_\infty)^\vee$'nin sınıfı onun çekirdeğindedir ve $0$ değildir. $\mathbb{Z}$'den $\mathbb{Z}$'ye örten bir homomorfizma birebirdir. Demek ki $\operatorname{Pic}(C) \not\cong \mathbb{Z}$'dir. Bu, $k = \mathbb{F}_2$ için de işler.
3. $\mathcal{L}$'nin derecesi $0$ olsun ve bir $\nu^\ast\mathcal{L} \cong \mathcal{O}_{\mathbb{P}^1}$ izomorfizmasını sabit tutun. Birebir $\mathcal{O}_C \to \nu_\ast\mathcal{O}_{\mathbb{P}^1}$ dönüşümünün $\mathcal{L}$ ile tensör çarpımı $\mathcal{L}$'yi $\nu_\ast\nu^\ast\mathcal{L} \cong \nu_\ast\mathcal{O}_{\mathbb{P}^1}$'in içine gömer. $c$'nin dışında görüntü onun tamamıdır. $c$'de görüntü $g\mathcal{O}_{C, c}$'dir ve $g$, $R = k[t]_{(t)}$ modülünü $R$ üzerinde üretir. Demek ki $g$, $R$'nin, $\mathcal{O}_{C, c}$'nin tersinir elemanları çarpanıyla biricik olan tersinir bir elemanıdır. Başka bir $\nu^\ast\mathcal{L} \cong \mathcal{O}$ izomorfizması $g$'yi bir sabit çarpanla değiştirir. Tersine, $R$'nin tersinir her $g$ elemanı böyle bir demet verir. Tersinir elemanların çarpımı tensör çarpımına aittir. Demek ki derecenin çekirdeği $R^\times/\mathcal{O}_{C, c}^\times$'tir. Çarpımın türevi kuralı gereğince $g \mapsto g'(0)/g(0)$ dönüşümü bir $R^\times \to k$ homomorfizmasıdır. $g = 1 + \beta t$ gereğince örtendir ve 1. madde gereğince çekirdeği $\mathcal{O}_{C, c}^\times$'tir.
:::

::: solution exr:lbd-point-ideal
1. $\mathfrak{m}$, $k[x, y]$'nin bir maksimal ideali olsun. Yüksekliği $2$'dir. $\mathfrak{m}$ tersinir olsaydı $\mathfrak{m}$, $\mathfrak{m}$'deki yerelleştirmede bir esas ideal üretirdi. @thm:kpit-principal gereğince yüksekliği en çok $1$ olurdu.
2. $\widetilde{X}$ şeması iki düzlemle örtülür. Demek ki yerel faktöriyel bir tamlık şemasıdır ve $\operatorname{Pic} = \operatorname{Cl}$'dir. $E$ böleni $\mathbb{P}^1_k$'dir ve bu bir tamlık şemasıdır. $E$'nin tümleyeni, orijini çıkarılmış düzlemdir. Sınıf grubu $0$'dır ve tersinir elemanları sabitlerdir. @prop:lbd-class-open gereğince grup, bağıntısız $\mathbb{Z}E$'dir.
3. $C$, derecesi $i$ olan $f_i$ formlarıyla ve $f_m \neq 0$, $m \geq 1$ ile $f = f_m + f_{m + 1} + \cdots$ ile verilsin. $y = sx$ olan parça üzerinde geri çekme $x^m(f_m(1, s) + xf_{m + 1}(1, s) + \cdots)$'dır ve $f_m(1, s) \neq 0$'dır. Demek ki $b^{-1}(C) = mE + C'$'dür ve $C'$, $E$'yi içermez. Koşul $m = 1$'dir: $f$'nin doğrusal kısmı $0$ değildir. Bunlar orijinde düzenli olan eğrilerdir.
:::

::: hint exr:lbd-constant-maps
$\varphi^\ast\mathcal{O}(1)$ için hangi $\mathcal{O}(d)$ demetleri olanaklıdır? $\mathbb{P}^n_k$'de boş kümeyi betimlemek için kaç denklem gerekir?
:::

::: solution exr:lbd-constant-maps
Bir $d \in \mathbb{Z}$ için $\varphi^\ast\mathcal{O}(1) \cong \mathcal{O}(d)$'dir (@cor:lbd-pic-pn). Koordinatların geri çekmeleri $S = k[x_0, \dots, x_n]$'de derecesi $d$ olan $F_0, \dots, F_m$ formlarıdır ve $\mathcal{O}(d)$'yi üretirler. Demek ki $d \geq 0$'dır.

$d > 0$ olduğunu varsayın. $\mathbb{P}^n_k$'nin hiçbir noktası $F_i$'lerin ortak bir sıfırı değildir. @lem:prj-radical gereğince her $x_j$'nin bir kuvveti $I = (F_0, \dots, F_m)$'dedir. $I \subseteq S_+ = (x_0, \dots, x_n)$ olduğundan $S_+$ asalı $I$ üzerinde minimaldir. @thm:kpit-height gereğince yüksekliği en çok $m + 1 \leq n$'dir. Ama yüksekliği $n + 1$'dir; bu bir çelişkidir.

Demek ki $d = 0$'dır ve $F_i$'ler, en az biri $0$'dan farklı olan $c_i$ sabitleridir. @thm:lbd-maps gereğince $\varphi$, $\mathbb{P}^n_k \to \operatorname{Spec} k$ ile $(c_0 : \dots : c_m)$ rasyonel noktasının bileşkesidir.
:::

::: solution exr:lbd-two-origins
1. $U_i \cong \operatorname{Spec} k[t]$ ve $U_1 \cap U_2 = \operatorname{Spec} k[t, t^{-1}]$ ile, birim dönüşümle yapıştırılmış $X = U_1 \cup U_2$ olsun. $k[t]$ bir esas ideal bölgesi olduğundan bir tersinir demet her $U_i$ üzerinde serbesttir. Demek ki tersinir bir $g_{12} = \lambda t^d$ elemanıyla verilir. $U_1$ ve $U_2$ üzerindeki tersinir elemanlar sabitlerdir. @prop:lbd-transition gereğince izomorfizma sınıfını $d$ belirler, her $d$ ortaya çıkar ve tensör çarpımı $d$'leri toplar. Demek ki $\operatorname{Pic}(X) \cong \mathbb{Z}$'dir.
2. $\mathcal{O}_X(o_1)$ demetinin $U_1$ üzerindeki tabanı $e_1 = t^{-1}$, $U_2$ üzerindeki tabanı $e_2 = 1$'dir. Demek ki $e_2 = te_1$ ve $d = 1$'dir. Aynı yolla $\mathcal{O}_X(o_2)$ için $d = -1$'dir. Bu, $\operatorname{div} t = o_1 + o_2$ ile uyumludur.
3. Sayısı $d$ olan demetin kesitleri, $s_1 = t^ds_2$ olan $(s_1, s_2)$ polinom ikilileridir. $d > 0$ için her $s_1$, $o_1$'de, $d < 0$ için ise her $s_2$, $o_2$'de sıfır olur. Demek ki yalnızca $\mathcal{O}_X$ global üreteçlidir. Hiçbir $\mathcal{L}$ demeti bol değildir: $\mathcal{L}$'nin sayısı $d$, $\mathcal{F}$'ninki $e$ olsun. O zaman $\mathcal{F} \otimes \mathcal{L}^n$'nin sayısı $e + nd$'dir. $e = 1$ ve $d = 0$ için bu hiçbir zaman $0$ değildir, $d \ne 0$ için ise en çok bir $n$ için $0$'dır.
:::

::: hint exr:lbd-claborn
1\. madde ve $\mathfrak{p} \in T$ için $x \notin A$ olan bir $x \in \mathfrak{p}^{-1}$ alın. O zaman $x\mathfrak{p}$, $A$'nın bir idealidir. Neden $\mathfrak{p}$'nin içinde değildir? 2\. madde ve $y \in J$ için $ay \in A$ olan bütün $a \in A$'ların idealini ele alın.
:::

::: solution exr:lbd-claborn
1-3. maddeler yalnızca A7'yi kullanır. 4\. maddenin başındaki ifade kaynaktan alınmıştır ve onu ispatlamıyoruz.

1. $\mathfrak{p} \notin T$ olsun. O zaman $B \subseteq A_{\mathfrak{p}}$'dir, dolayısıyla $\mathfrak{p}B \subseteq \mathfrak{p}A_{\mathfrak{p}}$, $1$'i içermez. $\mathfrak{p} \in T$ olsun. $\mathfrak{p}^{-1} \neq A$ olduğundan $x \notin A$ olan bir $x \in \mathfrak{p}^{-1}$ vardır. Tek türlü çarpanlama gereğince bütün $\mathfrak{q} \neq \mathfrak{p}$'ler için $v_{\mathfrak{q}}(x) \geq 0$'dır. Demek ki $x \in B$ ve $v_{\mathfrak{p}}(x) = -1$'dir. $A$'nın $x\mathfrak{p}$ ideali $\mathfrak{p}$'nin içinde değildir, çünkü $v_{\mathfrak{p}} = 0$ olan bir eleman içerir. Demek ki $x\mathfrak{p} + \mathfrak{p} = A$ ve $a, a' \in \mathfrak{p}$ ile $1 = xa + a'$'dür. Bu, $\mathfrak{p}B$'nin bir elemanıdır.
2. $y \in J$ ve $\mathfrak{a} = \{a \in A : ay \in A\}$ olsun. Bu ideal, $v_{\mathfrak{p}}(y) < 0$ olan $\mathfrak{p}$'ler üzerinden $\mathfrak{p}^{-v_{\mathfrak{p}}(y)}$ kuvvetlerinin çarpımıdır ve bunların hepsi $T$'dedir. 1\. madde gereğince $\mathfrak{a}B = B$'dir. Demek ki $a_i \in \mathfrak{a}$ ve $b_i \in B$ ile $1 = \sum a_ib_i$ ve $a_iy \in J \cap A$ ile $y = \sum (a_iy)b_i$'dir. Bu yüzden $J = (J \cap A)B$'dir.

   Demek ki $B$'nin her idealini $A$'nın sonlu üreteçli bir ideali üretir ve $B$ Noether'dir. Ayrık değerleme halkalarının bir kesişimi olduğundan $K$ içinde tam kapalıdır. $Q$, $B$'nin sıfırdan farklı bir asalı ve $\mathfrak{p} = Q \cap A$ olsun. O zaman $Q = \mathfrak{p}B$'dir. Demek ki $\mathfrak{p} \neq 0$'dır ve $\mathfrak{p}$, $A$'da maksimaldir. 1\. madde gereğince $\mathfrak{p} \notin T$'dir. Tersine, $\mathfrak{p} \notin T$ olsun. $\mathfrak{p}B$ ideali, $\mathfrak{q} = Q \cap A \supseteq \mathfrak{p}$ ile bir $Q = \mathfrak{q}B$ maksimal idealinin içindedir. Demek ki $\mathfrak{q} = \mathfrak{p}$'dir ve $\mathfrak{p}B$ maksimaldir. Bu yüzden sıfırdan farklı bütün asallar maksimaldir. En az bir maksimal ideal $T$'de olmadığından $B \neq K$'dir. Demek ki $B$ bir Dedekind bölgesidir.
3. $I \mapsto IB$ kuralı, $A$'nın kesirli ideallerinden $B$'ninkilere bir homomorfizmadır. 2\. madde ve tek türlü çarpanlama gereğince örtendir ve esas idealleri esas ideallere gönderir. Demek ki $\operatorname{Cl}(A) \to \operatorname{Cl}(B)$ tanımlı ve örtendir. $\mathfrak{p} \in T$'lerin sınıfları $0$'a gider. $x \in K^\times$ ile $IB = xB$ ve $x^{-1}I = \prod \mathfrak{p}^{n_{\mathfrak{p}}}$ olsun. O zaman $\prod_{\mathfrak{p} \notin T}(\mathfrak{p}B)^{n_{\mathfrak{p}}} = B$'dir, dolayısıyla $\mathfrak{p} \notin T$ için $n_{\mathfrak{p}} = 0$'dır. Demek ki $[I]$, $\mathfrak{p} \in T$ olan $[\mathfrak{p}]$'lerin ürettiği alt gruptadır.
4. $G$ bir değişmeli grup olsun. $G = 0$ için $\mathbb{Z}$'yi alın. $G \ne 0$ için, $F$ bir serbest değişmeli grup ve $H \neq F$ bir alt grup olmak üzere $G \cong F/H$ yazın. Kaynaktan $\operatorname{Cl}(A) \cong F$ olan $A$'yı alın. $T$, sınıfı $H \setminus \{0\}$'da olan maksimal ideallerin kümesi olsun. Bunların sınıfları $H$'nin $0$ dışındaki bütün elemanlarıdır, dolayısıyla $H$'yi üretirler. $H$'nin dışındaki bir sınıf bir maksimal ideal içerir, dolayısıyla $T$ bütün maksimal ideallerin kümesi değildir. 3\. madde gereğince $\operatorname{Cl}(B) \cong F/H \cong G$'dir.

[@claborn1966] içinde $A$ bölgesi, sınıf grubu serbest olan bir Krull bölgesi üzerinde sonsuz değişkenli bir polinom halkasından gelir. Orada bir asal elemanlar kümesi tersinir yapılır; öyle ki geriye kalan, sıfırdan farklı bütün asallar maksimaldir ve sınıf grubu değişmez. $F$'den $F/H$'ye geçiş de, Krull bölgeleri için, kaynaktadır.
:::
