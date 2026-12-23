---
title: "Rastgele dönmelerle bir yürüyüş"
source: content/G12-lie-groups/07-peter-weyl-theorem/01-pewe-opening.md
source_hash: "29b40529"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir top alın ve kuzey kutbunu işaretleyin. Kürenin bir noktasını eksen olarak rastgele seçin ve topu bu eksen çevresinde $90^\circ$ döndürün. Sonra yeni bir eksen seçin ve aynısını yeniden yapın. Her dönme $SO(3)$'ün rastgele bir elemanıdır ve $n$ dönmeden sonra topun konumu $g_n \cdots g_2g_1$ çarpımıdır.

Bir dönmeden sonra konum hakkında çok şey biliriz. Bu konum, bir eksen çevresinde $90^\circ$'lik bir dönmedir ve işaretli nokta kürenin alt yarısında olamaz. Gerçekten de eksen $\mathbf{n}$ ise, döndürülen $R(\mathbf{n}, 90^\circ)\mathbf{e}_3$ kutbunun yüksekliği şudur:
$$ \langle \mathbf{e}_3, R(\mathbf{n}, 90^\circ)\mathbf{e}_3 \rangle = n_3^2 \ge 0 . $$ {#eq:pewe-first-height}
Bu, $\theta = 90^\circ$ ve $v = \mathbf{e}_3$ için $R(\mathbf{n}, \theta)v = (\cos\theta)v + (1 - \cos\theta)\langle \mathbf{n}, v \rangle\mathbf{n} + (\sin\theta)\,\mathbf{n} \times v$ formülüdür.

İki dönmeden sonra alt yarı artık boş değildir ve dört dönmeden sonra bulut her yerde aynı görünür (@fig:pewe-opening). Demek ki yürüyüş nereden başladığını unutur. Ne kadar hızlı?

::: example ex:pewe-two-turns (İki dönme)
$q_i = \cos 45^\circ + \sin 45^\circ \, \mathbf{n}_i$, iki dönmenin birim kuaterniyonları olsun (@thm:lgp-su2-so3). $q_2q_1$'in gerçek kısmı $\frac12(1 - \langle \mathbf{n}_1, \mathbf{n}_2 \rangle)$'dir. Eksenler bağımsızdır, dolayısıyla Arşimet'in bir küre kuşağının alanı üzerine teoremi gereğince $s = \langle \mathbf{n}_1, \mathbf{n}_2 \rangle$, $[-1, 1]$ üzerinde düzgün dağılımlıdır. Buradan, çarpımın $\theta \in [0, \pi]$ açısı için $\cos\frac\theta2 = \frac12(1 - s)$'nin $[0, 1]$ üzerinde düzgün dağılımlı olduğu çıkar. Demek ki
$$ \text{iki dönmeden sonra } \theta \text{ açısının yoğunluğu: } \tfrac12\sin\tfrac\theta2 , \qquad 0 \le \theta \le \pi . $$ {#eq:pewe-two-turns}
Ortalaması $\int_0^\pi \frac\theta2\sin\frac\theta2 \, d\theta = 2$ radyan, yani yaklaşık $114.59^\circ$'dir. Haar ölçüsü için yoğunluk $(1 - \cos\theta)/\pi$, ortalama ise $126.48^\circ$'dir (@eq:lhaa-angle). Demek ki iki dönme yetmez.
:::

Daha çok dönme için doğrudan hesap zordur. $n$ dönmeden sonraki dağılım, $SO(3)$ grubu üzerinde $n$ katlı bir evrişimdir. Çember üzerinde ne yapacağımızı biliriz. $\mu$, rastgele bir $\varphi$ açısının dağılımı, $c_m$ de $e^{im\varphi}$'nin ortalaması olsun. Dağılımı bu olan $n$ bağımsız açının toplamı için $e^{im\varphi}$'nin ortalaması $c_m^n$'dir. Demek ki bir Fourier serisi evrişimi bir çarpıma dönüştürür ve $m \ne 0$ olan $c_m^n$ sayıları, dağılımın düzgün dağılımdan ne kadar uzak olduğunu söyler.

Çember için $e^{im\varphi}$ fonksiyonları iki iş yapar. Her biri bir homomorfizmadır, $e^{im(\varphi + \psi)} = e^{im\varphi}e^{im\psi}$, ve birlikte $L^2$'nin bir ortonormal tabanını oluştururlar. Ama $SO(3)$'ten çembere yalnızca sabit homomorfizma vardır, çünkü her dönme bir komütatördür: $A$ ve $PAP^{-1}$ olmak üzere iki yarım dönmenin çarpımıdır. Çıkış yolu, $e^{im\varphi}$ sayılarının yerine matris koymaktır. Bütün $d$'ler için $SO(3) \to U(d)$ homomorfizmaları aynı iki işi yapar. Bu, $SO(3)$ için Peter ile Weyl'in teoremidir.

Kısım 7.9'da topa geri döneriz. Orada, dört dönmeden sonraki son konumu inceleyen hiçbir testin yürüyüşü Haar ölçüsünden, olasılıkta $0.0191$'den büyük bir üstünlükle ayırt edemeyeceğini gösteririz.

::: check chk:pewe-opening
1. Eksen yataysa, $90^\circ$'lik bir dönmeden sonra işaretli nokta nerede olabilir?
2. Rastgele bir eksen çevresinde $90^\circ$'lik bir dönmeden sonra işaretli noktanın ortalama yüksekliğini bulun.
3. İki dönmeden sonra toplam açının en çok $90^\circ$ olmasının olasılığı nedir? Haar ölçüsüyle karşılaştırın.
:::
