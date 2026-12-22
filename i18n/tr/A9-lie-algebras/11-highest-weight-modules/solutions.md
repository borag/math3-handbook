---
title: "Çözümler"
source: content/A9-lie-algebras/11-highest-weight-modules/solutions.md
source_hash: "6dfa5c1e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hwm-opening
1. $e_i \otimes e_j^*$ vektörünün ağırlığı $\varepsilon_i - \varepsilon_j$'dir. Demek ki ağırlıklar, katlılığı $1$ olan altı kök ve katlılığı $3$ olan $0$'dır. Adjoint modülün $0$'daki katlılığı $2$'dir. Öteki noktalar uyuşur.
2. $i + j + k = 3$ olan $e_1^ie_2^je_3^k$ çarpımının ağırlığı $i\varepsilon_1 + j\varepsilon_2 + k\varepsilon_3$'tür. On ağırlık, bir üçgenin $3\varepsilon_i$ köşeleri, her kenar üzerinde iki nokta ve merkezde, $e_1e_2e_3$'ten gelen $0$'dır. Bütün katlılıklar $1$'dir. Aranan vektör $e_1^3$'tür.
3. $v = \sum_{i \leq j} c_{ij}e_ie_j$ olsun. O zaman $E_{12}v = c_{12}e_1^2 + 2c_{22}e_1e_2 + c_{23}e_1e_3$'tür, dolayısıyla $c_{12} = c_{22} = c_{23} = 0$'dır. Şimdi $E_{23}v = c_{13}e_1e_2 + 2c_{33}e_2e_3$'tür, dolayısıyla $c_{13} = c_{33} = 0$'dır. Geriye $v = c_{11}e_1^2$ kalır.
:::

::: answer chk:hwm-weights
1. $\varepsilon_1 = \omega_1$, $\varepsilon_2 = -\omega_1 + \omega_2$ ve $\varepsilon_3 = -\omega_2$'dir. Yalnızca $\varepsilon_1$ baskındır.
2. $A_2$ için $-\omega_1 = (-1, 0)$'dır; sonra $s_1$, $(1, -1)$'i ve $s_2$, $(0, 1)$'i verir, dolayısıyla cevap $\omega_2$'dir. $B_2$ ve $G_2$ için $-1 = w_0$ elemanı $W$'dedir, dolayısıyla cevap $\omega_1$'dir.
3. $\mathfrak{sl}_2$ için evet: $\langle\tfrac12\alpha_1, \alpha_1\rangle = 1$'dir ve bu, $V(1)$'in en yüksek ağırlığıdır. $\mathfrak{sl}_3$ için hayır, çünkü $\langle\tfrac12\alpha_1, \alpha_2\rangle = -\tfrac12$ bir tam sayı değildir.
:::

::: answer chk:hwm-highest
1. $E_{1n}$ böyle bir vektördür: $i < j$ için $[E_{ij}, E_{1n}]$ parantezi $0$'dır, çünkü $j \neq 1$ ve $i \neq n$'dir. Ağırlığı $\varepsilon_1 - \varepsilon_n = \alpha_1 + \dots + \alpha_{n-1}$'dir.
2. Hayır. $(v, v')$'nün, ağırlığı $\nu$ olan ve $V \oplus V'$'yü üreten bir en yüksek ağırlık vektörü olduğunu varsayalım. O zaman $v$, $V$'yi, $v'$ ise $V'$'yü üretir. Demek ki ikisi de $0$ değildir ve ikisi de ağırlığı $\nu$ olan en yüksek ağırlık vektörleridir. Bir modülün en yüksek ağırlığı biriciktir, dolayısıyla iki en yüksek ağırlık da $\nu$'dür. Oysa bunlar farklıdır.
:::

::: answer chk:hwm-verma
1. $\min(4, 2) + 1 = 3$. $\gamma = \alpha_1 + \alpha_2$ için tek terimliler $E_{21}E_{32}v_\lambda$ ve $E_{31}v_\lambda$'dır.
2. $\mathbb{C}$ aşikâr modülü, en yüksek ağırlığı $0$ olan indirgenemez bir en yüksek ağırlık modülüdür. Demek ki $L(0)$'dır. $N(0)$'ın ağırlıkları, $\gamma \in Q^+$ ve $\gamma \neq 0$ olan bütün $-\gamma$'lardır; katlılıkları $p(\gamma)$'dır.
:::

::: answer chk:hwm-sl2
1. $c$'nin skalerine göre $M(\lambda)$ yalnızca $M(\lambda)$'nın ve $M(-\lambda - 2)$'nin içinde bulunabilir. @prop:hwm-sl2-verma gereğince ikinci durum, $m = -\lambda - 2$, $\geq 0$ olan bir tam sayı olduğunda ortaya çıkar. Demek ki cevap $\lambda \leq -2$ tam sayılarıdır.
2. $e$, her $v_i$'yi $(\lambda - i + 1)v_{i-1}$'e götürür. Demek ki çekirdeği $v_0$ ile, $i \geq 1$ ve $i = \lambda + 1$ olan $v_i$'ler gerer. Boyutu, $\lambda$ sayısı $\geq 0$ olan bir tam sayı ise $2$, değilse $1$'dir.
3. $\lambda(h_{\alpha_1}) = 2$ ve $\lambda(h_{\alpha_2}) = 0$'dır. Vektörler, ağırlığı $2\varepsilon_1 - 3\alpha_1 = -\varepsilon_1 + 3\varepsilon_2$ olan $E_{21}^3v_\lambda$ ve ağırlığı $2\varepsilon_1 - \varepsilon_2 + \varepsilon_3$ olan $E_{32}v_\lambda$'dır.
:::

::: answer chk:hwm-finite
1. Yalnızca $\lambda = 0$ için. Boyutu $1$ olan bir modül tek bir ağırlık uzayıdır, dolayısıyla $W$, $\lambda$'yı sabit bırakır ve $s_i\lambda = \lambda$, her $i$ için $\langle\lambda, \alpha_i\rangle = 0$ verir. $L(0)$ modülü aşikâr modüldür.
2. Yalnızca $f_2$. Burada $\langle\lambda, \alpha_2\rangle = 0$'dır, dolayısıyla @thm:hwm-dominant-finite teoreminin ispatındaki gibi $f_2v = 0$'dır. $f_1$'in bir kuvveti $v$'yi sıfırlasaydı $U(S_1)v$ sonlu boyutlu olurdu ve @thm:sltw-classification gereğince $\tfrac12$ bir tam sayı olurdu.
3. $\leq (2, 0)$ olan baskın ağırlıklar $(2, 0)$ ve $(0, 1)$'dir. Yörüngeler $(2, 0), (-2, 2), (0, -2)$ ve $(0, 1), (1, -1), (-1, 0)$'dır. Bunlar simetrik karenin altı noktasıdır.
:::

::: answer chk:hwm-examples
1. $\omega_2 = \varepsilon_1 + \varepsilon_2$ olmak üzere $L(\omega_2)$'dir. Duali $L(\omega_{4-2})$'dir, dolayısıyla dualine izomorftur.
2. $L(0, 2)$'dir; ağırlıkları $-2\varepsilon_i$ ve $i < j$ için $-\varepsilon_i - \varepsilon_j$'dir.
3. Adjoint modül bir indirgenemez $L(\theta)$'dır. Killing formu, $\mathfrak{g}$'den $\mathfrak{g}^*$'a bir izomorfizma verir. Demek ki $L(\theta) \cong L(-w_0\theta)$ ve $-w_0\theta = \theta$'dır.
:::

::: answer chk:hwm-limits
1. Koşul, $(\lambda + \rho)(h) = \lambda + 1$'in $\geq 1$ olan bir tam sayı olmasıdır. Demek ki $\lambda$ bir $m \geq 0$ tam sayısıdır ve adım $-m - 2$'yi verir. Bunlar, indirgenebilir $M(m)$ modülleri ve alt modülleridir.
2. $i = 1, 2$ için $(\lambda + \rho)(h_{\alpha_i}) = \tfrac12$ bir tam sayı değildir. $\beta = \alpha_1 + \alpha_2$ için $h_\beta = h_{\alpha_1} + h_{\alpha_2}$ ve $(\lambda + \rho)(h_\beta) = 1$'dir. Demek ki $\beta$ için olan adım $\lambda - \alpha_1 - \alpha_2$'ye götürür. Burada hiçbir basit kök bir adım vermez.
:::

## Alıştırmalar

::: solution exr:hwm-fundamental-a2
1. $\omega_1 = x\alpha_1 + y\alpha_2$ için denklemler $2x - y = 1$ ve $-x + 2y = 0$'dır. Demek ki $x = 2y$, $3y = 1$ ve $\omega_1 = \tfrac13(2\alpha_1 + \alpha_2)$'dir. İki kökün yerlerini değiştirmek $\omega_2$'yi verir.
2. $(\alpha_i, \alpha_i) = 2$ olduğunda $\langle\lambda, \alpha_i\rangle = (\lambda, \alpha_i)$'dir. Demek ki $(\omega_1, \omega_1) = \tfrac13(2 \cdot 1 + 0) = \tfrac23$ ve aynı biçimde $(\omega_2, \omega_2) = \tfrac23$'tür, $(\omega_1, \omega_2) = \tfrac13(2 \cdot 0 + 1) = \tfrac13$'tür. Uzunluk $\sqrt{2/3}$'tür. Açının kosinüsü $\tfrac12$'dir, dolayısıyla açı $60^\circ$'dir.
:::

::: solution exr:hwm-index-a2
1. @exr:hwm-fundamental-a2 gereğince $a\omega_1 + b\omega_2 = \tfrac13(2a + b)\alpha_1 + \tfrac13(a + 2b)\alpha_2$'dir. $2a + b = 3a - (a - b)$ ve $a + 2b = 3b + (a - b)$ olduğundan, iki katsayı da ancak ve ancak $3$, $a - b$'yi bölüyorsa tam sayıdır.
2. $\Lambda \to \mathbb{Z}/3$, $a\omega_1 + b\omega_2 \mapsto a - b$ dönüşümü, çekirdeği $Q$ olan örten bir homomorfizmadır. $0$, $\omega_1$, $\omega_2$'yi $0$, $1$, $-1$'e götürür.
:::

::: solution exr:hwm-triangles
1. $\varepsilon_1$, $\varepsilon_2 = \varepsilon_1 - \alpha_1$ ve $\varepsilon_3 = \varepsilon_1 - \alpha_1 - \alpha_2$. Dual için: $-\varepsilon_3$, $-\varepsilon_2 = -\varepsilon_3 - \alpha_2$ ve $-\varepsilon_1 = -\varepsilon_3 - \alpha_1 - \alpha_2$.
2. $h_{\alpha_1} = \operatorname{diag}(1, -1, 0)$ ve $h_{\alpha_2} = \operatorname{diag}(0, 1, -1)$'dir. Demek ki $\varepsilon_1, \varepsilon_2, \varepsilon_3$; $(1, 0)$, $(-1, 1)$ ve $(0, -1)$'i verir. $-\varepsilon_3, -\varepsilon_2, -\varepsilon_1$ ağırlıkları $(0, 1)$, $(1, -1)$ ve $(-1, 0)$'ı verir.
:::

::: solution exr:hwm-partition
1. $c = 0, 1, 2$ için, $\alpha_1 + \alpha_2$ kökü $c$ kez, $\alpha_1$ ile $\alpha_2$'nin her biri $2 - c$ kez geçer.
2. Üç tane vardır: bir kez $\alpha_1 + 2\alpha_2$; birer kez $\alpha_1 + \alpha_2$ ve $\alpha_2$; bir kez $\alpha_1$ ve iki kez $\alpha_2$.
3. Basit kökler pozitif köklerdir. Demek ki $\gamma$'nın katsayıları $\gamma$ için bir aile verir ve $p(\gamma) \geq 1$'dir. $k\alpha_i$ için bir ailede, başka bir basit kökteki katsayısı pozitif olan hiçbir pozitif kök geçemez. Böyle bir katsayısı olmayan biricik pozitif kök $\alpha_i$'dir, çünkü $\alpha_i$'nin başka hiçbir pozitif katı kök değildir. Demek ki $\alpha_i$, $k$ kez geçer ve bu, biricik ailedir.
:::

::: solution exr:hwm-index-rank-two
1. $B_2$ için $\omega_1 = \alpha_1 + \alpha_2$ ve $\omega_2 = \tfrac12(\alpha_1 + 2\alpha_2)$'dir. Demek ki $a\omega_1 + b\omega_2 = (a + \tfrac b2)\alpha_1 + (a + b)\alpha_2$'dir ve bu, ancak ve ancak $b$ çift sayı ise $Q$'dadır. Bölüm grubunun mertebesi $2$'dir. $G_2$ için $\omega = 2\alpha_1 + \alpha_2$ koyun. O zaman $\langle\omega, \alpha_1\rangle = 4 - 3 = 1$ ve $\langle\omega, \alpha_2\rangle = -2 + 2 = 0$'dır, dolayısıyla $\omega = \omega_1$'dir. Aynı biçimde $\langle 3\alpha_1 + 2\alpha_2, \alpha_1\rangle = 6 - 6 = 0$ ve $\langle 3\alpha_1 + 2\alpha_2, \alpha_2\rangle = -3 + 4 = 1$'dir. Demek ki $\Lambda = Q$'dur.
2. $\omega_k = \varepsilon_1 + \dots + \varepsilon_k$ olduğundan $\Lambda$'nın her elemanı, $c_i$ tam sayılarıyla bir $\sum c_i\varepsilon_i$'nin $H$'ye kısıtlanmışıdır. Bu tam sayılar, hepsine aynı tam sayıyı ekleme farkıyla biriciktir. Demek ki $\sum c_i$, $n$ modülünde iyi tanımlıdır ve $\omega_1 \mapsto 1$ olan bir $\Lambda \to \mathbb{Z}/n$ homomorfizması elde ederiz. Bu homomorfizma örtendir. $\sum c_i = nc$ ise her $c_i$'den $c$'yi çıkarırız ve $\sum c_i = 0$ olduğunu varsayabiliriz. O zaman $\sum c_i\varepsilon_i = \sum_k (c_1 + \dots + c_k)\alpha_k \in Q$'dur. Tersine, kökler $0$'a gider. Demek ki çekirdek $Q$'dur ve $\Lambda/Q \cong \mathbb{Z}/n$'yi $\omega_1$'in sınıfı üretir.
:::

::: solution exr:hwm-finite-dominant
1. $\beta = \sum k_i\alpha_i \in \Phi^+$ için $\sum k_i \geq 1$ olmak üzere $(\lambda + \beta)(h) = \lambda(h) + \sum k_i$'dir. Demek ki $\lambda + \beta$ bir ağırlık değildir ve $L_\beta v \subseteq V_{\lambda + \beta} = 0$'dır.
2. $v$ vektörü $V$'yi üretir, dolayısıyla $V$, en yüksek ağırlığı $\lambda$ olan bir en yüksek ağırlık modülüdür. @thm:hwm-structure gereğince öteki her ağırlık, en az biri $0$'dan farklı olan $k_i \geq 0$ tam sayılarıyla $\mu = \lambda - \sum k_i\alpha_i$'dir. Demek ki $\lambda(h) - \mu(h) = \sum k_i \geq 1$'dir.
3. @prop:hwm-weights-integral gereğince $\lambda \in \Lambda$'dır ve $s_i\lambda = \lambda - \langle\lambda, \alpha_i\rangle\alpha_i$ bir ağırlıktır. Demek ki $\lambda(h) - (s_i\lambda)(h) = \langle\lambda, \alpha_i\rangle$, 2. maddeye göre $0$'dır ya da en az $1$'dir. Buradan $\lambda$ baskındır ve @thm:hwm-classification gereğince $V \cong L(\lambda)$'dır. $\lambda$'nın biricikliği 2. maddededir: $\lambda(h)$ sayısı yalnız bir ağırlık için en büyüktür.
:::

::: solution exr:hwm-sl-n-fundamental
1. $w = \sum c_Se_S$'yi bütün $E_{i,i+1}$'ler sıfırlasın ve $S \neq \{1, \dots, k\}$ olsun. O zaman $i + 1 \in S$ ve $i \notin S$ olan bir $i$ vardır. $E_{i,i+1}w$ vektörü, $i + 1 \in T$, $i \notin T$ olan bütün $T$'ler üzerinden $\pm c_Te_{T'}$'lerin toplamıdır; burada $T'$, $T$'nin, $i + 1$'in yerine $i$ konmuş hâlidir. $T'$ kümeleri birbirinden farklıdır, dolayısıyla $c_S = 0$'dır. Buradan $w$, $e_1 \wedge \dots \wedge e_k$'nin bir katıdır. Weyl teoremi gereğince modül, indirgenemez modüllerin bir direkt toplamıdır. Bunların her birinin bir en yüksek ağırlık vektörü vardır (@prop:hwm-finite-dominant) ve bu vektörler doğrusal bağımsızdır. Demek ki yalnız bir toplam terimi vardır.
2. $u_k = e_1 \wedge \dots \wedge e_k$ olsun ve her $k$ için $p_k$ tane $\Lambda^k\mathbb{C}^n$ çarpanı alın. $u$, her biri $p_k$ kez alınan $u_k$ vektörlerinin tensör çarpımı olsun. $u$, $0$ değildir. Bir $x \in \mathfrak{g}$ elemanı bir tensör çarpımı üzerinde, çarpanlar üzerindeki etkilerinin toplamı olarak etki eder. Demek ki $\mathfrak{n}^+u = 0$'dır ve $u$'nun ağırlığı $\sum p_k\omega_k$'dir. Bütün $p_k$'ler $0$ olduğunda aşikâr modülü alın.
3. $U(\mathfrak{g})u$ alt modülü, en yüksek ağırlığı $\lambda = \sum p_k\omega_k$ olan sonlu boyutlu bir en yüksek ağırlık modülüdür. @cor:hwm-irreducible gereğince indirgenemezdir, dolayısıyla $L(\lambda)$'dır. @prop:hwm-lattice-basis gereğince her baskın ağırlık bu biçimdedir.
:::

::: solution exr:hwm-verma-free
1. $h_i' = h_i - \lambda(h_i)$ olsun. Sabit tutulan $a$ ve $c$ üsleri için $y^ah_1^{b_1} \cdots h_\ell^{b_\ell}x^c$ çarpımları ile $y^a(h_1')^{b_1} \cdots (h_\ell')^{b_\ell}x^c$ çarpımları aynı uzayı gerer, çünkü $h_i$'ler birbiriyle değişmelidir. İkinci çarpımın bir açılımında en yüksek dereceli terim birincisidir. Demek ki PBW teoremi gereğince $y^a(h')^bx^c$ çarpımları da $U(\mathfrak{g})$'nin bir tabanıdır. $J$, $(b, c) \neq (0, 0)$ olanların germesi olsun. Ötekiler, $U(\mathfrak{n}^-)$'nin bir tabanı olan $y^a$'lardır. Demek ki $U(\mathfrak{g}) = U(\mathfrak{n}^-) \oplus J$'dir ve $J = I_\lambda$ olduğunu göstermeliyiz.

$(b, c) \neq (0, 0)$ ise $y^a(h')^bx^c$'nin son çarpanı bir $x_j$ ya da bir $h_i'$'dür. Demek ki $J \subseteq I_\lambda$'dır. Karşıtı için $\chi : U(\mathfrak{b}) \to \mathbb{C}$, $\chi(h) = \lambda(h)$ ve $\chi(\mathfrak{n}^+) = 0$ olan cebir homomorfizması olsun. $[\mathfrak{b}, \mathfrak{b}] \subseteq \mathfrak{n}^+$ olduğundan bu homomorfizma vardır. $(b, c) \neq (0, 0)$ olan $(h')^bx^c$ taban elemanları üzerinde $0$, $1$ üzerinde $1$'dir. Demek ki bu elemanların $K$ germesi $\chi$'nin çekirdeğidir ve $K$, $U(\mathfrak{b})$'nin bir idealidir. Şimdi $U(\mathfrak{g}) = U(\mathfrak{n}^-)U(\mathfrak{b})$ ve $J = U(\mathfrak{n}^-)K$'dir. $I_\lambda$'nın üreteçleri $K$'nin içindedir, dolayısıyla
$$ I_\lambda \subseteq U(\mathfrak{g})K = U(\mathfrak{n}^-)U(\mathfrak{b})K = U(\mathfrak{n}^-)K = J . $$

2. 1\. maddeye göre $y^a$'ların sınıfları bir tabandır. $\overline{1}$, $1$'in sınıfı olsun. $0$ değildir ve bölüm modülünü üretir. $h \in H$ için, $h - \lambda(h) \in I_\lambda$ olduğundan $h\overline{1} = \lambda(h)\overline{1}$'dir. Ayrıca $x \in \mathfrak{n}^+$ için $x\overline{1} = 0$'dır.

3. Evrensel özelliğe göre $\varphi(v_\lambda) = \overline{1}$ olan bir $\varphi : M(\lambda) \to U(\mathfrak{g})/I_\lambda$ homomorfizması vardır. $u \otimes 1$ elemanları $M(\lambda)$'yı gerer ve her $u$, $w \in U(\mathfrak{b})$ olmak üzere $y^aw$ çarpımlarının bir toplamıdır. $y^aw \otimes 1 = \chi(w)y^a \otimes 1$ olduğundan $y^av_\lambda$ vektörleri $M(\lambda)$'yı gerer. Şimdi $\varphi$ bunları 2. maddedeki tabana götürür. Demek ki doğrusal bağımsızdırlar ve $\varphi$ birebir örtendir.
:::

::: solution exr:hwm-sl2-verma
1. $\lambda - 2i$ sayıları birbirinden farklıdır, dolayısıyla her ağırlık uzayı bir $\mathbb{C}v_i$ doğrusudur. @lem:hwm-weights gereğince $W$ bu doğruların bazılarının toplamıdır ve $i$ vardır. $i \geq 1$ ise $ev_i \in W$, $v_{i-1}$'in bir katıdır; $v_{i-1}$ ise $W$'de değildir. Demek ki $ev_i = 0$'dır. $i = 0$ için de bu geçerlidir.
2. $v_i$ vektörü, ağırlığı $\mu = \lambda - 2i$ olan bir en yüksek ağırlık vektörüdür. $v_0$ için olduğu gibi $cv_i = \tfrac12\mu(\mu + 2)v_i$'dir. Demek ki
$$ 0 = (\lambda - \mu)(\lambda + \mu + 2) = 4i(\lambda - i + 1) . $$
Demek ki $i = 0$ ya da $i = \lambda + 1$'dir. İkinci durumda $\lambda = i - 1$, $\geq 0$ olan bir tam sayıdır. $f^kv_i$ vektörleri $v_{i+k}$'nin sıfırdan farklı katlarıdır, dolayısıyla $W$, $j \geq i$ olan bütün $v_j$'leri içerir, başkalarını içermez. Demek ki alt modüller $0$ ve $M(\lambda)$'dır; bir $\lambda \geq 0$ tam sayısı için ayrıca $v_{\lambda+1}, v_{\lambda+2}, \dots$'nin germesi de alt modüldür. $ev_{\lambda+1} = 0$ olduğundan bu germe bir alt modüldür.
3. $M(\mu) \to M(\lambda)$ homomorfizmaları, $M(\lambda)$'da ağırlığı $\mu$ olan ve $ew = 0$'ı sağlayan $w$ vektörlerine karşılık gelir. Ağırlık uzayı bir doğru ya da $0$'dır. Demek ki $\mu = \lambda$ ise, ya da $\lambda$ sayısı $\geq 0$ olan bir tam sayı ve $\mu = -\lambda - 2$ ise boyut $1$'dir. Öteki bütün durumlarda $0$'dır.
:::

::: solution exr:hwm-endomorphisms
1. $v$, $V$'yi üretsin ve $\varphi : V \to V$ bir homomorfizma olsun. O zaman $\varphi(v)$'nin ağırlığı $\lambda$'dır ve $V_\lambda = \mathbb{C}v$'dir. Demek ki bir $s$ sayısıyla $\varphi(v) = sv$'dir. $u \in U(\mathfrak{g})$ için $\varphi(uv) = u\varphi(v) = suv$'dir. Demek ki $V = U(\mathfrak{g})v$ üzerinde $\varphi = s$'dir.
2. $z$ merkezde olsun. $w \mapsto zw$ dönüşümü $U(\mathfrak{g})$ ile değişmelidir, dolayısıyla bir $V \to V$ homomorfizmasıdır. 1. maddeye göre bir sayıdır. $z$, $M(\lambda)$ üzerinde $s$ sayısı olarak etki etsin. O zaman $M(\lambda)$'nın her bölüm modülü üzerinde $s$ olarak etki eder ve $V$ bunlardan biridir.
:::

::: solution exr:hwm-depth
1. $k$ derinliğinde $(a, b) = (k, 0), (k - 1, 1), \dots, (0, k)$ için değerler $1$; $1, 1$; $1, 2, 1$; $1, 2, 2, 1$; $1, 2, 3, 2, 1$'dir. Demek ki $d_0, \dots, d_4 = 1, 2, 4, 6, 9$'dur. $(1, 1)$'deki değer $2$, $(2, 2)$'deki değer $3$'tür.
2. Aynı sırayla değerler $1$; $1, 1$; $1, 2, 1$; $1, 2, 3, 1$; $1, 2, 4, 3, 1$'dir. Toplamlar $1, 2, 4, 7, 11$'dir.
3. $\alpha_1 + \alpha_2$'yi tam olarak $c$ kez kullanan bir ailenin derinliği, $\alpha_1$ ve $\alpha_2$ birlikte $k - 2c$ kez geçiyorsa $k$'dir. Bu, $k - 2c + 1$ aile verir. Demek ki $d_k = \sum_{0 \leq c \leq k/2} (k - 2c + 1)$'dir. $k = 2r$ için bu, $1$'den $2r + 1$'e kadar olan tek sayıların toplamıdır, yani $(r + 1)^2 = (k + 2)^2/4$'tür. $k = 2r + 1$ için $2$'den $2r + 2$'ye kadar olan çift sayıların toplamıdır, yani $(r + 1)(r + 2) = ((k + 2)^2 - 1)/4$'tür. Her iki durumda da bu $\lfloor (k + 2)^2/4 \rfloor$'tür.
:::

::: solution exr:hwm-lean
```lean
import Mathlib

example (L M : Type*) [LieRing L] [LieAlgebra ℂ L] [LieRing.IsNilpotent L]
    [AddCommGroup M] [Module ℂ M] [LieRingModule L M] [LieModule ℂ L M]
    (χ ψ : L → ℂ) (h : χ ≠ ψ) :
    Disjoint (LieModule.genWeightSpace M χ) (LieModule.genWeightSpace M ψ) := by
  exact (LieModule.iSupIndep_genWeightSpace ℂ L M).pairwiseDisjoint h
```

Teorem, her uzayın öteki bütün uzayların toplamıyla kesişiminin $0$ olduğunu söyler. `iSupIndep.pairwiseDisjoint` lemması ötekilerden birini alır.
:::

::: solution exr:hwm-structure
1. $w \in V'$ ve $u' \in U(\mathfrak{g})$ olsun. O zaman her $u$ için $\xi(uu'w) = 0$'dır, dolayısıyla $u'w \in V'$'dür. Demek ki $V'$ bir alt modüldür. $\xi(1 \cdot v) = 1$ olduğundan $v \notin V'$ ve $V' \neq V$'dir. $W \neq V$ bir alt modül ve $w \in W$ olsun. $\xi(w) \neq 0$ ise $w$'nin $V_\lambda = \mathbb{C}v$'deki bileşeni $v$'nin sıfırdan farklı bir katıdır. @lem:hwm-weights gereğince bu bileşen $W$'dedir ve o zaman $W = V$ olur; bu bir çelişkidir. Demek ki $W$ üzerinde $\xi = 0$'dır. $w \in W$ ve $u \in U(\mathfrak{g})$ için $uw \in W$ ve $\xi(uw) = 0$'dır. Demek ki $W \subseteq V'$'dür.
2. $w \in V$, her $u \in U(\mathfrak{n}^+)$ için $\xi(uw) = 0$'ı sağlasın. PBW teoremi gereğince $U(\mathfrak{g})$'yi, $h^b$, $h_1, \dots, h_\ell$'nin bir tek terimlisi olmak üzere, $y^ah^bx^c$ çarpımları gerer. $a \neq 0$ ise $y^ah^bx^cw$, $L_{-\beta}V_\mu \subseteq V_{\mu - \beta}$ uzaylarının toplamındadır. Bütün $\mu$'ler $\leq \lambda$'dır, dolayısıyla $\mu - \beta \neq \lambda$'dır ve $\xi$ bunun üzerinde $0$'dır. $a = 0$ ise $h^b$, ağırlığı $\lambda$ olan bileşeni bir $s$ sayısıyla çarpar ve $\xi(h^bx^cw) = s\xi(x^cw) = 0$'dır.
3. $e_1 = E_{12}$, $e_2 = E_{23}$, $f_1 = E_{21}$, $f_2 = E_{32}$ yazın. $[e_i, f_i] = h_{\alpha_i}$ ve $[e_1, f_2] = [e_2, f_1] = 0$'ı kullanırız. $f_2v$ vektörünün değeri $h_{\alpha_2}$ için $b - 2$, $h_{\alpha_1}$ için $a + 1$'dir. Demek ki $e_1f_1f_2v = (a + 1)f_2v$ ve $e_2f_1f_2v = bf_1v$'dir. Aynı biçimde $e_1f_2f_1v = af_2v$ ve $e_2f_2f_1v = (b + 1)f_1v$'dir. Bu, şu tabloyu verir.

| | $f_1f_2v$ | $f_2f_1v$ |
|---|---|---|
| $e_2e_1$ | $(a + 1)b\,v$ | $ab\,v$ |
| $e_1e_2$ | $ab\,v$ | $a(b + 1)\,v$ |

$[f_1, f_2] = -E_{31}$ olduğundan $f_1f_2v$ ve $f_2f_1v$ vektörleri $\lambda - \alpha_1 - \alpha_2$'nin ağırlık uzayının bir tabanıdır. $e_2e_1$ ve $e_1e_2$ çarpımları, $U(\mathfrak{n}^+)$'nın bu ağırlığı $\lambda$'ya yükselten parçasını gerer. Demek ki 2. maddeye göre $N(\lambda)$ uzayı bu ağırlıkta matrisin çekirdeğidir ve $\dim L(\lambda)_{\lambda - \alpha_1 - \alpha_2}$ matrisin rankıdır. Determinant şudur:
$$ ab\bigl((a + 1)(b + 1) - ab\bigr) = ab(a + b + 1) . $$
$ab(a + b + 1) \neq 0$ ise rank $2$'dir. $a = b = 0$ ise $0$'dır. Öteki bütün durumlarda bir eleman $0$'dan farklıdır ve rank $1$'dir.

Adjoint modülde $a = b = 1$'dir. Rank $2$'dir; bu, altıgenin merkezindeki katlılıktır. $(1, 0)$ ile $\mathbb{C}^3$ için, $(0, 1)$ ile duali için ve $(2, 0)$ ile $S^2\mathbb{C}^3$ için rank, resimlerdeki gibi, $1$'dir.
:::

::: solution exr:hwm-dominant-finite
1. @lem:hwm-simple-step gereğince her $f_i^{m_i+1}v$, ağırlığı $\lambda - (m_i + 1)\alpha_i$ olan bir en yüksek ağırlık vektörüdür. Ürettiği alt modülün ağırlıkları $\leq \lambda - (m_i + 1)\alpha_i < \lambda$'dır. Demek ki $N'_\lambda = 0$'dır ve $v$'nin $V = M(\lambda)/N'$ içindeki $\bar v$ görüntüsü $0$ değildir.
2. $V$'de $N'$'nün tanımı gereğince $f_i^{m_i+1}\bar v = 0$'dır. $L(\lambda)$'nın indirgenemezliği yalnızca bu ilk adım için kullanılmıştı. $f_i$'nin bir kuvvetinin sıfırladığı vektörlerin kümesi @eq:hwm-leibniz gereğince bir alt modüldür ve $V$'yi üreten $\bar v$'yi içerir. $V$'nin ağırlıkları $\leq \lambda$'dır, dolayısıyla $e_i$'nin kuvvetleri her vektörü sıfırlar. Son iki adım yalnızca bunu, @thm:hwm-structure teoremini ve @prop:sltw-symmetric önermesini kullanır. Demek ki $W$, $V$'nin ağırlıklarını permüte eder, sonlu sayıda ağırlık vardır ve $\dim V$ sonludur.
3. $V$ sonlu boyutlu bir en yüksek ağırlık modülüdür, dolayısıyla indirgenemezdir (@cor:hwm-irreducible). Buradan $N'$ bir maksimal alt modüldür ve biricik maksimal alt modül olan $N(\lambda)$'dır (@thm:hwm-structure).
4. Burada $m_1 = 1$ ve $m_2 = 0$'dır, dolayısıyla bağıntılar $f_1^2v = 0$ ve $f_2v = 0$'dır. Ağırlığı $\lambda - \alpha_1 - \alpha_2$ olan uzayı $f_1f_2v = 0$ ve $f_2f_1v$ gerer. $N'$'nün $f_1^2v$'nin ürettiği ağırlıkları $\leq \lambda - 2\alpha_1$'dir, dolayısıyla bu ağırlığı içermezler. $f_2v$'nin ürettiği alt modülde yalnızca $f_1f_2v$'nin katlarının ağırlığı budur. Uzayın $M(\lambda)$'daki boyutu $2$'dir, dolayısıyla boyut $2 - 1 = 1$'dir. Bu, $\mathbb{C}^3$'ün $\varepsilon_3$ ağırlığıdır.
:::

::: solution exr:hwm-dual
1. @thm:hwm-dominant-finite gereğince $\dim V_{w_0\lambda} = \dim V_\lambda = 1$'dir. $w_0\lambda - \alpha_i$ bir ağırlık olsaydı $w_0^{-1}(w_0\lambda - \alpha_i) = \lambda - w_0^{-1}\alpha_i$ de bir ağırlık olurdu. $w_0^{-1}\alpha_i$ bir negatif kök olduğundan bu ağırlık $> \lambda$'dır; bu bir çelişkidir. Demek ki $f_iu = 0$'dır.
2. $h \in H$ için $(h\xi)(x) = -\xi(hx)$, her ağırlık uzayındaki $x$ için $-(w_0\lambda)(h)\xi(x)$'tir. Demek ki $\xi$'nin ağırlığı $-w_0\lambda$'dır. $e_i\xi$ vektörü $x \mapsto -\xi(e_ix)$'tir. Yalnızca $V_{w_0\lambda - \alpha_i} = 0$ üzerinde sıfırdan farklı olabilir, dolayısıyla $e_i\xi = 0$'dır. @lem:hwm-generators gereğince $\xi$ bir en yüksek ağırlık vektörüdür. $N = U(\mathfrak{g})\xi$ alt modülü sonlu boyutludur, dolayısıyla @cor:hwm-irreducible gereğince $N \cong L(-w_0\lambda)$'dır. $V$'nin, üzerinde $N$'nin tümünün $0$ olduğu vektörleri, $u$'yu içermeyen bir alt modül oluşturur, dolayısıyla bu alt modül $0$'dır. Buradan $N = V^*$'dır.
3. $x$, bir dış çarpım üzerinde çarpanlar üzerindeki etkilerinin toplamı olarak etki ettiğinden $v \otimes w \mapsto v \wedge w$ dönüşümü $\mathfrak{g}$ ile değişmelidir. Bir $x \in \mathfrak{sl}_n$, $e_1 \wedge \dots \wedge e_n$ üzerinde izi olarak etki eder; iz de $0$'dır. Demek ki $v \mapsto (w \mapsto v \wedge w)$ bir $\Lambda^k\mathbb{C}^n \to (\Lambda^{n-k}\mathbb{C}^n)^*$ homomorfizmasıdır. $S$'nin $S'$ tümleyeni için $e_S \wedge e_{S'} \neq 0$ olduğundan bu homomorfizma $0$ değildir. İki modül de indirgenemezdir, dolayısıyla bir izomorfizmadır. $k$ ile $n - k$'nin yerlerini değiştirin.
4. $L(a, b)^* \cong L(b, a)$'dır, dolayısıyla koşul $a = b$'dir.
:::

::: solution exr:hwm-small-modules
1. $(p_1, p_2)$ koordinatlarında ağırlıklar $(0, 1)$, sonra $(0, 1) - (-1, 2) = (1, -1)$, sonra $(1, -1) - (2, -2) = (-1, 1)$ ve $(-1, 1) - (-1, 2) = (0, -1)$'dir. Bunlar birbirinden farklıdır. $v_1 = v$, $v_2 = f_2v_1$, $v_3 = f_1v_2$ ve $v_4 = f_2v_3$ olsun. @ex:hwm-b2 gereğince bütün ağırlıkların katlılığı $1$'dir. Demek ki listelenmeyen her $f_i$ ya da $e_i$, ortaya çıkmayan bir ağırlığa götürür ve $0$'dır. $S_2$ için $v_1$ vektörü, ağırlığı $1$ olan bir ilkel vektördür, dolayısıyla $v_2 \neq 0$ ve $e_2v_2 = v_1$'dir. $S_1$ için $v_2$ vektörü, ağırlığı $1$ olan bir ilkel vektördür, dolayısıyla $v_3 \neq 0$ ve $e_1v_3 = v_2$'dir. $S_2$ için $v_3$ vektörü, ağırlığı $1$ olan bir ilkel vektördür, dolayısıyla $v_4 \neq 0$ ve $e_2v_4 = v_3$'tür. Demek ki sıfırdan farklı değerler $f_2v_1 = v_2$, $f_1v_2 = v_3$, $f_2v_3 = v_4$, $e_2v_2 = v_1$, $e_1v_3 = v_2$ ve $e_2v_4 = v_3$'tür.
2. Ağırlıklar, dört $\tfrac12(\pm\varepsilon_1 \pm \varepsilon_2)$ noktasından ikisinin toplamlarıdır. $\pm\varepsilon_1 \pm \varepsilon_2$'yi birer kez, $\pm\varepsilon_1$ ve $\pm\varepsilon_2$'yi ikişer kez ve $0$'ı dört kez elde ederiz: $4 + 8 + 4 = 16$. En yüksek ağırlık $2\omega_2$'dir ve $L(0, 2)$ bir toplam terimidir. Bu, sekiz kökün birer kez, $0$'ın iki kez geçtiği adjoint modüldür. Geriye birer kez $\pm\varepsilon_1$, $\pm\varepsilon_2$ ve iki kez $0$ kalır. Bunların en yükseği $\omega_1$'dir; bu, $0$'ın bir kez geçtiği $L(1, 0)$'ı verir. Son $0$ ağırlığı $L(0, 0)$'ı verir. Demek ki modül, boyutları $10 + 5 + 1$ olan $L(0, 2) \oplus L(1, 0) \oplus L(0, 0)$'dır.
3. $x \neq 0$'ın ağırlığı $\mu$ ise, $e_ix = 0$ ve $m = \langle\mu, \alpha_i\rangle > 0$ ise, $k \leq m$ için $f_i^kx \neq 0$'dır (@thm:sltw-classification). $\langle\omega_1, \alpha_1\rangle = 1$ olan $\omega_1 = 2\alpha_1 + \alpha_2$ ile başlayın. Yol üzerindeki ağırlıklar $2\alpha_1 + \alpha_2$, $\alpha_1 + \alpha_2$, $\alpha_1$, $0$, $-\alpha_1$, $-\alpha_1 - \alpha_2$, $-2\alpha_1 - \alpha_2$'dir. Gereken sayılar $\langle\alpha_1 + \alpha_2, \alpha_2\rangle = 1$, $\langle\alpha_1, \alpha_1\rangle = 2$, $\langle-\alpha_1, \alpha_2\rangle = 1$ ve $\langle-\alpha_1 - \alpha_2, \alpha_1\rangle = 1$'dir. Bu dizilerin her birinin başında $e_i$, $0$ verir. Çünkü $\alpha_1 + 2\alpha_2$, $2\alpha_1$, $-\alpha_1 + \alpha_2$ ve $-\alpha_2$ ne kısa kök ne de $0$'dır, dolayısıyla ağırlık değildirler. Buradan yedi vektörün hepsi sıfırdan farklıdır.
4. Ağırlıklar, altı kısa kök ile $0$'dan oluşan listenin farklı iki elemanının toplamlarıdır. Bir uzun kök, aralarındaki açı $60^\circ$ olan iki kısa kökün toplamıdır ve bu, yalnız bir yolla olur. Bir $\beta$ kısa kökü $\beta + 0$'dır, ayrıca altıgendeki iki komşusunun toplamıdır, dolayısıyla katlılığı $2$'dir. $0$ ağırlığı $3$ yolla $\beta + (-\beta)$'dır. Toplam $6 + 12 + 3 = 21$'dir. En yüksek ağırlık $\omega_2$'dir, dolayısıyla $L(0, 1)$ bir toplam terimidir; bunda bütün kökler birer kez, $0$ iki kez geçer. Geriye birer kez kısa kökler ve bir kez $0$ kalır; bunlar $L(1, 0)$'ın ağırlıklarıdır. @cor:hwm-finite-classification gereğince geri kalan, $L(\mu)$ modüllerinin bir direkt toplamıdır ve en yüksek ağırlığı olan $\omega_1$, boyutu $7$ olan $L(1, 0)$ toplam terimini verir.
:::

::: solution exr:hwm-verma-maps
$e_1 = E_{12}$ ve $e_2 = E_{23}$ yazın. $E_{13} = [e_1, e_2]$ olduğundan, $e_1$ ile $e_2$'nin sıfırladığı bir ağırlık vektörü ya bir en yüksek ağırlık vektörüdür ya da $0$'dır. $\lambda(h_{\alpha_1}) = A - 1$ ve $\lambda(h_{\alpha_2}) = B - 1$'dir. $U(\mathfrak{n}^-)$'de $f_3 = [f_1, f_2] = -E_{31}$ olsun. $2\alpha_1 + \alpha_2$ ve $\alpha_1 + 2\alpha_2$ kök olmadığından $f_3$, $f_1$ ve $f_2$ ile değişmelidir.

1. $w = (c_1f_1f_2 + c_2f_2f_1)v_\lambda$ olsun. Komütasyon kuralları şunu verir:
$$ e_1w = (c_1A + c_2(A - 1))f_2v_\lambda, \qquad e_2w = (c_1(B - 1) + c_2B)f_1v_\lambda . $$
$B = 1 - A$ ile ikinci katsayı $-(c_1A + c_2(A - 1))$'dir. Demek ki $c_1 = A - 1$, $c_2 = -A$ bir çözümdür ve iki sayının en az biri $0$'dan farklıdır. $f_1f_2v_\lambda$ ve $f_2f_1v_\lambda$ vektörleri doğrusal bağımsızdır, dolayısıyla $w \neq 0$'dır.

2. $\operatorname{ad} f_1$ operatörü, $U(\mathfrak{n}^-)$'nin, $f_2 \mapsto f_3 \mapsto 0$ olan bir türetmesidir. Demek ki
$$ (\operatorname{ad} f_1)^k(f_2^n) = n(n - 1) \cdots (n - k + 1)\, f_2^{n-k}f_3^k , $$
ve bu, $k > n$ için $0$'dır. $f_1^if_2^jf_3^k$ PBW tabanında $F(A)$ elemanı, birbirinden farklı $f_1^{n-k}f_2^{n-k}f_3^k$ tek terimlilerinin bir bileşimidir. $k = 0$ için katsayı $1$'dir. Demek ki $F(A) \neq 0$'dır.

$l$ ve $r$, $f_1$ ile soldan ve sağdan çarpma olsun. Birbirleriyle değişmelidirler ve $r = l - \operatorname{ad} f_1$'dir. Demek ki bir $A \geq n$ tam sayısı için
$$ f_2^nf_1^A = r^A(f_2^n) = \sum_{k=0}^{A} (-1)^k \binom{A}{k} f_1^{A-k}(\operatorname{ad} f_1)^k(f_2^n) = f_1^{A-n}F(A) , $$
çünkü $k > n$ olan terimler $0$'dır.

3. $\lambda(h_{\alpha_1}) = A - 1 \geq 0$ bir tam sayı olduğundan $f_1^Av_\lambda$, ağırlığı $\lambda - A\alpha_1$ olan bir en yüksek ağırlık vektörüdür (@lem:hwm-simple-step). Bu ağırlığın $h_{\alpha_2}$'deki değeri $B - 1 + A = n - 1 \geq 0$'dır. Demek ki aynı lemmaya göre $f_2^nf_1^Av_\lambda$ ya $0$'dır ya da bir en yüksek ağırlık vektörüdür. $z = F(A)v_\lambda$ ve $q = A - n \geq 0$ olsun. 2. maddeye göre $e_1$ ve $e_2$, $f_1^qz$'yi sıfırlar.

@cor:pbw-domain ve @prop:hwm-verma-free gereğince $f_1$, $M(\lambda)$ üzerinde birebirdir. $e_2$, $f_1$ ile değişmeli olduğundan $f_1^qe_2z = e_2f_1^qz = 0$'dır. Demek ki $e_2z = 0$'dır. $z$'nin ağırlığı $\lambda - n\beta$'dır ve bunun $h_{\alpha_1}$'deki değeri $A - 1 - n = q - 1$'dir. $q = 0$ ise zaten $e_1z = 0$'dır. $q \geq 1$ ise @eq:sltw-commutation gereğince
$$ 0 = e_1f_1^qz = f_1^qe_1z + qf_1^{q-1}(h_{\alpha_1} - q + 1)z = f_1^qe_1z , $$
ve $e_1z = 0$'dır. 2. maddeye göre $z \neq 0$'dır. Demek ki $z$ bir en yüksek ağırlık vektörüdür.

4. $n$'yi sabit tutun ve $B = n - A$ ile $A$ değişsin. $F(A)$'nın PBW tabanındaki katsayıları $A$'nın polinomlarıdır. Bu tabandaki $u$ için $e_iuv_\lambda$, taban vektörlerinin, katsayıları $\lambda(h_{\alpha_1}) = A - 1$ ve $\lambda(h_{\alpha_2}) = n - A - 1$'in polinomları olan bir bileşimidir. Demek ki $e_iF(A)v_\lambda$'nın katsayıları $A$'nın polinomlarıdır. 3. maddeye göre bütün $A \geq n$ tam sayıları için $0$'dırlar. Sonsuz sayıda sıfırı olan bir polinom $0$'dır. Demek ki her $A \in \mathbb{C}$ için $e_1$ ve $e_2$, $F(A)v_\lambda$'yı sıfırlar ve 2. maddeye göre bu vektör $0$ değildir.

Demek ki $\beta$ kökü için bir adım, sıfırdan farklı bir $M(\lambda - n\beta) \to M(\lambda)$ homomorfizması verir. Basit kökler için böyle bir homomorfizmayı @lem:hwm-simple-step verir. Bu dönüşümlerin hepsi birebirdir (@prop:hwm-verma-injective). Demek ki bir zincir boyunca dönüşümlerin bileşkesi $0$ değildir.
:::

::: solution exr:hwm-harish-chandra
1. PBW teoremi gereğince, $h^b$, $h_1, \dots, h_\ell$'nin bir tek terimlisi olmak üzere, $y^ah^bx^c$ çarpımları $U(\mathfrak{g})$'nin bir tabanıdır. $a = 0$ ve $c = 0$ olanlar $U(H)$'nin bir tabanıdır. Ötekilerin $R = \mathfrak{n}^-U(\mathfrak{g}) + U(\mathfrak{g})\mathfrak{n}^+$'yı gerdiğini gösteriyoruz. Bunların her biri bir $y_j$ ile başlar ya da bir $x_j$ ile biter, dolayısıyla $R$'dedir. Tersine, $y \in \mathfrak{n}^-$ olsun. $y\,y^ah^bx^c$ çarpımı, $y^{a'}h^bx^c$ terimlerinin bir toplamıdır. Burada $yy^a$, $\mathfrak{n}^-U(\mathfrak{n}^-)$'dedir, dolayısıyla yalnızca $a' \neq 0$ olanlar ortaya çıkar: $\mathfrak{n}^- \mapsto 0$ olan $U(\mathfrak{n}^-) \to \mathbb{C}$ cebir homomorfizması $yy^a$'yı $0$'a götürür ve $1$'in katsayısını seçer. Aynı biçimde $x \in \mathfrak{n}^+$ olan $y^ah^bx^cx$, $c' \neq 0$ olan terimlerin bir toplamıdır.

2. $u \in U(H)$ ise $\pi(uh) = uh$ ve $\psi(uh) = \psi(u)\lambda(h)$'dir. $u \in \mathfrak{n}^-U(\mathfrak{g})$ ise $uh$ de oradadır ve iki taraf da $0$'dır. $x \in \mathfrak{n}^+$ olmak üzere $u = u'x$ ise $uh = u'hx + u'[x, h]$'dir. Bu, $U(\mathfrak{g})\mathfrak{n}^+$'dadır ve iki taraf da $0$'dır. 1. maddeye göre bu üç durum yeter. İkinci eşitlik, $ux \in U(\mathfrak{g})\mathfrak{n}^+$ ve $\pi(ux) = 0$ olduğu için geçerlidir.

3. $u \in J_\lambda$ ve $u'' \in U(\mathfrak{g})$ olsun. O zaman her $u'$ için $\psi(u'u''u) = 0$'dır, dolayısıyla $u''u \in J_\lambda$'dır. Demek ki $J_\lambda$ bir sol idealdir. $\psi(1 \cdot 1) = 1$ olduğundan $1 \notin J_\lambda$'dır. 2. maddeye göre her $u'$ için $\psi(u'x) = 0$ ve $\psi(u'(h - \lambda(h))) = 0$'dır. Demek ki $J_\lambda$ bu elemanları içerir.

4. $K \neq U(\mathfrak{g})$, $\mathfrak{n}^+$'yı ve bütün $h - \lambda(h)$'leri içeren bir sol ideal olsun. $V = U(\mathfrak{g})/K$ modülünü $\overline{1} \neq 0$ sınıfı üretir. Bu sınıfın ağırlığı $\lambda$'dır ve $\mathfrak{n}^+$ onu sıfırlar. Demek ki $V$ bir en yüksek ağırlık modülüdür ve $V_\lambda = \mathbb{C}\overline{1}$'dir (@thm:hwm-structure).

$u \in U(\mathfrak{g})$ olsun. 1. maddeye göre $u_1 \in \mathfrak{n}^-U(\mathfrak{g})$ ve $u_2 \in U(\mathfrak{g})\mathfrak{n}^+$ olmak üzere $u = \pi(u) + u_1 + u_2$ yazabiliriz. O zaman $\pi(u)\overline{1} = \psi(u)\overline{1}$ ve $u_2\overline{1} = 0$'dır. $\mathfrak{n}^-$ ağırlıkları alçalttığından $u_1\overline{1}$ vektörü, $\mu \neq \lambda$ olan $V_\mu$ uzaylarının toplamındadır. Demek ki $\psi(u)$, $\overline{1}$'in $u\overline{1}$'deki katsayısıdır. $u \in K$ ise $u\overline{1} = 0$'dır, dolayısıyla $\psi(u) = 0$'dır. $u \in K$ ve $u' \in U(\mathfrak{g})$ için $u'u \in K$ ve $\psi(u'u) = 0$'dır. Demek ki $K \subseteq J_\lambda$'dır.

Demek ki $J_\lambda$ böyle her $K$'yi içerir. $J_\lambda$'yı içeren, $U(\mathfrak{g})$'den farklı bir sol ideal böyle bir $K$'dir, dolayısıyla $J_\lambda$ maksimaldir. Bu elemanları içeren biricik maksimal sol idealdir. $U(\mathfrak{g})/J_\lambda$ bölüm modülü indirgenemezdir ve en yüksek ağırlığı $\lambda$ olan bir en yüksek ağırlık modülüdür. @thm:hwm-classification gereğince $L(\lambda)$'ya izomorftur.
:::
