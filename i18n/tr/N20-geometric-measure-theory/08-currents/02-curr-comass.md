---
title: m-vektörler ve kokütle
source: content/N20-geometric-measure-theory/08-currents/02-curr-comass.md
source_hash: "5109de57"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $1$-form vektörleri ölçer ve bir birim vektör en çok formun uzunluğunu verir. Bir $m$-form, düzlemlerin $m$ boyutlu parçalarını ölçer. Bu kısım, böyle bir değerin ne kadar büyük olabileceğini ve cevabın neden Öklid normu olmadığını anlatır.

## Basit m-vektörler

$m$-*vektörlerin* uzayı $\Lambda_m \mathbb{R}^n$, $\mathbb{R}^n$'nin dış kuvvetidir (@def:wedge-exterior-power). $i_1 < \dots < i_m$ olmak üzere $e_I = e_{i_1} \wedge \dots \wedge e_{i_m}$ çarpımları bir taban oluşturur ve bu tabanın ortonormal olduğu iç çarpımı kullanırız (@prop:wedge-inner). $m$-*kovektörlerin* uzayı $\Lambda^m \mathbb{R}^n$, dual tabanı $dx^I$ olan dual uzaydır. Bir alterne $m$-form $\varphi$, $m$-vektörler üzerinde $\langle \varphi, v_1 \wedge \dots \wedge v_m \rangle = \varphi(v_1, \dots, v_m)$ ile etki eder. $m = 0$ için her iki uzay da $\mathbb{R}$'dir.

Bir $m$-vektör, bir $v_1 \wedge \dots \wedge v_m$ çarpımı ise *basittir*; A2 buna ayrışabilir der (@def:wedge-decomposable). @thm:wedge-gram-volume gereğince uzunluğu, $v_i$'lerin paralelotopunun hacmidir, dolayısıyla $|v_1 \wedge \dots \wedge v_m| \le |v_1| \cdots |v_m|$ olur. Basit bir $m$-vektör $\xi \ne 0$, $v_i$'lerin germesinin bir ortonormal tabanı için $|\xi| \, u_1 \wedge \dots \wedge u_m$ biçimindedir (@prop:wedge-subspace). Demek ki basit bir birim $m$-vektör, yönlendirmesi olan $m$ boyutlu bir alt uzaydır.

$m = 0, 1, n - 1, n$ için her $m$-vektör basittir; burada her sayı basit sayılır. Yalnızca $m = n - 1$ bir ispat gerektirir. $\xi \in \Lambda_{n-1} \mathbb{R}^n$ için $v \mapsto v \wedge \xi$ dönüşümü $\Lambda_n \mathbb{R}^n$ doğrusuna gider. İlk $n - 1$ elemanı bu dönüşümün çekirdeğinde olan bir $u_1, \dots, u_n$ ortonormal tabanı alın. $j < n$ için $\xi$'nin, $i \ne j$ olan bütün $u_i$'lerin çarpımındaki katsayısı $\pm u_j \wedge \xi = 0$ olur. Demek ki $\xi$, $u_1 \wedge \dots \wedge u_{n-1}$ çarpımının bir katıdır. $\mathbb{R}^4$'te $e_1 \wedge e_2 + e_3 \wedge e_4$ $2$-vektörü basit değildir, çünkü kendisiyle çarpımı $0$ değildir (@thm:wedge-decomposable).

## İki norm

::: definition def:curr-comass (Kokütle ve kütle normu)
Bir $m$-kovektör $\varphi$'nin **kokütle**si (comass) şudur:
$$ \lVert \varphi \rVert = \sup \{ \langle \varphi, \xi \rangle : \xi \text{ basit bir } m\text{-vektördür ve } |\xi| \le 1 \} . $$ {#eq:curr-comass}
Bir $m$-vektör $\xi$'nin *kütle normu* $\lVert \xi \rVert = \sup \{ \langle \varphi, \xi \rangle : \lVert \varphi \rVert \le 1 \}$ sayısıdır.
:::

Her ikisi de normdur, çünkü $e_I$ çarpımları basittir.

::: proposition prop:curr-comass-rules (İki norm için kurallar) {lean="none: Mathlib has the exterior powers of a module but no comass and no mass norm"}
1. Kütle normu $\lVert \xi \rVert$, basit $m$-vektörlerin bütün $\xi = \sum_i \xi_i$ sonlu toplamları üzerinden $\sum_i |\xi_i|$ toplamının en küçük değeridir.
2. $\lVert \varphi \rVert \le |\varphi|$ ve $|\xi| \le \lVert \xi \rVert$ olur. $|\xi| = \lVert \xi \rVert$ eşitliği ancak ve ancak $\xi$ basit ise sağlanır.
3. $m$ sayısı $0$, $1$, $n - 1$ ya da $n$ ise her iki norm da Öklid normudur.
4. Bir $1$-kovektör $\alpha$ ve bir vektör $v$ için $\lVert \alpha \wedge \varphi \rVert \le |\alpha| \, \lVert \varphi \rVert$ ve $\lVert v \wedge \xi \rVert \le |v| \, \lVert \xi \rVert$ olur.
5. Operatör normu $\lVert L \rVert$ olan bir $L \colon \mathbb{R}^n \to \mathbb{R}^p$ doğrusal dönüşümü için $\lVert \Lambda_m L \, \xi \rVert \le \lVert L \rVert^m \lVert \xi \rVert$ ve $\psi \in \Lambda^m \mathbb{R}^p$ için $\lVert L^* \psi \rVert \le \lVert L \rVert^m \lVert \psi \rVert$ olur.
:::

::: proof
1. Uzunluğu $1$ olan basit $m$-vektörlerin $S$ kümesi kompakttır ve $S = -S$ olur. Dışbükey örtüsü $K$ kompakttır ve bütün $\pm e_I$'leri içerdiği için $0$'ın bir komşuluğudur. @eq:curr-comass gereğince $\varphi$'nin kokütlesi, $\varphi$'nin $K$ üzerindeki maksimumudur. Demek ki $\xi \in K$ için $\lVert \xi \rVert \le 1$ olur. $\xi \notin K$ ise @thm:hahn-separation-strict, $\langle \varphi, \xi \rangle > \max_K \varphi = \lVert \varphi \rVert$ olan bir $\varphi$ verir ve $\lVert \xi \rVert > 1$ olur. Demek ki $K$, kütle normunun birim yuvarıdır. $K$'nin bir noktası, $\xi_i \in S$, $t_i \ge 0$ ve $\sum_i t_i = 1$ olmak üzere bir $\sum_i t_i \xi_i$ sonlu toplamıdır. Ölçekleme ile $\sum_i |\xi_i| = \lVert \xi \rVert$ olan bir toplam vardır ve hiçbir toplamın değeri daha küçük değildir, çünkü $\lVert \xi_i \rVert \le |\xi_i|$ olur.
2. İlk iddia Cauchy ve Schwarz eşitsizliğidir. Madde 1'deki gibi bir toplam için $|\xi| \le \sum_i |\xi_i|$ olur, dolayısıyla $|\xi| \le \lVert \xi \rVert$ olur ve basit $\xi$ için ikisi eşittir. $|\xi| = \lVert \xi \rVert$ ise en küçük değerli bir toplam alın. O zaman $|\sum_i \xi_i| = \sum_i |\xi_i|$ olur, dolayısıyla bütün $\xi_i$'ler içlerinden birinin negatif olmayan katlarıdır ve $\xi$ basittir.
3. Bu derecelerde bütün $\xi$'ler basittir, dolayısıyla $\lVert \xi \rVert = |\xi|$ olur. @eq:curr-comass içindeki supremum bütün birim yuvar üzerinden alınır, dolayısıyla $\lVert \varphi \rVert = |\varphi|$ olur.
4. $\varphi$'nin derecesi $m - 1$ olsun ve $\xi$ basit bir birim $m$-vektör olsun. $i \ge 2$ için $\alpha(u_i) = 0$ olacak şekilde ortonormal $u_i$'lerle $\xi = u_1 \wedge \dots \wedge u_m$ yazabiliriz. O zaman $|\alpha(u_1)| \le |\alpha|$ olur ve şu sağlanır:
$$ \langle \alpha \wedge \varphi, \xi \rangle = \sum_{j=1}^m (-1)^{j-1} \alpha(u_j) \, \varphi(u_1, \dots, \widehat{u_j}, \dots, u_m) = \alpha(u_1) \, \varphi(u_2, \dots, u_m) \le |\alpha| \, \lVert \varphi \rVert . $$ {#eq:curr-wedge-one}
Basit $\xi$ için $v \wedge \xi$ çarpımı basittir ve uzunluğu en çok $|v| |\xi|$'dir. Genel bir $\xi$ için madde 1'deki en küçük değerli bir toplam üzerinden toplayın.
5. Ortonormal $u_i$'ler için $L u_1 \wedge \dots \wedge L u_m$ $m$-vektörü basittir ve uzunluğu en çok $\lVert L \rVert^m$'dir. Madde 1, $\xi$ için iddiayı verir; $\langle L^* \psi, \xi \rangle = \langle \psi, \Lambda_m L \, \xi \rangle$ ise $\psi$ için iddiayı verir.
:::

::: example ex:curr-two-planes (Dört boyutta iki düzlem)
$\mathbb{R}^4$ üzerinde $\varphi = dx^1 \wedge dx^2 + dx^3 \wedge dx^4$ olsun. $J$, $J e_1 = e_2$, $J e_2 = -e_1$, $J e_3 = e_4$, $J e_4 = -e_3$ olan dönme olsun. O zaman $\varphi(v, w) = \langle J v, w \rangle$ olur ve $J$ uzunlukları korur. Dolayısıyla $\varphi(v, w) \le |v| |w|$ olur ve $\varphi$'nin kokütlesi $1$'dir. Öklid normu $\sqrt{2}$'dir. $1$ değeri, $v$ ve $Jv$ tarafından gerilen her düzlemde alınır. Bunlar $\mathbb{C}^2$'nin karmaşık doğrularıdır.

$\xi = \lambda \, e_1 \wedge e_2 + \mu \, e_3 \wedge e_4$ $2$-vektörü için kütle normu $|\lambda| + |\mu|$'dür. Madde 1 gereğince en çok bu sayıdır. $\lambda, \mu \ge 0$ ise $\langle \varphi, \xi \rangle = \lambda + \mu$ eşitliği gösterir; diğer işaretler için $\varphi$'de işaret değişikliği gerekir. Üç norm @fig:curr-comass içindedir.
:::

::: figure fig:curr-comass {fig=n20-curr-comass width=0.95}
(a) $\lambda \, e_1 \wedge e_2 + \mu \, e_3 \wedge e_4$ düzleminde üç normun birim küreleri: kokütlenin karesi, Öklid çemberi ve kütle normunun içteki karesi. (b) $\varphi$'nin, $\cos\theta \, e_1 + \sin\theta \, e_3$ ve $\cos\theta \, e_2 \pm \sin\theta \, e_4$ tarafından gerilen iki düzlem ailesi üzerindeki değerleri. Artı işaretiyle düzlem, her $\theta$ için bir karmaşık doğrudur.
:::

::: pitfall pit:curr-two-norms (Formlar üzerinde iki norm)
Bazı kitaplar bir akımın kütlesini formların Öklid normuyla tanımlar. İki tanım farklı olabilir, ama hemen her noktada basit bir $m$-vektörü olan bütün akımlar için aynı sonucu verir. Bunlar yüzeylerin bütün akımları ile $0$, $1$, $n - 1$ ve $n$ boyutlu bütün akımlardır.
:::

::: check chk:curr-comass
1. $\mathbb{R}^3$ üzerinde $3 \, dx^1 \wedge dx^2 + 4 \, dx^2 \wedge dx^3$ formunun kokütlesini ve Öklid normunu hesaplayın.
2. İki birim düzlemin her biri $1$ değerini verdiği hâlde $dx^1 \wedge dx^2 + dx^3 \wedge dx^4$ formunun kokütlesi neden $1$'e eşittir?
3. Madde 5, $L$'nin basit $m$-vektörleri basit $m$-vektörlere götürdüğünü nerede kullanır?
:::
