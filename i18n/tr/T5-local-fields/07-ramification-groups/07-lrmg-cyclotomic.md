---
title: "Birim köklerin cisimleri"
source: content/T5-local-fields/07-ramification-groups/07-lrmg-cyclotomic.md
source_hash: "7ed3c68a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$p$ bir asal, $\zeta$, $n \geq 1$ olmak üzere mertebesi $p^n$ olan bir birim kök ve $L = \mathbb{Q}_p(\zeta)$ olsun. @thm:lunr-cyclotomic gereğince $L/\mathbb{Q}_p$ genişlemesi tam dallanır, $\mathcal{O}_L = \mathbb{Z}_p[\zeta]$ ve $G = (\mathbb{Z}/p^n)^\times$'dir. $0 \leq m \leq n$ için şu tanımı yapalım:
$$ G(m) = \{a \in (\mathbb{Z}/p^n)^\times : a \equiv 1 \pmod{p^m}\} . $$ {#eq:lrmg-congruence-group}
Demek ki $G(0) = G$ ve $G(n) = 1$'dir. $m > n$ için de $G(m) = 1$ koyuyoruz.

::: proposition prop:lrmg-cyclotomic (Siklotomik cisimlerin dallanma grupları) {lean="none: Mathlib has no p-adic cyclotomic fields"}
1. $a \not\equiv 1 \pmod{p^n}$ olsun ve $p^m$, $p$'nin $a - 1$'i bölen en büyük kuvveti olsun. O zaman $i_G(\sigma_a) = p^m$'dir.
2. $-1 \leq u \leq 0$ için $G_u = G$'dir. $1 \leq m \leq n$ ve $p^{m - 1} - 1 < u \leq p^m - 1$ için $G_u = G(m)$'dir.
3. $0 \leq m \leq n$ için $\varphi_{L/\mathbb{Q}_p}(p^m - 1) = m$'dir.
4. $v \geq 0$ için $G^v = G(\lceil v \rceil)$'dir; burada $\lceil v \rceil$, $\geq v$ olan en küçük tam sayıdır.
:::

::: proof
*Madde 1.* @prop:lrmg-lower önermesinin 1. maddesi gereğince $i_G(\sigma_a) = v_L(\zeta^a - \zeta) = v_L(\zeta^{a - 1} - 1)$'dir. $\zeta' = \zeta^{a - 1}$ sayısı, mertebesi $p^{n - m}$ olan bir birim köktür ve $n - m \geq 1$'dir. Demek ki $\zeta' - 1$, $\mathbb{Q}_p(\zeta')$'nün bir yerel üretecidir. Onun $v_L$ değerlemesi $L/\mathbb{Q}_p(\zeta')$'nün dallanma indeksidir, yani
$$ \frac{\varphi(p^n)}{\varphi(p^{n - m})} = \frac{p^{n - 1}(p - 1)}{p^{n - m - 1}(p - 1)} = p^m . $$

*Madde 2.* $\sigma_a \in G_u$, $p^m \geq u + 1$ ya da $a = 1$ demektir. $p^{m' - 1} < u + 1 \leq p^{m'}$ ise bu, $m \geq m'$ olduğunu, dolayısıyla $a \in G(m')$ olduğunu söyler.

*Madde 3.* $p^{j - 1} - 1$'den $p^j - 1$'e olan aralığın uzunluğu $\varphi(p^j)$'dir. Orada $\varphi_{L/\mathbb{Q}_p}$'nin eğimi $\frac{\lvert G(j) \rvert}{\lvert G \rvert} = \frac1{\varphi(p^j)}$'dir. Demek ki fonksiyon bu aralıkta $1$ artar. Bunu $j = 1, \dots, m$ için toplayın.

*Madde 4.* $v = 0$ için $G^0 = G_0 = G = G(0)$'dır. $1 \leq m \leq n$ olmak üzere $m - 1 < v \leq m$ için 3. madde $p^{m - 1} - 1 < \psi(v) \leq p^m - 1$ verir. Demek ki 2. madde gereğince $G^v = G(m)$'dir. $v > n$ için $G^v \subseteq G^n = 1$'dir.
:::

Alt sıçramalar $p$'nin kuvvetleri gibi büyür. Tek sayı olan $p$ için bunlar $0 \leq m < n$ olmak üzere $p^m - 1$'dir ve üst sıçramalar $0, 1, \dots, n - 1$'dir. $p = 2$ için $G(1) = G$'dir, dolayısıyla ilkleri eksiktir: alt sıçramalar $1, 3, 7, \dots, 2^{n - 1} - 1$ ve üst sıçramalar $1, 2, \dots, n - 1$'dir. @fig:lrmg-cyclotomic $p^n = 27$ durumunu gösterir.

::: figure fig:lrmg-cyclotomic {fig=t5-lrmg-cyclotomic width=0.95}
$18$ tane $a$ elemanıyla $(\mathbb{Z}/27)^\times$ grubu. İçteki kümeler, $9$ elemanlı $G(1)$ ve $G(2) = \{1, 10, 19\}$'dur. Etiketler, $G_u$'su ve $G^v$'si o kümeye eşit olan $u \geq 0$ ve $v \geq 0$ sayılarını verir. Bütün $0, 1, 2$ üst sıçramaları tam sayıdır. Alt sıçramalar $0, 2, 8$'dir.
:::

Üst numaralar $n$'ye bağlı değildir. Demek ki limite geçerler.

::: example ex:lrmg-infinite-tower (Mertebesi $p$'nin bir kuvveti olan bütün birim kökler)
$\Omega$, bütün $\mathbb{Q}_p(\zeta_{p^n})$'lerin birleşimi olsun. $\Omega$'nın bir $\sigma$ otomorfizmasının, her $n$ için, $a_{n + 1} \equiv a_n \pmod{p^n}$ olmak üzere bir $a_n \in (\mathbb{Z}/p^n)^\times$ sayısı vardır. Demek ki $\operatorname{Gal}(\Omega/\mathbb{Q}_p)$, $\mathbb{Z}_p^\times$ ters limitidir. @cor:lrmg-infinite ve önermenin 4. maddesi gereğince
$$ \operatorname{Gal}(\Omega/\mathbb{Q}_p)^v = 1 + p^{\lceil v \rceil}\mathbb{Z}_p \quad (v > 0) , $$ {#eq:lrmg-tower-groups}
ve $v = 0$ için grup $\mathbb{Z}_p^\times$'dir. Sıçramalar $0, 1, 2, \dots$ sayılarıdır; $p = 2$ ise $0$ bunların arasında yoktur. Demek ki üst numaralama, Bölüm 4'teki $U_{\mathbb{Q}_p}^{(m)}$ birimler filtrasyonudur. Üst numara düzeyleri birer birer sayar, aynı grubun alt numarası ise $p^m - 1$'dir.
:::

Örnekte Galois grubu birimler grubudur ve zincirler uyuşur. Sınıf cismi teorisi bunu her $K$ yerel cismi için ispatlar: $U_K$ birimleri, $K$'nin en büyük değişmeli genişlemesinin eylemsizlik grubudur ve $U_K^{(m)}$, üst numarası $m$ olan gruba gider. Bu, T6'nın bir konusudur. Sıradaki kısım bunun ilk parçasını ispatlar.

::: check chk:lrmg-cyclotomic
1. $\mathbb{Q}_5(\zeta_{25})$'in alt ve üst sıçramalarını verin.
2. $n \geq 2$ olmak üzere $\mathbb{Q}_2(\zeta_{2^n})$ için $i_G(\sigma_{-1})$'i bulun. $n = 3$ ise $\{1, \sigma_{-1}\}$ ile alınan bölüm grubunun üst sıçraması nedir?
3. $\mathbb{Q}_3(\zeta_{81})$ için $G^{5/2}$ hangi gruptur? Mertebesini verin.
:::
