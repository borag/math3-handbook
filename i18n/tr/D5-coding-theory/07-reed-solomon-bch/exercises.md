---
title: "Alıştırmalar"
source: content/D5-coding-theory/07-reed-solomon-bch/exercises.md
source_hash: "def28275"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:rsb-list25 {level=1}
Noktaları $1, 2, 3, 4$ olan $\operatorname{RS}_5[4, 2]$'nin 25 kod kelimesini listeleyin. Bunlardan kaçının ağırlığı 3, kaçının ağırlığı 4'tür?
:::

::: exercise exr:rsb-defining-157 {level=1}
@ex:rsb-fifteen örneğindeki $[15, 7, 5]$ kodunun tanımlayıcı kümesini ve denetim polinomunu bulun. BCH sınırı, kodun çift ağırlıklı kelimelerinin alt kodu için hangi uzaklığı verir?
:::

::: exercise exr:rsb-bytes {level=1}
$\operatorname{RS}_{256}[255, 223]$'ün her baytını 8 bit olarak yazın. Bu, aşikâr $[8, 8, 1]$ koduyla zincirlemedir. İkili kodun parametrelerini ve uzaklık sınırını bulun. Her bayt bir harf olarak çözülürse kod en iyi durumda kaç yanlış biti düzeltebilir?
:::

::: exercise exr:rsb-depth {level=1}
Bir kanal, en çok 100 yanlış baytlık patlamalar yapar. Serpiştirilmiş kodun her bloğunda en çok bir patlama varsa, $\operatorname{RS}_{256}[255, 223]$ için hangi serpiştirme derinliği gerekir? 8 derinliği hangi patlama uzunluğuna izin verir?
:::

::: exercise exr:rsb-shorten {level=2}
$2 \le k \le n$ olsun ve $C$, uzunluğu $n$ ve boyutu $k$ olan bir GRS kodu olsun. $C$'yi son konumda kısaltın (@def:hgol-shortened). Sonucun, uzunluğu $n - 1$ ve boyutu $k - 1$ olan bir GRS kodu olduğunu ispatlayın; noktalarını ve çarpanlarını bulun. Buradan, $\operatorname{RS}_{256}[255, 251]$'i kısaltarak elde edilen $[28, 24]$ ve $[32, 28]$ kodlarının en küçük uzaklığının 5 olduğunu çıkarın.
:::

::: exercise exr:rsb-other-run {level=2}
$q \ge 3$, $n = q - 1$, $1 \le k < n$ ve $b \in \mathbb{Z}$ olsun ve $\alpha$, $\mathbb{F}_q^\times$ grubunu üretsin. Uzunluğu $n$ ve sıfırları $\alpha^b, \alpha^{b+1}, \dots, \alpha^{b+n-k-1}$ olan devirli kodun, $0 \le i < n$ için noktaları $\alpha^i$ ve çarpanları $\alpha^{-i(b-1)}$ olan, boyutu $k$ olan bir GRS kodu olduğunu ispatlayın.
:::

::: exercise exr:rsb-ternary {level=2}
$m$, $q$'nun $n$ modülündeki mertebesi olsun. $\mathbb{F}_q$ üzerinde $b = 1$ ve tasarlanan uzaklığı $\delta \le n$ olan BCH kodunun boyutunun en az aşağıdaki sayı olduğunu ispatlayın:
$$ n - m \Bigl( \delta - 1 - \Bigl\lfloor \frac{\delta - 1}{q} \Bigr\rfloor \Bigr) . $$
$q = 3$, $n = 26$ ve $\delta = 5$ için iki tarafı da hesaplayın.
:::

::: exercise exr:rsb-simplex-concat {level=2}
1. İç kodun sıfırdan farklı bütün kelimelerinin ağırlığının aynı $d$ olduğunu varsayın. Zincirleme kodun en küçük uzaklığının tam olarak $dD$ olduğunu ispatlayın. $\operatorname{RS}_8[7, k]$ ile ikili $[7, 3, 4]$ simpleks kodu için parametreleri bulun.
2. $\mathbb{F}_4 = \{0, 1, \omega, \omega^2\}$, dış kod $\{(a, \omega a, \omega^2 a) : a \in \mathbb{F}_4\}$ ve iç kod $\mathbb{F}_2$ üzerindeki aşikâr $[2, 2, 1]$ kodu olsun. En küçük uzaklığın $dD$'den büyük olduğunu gösterin.
:::

::: exercise exr:rsb-interleaved-cyclic {level=2}
$C$, uzunluğu $n$ ve üreteç polinomu $g(x)$ olan devirli bir kod olsun. $C$'nin derinliği $I$ olan serpiştirilmiş kodunun, uzunluğu $In$ ve üreteç polinomu $g(x^I)$ olan devirli bir kod olduğunu ispatlayın.
:::

::: exercise exr:rsb-lean {level=2 lean=true}
Lean 4'te Mathlib ile, $F$ bir cisim ve $a$, `Fin n`'den $F$'ye birebir bir dönüşüm olsun. $F$ üzerinde, her $i$ için $p(a_i) = 0$ ve `p.natDegree < n` olan bir $p$ polinomunun sıfır olduğunu ispatlayın. `Polynomial.eq_zero_of_natDegree_lt_card_of_eval_eq_zero` kullanın. @thm:rsb-rs-mds bundan nasıl çıkar?
:::

::: exercise exr:rsb-self-dual {level=3}
$q$, 2'nin bir kuvveti olsun ve $k \ge 1$ olmak üzere $n = 2k \le q$ olsun. Birbirinden farklı bütün $\alpha_1, \dots, \alpha_n \in \mathbb{F}_q$ noktaları için, @thm:rsb-grs-dual içinde $v_i = u_i$ olan sıfırdan farklı $v_i$ çarpanlarının tek bir seçimi olduğunu ispatlayın. O zaman boyutu $k$ olan GRS kodu öz-dualdir. $n = q$ için bu hangi koddur?
:::

::: exercise exr:rsb-bch-step {level=3}
$\gcd(n, q) = 1$ olsun, $C \ne \{0\}$, $\mathbb{F}_q$ üzerinde uzunluğu $n$ ve tanımlayıcı kümesi $T$ olan devirli bir kod olsun ve $a$ ile $n$ aralarında asal olsun.

1. $2 \le \delta \le n$ olmak üzere $T$'nin $n$ modülünde $b, b + a, \dots, b + (\delta - 2)a$'yı içerdiğini varsayın. $C$'nin en küçük uzaklığının en az $\delta$ olduğunu ispatlayın.
2. $C$, uzunluğu 17 ve $T = \{1, 2, 4, 8, 9, 13, 15, 16\}$ olan ikili devirli kod olsun. Uzunluğu 1 ve 3 olan adımlar hangi sınırları verir?
3. Çift ağırlıklı kelimeleri kullanarak bu kod için $d \ge 5$ olduğunu ispatlayın.
:::

::: exercise exr:rsb-delsarte-bch {level=3}
$n = 2^m - 1$ olsun, $\alpha$, $\mathbb{F}_{2^m}^\times$ grubunu üretsin ve $t \ge 1$ olmak üzere $2t + 1 \le n$ olsun. $C$, uzunluğu $n$ ve tasarlanan uzaklığı $2t + 1$ olan ikili BCH kodu olsun.

1. $C^{\perp}$'in, $f = a_1 x + a_3 x^3 + \dots + a_{2t-1} x^{2t-1}$ ve $a_j \in \mathbb{F}_{2^m}$ olmak üzere $(\operatorname{Tr} f(\alpha^i))_{0 \le i < n}$ kelimelerinden oluştuğunu ispatlayın.
2. $t = 1$ için $C^{\perp}$'in sıfırdan farklı bütün kelimelerinin ağırlığının $2^{m-1}$ olduğunu gösterin.
3. $m = 4$ ve $t = 3$ için $2^{12}$ tane $f$ polinomu vardır, ama $C^{\perp}$'in $2^{10}$ kelimesi vardır. 0 kelimesini veren $f$ polinomlarını bulun.
:::

::: exercise exr:rsb-wozencraft {level=3}
$N = 2^m - 1$ ve $0 < \omega < 1/2$ olsun ve @eq:rsb-wozencraft içindeki iç kodları alın.

1. $N$ iç kodun en çok $2^{2m h(\omega)}$ tanesinin, ağırlığı en çok $2m\omega$ olan sıfırdan farklı bir kelime içerdiğini ispatlayın.
2. $0 < R < 1/2$ ve $K = \lceil 2RN \rceil < N$ olsun. @prop:rsb-justesen önermesini, dış kodu $\operatorname{RS}_{2^m}[N, K]$ olan kodlar için ispatlayın.
:::

::: exercise exr:rsb-compute-bch {level=3 compute=true}
@alg:rsb-bch algoritmasıyla, uzunluğu 15 ve 31 olan ve $b = 1$ olan bütün ikili BCH kodlarının $k$ boyutunu ve $d$ en küçük uzaklığını hesaplayın. Hangi tasarlanan uzaklıklar için $d = \delta$'dır? Sonra, uzunluğu 15 olan, $\{0\}$ olmayan ve en uzun ardışık üs dizisi $d$'den küçük bir sınır veren devirli bir kod bulun.
:::

::: exercise exr:rsb-paper {level=4 source=reedsolomon1960}
Reed ve Solomon oylamayla çalışan bir çözücü önerdi. Alıcı, alınan $y$ kelimesinin $k$ konumluk her kümesini alır, derecesi $k$'den küçük olan ve bu $k$ değerden geçen polinomu bulur ve ona bir oy verir. En çok oyu alan polinom kazanır.

1. $f$ ileti olsun ve $y$'de $e$ hata bulunsun. $f$'nin en az $\binom{n - e}{k}$ oy aldığını ve başka her polinomun en çok $\binom{e + k - 1}{k}$ oy aldığını ispatlayın.
2. Buradan, $e \le (n - k)/2$ için oylamanın doğru olduğunu çıkarın.
3. $n = 15$, $k = 5$ ve $n = 255$, $k = 223$ için kümeleri sayın. Bu, yöntem hakkında ne söyler?
4. Makalede, yazarların hangi noktaları kullandığını ve hangi uzunluğu ve alfabeyi elde ettiklerini bulun.
:::
