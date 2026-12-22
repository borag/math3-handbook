---
title: Doğrusal durum
source: content/A3-groups/03-homomorphisms-quotients/08-hom-linear.md
source_hash: "0e334128"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Bölüm uzayları bölüm grupları olarak {#sec:hom-linear-link link=A2}

Bu kısım, bu bölümü A2'deki bölüm uzaylarına bağlar ve kitabın geri kalanı ona dayanmaz. A2, bir vektör uzayının bir alt uzaya göre [[quotient-space|bölüm uzayı]] $V/W$ yapısını kurar (@def:quo-quotient-space) ve onun için üç izomorfizma teoremi ispatlar. Bunlar, bu bölümün teoremlerinin toplamsal grup $(V, +)$ için, skalerler korunarak yazılmış hâlidir.

Skalerleri bir kenara bırakın. O zaman $W$, @sec:cos-subspaces kısmında gösterildiği gibi değişmeli $(V, +)$ grubunun bir alt grubudur ve $(V, +)$ değişmeli olduğu için normaldir. Böylece $V/W$ bir bölüm grubudur ve toplamı @prop:hom-quotient-group önermesindeki $(u + W) + (v + W) = (u + v) + W$ toplamıdır. Skalerler tek bir kural ekler: $c(v + W) = cv + W$. Bu kural iyi tanımlıdır, çünkü $W$ skalerle çarpma altında kapalıdır (@prop:quo-well-defined). $T : V \to U$ doğrusal dönüşümü, toplamsal grupların bir homomorfizmasıdır. Doğrusal dönüşüm olarak çekirdeği, homomorfizma olarak çekirdeğiyle aynıdır ve aynısı görüntüler için de geçerlidir.

Demek ki A2'nin her teoremi bu bölümün bir teoremidir. Tek fark, izomorfizmanın skalerlere uyduğunun kontrol edilmesidir.

| Bu bölüm | A2, Bölüm 2 |
| --- | --- |
| @prop:hom-universal | @thm:quo-universal |
| @thm:hom-first-isomorphism | @thm:quo-first-isomorphism |
| @thm:hom-second-isomorphism | @thm:quo-second-isomorphism |
| @thm:hom-third-isomorphism | @thm:quo-third-isomorphism |
| @thm:hom-correspondence | @thm:quo-correspondence |

Örneğin, bir $T$ doğrusal dönüşümü için @thm:hom-first-isomorphism teoremindeki $\bar\varphi$ izomorfizması $v + \ker T$ yan kümesini $Tv$'ye gönderir. Skalerlere uyar, çünkü $\bar\varphi(c(v + \ker T)) = T(cv) = c\,Tv$. Bu, @thm:quo-first-isomorphism teoremindeki izomorfizmadır.

Vektör uzaylarından gruplara geçerken iki şey değişir. Birincisi, her alt uzay normaldir, bu yüzden A2 normallik varsayımına hiç ihtiyaç duymaz. Gruplarda ise bütün zorluk budur. İkincisi, bir vektör uzayı $V \cong W \oplus V/W$ biçiminde ayrışır, ama bir grubun aynı biçimde ayrışması gerekmez. A2, @pit:quo-groups-do-not-split uyarısında bu konuya dikkat çeker. $\mathbb{Z}/4$ grubunun mertebesi 2 olan $\{0, 2\}$ alt grubu vardır ve bölümün mertebesi 2'dir. Ama $\mathbb{Z}/4$ devirlidir, bu yüzden $\mathbb{Z}/2 \times \mathbb{Z}/2$ ile izomorf değildir. Bir grubun ne zaman bir normal alt gruptan ve bir bölümden kurulduğunu Bölüm 7 inceler.

::: check chk:hom-linear
1. $T : \mathbb{R}^3 \to \mathbb{R}$, $T(x, y, z) = x + y + z$ olsun. $\ker T$ çekirdeğinin yan kümelerini ve $\mathbb{R}^3/\ker T$ grubunu betimleyin.
2. $(\mathbb{Z}/2)^3$ içinde $W$, $(1, 1, 0)$ ile gerilsin. $(\mathbb{Z}/2)^3/W$ kaç elemanlıdır ve $\mathbb{Z}/2$ üzerinde bir vektör uzayı mıdır?
:::
