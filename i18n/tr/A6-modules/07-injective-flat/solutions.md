---
title: Çözümler
source: content/A6-modules/07-injective-flat/solutions.md
source_hash: "9e50990e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:injf-injective
1. $\mathbb{Z}/3$ grubunu $1 \mapsto 3$ ile $\mathbb{Z}/9$ içine yerleştirin. Bir $C$ tümleyeninin mertebesi $3$ olurdu ve $C$'nin $\{0, 3, 6\}$ ile kesişimi $0$ olurdu. Ama $\{0, 3, 6\}$, devirli $\mathbb{Z}/9$ grubunun mertebesi $3$ olan tek alt grubudur. Bu yüzden bu birebir dönüşüm ayrışmaz.
2. Bir $g$ genişlemesi için $3g(1) = g(3) = 1$ olur, yani $g(1) = 1/3$. Tek bir genişleme vardır: $g(x) = x/3$.
3. $E$'nin birim dönüşümü, her $e \in E$ için $r(e) = e$ olan bir $r: B \to E$ dönüşümüne genişler. O zaman $fr$, $f$'yi genişleten bir $B \to M$ homomorfizmasıdır.
:::

::: answer chk:injf-baer
1. $R = \mathbb{Z}/9$ halkasının idealleri $0$, $3R = \{0, 3, 6\}$ ve $R$'dir. $I = 3R$ ve bir $f: I \to R$ doğrusal dönüşümü için $c = f(3)$ olsun. O zaman $3c = f(9) = 0$ olur, yani bir $d$ için $c = 3d$ ve $g(x) = dx$ dönüşümü $f$'yi genişletir. $I = 0$ ve $I = R$ için ispatlanacak bir şey yoktur.
2. $\mathbb{Z} \oplus \mathbb{Q}$ bölünebilir değildir, çünkü $2y = (1, 0)$ denkleminin çözümü yoktur. $\mathbb{Q}/\mathbb{Z} \oplus \mathbb{Q}$ bölünebilirdir, bu yüzden injektiftir. $\mathbb{Z}[1/2]$ içinde $3y = 1$ denkleminin çözümü yoktur. Yani yalnızca ikincisi injektiftir.
3. $n = 2$ ve $d = 1$: $2$'nin $\mathbb{Z}/6$ içindeki katları $0$, $2$ ve $4$'tür.
:::

::: answer chk:injf-divisible
1. $H_2 = \{0, 1/9, 2/9, \dots, 8/9\}$. $3y = 1/3$ denkleminin çözümleri $1/9$, $4/9$ ve $7/9$'dur.
2. $\mathbb{Q}/\mathbb{Z}$ içinde $1/12 = 3/4 + 1/3$, çünkü $3/4 + 1/3 = 13/12$.
3. $\varphi(a, b) = b/6$ olsun. $\mathbb{Q}/\mathbb{Z}$ içinde $6 \cdot 1/6 = 0$ olduğundan iyi tanımlıdır ve $\varphi(0, 3) = 1/2$.
:::

::: answer chk:injf-flat
1. $\mathbb{Z}$ üzerinde $3$ ile çarpma birebirdir. $\mathbb{Z} \oplus \mathbb{Z}/3$ ile tensörlenince, $\mathbb{Z} \oplus \mathbb{Z}/3$ üzerinde $3$ ile çarpma olur ve bu, $(0, 1)$'i $0$'a gönderir.
2. $\mathbb{Z}[1/2]$ ve $\mathbb{Z}^3 \oplus \mathbb{Q}$ burulmasızdır, bu yüzden @thm:injf-flat-torsion-free gereğince düzdür. $\mathbb{Q}/\mathbb{Z}$ burulma içerir, bu yüzden düz değildir.
3. @prop:tnsm-unit gereğince $\mathbb{Z}/4 \otimes \mathbb{Z}/2 \cong \mathbb{Z}/2$ ve $\mathbb{Z}/2 \otimes \mathbb{Z}/2 \cong \mathbb{Z}/2$, $0$ değildir. Dönüşüm $1 \otimes 1$'i $2 \otimes 1 = 1 \otimes 2 = 0$'a gönderir. Yani sıfırdan farklı bir grup üzerinde $0$'dır ve $\mathbb{Z}/2$, düz bir $\mathbb{Z}/4$-modül değildir.
:::

::: answer chk:injf-localization
1. $2$ sayısı $3\mathbb{Z}$ içinde değildir ve $9$'u sıfırlar. $3$ ile aralarında asal hiçbir sayı sıfırdan farklı başka bir elemanı sıfırlamaz. Bu yüzden $\ker \lambda = \{0, 9\}$ ve @eq:injf-zp-zn eşitliğinin verdiği gibi $(\mathbb{Z}/18)_{(3)} \cong \mathbb{Z}/9$.
2. $2$'de $\mathbb{Z}/2 \oplus \mathbb{Z}/4$, $3$'te $\mathbb{Z}/9$'dur.
3. @thm:injf-localization-tensor gereğince grup $S^{-1}(\mathbb{Z}/6)$'dır. $2$ sayısı $\{0, 3\}$'ü sıfırlar, bu yüzden bu küme $\lambda$'nın çekirdeğidir. $2$'nin her kuvveti $3$ modülünde tersinirdir, bu yüzden @ex:injf-z12 örneğindeki gibi $\lambda$ örtendir ve grup $\mathbb{Z}/6 / \{0, 3\} \cong \mathbb{Z}/3$'tür.
:::

::: answer chk:injf-local
1. $f_{(2)}$, $\mathbb{Z}/4$ üzerinde $2$ ile çarpmadır ve $2$'yi sıfırlar. $f_{(3)}$, $\mathbb{Z}/3$ üzerinde $2$ ile çarpmadır ve birebir ve örtendir. Diğer asallarda iki taraf da $0$'dır. Yani istenen tek asal $p = 2$'dir.
2. $p \neq q$ sayısı $S = \mathbb{Z} \setminus q\mathbb{Z}$ içindedir ve $\mathbb{Z}/p$'yi sıfırlar. Bu yüzden $M_{(q)} \cong (\mathbb{Z}/q)_{(q)} \cong \mathbb{Z}/q$.
3. $p = 2$ ve $p = 3$ için $6$ sayısı $\mathbb{Z}_{(p)}$ içinde tersinir değildir, bu yüzden $1$ görüntüde değildir. Diğer asallarda $6$ tersinirdir ve $f_{(p)}$ örtendir. @thm:injf-local-global gereğince $f$ örten değildir.
:::

## Alıştırmalar

::: solution exr:injf-q-mod-z
1. $y = a/(nb)$.
2. Çözümler $1/30$'dan $10y = 0$ denkleminin çözümleri kadar farklıdır, yani $i/10$ kadar. Bu yüzden $i = 0, \dots, 9$ için $(1 + 3i)/30$ biçimindedirler: $1/30$, $2/15$, $7/30$, $1/3$, $13/30$, $8/15$, $19/30$, $11/15$, $5/6$ ve $14/15$.
3. Yalnızca $1/3$'ün mertebesi $3$'ün bir kuvvetidir. @alg:injf-prufer içinde $p = 3$, $k = 1$, $j = 0$, $m = 10$ ve $m' = 1$ olur, bu yüzden tek çözüm $y_0 = 1/3$'tür.
:::

::: solution exr:injf-z-not-divisible
1. Bir $g$ genişlemesi $2g(1) = g(2) = 1$ verirdi, ama $\mathbb{Z}/2$ içinde $2g(1) = 0$.
2. $x = (1, 0)$ alın. $y = (a, q)$ için $ny = (na, nq) = (0, nq)$ olur ve bu $x$ değildir, çünkü $\mathbb{Z}/n$ içinde $1 \neq 0$.
3. $n = 3$ ve $x = 1$. $y = a/2^k$ ise $3a = 2^k$ olurdu, bu mümkün değildir.
:::

::: solution exr:injf-zp-tensor
1. @eq:injf-zp-zn gereğince $\mathbb{Z}/p^k$ ve $0$, çünkü $q^k$, $\mathbb{Z}_{(p)}$ içinde tersinirdir ve $\mathbb{Z}/q^k$'yi sıfırlar.
2. @prop:tnsm-direct-sums ve @eq:injf-zp-zn gereğince sonuç $\mathbb{Z}/3 \oplus \mathbb{Z}_{(3)}$'tür.
3. $4$ sayısı $\{0, 3, 6, 9\}$'u sıfırlar ve $n \neq 0$ olan hiçbir $(x, n)$ elemanı sıfırdan farklı bir tam sayıyla sıfırlanmaz. Çekirdek $\{(x, 0) : x \in \{0, 3, 6, 9\}\}$'dur.
:::

::: solution exr:injf-quotient-divisible
1. $\pi: D \to D/H$ olsun ve $\pi(x)$ verilsin. $ny = x$ olacak şekilde $y$ seçin; o zaman $n\pi(y) = \pi(x)$. Bir toplamda ya da çarpımda her koordinatta bölün.
2. $\mathbb{R}$ bölünebilirdir, bu yüzden bölüm grubu $\mathbb{R}/\mathbb{Z}$ de bölünebilirdir. $\mathbb{C}^\times$ içinde $z = re^{i\theta}$ yazın. O zaman $w = r^{1/n} e^{i\theta/n}$ için $w^n = z$.
3. $\mathbb{Z} \subseteq \mathbb{Q}$.
:::

::: solution exr:injf-prufer-index
1. $H$'nin indeksi $n$ olsun. O zaman her $x$ için $nx \in H$, yani $n\mathbb{Z}(p^\infty) \subseteq H$. Ama grup bölünebilir olduğundan $n\mathbb{Z}(p^\infty) = \mathbb{Z}(p^\infty)$.
2. $x \mapsto p^k x$ dönüşümü, grup bölünebilir olduğundan örtendir. Çekirdeği, mertebesi $p^k$'yi bölen $x$'lerin kümesidir, yani $H_k$.
3. 1\. maddenin ispatı her bölünebilir grup için, dolayısıyla $\mathbb{Q}$ için de geçerlidir. $\mathbb{Z}$ alt grubunun indeksi sonsuzdur, çünkü $\mathbb{Q}/\mathbb{Z}$ sonsuzdur.
:::

::: solution exr:injf-z6
1. $(\mathbb{Z}/6)_{(2)} \cong \mathbb{Z}/2$ ve çekirdek $\{0, 2, 4\}$'tür, $3$ ile sıfırlanır. $(\mathbb{Z}/6)_{(3)} \cong \mathbb{Z}/3$ ve çekirdek $\{0, 3\}$'tür, $2$ ile sıfırlanır. $(\mathbb{Z}/6)_{(5)} = 0$, çünkü $6$, $S$ içindedir ve çekirdek $\mathbb{Z}/6$'dır.
2. $3$ sayısı $\{0, 2, 4\}$'ü sıfırlar ve $3$'ün her kuvveti $2$ modülünde tersinirdir. @ex:injf-z12 örneğindeki gibi $S^{-1}(\mathbb{Z}/6) \cong \mathbb{Z}/2$ ve çekirdek $\{0, 2, 4\}$'tür.
3. Her $m/s$, $6m/(6s) = 0$'a eşittir. @prop:tnsm-direct-sums gereğince $S^{-1}(\mathbb{Z}/6 \oplus \mathbb{Z}) \cong S^{-1}\mathbb{Z} = \mathbb{Z}[1/6]$, yani $a/6^k$ kesirleridir.
:::

::: solution exr:injf-products
1. $i: A \to B$ birebir ve $f: A \to \prod_k E_k$ olsun. Her $f_k = \pi_k f$ koordinatı bir $g_k: B \to E_k$ dönüşümüne genişler. $g = (g_k)$ dönüşümü için $gi = f$.
2. $E = E' \oplus E''$ olsun ve $E'$ için içerme $\iota$, izdüşüm $\pi$ olsun. $f: A \to E'$ için $\iota f$'yi bir $g: B \to E$ dönüşümüne genişletin. O zaman $\pi g$, $f$'yi genişletir.
3. $(\mathbb{Q}/\mathbb{Z})^{\mathbb{N}}$, injektif modüllerin çarpımıdır. $\mathbb{Q} \oplus \mathbb{Z}$ injektif olsaydı, 2. madde gereğince $\mathbb{Z}$ toplam terimi de injektif olurdu.
:::

::: solution exr:injf-z6-ring
1. İdealler $0$, $2R = \{0, 2, 4\}$, $3R = \{0, 3\}$ ve $R$'dir. $1 = 4 + 3$ olduğundan $R = 2R \oplus 3R$ ve $R = 0 \oplus R$.
2. $M$ bir $R$-modül, $I$, $R = I \oplus J$ olan bir ideal ve $f: I \to M$ doğrusal olsun. $g(i + j) = f(i)$ tanımlayın. O zaman $g$ doğrusaldır ve $f$'yi genişletir. Yani @thm:injf-baer koşulu $M$ için sağlanır.
3. 2\. madde gereğince evet. Hayır, çünkü $\mathbb{Z}/2$ bölünebilir değildir.
:::

::: solution exr:injf-local-groups
1. $\mathbb{Q}$ içinde sıfırdan farklı hiçbir $s$ sıfırdan farklı bir elemanı sıfırlamaz, bu yüzden $\lambda$ birebirdir. Ayrıca $x/s = (x/s)/1$, bu yüzden $\lambda$ örtendir. $\mathbb{Z}(q^\infty)$ içinde her eleman $q$'nun bir kuvvetiyle sıfırlanır ve bu kuvvet $S$ içindedir. Bu yüzden yerelleştirme $0$'dır.
2. @thm:injf-localization-tensor ve @prop:tnsm-direct-sums gereğince yerelleştirme direkt toplamları korur. @prop:injf-prufer önermesinin 3. maddesi ve 1. maddeyle $(\mathbb{Q}/\mathbb{Z})_{(p)} \cong \mathbb{Z}(p^\infty)_{(p)}$. $\mathbb{Z}(p^\infty)$ üzerinde $p$ ile aralarında asal her $s$ sıfırdan farklı hiçbir elemanı sıfırlamaz. $j = 0$ ile @alg:injf-prufer gereğince $sy = x$ denkleminin bir $y$ çözümü vardır, yani $x/s = y/1$. Bu yüzden $\lambda$ birebir ve örtendir.
3. $0 \to \mathbb{Z} \to \mathbb{Q} \to \mathbb{Q}/\mathbb{Z} \to 0$ tam dizisi yerelleştirmeden sonra her yerde tam kalır. 1. maddeyle bu, $0 \to \mathbb{Z}_{(p)} \to \mathbb{Q} \to (\mathbb{Q}/\mathbb{Z})_{(p)} \to 0$ tam dizisini verir ve 2. madde ispatı bitirir.
:::

::: solution exr:injf-zp-not-projective
1. $f: \mathbb{Z}_{(p)} \to \mathbb{Z}$ ve $a = f(1)$ olsun. $p$ ile aralarında asal her $n$ için $n f(1/n) = a$, yani böyle her $n$, $a$'yı böler ve $a = 0$. O zaman $s f(r/s) = f(r) = ra = 0$, yani $f(r/s) = 0$. $\mathbb{Z}[1/2]$ için aynı biçimde her $k$ için $n = 2^k$ kullanın.
2. @prop:injf-localization-exact önermesinin 2. maddesi gereğince düzdür. Projektif olduğunu varsayın. @thm:proj-equivalent gereğince bir serbest grubun toplam terimidir ve o serbest grubun bir koordinat fonksiyonu onun üzerinde sıfırdan farklıdır. Bu, $\mathbb{Z}$'ye sıfırdan farklı bir dönüşüm verir ve 1. maddeyle çelişir. Aynı ispat $\mathbb{Z}[1/2]$ için de geçerlidir.
3. $py = 1$ denkleminin çözümü yoktur: $p \nmid s$ olan bir $y = a/s$, $pa = s$ verirdi. Bu yüzden $\mathbb{Z}_{(p)}$ bölünebilir değildir ve @thm:injf-pid-divisible teoreminin 1. maddesi ispatı bitirir.
:::

::: solution exr:injf-compute
1. $360 = 2^3 \cdot 3^2 \cdot 5$, bu yüzden yerelleştirmeler $\mathbb{Z}/8$, $\mathbb{Z}/9$ ve $\mathbb{Z}/5$'tir ve $8 \cdot 9 \cdot 5 = 360$.
2. Değişmez çarpanlar $12 \mid 360 \mid 2520$'dir. $2$'de: $\mathbb{Z}/4 \oplus \mathbb{Z}/8 \oplus \mathbb{Z}/8$. $3$'te: $\mathbb{Z}/3 \oplus \mathbb{Z}/9 \oplus \mathbb{Z}/9$. $5$'te: $\mathbb{Z}/5 \oplus \mathbb{Z}/5$. $7$'de: $\mathbb{Z}/7$. Mertebeler $256$, $243$, $25$ ve $7$'dir; çarpımları $10886400 = 12 \cdot 360 \cdot 2520$. `TestLocalize` bunu kontrol eder.
3. $12y = 1/8$ için: $j = 2$, $m = 3$ ve $32$ modülünde $m' = 11$, yani $y_0 = 11/32$. Çözümler $3/32$, $11/32$, $19/32$ ve $27/32$'dir. $12y = 1/9$ için: $j = 1$, $m = 4$ ve $27$ modülünde $m' = 7$. Çözümler $7/27$, $16/27$ ve $25/27$'dir. `TestDivide` ikisini de kontrol eder.
:::

::: solution exr:injf-lean
$r = q/n$ alın. `nsmul_eq_mul` sonrasında hedef `n * (q / n) = q` olur ve `(n : ℚ) ≠ 0` bilindiğinde `field_simp` onu kapatır.

```lean
example : ∀ (q : ℚ) (n : ℕ), n ≠ 0 → ∃ r : ℚ, n • r = q := by
  intro q n hn
  have h : (n : ℚ) ≠ 0 := Nat.cast_ne_zero.mpr hn
  refine ⟨q / n, ?_⟩
  rw [nsmul_eq_mul]
  field_simp
```
:::

::: solution exr:injf-reduced
1. $x = x_1 + \dots + x_r$ olsun, $x_i$ bölünebilir bir $D_i$ alt grubunda olsun ve $n \geq 1$ olsun. $ny_i = x_i$ olacak şekilde $y_i \in D_i$ seçin. O zaman $y = y_1 + \dots + y_r$, $dA$ içindedir ve $ny = x$.
2. $dA$, @thm:injf-pid-divisible gereğince injektiftir, bu yüzden $dA \to A$ içerme dönüşümü @prop:injf-injective-forms gereğince ayrışır ve $A = dA \oplus C$. $C$'nin bölünebilir bir alt grubu $dA \cap C = 0$ içindedir.
3. $\mathbb{Q} \oplus \mathbb{Z}/4$ için: bölünebilir bir $D$ alt grubu, $\mathbb{Z}/4$'ün sonlu bölünebilir bir alt grubuna izdüşer ve bu $0$'dır (@exr:injf-z-not-divisible). Yani $D \subseteq \mathbb{Q}$, $dA = \mathbb{Q}$ ve $C = \mathbb{Z}/4$. Aynı biçimde ikinci durumda $dA = \mathbb{Z}(2^\infty)$ ve $C = \mathbb{Z}$, çünkü $\mathbb{Z}$'nin $0$ dışında bölünebilir alt grubu yoktur.
:::

::: solution exr:injf-hom-local
1. $f/s = f'/s'$ ise bir $u \in S$ için $u(s'f - sf') = 0$. O zaman $u(s'f(m) - sf'(m)) = 0$, yani $f(m)/(st) = f'(m)/(s't)$. $v(t'm - tm') = 0$ ile $m/t = m'/t'$ ise $f$'yi uygulayın: $f(m)/(st) = f(m')/(st')$. Dönüşüm aynı biçimde doğrusaldır.
2. İki taraf da $M$'de toplamsaldır ve $\theta$ sonlu toplamlara uyar, bu yüzden $M = R$ almak yeter. O zaman $f \mapsto f(1)$ ile $\operatorname{Hom}_R(R, N) \cong N$ ve aynı biçimde $\operatorname{Hom}_{S^{-1}R}(S^{-1}R, S^{-1}N) \cong S^{-1}N$. Bunlar altında $\theta$, $S^{-1}N$'nin birim dönüşümüdür.
3. $\operatorname{Hom}(\mathbb{Q}, \mathbb{Z}) = 0$, yani sol taraf $0$'dır. $S = \mathbb{Z} \setminus \{0\}$ için $S^{-1}\mathbb{Q} = \mathbb{Q}$, çünkü her $s$ zaten $\mathbb{Q}$ içinde tersinirdir. Bu yüzden sağ taraf $\operatorname{Hom}_{\mathbb{Q}}(\mathbb{Q}, \mathbb{Q}) \cong \mathbb{Q}$'dur.
:::

::: solution exr:injf-flat-local
1. $N$ burulmasız olsun ve $a \neq 0$ için $a \cdot x/s = 0$ olsun. O zaman bir $u \in S$ için $uax = 0$ ve $ua \neq 0$, yani $x = 0$. Tersine, $T$, $N$'nin burulma alt grubu olsun. @prop:injf-localization-exact gereğince $T_{(p)}$, $N_{(p)}$'nin bir alt grubudur. Her $t/s$, $t$'nin mertebesiyle sıfırlanır, bu yüzden $T_{(p)}$ burulmadır, yani $0$'dır. @thm:injf-local-global gereğince $T = 0$.
2. $\mathbb{Z}$ üzerinde düz, burulmasız demektir (@thm:injf-flat-torsion-free) ve 1. madde uygulanır.
3. $(\mathbb{Q}/\mathbb{Z})_{(p)} \cong \mathbb{Z}(p^\infty)$ her $p$ asalında burulmadır. $N = \mathbb{Z}/2$ için $p \neq 2$ olduğunda $N_{(p)} = 0$ ve $N_{(2)} \cong \mathbb{Z}/2$ düz değildir.
:::

::: solution exr:injf-eckmannschopf1953
1. $\mathbb{Q}$'nun sıfırdan farklı bir alt grubu, $a/b \neq 0$ olan bir eleman içerir ve o zaman $a = b \cdot a/b$ onun içinde sıfırdan farklı bir tam sayıdır. $\mathbb{Z}(p^\infty)$'nin sıfırdan farklı bir alt grubu, @prop:injf-prufer önermesinin 2. maddesi gereğince $H_1$'i içerir ve $H_1 \subseteq H_n$ olur; $H_n$, $\mathbb{Z}/p^n$'nin görüntüsüdür.
2. $\mathbb{Z}/6 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/3$, bölünebilir olan $\mathbb{Z}(2^\infty) \oplus \mathbb{Z}(3^\infty)$ içindedir. Sıfırdan farklı bir alt grup, mertebesi $2$ ya da $3$ olan bir eleman içerir ve bu tür elemanlar yalnızca $H_1 \oplus H_1 \cong \mathbb{Z}/6$ içindedir. $\mathbb{Q}/\mathbb{Z}$'nin $\mathbb{Z}(5^\infty)$ alt grubu, $\mathbb{Z}/6$'nın görüntüsüyle $0$'da kesişir.
3. $M$'nin içlerinde esaslı olduğu alt modüllerden oluşan bir zincirin birleşimi de bu özelliktedir, bu yüzden Zorn lemması $K$'yi verir. Yine Zorn lemmasıyla $L \cap K = 0$ olan maksimal bir $L \subseteq E$ seçin. O zaman $K \to E/L$ birebirdir ve $L$'nin seçimi gereğince görüntüsü esaslıdır. $E$ injektif olduğundan $K \to E$ içerme dönüşümü bir $h: E/L \to E$ dönüşümüne genişler. $h$'nin çekirdeği $K$'nin görüntüsüyle $0$'da kesişir, bu yüzden $h$ birebirdir. $h(E/L)$ görüntüsü $K$'yi içerir ve $M$ onun içinde esaslıdır. $K$'nin seçimi gereğince $h(E/L) = K$. Bu yüzden $E \to E/L \to K$, $K$ üzerinde birim dönüşümdür ve $K$, $E$'nin bir toplam terimidir. @exr:injf-products gereğince $K$ injektiftir.
:::

::: solution exr:injf-baer1940
1. $x \in T$ ve $ny = x$ ise $y$ sonlu mertebelidir, bu yüzden $T$ bölünebilirdir. @thm:injf-pid-divisible ve @prop:injf-injective-forms gereğince $D = T \oplus V$. $V \cong D/T$ grubu bölünebilir ve burulmasızdır, bu yüzden $ny = x$ denkleminin $V$ içinde tek bir çözümü vardır. Bu, $V$'yi $\mathbb{Q}$ üzerinde bir vektör uzayı yapar.
2. @prop:injf-prufer önermesinin 3. maddesinin ispatı her burulma grubu için $T = \bigoplus_p T_p$ verir. $x \in T_p$ ve $n = p^j m$ ile $ny = x$ ise $y$ burulmadır ve $y_q \in T_q$ olmak üzere $y = \sum_q y_q$ olur. Bileşenleri karşılaştırınca $ny_p = x$, yani $T_p$ bölünebilirdir.
3. $E = \bigoplus_B \mathbb{Z}(p^\infty)$ olsun; bölünebilirdir ve $E[p] \cong T_p[p]$. $T_p$ injektif olduğundan $E[p] \to T_p$ dönüşümü bir $g: E \to T_p$ dönüşümüne genişler. $E$'nin sıfırdan farklı her alt grubunun mertebesi $p$ olan bir elemanı vardır, bu yüzden $\ker g = 0$. $g(E)$ injektif olduğundan $T_p = g(E) \oplus C$. Mertebesi $p$ olan elemanlar $g(E)$ içindedir, bu yüzden $C$'de böyle eleman yoktur ve $C = 0$.
4. 1'den 3'e kadar olan maddeler $D \cong \bigoplus_I \mathbb{Q} \oplus \bigoplus_p \bigoplus_{B_p} \mathbb{Z}(p^\infty)$ verir. $I$'nın büyüklüğü, $D/T$'nin $\mathbb{Q}$ üzerindeki boyutudur. $B_p$'nin büyüklüğü, $D[p]$'nin $\mathbb{Z}/p$ üzerindeki boyutudur. İkisi de yalnızca $D$'ye bağlıdır.
:::

::: solution exr:injf-lambek1964
1. @thm:hadj-adjunction gereğince $\operatorname{Hom}_R(-, \operatorname{Hom}_R(N, E)) \cong \operatorname{Hom}_R(- \otimes_R N, E)$. $N$ düz ise sağ taraf birebir dönüşümleri örten dönüşümlere götürür. Tersine, @thm:injf-enough-injectives gereğince injektif olan $E = \operatorname{Hom}_{\mathbb{Z}}(R, \mathbb{Q}/\mathbb{Z})$ alın. O zaman $\operatorname{Hom}_R(N, E) \cong \operatorname{Hom}_{\mathbb{Z}}(R \otimes_R N, \mathbb{Q}/\mathbb{Z}) \cong N^+$ ve @prop:injf-lambek uygulanır.
2. Bir sağ $R$-modül $A$ için $\varphi \mapsto (a \mapsto (n \mapsto \varphi(a \otimes n)))$ dönüşümü bir $(A \otimes_R N)^+ \cong \operatorname{Hom}_R(A, N^+)$ izomorfizmasıdır. İspatı, tarafları yer değiştirmiş @thm:hadj-adjunction ispatıdır. @prop:injf-character önermesinin 2. maddesiyle birlikte @prop:injf-lambek ispatı hiçbir değişiklik olmadan uygulanır.
3. Bir $\mathbb{Z}/2 \to \mathbb{Q}/\mathbb{Z}$ homomorfizması $1$'i $0$'a ya da $1/2$'ye gönderir, bu yüzden $(\mathbb{Z}/2)^+ \cong \mathbb{Z}/2$. $\mathbb{Z}/4$ üzerinde injektif değildir, çünkü $\mathbb{Z}/4$ içine giden $1 \mapsto 2$ birebir dönüşümü ayrışmaz: mertebesi $2$ olan tek alt grup $\{0, 2\}$'dir. Bu yüzden $\mathbb{Z}/2$ düz değildir; @chk:injf-flat bunu bulmuştu.
:::
