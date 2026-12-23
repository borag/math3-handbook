---
title: "Bir otomorfizma bir yerel üreteci ne kadar uzağa taşır?"
source: content/T5-local-fields/07-ramification-groups/01-lrmg-opening.md
source_hash: "01b617e3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\zeta$, mertebesi $8$ olan bir birim kök ve $L = \mathbb{Q}_2(\zeta)$ olsun. @thm:lunr-cyclotomic gereğince bu cisim $\mathbb{Q}_2$ üzerinde tam dallanır ve derecesi $4$'tür; $\Pi = \zeta - 1$ bir yerel üreteçtir. $v_L(\Pi) = 1$ olan $v_L$ değerlemesini kullanıyoruz. Demek ki $v_L(2) = 4$'tür.

Galois grubunun, $\sigma_a(\zeta) = \zeta^a$ olmak üzere dört elemanı vardır: $\sigma_1, \sigma_3, \sigma_5, \sigma_7$. $\sigma_a$, $\Pi$'yi ne kadar uzağa taşır? Şu geçerlidir:
$$ \sigma_a(\Pi) - \Pi = \zeta^a - \zeta = \zeta(\zeta^{a - 1} - 1) . $$ {#eq:lrmg-opening}
$a = 3$ için bu, $\zeta(\zeta^2 - 1)$'dir. $i = \zeta^2$ sayısı $(i - 1)^2 = -2i$ eşitliğini sağlar, dolayısıyla $v_L(i - 1) = 2$'dir. $a = 7$ için $\zeta(\zeta^6 - 1)$ elde ederiz ve $\zeta^6 = -i$ aynı $2$ değerlemesini verir. $a = 5$ için $\zeta^4 = -1$'dir, dolayısıyla fark $-2\zeta$'dır ve değerlemesi $4$'tür.

Demek ki $\sigma_5$, birim dönüşüme $\sigma_3$ ve $\sigma_7$'den daha yakındır. @fig:lrmg-opening, $\zeta$'nın dört eşleniğini bir ağacın uçları olarak gösterir.

::: figure fig:lrmg-opening {fig=t5-lrmg-opening width=0.95}
$x^4 + 1$'in $\mathbb{Q}_2(\zeta_8)$'deki dört kökü. İki kök, farklarının $v_L$ değerlemesi olan düzeyde ayrılır. $\{\zeta, \zeta^5\}$ ve $\{\zeta^3, \zeta^7\}$ çiftlerinin her birindeki iki kök $4$ düzeyinde, iki çift ise $2$ düzeyinde ayrılır. Dört kökün hepsi $1$'in sınıfındadır, çünkü $\Pi$ modülünde aynıdırlar.
:::

Bu sayılar $\sigma_a$'nın öteki elemanlar üzerindeki etkisi hakkında ne söyler? Her $y \in \mathcal{O}_L$, katsayıları $\mathbb{Z}_2$'de olan, $\Pi$'ye göre bir polinomdur. Demek ki $\sigma_a(y) - y$, $\sigma_a(\Pi) - \Pi$'ye bölünür. O hâlde $\sigma_3$ ve $\sigma_7$, $\mathcal{O}_L/\Pi^2$ halkası üzerinde birim dönüşümdür, $\mathcal{O}_L/\Pi^3$ üzerinde ise değildir. $\sigma_5$ otomorfizması $\mathcal{O}_L/\Pi^4$ üzerinde bile birim dönüşümdür, $\mathcal{O}_L/\Pi^5$ üzerinde ise değildir.

Bunu bir uysal genişlemeyle karşılaştırın. $L = \mathbb{Q}_3(\sqrt3)$ ve $\Pi = \sqrt3$ için otomorfizma $\Pi$'yi $-\Pi$'ye gönderir. $-2\Pi$ farkının değerlemesi $1$'dir, dolayısıyla $\sigma$, $\mathcal{O}_L/\Pi^2$ üzerinde birim dönüşüm değildir. Dallanmamış bir genişleme bundan daha da uzaktır: Frobenius otomorfizması kalan sınıfı cisminin elemanlarını yerinden oynatır.

Demek ki $G = \operatorname{Gal}(L/K)$ grubunun bir alt gruplar zinciri vardır. Birincisi, kalan sınıfı cismi üzerinde aşikâr olan otomorfizmaları, sıradaki, $\Pi^2$ modülünde aşikâr olanları içerir ve bu böyle devam eder. Zincir ne kadar geç aşikâr olursa dallanma o kadar derindir. Bu bölüm bu zinciri inceler. Bizi dört soru yönlendirir.

1. Zincirin bölüm grupları nedir? Cevap, $G$'nin çözülebilir olduğunu gösterir (@sec:lrmg-quotients).
2. $K \subseteq M \subseteq L$ olan bir $M$ cismi için zincir nasıl davranır? $\operatorname{Gal}(L/M)$ alt grubu için bu kolaydır. Bölüm grubu için numaralar değiştirilmelidir (@sec:lrmg-herbrand).
3. Zincir, $L$'den $K$'ye normlar hakkında ne söyler (@sec:lrmg-norm-index)?
4. Zinciri bir polinomdan nasıl bulabiliriz (@sec:lrmg-computing)?

Grubun kendisi farkı gizleyebilir. $\mathbb{Q}_2(\sqrt5, \sqrt3)$ cisminin grubu, $\mathbb{Q}_2(\zeta_8)$'inki gibi, $\mathbb{Z}/2 \times \mathbb{Z}/2$'dir. Ama zinciri aynı değildir, çünkü bu cisim dallanmamış $\mathbb{Q}_2(\sqrt5)$ cismini içerir.

::: check chk:lrmg-opening
1. $L = \mathbb{Q}_2(\sqrt2)$, $\Pi = \sqrt2$ ve $\sigma \neq 1$ otomorfizması için $v_L(\sigma(\Pi) - \Pi)$'yi hesaplayın.
2. $L = \mathbb{Q}_2(\zeta_8)$ olsun. $a = 3, 5, 7$ için $v_L(\sigma_a(\Pi) - \Pi)$ sayılarının toplamını bulun ve bunu, $\Pi$'nin $g(x)$ minimal polinomu için $v_L(g'(\Pi))$ ile karşılaştırın.
3. $\sigma_3\sigma_7$, birim dönüşüme $\sigma_3$'ten daha yakın mıdır?
:::
