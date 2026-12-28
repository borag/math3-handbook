---
title: Alıştırmalar
source: content/C9-cryptography/07-elliptic-curves/exercises.md
source_hash: "3f572a29"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:eccp-double {level=1}
$G = (2, 166)$'nın $\mathbb{F}_{1019}$ üzerindeki $y^2 = x^3 - 3x + 41$ asal eğrisi üzerinde olduğunu elle kontrol edin. Sonra $2G$'yi @eq:glaw-short-add içindeki teğet formülüyle hesaplayın. $2 \cdot 166$'nın 1019 modülündeki tersini genişletilmiş Öklid algoritmasıyla bulun ve $(974, 532)$ sonucunun eğri üzerinde olduğunu kontrol edin.
:::

::: exercise exr:eccp-edwards-identity {level=1}
$E_d$, @def:eccp-edwards içindeki gibi bir Edwards eğrisi olsun. Yalnızca @eq:eccp-edwards-add kullanarak $E_d$'nin her $P = (x, y)$ noktası için $(0, 1) + P = P$ ve $(x, y) + (-x, y) = (0, 1)$ olduğunu gösterin. Sonra mertebesi 2 olan tek noktanın $(0, -1)$ olduğunu gösterin.
:::

::: exercise exr:eccp-degree-1021 {level=1}
@sec:eccp-mov kısmının söylediği gibi, $\mathbb{F}_{1019}$ üzerindeki $y^2 = x^3 - 3x + 41$ asal eğrisinin $n = 1021$'e göre gömme derecesinin 340 olduğunu gösterin. $1019 \equiv -2 \pmod{1021}$'i, $1020 = 2^2 \cdot 3 \cdot 5 \cdot 17$ çarpanlara ayrılışını ve ardışık kare almayı kullanın. $-2$'nin hangi kuvvetlerini hesaplamanız gerekir?
:::

::: exercise exr:eccp-invalid-count {level=2}
@alg:eccp-invalid-curve içinde adım 3'ün aramaları $\ell_1 + \dots + \ell_r$'den az toplamaya mal olur. (a) $n = 1021$ olan asal eğri için, çarpımı en az 1021 olan farklı asalların her kümesinin toplamının en az 26 olduğunu gösterin ve 26'ya ulaşan kümeyi bulun. (b) @ex:eccp-invalid-curve ayrıca mertebesi $1001 < 1021$ olan tek bir nokta kullanır. Bu noktanın $k$'yi bulmaya neden yettiğini açıklayın.
:::

::: exercise exr:eccp-montgomery-proof {level=2}
@prop:eccp-montgomery-form önermesinin 2. maddesini ispatlayın. $f(u) = u^3 + Au^2 + u$, $P = (u_1, v_1)$ ve $Q = (u_2, v_2)$ olsun. (a) $S = f(u_1) + f(u_2) - (A + u_1 + u_2)(u_1 - u_2)^2$ ile $u(P \pm Q) = (S \mp 2Bv_1v_2)/(u_1 - u_2)^2$ olduğunu gösterin. (b) $S = (u_1 + u_2)(u_1u_2 + 1) + 2Au_1u_2$ ve $S^2 - 4f(u_1)f(u_2) = (u_1 - u_2)^2(u_1u_2 - 1)^2$ olduğunu gösterin ve @eq:eccp-xadd eşitliğini çıkarın. (c) $u(2P)$ formülünü ispatlayın. (d) İki formülü de @fig:eccp-ladder şeklindeki sayılarla kontrol edin.
:::

::: exercise exr:eccp-supersingular-proof {level=2}
@prop:eccp-supersingular-degree önermesini ispatlayın. Hasse sınırını (@thm:ecff-hasse) kullanarak izin 0 olduğunu gösterin. Sonra $n \mid p + 1$ olan bir $n > 2$ asalının $p$ olmadığını, $p - 1$'i bölmediğini ve $p^2 - 1$'i böldüğünü gösterin.
:::

::: exercise exr:eccp-ddh-pairing {level=2}
$\langle P \rangle$'nin mertebesi $n$ asalı olsun ve $\hat{e}(P, P)$'nin mertebesinin $n$ olduğu bir $\hat{e}$ değiştirilmiş eşleşmesi bulunsun. @eq:eccp-ddh-test sağlandığında 1 döndüren $\mathcal{D}$ ayırt edicisini açıkça yazın. @def:dlgc-ddh içindeki gibi, bir Diffie-Hellman üçlüsünde ve rastgele bir üçlüde çıktısının 1 olma olasılığını hesaplayın ve avantajının $1 - 1/n$ olduğunu gösterin. Kaç eşleşme hesaplar?
:::

::: exercise exr:eccp-joux-proof {level=2}
@prop:eccp-joux önermesini ispatlayın. Madde 2 için, bilineer problemin algoritmasını betimleyin ve girdisinin dağılımının neden dinleyicinin görünümünün dağılımıyla tam olarak aynı olduğunu açıklayın.
:::

::: exercise exr:eccp-bf-malleable {level=2}
(a) Saldırganın ayrıca $c^*$ dışındaki her şifreli metnin $id^*$ altında şifresinin çözülmesini isteyebildiği bir oyunda @eq:eccp-bf şemasının güvenli olmadığını gösterin. Avantajı $\frac12$ olan bir saldırgan verin. (b) @ex:eccp-ibe içinde Bob, $(U, \texttt{5439})$'dan hangi mesajı okur? (c) Otoritenin, herhangi bir ad için her $(U, V)$ şifreli metninin şifresini, önce $d_{id}$'yi hesaplamadan, yalnızca $s$ ana anahtarıyla çözebildiğini gösterin.
:::

::: exercise exr:eccp-square-d {level=3}
$p > 3$ olsun ve $d = c^2$, $\mathbb{F}_p$ içinde $d \ne 1$ olan sıfırdan farklı bir kare olsun. (a) $x_1y_1 \ne 0$ olan bir $(x_1, y_1) \in E_d(\mathbb{F}_p)$ alın. $(x_2, y_2) = (1/(cy_1), -1/(cx_1))$'in $E_d$ üzerinde olduğunu ve $dx_1x_2y_1y_2 = -1$, dolayısıyla @eq:eccp-edwards-add formülünün birinci paydasının 0 olduğunu gösterin. (b) Öteki paydayı 0 yapan ikinci bir nokta bulun. (c) $p = 1019$, $d = 4$ ve $(x_1, y_1) = (2, 605)$ için iki noktayı da hesaplayın. (d) @thm:eccp-edwards-complete teoreminin 1. maddesinin ispatı bu $d$ için nerede bozulur?
:::

::: exercise exr:eccp-glv-proof {level=3}
@prop:eccp-glv önermesinin 3. maddesinin birinci iddiasını ispatlayın. $\Lambda$, @sec:eccp-endomorphisms kısmındaki, $\mathbb{Z}^2$ içindeki indeksi $n$ olan kafes olsun. (a) $v_1$, $\Lambda$'nın sıfırdan farklı en kısa vektörlerinden biri, $v_2$ de $\Lambda$'nın $v_1$'in katı olmayan en kısa vektörlerinden biri olsun. $2\lvert v_1 \cdot v_2 \rvert \le \lvert v_1 \rvert^2$ olduğunu ve $v_1, v_2$'nin $\Lambda$'nın bir tabanı olduğunu gösterin. $\lvert v_1 \rvert \lvert v_2 \rvert \le 2n/\sqrt{3}$ sonucunu çıkarın. (b) $(a, b) \in \Lambda$ için $n$'nin $a^2 - ab + b^2$'yi böldüğünü gösterin ve $\lvert v_1 \rvert^2 \ge 2n/3$ sonucunu çıkarın. (c) @sec:eccp-endomorphisms kısmındaki yuvarlamanın $\lvert k_1 \rvert, \lvert k_2 \rvert \le \sqrt{2n}$ verdiği sonucuna varın.
:::

::: exercise exr:eccp-modified-pairing-proof {level=3}
@prop:eccp-modified-pairing önermesini ispatlayın. (a) $\phi$'nin $E(\mathbb{F}_{p^2})$'yi kendisine götürdüğünü, grup işlemini koruduğunu ve $\phi(\phi(R)) = -R$ eşitliğini sağladığını gösterin. (b) $\phi(P) \notin E(\mathbb{F}_p)$, $n \ne p$ ve $n \nmid p - 1$ olduğunu gösterin ve $\phi$'nin $P$ için bir bozma dönüşümü olduğu sonucunu çıkarın. (c) $\hat{e}$'nin çift doğrusal ve simetrik olduğunu, $\hat{e}(P, P)$'nin mertebesinin $n$ olduğunu ve değerlerinin $\mathbb{F}_{p^2}$ içinde olduğunu ispatlayın.
:::

::: exercise exr:eccp-degree-count {level=3}
$p \ge 225$ bir asal olsun. (a) $n_{\min} = p + 1 - 2\sqrt{p}$'nin $1 \le k \le 6$ için $n_{\min}^{k + 1} > p^k$ eşitsizliğini sağladığını gösterin. $n_{\min} = (\sqrt{p} - 1)^2$'yi ve Bernoulli eşitsizliğini kullanın. (b) Hasse aralığındaki $n \ne p$ asallarından en çok 20'sinin gömme derecesinin en çok 6 olduğu sonucunu çıkarın. 1 derecesinin hiç asal vermediğini gösterin. (c) $p = 1019$ için program $k \le 6$ olan $p^k - 1$ sayılarını çarpanlarına ayırır. Çarpanlar sırasıyla $2 \cdot 509$, $2^3 \cdot 3 \cdot 5 \cdot 17 \cdot 509$, $2 \cdot 7 \cdot 509 \cdot 148\,483$, $2^4 \cdot 3 \cdot 5 \cdot 13 \cdot 17 \cdot 509 \cdot 39\,937$, $2 \cdot 71 \cdot 509 \cdot 1301 \cdot 11\,683\,891$ ve $2^3 \cdot 3^2 \cdot 5 \cdot 7 \cdot 17 \cdot 19 \cdot 509 \cdot 18\,199 \cdot 148\,483$'tür. Hasse aralığının kaç asalının derecesi en çok 6'dır? @fig:eccp-degrees ile karşılaştırın.
:::

::: exercise exr:eccp-cgl-mirror {level=3}
$p \equiv 3 \pmod 4$ ve $E_0 : y^2 = x^3 - x$ olsun; yürüyüşler @alg:eccp-cgl içindeki gibi olsun. (a) $s$ uzunluğundaki bir dizginin yürüyüşünün çekirdeğinin, mertebesi 2 olan noktası $(1, 0)$ ya da $(-1, 0)$ olan, $2^s$ mertebeli devirli bir alt grup olduğunu gösterin. (b) $E_0[2^s]$'nin, mertebesi 2 olan noktası verilmiş, tam olarak $2^{s - 1}$ tane $2^s$ mertebeli devirli alt grubu olduğunu gösterin. (c) $s$ uzunluğundaki yürüyüşlerin böyle $2^s$ alt grubun hepsini, her birini bir kez, verdiği sonucunu çıkarın. (d) Her $w$ dizgisi için $H(0w) = H(1w')$ olan aynı uzunlukta bir $w'$ dizgisi olduğunu ispatlayın.
:::

::: exercise exr:eccp-sidh-torsion {level=3}
$E$, $\mathbb{F}_{p^2}$ üzerinde bir eliptik eğri, $\alpha : E \to E_A$, $D$ dereceli ayrılabilir bir izojeni ve $N$, $D$ ile ve $p$ ile aralarında asal olsun. $P_B, Q_B$, $E[N]$'nin bir tabanı olsun. (a) $\alpha$'nın $E[N]$ üzerinde birebir olduğunu, $\alpha(P_B), \alpha(Q_B)$'nin $E_A[N]$'nin bir tabanı olduğunu ve bu iki noktanın $\alpha$'yı $E[N]$'nin tamamında belirlediğini gösterin. (b) $e_N(\alpha(P_B), \alpha(Q_B)) = e_N(P_B, Q_B)^D$ olduğunu gösterin. (c) $\alpha' : E \to E_A$, $E[N]$ üzerinde $\alpha$ ile aynı olan $D$ dereceli bir izojeni olsun. $N^2 > 4D$ ise $\alpha' = \alpha$ olduğunu gösterin. (d) (c) şıkkı, @sec:eccp-isogenies kısmındaki SIDH'nin açık verileri hakkında ne söyler, ne söylemez?
:::

::: exercise exr:eccp-fermat-quotient {level=4 source=smart1999}
@alg:eccp-smart içindeki saldırı, bir logaritmayı $p$ mertebeli bir gruptan $\mathbb{F}_p$'nin toplamsal grubuna taşır. Bu alıştırma aynı düşüncenin $\mathbb{F}_p^\times$ grubu için neden başarısız olduğunu sorar. (a) $p$ ile aralarında asal bir $a$ tam sayısı için $q(a) = (a^{p - 1} - 1)/p \bmod p$ koyun. $q$'nun yalnızca $a$'nın $p^2$ modülündeki değerine bağlı olduğunu ve $q(ab) \equiv q(a) + q(b) \pmod p$ olduğunu gösterin. (b) $q(a + pc) \equiv q(a) - c/a \pmod p$ olduğunu gösterin. Demek ki $q$, $\mathbb{F}_p^\times$ üzerinde bir dönüşüm tanımlamaz. (c) @thm:eccp-anomalous ile farkı açıklayın. $\psi_P$'nin, $\tilde{P}$'nin sabit bir yükseltilmiş eğri üzerindeki yükseltmesinin seçimine bağlı olmadığını gösterin. Grubun $p$ mertebesinin kullanıldığı adımı ve $\mathbb{F}_p^\times$ için $p - 1$ mertebesinin aynısını yapmadığı adımı gösterin. (d) $\mathbb{F}_p^\times$'dan $\mathbb{F}_p$'nin toplamsal grubuna her homomorfizmanın 0 olduğunu gösterin.
:::

::: exercise exr:eccp-anomalous-compute {level=2 compute=true}
$\mathbb{F}_{1019}$ üzerindeki $y^2 = x^3 + 5x + 33$ anormal eğrisinde $\tilde{P} = (2, 207)$ ve $\tilde{Q} = (529, 515)$ alın. `curves` paketinin `Curve` türü ve $1019^2$ modülü ile @ex:eccp-anomalous örneğini izleyin: iki noktayı da aynı tam sayılarla yükseltin, $1019^2$ modülünde $A$, $B$, $S = 1018P$ ve $T = 1018Q$'yu, sonra $\psi_P$, $\psi_Q$ ve $k$'yi hesaplayın. $k$'yi `Mul` ile kontrol edin. Sonra $\tilde{P}$ aynı nokta olduğu hâlde $\psi_P$'nin neden @ex:eccp-anomalous içindeki 364 değeri olmadığını açıklayın.
:::

::: exercise exr:eccp-lean {level=2 lean=true}
Asal mertebeli bir grup devirlidir, bu yüzden asal eğrinin her $G \ne O$ noktası onun grubunu üretir. Bunu, noktalar grubunun 1021 elemanı olan bir eğri için Lean'de ispatlayın. Mathlib, bir afin Weierstrass eğrisinin noktalarını, toplamsal bir grup yapısıyla `W.Point` olarak tanımlar. Ayrıca, 1021'in asal olduğu olgusunu bir `Fact (Nat.Prime 1021)` örneği (instance) olarak gerektiren `isAddCyclic_of_prime_card` vardır.

```lean
example {F : Type*} [Field F] [DecidableEq F] (W : WeierstrassCurve.Affine F)
    (h : Nat.card W.Point = 1021) : IsAddCyclic W.Point := by
  sorry
```
:::
