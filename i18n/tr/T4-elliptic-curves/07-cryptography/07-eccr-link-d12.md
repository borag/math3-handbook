---
title: "Bağlantı: algoritmalarda çalışma süreleri"
source: content/T4-elliptic-curves/07-cryptography/07-eccr-link-d12.md
source_hash: "176a1e7f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D12, algoritmaları bir model makinedeki çalışma süresiyle ölçer. Bu kısım, bu bölümün yöntemlerini onun ölçeği üzerine yerleştirir; sonraki bölümler bu kısmı kullanmaz.

## Polinom, alt üstel ve üstel zaman {#sec:eccr-link-running-time link=D12}

D12, bir programın adımlarını [[word-ram|kelime RAM]] üzerinde sayar (@def:amz-word-ram). Bu makinenin kelimeleri $w$ bitlik tam sayılar tutar. [[worst-case-cost|En kötü durum maliyeti]] $T(n)$, büyüklüğü $n$ olan girdiler üzerinde adım sayısının en büyük değeridir (@def:amz-worst-case). Bir yöntem, bir $k$ sabiti için $T(n) = O(n^k)$ ise [[polynomial-time|polinom zamanda]] çalışır (@def:npc-class-p).

Aritmetikte girdinin büyüklüğü sayının kendisi değil, bit sayısıdır. Bir $n$ tam sayısının büyüklüğü $\ell = \log_2 n$'dir. $\sqrt{n}$'ye kadar deneme bölmesi yaklaşık $2^{\ell/2}$ adım alır; bu, $\ell$ bakımından üsteldir. $w$ sabitken mod $n$ toplama $O(\ell)$ kelime adımı alır. Okul yöntemiyle çarpma $O(\ell^2)$ alır, Karatsuba yöntemi ise $\Theta(\ell^{\log_2 3})$ alır (@thm:dac-karatsuba, [[karatsuba-algorithm|Karatsuba algoritması]]). Öklid algoritmasıyla ters alma $O(\ell^2)$ alır. Bu yüzden $\mathbb{F}_p$ üzerindeki bir eğride bir grup işlemi $O(\ell^2)$ maliyetlidir ve ikiye katla ve topla yöntemi $nP$'yi $O(\ell^3)$ adımda hesaplar: polinom zaman.

@eq:eccr-subexp içindeki $L_x[\alpha, c]$ fonksiyonu iki uç arasında geçiş sağlar. $\alpha = 0$ iken $(\ln x)^c$ olur, yani $\ell$ cinsinden bir polinomdur. $\alpha = 1$ iken $x^c = 2^{c\ell}$ olur, yani $\ell$ bakımından üsteldir. $0 < \alpha < 1$ olan bir yönteme alt üstel denir. Tablo, bu bölümün yöntemlerini bu ölçek üzerine, grubun $n$ mertebesinin ya da bulunan $p$ çarpanının fonksiyonları olarak yerleştirir.

| Yöntem | Problem | Çalışma süresi |
|---|---|---|
| İkiye katla ve topla | $\ell$ bitlik $n$ için $nP$ | $O(\ell)$ grup işlemi |
| Bebek adım-dev adım, rho | mertebesi $n$ olan bir grupta ayrık logaritma | $\sqrt{n} = L_n[1, 1/2]$ |
| Pohlig-Hellman | aynı problem, $q$, $n$'nin en büyük asal çarpanı | yaklaşık $\sqrt{q}$ |
| Eliptik eğri yöntemi | $n$'nin bir $p$ asal çarpanı | $L_p[1/2, \sqrt{2}]$ |
| Sayı cismi eleği | $n$'nin çarpanları | $L_n[1/3, (64/9)^{1/3}]$ |

Son iki satırın süreleri, $c$ yerine $c + o(1)$ ile geçerlidir ve $(64/9)^{1/3} \approx 1.923$'tür. ECM'nin süresi, kısa aralıklardaki pürüzsüz sayılara ilişkin ispatlanmamış bir hipoteze dayanır (@sec:eccr-ecm). Sayı cismi eleğinin süresi sezgiseldir. Rho yönteminin $\sqrt{n}$ süresi, yürüyüşünün rastgele bir dönüşüm gibi davrandığını varsayar. Yalnızca ikiye katla ve topla için, bebek adımları ve dev adımlar için ve bebek adımlarla birlikte Pohlig-Hellman için verilen sınırlar ispatlanmıştır.

Bu ölçek, @fig:eccr-key-sizes içindeki anahtar boyutlarını açıklar. 3072 bitlik bir $n$ modülü için, $o(1)$ terimi atılırsa, sayı cismi eleği yaklaşık $2^{139}$ adım ister. 256 bitlik bir eğride rho yaklaşık $2^{128}$ adım ister. Aynı modülde, $p$ 1536 bit ise ECM yaklaşık $2^{176}$ adım ister, bu yüzden RSA için eleğe yenilir. $n$'nin küçük bir çarpanı olduğunda ise kazanır: 128 bitlik bir $p$ için, $n$'nin büyüklüğü ne olursa olsun, yaklaşık $2^{41}$ adım ister.

İki maliyet kesişir. 1024 bitlik bir modül için elek yaklaşık $2^{87}$ adım ister ve $p$ yaklaşık 454 bitlik olduğunda ECM de bu kadar adım ister. Daha küçük $p$ için ECM, daha büyük $p$ için elek daha hızlıdır. 3072 bit için kesişme 1018 bit civarındadır. Bu sayılar $o(1)$ terimini ve tek bir adımın maliyetini atar, bu yüzden kesin sınırları değil, karşılaştırmanın şeklini gösterir.

ECM'de tek bir eğrinin maliyeti de D12 türünden bir sayımdır. $k \leq B$ için $Q \leftarrow kQ$ adımlarının her biri $O(\log k)$ grup işlemi tutar, bu yüzden toplam $O(\log_2 B!)$ olur. @prop:amz-log-factorial gereğince bu, $O(B \log B)$ grup işlemidir.

::: check chk:eccr-link-d12
1. $L_x[1/2, c]$ fonksiyonunun $\ln x$'in her kuvvetinden hızlı, her $\epsilon > 0$ için $x^\epsilon$'dan yavaş büyüdüğünü gösterin.
2. Bir çarpanlara ayırma yöntemi $\sqrt[4]{n}$ adım ister. Bu yöntem $n$'nin büyüklüğü bakımından polinom mu, alt üstel mi, üstel mi?
:::
