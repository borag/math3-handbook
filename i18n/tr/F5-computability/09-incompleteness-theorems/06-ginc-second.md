---
title: İkinci teorem ve Löb teoremi
source: content/F5-computability/09-incompleteness-theorems/06-ginc-second.md
source_hash: "ad53030d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F2'nin ikinci eksiklik teoremi (@thm:inc-second), karar verilebilir aksiyomlara sahip ve $T \supseteq \mathsf{PA}$ olan tutarlı bir $T$ teorisinin $\mathrm{Con}_T$'yi ispatlamadığını söyler. İspatı, F2'nin belirttiği türetilebilirlik koşullarını (@prop:inc-derivability-conditions) kullandı. @sec:ginc-halting kısmının ispatladığı Rosser teoremini (@cor:inc-rosser) de F2 belirtmişti. Bu kısım koşulların nereden geldiğini açıklar ve ikinci teoremi bir özel durum olarak içeren Löb teoremini türetir.

$T$ böyle bir teori olsun. “$x$, $y$ cümlesinin $T$'den bir türetimini kodlar” bağıntısı karar verilebilirdir. $\mathrm{Prf}_T(x, y)$, @thm:ginc-representability ispatının bu bağıntı için kurduğu formül olsun. $\Box \varphi$ ile $\mathrm{Prov}_T(\overline{\ulcorner \varphi \urcorner})$ ifadesini yazın (@def:inc-provability-predicate). Böylece $\mathrm{Con}_T$ ifadesi $\neg \Box \bot$ olur.

::: proposition prop:ginc-derivability (Türetilebilirlik koşulları) {lean="none: Mathlib has no proof system for first order logic"}
Her $\varphi$ ve $\psi$ cümlesi için:

- D1: $T \vdash \varphi$ ise $T \vdash \Box \varphi$;
- D2: $T \vdash \Box (\varphi \to \psi) \to (\Box \varphi \to \Box \psi)$;
- D3: $T \vdash \Box \varphi \to \Box \Box \varphi$.

Bu, bu $\mathrm{Prf}_T$ için @prop:inc-derivability-conditions önermesidir. D1, bağıntıyı $\mathsf{Q}$ içinde temsil eden her formül için geçerlidir. D2 ve D3, böyle olan başka formüller için bozulabilir ve bu bölüm onları kaynak göstererek belirtir.
:::

::: proof
D1 için $n$, $\varphi$'nin $T$'den bir türetimini kodlasın. $\mathrm{Prf}_T$ bağıntıyı temsil ettiği için $\mathsf{Q} \vdash \mathrm{Prf}_T(\bar{n}, \overline{\ulcorner \varphi \urcorner})$ olur ve ${\exists}\mathrm{I}$ kuralı $\mathsf{Q} \vdash \Box \varphi$ sonucunu verir. D2 ve D3, [@hilbertbernays1939; @smith2013] içinde ispatlanmıştır.
:::

D2, $T$'nin modus ponens'i bildiğini söyler: $\varphi \to \psi$ ve $\varphi$ için iki türetim, $\psi$ için tek bir türetimde birleşir. İspatı için $\mathsf{PA}$'nın, birleşik türetimin kodunun doğru hesaplandığını doğrulaması gerekir.

D3, biçimselleştirilmiş $\Sigma_1$-tamlığa dayanır: her $\Sigma_1$ cümlesi $\sigma$ için $\mathsf{PA} \vdash \sigma \to \Box \sigma$. Bu, @thm:ginc-sigma-one-complete ispatının $\mathsf{PA}$ içinde, sınırlı formül üzerinden tümevarımla yürütülmesidir ve bunun için $\mathsf{Q}$ yetmez. @thm:ginc-representability içindeki $\psi$ formülü yazıldığı biçimde $\Sigma_1$ değildir, çünkü $z \preceq w$ ifadesi $\to$ altında sınırsız bir $\exists v$ gizler. Ama $\mathsf{PA} \vdash z \preceq w \leftrightarrow z < S(w)$ olur. Bununla ve $\forall u$'yu sınırlamak için kullanılan $u < S(z)$ ile $\mathsf{PA}$, $\Box \varphi$'nin bir $\Sigma_1$ cümlesi $\sigma$'ya denk olduğunu ispatlar. $\sigma$ için biçimselleştirilmiş tamlık, $\Box$ altında $\sigma$ ile $\Box \varphi$ arasında geçmek için D1 ve D2 ile birlikte D3'ü verir. @fig:ginc-derivability her koşulun neyi taşıdığını gösterir.

::: figure fig:ginc-derivability {fig=f5-ginc-derivability width=1.0}
Türetilebilirlik koşulları. D1, $T$'nin bir teoremini $T$ hakkında bir teoreme çevirir. D2, $\Box$ altında modus ponens'tir. D3, $T$ içinde ispatlanan D1'dir: $\mathsf{PA}$'nın bir $\Sigma_1$ cümlesine denk olduğunu ispatladığı $\Box \varphi$ ifadesinden $T$, $\Box \Box \varphi$ türetir.
:::

## Löb teoremi

Henkin, $T \vdash H \leftrightarrow \Box H$ olan ve “Ben ispatlanabilirim” diyen bir $H$ cümlesini sordu. Köşegen lemması böyle cümleler verir. Löb'ün cevabı, $T$'nin bunları ispatladığıdır ve **Löb teoremi** (Löb's theorem) daha fazlasını söyler [@lob1955].

::: theorem thm:ginc-lob (Löb teoremi) {lean="none: Mathlib has no proof system for first order logic"}
$T$, $\mathcal{L}_A$ dilinde $\mathsf{PA}$'yı içeren ve karar verilebilir aksiyomlara sahip bir teori olsun, $\varphi$ da bir cümle olsun. $T \vdash \Box \varphi \to \varphi$ ise $T \vdash \varphi$ olur.
:::

::: proof
$\mathrm{Prov}_T(y) \to \varphi$ ifadesine uygulanan köşegen lemması (@thm:inc-diagonal) gereğince $T \vdash L \leftrightarrow (\Box L \to \varphi)$ olan bir $L$ cümlesi vardır. $T \vdash L \to (\Box L \to \varphi)$ ifadesinden, bir kez D1 ve iki kez D2 şunu verir:
$$ T \vdash \Box L \to (\Box \Box L \to \Box \varphi) . $$
D3 ile $T \vdash \Box L \to \Box \varphi$ olur. Varsayım gereğince $T \vdash \Box L \to \varphi$ olur ve $L$'nin seçimi gereğince $T \vdash L$ bulunur. Sonra D1, $T \vdash \Box L$ verir ve böylece $T \vdash \varphi$ olur.
:::

@fig:ginc-lob adımları sıralar. $\varphi = \bot$ için Löb teoremi şunu söyler: $T \vdash \neg \Box \bot$ ise $T \vdash \bot$. Demek ki tutarlı bir $T$, $\mathrm{Con}_T$'yi ispatlamaz ve bu ikinci teoremdir. İspat @thm:inc-first teoremini hiç kullanmaz.

::: figure fig:ginc-lob {fig=f5-ginc-lob width=1.0}
Löb teoreminin ispatı. Köşegen lemması, “ispatlanabilirsem $\varphi$ doğrudur” diyen $L$'yi verir. Türetilebilirlik koşulları $\Box L \to \Box \varphi$ ifadesini gösterir, varsayım onu $L$ olan $\Box L \to \varphi$ ifadesine çevirir. D1, $\Box L$ verir ve modus ponens $\varphi$ verir.
:::

Löb teoremi, $T$'nin kendi sağlamlığı hakkında ne düşündüğünü de söyler. $\Box \varphi \to \varphi$ cümlesi “$T$, $\varphi$'yi ispatlıyorsa $\varphi$ doğrudur” der. Teorem gereğince $T$ bunu yalnızca zaten ispatladığı $\varphi$ için ispatlar. Bu yüzden $T$, ispatlanamayan bir cümle için bile kendi sağlamlığını ispatlayamaz.

::: check chk:ginc-second
1. $\mathrm{Con}_T$ bir $\Sigma_1$ cümlesi midir, yoksa bir $\Pi_1$ cümlesi mi?
2. $T$, Henkin'in sorusundaki $H$ cümlesini ispatlar mı?
3. D1, D2, D3 koşullarından hangisini Löb'ün ispatı birden fazla kez kullanır?
:::
