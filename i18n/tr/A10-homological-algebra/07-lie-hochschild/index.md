---
title: "Lie cebiri ve Hochschild kohomolojisi"
source: content/A10-homological-algebra/07-lie-hochschild/index.md
source_hash: "84bbea24"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir çarpımdaki küçük bir değişiklik bir cebiri bir anda değiştirebilir (@fig:lieh-opening). Başka cebirlerde ise hiçbir küçük değişikliğin önemi yoktur. Bu durumları birbirinden bir kohomoloji grubu ayırt eder.

::: figure fig:lieh-opening {fig=a10-lieh-opening width=0.9}
$x^2 - t$'nin sıfırları: $t = 0$ için çift katlı bir nokta, bir $t > 0$ için iki nokta. Her $t \neq 0$ için $\mathbb{C}[x]/(x^2 - t)$ cebiri $\mathbb{C} \times \mathbb{C}$'dir.
:::

Bu bölüm, Lie cebirleri ve birleşmeli cebirler için $\operatorname{Ext}$'i inceler. Düşük derecelerde iki teori de değişmezleri, türetmeleri ve genişlemeleri sayar. İkinci grup $0$ olduğunda radikal ayrılır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir Lie cebirinin kohomolojisini Chevalley-Eilenberg kompleksinden hesaplamak;
- $H^1$'i türetmeler, $H^2$'yi değişmeli genişlemeler olarak okumak;
- $\mathfrak{sl}_2$ için Whitehead lemmalarını ispatlamak ve onlardan tam indirgenebilirliği elde etmek;
- Hochschild kohomolojisini bar kompleksinden ya da daha küçük bir çözülümden hesaplamak;
- birinci mertebeden deformasyonları $HH^2$ ile sınıflandırmak ve $HH^3$'teki engeli bulmak;
- bir polinom halkasının Hochschild homolojisini diferansiyel formlar olarak hesaplamak.

## Ön koşullar

Uzun tam diziyi (@thm:lexh-long-exact), çözülümlerin karşılaştırılmasını (@thm:resl-comparison), $\operatorname{Ext}$ ve $\operatorname{Tor}$'u (@def:exto-ext, @def:exto-tor) ve bir düzenli dizinin [[koszul-complex|Koszul kompleksini]] (@thm:exto-koszul-regular) bilmeniz gerekir. A6'dan tensör cebirini ve dış cebiri (@def:talg-tensor-algebra, @thm:talg-exterior-basis), yarı basit halkaları ve radikali (@cor:artw-closed, @thm:jrad-artinian-nilpotent) kullanırız. Son kısım A9'un okurları içindir.
