---
title: Alıştırmalar
source: content/C9-cryptography/11-post-quantum/exercises.md
source_hash: "db2ca35d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:pqcs-multiply {level=1}
$n = 4$ ve $q = 17$ olsun; $R_q$'da $a = 3 + X + 2X^3$ ve $b = 1 + 4X^2 + X^3$ alın.

1. @eq:pqcs-negacyclic kuralıyla $ab$'yi hesaplayın.
2. @sec:pqcs-module-lwe kısmındaki $M_a$ matrisini yazın ve $M_a b$'yi hesaplayın.
3. $X$'in $R_q$'nun tersinir bir elemanı olduğunu gösterin ve tersini bulun.
:::

::: exercise exr:pqcs-transform {level=1}
@ex:pqcs-ntt-small içindeki gibi $n = 4$, $q = 17$ ve $\psi = 2$ alın. $\mathrm{NTT}(1 + X)$ ve $\mathrm{NTT}(X)$'i hesaplayın. $X + X^2$'nin değerlerini hesaplamadan $\mathrm{NTT}(X + X^2)$'yi bulmak için @thm:pqcs-ntt teoremini kullanın ve katsayıları @eq:pqcs-intt ile geri elde edin.
:::

::: exercise exr:pqcs-ml-kem-1024-bytes {level=1}
ML-KEM-1024 için $k = 4$, $d_u = 11$ ve $d_v = 5$'tir. @ex:pqcs-ml-kem-768-bytes içindeki gibi kapsülleme anahtarının, şifreli metnin ve kapsül açma anahtarının baytlarını sayın. $u$ ve $v$ katsayı başına 12 bitle gönderilseydi şifreli metin kaç bayt olurdu?
:::

::: exercise exr:pqcs-evaluation-at-one {level=2}
Bu alıştırma, standartların halkalarının neden $X^n - 1$'i değil, $X^n + 1$'i kullandığını gösterir. $q$ asal olmak üzere $S_q = \mathbb{Z}_q[X]/(X^n - 1)$ olsun. $a \in S_q$'yu düzgün dağılımla, $s$ ve $e$'yi de $\{-1, 0, 1\}$ üzerinde düzgün dağılımlı bağımsız katsayılarla çekin. $b = s a + e$ koyun.

1. $a \mapsto a(1)$'in $S_q$'dan $\mathbb{Z}_q$ üzerine iyi tanımlı bir halka homomorfizması olduğunu gösterin.
2. $\lvert s(1) \rvert \le n$ ve $\lvert e(1) \rvert \le n$ ile $b(1) = s(1) a(1) + e(1)$ olduğunu gösterin.
3. Mutlak değer @sec:pqcs-ml-dsa kısmındaki mutlak değer olmak üzere, $\lvert \sigma \rvert \le n$ olan bir $\sigma$ tam sayısı $\lvert b(1) - \sigma a(1) \rvert \le n$ veriyorsa bir test $(a, b)$'yi kabul eder. Testin her $(a, sa + e)$ ikilisini kabul ettiğini, $u$ düzgün dağılımlı olmak üzere bir $(a, u)$ ikilisini ise en çok $(2n + 1)^2 / q$ olasılıkla kabul ettiğini gösterin.
4. $n = 256$ ve $q = 8\,380\,417$ için avantajı hesaplayın.
5. $q \equiv 1 \pmod{2n}$ olan $R_q$'da, $X^n + 1$'in bir $\psi$ kökünde değer alma da, @sec:pqcs-ntt gereğince, $\mathbb{Z}_q$ üzerine bir homomorfizmadır. Aynı test orada neden başarısız olur?
:::

::: exercise exr:pqcs-no-512 {level=2}
1. $\mathbb{Z}_{3329}^\times$'ın hiçbir elemanının mertebesinin 512 olmadığını gösterin.
2. $X^2 - 17$'nin 3329 modülünde kökü olmadığını gösterin.
3. $q \equiv 1 \pmod{512}$ olan en küçük $q$ asalını bulun. $X^{256} + 1$ bu asal modülünde nasıl çarpanlarına ayrılır?
:::

::: exercise exr:pqcs-kyber-split {level=2}
@prop:pqcs-kyber-split önermesini ispatlayın. $\zeta = 17$ ve $Y = X^2$ koyun ve önce $Y^{128} + 1$'i çarpanlarına ayırın.
:::

::: exercise exr:pqcs-tries-one-coefficient {level=2}
Bu alıştırma @sec:pqcs-ml-dsa kısmındaki deneme sayılarını bir katsayıdan türetir.

1. $y$, $\{-\gamma_1 + 1, \dots, \gamma_1\}$ üzerinde düzgün dağılımlı, $v$ de $\lvert v \rvert \le \beta < \gamma_1$ olan bir tam sayı olsun. Böyle her $v$ için $\lvert y + v \rvert < \gamma_1 - \beta$'nın $(2(\gamma_1 - \beta) - 1)/(2\gamma_1)$ olasılıkla geçerli olduğunu gösterin.
2. Buradan $p_z$'yi elde edin. ML-DSA'nın üç kümesi için, $z$ üzerindeki kontrolün tek başına ortalama deneme sayısı olan $1/p_z$'yi ve metindeki model altında $1/p_r$'yi hesaplayın. Hangi kontrol daha çok denemeye mal olur?
3. $0 \le x \le 1$ ve $m \ge 1$ için $(1 - x)^m \le e^{-mx}$ olduğunu gösterin. Buradan $1/(p_z p_r) \ge e^{n \beta (\ell / \gamma_1 + k / \gamma_2)}$ olduğu, yani @eq:pqcs-tries yaklaşımının ancak gereğinden az deneme verebileceği sonucunu çıkarın.
:::

::: exercise exr:pqcs-slh-sizes {level=2}
@prop:pqcs-slh-sizes önermesini ispatlayın: bir imzanın parçalarını adlandırın, her birinin baytlarını sayın ve toplayın. Sonra @sec:pqcs-slh-dsa kısmının tablosundaki 128f ve 256f kümelerinin boyutlarını kontrol edin.
:::

::: exercise exr:pqcs-slh-work {level=2}
SLH-DSA'nın işini, $w = 16$ ile, Winternitz zincirlerinin adımlarıyla sayın ve diğer bütün özetleri dışarıda bırakın.

1. İmzalayan, yolu üzerindeki $d$ ağacı tohumdan hesaplar. Bunun $15 \, d \, 2^{h'} \mathrm{len}$ zincir adımı aldığını, bir kontrolün ise en çok $15 \, d \, \mathrm{len}$ zincir adımı aldığını gösterin. Demek ki imzalayan, en kötü kontrolün işinin $2^{h'}$ katını yapar.
2. 128s ve 128f kümeleri için iki sayıyı da hesaplayın. İmzalayanın özetini aldığı FORS yapraklarının $k \, 2^a$ sayısını da hesaplayın.
3. İki kümeden hangisinin imzaları daha kısadır, hangisinin imzalayanı daha hızlıdır? Bu sayımda hangisinin kontrolü daha hızlıdır?
:::

::: exercise exr:pqcs-ntt-crt {level=3}
Bu alıştırma @thm:pqcs-ntt teoremini Çin kalan teoremiyle (@thm:rcrt-crt) ispatlar. $0 \le i < n$ için $x_i = \psi^{2i+1}$ koyun.

1. $\mathbb{Z}_q[X]$'in $(X - x_i)$ ideallerinin ikişer ikişer aralarında asal olduğunu ve çarpımlarının $(X^n + 1)$ olduğunu gösterin.
2. $a \mapsto a(x)$'in, $\mathbb{Z}_q[X]/(X - x)$'ten $\mathbb{Z}_q$ üzerine bir izomorfizma verdiğini gösterin.
3. $\mathrm{NTT}$'nin bir halka izomorfizması olduğu sonucunu çıkarın.
4. @thm:rcrt-crt ispatı, $X - x_i$ modülünde $e_i \equiv 1$ ve $j \ne i$ için $X - x_j$ modülünde $e_i \equiv 0$ olan $e_i$ elemanlarını kullanır. Derecesi $n$'den küçük olan $e_i$'leri bulun ve $\sum_i \hat a_i e_i$'nin @eq:pqcs-intt denklemini verdiğini gösterin.
:::

::: exercise exr:pqcs-reaction-attack {level=3}
@prop:pqcs-reaction-attack önermesini ispatlayın.

1. $c^* = \mathrm{Enc}(pk, m^*; r)$ olsun. $c' \ne c^*$ olduğunu ve $c'$'nün, $m^*$'ın $r + 1$ rastgeleliğiyle elde edilen şifreli metni olduğunu gösterin.
2. Önermedeki saldırganın avantajını hesaplayın.
3. @ex:pqcs-reaction-toy içinde $c'$'nün rastgeleliği nedir? $\mathrm{FO}[\mathrm{PKE}]$'nin kontrolü $c'$'yü neden reddeder?
4. $c'$ yerine $(u, vg)$ ile aynı saldırı yapılabilir mi?
:::

::: exercise exr:pqcs-fo-tight {level=3}
$\mathrm{PKE}$ belirlenimci olsun, yani $\mathrm{Enc}(pk, m)$ rastgelelik kullanmasın, ve hiç başarısız olmasın. O zaman $\mathcal{R}$'nin bir elemanı vardır ve $G$ hiçbir şey yapmaz.

1. $\lvert \mathcal{M} \rvert \ge 2$ iken $\mathrm{PKE}$'nin seçilmiş açık metinler altında güvenli olmadığını gösterin. Demek ki teorem ona uygulanmaz.
2. @thm:pqcs-fujisaki-okamoto ispatını Adım 3'ten başlayarak izleyin. Çalışma süresi $\mathcal{A}$'nınki artı $Q_H$ şifreleme olan ve şunu sağlayan bir $\mathcal{B}_1$ tek yönlülük saldırganı olduğunu gösterin:
$$ \mathrm{Adv}^{\mathrm{cca}}(\mathcal{A}) \le \mathrm{Adv}^{\mathrm{ow}}(\mathcal{B}_1) + \frac{Q_{H'}}{\lvert \mathcal{S} \rvert} . $$
3. $\mathcal{B}_1$, rastgelelik kullanan bir şema için aynı fikri neden kullanamaz?
:::

::: exercise exr:pqcs-fors-count {level=3}
Parametreleri $k$ ve $a$ olan, $t = 2^a$ olmak üzere, bir FORS anahtarı, $b_i$ sayıları bağımsız ve düzgün dağılımlı olan $r$ mesaj imzalamıştır. Bir taklitçi düzgün dağılımlı yeni bir mesaj alır. O mesajın $k$ gizli değerinin hepsi $r$ imzada gösterilmişse kazanır.

1. $p_r = \big(1 - (1 - 1/t)^r\big)^k$ olasılıkla kazandığını gösterin.
2. @sec:pqcs-slh-dsa kısmındaki sınır olan $p_r \le (r/t)^k$'yi gösterin.
3. 128s kümesindeki gibi $k = 14$ ve $a = 12$ olsun. $p_r \ge 2^{-64}$ olan en küçük $r$'yi ve $p_r \ge \frac12$ olan en küçük $r$'yi bulun.
4. $r = 8$ için taklitçi bir mesaj yerine düzgün dağılımlı $2^{64}$ mesaj denesin. Kazanma şansını sınırlayın.
:::

::: exercise exr:pqcs-hybrid-oracle {level=3}
Bu alıştırma, @sec:pqcs-next kısmındaki hibrit anahtar değişimi için verilen argümanı kesinleştirir. $F$, çıktıları 32 bayt olan rastgele bir kâhin (@def:hmsg-random-oracle) olsun. $S_1$ ve $S_2$, her biri 32 bayt olan iki ortak sır, $T$ de konuşma kaydı olsun. Oturum anahtarı $F(S_1, S_2, T)$'dir. İdealleştirme olarak $S_2$, $N$ değerlik bir küme üzerinde düzgün dağılımlı ve $S_1$ ile $T$'den bağımsız olsun.

$\mathcal{A}$ saldırganı $S_1$, $T$ ve bir $Z$ değeri alır. Hilesiz bir yazı tura ile bir $b$ biti çekilir; $b = 1$ ise $Z = F(S_1, S_2, T)$'dir, $b = 0$ ise $Z$, 32 baytlık dizgiler üzerinde düzgün dağılımlıdır. $\mathcal{A}$, $F$'ye en çok $q$ kez sorar ve bir $b'$ tahmini döndürür.

1. $\lvert \Pr[b' = b] - \frac12 \rvert \le q/(2N)$ olduğunu gösterin. @lem:secd-difference lemmasını, $\mathcal{A}$'nın $F$'ye $(S_1, S_2, T)$ noktasını sorması olayıyla kullanın.
2. Sınırı $N = 2^{256}$ ve $q = 2^{64}$ için hesaplayın.
3. Oturum anahtarı, $S_2$ olmadan, $F(S_1, T)$ olsun. Tek sorgulu bir saldırgan verin ve avantajını bulun. Aynısını, 64 baytlık düzgün dağılımlı bir dizgiye karşı, $F$'siz $S_1 \| S_2$ oturum anahtarı için yapın.
:::

::: exercise exr:pqcs-gauss-reject {level=4 source=lyubashevsky2012}
Lyubashevsky [@lyubashevsky2012], @thm:pqcs-aborts teoremindeki kutuların yerine normal dağılımlar koydu. Bu alıştırma fikri bir boyutta, $\mathbb{R}$ üzerindeki yoğunluklarla gösterir. $\varphi_\sigma(z) = e^{-z^2/(2\sigma^2)} / (\sigma \sqrt{2\pi})$, $T > 0$ ve $\lvert v \rvert \le T$ olsun ve $y$'nin yoğunluğu $\varphi_\sigma$ olsun. O zaman $z = y + v$'nin yoğunluğu $g_v(z) = \varphi_\sigma(z - v)$'dir. @def:rejection-sampler tanımının örnekleyicisini $f = \varphi_\sigma$ hedefi, $g_v$ önerisi ve bir $M$ sabitiyle çalıştırın. $X$ standart normal bir değişken olsun.

1. $v \ne 0$ iken $f/g_v$'nin üst sınırı olmadığını, yani hiçbir $M$'nin @eq:sim-envelope koşulunu sağlamadığını gösterin.
2. $k > 0$ ve $M = \exp(kT/\sigma + T^2/(2\sigma^2))$ olsun. $B$, $f > M g_v$ olan küme olsun. $\int_B f \le \eta = \Pr[X > k]$ olduğunu gösterin.
3. Her turun $(1 - \eta)/M$ ile $1/M$ arasında bir olasılıkla kabul ettiğini gösterin. Her $A$ olayı için çıktının $A$'da olması olasılığının $\int_A f$'den en çok $\eta/(1 - \eta)$ kadar farklı olduğunu gösterin.
4. $\eta \le \varphi_1(k)/k$ olduğunu gösterin. $k = 12$ ve $\sigma = 12T$ için $M$'yi ve bu sınırı hesaplayın.
:::

::: exercise exr:pqcs-quantum-queries {level=4 source=hhk2017}
Bir kuantum saldırgan, rastgele bir kâhine girdilerin bir süperpozisyonunu gönderebilir ve cevapların süperpozisyonunu alır. Hofheinz, Hövelmanns ve Kiltz böyle saldırganlar için de sınırlar verir [@hhk2017]. İspatlarını okumadan önce @thm:pqcs-fujisaki-okamoto ispatı üzerine kısa bir rapor yazın.

1. İspatın, $\mathcal{A}$'nın bir kâhine sorduğu noktaları kullanan adımlarını listeleyin ve her adımın bunlarla ne yaptığını söyleyin.
2. Bu adımların bir kuantum saldırgan için neden başarısız olduğunu açıklayın.
3. Hangi adımlar bir kuantum saldırgan için değişiklik olmadan geçerlidir ve neden?
:::

::: exercise exr:pqcs-failure-convolution {level=2 compute=true}
@prop:pqcs-correctness önermesinin ML-KEM-768 için verdiği sınırı @sec:pqcs-ml-kem kısmındaki evrişimle hesaplayın.

1. $d = 10$ ve $d = 4$ için, düzgün dağılımlı $x \in \mathbb{Z}_q$ ile, $\{-1664, \dots, 1664\}$ içinde alınan $\mathrm{Decompress}_d(\mathrm{Compress}_d(x)) - x$'in dağılımını hesaplayın. Aralığını ve varyansını verin.
2. $N$'nin bir katsayısının dağılımını üç parçanın evrişimi olarak hesaplayın. Birinci parça, $B_{\eta_1}$'in iki değerinin $kn$ çarpımının toplamıdır. İkinci parça, $B_{\eta_1}$'in bir değeri ile, $B_{\eta_2}$'nin bir değerinin ve $d_u$ için bir yuvarlama hatasının toplamının $kn$ çarpımının toplamıdır. Üçüncü parça, $B_{\eta_2}$'nin bir değeri artı $d_v$ için bir yuvarlama hatasıdır. Varyansın, parçaların varyanslarının toplamı olduğunu kontrol edin.
3. $\log_2 (256 \Pr[\lvert N_i \rvert \ge 832])$'yi hesaplayın ve $-164.8$ ile karşılaştırın. Aynısını ML-KEM-512 ve ML-KEM-1024 için yapın.
4. Hem $0$ bitinin hem $1$ bitinin doğru çözüldüğü $N_i$'lerin kümesini bulun ve 832 eşiğini açıklayın.
:::

::: exercise exr:pqcs-lean {level=2 lean=true}
@sec:pqcs-ntt, 17'nin 3329 modülündeki mertebesinin 256 olduğunu art arda kare alarak gösterir. Bunu Lean'de ispatlayın. Mathlib'de `orderOf_eq_prime_pow` vardır: bir $p$ asalı için $x^{p^n} \ne 1$ ve $x^{p^{n+1}} = 1$ ise $x$'in mertebesi $p^{n+1}$'dir. İki koşul sonlu hesaplardır ve onları `decide` kontrol eder.

```lean
example : orderOf (17 : ZMod 3329) = 256 := by
  sorry
```
:::
