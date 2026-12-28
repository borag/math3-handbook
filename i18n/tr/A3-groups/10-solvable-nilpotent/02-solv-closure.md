---
title: Alt gruplar, bölüm grupları ve genişlemeler
source: content/A3-groups/10-solvable-nilpotent/02-solv-closure.md
source_hash: "f0e84f79"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$S_4$ grubu çözülebilirdir ve alt gruplarının her biri de çözülebilirdir: $D_4$ için türetilmiş seri $8, 2, 1$, $A_4$ için $12, 4, 1$'dir. Bölüm grubu $S_4/V \cong S_3$ de çözülebilirdir. Öte yandan $S_4$, çözülebilir normal alt grup $A_4$ ve çözülebilir bölüm grubu $S_4/A_4 \cong \mathbb{Z}/2$ ile kurulmuştur. Bu kısımda çözülebilirliğin her zaman alt gruplara ve bölüm gruplarına indiğini, ayrıca bir normal alt gruptan ve bölüm grubundan bütün gruba çıktığını göstereceğiz.

## Kapanış teoremi

::: theorem thm:solv-closure (Kapanış özellikleri)
$G$ bir grup, $H$ de $G$'nin bir alt grubu ve $N$ de $G$'nin bir normal alt grubu olsun.

1. $G$ çözülebilir ise $H$ çözülebilirdir.
2. $G$ çözülebilir ise $G/N$ çözülebilirdir.
3. $N$ ve $G/N$ çözülebilir ise $G$ çözülebilirdir.
:::

::: proof
Her maddede @prop:solv-derived-criterion önermesini kullanırız.

1. $H$'nin iki elemanının her komütatörü $G$'de de bir komütatördür, bu yüzden $H' \subseteq G'$ olur. $i$ üzerinden tümevarımla $H^{(i)} \subseteq G^{(i)}$ elde ederiz: $H^{(i)} \subseteq G^{(i)}$ ise $H^{(i+1)} = (H^{(i)})' \subseteq (G^{(i)})' = G^{(i+1)}$ olur. $G^{(n)} = \{e\}$ ise $H^{(n)} = \{e\}$ olur.
2. $\pi \colon G \to G/N$ bölüm dönüşümü olsun. Bu dönüşüm komütatörleri komütatörlere götürür, $\pi([a, b]) = [\pi(a), \pi(b)]$. $\pi$ örten olduğu için $G/N$'nin her komütatörü bu biçimdedir. Böylece $\pi(G') = (G/N)'$ olur. Tümevarımla her $i$ için $\pi(G^{(i)}) = (G/N)^{(i)}$ bulunur. $G^{(n)} = \{e\}$ ise $(G/N)^{(n)} = \pi(\{e\})$ aşikârdır.
3. $(G/N)^{(m)}$ aşikâr olsun ve $N^{(k)} = \{e\}$ olsun. 2. maddedeki gibi $\pi(G^{(m)}) = (G/N)^{(m)}$ aşikârdır, bu yüzden $G^{(m)} \subseteq N$ olur. 1. maddedeki gibi $G^{(m+k)} = (G^{(m)})^{(k)} \subseteq N^{(k)} = \{e\}$ elde ederiz.
:::

::: lean thm:solv-closure
:::

3\. madde, çözülebilir grupların genişlemeler altında kapalı olduğunu söyler: bir grup çözülebilir bir normal alt gruptan ve çözülebilir bir bölüm grubundan kurulmuşsa çözülebilirdir. İspat ayrıca $G$'nin türetilmiş uzunluğunu, $N$ ve $G/N$'nin türetilmiş uzunluklarının toplamıyla sınırlar.

::: corollary cor:solv-product (Çarpımlar)
$H$ ve $K$ birer grup olsun. $H \times K$ direkt çarpımı, ancak ve ancak $H$ ve $K$ çözülebilir ise çözülebilirdir. Çözülebilir iki grup $N$ ve $H$ için her $N \rtimes_\varphi H$ yarı direkt çarpımı çözülebilirdir.
:::

::: proof
$H \times \{e\}$ alt grubu $H \times K$ içinde normaldir, $H$'ye izomorftur ve bölüm grubu $K$'ye izomorftur. $H$ ve $K$ çözülebilir ise @thm:solv-closure teoreminin 3. maddesine göre $H \times K$ çözülebilirdir. $H \times K$ çözülebilir ise 1. maddeye göre alt grupları $H \times \{e\}$ ve $\{e\} \times K$ çözülebilirdir. $N \rtimes_\varphi H$ içinde $(n, e)$ ikilileri $N$'ye izomorf bir normal alt grup oluşturur, bu alt gruba göre bölüm grubu $H$'ye izomorftur ve yine 3. madde uygulanır.
:::

::: lean cor:solv-product
:::

Demek ki $S_4 \times D_5$ çözülebilirdir. $S_5 \times \mathbb{Z}/2$ ise çözülebilir değildir, çünkü $S_5 \times \{0\}$ alt grubunu içerir. $A_5$ çözülebilir olmadığı için $A_5$'i içeren bir grup hiçbir zaman çözülebilir değildir.

## Küçük mertebeli gruplar

Bölüm 5'teki Sylow teoremleri çoğu zaman bir normal alt grup bulur, gerisini @thm:solv-closure halleder.

::: corollary cor:solv-pq (Mertebesi $pq$ ve $p^2 q$ olan gruplar)
$p$ ve $q$ farklı asal sayılar olsun. Mertebesi $pq$ olan her grup ve mertebesi $p^2 q$ olan her grup çözülebilirdir.
:::

::: proof
$|G| = pq$ olsun ve $p > q$ diyelim. Üçüncü Sylow teoremine (@thm:syl-third) göre Sylow $p$-alt gruplarının sayısı $n_p$, $q$'yu böler ve $n_p \equiv 1 \pmod p$ sağlar. $q < p$ olduğu için tek olasılık $n_p = 1$'dir. Dolayısıyla Sylow $p$-alt grubu $P$ normaldir (@cor:syl-normal-iff-unique). Mertebesi $p$'dir ve $G/P$'nin mertebesi $q$'dur. İkisi de devirlidir, dolayısıyla çözülebilirdir ve $G$, @thm:solv-closure teoreminin 3. maddesine göre çözülebilirdir.

$|G| = p^2 q$ olsun. Mertebesi $p^2$ olan bir grup değişmelidir (@cor:act-order-p-squared), mertebesi $p$ veya $q$ olan bir grup ise devirlidir. Bu yüzden normal bir Sylow alt grubu $P$ ya da $Q$ bulmak yeterlidir, çünkü o zaman $G$, değişmeli bir grubun değişmeli bir grup tarafından genişlemesidir.

$p > q$ ise $n_p$, $q$'yu böler ve $n_p \equiv 1 \pmod p$ olur, yani $n_p = 1$'dir. Şimdi $p < q$ olsun. O zaman $n_q$, $p^2$'yi böler ve $n_q \equiv 1 \pmod q$ olur, yani $n_q$ değeri $1$, $p$ ya da $p^2$'dir. $1 < p < q$ olduğundan $p$ değeri olamaz. $n_q = 1$ ise işimiz biter. $n_q = p^2$ olsun. Mertebesi $q$ asal olan iki farklı alt grup yalnızca $e$'de kesişir, bu yüzden $G$'nin mertebesi $q$ olan $p^2(q - 1)$ elemanı vardır. Geriye $p^2 q - p^2(q - 1) = p^2$ eleman kalır. Bir Sylow $p$-alt grubunun $p^2$ elemanı vardır ve hiçbirinin mertebesi $q$ değildir, bu yüzden tam olarak bu $p^2$ elemandan oluşur. Sylow $p$-alt grubu tektir ve normaldir.
:::

$n_q = p^2$ durumu gerçekten olur. Mertebesi $12 = 2^2 \cdot 3$ olan $A_4$ içinde dört Sylow 3-alt grubu vardır ve sekiz 3-devir, normal Sylow 2-alt grubu olan $V$'nin dört elemanını dışarıda bırakır.

Sonuç, 60'ın altındaki birçok mertebeyi kapsar: örneğin 6, 10, 12, 14, 15, 18, 20, 21, 22, 28, 33, 44, 45, 50 ve 52. Mertebesi asal kuvvet olan gruplar da çözülebilirdir. @sec:solv-outlook kısmındaki Burnside teoremi iki asal çarpanı olan her mertebeyi kapsar, bu durumda 60'ın altında yalnızca $30$ ve $42$ mertebeleri kalır; bunları @exr:solv-below-sixty ele alır. Mertebe 60, üç asal çarpanı olan ve basit bir grup, yani $A_5$ içeren ilk mertebedir.

::: check chk:solv-closure
1. @thm:solv-closure teoremini kullanarak, alt grupları listelemeden $S_4$'ün her alt grubunun çözülebilir olduğunu gösterin.
2. Yalnızca $A_5$'in çözülebilir olmadığını kullanarak $S_n$'nin $n \geq 5$ için neden çözülebilir olmadığını açıklayın.
3. Mertebesi 75 olan her grubun çözülebilir olduğunu gösterin.
:::
