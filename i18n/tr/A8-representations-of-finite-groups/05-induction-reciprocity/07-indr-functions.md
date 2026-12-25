---
title: "Fonksiyonlarla indüksiyon"
source: content/A8-representations-of-finite-groups/05-induction-reciprocity/07-indr-functions.md
source_hash: "dee87575"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{C}[G] \otimes_{\mathbb{C}[H]} W$ tensör çarpımı, indüklenmiş temsilin bir modelidir. İkinci bir model $G$ üzerindeki fonksiyonları kullanır ve yan küme temsilcilerinin seçilmesini gerektirmez.

::: proposition prop:indr-function-model (Fonksiyonlar olarak indüklenmiş temsiller)
$\sigma: H \to \mathrm{GL}(W)$ bir temsil olsun. $F$, bütün $h \in H$ ve $x \in G$ için $f(hx) = \sigma(h)f(x)$ olan $f: G \to W$ fonksiyonlarının uzayı olsun; etki $(g \cdot f)(x) = f(xg)$ ile verilsin. O zaman $F$, $G$'nin bir temsilidir ve
$$ \Psi(f) = \frac{1}{|H|}\sum_{x \in G} x \otimes f(x^{-1}) $$
bir $\Psi: F \to \operatorname{Ind}_H^G W$ izomorfizmasıdır.
:::

::: proof
$f \in F$ ise $(g \cdot f)(hx) = f(hxg) = \sigma(h)f(xg)$, dolayısıyla $g \cdot f \in F$ olur. Ayrıca $(g' \cdot (g \cdot f))(x) = f(xg'g)$'dir, dolayısıyla bu bir etkidir. $h \in H$ için $xh \otimes f(h^{-1}x^{-1}) = xh \otimes \sigma(h)^{-1}f(x^{-1}) = x \otimes f(x^{-1})$ olur. Demek ki terimler her $xH$ yan kümesi üzerinde sabittir ve $\Psi(f) = \sum_i g_i \otimes f(g_i^{-1})$ olur. $x = gy$ değişken değiştirmesi $\Psi(g \cdot f) = g\Psi(f)$ verir.

$Hg_i^{-1}$ sağ yan kümeleri $G$'yi örter ve $f(hg_i^{-1}) = \sigma(h)f(g_i^{-1})$ olur. Demek ki $f \mapsto (f(g_i^{-1}))_i$, birebir örten bir $F \to W^t$ dönüşümüdür ve $\dim F = [G : H]\dim W$ olur. $\Psi(f) = 0$ ise her $f(g_i^{-1})$, $0$'dır, çünkü $\bigoplus_i g_i \otimes W$ toplamı direkttir. Demek ki $f = 0$ olur ve $\Psi$, aynı boyutlu uzaylar arasında birebir bir dönüşümdür.
:::

::: lean prop:indr-function-model
:::

$H = 1$ ve $W = \mathbb{C}$ için $F$, $G$ üzerindeki bütün fonksiyonların uzayıdır ve $y$'nin $\delta_y$ gösterge fonksiyonu için $g \cdot \delta_y = \delta_{yg^{-1}}$ olur. $\Psi$ dönüşümü $\delta_y$'yi $\mathbb{C}[G]$'nin $e_{y^{-1}}$ taban vektörüne gönderir. Demek ki $\operatorname{Ind}_1^G 1$ her iki modelde de düzenli temsildir.

Fonksiyon modeli ikinci eşlenikliği verir. $G$'nin bir $V$ temsili için $\phi \mapsto (v \mapsto \phi(v)(1))$ dönüşümü bir $\operatorname{Hom}_G(V, F) \cong \operatorname{Hom}_H(\operatorname{Res}V, W)$ izomorfizmasıdır. Tersi $\alpha$'yı $v \mapsto (x \mapsto \alpha(xv))$'ye gönderir. Demek ki $\operatorname{Ind}$, $\operatorname{Res}$'in bir sol eşleniği olduğu gibi bir sağ eşleniğidir de. Sonsuz bir grup ve indeksi sonsuz olan bir alt grup için iki model farklıdır.

::: check chk:indr-functions
1. $H = G$ olsun. $f \mapsto f(1)$'in bir $F \to W$ izomorfizması olduğunu gösterin.
2. $S_3$'te $H = \{1, (1\ 2)\}$ ve aşikâr etkiyle $W = \mathbb{C}$ olsun. $\dim F$ nedir?
3. Aynı durumda $F$'nin, $G$'nin sabit bıraktığı fonksiyonlarını bulun.
:::
