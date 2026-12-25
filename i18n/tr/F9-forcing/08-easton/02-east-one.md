---
title: Her seferinde bir kardinal
source: content/F9-forcing/08-easton/02-east-one.md
source_hash: "f2cd6d41"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir düzenli kardinal $\kappa$ ile başlıyoruz. @thm:pcar-add-subsets, $\operatorname{Fn}(\lambda \times \kappa, 2, \kappa)$ kısmi sıralı kümesinin $2^\kappa = \lambda$ yaptığını ve bütün kardinalleri koruduğunu söyler. Diğer $\mu$ kardinalleri için $2^\mu$ değerine ne olur? $\kappa$'nın altında hiçbir şey değişmez. $\kappa$'nın üstünde bir şey değişmek zorundadır. $2^{\aleph_1} = \aleph_5$ ise sıra yasası $2^{\aleph_2} \ge \aleph_5$ verir, dolayısıyla GCH $\aleph_2$'de de yanlış olur.

::: theorem thm:east-one (Bir değer)
GCH $M$'de doğru olsun. $M$'de $\kappa$ sonsuz bir düzenli kardinal, $\lambda > \kappa$ da $\operatorname{cf}(\lambda) > \kappa$ olan bir kardinal olsun. $\mathbb{P} = \operatorname{Fn}(\lambda \times \kappa, 2, \kappa)^M$ olsun ve $G$, $M$ üzerinde $\mathbb{P}$ için jenerik olsun. O zaman $M$ ve $M[G]$ aynı kardinallere ve aynı kofinalitelere sahiptir. Her sonsuz $\mu$ kardinali için $M[G]$'de şunlar doğrudur.

1. $\mu < \kappa$ ise $2^\mu = \mu^+$ olur ve $\mu$'nün alt kümeleri $M$'dekilerle aynıdır.
2. $\kappa \le \mu < \lambda$ ve $\operatorname{cf}(\lambda) > \mu$ ise $2^\mu = \lambda$ olur. Özel olarak $2^\kappa = \lambda$ olur.
3. $\kappa \le \mu < \lambda$ ve $\operatorname{cf}(\lambda) \le \mu$ ise $2^\mu = \lambda^+$ olur.
4. $\mu \ge \lambda$ ise $2^\mu = \mu^+$ olur.
:::

::: proof
$M$'de GCH gereğince $2^{<\kappa} = \kappa$ olur. Bu yüzden @thm:pcar-add-subsets, kardinaller ve kofinaliteler hakkındaki iddiaları, $\mu < \kappa$ kardinalinin alt kümeleri hakkındaki iddiayı ve $M[G]$'de $2^\kappa \ge \lambda$ olduğunu verir.

*Madde 1.* $M$'de $\mu^+$'dan $\mathcal{P}(\mu)$'ye giden birebir örten bir fonksiyon $M[G]$'de de böyledir, çünkü $\mathcal{P}(\mu)$ aynı kümedir. $\mu^+$ kardinali de aynıdır.

*Diğer maddeler için bir üst sınır.* $M$'de çalışıyor ve @prop:cof-gch-powers ile hesap yapıyoruz. $\kappa < \operatorname{cf}(\lambda)$ olduğundan $\lambda^\kappa = \lambda$ olur. Boş olmayan bir koşul, $\kappa$'dan $(\lambda \times \kappa) \times 2$'ye giden bir fonksiyonun görüntü kümesidir, dolayısıyla $|\mathbb{P}| \le \lambda^\kappa = \lambda$ olur. @cor:pcar-fn gereğince kısmi sıralı küme $(2^{<\kappa})^+$-zincir koşulunu sağlar; bu, $\kappa^+$-zincir koşuludur. $\mu \ge \kappa$ olsun. O zaman $\mathbb{P}$, $\mu^+$-zincir koşulunu da sağlar. @prop:pcar-power-bound gereğince $M[G]$'deki $2^\mu$, en çok $M$'nin $\lambda^\mu$ kardinalidir. Bu kardinal şudur:
$$ (\lambda^\mu)^M = \begin{cases} \lambda & \text{eğer } \mu < \operatorname{cf}(\lambda), \\ \lambda^+ & \text{eğer } \operatorname{cf}(\lambda) \le \mu < \lambda, \\ \mu^+ & \text{eğer } \lambda \le \mu . \end{cases} $$ {#eq:east-power}

*Alt sınırlar.* $M[G]$'de çalışıyoruz. $\kappa \le \mu < \lambda$ ise sıra yasası $2^\mu \ge 2^\kappa \ge \lambda$ verir. Madde 2'de üst sınır $\lambda$'dır ve eşitlik elde ederiz. Madde 3'te kofinalite yasası gereğince $\operatorname{cf}(\lambda) \le \mu < \operatorname{cf}(2^\mu)$ olur. Bu yüzden $2^\mu \ne \lambda$, dolayısıyla $2^\mu \ge \lambda^+$ olur. Bu, üst sınırdır. Madde 4'te Cantor teoremi $2^\mu \ge \mu^+$ verir.
:::

Sözle söylersek: $\kappa$'dan itibaren $2^\mu$, iki yasanın, $2^\kappa = \lambda$ olduğunu biliyorlarsa, izin verdiği en küçük kardinaldir. Değer, mümkün olduğu sürece $\lambda$'da kalır. $\lambda$ tekil ise $\mu$, $\lambda$'nın kofinalitesine ulaştığında değer $\lambda^+$'ya çıkar. $\lambda$'dan itibaren GCH yeniden doğrudur.

$\operatorname{cf}(\lambda) > \kappa$ varsayımı zayıflatılamaz, çünkü $2^\kappa = \lambda$ için kofinalite yasası bu varsayımın kendisidir.

::: example ex:east-values (ℵ₁'in kuvveti için üç seçim)
$\kappa = \aleph_1$ olsun. $\lambda$ için üç değer alıyoruz. Teorem bunların her biri için tablodaki kuvvetleri verir.

| $\lambda$ | $2^{\aleph_0}$ | $2^{\aleph_1}$ | $2^{\aleph_2}$ | $2^{\aleph_3}$ | $2^{\aleph_4}$ | $2^{\aleph_\omega}$ |
|---|---|---|---|---|---|---|
| $\aleph_4$ | $\aleph_1$ | $\aleph_4$ | $\aleph_4$ | $\aleph_4$ | $\aleph_5$ | $\aleph_{\omega + 1}$ |
| $\aleph_{\omega + 1}$ | $\aleph_1$ | $\aleph_{\omega + 1}$ | $\aleph_{\omega + 1}$ | $\aleph_{\omega + 1}$ | $\aleph_{\omega + 1}$ | $\aleph_{\omega + 1}$ |
| $\aleph_{\omega_2}$ | $\aleph_1$ | $\aleph_{\omega_2}$ | $\aleph_{\omega_2 + 1}$ | $\aleph_{\omega_2 + 1}$ | $\aleph_{\omega_2 + 1}$ | $\aleph_{\omega_2 + 1}$ |

*Birinci satır.* $\lambda = \aleph_4$ kardinali düzenlidir. Bu yüzden $\mu = \aleph_1, \aleph_2, \aleph_3$ için $2^\mu = \aleph_4$ olur ve GCH $\aleph_4$'ten itibaren doğrudur.

*İkinci satır.* $\aleph_{\omega + 1}$ kardinali de düzenlidir. $\aleph_1$'den $\aleph_\omega$'ya kadar bütün $\mu$ kardinalleri onun altındadır, dolayısıyla hepsinin kuvveti $\aleph_{\omega + 1}$'dir.

*Üçüncü satır.* Burada $\operatorname{cf}(\lambda) = \aleph_2$ olur. Bu, $\aleph_1$'den büyüktür, dolayısıyla $2^{\aleph_1} = \lambda$ mümkündür. $\mu = \aleph_2$'de kofinalite yasası $\lambda$ değerini yasaklar ve kuvvet $\lambda^+$ olur. $\mu = \lambda$ olana kadar orada kalır.
:::

Şimdi $M[G]$'yi yeni zemin model olarak alıp ikinci bir kardinaldeki değeri değiştirebilir miyiz? $\lambda > \kappa^+$ ise GCH $M[G]$'de yanlıştır, dolayısıyla @thm:east-one yeniden uygulanamaz. @thm:pcar-add-subsets ise ikinci kardinalde yalnızca $2^{<\kappa} = \kappa$ koşulunu gerektirir. Sonraki kısım, her şeyi bunun belirlediğini gösterir.

::: check chk:east-one
1. $\kappa = \aleph_0$ ve $\lambda = \aleph_{\omega_1}$ olsun. $M[G]$'de $2^{\aleph_0}$, $2^{\aleph_1}$ ve $2^{\aleph_{\omega_1}}$ değerlerini bulun.
2. İspat, $\mu > \kappa$ için $\mu^+$-zincir koşulunu kullanır. $\mathbb{P}$ bu koşulu neden sağlar?
3. Teoremin varsayımına aykırı olarak $\kappa = \aleph_1$ ve $\lambda = \aleph_\omega$ olsun. $M[G]$'de $2^{\aleph_1} = \aleph_{\omega + 1}$ olduğunu gösterin.
:::
