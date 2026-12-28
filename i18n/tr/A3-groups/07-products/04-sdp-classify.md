---
title: Hangi bükmeler aynı grubu verir
source: content/A3-groups/07-products/04-sdp-classify.md
source_hash: "7180de00"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$N \rtimes_\varphi H$ yarı direkt çarpımı $\varphi$ etkisine bağlıdır ve farklı etkiler aynı grubu verebilir. $N = \mathbb{Z}/7$ ve $H = \mathbb{Z}/3$ alın. Bir etki, $a$ tersinir elemanıyla çarpma olan $\varphi_1 = \mu_a$ ile belirlenir ve $\mu_a^3 = \mu_{a^3} = \mu_1$ koşulunu sağlamalıdır. Yani $a^3 \equiv 1 \pmod 7$ olur ve bu $a = 1$, $2$ ya da $4$ verir. $a = 1$ tersinir elemanı, $\mathbb{Z}/7 \times \mathbb{Z}/3 \cong \mathbb{Z}/21$ direkt çarpımını verir. 2 ve 4 tersinir elemanları, mertebesi 21 olan ve değişmeli olmayan iki grup verir. Bu kısım, bu ikisinin izomorf olduğunu gösterir ve mertebesi $pq$ olan grupları sınıflandırır.

## Bükmeyi değiştirmek

::: proposition prop:sdp-isomorphic-twists (İzomorf bükmeler)
$\varphi, \psi \colon H \to \operatorname{Aut}(N)$ homomorfizma olsun. $H$'nin bir $\alpha$ otomorfizması ve $N$'nin bir $\beta$ otomorfizması için şu eşitlik sağlansın:
$$ \psi_{\alpha(h)} = \beta \circ \varphi_h \circ \beta^{-1} \quad \text{şu elemanların hepsi için: } h \in H . $$ {#eq:sdp-twist}
O zaman $F(n, h) = (\beta(n), \alpha(h))$, $N \rtimes_\varphi H$ grubundan $N \rtimes_\psi H$ grubuna bir izomorfizmadır.
:::

::: proof
$\alpha$ ve $\beta$ birebir örten olduğu için $F$ de birebir örtendir. İki eleman için,
$$ F\big((n_1, h_1)(n_2, h_2)\big) = F(n_1 \varphi_{h_1}(n_2), h_1 h_2) = (\beta(n_1) \, \beta(\varphi_{h_1}(n_2)), \ \alpha(h_1) \alpha(h_2)) . $$
$N \rtimes_\psi H$ içinde,
$$ F(n_1, h_1) F(n_2, h_2) = (\beta(n_1) \, \psi_{\alpha(h_1)}(\beta(n_2)), \ \alpha(h_1) \alpha(h_2)) . $$
@eq:sdp-twist gereğince $\psi_{\alpha(h_1)}(\beta(n_2)) = \beta(\varphi_{h_1}(n_2))$ olur, yani ikisi aynıdır.
:::

::: lean prop:sdp-isomorphic-twists
:::

En çok kullanılan iki durum vardır. $\beta$ birim dönüşüm ise $\psi = \varphi \circ \alpha^{-1}$ olur: $H$'nin elemanlarını yeniden adlandırırız. $\alpha$ birim dönüşüm ise her $\psi_h$, $\varphi_h$'nin $\operatorname{Aut}(N)$ içinde $\beta$ ile eşleniğidir: $N$'nin elemanlarını yeniden adlandırırız.

$H = \mathbb{Z}/m$ olsun. Bir $\varphi \colon \mathbb{Z}/m \to \operatorname{Aut}(N)$ homomorfizması, $a^m = \mathrm{id}$ sağlayan $a = \varphi_1$ otomorfizmasıyla belirlenir ve o zaman $\varphi_h = a^h$ olur. $\psi_1 = a^k$ olsun, $\gcd(k, m) = 1$ olsun ve $l$, $k$'nin $m$ modülündeki tersi olsun. $\mathbb{Z}/m$'nin $\alpha(h) = lh$ otomorfizması $\psi_{\alpha(1)} = a^{kl} = a = \varphi_1$ verir. Yani @eq:sdp-twist, $\beta = \mathrm{id}$ ile sağlanır. Sözle: $\operatorname{Aut}(N)$'nin aynı devirli alt grubunun $a$ ve $a^k$ üreteçleri izomorf çarpımlar verir. $\mathbb{Z}/7 \rtimes \mathbb{Z}/3$ için $4 = 2^2$ ve $\gcd(2, 3) = 1$ olduğundan 2 ve 4 tersinir elemanları aynı grubu verir.

## Mertebesi pq olan gruplar

Bölüm 5, $p < q$ asal sayıları ve $p \nmid q - 1$ için mertebesi $pq$ olan her grubun devirli olduğunu ispatladı (@prop:syl-order-pq-cyclic). Yarı direkt çarpımlar öbür durumu çözer.

::: proposition prop:sdp-order-pq (Mertebesi pq olan gruplar)
$p < q$ asal sayılar olsun ve $p \mid q - 1$ olsun. İzomorfizma farkıyla mertebesi $pq$ olan tam olarak iki grup vardır: devirli grup $\mathbb{Z}/pq$ ve $U(q)$ içinde mertebesi $p$ olan herhangi bir $b$ için $\varphi_1 = \mu_b$ ile tanımlı, değişmeli olmayan $\mathbb{Z}/q \rtimes_\varphi \mathbb{Z}/p$ grubu.
:::

::: proof
$|G| = pq$ olsun. Sylow $q$-alt gruplarının sayısı $n_q$, Bölüm 5'teki Sylow teoremlerine göre $p$'yi böler ve $q$ modülünde $1$'e denktir. $p < q$ olduğundan $n_q = 1$ olur ve Sylow $q$-alt grubu $Q$ normaldir. $P$ bir Sylow $p$-alt grubu olsun. Lagrange teoremine göre $P \cap Q = \{e\}$ ve $|P| \cdot |Q| = pq$ olduğundan $P$, $Q$'nun tümleyenidir. İkisi de asal mertebeli devirli gruplardır (@cor:cos-prime-order). @thm:sdp-internal-semidirect gereğince bir $\varphi$ için $G \cong \mathbb{Z}/q \rtimes_\varphi \mathbb{Z}/p$ olur.

@prop:hom-aut-cyclic gereğince $\operatorname{Aut}(\mathbb{Z}/q) = \{\mu_a : a \in U(q)\} \cong U(q)$ olur. Yani $\varphi_1 = \mu_a$ ve $U(q)$ içinde $a^p = 1$ olur. $a = 1$ ise @thm:sdp-crt gereğince $G \cong \mathbb{Z}/q \times \mathbb{Z}/p \cong \mathbb{Z}/pq$ olur.

$a \neq 1$ olsun. $U(q)$ içinde $x^p = 1$ sağlayan $x$ elemanları, $\mathbb{Z}/q$ cismi üzerinde $x^p - 1$ polinomunun kökleridir. Bir cisim üzerinde $p$ dereceli bir polinomun, $\mathbb{R}$ üzerinde olduğu gibi, çarpan teoremine göre en çok $p$ kökü vardır. $p$, $|U(q)| = q - 1$'i böldüğü için Cauchy teoremi (@thm:act-cauchy) $U(q)$ içinde mertebesi $p$ olan bir $b$ elemanı verir. Onun $p$ tane kuvveti köktür, yani kökler tam olarak $\langle b \rangle$'nin elemanlarıdır. Dolayısıyla $0 < k < p$ için $a = b^k$ ve $\gcd(k, p) = 1$ olur. @prop:sdp-isomorphic-twists sonrasındaki tartışmaya göre $a$ ve $b$ izomorf çarpımlar verir. Yani $G$, $b$ için çarpıma izomorftur.

Bu çarpım değişmeli değildir: $(0, 1)(1, 0) = (b, 1)$ iken $(1, 0)(0, 1) = (1, 1)$ ve $b \neq 1$. Yani iki grup izomorf değildir ve ikisi de vardır.
:::

::: example ex:sdp-order-pq (Küçük mertebeler)
1. Mertebe 6, $p = 2$ ve $q = 3$: gruplar $\mathbb{Z}/6$ ve $\mathbb{Z}/3 \rtimes \mathbb{Z}/2 \cong S_3$'tür.
2. Tek sayı olan bir $q$ asalı için mertebe $2q$: $U(q)$ içinde mertebesi 2 olan eleman $-1$'dir, bu yüzden gruplar $\mathbb{Z}/2q$ ve @prop:sdp-dihedral gereğince $D_q$ dihedral grubudur.
3. Mertebe 21: gruplar $\mathbb{Z}/21$ ve $\varphi_1 = \mu_2$ ile $\mathbb{Z}/7 \rtimes \mathbb{Z}/3$'tür. İkincisinde mertebesi 1 olan bir, mertebesi 7 olan altı ve mertebesi 3 olan on dört eleman vardır. Bu grup, $\mathbb{Z}/7$'nin afin grubunun, $a \in \{1, 2, 4\}$ için $x \mapsto ax + b$ dönüşümlerinden oluşan alt grubudur.
4. Mertebe $39 = 3 \cdot 13$: burada $3 \mid 12$ olduğu için mertebesi 39 olan iki grup vardır. Mertebe $35 = 5 \cdot 7$: burada $5 \nmid 6$ olduğu için mertebesi 35 olan her grup devirlidir.
:::

## On altı eleman

Önerme, farklı bükmelerin her zaman farklı gruplar verdiğini söylemez ve eşit grupların @eq:sdp-twist ile ilişkili bükmelere ihtiyaç duyduğunu da söylemez. Küçük durumlarda bir bilgisayar grupları karşılaştırabilir. $N = \mathbb{Z}/8$ ve $H = \mathbb{Z}/2$ olsun. Burada $\operatorname{Aut}(\mathbb{Z}/8) \cong U(8) = \{1, 3, 5, 7\}$ olur ve $U(8)$'in her elemanının karesi 1'dir. Yani her $a \in U(8)$ bir $\varphi_1 = \mu_a$ etkisi verir ve dört yarı direkt çarpım $G_a = \mathbb{Z}/8 \rtimes \mathbb{Z}/2$ vardır. $U(8)$ değişmeli olduğundan $\operatorname{Aut}(N)$ içindeki eşleme hiçbir şeyi değiştirmez ve $\operatorname{Aut}(\mathbb{Z}/2)$ aşikârdır. Yani @prop:sdp-isomorphic-twists bunlardan hiçbir ikisini ilişkilendirmez.

`products` paketi dört grubu kurar ve sayar:

| $a$ | merkez | mertebesi 2 olan elemanlar | mertebesi 8 olan elemanlar | grup |
| --- | --- | --- | --- | --- |
| 1 | 16 | 3 | 8 | $\mathbb{Z}/8 \times \mathbb{Z}/2$ |
| 3 | 2 | 5 | 4 | değişmeli değil |
| 5 | 4 | 3 | 8 | değişmeli değil |
| 7 | 2 | 9 | 4 | $D_8$ |

Sayıları farklı olan iki grup izomorf değildir, çünkü bir izomorfizma merkezleri ve mertebeleri korur. Yani dört grubun hiçbir ikisinin birbirine izomorf olmadığı görülür (@exr:sdp-eight-by-two). Son satır, @prop:sdp-dihedral gereğince sekizgenin dihedral grubudur. Bu dört çarpım, mertebesi 16 olan on dört grubun dördüdür.

::: check chk:sdp-classify
1. $U(13)$ içinde $a^3 = 1$ sağlayan $a$ değerlerini listeleyin ve bunlardan hangilerinin izomorf $\mathbb{Z}/13 \rtimes \mathbb{Z}/3$ çarpımları verdiğini söyleyin.
2. Mertebesi 15 olan kaç grup vardır? Mertebesi 57 olan kaç grup vardır?
3. $G_7 = \mathbb{Z}/8 \rtimes \mathbb{Z}/2$ içinde $(1, 1)^2$ ve $(0, 1)(1, 0)(0, 1)^{-1}$ elemanlarını hesaplayın.
:::
