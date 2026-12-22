---
title: Köşegen lemması
source: content/F2-logic/11-incompleteness/04-inc-diagonal.md
source_hash: "791fc25d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Cantor'un köşegen yöntemi (@thm:cantor-diagonal) $f(0), f(1), \dots$ dizilerini listeler ve tabloyu köşegen boyunca, yani $f(k)_k$ girdileriyle okur. Aynı fikir, dizilerin yerine formüller koyunca, kendi Gödel numaraları hakkında konuşan cümleler verir. Tek serbest değişkenli $\chi(x)$ formüllerini numaralarına göre listeleyin ve her formülü bütün sayıların sayı terimlerine uygulayın. Köşegen girdisi, $\mathrm{diag}$ fonksiyonunun yaptığı gibi, $m$ numaralı formülü $\bar{m}$ sayı terimine uygular. @fig:inc-diagonal iki tabloyu gösteriyor.

::: figure fig:inc-diagonal {fig=f2-inc-diagonal width=0.95}
İki köşegen. Solda: Cantor yönteminin tablosu; $k$-inci satırda $f(k)$ dizisi var ve $f(k)_k$ köşegen girdileri işaretli. Sağda: formüllerin tablosu; $m$-inci satırda $m$ numaralı $\chi_m(x)$ formülü, $n$-inci sütunda $\chi_m(\bar{n})$ cümlesi var ve $\chi_m(\bar{m})$ köşegen girdileri işaretli. $\mathrm{diag}$ fonksiyonu, $\chi_m$ formülünün numarasını $\chi_m(\bar{m})$ cümlesinin numarasına götürür.
:::

Cantor her köşegen girdisini değiştirir ve tabloda olmayan bir satır bulur. Köşegen lemması ise bir $\psi$ formülünü köşegene uygular ve köşegen girdisinin, $\psi$'nin onun hakkında söylediğini söylediği bir satır bulur.

::: theorem thm:inc-diagonal (Köşegen lemması)
$\mathcal{L}_A$ dilinde, tek serbest değişkeni $y$ olan her $\psi(y)$ formülü için öyle bir $\sigma$ cümlesi vardır ki
$$ \mathsf{Q} \vdash \sigma \leftrightarrow \psi(\overline{\ulcorner \sigma \urcorner}) . $$
:::

İspat, $\mathrm{diag}$ fonksiyonunu $\mathsf{Q}$ içinde temsil eden, @sec:inc-representable içindeki $\mathrm{Diag}(x, y)$ formülünü kullanır. İspat @prop:inc-representability sonucunu yalnızca burada kullanır.

::: proof
Gerekirse $\psi$'nin bağlı değişkenlerini yeniden adlandırın, böylece $x$ değişkeni $\psi$ içinde geçmesin. Şu formülü alın:
$$ \chi(x) = \exists y \, \bigl( \mathrm{Diag}(x, y) \wedge \psi(y) \bigr) , $$
$m = \ulcorner \chi \urcorner$ olsun ve $\sigma = \chi(\bar{m})$ olsun. Yani $\sigma$ cümlesi $\exists y \, (\mathrm{Diag}(\bar{m}, y) \wedge \psi(y))$ cümlesidir ve $\mathrm{diag}$'ın tanımına göre
$$ \mathrm{diag}(m) = \ulcorner \chi(\bar{m}) \urcorner = \ulcorner \sigma \urcorner . $$
$\mathrm{Diag}$, $\mathrm{diag}$ fonksiyonunu temsil ettiği için
$$ \mathsf{Q} \vdash \forall y \, \bigl( \mathrm{Diag}(\bar{m}, y) \leftrightarrow y = \overline{\ulcorner \sigma \urcorner} \bigr) . $$
$\mathsf{Q}$ içinde çalışın. $\sigma$'yı varsayın ve $\mathrm{Diag}(\bar{m}, y)$ ile $\psi(y)$ koşullarını sağlayan bir $y$ alın. O zaman $y = \overline{\ulcorner \sigma \urcorner}$ olur, dolayısıyla eşitlik kuralları gereğince $\psi(\overline{\ulcorner \sigma \urcorner})$ elde edilir. Tersine, $\psi(\overline{\ulcorner \sigma \urcorner})$'yi varsayın. O zaman $y = \overline{\ulcorner \sigma \urcorner}$ terimi $\mathrm{Diag}(\bar{m}, y)$ ve $\psi(y)$ koşullarını sağlar, bu yüzden ${\exists}\mathrm{I}$ ile $\sigma$ elde edilir. ${\to}\mathrm{I}$ ve ${\wedge}\mathrm{I}$ ile bu iki türetim $\mathsf{Q} \vdash \sigma \leftrightarrow \psi(\overline{\ulcorner \sigma \urcorner})$ sonucunu verir.
:::

$\sigma$ cümlesine $\psi$'nin *sabit noktası* denir. $\sigma$ kendi Gödel numarasının sayı terimini içermez ve içeremez: $\bar{n}$ sayı terimini içeren bir dizginin $n$'den çok sembolü vardır, bu yüzden Gödel numarası $n$'den büyüktür. Bunun yerine $\sigma$, $\chi$'nin $m$ numarasını ve $\ulcorner \sigma \urcorner$ sayısının $m$'den nasıl hesaplanacağını anlatan bir tanımı, yani $\mathrm{Diag}$ formülünü içerir. Bu sonuca **köşegen lemması** (diagonal lemma) denir. $\mathsf{Q}$'yu içeren her teori için çalışır ve $\mathfrak{N}$ içinde de geçerlidir: $\mathfrak{N} \models \sigma$ ancak ve ancak $\mathfrak{N} \models \psi[\ulcorner \sigma \urcorner]$ ise.

Köşegen lemmasının, aynı ispatla, daha çok serbest değişkenli formüller için de bir sürümü vardır: her $\psi(y, z_1, \dots, z_j)$ için $\mathsf{Q} \vdash \chi \leftrightarrow \psi(\overline{\ulcorner \chi \urcorner}, z_1, \dots, z_j)$ olacak şekilde bir $\chi(z_1, \dots, z_j)$ vardır. Bize yalnızca tek değişkenli sürüm gerekir.

Bir program da aynı şeyi yapabilir. Bir program kendi metnini yazdırabilir: içinde bir boşluk bulunan bir şablon tutar ve şablonu, boşluğa şablonun metni tırnak içinde konarak yazdırır. Şablon $\chi$'nin rolünü, boşluğu bir alıntıyla doldurmak ise $\mathrm{diag}$'ın rolünü oynar.

::: check chk:inc-diagonal
1. Köşegen lemmasını $\psi(y) = (y = y)$ formülüne uygulayın. Sabit nokta ne söylüyor ve $\mathfrak{N}$ içinde doğru mu?
2. İspat ${\exists}\mathrm{I}$ kuralını bir kez kullanır. Bu kural $y$'nin yerine hangi terimi koyar?
3. İspat, $\mathrm{Diag}$'ın $\mathrm{diag}$ fonksiyonunun grafiğini $\mathfrak{N}$ içinde tanımlamasının ötesinde, $\mathsf{Q}$'nun $\mathrm{diag}$ fonksiyonunun değerlerini ispatladığını nerede kullanır?
:::
