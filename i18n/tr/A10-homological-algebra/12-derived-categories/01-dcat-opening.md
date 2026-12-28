---
title: "Bir kompleks, birçok çözülüm"
source: content/A10-homological-algebra/12-derived-categories/01-dcat-opening.md
source_hash: "7fc65647"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir grup için dört kompleks

$P$, $-1$ ve $0$ derecelerindeki $\mathbb{Z} \xrightarrow{2} \mathbb{Z}$ kompleksi olsun. $P'$ aynı derecelerdeki $P \oplus (\mathbb{Z} \xrightarrow{1} \mathbb{Z})$, $I$ da $0$ ve $1$ derecelerindeki $\mathbb{Q}/\mathbb{Z} \xrightarrow{2} \mathbb{Q}/\mathbb{Z}$ olsun. $P' \to P \to \mathbb{Z}/2$ izdüşümleri ve $\mathbb{Z}/2 \to \mathbb{Q}/\mathbb{Z}$ içermesi şu kuazi izomorfizmaları verir:
$$ P' \to P \to \mathbb{Z}/2 \to I . $$ {#eq:dcat-four}

::: example ex:dcat-four (Geriye morfizma yok)
$\mathsf{K}(\mathsf{Ab})$'de @eq:dcat-four içindeki birinci okun tersi vardır, çünkü çekirdeği büzülebilirdir. Öteki ikisinin tersi yoktur. Her $\mathbb{Z}/2 \to \mathbb{Z}$ homomorfizması $0$'dır, dolayısıyla $\operatorname{Hom}(\mathbb{Z}/2, P) = 0$'dır. Her $\mathbb{Q}/\mathbb{Z} \to \mathbb{Z}/2$ homomorfizması $0$'dır, çünkü $\mathbb{Q}/\mathbb{Z}$ bölünebilirdir. Aynı nedenle $\operatorname{Hom}(I, P) = 0$'dır. Dolayısıyla $P$, $\mathbb{Z}/2$ ve $I$ komplekslerinden herhangi ikisi $\mathsf{K}(\mathsf{Ab})$'de izomorf değildir.
:::

Yine de homolojik cebirin hiçbir sorusu bunlar arasındaki seçime bağlı olmamalıdır. Bölüm 4'ün türetilmiş funktörleri $I$'yı kullanır, Bölüm 5'teki $\operatorname{Ext}$ dengesi $P$'yi $I$ ile karşılaştırır ve yanıtlar uyuşur. @eq:dcat-four oklarının izomorfizma olduğu ve başka hiçbir şeyin değişmediği bir kategori istiyoruz.

## Ne eşit olmak zorunda

$F\colon \mathsf{Ch}(\mathcal{A}) \to \mathcal{D}$, kuazi izomorfizmaları izomorfizmalara gönderen herhangi bir funktör olsun. Homotop morfizmaları birbirinden ayırt edemez.

::: proposition prop:dcat-homotopy (Homotopi zorunludur) {lean="none: this library has it only for the functor to the derived category, not for every functor that inverts the quasi-isomorphisms"}
$F$ her kuazi izomorfizmayı bir izomorfizmaya gönderiyorsa homotop $f, g\colon A \to B$ morfizmaları için $F(f) = F(g)$ olur.
:::

::: proof
$C$, $C^i = A^i \oplus A^{i+1} \oplus A^i$ olan ve diferansiyeli şöyle tanımlanan kompleks olsun:
$$ d(a, a', b) = (da + a',\ -da',\ db - a') . $$ {#eq:dcat-cylinder}
O zaman $d^2 = 0$'dır, çünkü $d(da + a') - da' = 0$ ve $d(db - a') + da' = 0$'dır. $p(a, a', b) = a + b$ dönüşümü bir $C \to A$ morfizmasıdır. $i_0(a) = (a, 0, 0)$ ve $i_1(b) = (0, 0, b)$ içermeleri $pi_0 = pi_1 = 1$ olan morfizmalardır. $s(a, a', b) = (0, b, 0)$ için $1 - i_0p = -(ds + sd)$ elde ederiz. Dolayısıyla $p$ bir homotopi denkliğidir ve bu nedenle bir kuazi izomorfizmadır. Dolayısıyla $F(i_0) = F(p)^{-1} = F(i_1)$ olur.

$f - g = ds + sd$ olsun. O zaman $h(a, a', b) = fa + sa' + gb$ bir $C \to B$ morfizmasıdır, çünkü $dfa + dsa' + dgb$ ile $f(da + a') - sda' + g(db - a')$'nün farkı $dsa' + sda' - (f - g)a' = 0$'dır. Şimdi $hi_0 = f$ ve $hi_1 = g$'dir, dolayısıyla $F(f) = F(h)F(i_0) = F(h)F(i_1) = F(g)$ olur.
:::

Demek ki böyle bir funktör $\mathsf{K}(\mathcal{A})$ üzerinden çarpanlara ayrılır ve homotopi kategorisinden başlayabiliriz. Bu büyük bir yardımdır. $\mathsf{K}(\mathcal{A})$'da kuazi izomorfizmalar bir kesirler hesabına izin verir, $\mathsf{Ch}(\mathcal{A})$'da ise genel olarak izin vermez.

## Kohomoloji yetmez

Bir kompleksin yerine kohomoloji nesnelerini koymak da denenebilir. Bu, gereğinden çok şey kaybettirir. $0$ ve $1$ derecelerindeki $\mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4$ ve $\mathbb{Z}/2 \xrightarrow{0} \mathbb{Z}/2$ komplekslerinin kohomolojisi aynıdır, yani iki kez $\mathbb{Z}/2$'dir. $\mathbb{Z}$ halkası üzerinde bunlar türetilmiş kategoride izomorf olacak, $\mathbb{Z}/4$ halkası üzerinde ise olmayacaktır (@ex:dcat-z4-complex). Demek ki türetilmiş kategori, kohomoloji nesnelerinin nasıl yapıştırıldığını hatırlar ve yapıştırma halkaya bağlıdır.

::: check chk:dcat-opening
1. $P' \to P$'nin bir homotopi tersini verin.
2. $\mathsf{K}(\mathsf{Ab})$'de hangi $\mathbb{Z}/2 \to I$ morfizmaları vardır?
3. $X$ asiklik bir kompleks, $F$ de @prop:dcat-homotopy içindeki gibi ve toplamsal olsun. $F(X)$ nedir?
:::
